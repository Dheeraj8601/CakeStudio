# Round 4 — Security, consistency and concurrency

## R46. How does cookie JWT authentication work?

1. **Question** — Trace login from credentials to authenticated API request.
2. **Difficulty** — Senior.
3. **Technical Concept** — Bearer JWT carried by browser cookie.
4. **Detailed Explanation** — Server validates credentials, issues signed access and refresh tokens, browser stores cookies, and bearer middleware validates token claims on later requests. Cookie flags and CSRF defenses matter because browsers attach cookies automatically.
5. **How This Project Implements It** — AuthController sets cookies and returns no tokens; Program’s JWT event reads `access_token` cookie.
6. **Actual Source File and Method References** — `AuthController.Login`, `AuthCookieService.SetAuthCookies`, `Program.cs`. Snippet: `if (context.Request.Cookies.TryGetValue("access_token", out var accessToken)) context.Token = accessToken;`.
7. **Why This Approach Was Selected** — HttpOnly prevents ordinary frontend JS from directly reading bearer tokens.
8. **Alternative Approaches** — BFF server session, Authorization header from secure token storage, or OAuth authorization-code flow.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Cookie-authenticated unsafe request without valid antiforgery header can be CSRF; expired access cookie must trigger refresh correctly.
10. **Follow-Up Questions with Answers** — **Does HttpOnly prevent XSS?** It limits token exfiltration but not actions through a compromised page. **Does JWT revoke immediately?** Access token can remain valid until expiry unless server-side revocation is checked.
11. **Short Interview-Ready Answer** — “After login the API places access and refresh tokens in secure HttpOnly cookies and does not return them in JSON. JWT middleware reads the access cookie and validates issuer, audience, lifetime and signature; antiforgery is still required for unsafe browser requests.”

## R47. How does refresh-token rotation behave?

1. **Question** — Describe refresh and logout lifecycle and identify the risk.
2. **Difficulty** — Senior.
3. **Technical Concept** — Long-lived credential rotation and revocation.
4. **Detailed Explanation** — A refresh token is stored server-side with expiry/revocation; refresh should atomically invalidate old token and issue replacement. Reuse can indicate theft and should trigger family revocation.
5. **How This Project Implements It** — Refresh endpoint reads cookie, service validates DB token, returns new tokens, controller replaces cookies; login removes user refresh tokens; logout revokes and clears cookies.
6. **Actual Source File and Method References** — `AuthController.RefreshToken`, `AuthService.RefreshTokenAsync`, `RefreshTokenService`. Snippet: `ExpiryDate = DateTime.UtcNow.AddDays(7)`.
7. **Why This Approach Was Selected** — Rotation narrows the lifetime of a refresh credential after use.
8. **Alternative Approaches** — Token family with reuse detection, opaque random 256-bit tokens hashed at rest, OAuth provider.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Concurrent refresh requests can both validate the same token unless use/revoke is atomic; source test covers token validity but not this race.
10. **Follow-Up Questions with Answers** — **Token entropy?** Service returns a GUID string; use cryptographic random bytes for opaque tokens. **Hash at rest?** Recommended to reduce impact of DB disclosure.
11. **Short Interview-Ready Answer** — “Refresh tokens are persisted, have a seven-day expiry in login flow, and are replaced through the refresh endpoint. I’d harden rotation with atomic single-use semantics, cryptographically random opaque tokens, hashed storage and reuse detection.”

## R48. What is the password hashing weakness?

