# CakeStudio technical interview knowledge base

This directory contains seven mock interview rounds with 15 project-specific questions each (105 total). Each question uses the requested 11-part format, includes a short repository snippet and names the source method/file. The rounds are also organized to cover the applicable project topics: domain, ASP.NET/C#, database/EF, security/consistency, integrations/background work, frontend/operations, and architecture/troubleshooting.

## Evidence labels

- **Verified** means a source/config/report shows it.
- **Measured** means an actual recorded run/measurement exists. This repo has no recorded test result, coverage percentage, load benchmark, uptime, or deployment metric.
- **Gap** means absent or unverified. Do not convert it into a positive claim.
- **Next measurement** means a proposed future action, not a project result.

## Rounds

1. [Project introduction, domain and workflows](ROUND_1_DOMAIN_AND_WORKFLOWS.md)
2. [C# and ASP.NET Core implementation](ROUND_2_DOTNET_AND_API.md)
3. [SQL Server, EF Core and data access](ROUND_3_DATABASE_AND_EF.md)
4. [Security, consistency and concurrency](ROUND_4_SECURITY_AND_CONCURRENCY.md)
5. [Stripe, background jobs and external integrations](ROUND_5_INTEGRATIONS_AND_JOBS.md)
6. [React, delivery and operations](ROUND_6_FRONTEND_AND_OPERATIONS.md)
7. [System design, trade-offs and troubleshooting](ROUND_7_SYSTEM_DESIGN.md)

## Global project facts to keep straight

- Stack: React 19/Vite 8, ASP.NET Core 9, EF Core 9, SQL Server, Hangfire, Stripe.net, MailKit, Google.Apis.Auth, Playwright, Serilog.
- Source-level counts: 20 entities/DbSets, 23 controllers including WeatherForecast, 86 HTTP attributes, 7 xUnit facts in one test file, 60 reachable Git commits (59 + 1 by author identity).
- Explicit indexes: four unique filtered indexes for Stripe checkout session, Stripe payment intent, Stripe refund, and Google ID.
- No migration source, CI workflow, recorded test run, coverage report, hosting config, deployment record or measured performance result was found.
- Security caveats: password hashes are deterministic unsalted SHA-256; several authorization attributes are commented out; Hangfire dashboard access setup is not visible; rate limiting is in-process and IP-partitioned.

Do not say “production”, “secure password hashing”, “comprehensive RBAC”, “covered by E2E tests”, or quote performance/testing outcomes unless new evidence is collected.
