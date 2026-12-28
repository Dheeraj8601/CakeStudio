# Metrics and evidence

Metrics below are repository/source counts or explicit configuration values. They are not user, traffic, or runtime outcome metrics. Generated `bin/obj`, IDE, log and untracked build artifacts were excluded. Confidence describes count/configuration evidence, not real-world impact.

| Category | Metric | Value and calculation | Evidence | Confidence |
|---|---|---|---|---|
| Backend | Controller source files | 23; count `*Controller.cs` | `backend/CakeStudio.API/Controllers/` | High |
| Backend | HTTP action attributes | 86; count active `[Http...]` declarations (includes template WeatherForecast) | Controllers | High |
| Backend | Service/repository registrations | 39 interface mappings by manual count of registration statements | `backend/CakeStudio.Infrastructure/DependencyInjection.cs` | Medium |
| Database | Entities / DbSets | 20 entity files / 20 DbSet declarations | `backend/CakeStudio.Persistence/Entities/`, `DbContext/CakeStudioDbContext.cs` | High |
| Database | Explicit indexes | 4 unique filtered indexes: two Stripe payment IDs, refund ID, Google ID | `CakeStudioDbContext.cs` | High |
| Database | Migrations | 0 migration source files found | `rg --files backend -g '*Migration*.cs'`; no Migrations dir | High |
| Frontend | Page directories | 20 directories | `CakeStudio_React/src/pages/` | High |
| Frontend | JSX source files | 253 under `src`; includes pages and reusable components | `rg --files CakeStudio_React/src -g '*.jsx'` | High |
| Frontend | JS source files | 26 under `src` | `rg --files CakeStudio_React/src -g '*.js'` | High |
| Frontend | Bundle size | NOT MEASURED; no build executed | No retained build report | High |
| Testing | Test source files | 1 | `backend/CakeStudio.Tests/Unit/Application/Services/AuthServiceTests.cs` | High |
| Testing | xUnit facts / theories | 7 / 0, source marker counts | Same test file | High |
| Testing | Pass/fail, coverage | NOT MEASURED; no run/report | Test project/repository | High |
| Security | Rate limits | Auth 5/min; API 100/min; six segments, queue 0 | `backend/CakeStudio.API/Program.cs` | High |
| Security | Authorized endpoint totals | NOT MEASURED; attributes are inconsistent and not a complete effective-policy audit | Controllers | High |
| Integrations | Payment handlers | 3 registrations: COD, Stripe card, UPI | DI registrations + processors | High |
| Background work | Hosted services | 1 refresh cleanup service, 24-hour delay loop | `Program.cs`, `RefreshTokenCleanupService.cs` | High |
| Background work | Hangfire | SQL Server storage and in-process server configured; job count NOT reported | `Program.cs`, background jobs | High |
| Git | Reachable commits | 60 | `git rev-list --count HEAD` | High |
| Git | Commit attribution | 59 under `dheerajsQSSPL`, 1 under `Dheeraj s` | `git shortlog -sne HEAD` | High |
| DevOps | CI workflows | 0 files in `.github/workflows` | Directory inspection | High |
| DevOps | Environments/deployments | NOT VERIFIED / NOT MEASURED | No pipeline/hosting evidence | High |
| Performance | Latency/throughput/availability | NOT MEASURED | No telemetry or benchmarks | High |
| Reliability | Health-check endpoint/monitoring | NOT VERIFIED; no health check implementation identified | API source/config | Medium |

## Scope cautions

Counts can change with repository revisions. 86 action attributes are not 86 tested APIs. 253 JSX files are not pages. Four explicit indexes do not establish all indexes in a deployed SQL Server instance. Source-level security attributes do not establish complete authorization. Build outputs present locally were dirty and excluded as evidence.
