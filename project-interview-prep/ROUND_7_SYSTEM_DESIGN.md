# Round 7 — System design, trade-offs and troubleshooting

## R91. How would you scale the API horizontally?

1. **Question** — What breaks or changes when adding API replicas?
2. **Difficulty** — Staff.
3. **Technical Concept** — Stateless app scaling and shared state.
4. **Detailed Explanation** — Stateless HTTP replicas can scale behind a load balancer, but local rate limiters, filesystem logs/uploads, hosted cleanup loops and embedded workers are instance-local concerns.
5. **How This Project Implements It** — SQL Server stores primary state/Hangfire jobs; API runs Hangfire server and a hosted cleanup service; rate limits partition in process by IP.
6. **Actual Source File and Method References** — `Program.cs`, `RefreshTokenCleanupService`, `FileUploadService`. Snippet: `builder.Services.AddHangfireServer();`.
7. **Why This Approach Was Selected** — Single-host simplicity is suitable for local/portfolio scope; no production scaling evidence exists.
8. **Alternative Approaches** — Separate worker deployment, distributed rate-limit store, object storage, centralized logs and leader-elected maintenance job.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Each replica can independently allow 100 requests/minute from same IP, multiplying effective quota; each may also run cleanup concurrently.
10. **Follow-Up Questions with Answers** — **Sticky sessions?** Cookie auth does not require in-memory session affinity, but frontend/API CORS remains. **What scale data?** None measured.
11. **Short Interview-Ready Answer** — “The API is mostly SQL-backed, but rate limiting, cleanup and Hangfire workers are registered in-process. To scale replicas, I’d move worker duties to a separate service and use shared rate limiting, object storage and centralized observability.”

## R92. How would you handle payment webhook delivery outages?

1. **Question** — What happens if Stripe can reach the endpoint but SQL is temporarily down?
2. **Difficulty** — Staff.
3. **Technical Concept** — At-least-once delivery and retry-safe processing.
4. **Detailed Explanation** — Return non-2xx for transient failure so provider retries; persist event before acknowledging; ensure duplicate delivery is safe. Alert on prolonged failures and reconcile missed events.
5. **How This Project Implements It** — Webhook catches processing exception, logs and returns 500; signature failures return 400; payment service checks event IDs.
6. **Actual Source File and Method References** — `StripeWebhookController.Webhook`. Snippet: `return StatusCode(500);` on processing failure.
7. **Why This Approach Was Selected** — A 500 signals processing failure, encouraging provider retry.
8. **Alternative Approaches** — Durable inbox queue, provider event replay tooling and reconciliation job.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If local state commits but response is lost, Stripe retries; idempotency must make replay harmless.
10. **Follow-Up Questions with Answers** — **What about unknown event?** Current switch falls through and returns 200; consider record/metric for unsupported event types. **Do you have alerting?** Not evidenced.
11. **Short Interview-Ready Answer** — “Processing exceptions return 500 to allow retry, while invalid signatures return 400. The local handler must be idempotent because a timeout after commit can trigger redelivery; monitoring and reconciliation are not configured in the repo.”

## R93. How would you debug a user who paid but sees Pending?

1. **Question** — Walk the evidence-led troubleshooting sequence.
2. **Difficulty** — Senior.
3. **Technical Concept** — Distributed workflow diagnosis.
4. **Detailed Explanation** — Correlate order ID, Payment row, Stripe session/intent, webhook event ID, request/job logs, and timestamps. Determine provider state, signature result, handler completion and DB commit.
5. **How This Project Implements It** — Payment stores provider IDs; webhook logs event errors and calls success/failure/expired operations; Serilog writes console/file.
6. **Actual Source File and Method References** — `PaymentService`, `StripeWebhookController`, `Payment` entity. Snippet: `"Stripe webhook processing failed. Event {EventId}"`.
7. **Why This Approach Was Selected** — External correlation IDs distinguish redirect/UI issue from webhook/DB issue.
8. **Alternative Approaches** — Add distributed trace/correlation ID and an admin reconciliation endpoint.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Missing webhook secret gives signature rejection; SQL save failure returns 500; UI may have no polling and remain stale.
10. **Follow-Up Questions with Answers** — **What not do?** Do not mark order paid manually without provider verification. **What evidence currently absent?** Central logs/metrics and production access.
11. **Short Interview-Ready Answer** — “I’d first verify Stripe’s session/intent status, then trace the stored IDs and webhook event through signature validation and DB update. A success redirect alone is not enough to mark paid; I’d avoid manual mutation without provider evidence.”

