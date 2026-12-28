# Interview preparation

## Two-minute architecture explanation

“I built CakeStudio as a React/Vite storefront backed by an ASP.NET Core 9 API and SQL Server. The API controllers use Application contracts/DTOs and Infrastructure services and repositories over EF Core. On the client, shared Axios configuration carries cookies and adds the antiforgery request header; React contexts and hooks handle auth, cart and catalog state. The main end-to-end path is checkout: order/payment data is stored, card payments use Stripe Checkout, and a signed Stripe webhook updates state. Email work is queued with Hangfire, and delivered orders can receive a server-rendered PDF invoice. I also configured sliding-window limits on auth and catalog routes. I would describe the architecture as layered, not strict Clean Architecture: several infrastructure services directly use the EF context. I have not collected production traffic, latency, coverage or deployment metrics.”

## Likely questions and grounded answers

**Why use a webhook for payment status?** Browser redirects are not a trusted source of payment truth. Stripe signature verification validates server-to-server event origin; payment state updates from event types, and stored event identifiers support duplicate detection. Explain retry behavior and event ordering only after checking the complete implementation and exercising it.

**How do cookies and CSRF work together?** The API extracts JWT from an HttpOnly cookie, preventing ordinary JS reads. Because browsers attach cookies automatically, a global antiforgery filter requires a request token header for state-changing browser calls. The Stripe webhook is exempt from browser CSRF and instead verifies Stripe's signature.

**How does the payment abstraction work?** `IPaymentProcessor` implementations are registered for COD, Stripe/card, and UPI. `PaymentProcessorFactory` selects by payment method. Stripe Checkout session creation and webhook state are handled in `PaymentService`, rather than the processor doing a synchronous charge.

**How are email and PDF work processed?** Hangfire is configured with SQL Server storage and an in-process server; services enqueue email/invoice jobs. `InvoiceService` loads related data and uses headless Playwright Chromium to render HTML as A4 PDF. Discuss process memory, browser installation, job retry and dashboard security as operational considerations.

**What would you improve first?** Replace deterministic unsalted SHA-256 password storage with a standard salted adaptive hasher; inspect/fix authorization on every route; protect the Hangfire dashboard; add integration tests around CSRF/auth/payment ownership and webhook idempotency; add migrations and CI; then collect performance/availability measurements.

**What do you know about performance?** Catalog and admin-order paths include filters, sort and Skip/Take paging; some read queries use `AsNoTracking`. Four explicit unique filtered indexes are defined for provider/user identity IDs. No benchmark or execution plan is recorded, so there is no defensible speedup percentage.

**What evidence supports individual ownership?** 60 reachable commits, with 59 attributed to one Git author identity and one to a matching name/noreply identity; history includes feature commits and merge commits. State “I developed” only for work you can personally defend; repository history is supporting evidence, not proof of every line authored.

## Interview cautions

Do not call the password storage secure, claim comprehensive RBAC, claim browser E2E coverage because Playwright is referenced, or give test coverage, API pass rates, user impact, uptime, latency, deployment, or performance gains without fresh evidence.
