# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

LeoHR is an internal web app for HR staff (employee records, promotions, onboarding, activities).
**Frontend:** Angular 21 (`leohr.client/`). **Backend:** ASP.NET Core Web API, .NET 10 / C# 14 (`LeoHR.Server/`).
The user base is tiny — a single company's HR team. **Don't over-engineer:** no high-load caching, no
premature abstraction. Simple, readable code wins.

## Commands

### Full stack (local dev)

```bash
docker-compose up -d          # Postgres (5432) + pgAdmin (8080) for the LeoHR DB
```

Then either open `LeoHR.slnx` in Visual Studio and press F5 (starts backend + Angular dev server + browser),
or run the two sides manually:

```bash
cd LeoHR.Server && dotnet run --launch-profile Test    # backend on https://localhost:7019
cd leohr.client && npm start                            # frontend on https://localhost:5002
```

The Angular dev server proxies `/api` to the backend, `/connect/*` to the identity server, and `/v1` to
TimeTracking (`src/proxy.conf.js`). Run alone (no backend env vars) it proxies `/api` to the deployed test API.

### Backend (`LeoHR.Server/`)

```bash
dotnet build LeoHR.Server/LeoHR.Server.csproj
dotnet format LeoHR.Server/LeoHR.Server.csproj --verify-no-changes --severity warn   # CI enforces this
dotnet ef migrations add <Name> --project LeoHR.Server                               # EF is design-time via LeoHrDbContextFactory
```

Migrations are applied automatically on startup (`db.Database.MigrateAsync()` in `Program.cs`), which also
seeds reference data via `LeoHrSeeder`. `<TreatWarningsAsErrors>`-style analysis is on
(`CodeAnalysisTreatWarningsAsErrors`, `EnforceCodeStyleInBuild`) — a warning fails the build.

**Upgrading .NET:** in the same change, move `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions`
and `Microsoft.EntityFrameworkCore.Tools` to the matching major (Tools = EF Core version). A C# version ahead of
EF Core fails only at run time: C# 14 binds `array.Contains(x)` to the span overload, which EF Core 9 can't
translate (500s on Test until IPR-4093 moved to EF Core 10). On EF Core 10 arrays in `Contains` are fine — don't
reintroduce the array-to-list workaround.

### Backend integration tests (`LeoHR.Server.IntegrationTests/`)

```bash
dotnet test LeoHR.Server.IntegrationTests -p:ShouldRunNpmInstall=false   # the flag skips the client .esproj npm install
```

Locally the tests start Postgres with Testcontainers (Docker must be running). When `LEOHR_TEST_CONNECTION_STRING`
is set, `LeoHrApiFactory` uses that database instead — that's how CI runs them.

### Frontend (`leohr.client/`)

```bash
npm install                       # CI uses: npm ci --legacy-peer-deps
npm run lint                      # angular-eslint; template prefer-control-flow is an ERROR
npm run format:check              # prettier (npm run format to fix)
npm run build                     # prod build; add -- --configuration=test for the Test build
npm test                          # Angular @angular/build:unit-test runner — NOTE: there are currently no *.spec.ts files
```

A husky `pre-commit` hook runs `lint-staged` (prettier + `eslint --fix` on staged files).

There are no frontend tests yet.

## Big-picture architecture

### Two databases, one read-only

| Context | DB | Access |
|---|---|---|
| `LeoHrDbContext` | PostgreSQL (local Docker in dev) | read/write, `UseSnakeCaseNamingConvention`, EF migrations |
| `TimeTrackingDbContext` | external SQL Server (`leobit.database.windows.net`) | **read-only** — `SaveChanges` throws; `NoTracking`; source of employee/time data; needs VPN |

Enum columns use `HasConversion<string>()`, so adding a new enum value (e.g. a Technology track) needs no
migration — see `LeoHR.Server/README.md`.

`LeoHrDbContext.SaveChangesAsync` auto-populates audit fields for entities inheriting `BaseAuditableEntity`
(`CreatedAt/CreatedById/UpdatedAt/UpdatedBy`) — never set these by hand.