## R94. How would you troubleshoot an invoice email that never arrived?

1. **Question** — What components and records do you inspect?
2. **Difficulty** — Senior.
3. **Technical Concept** — Queue-to-provider diagnostics.
4. **Detailed Explanation** — Confirm enqueue, job state/retries, order preconditions, recipient resolution, PDF generation, SMTP response and delivery ledger. Distinguish app send success from mailbox delivery.
5. **How This Project Implements It** — Order status path enqueues `IDeliveredOrderEmailJob`; job writes EmailDeliveryLog and calls InvoiceService/EmailService.
6. **Actual Source File and Method References** — `OrderService`, `DeliveredOrderEmailJob.SendAsync`, `EmailService.SendEmailAsync`. Snippet: `existingLog.SentAt = DateTime.UtcNow;`.
7. **Why This Approach Was Selected** — A job ledger provides visibility into the application’s send attempt.
8. **Alternative Approaches** — Provider delivery events/webhooks and a dedicated notification status page.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — SMTP accepted message but downstream provider/mailbox bounced; SentAt records successful SMTP submission, not recipient inbox delivery.
10. **Follow-Up Questions with Answers** — **Can retry duplicate?** Yes, if send succeeds and SentAt save fails. **Monitoring?** Hangfire dashboard route exists but access control/alerting unverified.
11. **Short Interview-Ready Answer** — “I’d inspect Hangfire state, order Delivered precondition, chosen recipient, invoice render, SMTP result and delivery log. `SentAt` indicates app submission succeeded; it does not prove inbox delivery.”

## R95. What are the main performance risks?

1. **Question** — Identify code-backed risks without inventing timings.
2. **Difficulty** — Senior.
3. **Technical Concept** — Query, process and network bottleneck analysis.
4. **Detailed Explanation** — Candidate costs include count+page queries, review average aggregation, deep offset, loading included collections, launching Chromium per invoice, SMTP latency, and absent broad indexes.
5. **How This Project Implements It** — Catalog/order repository queries use filters/paging; InvoiceService launches a new headless browser; external calls are async.
6. **Actual Source File and Method References** — `CakeService.GetCatalogAsync`, `OrderRepository.GetPagedOrdersAsync`, `InvoiceService.GenerateInvoiceAsync`. Snippet: `await playwright.Chromium.LaunchAsync(...)`.
7. **Why This Approach Was Selected** — Simplicity and direct implementation; no measured optimization rationale exists.
8. **Alternative Approaches** — Query projection/keyset, cached rating aggregates, browser pool/separate worker, measured indexes.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — High concurrent invoice downloads can start many Chromium processes and exhaust memory.
10. **Follow-Up Questions with Answers** — **Any measured improvement?** No. **How measure?** Baseline p95, SQL reads, process memory, PDF duration and bundle size in staging.
11. **Short Interview-Ready Answer** — “I can identify likely costs from query shapes and per-request Chromium startup, but there is no benchmark. I’d instrument endpoint latency and SQL reads, then test an invoice-worker pool and query projection against a baseline.”

## R96. What is the biggest architecture trade-off?

1. **Question** — Why choose one layered API instead of microservices?
2. **Difficulty** — Staff.
3. **Technical Concept** — Complexity versus independent scaling.
4. **Detailed Explanation** — A modular monolith keeps local calls and transaction boundaries simple. Microservices add network failure, data ownership and deployment overhead; use when team/scale boundaries justify it.
5. **How This Project Implements It** — One ASP.NET host references multiple class libraries and SQL Server; external services are Stripe/SMTP/Google.
6. **Actual Source File and Method References** — `CakeStudio.API.csproj`, `Program.cs`. Snippet: `<TargetFramework>net9.0</TargetFramework>`.
7. **Why This Approach Was Selected** — A single deployable keeps portfolio implementation manageable; no ADR states the rationale.
8. **Alternative Approaches** — Keep modular monolith and extract worker first; split payments only if reliability/team boundary demands.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — The API hosts Hangfire worker and HTTP traffic in one process, so PDF/email CPU/memory pressure can affect request handling.
10. **Follow-Up Questions with Answers** — **First extraction?** Background worker because it has independent scaling/resource needs. **Data split?** Keep SQL ownership clear, avoid shared tables across services.
11. **Short Interview-Ready Answer** — “The layered monolith keeps development and local transactions straightforward. I’d first separate background workers if invoice rendering competes with HTTP capacity, rather than split domain services without measured need.”

