# Missing metrics action plan

No load tests, production checks, migrations, builds, tests, deployments or database mutations were run for this read-only audit.

| Metric | Recruiter value | Exact process | Calculation / retained evidence |
|---|---|---|---|
| Test pass/fail count | Shows correctness and automated quality | `dotnet test backend/CakeStudio.Tests/CakeStudio.Tests.csproj --logger "trx;LogFileName=tests.trx"` | Count passed/failed in TRX; retain TRX, command, SDK version and commit SHA. This is not coverage. |
| Test coverage | Shows verification depth | `dotnet test backend/CakeStudio.Tests/CakeStudio.Tests.csproj --collect:"XPlat Code Coverage"` with compatible collector | Read Cobertura/coverage report for line/branch totals; retain raw report and tool version. |
| API integration coverage | Demonstrates auth/payment boundary confidence | Add/use `WebApplicationFactory` suite; test representative route/role/CSRF cases | Count distinct route + behavior cases; retain test code and TRX. Current repo does not provide this suite. |
| API latency / throughput | Quantifies backend capacity | Against an authorized staging environment, use k6: `k6 run --summary-export=summary.json script.js` with catalog, orders and auth scenarios | Report p50/p95/p99, req/s, error rate at documented concurrency; retain script, JSON, environment/data shape. Do not run against production without authorization. |
| Frontend performance / bundle size | Shows delivery and UX quality | `npm run build`; record output sizes. Run Lighthouse against deployed/staging pages with JSON output | Record JS/CSS raw and compressed sizes; Lighthouse performance/LCP/CLS/INP by route/device. Retain build output and Lighthouse JSON. |
| SQL query performance | Shows data-layer optimization | Use SQL Server actual execution plan and Query Store for representative catalog/order queries with representative data | Record duration, logical reads, plan and row counts before/after changes; retain `.sqlplan` and data notes. |
| Availability / error rate | Demonstrates reliability | Instrument deployed API with Application Insights/OpenTelemetry or equivalent and define availability probe | Availability = successful probe intervals / total; error rate = failed requests / total; retain dashboard export and period. |
| CI duration / pass status | Demonstrates delivery automation | Add pipeline, then inspect GitHub Actions run summary and artifacts | Retain workflow YAML and run artifacts; duration from run record. Current repo has no workflow. |
| Deployment count/frequency | Demonstrates delivery ownership | Track successful staging/production release records in hosting/GitHub environment | Count successful deploys; frequency = deploy count / period; retain release history and environment labels. Commits do not equal deployments. |
| Environment count | Establishes hosting scope | Document frontend/API/database host and local/staging/prod settings without secrets | Count independently configured environments; retain architecture diagram, sanitized config and release evidence. |
| Database migration process | Shows schema lifecycle | Introduce EF migrations and inspect generated migration history; validate in disposable/staging DB with approval | Count migrations and successful environment applications; retain migration files/logs. No migration source is currently present. |
| Endpoint authorization inventory | Supports security claims | Enumerate routes and effective `[Authorize]`/`[AllowAnonymous]`; run role matrix integration tests | Count protected routes by policy and validated cases; retain inventory and report. Source has inconsistent/commented attributes. |
| Dependency vulnerabilities | Shows supply-chain hygiene | `dotnet list backend/CakeStudio.API/CakeStudio.API.csproj package --vulnerable --include-transitive` and `npm audit --json` | Record findings by severity/remediation; retain timestamped reports. This audit did not run a scan. |
| Email/job reliability | Quantifies async workflow | Observe Hangfire succeeded/failed/retried jobs in non-production | Success rate = succeeded / attempted; retain sanitized dashboard/API export and test cases. |

Before publishing numeric resume outcomes, attach each metric to a measurement period, environment, commit/release and retained report.
