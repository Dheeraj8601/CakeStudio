# Resume bullets

## Five strongest (evidence-based)

1. Implemented a full-stack cake commerce platform with React 19, ASP.NET Core 9, EF Core and SQL Server, spanning catalog, cart, checkout, order management, inventory, reviews and administration.
2. Integrated Stripe Checkout with signed webhook verification, persisted event/provider identifiers, duplicate-event checks and refund synchronization to keep payment and order state aligned.
3. Built cookie-based JWT authentication with refresh-token persistence/rotation, role-based endpoint policies and global CSRF validation for browser state-changing requests.
4. Implemented asynchronous email and delivered-order invoice workflows using Hangfire with SQL Server storage, SMTP delivery logs and Playwright-generated PDF attachments.
5. Added endpoint rate limiting in ASP.NET Core using sliding windows: 5 requests/minute on auth routes and 100 requests/minute on catalog routes, with HTTP 429 and Retry-After responses.

## Ten additional technical achievements

1. Structured backend code into API, Application, Domain, Persistence and Infrastructure projects with interface-driven DI, DTOs, services and repositories.
2. Modeled 20 EF Core entities for users, catalog, orders, payments, refunds, inventory, reviews, audit and delivery data.
3. Configured unique filtered SQL indexes for Stripe session IDs, payment intent IDs, refund IDs and Google identity IDs.
4. Implemented a payment processor factory with COD, card/Stripe and UPI processor registrations.
5. Added catalog filters for search, category, price and rating with sorting and paginated result envelopes.
6. Generated A4 PDF invoices from order/payment/address data and HTML-encoded invoice text before rendering.
7. Implemented admin refund requests and status reconciliation through Stripe refund webhooks.
8. Added a 24-hour hosted cleanup loop to remove expired refresh-token rows.
9. Built reusable React API, auth/cart contexts and catalog/cart/filter hooks with Axios credential and CSRF-header handling.
10. Added structured exception-to-HTTP mapping and Serilog console/daily-file sinks.

## Testing and deployment bullets

Do not claim a test pass rate or coverage now. Repository evidence is seven auth-service unit facts; execution status is unavailable. Do not claim cloud deployment or CI/CD from this repository. No workflow or hosting configuration is present.

## Three project descriptions

**Full-stack:** Built CakeStudio, a React and ASP.NET Core 9 e-commerce application with SQL Server persistence, customer/admin workflows, cart and checkout, order/inventory management, and Stripe payment processing.

**Backend:** Developed a layered ASP.NET Core API using EF Core and SQL Server, with refresh-token authentication, CSRF controls, Stripe webhooks/refunds, Hangfire email jobs, PDF invoice generation, and admin operations.

**Security/payments:** Implemented cookie-carried JWT auth and antiforgery validation alongside Stripe Checkout, signed webhook handling, payment event persistence, and sliding-window request limits for authentication and catalog endpoints.

## LinkedIn summary

CakeStudio is a full-stack bakery commerce project built with React, ASP.NET Core 9, EF Core and SQL Server. It includes catalog and cart experiences, customer and admin order workflows, Stripe Checkout with signed webhook processing, cookie-based authentication with CSRF protection, background email delivery through Hangfire, and Playwright-based PDF invoices. The repository includes seven auth-service unit tests; production performance and deployment metrics have not been measured.