### Config & secrets

`appsettings.{Environment}.json` is committed (logging, identity authority, the local LeoHR connection string).
`secrets.{Environment}.json` is **gitignored** and holds the TimeTracking connection string; it is loaded by
`Program.cs` and, at design time, by `LeoHrDbContextFactory`. Copy `secrets.template.json` to
`secrets.Test.json` / `secrets.Production.json`. Environments: **Test** (local dev and the test server) and
**Production**.

### Auth

OIDC against Leobit IdentityServer (`test.identity.leobit.co` / `identity.leobit.co`). Client uses
`angular-oauth2-oidc`; server uses JwtBearer (`AddLeoHRAuthentication`). Policies live in
`Shared/Extensions/Authentication/Policies.cs` and are registered in `Program.cs`:

- `Default` (the default policy: signed in with a user id); `Integrations` (scope `leohr.integrations`, other apps).
- `ManageRead` / `Manage` / `ManageAdmin` — read, write and admin on the `LeoHRManage` claim.
- `OnboardingTasks` / `OnboardingWrite` / `OnboardingAdmin` — on the `LeoHROnboarding` claim; `OnboardingTasks` also
  lets in users who are assignees of an onboarding task.

Controllers are `[Authorize]`; an action that needs more adds `[Authorize(Policy = nameof(Policies.Xxx))]`.

### Backend — Vertical Slice Architecture

One folder per feature under `Features/`, one service per feature (methods, not handler classes), thin
controllers, DTO validation via `DataAnnotations`. Slices never reference each other — see rule 3 below
and `LeoHR.Server/README.md`.

Feature-specific gotchas (activity carry-over, Employee API cache, flow warnings, email recipients,
integration events) are in `LeoHR.Server/README.md` — read the matching section before changing that area.

### Frontend structure

- **NgModule-based**, not standalone (`angular.json` schematics set `standalone: false`; components declare
  `standalone: false` explicitly). This overrides the "standalone always" guidance in the
  `angular21-best-practices` skill — do **not** convert this project to standalone components.
- Feature folders under `src/app/<feature>/` with `components/`, `services/`, `models/`, and a
  `<feature>.module.ts` + `<feature>-routing.module.ts`. App-wide singletons in `src/app/core/`
  (auth, guards, strategies). Reusable UI in `src/app/shared/`.
- Modern Angular idioms still apply: `inject()`, `signal()`/`computed()`, `ChangeDetectionStrategy.OnPush`,
  `takeUntilDestroyed`, RxJS streams over imperative component code, and built-in control flow
  (`@if`/`@for`/`@switch`/`@empty`) — `*ngIf`/`*ngFor` are lint errors and `CommonModule` should not be imported.
- Signal-based component APIs: `input()`, `output()`, `model()` instead of `@Input()`/`@Output()`/`@Input() set`;
  `computed()` for derived state, `effect()` only when a side effect is unavoidable.
- Another feature module's service is called only to read; changes go through the owning feature.
- Styling: Tailwind v4 utilities directly in templates; colors as CSS variables in `:root` (`styles.css`);
  component CSS only when unavoidable, scoped to the file that uses it.

### Deployment (GitLab CI, `.gitlab-ci.yml`)

`develop` → build + deploy to Test (automatic). `master` → build + deploy to Production (manual gate).
The `integration-test` job runs on every MR, `develop` and `master`; a failing test fails the pipeline. The MR
is the gate: the Test deploy doesn't wait for it, the Production deploy does (`needs`). Runners can't run Docker,
so the job uses a `postgres:16` service, not Testcontainers — don't add Docker-in-Docker or mount the Docker
socket (needs a runner admin change and gives every job the host). No `retry:` on it, so flaky tests stay visible.
`dotnet publish` runs the Angular build itself (via the `.esproj` project reference) and emits the SPA into
`wwwroot/`, so a single ASP.NET process serves both the SPA and `/api`, reverse-proxied by Nginx on EC2.
CI fails the build on `dotnet format --verify-no-changes`.

---

# LeoHR — Architecture Rules

