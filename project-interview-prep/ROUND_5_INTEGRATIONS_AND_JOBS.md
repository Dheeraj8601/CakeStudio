# Round 5 — Stripe, background jobs and integrations

## R61. Trace a Stripe checkout session from API to provider.

1. **Question** — What happens when the client asks for a card payment session?
2. **Difficulty** — Senior.
3. **Technical Concept** — External payment orchestration.
4. **Detailed Explanation** — Server validates local order and payment eligibility, constructs provider request, persists provider identifiers, and returns redirect/session data. A provider call cannot be committed atomically with SQL.
5. **How This Project Implements It** — `PaymentController.CreateSession` calls `PaymentService.CreateSessionAsync`; service checks order/payment method/paid state, reuses open session when possible, otherwise creates one.
6. **Actual Source File and Method References** — `PaymentController.CreateSession`, `PaymentService.CreateSessionAsync`. Snippet: `if (existingSession.Status == "open") return new PaymentSessionResponseDto { SessionId = existingSession.Id, CheckoutUrl = existingSession.Url };`.
7. **Why This Approach Was Selected** — Reuse of an open session reduces duplicate checkout sessions for repeat clicks.
8. **Alternative Approaches** — Idempotency key per order, provider session expiry worker, or checkout orchestration service.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Stripe API can create a session while local persistence fails; retry must reconcile via idempotency key or provider lookup.
10. **Follow-Up Questions with Answers** — **Test mode?** README says portfolio uses Stripe Test Mode. **Does create-session require auth?** Controller action is `[AllowAnonymous]`; service must enforce order ownership/token capability.
11. **Short Interview-Ready Answer** — “The payment service validates the order and card method, avoids already-paid orders, reuses an open Stripe session, and creates a new session otherwise. The call is external to the DB transaction, so retries and ownership checks deserve explicit integration tests.”

## R62. Why is the browser success redirect not authoritative?

1. **Question** — Which source determines payment success?
2. **Difficulty** — Senior.
3. **Technical Concept** — Trusted asynchronous callback versus client assertion.
4. **Detailed Explanation** — A browser can be closed, redirected, or manipulated. Provider-signed webhook is server-to-server evidence and can be retried independently of client navigation.
5. **How This Project Implements It** — Stripe webhook handles CheckoutSessionCompleted only when session payment status is paid; `PaymentService.PaymentSuccessAsync` updates local records.
6. **Actual Source File and Method References** — `StripeWebhookController.Webhook`. Snippet: `if (session != null && session.PaymentStatus == "paid") await _paymentService.PaymentSuccessAsync(stripeEvent.Id, session.Id);`.
7. **Why This Approach Was Selected** — Provider event is a stronger authority than redirect query parameters.
8. **Alternative Approaches** — Server-side retrieve session on success redirect as secondary verification, plus webhook as durable source.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Success page may render before webhook arrives; UI must show pending and poll/query order status instead of asserting paid.
10. **Follow-Up Questions with Answers** — **What if webhook delayed?** Show pending and retry status retrieval. **What if event arrives before redirect?** Webhook state should still be correct and UI reads current state.
11. **Short Interview-Ready Answer** — “The frontend return is a user experience signal; the signed webhook is the payment-state authority. A delayed webhook means the success page should tolerate a pending state and fetch local order status.”

## R63. How are payment failures and expired sessions handled?

1. **Question** — Which provider events represent non-success paths?
2. **Difficulty** — Senior.
3. **Technical Concept** — State reconciliation for asynchronous failure.
4. **Detailed Explanation** — Payment can fail, expire or remain pending. State transitions should be monotonic or explicitly allow retry; failure messages need sanitization.
5. **How This Project Implements It** — Webhook switch handles PaymentIntentPaymentFailed and CheckoutSessionExpired; service receives provider IDs and error message/session ID.
6. **Actual Source File and Method References** — `StripeWebhookController.Webhook`, `PaymentService.PaymentFailedAsync`, `CheckoutExpiredAsync`. Snippet: `case EventTypes.CheckoutSessionExpired:`.
7. **Why This Approach Was Selected** — Explicit event types let local orders reflect provider lifecycle.
8. **Alternative Approaches** — Reconcile scheduled pending rows against Stripe, or keep event log and derive projection.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Events may arrive out of order; a late failure should not downgrade a paid order without checking current state/provider object.
10. **Follow-Up Questions with Answers** — **Normalize statuses?** Define canonical transition table. **What error to expose?** Avoid raw provider error details without review.
11. **Short Interview-Ready Answer** — “The webhook handles failed intents and expired Checkout sessions, in addition to paid completion. I’d make transitions idempotent and guard against out-of-order events by checking current state and provider timestamps.”