## R97. What resilience patterns are present or missing?

1. **Question** — How are transient external failures handled?
2. **Difficulty** — Senior.
3. **Technical Concept** — Retry, timeout, circuit breaker and idempotency.
4. **Detailed Explanation** — Retries help transient failures but can amplify load or duplicate side effects. Use timeouts, bounded backoff, idempotency and circuit breakers appropriate to provider semantics.
5. **How This Project Implements It** — Hangfire supplies asynchronous job execution; PaymentService catches StripeException for stale session lookup and creates a new session. No explicit timeout/circuit-breaker policy was identified.
6. **Actual Source File and Method References** — `PaymentService.CreateSessionAsync`, `EmailService.SendEmailAsync`. Snippet: `catch (StripeException) { /* create a fresh session below */ }`.
7. **Why This Approach Was Selected** — Stale/unavailable session should not block a new checkout attempt.
8. **Alternative Approaches** — Polly resilience pipeline with timeouts and bounded retries, provider idempotency key.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Catching all StripeException and creating a new session may mask auth/config errors as session unavailability.
10. **Follow-Up Questions with Answers** — **What errors retry?** Distinguish transient network/5xx from invalid request/credentials. **Measured behavior?** No fault-injection or integration test evidence.
11. **Short Interview-Ready Answer** — “The session reuse path catches a Stripe exception and proceeds to a fresh session, and email failures are rethrown to Hangfire. I’d classify provider errors and use bounded retries/timeouts so permanent failures are not hidden.”

## R98. How would you add API integration tests for auth?

1. **Question** — What cases go beyond current AuthService unit tests?
2. **Difficulty** — Senior.
3. **Technical Concept** — HTTP pipeline testing and security integration.
4. **Detailed Explanation** — Unit tests cover service behavior, while host tests validate middleware, cookies, antiforgery, route status and serialization together.
5. **How This Project Implements It** — Current test file has 7 AuthService facts using Moq; no WebApplicationFactory suite exists.
6. **Actual Source File and Method References** — `AuthServiceTests.cs`, `Program.cs`, `AuthController`. Snippet: `[Fact] public async Task LoginAsync_ShouldReturnTokens_WhenCredentialsAreValid()`.
7. **Why This Approach Was Selected** — Mock tests provide fast isolation, but HTTP-level behavior remains unverified.
8. **Alternative Approaches** — `WebApplicationFactory` with test auth/SQLite or disposable SQL Server.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Service returns tokens in DTO but controller must set cookies and avoid JSON token leakage; only integration test catches that contract.
10. **Follow-Up Questions with Answers** — **Test CSRF?** GET token, then POST with/without header and expect pass/reject. **Test refresh race?** Concurrent refresh requests against SQL test DB.
11. **Short Interview-Ready Answer** — “The current seven unit facts validate auth service branches, but not HTTP cookie behavior. I’d use WebApplicationFactory to assert token omission, cookie flags, CSRF enforcement, role access and refresh rotation.”

## R99. How would you test webhook retries and duplicate events?

1. **Question** — Give a concrete test strategy without calling Stripe live.
2. **Difficulty** — Staff.
3. **Technical Concept** — Contract seams, fake provider and transactional integration.
4. **Detailed Explanation** — Test signature rejection separately from service state updates; use provider test events or mocked event factory and a real relational DB to exercise unique constraints/transactions.
5. **How This Project Implements It** — Webhook controller calls PaymentService; service checks stored event ID; unit/integration coverage is absent.
6. **Actual Source File and Method References** — `StripeWebhookController`, `PaymentService.IsEventProcessedAsync`. Snippet: `case EventTypes.PaymentIntentPaymentFailed:`.
7. **Why This Approach Was Selected** — Separating controller verification from payment service makes the state logic testable.
8. **Alternative Approaches** — Stripe CLI forwarder in isolated test environment or consumer contract tests with signed fixture.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Deliver same event concurrently, then assert one state effect and one notification; simulate DB commit followed by response loss.
10. **Follow-Up Questions with Answers** — **Need signing secret?** Test secret only, never production secret. **What assert?** Order/payment state, one event row, one outbox/job record, correct HTTP response.
11. **Short Interview-Ready Answer** — “I’d test invalid signature at the controller boundary, then test event handling with duplicate and concurrent deliveries against a relational database. Assertions should include state, event uniqueness and notification count.”

