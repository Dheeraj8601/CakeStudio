# Development analysis

## Features and engineering value

| Feature | Problem and implementation | Challenge / value |
|---|---|---|
| Authentication | `AuthController` and `AuthService` implement registration, login, refresh/logout, Google token validation, recovery, password change OTP, and current-user endpoints. Cookie behavior is in `AuthCookieService`; JWT is read from `access_token`. | Coordinates cookies, token persistence/rotation, roles, and recovery. Security is mixed: SHA-256 password hashing is not suitable password storage. |
| Catalog and shopping | Cake/catalog services support search, category/price/rating filters, sorting, featured cakes, cart operations, and guest-facing flows. React organizes pages, contexts, hooks and a shared API client. | Supports public browsing and authenticated customer actions; relevant list endpoints use pagination. |
| Checkout, orders and payments | `OrderService`, `PaymentService`, processor implementations and factory support order creation, COD/card/UPI abstraction, Stripe Checkout, webhook status synchronization and admin refunds. | Avoids reusing active checkout sessions and uses provider references plus webhook event records. No benchmark exists. |
| Inventory and order lifecycle | Inventory service/repository records stock transactions, low-stock views and adjustments; order status changes can trigger delivery email work. | Couples fulfillment state and stock with customer communication. Concurrency guarantees should be reviewed before claiming oversell prevention. |
| Invoice and email | `InvoiceService` loads order details with no-tracking/includes, HTML-encodes text fields, renders A4 PDF through headless Playwright. `DeliveredOrderEmailJob` attaches the PDF and tracks delivery in `EmailDeliveryLog`. | Bridges persistence, browser rendering and SMTP; delivery log skips repeated successful sends. Retry/operational evidence is not recorded. |
| Admin/customer features | Controllers/services cover user management, cakes/categories, orders, audits, inventory, reviews, addresses and wishlists. | Role-specific workflows exist, but authorization annotations are inconsistent; some admin annotations are commented out. |
| Request protection | Global antiforgery filter, signed webhook validation, rate limiter policies, CORS and HTTPS redirect are configured. | Covers browser and server-to-server security paths. Rate limits are process-local and keyed by remote IP. |

## Design and code quality

- Good seams: interfaces in `Application/Interfaces`, DI registration, DTOs, service/repository split, processor factory, centralized exception middleware.
- EF Core query code includes projection, `AsNoTracking`, includes, conditional filters and pagination in specific paths. Do not generalize to all data access.
- React uses reusable hooks (`useCart`, `useCakeFilters`, `useCakeCatalog`), shared contexts (`AuthContext`, `CartContext`) and an Axios client/interceptors.
- `GlobalExceptionMiddleware` maps known NotFound/BadRequest/Unauthorized exceptions to HTTP responses and masks unknown errors while logging. Stripe webhook catch also writes exception text to console, so observability is not uniformly structured.
- DTOs and `[ApiController]` support request handling; no comprehensive validation inventory or API test suite exists.
- Commit history shows iterative feature work and PR merge commits, not a verified team size or deployment lifecycle.

## Counts usable with scope labels

- 23 controller files (includes WeatherForecast template controller).
- 86 HTTP action attributes across API controllers; not count of tested or externally reachable production APIs.
- 20 EF DbSets and 20 entity files.
- 20 React page directories, 253 JSX source files under `src` (includes components), and 26 JavaScript source files under `src`.
- 7 unit test facts in 1 C# test source file.

## Candidate achievement language

Use the verified mechanism as the achievement; attach a measured outcome only after collecting runtime evidence. Example: “Implemented Stripe Checkout and signed webhook processing with persisted provider identifiers and duplicate-event checks to synchronize payment and order state.” Avoid “improved checkout reliability by X%” absent production or benchmark data.