## R64. How is refund authorization and synchronization designed?

1. **Question** — Trace an admin refund request through completion.
2. **Difficulty** — Senior.
3. **Technical Concept** — Privileged command plus asynchronous provider reconciliation.
4. **Detailed Explanation** — Admin initiates refund, provider returns an operation, local system records requested amount/reason and later reconciles final status via webhook. Amount caps and cumulative refunds are critical.
5. **How This Project Implements It** — Refund endpoint has Admin role; PaymentService calls Stripe refund API; refund.updated webhook maps succeeded/failed/canceled to local states; `PaymentRefund` stores request.
6. **Actual Source File and Method References** — `PaymentController.RefundPayment`, `PaymentService.RefundAsync`, `ProcessRefundWebhookAsync`. Snippet: `[Authorize(Roles = "Admin")]`.
7. **Why This Approach Was Selected** — Admin-only initiation limits authority; webhook reflects provider outcome instead of assuming request success.
8. **Alternative Approaches** — Approval workflow, refund ledger events, idempotency token and reconciliation job.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Two admins can concurrently refund above captured amount unless cumulative successful/pending refund amounts are checked atomically.
10. **Follow-Up Questions with Answers** — **Partial refunds?** DTO and service accept amount; verify currency/minor-unit rounding and remaining refundable amount. **Audit?** PaymentAudit/PaymentRefund records exist; test link to actor.
11. **Short Interview-Ready Answer** — “Only Admin can request refund; the provider operation is recorded, then a signed Stripe refund event updates local status. I’d test concurrent refund limits and verify amount rounding, ownership and audit association.”

## R65. What does minor-unit conversion protect?

1. **Question** — Why convert decimal amounts before sending Stripe amounts?
2. **Difficulty** — Senior.
3. **Technical Concept** — Currency precision and integer minor units.
4. **Detailed Explanation** — Payment APIs commonly represent amount as integer minor units to avoid binary floating-point currency errors. Currency exponents vary; hard-coded ×100 is not universal.
5. **How This Project Implements It** — `PaymentService.ToMinorUnits` multiplies decimal by 100, rounds away from zero, and uses checked conversion.
6. **Actual Source File and Method References** — `PaymentService.ToMinorUnits`. Snippet: `Math.Round(amount * 100m, 0, MidpointRounding.AwayFromZero)`.
7. **Why This Approach Was Selected** — Current payment currency default is INR and conversion follows two-decimal minor units.
8. **Alternative Approaches** — Currency metadata table with exponent and decimal arithmetic/explicit validation.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Zero-decimal currencies or amounts with fractions beyond supported precision require different exponent/rounding rules.
10. **Follow-Up Questions with Answers** — **Why `checked`?** Detect long overflow rather than wrap. **Can total be negative?** Add explicit domain validation before conversion.
11. **Short Interview-Ready Answer** — “The service rounds decimal rupees to integer paise using away-from-zero rounding and checked conversion. That fits current INR assumptions, but a multi-currency app should use each currency’s exponent and reject invalid negative amounts.”

## R66. How does payment session reuse help, and what race remains?

1. **Question** — Can two concurrent create-session requests still create duplicates?
2. **Difficulty** — Staff.
3. **Technical Concept** — Idempotency and check-then-create race.
4. **Detailed Explanation** — Read-existing then call-create is not atomic; parallel requests can both see no session. Provider idempotency keys or local unique request claims are needed.
5. **How This Project Implements It** — Service retrieves existing stored session ID and returns it if Stripe says open; unique filtered session index protects duplicate stored IDs.
6. **Actual Source File and Method References** — `PaymentService.CreateSessionAsync`, `CakeStudioDbContext` payment index. Snippet: `var existingPayment = await _context.Payments.FirstOrDefaultAsync(x => x.OrderId == order.Id);`.
7. **Why This Approach Was Selected** — Reusing open sessions handles sequential duplicate clicks.
8. **Alternative Approaches** — Stripe idempotency key derived from order/payment attempt and DB concurrency token.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Two requests can both create separate Stripe sessions; unique index on session ID does not enforce one payment row per order if schema/flow allows race.
10. **Follow-Up Questions with Answers** — **How reproduce?** Parallel test with provider client stub/barrier. **How resolve?** Serialize per order or idempotency key and unique order-payment constraint.
11. **Short Interview-Ready Answer** — “Session reuse avoids sequential duplicates, but the lookup-then-create path can race. I’d use a provider idempotency key and database uniqueness/concurrency control per order, then verify with concurrent requests.”