## R100. What does Git history say about development?

1. **Question** — How do you present individual contribution responsibly?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Commit attribution and evidence scope.
4. **Detailed Explanation** — Git authorship shows recorded commit identity, not necessarily sole ownership or employment/team context. Merge commits represent integration milestones.
5. **How This Project Implements It** — HEAD history has 60 commits; shortlog has 59 under one identity and one under a matching display/noreply identity. Recent feature commits include cookie+CSRF, Hangfire, invoices and rate limits.
6. **Actual Source File and Method References** — Git history; audit `DEVOPS_AND_DEPLOYMENT.md`. Snippet: commit subject `feat: implement sliding window rate limiting for API and auth endpoints`.
7. **Why This Approach Was Selected** — Feature branches and PR merges provide traceable incremental changes.
8. **Alternative Approaches** — Link PRs/issues and annotate release tags to improve traceability.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — One identity difference could be same author configured with multiple emails; do not infer two contributors.
10. **Follow-Up Questions with Answers** — **Commit count as velocity?** No; commit size/cadence differs. **Deployment frequency?** Not derivable from commits.
11. **Short Interview-Ready Answer** — “There are 60 reachable commits, almost all under one author identity, and feature work appears in branch/merge history. That supports significant contribution but doesn’t prove every line or a deployment cadence.”

## R101. How would you add CI without disrupting the current repo?

1. **Question** — Propose a validation pipeline grounded in project scripts.
2. **Difficulty** — Senior.
3. **Technical Concept** — CI stages and reproducible gates.
4. **Detailed Explanation** — Restore dependencies, run fast unit tests, build API and frontend, lint frontend, publish reports; only then add deployment stage after environment approvals.
5. **How This Project Implements It** — No workflow exists; `package.json` defines build/lint; .NET test project has xUnit dependencies.
6. **Actual Source File and Method References** — `package.json`, test csproj, `.github/workflows/`. Snippet: `"build": "vite build"`.
7. **Why This Approach Was Selected** — No pipeline currently exists, so proposal is a next step, not an implementation claim.
8. **Alternative Approaches** — Azure Pipelines/GitLab CI or local pre-commit hooks; avoid duplicating expensive checks.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Playwright invoice code may require browser installation in a test/runtime image even though test suite doesn’t exercise it.
10. **Follow-Up Questions with Answers** — **Deploy automatically?** Not until host/secrets/migrations and rollback plan are known. **Artifacts?** TRX, coverage, build outputs and SBOM.
11. **Short Interview-Ready Answer** — “I’d add a PR workflow with pinned .NET/Node versions, restore, dotnet test, API build, npm lint/build and archived reports. The repo has no current workflow, so this is a proposal, not a delivered pipeline.”

## R102. How should production configuration differ from local?

1. **Question** — What environment-specific values need deliberate management?
2. **Difficulty** — Senior.
3. **Technical Concept** — Configuration parity without secret leakage.
4. **Detailed Explanation** — URLs, CORS origin, SQL connection, JWT key, Stripe mode/secrets, SMTP, logging and cookie policy vary by environment. Keep schema/behavior consistent and inject secrets.
5. **How This Project Implements It** — Local Vite HTTPS port 5173 and API hard-coded CORS origin; config reads DB/Stripe/JWT/email sections; no production templates/hosting config found.
6. **Actual Source File and Method References** — `Program.cs`, `vite.config.js`, `appsettings.json` keys. Snippet: `.WithOrigins("https://localhost:5173")`.
7. **Why This Approach Was Selected** — Local integration needs fixed origin; deployed values are not evidenced.
8. **Alternative Approaches** — Environment-bound typed settings, managed secret store and explicit allowlist per deployment slot.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Leaving local origin in production breaks frontend requests; setting Stripe live secret accidentally changes money behavior.
10. **Follow-Up Questions with Answers** — **How guard test/live Stripe?** Separate secret scopes, deployment check and explicit mode label. **Connection strings in report?** Never expose them.
11. **Short Interview-Ready Answer** — “The code reads settings through .NET configuration, but current CORS is local-only and production values are absent. I’d use validated per-environment options and separate test/live Stripe credentials in a managed secret provider.”