1. **Question** — Is the current password storage approach safe?
2. **Difficulty** — Senior.
3. **Technical Concept** — Password-specific KDF versus fast hash.
4. **Detailed Explanation** — Password hashing needs a unique salt and intentionally expensive adaptive KDF to resist offline guessing. Fast SHA-256 is designed for throughput and deterministic outputs.
5. **How This Project Implements It** — `PasswordService.HashPassword` computes SHA256 over UTF-8 password and Base64-encodes result; login recomputes and compares.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Security/PasswordService.cs`, `AuthService.LoginAsync`. Snippet: `var hash = sha256.ComputeHash(bytes);`.
7. **Why This Approach Was Selected** — Repository does not document rationale; do not frame as a secure choice.
8. **Alternative Approaches** — ASP.NET `PasswordHasher<TUser>` (PBKDF2), Argon2id, scrypt or bcrypt with per-password salt/work factor.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Same password yields same hash across users; database theft enables fast offline brute-force comparison.
10. **Follow-Up Questions with Answers** — **Migration?** On successful login verify legacy hash then rehash with new KDF and version marker; force reset for dormant accounts. **Timing?** Use library verification with constant-time handling.
11. **Short Interview-Ready Answer** — “The current code uses deterministic unsalted SHA-256, which is not appropriate for password storage. I would migrate to a salted adaptive hasher, version hashes, rehash successful legacy logins, and test the migration path.”

## R49. How is CSRF mitigated?

1. **Question** — Why do HttpOnly cookies require antiforgery protection?
2. **Difficulty** — Senior.
3. **Technical Concept** — Ambient credentials and synchronizer/double-submit token pattern.
4. **Detailed Explanation** — Browsers send eligible cookies automatically, so another site may induce a state-changing request. An unpredictable request token tied to antiforgery cookie proves the first-party page read the token.
5. **How This Project Implements It** — Global `AutoValidateAntiforgeryTokenAttribute`, named antiforgery cookie and `X-CSRF-TOKEN`; React fetches token and Axios interceptor adds header.
6. **Actual Source File and Method References** — `Program.cs`, `CsrfController.Token`, `CakeStudio_React/src/services/Service.js`. Snippet: `options.HeaderName = "X-CSRF-TOKEN";`.
7. **Why This Approach Was Selected** — It retains HttpOnly auth cookies while requiring an additional proof for unsafe requests.
8. **Alternative Approaches** — SameSite strict/lax mitigation, BFF session plus token, or Authorization header where browser does not auto-attach credential.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Stripe cannot provide the browser antiforgery token; webhook is explicitly exempt and must pass Stripe signature verification.
10. **Follow-Up Questions with Answers** — **Does SameSite=None weaken?** Cross-site cookie delivery may be allowed; CSRF token becomes important. **Are all unsafe endpoints covered?** Global MVC filter is present, but verify filters and exceptions per route.
11. **Short Interview-Ready Answer** — “Because browsers automatically attach the auth cookie, the app applies antiforgery validation globally and expects `X-CSRF-TOKEN` on state-changing requests. The Stripe server-to-server webhook is exempt from that browser mechanism and validates Stripe’s signature instead.”

## R50. How are Stripe webhooks authenticated?

1. **Question** — What makes the webhook request trustworthy?
2. **Difficulty** — Senior.
3. **Technical Concept** — HMAC/signature verification of provider events.
4. **Detailed Explanation** — Provider signs raw payload; server verifies signature with endpoint secret before interpreting event. Parsing/verification must use exact body and secret, and failures should return 400.
5. **How This Project Implements It** — Controller reads raw body and calls `EventUtility.ConstructEvent` with `Stripe-Signature` and configured webhook secret.
6. **Actual Source File and Method References** — `StripeWebhookController.Webhook`. Snippet: `EventUtility.ConstructEvent(json, Request.Headers["Stripe-Signature"], webhookSecret)`.
7. **Why This Approach Was Selected** — Webhook is not browser-originated, so provider signature is the appropriate authenticity check.
8. **Alternative Approaches** — Mutual TLS/private network adds defense but does not replace provider signature verification.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Missing/rotated webhook secret or body alteration causes verification exception and a BadRequest; secret rotation needs coordinated rollout.
10. **Follow-Up Questions with Answers** — **CSRF bypass?** Scoped to webhook action. **Can payload be trusted after signature?** It is provider-authenticated but still validate event type/object and local correlation.
11. **Short Interview-Ready Answer** — “The handler reads the raw request and verifies the Stripe signature using the configured webhook secret before processing any event. Invalid signatures receive a 400. Event identity and order correlation are separate checks after authenticity.”

## R51. What does the rate limiter protect and what does it not?

1. **Question** — Explain the configured auth and API limits.
2. **Difficulty** — Senior.
3. **Technical Concept** — Sliding-window partitioned request quotas.
4. **Detailed Explanation** — A sliding window tracks permits over a rolling interval divided into segments, smoothing reset-boundary bursts. A local in-memory limiter only governs one process.
5. **How This Project Implements It** — Auth: 5/minute; catalog policy: 100/minute; six segments, queue zero, partition key remote IP, 429 and Retry-After.
6. **Actual Source File and Method References** — `Program.cs`, AuthController and CakeCatalogController attributes. Snippet: `Window = TimeSpan.FromMinutes(1), SegmentsPerWindow = 6`.
7. **Why This Approach Was Selected** — Auth endpoints need tighter throttling; catalog allows more requests; standard middleware has clear rejection behavior.
8. **Alternative Approaches** — Distributed Redis limiter, gateway/WAF limits, account+IP hybrid partitioning, token bucket.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Behind a reverse proxy, all users may share one `RemoteIpAddress`, causing false throttling unless trusted forwarded headers are configured.
10. **Follow-Up Questions with Answers** — **Distributed?** Not established. **Does it stop credential stuffing?** It raises cost but IP rotation and account-based detection remain concerns.
11. **Short Interview-Ready Answer** — “The API has a five-per-minute auth policy and 100-per-minute catalog policy, partitioned by remote IP and returning 429/Retry-After. It is process-local; a multi-instance deployment needs shared limits and correct proxy IP handling.”

## R52. Are role checks sufficient to protect order data?

1. **Question** — How should object-level authorization be handled?
2. **Difficulty** — Staff.
3. **Technical Concept** — Function-level versus resource-level authorization.
4. **Detailed Explanation** — Role gates limit action class; resource checks ensure a caller can access a specific order. ID guessing must not expose another customer’s records.
5. **How This Project Implements It** — Invoice download extracts user/role, loads order, lets Admin pass or compares `order.UserId` to user ID; other route annotations are inconsistent.
6. **Actual Source File and Method References** — `InvoiceController.DownloadInvoice`, `PaymentController.GetPaymentByOrder`, `OrderService`. Snippet: `if (order.UserId == null || order.UserId.Value != userId) return Forbid();`.
7. **Why This Approach Was Selected** — Ownership belongs to a specific order, so it cannot be represented by role alone.
8. **Alternative Approaches** — Authorization handler with resource, scoped repository query by user ID, policy-based permissions.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — `OrderController` has a commented Customer class-level attribute; ensure unauthenticated access does not expose order queries.
10. **Follow-Up Questions with Answers** — **What test matrix?** anonymous/customer owner/customer non-owner/admin for each order route. **Can 404 hide existence?** Choose consistently between 403 and 404 based on threat model.
11. **Short Interview-Ready Answer** — “Invoice download performs an object-level ownership check in addition to authentication, with Admin access. I would use the same resource check for every order/payment lookup and add a role/ownership matrix test because controller attributes are not uniform.”

## R53. Is the Hangfire dashboard secured?

1. **Question** — What can you infer from dashboard registration?
2. **Difficulty** — Senior.
3. **Technical Concept** — Operational UI access control.
4. **Detailed Explanation** — Job dashboards expose queues, arguments and operational controls; production dashboards require authorization and sensitive-data handling.
5. **How This Project Implements It** — Program maps `/hangfire`; no explicit dashboard authorization filter is visible in inspected startup.
6. **Actual Source File and Method References** — `backend/CakeStudio.API/Program.cs`. Snippet: `app.UseHangfireDashboard("/hangfire");`.
7. **Why This Approach Was Selected** — Dashboard aids local job inspection; source does not document production rationale.
8. **Alternative Approaches** — Explicit `IDashboardAuthorizationFilter`, private network, separate operations host, or disable in production.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If exposed publicly without auth, an attacker may inspect job payloads or trigger controls.
10. **Follow-Up Questions with Answers** — **Is it definitely public?** Deployment/network config is absent; effective exposure is unverified. **What do you do?** Add auth filter and verify in a deployed environment.
11. **Short Interview-Ready Answer** — “The dashboard is mapped at `/hangfire`, but startup does not show an explicit authorization filter. I would protect or disable it outside development and verify access from an unauthenticated network.”

## R54. How are secrets managed?

1. **Question** — What secret-handling evidence exists?
2. **Difficulty** — Senior.
3. **Technical Concept** — Secret lifecycle and configuration injection.
4. **Detailed Explanation** — Secrets should not be committed; use local user secrets for development and managed vault/identity for production, with least privilege, rotation and audit.
5. **How This Project Implements It** — Values are read from configuration keys for Stripe, JWT, SQL and SMTP. Actual deployment secret provider is not evidenced; report omits values.
6. **Actual Source File and Method References** — `Program.cs`, `EmailService`, `StripeWebhookController`, `appsettings.json` (key structure only). Snippet: `builder.Configuration["StripeSettings:SecretKey"]`.
7. **Why This Approach Was Selected** — Configuration abstraction allows host-level injection; actual production mechanism is unknown.
8. **Alternative Approaches** — Azure Key Vault/AWS Secrets Manager/GCP Secret Manager with managed identity, or environment injection.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Required Stripe secret causes startup exception when absent; partial secret rotation can make webhooks fail.
10. **Follow-Up Questions with Answers** — **Are credentials leaked?** This report does not reproduce them; do not inspect/quote secrets in interview materials. **How validate?** Secret scanning and runtime options validation.
11. **Short Interview-Ready Answer** — “The code consumes secrets through .NET configuration, but there’s no repository evidence of the production provider or rotation process. I would use a managed secret store, validate settings at startup, and retain no secret values in logs or reports.”

## R55. How is SQL injection addressed?

1. **Question** — What does EF protect, and what would still need review?
2. **Difficulty** — Senior.
3. **Technical Concept** — Parameterized query generation.
4. **Detailed Explanation** — LINQ values are normally sent as SQL parameters, preventing value concatenation attacks. Raw SQL and dynamic identifiers require separate safe handling.
5. **How This Project Implements It** — Reviewed repositories/services use EF LINQ; no raw SQL evidence in sampled paths. `Contains` filters are translated parameters.
6. **Actual Source File and Method References** — `CakeService.GetCatalogAsync`, `OrderRepository.GetPagedOrdersAsync`. Snippet: `query = query.Where(x => x.Name.Contains(request.Search));`.
7. **Why This Approach Was Selected** — EF Core provides typed query composition and provider-generated parameters.
8. **Alternative Approaches** — Stored procedures with parameters, Dapper parameters, or SQL builder with strict identifier allowlists.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Stringified ID search may be slow but is not by itself SQL injection if EF parameterizes the value.
10. **Follow-Up Questions with Answers** — **Any raw SQL?** No reviewed raw SQL path identified, not a proof across all source. **How verify?** Search `FromSqlRaw`, `ExecuteSqlRaw`, dynamic concatenation.
11. **Short Interview-Ready Answer** — “The inspected data access uses EF LINQ, which parameterizes request values. I would still audit raw SQL APIs or dynamic query fragments and separately tune the stringified order-ID search for performance.”

## R56. How are sensitive values handled in logs and responses?

1. **Question** — What can leak through errors or logs?
2. **Difficulty** — Senior.
3. **Technical Concept** — Data minimization and safe diagnostics.
4. **Detailed Explanation** — Client errors should not expose internals; logs need enough context to debug without credentials or unnecessary PII. Structured properties require redaction policy.
5. **How This Project Implements It** — Global exception middleware returns generic unknown error; services log email addresses; webhook failure also prints full exception to console.
6. **Actual Source File and Method References** — `GlobalExceptionMiddleware`, `AuthService`, `EmailService`, `StripeWebhookController`. Snippet: `_logger.LogError(ex, "Failed to send email to {Email}", request.To);`.
7. **Why This Approach Was Selected** — Generic client errors reduce stack exposure; service logs aid support diagnosis.
8. **Alternative Approaches** — Hash/obfuscate identifiers, central redaction, correlation IDs, and restricted log retention.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Console `ex.ToString()` can include sensitive provider or request details; remove or sanitize before production.
10. **Follow-Up Questions with Answers** — **Do logs contain passwords?** Reviewed auth logs record email, not password; full audit still needed. **What policy?** Classify PII, redact and set retention/access controls.
11. **Short Interview-Ready Answer** — “Unknown API errors are masked, but logs include email identifiers and the webhook catch prints full exception text. I’d standardize redaction and correlation IDs and review log retention before production.”

## R57. How do file uploads affect the threat model?

1. **Question** — What checks should protect cake image uploads?
2. **Difficulty** — Senior.
3. **Technical Concept** — Untrusted file processing and storage.
4. **Detailed Explanation** — Content-type headers can be spoofed. Validate size, extension and actual content, generate safe names, scan/transform images, and prevent executable serving.
5. **How This Project Implements It** — Cake/category DTOs use `IFormFile`; `FileUploadService` and helper save or expose image URLs. Audit found no full validation inventory.
6. **Actual Source File and Method References** — `FileUploadService.UploadFileAsync`, `CakeService.CreateAsync`, `FileUploadHelper`. Snippet: `public async Task<string> UploadFileAsync(IFormFile image, string type)`.
7. **Why This Approach Was Selected** — Product photos need to be supplied and served by the storefront.
8. **Alternative Approaches** — Object storage with signed upload URLs, image proxy/transform service, or content-addressed storage.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Oversized or malformed image can consume disk/CPU; upload path and public static hosting must have strict limits.
10. **Follow-Up Questions with Answers** — **Are checks present?** Need source review beyond signature; do not claim safe upload. **What test?** MIME spoof, large file, path traversal filename and corrupt image cases.
11. **Short Interview-Ready Answer** — “Cake/category DTOs accept uploaded files and Infrastructure handles upload. I’d verify size/content validation, random naming and storage isolation before describing it as hardened, then test malformed and oversized uploads.”

## R58. What consistency guarantees exist for stock updates?

1. **Question** — How do you prevent two orders overselling the same cake?
2. **Difficulty** — Staff.
3. **Technical Concept** — Lost updates, optimistic concurrency and atomic conditional writes.
4. **Detailed Explanation** — Read-check-write can race. A SQL update conditioned on sufficient stock, rowversion, or serializable transaction can ensure only valid decrements succeed.
5. **How This Project Implements It** — Inventory repository/service adjusts quantities and records InventoryTransaction; no explicit rowversion/atomic guarantee was identified in audit.
6. **Actual Source File and Method References** — `InventoryRepository`, `InventoryService`, `InventoryTransaction` entity. Snippet: `public DbSet<InventoryTransaction> InventoryTransactions { get; set; }`.
7. **Why This Approach Was Selected** — Transaction records provide history; exact concurrency rationale is not documented.
8. **Alternative Approaches** — SQL conditional update with affected-row check, concurrency token, reservation table with expiry.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Two customers read stock=1, then both attempt to buy; without atomic check both orders may succeed.
10. **Follow-Up Questions with Answers** — **What test?** Concurrent integration test against SQL Server asserting one success. **How rollback payment?** Refund/compensate if stock reservation fails after payment.
11. **Short Interview-Ready Answer** — “The repository models inventory transactions, but the audit did not prove optimistic concurrency or atomic stock reservation. I’d use a conditional decrement or rowversion and test simultaneous last-item purchases against SQL Server.”

## R59. How would you harden webhook concurrency?

1. **Question** — What race exists in event deduplication?
2. **Difficulty** — Staff.
3. **Technical Concept** — Check-then-act race and inbox transaction.
4. **Detailed Explanation** — Two workers can both pass an existence check. Database uniqueness and a transaction must arbitrate; handler should return 2xx for already completed duplicates and retry transient failures.
5. **How This Project Implements It** — `PaymentService.IsEventProcessedAsync` checks stored event ID; controller may receive duplicate provider delivery.
6. **Actual Source File and Method References** — `PaymentService.IsEventProcessedAsync`, `StripeWebhookController.Webhook`. Snippet: `return await _context.StripeWebhookEvents.AnyAsync(x => x.StripeEventId == stripeEventId);`.
7. **Why This Approach Was Selected** — Persisted event IDs survive process restarts.
8. **Alternative Approaches** — Unique inbox insert with processed status and transactional state update, then outbox notification.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Simultaneous webhook retries may both trigger a refund state update or confirmation email if uniqueness is not atomic.
10. **Follow-Up Questions with Answers** — **Exactly-once?** Not in distributed delivery; implement idempotent effects. **How handle poison event?** Persist failure state, alert, bounded retry/dead-letter process.
11. **Short Interview-Ready Answer** — “The code checks a persisted event ID, but check-then-act can race. I’d add a unique event key, atomically claim the event and update local state, and enqueue follow-up email through an outbox.”

## R60. What security headers and transport controls are verified?

1. **Question** — What is present, and what is not proven?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Transport security, browser policy and deployment boundary.
4. **Detailed Explanation** — HTTPS protects transport; HSTS and CSP reduce downgrade/content risks. Framework redirect does not prove TLS cert or proxy configuration.
5. **How This Project Implements It** — API uses `UseHttpsRedirection`; local Vite serves HTTPS; no explicit HSTS/CSP/security-header middleware found in audit.
6. **Actual Source File and Method References** — `Program.cs`, `CakeStudio_React/vite.config.js`. Snippet: `app.UseHttpsRedirection();`.
7. **Why This Approach Was Selected** — HTTPS is needed for secure browser cookies and API transport.
8. **Alternative Approaches** — Enforce TLS at ingress with HSTS/CSP/security headers and trusted forwarded headers.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — TLS termination at a proxy can cause redirect loops or incorrect scheme inference if forwarded headers aren’t configured.
10. **Follow-Up Questions with Answers** — **Production TLS?** Unverified. **What verify?** External HTTPS, HSTS, secure cookie behavior and proxy scheme forwarding.
11. **Short Interview-Ready Answer** — “The API redirects to HTTPS and Vite uses local HTTPS for cookie testing. Production certificate, HSTS, CSP and reverse-proxy behavior are not present in repository evidence, so I would verify those in deployment.”