## R67. How does Hangfire fit into the application?

1. **Question** — Describe the queue and worker topology shown in source.
2. **Difficulty** — Senior.
3. **Technical Concept** — Durable job storage and worker execution.
4. **Detailed Explanation** — Producers enqueue serialized job identity/arguments; storage holds state; worker executes and records success/failure/retry. Worker process lifecycle and dependency scope matter.
5. **How This Project Implements It** — Hangfire uses SQL Server storage and `AddHangfireServer()` in the API host; services enqueue email jobs through `IBackgroundJobClient`.
6. **Actual Source File and Method References** — `Program.cs`, `AuthService`, `OrderService`, `EmailBackgroundJob`. Snippet: `builder.Services.AddHangfireServer();`.
7. **Why This Approach Was Selected** — Email leaves the HTTP request path and can survive process restart when job storage persists.
8. **Alternative Approaches** — Separate worker service, Azure Queue/Service Bus, RabbitMQ, or transactional outbox publisher.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If enqueue happens after DB save and enqueue fails, user/order remains committed but notification is absent.
10. **Follow-Up Questions with Answers** — **Separate worker?** Not evidenced; server starts in API process. **Job arguments?** Keep small and pass IDs rather than sensitive payloads.
11. **Short Interview-Ready Answer** — “Hangfire persists jobs in SQL Server and starts workers inside the API host. This decouples email latency from requests, but a separate worker and outbox would improve scaling and guarantee scheduling alongside database commits.”

## R68. How is delivered invoice email made retry-aware?

1. **Question** — What does `DeliveredOrderEmailJob.SendAsync` check?
2. **Difficulty** — Senior.
3. **Technical Concept** — Idempotent background job and delivery ledger.
4. **Detailed Explanation** — Jobs can execute more than once. A durable sent marker can skip already successful work, but send/mark are separate external/local operations and still have a duplicate window.
5. **How This Project Implements It** — Job looks up EmailDeliveryLog for order/email type, skips when SentAt set, verifies delivered status/address, generates PDF, sends SMTP, then records SentAt.
6. **Actual Source File and Method References** — `DeliveredOrderEmailJob.SendAsync`. Snippet: `if (existingLog?.SentAt != null) return;`.
7. **Why This Approach Was Selected** — It suppresses repeated sends after a completed job retry.
8. **Alternative Approaches** — Provider idempotency/message ID, outbox with state machine, or at-least-once delivery with duplicate-tolerant email UX.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — SMTP send succeeds but DB `SentAt` save fails; retry sends a duplicate email.
10. **Follow-Up Questions with Answers** — **Can SMTP guarantee exactly once?** Generally no. **Hardening?** Stable Message-ID, sent status transition and observability; still describe at-least-once semantics.
11. **Short Interview-Ready Answer** — “The job tracks delivery per order and email type and skips a previously successful send. There remains a send-success/DB-save failure window, so I’d call it duplicate-reducing rather than exactly-once delivery.”

## R69. What happens if a delivered email job runs too early?

1. **Question** — How does job validate order status and recipient?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Preconditions for deferred work.
4. **Detailed Explanation** — Job arguments may be queued before state is final; worker should reload authoritative data and validate all preconditions at execution time.
5. **How This Project Implements It** — Job loads order/address/user, requires Delivered status, chooses address email then account email, and throws domain exceptions if missing.
6. **Actual Source File and Method References** — `DeliveredOrderEmailJob.SendAsync`. Snippet: `if (!order.OrderStatus.Equals("Delivered", StringComparison.OrdinalIgnoreCase)) throw new BadRequestException(...)`.
7. **Why This Approach Was Selected** — Deferred execution must not assume the state observed by enqueueing request is unchanged.
8. **Alternative Approaches** — Schedule only on committed transition via outbox and mark job type/version.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If case/status values diverge or email is absent, Hangfire may repeatedly retry a permanently invalid job.
10. **Follow-Up Questions with Answers** — **Retry policy?** Hangfire defaults/package behavior exists but repo-specific config is not shown. **How avoid endless retries?** Classify permanent failures and alert/dead-letter.
11. **Short Interview-Ready Answer** — “The job reloads the order and checks Delivered status at execution, then chooses delivery-address email or account email. Permanent precondition failures need explicit retry classification so the queue does not loop without a useful alert.”