Backend follows **Vertical Slice Architecture (VSA)** with plain controllers and **one service per feature**. No MediatR, no FluentValidation (use `DataAnnotations`), no CQRS, no per-use-case handler classes, no repository pattern.

See `LeoHR.Server/README.md` for the full guide and rationale.

## Folder layout

```
LeoHR.Server/
  Features/<FeatureName>/        ← one folder per business feature
    <FeatureName>Controller.cs    ← thin controller, one action per use case
    I<FeatureName>Service.cs      ← service interface
    <FeatureName>Service.cs       ← service impl, many methods
    Dto/                          ← feature-specific DTOs
  Shared/                         ← everything cross-feature: shared services (DbContexts, auth, email, toggles) AND passive types (DTOs, enums, constants)
  Models/Entities/                ← EF Core entities (shared across slices)
  Program.cs
```

## Rules

1. **One feature = one folder** under `Features/`: controller, `I<Feature>Service`, `<Feature>Service`, `Dto/`. A new use case is a new method on that service, not a new class.
2. **Thin controllers:** one action = one service call, no business logic. Validate DTOs with `DataAnnotations`.
3. **Slices never reference each other** — not directly, and not through a `Shared/` interface resolved to another slice's main service.
   - Read another slice's tables straight from `LeoHrDbContext` (`.AsNoTracking()` unless attached to an entity you save).
   - Write only your own entities. A write to another slice goes through a `Shared/` interface on a dedicated `<Purpose>Service` in the owning slice (e.g. `IPromotionActivities` → `PromotionActivitiesService`); wrap both saves in a transaction when they must land together.
   - Fix a violation in the MR that meets it.
4. **`Shared/`** holds cross-cutting infra (DbContexts, email, auth, Employee API) and types used by 2+ slices. Entities live in `Models/Entities/`.
5. **Register in `Program.cs`** as `AddScoped<IXxx, XxxService>()`. Never forward a `Shared/` interface with `GetRequiredService<…Service>()`. *(Existing exception, don't copy it: `IAppSettingsFeatureService` → `AppSettingsService` in `Program.cs`.)*
6. **Results, not exceptions:** services return `Result`/`Result<T>`; controllers call `.ToActionResult()`, which picks the status code from the error type — the table is in `LeoHR.Server/README.md` §11. A duplicate is always `DuplicateResourceError` (409); don't add another conflict error class.
7. **Audited entities inherit `BaseAuditableEntity`**; never set its fields by hand.
8. **Comments:** one line for a non-obvious *why*. Never describe UI behaviour.
9. **HR-editable seed data** goes in raw SQL in a migration's `Up()`, not `HasData` (a later seed change overwrites HR's edits). `HasData` is only for read-only lists.
10. **API dates are UTC `DateTime` (new endpoints):** a date in a new response is a `DateTime` in UTC (ISO 8601 with `Z`); the client converts it to local time for display. Some existing DTOs return `DateOnly` (e.g. `EmployeeActivityDto.AccomplishedOn`) — leave them unless the ticket asks.
11. **List endpoints are paged (new endpoints):** take a filter model derived from `BaseFilterModel` (`PageNumber`, `PageSize`) `[FromQuery]` and return `PagedResult<T>` (`Shared/Models/Filter/`). Several existing actions return a bare `List<T>` — don't rewrite them in passing.
12. **Employee data is personal data (GDPR):** don't put names or emails in new log lines or error messages — log ids (`EmployeeId`) instead. Treat new endpoints, exports and logging as sensitive, and flag any change that widens which roles can see employee data. *(Known exception: `SmtpHttpClient` logs recipient addresses when a send fails.)*
13. **"Today" in server filters is the client's date:** when the server filters or counts relative to today (Overdue, Due today), the client sends its local date as `today=yyyy-MM-dd` (e.g. `OnboardingTaskFilterModel.Today`); `DateOnly.FromDateTime(DateTime.UtcNow)` is only the fallback when it's missing. The row pills are computed from the browser's date, so the server's UTC date would disagree with them between ~00:00 and 03:00 Kyiv time.
