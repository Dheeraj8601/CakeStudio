# Technical architecture

## System shape

`CakeStudio_React` is a browser client that uses an Axios instance in `src/services/Service.js` with `withCredentials: true`; it calls the ASP.NET Core API over HTTPS. The API configures a fixed CORS origin (`https://localhost:5173`) with credentials, HTTPS redirection, authentication, authorization, antiforgery, rate limiting, controllers, and Hangfire. Controllers generally delegate to application interfaces implemented in Infrastructure. Infrastructure services/repositories use `CakeStudioDbContext` and SQL Server; selected operations call Stripe, Google identity validation, SMTP, or Playwright Chromium.

```text
React + Vite (HTTPS dev port 5173)
  -> Axios / REST + cookies + X-CSRF-TOKEN
ASP.NET Core API (Controllers, middleware, DI)
  -> Application contracts and DTOs
Infrastructure services / repositories
  -> EF Core DbContext -> SQL Server
  -> Stripe / Google validation / SMTP / Hangfire / Playwright
```

## Layering and patterns

The code separates API controllers, Application DTOs/interfaces, Persistence entities/context, and Infrastructure implementations. `DependencyInjection.AddInfrastructure` registers service and repository contracts. The code demonstrates service and repository patterns, constructor injection, DTO boundaries, a payment processor interface plus factory, and a hosted background service. This is layered architecture with some Clean Architecture-like dependency direction, but the API and Infrastructure directly reference the Persistence context/entities in multiple services; it is not strict Clean Architecture. SOLID is partially supported by interface boundaries and processor implementations, but cannot be certified from structure alone.

## Persistence model

`CakeStudioDbContext` declares 20 DbSets/entities: Address, AuditLog, Cake, Cart, CartItem, Category, EmailDeliveryLog, InventoryTransaction, Order, OrderItem, PasswordChangeOtp, PasswordResetToken, Payment, PaymentAudit, PaymentRefund, RefreshToken, Review, StripeWebhookEvent, User, and Wishlist. `OnModelCreating` maps foreign-key relationships, one-to-one user/cart and order/payment associations, and defaults. Four explicit indexes are visible: unique filtered indexes for Payment.StripeCheckoutSessionId, Payment.StripePaymentIntentId, PaymentRefund.StripeRefundId, and User.GoogleId. There is no EF migrations directory in the source tree, so schema evolution/deployment procedure is not evidenced.

## HTTP/API surface

There are 23 controller source files, including a template WeatherForecast controller. 86 HTTP action attributes are present across them (a source-level count, not 86 independently tested routes). Functional areas include auth, catalog/cakes/categories, cart, checkout/orders, payments/webhooks/invoices, inventory, address, review, wishlist, users, contact, admin and audit. Swagger is registered and enabled only in Development. Request DTOs and `[ApiController]` are used, but validation coverage and consistent authorization require endpoint-by-endpoint review.

## Synchronous and asynchronous paths

HTTP requests execute controller/service logic and EF queries. Stripe Checkout operations and SMTP calls are asynchronous. Stripe sends separate server-to-server webhook requests; the handler verifies the signature then updates payment/order state. Hangfire stores jobs in SQL Server and runs a server in process; email and delivered-order invoice-email work are enqueued. A hosted service separately deletes expired refresh tokens once per 24-hour loop. No evidence establishes a separately scaled worker or durable production deployment.

## Configuration and deployment

`Program.cs` reads SQL Server, Stripe, and JWT settings through configuration, registers SMTP consumers through `IConfiguration`, and writes Serilog to console and daily files. `appsettings.json` exists, but this report intentionally does not reproduce its values. Vite Basic SSL enables local frontend HTTPS. No workflow files exist under the otherwise-empty `.github/workflows` directory. README has local run instructions but says frontend/API demo “Coming soon”; hosting, domains, TLS termination, production secrets, database provisioning, environments, and successful deploys are unverified.

## Interview-worthy decisions

1. Separate Stripe webhook verification and payment state updates from the browser return path; persist provider identifiers and webhook event IDs to guard duplicate processing.
2. Use cookie-carried JWT access/refresh credentials and antiforgery tokens; explain the browser CSRF threat model and cookie settings.
3. Abstract COD/card/UPI payment handlers behind `IPaymentProcessor` and a factory; explain how adding a method works and what test seams exist.
4. Queue email work through Hangfire and render invoices on the server using Playwright; discuss operational cost, browser lifecycle, queue retries, and resource limits.
5. Catalog and admin order queries use filtering, sorting, and Skip/Take pagination. No benchmark or broad supporting indexes demonstrate performance impact.

## Evidence paths

`backend/CakeStudio.API/Program.cs`; `backend/CakeStudio.API/Controllers/`; `backend/CakeStudio.API/Middleware/GlobalExceptionMiddleware.cs`; `backend/CakeStudio.Infrastructure/DependencyInjection.cs`; `backend/CakeStudio.Persistence/DbContext/CakeStudioDbContext.cs`; `backend/CakeStudio.Infrastructure/Services/PaymentService.cs`; `backend/CakeStudio.Infrastructure/Services/InvoiceService.cs`; `CakeStudio_React/src/services/Service.js`; `CakeStudio_React/vite.config.js`.