## R70. How is invoice PDF generated?

1. **Question** — Explain the rendering pipeline and resource implications.
2. **Difficulty** — Senior.
3. **Technical Concept** — HTML-to-PDF headless browser rendering.
4. **Detailed Explanation** — Load a stable data snapshot, create trusted HTML, render in headless Chromium, produce bytes, dispose browser/page. Browser startup costs CPU/memory; concurrency should be bounded.
5. **How This Project Implements It** — InvoiceService loads graph, maps DTO, builds HTML, launches Playwright Chromium headless, sets content and calls A4 PDF.
6. **Actual Source File and Method References** — `InvoiceService.GenerateInvoiceAsync`. Snippet: `await playwright.Chromium.LaunchAsync(new BrowserTypeLaunchOptions { Headless = true })`.
7. **Why This Approach Was Selected** — HTML/CSS enables styled invoices using familiar layout tools.
8. **Alternative Approaches** — Dedicated PDF library, preinstalled worker image, shared browser pool, external document service.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Missing browser binaries or concurrent Chromium launches can fail/exhaust process memory; local package reference alone does not prove deployed runtime support.
10. **Follow-Up Questions with Answers** — **Injection?** Dynamic text uses `WebUtility.HtmlEncode`; inspect every inserted value. **Performance measured?** No PDF duration or memory data exists.
11. **Short Interview-Ready Answer** — “The service builds invoice HTML from order data, HTML-encodes fields and renders A4 PDF with a headless Playwright Chromium instance. I’d move rendering to a bounded worker and measure cold-start, memory and failure rate.”

## R71. How does invoice download authorization work?

1. **Question** — What prevents users downloading another customer’s invoice?
2. **Difficulty** — Senior.
3. **Technical Concept** — Resource authorization and output eligibility.
4. **Detailed Explanation** — Authenticate caller, load minimal resource ownership/status fields, authorize owner or admin, enforce lifecycle eligibility, then generate file.
5. **How This Project Implements It** — InvoiceController requires `[Authorize]`, loads order projection, compares owner unless Admin, and requires Delivered before invoking renderer.
6. **Actual Source File and Method References** — `InvoiceController.DownloadInvoice`. Snippet: `[Authorize]`.
7. **Why This Approach Was Selected** — Invoice exposes personal address and payment details; ownership and delivery state gate access.
8. **Alternative Approaches** — Authorization handler, signed short-lived download URL, or pre-generated private object storage link.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Order can change status after check; read and generation are close in time, but PDF data may change independently.
10. **Follow-Up Questions with Answers** — **Could ID enumeration leak?** Controller returns 404 for missing and 403 for foreign order; consider consistent concealment. **Admin?** Role can access eligible delivered invoice.
11. **Short Interview-Ready Answer** — “The endpoint requires authentication, checks that the caller owns the order or is Admin, then only generates an invoice for Delivered orders. These checks happen before the expensive browser render.”

## R72. How does SMTP delivery work?