## R103. How would you design rollback?

1. **Question** — What rollback strategy can be claimed from this repository?
2. **Difficulty** — Staff.
3. **Technical Concept** — Release rollback and backward-compatible schema.
4. **Detailed Explanation** — Application rollback is safe only when database changes remain compatible. Expand-contract migrations allow old/new app versions to coexist; immutable artifacts simplify redeploy.
5. **How This Project Implements It** — No CI/CD, hosting config, migration files or deployment records; rollback strategy is not evidenced.
6. **Actual Source File and Method References** — `.github/workflows/` is empty; `README.md` states `**Frontend:** Coming soon` and `**API:** Coming soon`. Those are documentation snippets and confirm no deploy artifact reference is provided.
7. **Why This Approach Was Selected** — No basis to state a strategy.
8. **Alternative Approaches** — Blue-green/slot swap, rolling deploy, or redeploy prior immutable image with backward-compatible schema.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Payment schema change could break webhook processing if app rolls back while provider sends events.
10. **Follow-Up Questions with Answers** — **What need before deploy?** Migration compatibility, secret/config checks, webhook replay and release verification. **Metrics?** None.
11. **Short Interview-Ready Answer** — “The repository does not document deployment or rollback, so I would not claim one. I’d introduce backward-compatible migrations and immutable artifacts, then define a rollback/forward-fix procedure that accounts for pending Stripe events.”

## R104. Are there real-time features?

1. **Question** — Does the application use WebSockets or SignalR?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Request/response versus push delivery.
4. **Detailed Explanation** — Webhooks are inbound provider callbacks; they are not browser real-time communication. A frontend must poll, refresh or use push transport to see updates.
5. **How This Project Implements It** — Stripe webhooks update backend state; no SignalR/WebSocket implementation found.
6. **Actual Source File and Method References** — `StripeWebhookController`, API project dependencies. Snippet: `[HttpPost] public async Task<IActionResult> Webhook()`.
7. **Why This Approach Was Selected** — Payment provider callback is needed; live UI update requirement is not implemented in evidence.
8. **Alternative Approaches** — Poll order endpoint, SignalR notification, server-sent events, or client refresh on focus.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Customer may remain on payment success page while webhook updates order in backend without immediate browser notification.
10. **Follow-Up Questions with Answers** — **Can call it realtime?** No, webhook processing is asynchronous and the UI delivery path is unverified. **What add?** Push only if UX need outweighs operational cost.
11. **Short Interview-Ready Answer** — “Stripe sends a server-to-server webhook, but I found no browser WebSocket/SignalR layer. The UI needs to query or refresh order status; webhook handling itself is not a user-facing realtime channel.”

## R105. What is your prioritized technical debt plan?

1. **Question** — Which improvements would you make first and why?
2. **Difficulty** — Staff.
3. **Technical Concept** — Risk-based remediation sequencing.
4. **Detailed Explanation** — Address security/data-integrity risks before optimization guesses; create tests and observability so later changes can be measured.
5. **How This Project Implements It** — Highest priorities: replace SHA-256 password hashing; audit all endpoint authorization; secure Hangfire dashboard; make webhook/stock workflows transactional and idempotent; add tests, migrations, CI and telemetry.
6. **Actual Source File and Method References** — `PasswordService`, controllers, `Program.cs`, `PaymentService`, test project. Snippet: `return Convert.ToBase64String(hash);`.
7. **Why This Approach Was Selected** — These gaps affect credential compromise, unauthorized access and money/stock consistency before speculative speed work.
8. **Alternative Approaches** — Optimize high-cost measured query first if actual service data demonstrates latency as dominant issue.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Adding indexes before query plans may increase write cost without fixing the true bottleneck.
10. **Follow-Up Questions with Answers** — **First validation gate?** Auth and authorization tests. **When performance?** After telemetry baseline, not before.
11. **Short Interview-Ready Answer** — “I’d first remediate password hashing and route authorization, then harden webhook and inventory consistency with relational tests. Next I’d add migrations and CI; performance work would follow a measured baseline rather than guesses.”
