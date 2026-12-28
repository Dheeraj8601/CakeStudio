# DevOps and deployment

## Evidence-backed lifecycle

Local setup in `README.md` uses `dotnet restore` / `dotnet run` and `npm install` / `npm run dev`. Vite is configured for HTTPS on port 5173 using `@vitejs/plugin-basic-ssl`. ASP.NET Core redirects HTTPS and only enables Swagger in Development. API configuration reads connection strings and service settings from .NET configuration. Serilog writes to console and rolling daily files under `Logs/`.

At runtime, Hangfire uses SQL Server storage and starts an in-process server; `RefreshTokenCleanupService` is registered as a hosted service. SQL Server/EF Core is the database path. Stripe is an external payment service, Google token validation is integrated, and MailKit sends SMTP email. README describes Stripe Test Mode for the portfolio build.

## Git history and contribution scope

`git rev-list --count HEAD` reports 60 commits reachable from current HEAD. `git shortlog -sne HEAD` attributes 59 commits to `dheerajsQSSPL` and one to `Dheeraj s` (GitHub noreply identity). This supports substantial individual authorship in recorded history, but it does not prove every line/feature was independently authored or establish team context. History spans June 26–October 15, 2026 in commit timestamps. Recent milestones include Hangfire email jobs, PDF invoice email, invoice access hardening, cookie+CSRF auth, guest API call fix, and sliding-window rate limiting. Current HEAD is a merge commit; feature branch is reported one commit ahead of its remote feature branch.

## Deployment status and missing evidence

- Environments evidenced: local development instructions/configuration only. Staging and production are NOT VERIFIED.
- Workflows/pipelines: 0 files under `.github/workflows`; no CI/CD automation evidenced.
- Hosting provider, cloud resources, domain, HTTPS certificate, database hosting/provisioning, frontend host, secrets vault, monitoring/alerts and deployment verification: NOT VERIFIED.
- EF migrations: no migration source directory/files found. Database schema deployment method is NOT VERIFIED.
- Deployment count/frequency/success count/build duration: NOT MEASURED. Git commit cadence is not deployment cadence.
- README says frontend/API demo “Coming soon”; that is documentation status, not proof of current availability.

## Resume guidance

Do not claim deployment to a named cloud provider, production operation, automated CI/CD, environment count or deployment frequency from this repository. A safe current statement is “Configured local HTTPS development and ASP.NET Core runtime services including Serilog, SQL-backed Hangfire, and a 24-hour refresh-token cleanup worker.”