1. **Question** — What transport and attachment behavior are implemented?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — SMTP client lifecycle and MIME construction.
4. **Detailed Explanation** — Build MIME message, connect with TLS, authenticate, send, disconnect. Credentials and recipient data require safe configuration and logs.
5. **How This Project Implements It** — MailKit `SmtpClient` uses `SecureSocketOptions.StartTls`; builds to/cc/bcc and optional attachments; logs success/failure.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/EmailService.cs`, `SendEmailAsync`. Snippet: `await smtp.ConnectAsync(settings["Host"], Convert.ToInt32(settings["Port"]), SecureSocketOptions.StartTls);`.
7. **Why This Approach Was Selected** — MailKit supports asynchronous SMTP and MIME attachments.
8. **Alternative Approaches** — Transactional email provider API, managed cloud email, pooled SMTP connection service.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Bad port/config or SMTP timeout throws; Hangfire retry may duplicate a message after provider accepted it.
10. **Follow-Up Questions with Answers** — **Are credentials in repo?** Do not expose; source reads config. **How monitor?** Delivery logs exist for delivered invoice type, not necessarily every email type.
11. **Short Interview-Ready Answer** — “EmailService constructs a MIME message, connects via STARTTLS, authenticates from configuration, sends, and disconnects in `finally`. Failures are logged and rethrown for job retry; delivery is not exactly-once.”

## R73. How is Google sign-in validated?

1. **Question** — Does the backend trust a frontend-supplied Google identity blindly?
2. **Difficulty** — Senior.
3. **Technical Concept** — Federated token validation and audience.
4. **Detailed Explanation** — Backend validates signature, issuer, audience, expiry and claims of an identity token before mapping user. Client-provided email alone is not proof.
5. **How This Project Implements It** — `AuthService.GoogleLoginAsync` uses `GoogleJsonWebSignature.ValidateAsync` with validation settings, then maps/loads user and issues app tokens.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/AuthService.cs`, `GoogleLoginAsync`. Snippet: `await GoogleJsonWebSignature.ValidateAsync(...)`.
7. **Why This Approach Was Selected** — Google’s library handles provider signature/claim validation rather than custom JWT parsing.
8. **Alternative Approaches** — ASP.NET external auth middleware/OpenID Connect authorization code flow.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Wrong configured client ID/audience should reject; unique filtered GoogleId index prevents duplicate identity records.
10. **Follow-Up Questions with Answers** — **What about account-linking collision?** Define email verification and merge policy. **Config verified?** Key presence is not equivalent to deployed client ID correctness.
11. **Short Interview-Ready Answer** — “The backend validates Google’s signed ID token through Google’s library, then maps it to a local user and issues CakeStudio tokens. I’d test invalid audience, expired token and account-link collision paths.”

## R74. Why persist payment audit/refund data separately?

1. **Question** — Why not store only a single payment status?
2. **Difficulty** — Senior.
3. **Technical Concept** — Current state versus financial event history.
4. **Detailed Explanation** — A current status is a projection; audit/refund rows preserve requests, amounts, actors and provider outcomes for reconciliation.
5. **How This Project Implements It** — Payment, PaymentAudit, PaymentRefund and StripeWebhookEvent entities exist; refund history query returns status/reason/provider ID/timestamps.
6. **Actual Source File and Method References** — `OrderRepository.GetRefundHistoryAsync`, `PaymentService`. Snippet: `OrderByDescending(x => x.RequestedAt).Select(x => new RefundHistoryDto { Amount = x.Amount, Status = x.RefundStatus, ... })`.
7. **Why This Approach Was Selected** — Refunds can be partial and asynchronous, so one enum on Payment loses detail.
8. **Alternative Approaches** — Append-only financial ledger/event sourcing or provider reconciliation snapshots.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Provider refund status can change after initial request; local history must process updates idempotently.
10. **Follow-Up Questions with Answers** — **Is ledger balanced?** No accounting ledger evidence. **How reconcile?** Periodic provider/local report comparison with alerts.
11. **Short Interview-Ready Answer** — “The system stores refund records and webhook events separately from the payment’s current state, so partial refunds and provider status changes can be represented. I’d add reconciliation reporting before making accounting-grade claims.”

## R75. What integrations are actually present?

1. **Question** — Separate dependencies from runtime integrations.
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Evidence-based integration inventory.
4. **Detailed Explanation** — A package reference alone is not proof of use; active code must call it and config must wire runtime behavior.
5. **How This Project Implements It** — Stripe.net in PaymentService/webhook; Google auth library in AuthService; MailKit in EmailService; Hangfire in Program/jobs; Playwright in InvoiceService.
6. **Actual Source File and Method References** — Those classes plus API csproj. Snippet: `using Stripe;` in payment/webhook services.
7. **Why This Approach Was Selected** — These providers cover payment, identity, asynchronous email and PDF output.
8. **Alternative Approaches** — Provider-agnostic abstractions or managed services, evaluated against operational and cost requirements.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Playwright package exists and is used to render invoice PDFs, but there is no browser test suite evidenced.
10. **Follow-Up Questions with Answers** — **Any real payment?** README says Stripe test mode. **Cloud email provider?** SMTP configured via MailKit, provider identity not verified.
11. **Short Interview-Ready Answer** — “The runtime integrations are Stripe, Google token validation, SMTP via MailKit, SQL-backed Hangfire, and Playwright for invoice PDFs. I distinguish those from packages that are merely referenced and don’t claim production provider deployment.”
