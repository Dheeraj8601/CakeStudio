# Security and performance analysis

## Implemented controls

- JWT bearer validation checks issuer, audience, expiry and signing key in `Program.cs`; token extraction reads an `access_token` cookie.
- Cookie service creates/deletes access and refresh cookies with HttpOnly/Secure and SameSite settings. Frontend sends credentials with Axios.
- Global `AutoValidateAntiforgeryTokenAttribute` uses `X-CSRF-TOKEN`; Stripe webhook explicitly bypasses browser antiforgery and validates Stripe signature with `EventUtility.ConstructEvent`.
- Role checks exist for several admin and customer endpoints; invoice download checks order ownership or Admin role.
- HTTPS redirection, credentialed CORS restricted to `https://localhost:5173`, and per-IP sliding-window rate policies are configured. Auth policy is 5 requests/minute with six segments; catalog API policy is 100/minute with six segments, no queue. Rejections return 429 and Retry-After when available.
- EF parameterization protects normal LINQ query paths from SQL injection; no raw SQL evidence was reviewed.
- Known API exceptions map to stable JSON/status codes, and unhandled errors are logged without returning exception details to clients.
- Stripe checkout/payment/refund identifiers have unique filtered indexes. Webhook event IDs are persisted/checked in payment service paths.

## Risks and unverified controls

- `PasswordService.HashPassword` is deterministic unsalted SHA-256. This is not a password-storage KDF and is a material weakness. Do not describe password hashing as secure; migrate to a salted adaptive password hasher (ASP.NET Identity, Argon2id, bcrypt or PBKDF2 with suitable parameters) and test migration/verification.
- Authorization is inconsistent. `OrderController` has a commented class-level Customer role attribute; several other controllers show commented admin attributes (e.g. Cake, Category, User, Review). Verify every route before treating RBAC as complete. Some payment endpoints are `[AllowAnonymous]`; validate ownership/authorization within service logic.
- Rate limiting uses in-memory framework limiters partitioned by `RemoteIpAddress`. Multi-instance coordination and trusted proxy IP configuration are not evidenced; IP controls can be bypassed/misapplied behind proxies.
- Hangfire dashboard is mapped at `/hangfire`; no dashboard authorization configuration is visible in `Program.cs`. Verify access control before production use.
- JWT signing configuration is null-forgiven at startup; secret strength/rotation and environment-specific secret stores are unverified. Secret values are intentionally omitted.
- CORS is fixed to localhost:5173 in source; production origin setup is not evidenced. HTTPS redirect exists, but external TLS termination/HSTS/security headers are not evidenced.
- File upload validation, size limits, content-type inspection and storage security need review in `FileUploadService`/helper before asserting safe upload handling.
- Dependency vulnerability scan evidence is absent. Package versions are not a vulnerability assessment.

## Performance evidence

Catalog/order query code has filtering, sorting, pagination, selective includes, and `AsNoTracking` in some read paths. The four explicit indexes are unique provider/auth identifiers, not broad catalog/order indexes. No benchmark, SQL execution plan, cache, latency, throughput, bundle-size or Lighthouse evidence exists. No performance gain should be claimed.

## Suggested measurements

Benchmark catalog and paged admin-order endpoints with representative SQL Server data and execution plans; measure p50/p95/p99 and query duration before/after proposed indexes. Run Lighthouse against a deployed frontend and retain JSON/HTML reports. Measure production API latency and errors with telemetry once deployed. Do not run load or production tests as part of this repository audit.
