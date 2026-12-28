# Round 1 — Project introduction, domain and workflows

## R1. What problem does CakeStudio address?

1. **Question** — Introduce the project and user problem.
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Full-stack commerce domain and bounded workflows.
4. **Detailed Explanation** — An online bakery needs a browse-to-order experience plus fulfillment, payment, and customer support data. A project introduction should state users, workflow, stack, and evidence limits.
5. **How This Project Implements It** — React storefront and ASP.NET Core API cover catalog, cart, order, payment, inventory, reviews, wishlist, administration, invoices and email.
6. **Actual Source File and Method References** — `CakeStudio_React/src/App.jsx`, `backend/CakeStudio.API/Program.cs`, controllers. Snippet: `builder.Services.AddDbContext<CakeStudioDbContext>(options => options.UseSqlServer(...));`
7. **Why This Approach Was Selected** — README positions it as an end-to-end portfolio application; this explains the product scope, not a measured business outcome.
8. **Alternative Approaches** — Separate services per business capability, hosted commerce platform, or API-for-frontend. Those add infrastructure or reduce ownership of workflow logic.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Guest checkout must still persist a valid address/order without a user ID; authenticated cart paths use user context.
10. **Follow-Up Questions with Answers** — **Monolith?** Yes, one API process with layered projects; no separate service deployment is evidenced. **Outcome?** No customer, revenue, or conversion metric is recorded.
11. **Short Interview-Ready Answer** — “CakeStudio is a React and ASP.NET Core bakery commerce app. It connects cake discovery and cart flows to order, payment, inventory, admin, and invoice workflows using SQL Server. I can describe the implementation, but I don’t have production usage or business-impact measurements.”

## R2. What are the main user roles and use cases?

1. **Question** — Who uses the system, and what can each do?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Use-case modeling and authorization boundary.
4. **Detailed Explanation** — Customer behavior includes shopping and order access; admin behavior includes operational management. Public browsing and guest checkout are separate from authenticated customer features.
5. **How This Project Implements It** — Role strings include Customer/Admin; controllers expose user, catalog, order, inventory, audit, and payment operations. Authorization annotations are not consistent across every controller.
6. **Actual Source File and Method References** — `AdminOrderController`, `InventoryController`, `WishlistController`, `AuthController.Me`. Snippet: `[Authorize(Roles = "Admin")]`.
7. **Why This Approach Was Selected** — Explicit roles provide a simple fit for the two roles represented in the model.
8. **Alternative Approaches** — Policy/permission-based authorization or resource-based handlers for order ownership and delegated admin capabilities.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — An order ID is not authorization. `InvoiceController.DownloadInvoice` separately compares order user ID or admin role; other routes need equivalent review.
10. **Follow-Up Questions with Answers** — **Is RBAC complete?** Not established; several annotations are commented. **How verify?** Enumerate routes and test anonymous/customer/admin access with API integration tests.
11. **Short Interview-Ready Answer** — “The model has Customer and Admin roles, with public catalog and guest shopping alongside authenticated account features. Admin operations include orders, inventory, audit and refunds. I would describe role support as partial until every route’s effective authorization is tested.”

## R3. Explain the core order lifecycle.

1. **Question** — Trace a customer from cart to delivered order.
2. **Difficulty** — Senior.
3. **Technical Concept** — Multi-step domain workflow and state transitions.
4. **Detailed Explanation** — Checkout validates requested items/address, derives current prices from server-side cake records, persists an order and items, then payment method determines subsequent processing. Fulfillment status changes are operational events.
5. **How This Project Implements It** — `OrderService.CheckoutAsync` builds a pending order; `PaymentService` handles card session/webhook/refund flow; order status can enqueue delivered-order email and invoice work.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/OrderService.cs`, `PaymentService.cs`, `backend/CakeStudio.API/Controllers/OrderController.cs`. Snippet: `OrderStatus = "Pending", PaymentStatus = "Pending"`.
7. **Why This Approach Was Selected** — Persisting order state independently of a browser redirect gives the API a durable workflow record.
8. **Alternative Approaches** — Explicit state machine library, domain events/outbox, or orchestration service. These can formalize transition rules and recovery.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Order creation and payment-session creation are separate operations; a failed Stripe call can leave a pending order requiring retry or cleanup.
10. **Follow-Up Questions with Answers** — **Are transitions centrally enforced?** Some checks exist in services; there is no declared state-machine framework. **Can you claim atomic checkout?** No; trace DB saves and external calls before claiming transaction guarantees.
11. **Short Interview-Ready Answer** — “Checkout creates a pending order from server-side cake prices and order items. COD/card processor behavior then advances payment, while fulfillment status is managed through order operations. Stripe events update payment asynchronously, so the browser redirect is not the authoritative completion signal.”

## R4. How does guest shopping differ from authenticated shopping?

1. **Question** — Explain both cart models and their boundary.
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Anonymous state versus persisted user state.
4. **Detailed Explanation** — Guests need a cart before account creation; signed-in customers can associate cart data with a user. A robust design must reconcile cart contents and revalidate price/availability at checkout.
5. **How This Project Implements It** — React has cart context/hooks and browser-side guest flow; backend `CartController` is Customer-authorized and `CartService` handles persisted cart operations. Checkout DTOs support guest address/order data.
6. **Actual Source File and Method References** — `CakeStudio_React/src/context/CartContext.jsx`, `src/hooks/useCart.js`, `backend/CakeStudio.API/Controllers/CartController.cs`, `OrderService.CheckoutAsync`. Snippet: `[Authorize(Roles = "Customer")]` on cart controller.
7. **Why This Approach Was Selected** — It lets a visitor browse and build a basket without registration, matching the README’s guest-shopping requirement.
8. **Alternative Approaches** — Server-side anonymous cart keyed by signed cookie, or merge guest cart into account after login.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Guest browser storage can be cleared or tampered with; checkout must reload cake prices and validate IDs and quantities server-side.
10. **Follow-Up Questions with Answers** — **Does guest cart persist on server?** Not established; source indicates browser storage for guest and server cart for authenticated customers. **How avoid stale price?** Compute total from DB price, not client-supplied unit price.
11. **Short Interview-Ready Answer** — “Guests use the frontend cart flow without account creation; authenticated customers have API-backed cart endpoints. At checkout, the API should trust the submitted product IDs and quantities, then reload current prices and validate availability rather than trust browser totals.”

## R5. How are cake catalog filters implemented?

1. **Question** — Describe the catalog search and filter path.
2. **Difficulty** — Senior.
3. **Technical Concept** — Composable IQueryable and server-side pagination.
4. **Detailed Explanation** — Compose predicates before materialization so EF can translate them to SQL; order deterministically; count and page results. Sorting/filter semantics matter for stable pagination and database cost.
5. **How This Project Implements It** — `CakeService.GetCatalogAsync` applies availability/deletion, search, categories, price and rating filters, sort switch, `CountAsync`, then `Skip/Take`.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/CakeService.cs`, `GetCatalogAsync`. Snippet: `query.Skip((request.Page - 1) * request.PageSize).Take(request.PageSize).ToListAsync()`.
7. **Why This Approach Was Selected** — Querying at the database avoids loading the entire catalog before filtering and returns page metadata.
8. **Alternative Approaches** — Keyset pagination, full-text search, precomputed rating aggregates or a search index for larger catalogs.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Rating filter uses average rating cast/floor; products without reviews are excluded when rating filter exists. Verify desired UX and SQL translation.
10. **Follow-Up Questions with Answers** — **Count cost?** `CountAsync` adds a query; benchmark at realistic row counts. **Stable page?** Add a unique tie-breaker to sort; concurrent inserts can shift offset pages.
11. **Short Interview-Ready Answer** — “The catalog remains an IQueryable while search, category, price, rating, and sort predicates are composed, then EF executes a count and a Skip/Take page. That avoids materializing the full catalog, but I have no latency benchmark; for large datasets I’d test keyset paging and query plans.”

## R6. What is the domain model at a high level?

1. **Question** — Name the principal entities and relationships.
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Relational domain modeling.
4. **Detailed Explanation** — Users own addresses, cart, orders, reviews and wishlists. Orders contain items and have payment; cakes belong to categories and appear in cart/order/review/inventory records. Payment/refund/webhook records track external money flow.
5. **How This Project Implements It** — EF context defines 20 DbSets and relationship mappings, including one-to-one User-Cart and Order-Payment.
6. **Actual Source File and Method References** — `backend/CakeStudio.Persistence/DbContext/CakeStudioDbContext.cs`. Snippet: `entity.HasOne(d => d.Order).WithOne(p => p.Payment)`.
7. **Why This Approach Was Selected** — The model preserves order/payment and inventory/audit history needed across commerce workflows.
8. **Alternative Approaches** — Separate bounded databases or aggregate-oriented document storage; current relational constraints suit joins and transaction records.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Cake price may later change; order item stores `UnitPrice`, preserving purchase-time price instead of deriving old invoice totals from current cake price.
10. **Follow-Up Questions with Answers** — **How many tables?** 20 entity files/DbSets, though deployed schema may differ. **Migrations?** No migration source was found.
11. **Short Interview-Ready Answer** — “The core graph is User, Cart, Cake/Category, Order/OrderItem, and Payment, with supporting address, inventory, refund, audit, review and webhook records. OrderItem stores its unit price, so historical order totals can survive later catalog price changes.”

## R7. How are order and payment statuses represented?

1. **Question** — Are statuses enums or strings, and what are the implications?
2. **Difficulty** — Senior.
3. **Technical Concept** — State representation and invariant enforcement.
4. **Detailed Explanation** — State fields represent lifecycle stages. Strings are flexible but allow typo/case inconsistencies; enums or constrained values plus transition methods make invariants clearer.
5. **How This Project Implements It** — `OrderStatus` and `PaymentStatus` are string properties initialized to values such as Pending; service code compares values case-insensitively in some places.
6. **Actual Source File and Method References** — `OrderService`, `PaymentService`, `CakeStudioDbContext.OnModelCreating`. Snippet: `entity.Property(e => e.PaymentStatus).HasDefaultValue("Pending");`.
7. **Why This Approach Was Selected** — The existing implementation can represent statuses without schema enum migrations; source does not state the rationale.
8. **Alternative Approaches** — Enum persisted as constrained integer/string, lookup table, or explicit transition aggregate with allowed-transition map.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — `paid`, `Paid`, and `Succeeded` may mean different concepts; refund status normalization maps provider values to local strings and needs exhaustive tests.
10. **Follow-Up Questions with Answers** — **How enforce legal transition?** Centralize transition operations and reject invalid source states. **How handle unknown Stripe status?** Map to Pending/fallback today in refund normalization; alert and preserve provider raw value.
11. **Short Interview-Ready Answer** — “Statuses are persisted as strings and service methods apply the transitions. That is easy to evolve but weaker than a constrained state machine. I’d centralize allowed transitions, define canonical values, and test duplicate/out-of-order provider events.”

## R8. What validation happens at checkout?

1. **Question** — What values should the backend derive and validate?
2. **Difficulty** — Senior.
3. **Technical Concept** — Trust boundaries and domain validation.
4. **Detailed Explanation** — Client input is untrusted. Validate item existence, quantity bounds, availability/stock, address completeness, payment method, ownership, and total using server data. Reject stale or unsupported requests before side effects.
5. **How This Project Implements It** — `OrderService` loads cake rows by submitted IDs and calculates totals with each `cake.Price`; it builds pending orders. Specific full validation coverage must be checked in all branches.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/OrderService.cs`, order builder/`CheckoutAsync`; request DTOs under `Application/DTOs/Order`. Snippet: `total += cake.Price * item.Quantity;`.
7. **Why This Approach Was Selected** — Server-side prices avoid accepting manipulated client totals.
8. **Alternative Approaches** — Dedicated checkout command validator plus domain service; database constraints for stock and uniqueness.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — `First(x => x.Id == item.CakeId)` throws if any submitted cake ID was not loaded; a friendly validation error should replace an unhandled 500 path.
10. **Follow-Up Questions with Answers** — **Can client pass price?** It should not be trusted. **Does source prove stock reservation?** No; inspect inventory update path and concurrency behavior before claiming it.
11. **Short Interview-Ready Answer** — “The order builder loads cakes by ID and calculates totals from database prices. I’d additionally make missing IDs, invalid quantities, unavailable cakes, insufficient stock, and invalid addresses explicit validation errors, then test that no partial order is left behind.”

## R9. Why is purchase-time item price stored?

1. **Question** — Why does `OrderItem` keep `UnitPrice`?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Historical snapshot versus live reference data.
4. **Detailed Explanation** — A catalog price is mutable. Financial and invoice records need a snapshot of the terms accepted at purchase time, while CakeId still links the item to product identity.
5. **How This Project Implements It** — Checkout assigns `UnitPrice = cake.Price`; invoice maps line total as unit price × quantity.
6. **Actual Source File and Method References** — `OrderService` order construction; `InvoiceService.GenerateInvoiceAsync`. Snippet: `UnitPrice = cake.Price`.
7. **Why This Approach Was Selected** — It preserves historical order amounts when catalog prices change.
8. **Alternative Approaches** — Snapshot full product name/description/tax data, or immutable price-version records. Current invoice name appears loaded from current Cake relation.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Renaming a cake after purchase could change invoice item label unless name is also snapshotted.
10. **Follow-Up Questions with Answers** — **What else snapshot?** Name, SKU, tax rate, currency, discount, and address as required by accounting. **Source support?** Only UnitPrice snapshot is clearly visible in checkout mapping.
11. **Short Interview-Ready Answer** — “Order items store unit price at checkout, which protects historical totals from future catalog price edits. I’d also snapshot product description/SKU and tax/discount details if the invoice or audit requirements require immutable purchase terms.”

## R10. What role does inventory play in checkout and fulfillment?

1. **Question** — How does inventory connect to order flow?
2. **Difficulty** — Senior.
3. **Technical Concept** — Inventory ledger and consistency.
4. **Detailed Explanation** — A stock balance and transaction history can support adjustments, low-stock reporting, and order fulfillment. Correct decrementing under concurrent checkout requires atomic conditional updates or locking.
5. **How This Project Implements It** — Inventory service/repository expose add, reduce, history and low-stock operations; `InventoryTransaction` records changes. Order/payment service references inventory operations in payment paths.
6. **Actual Source File and Method References** — `InventoryService`, `InventoryRepository`, `PaymentService`, `InventoryController`. Snippet: `[Authorize(Roles = "Admin")]` on inventory controller.
7. **Why This Approach Was Selected** — A transaction history gives administrators traceability beyond a mutable stock count.
8. **Alternative Approaches** — Append-only stock ledger with derived balance, reservation model with expiry, or SQL atomic decrement with `WHERE Stock >= quantity`.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Two requests can both read sufficient stock before either decrements it; without a database atomic guard, overselling remains possible.
10. **Follow-Up Questions with Answers** — **Is oversell prevention proven?** Not from current evidence. **How test?** Run concurrent checkout attempts against disposable SQL Server and assert final balance plus ledger rows.
11. **Short Interview-Ready Answer** — “The project models inventory adjustments and history, and exposes low-stock operations. I would not claim concurrency-safe stock reservation without an atomic decrement or transaction proof. A next step is a conditional SQL update and a concurrent integration test.”

## R11. What does an audit log contribute?

1. **Question** — Which operational problem does audit logging address?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Change accountability and traceability.
4. **Detailed Explanation** — An audit record can preserve who changed what and when, complementing normal entity state and application logs. It should avoid storing unnecessary secrets or sensitive data.
5. **How This Project Implements It** — `CakeService.CreateAsync` logs a Create action for Cake with ID and selected name, price and stock values through `IAuditService`.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/CakeService.cs`, `CreateAsync`; `AuditService`, `AuditController`. Snippet: `_auditService.LogAsync("Create", "Cake", cake.Id.ToString(), ...)`.
7. **Why This Approach Was Selected** — Service-level audit calls can tie a domain action to the authenticated user context.
8. **Alternative Approaches** — EF interceptors, domain events, database temporal tables, or centralized event/audit pipeline.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If the entity save succeeds and audit save fails separately, the business change may lack its audit record; transaction boundary matters.
10. **Follow-Up Questions with Answers** — **Is all CRUD audited?** Not established; a create-cake path is visible. **How make atomic?** Save entity and audit in one DbContext transaction or outbox.
11. **Short Interview-Ready Answer** — “A cake creation service writes an audit event with the entity ID and selected business fields. That supports traceability, but I’d inventory all mutation paths and ensure the audit write is atomic with the business update.”

## R12. How does wishlist-to-cart work?

1. **Question** — What user workflow does `move-all-to-cart` support?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Cross-aggregate command and partial failure.
4. **Detailed Explanation** — Moving saved items to cart should validate current product availability and decide whether duplicates merge, unavailable items remain saved, and the operation is atomic.
5. **How This Project Implements It** — `WishlistController` exposes a customer-protected `move-all-to-cart` route; `WishlistService` and cart service perform the work.
6. **Actual Source File and Method References** — `backend/CakeStudio.API/Controllers/WishlistController.cs`, `WishlistService`, `CartService`. Snippet: `[HttpPost("move-all-to-cart")]`.
7. **Why This Approach Was Selected** — It reduces repeated customer actions by reusing saved products.
8. **Alternative Approaches** — Return a preview of transferable/unavailable items, or model this as an idempotent command with per-item results.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — A cake can become unavailable after being wishlisted; the command should not silently add it or erase the saved reference.
10. **Follow-Up Questions with Answers** — **Is it atomic?** Verify service code; the controller route alone does not prove it. **How prevent duplicates?** Define a unique cart/cake pair or merge quantity.
11. **Short Interview-Ready Answer** — “Customers can move wishlist items into cart through a dedicated endpoint. The important design questions are availability, duplicate merge behavior and partial failure. I’d return explicit per-item outcomes and test the command against stale wishlist entries.”

## R13. What are the three hardest workflows?

1. **Question** — Rank the project’s most complex end-to-end paths.
2. **Difficulty** — Senior.
3. **Technical Concept** — Cross-layer workflow analysis.
4. **Detailed Explanation** — Complexity arises from multiple persistence steps, external systems, asynchronous callbacks, and security/ownership checks rather than lines of code.
5. **How This Project Implements It** — Strong candidates are checkout + Stripe webhook/refund; auth cookie/refresh/CSRF; delivered order → PDF → Hangfire → SMTP.
6. **Actual Source File and Method References** — `OrderService`, `PaymentService`, `StripeWebhookController`, `AuthController`, `InvoiceService`, `DeliveredOrderEmailJob`. Snippet: `EventUtility.ConstructEvent(json, Request.Headers["Stripe-Signature"], webhookSecret)`.
7. **Why This Approach Was Selected** — These paths span boundaries where retries, trust, and data consistency matter.
8. **Alternative Approaches** — Formal state machine/outbox; centralized auth framework; external document service and separate worker pool.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — External webhook retries after a timeout can repeat a payment event; invoice email may retry after send but before `SentAt` is saved.
10. **Follow-Up Questions with Answers** — **Which needs strongest tests?** Webhook idempotency and checkout concurrency. **What is measured?** Only source counts; runtime reliability is unmeasured.
11. **Short Interview-Ready Answer** — “I focus on checkout/payment, cookie auth, and delivered-order invoice email because each crosses persistence and an external or asynchronous boundary. For each, I explain the trust boundary, retry behavior, and missing integration tests rather than claim measured reliability.”

## R14. What is the project architecture style?

1. **Question** — Is this microservices or Clean Architecture?
2. **Difficulty** — Senior.
3. **Technical Concept** — Deployment boundary versus code layering.
4. **Detailed Explanation** — Multiple projects do not make microservices; independently deployable services and network boundaries do. Clean Architecture constrains dependency direction and isolates domain/application from infrastructure details.
5. **How This Project Implements It** — One ASP.NET Core host references Application, Domain, Infrastructure and Persistence projects. Several infrastructure services directly use `CakeStudioDbContext`.
6. **Actual Source File and Method References** — `backend/CakeStudio.API/CakeStudio.API.csproj`, `Infrastructure/DependencyInjection.cs`. Snippet: `<ProjectReference Include="..\CakeStudio.Infrastructure\CakeStudio.Infrastructure.csproj" />`.
7. **Why This Approach Was Selected** — Layering organizes responsibilities while retaining a single deployable API.
8. **Alternative Approaches** — Strict ports/adapters with persistence behind application-owned ports, or independently deployed bounded services when scaling/ownership justifies it.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Project boundaries can create a false sense of decoupling if Infrastructure and API freely share Persistence entities/context.
10. **Follow-Up Questions with Answers** — **How classify?** Layered modular monolith. **Microservices?** No deployment evidence of separate services.
11. **Short Interview-Ready Answer** — “It is a layered monolith with separate .NET projects, not microservices. Interfaces and DI create some dependency inversion, but direct DbContext use in Infrastructure means I would not call it strict Clean Architecture.”

## R15. Which project claims are verified versus unmeasured?

1. **Question** — How do you keep your project story evidence-based?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Engineering evidence and metric provenance.
4. **Detailed Explanation** — Source/config proves implementation presence; a test source count does not prove test execution; a code path does not prove production impact. Keep these evidence classes separate.
5. **How This Project Implements It** — Reports identify source counts and config values, while recording no test result, coverage, performance, uptime or deployment metric.
6. **Actual Source File and Method References** — `resume-project-analysis/METRICS_AND_EVIDENCE.md`, `TESTING_AND_QUALITY.md`. Snippet: `Passed / failed | NOT MEASURED`.
7. **Why This Approach Was Selected** — Defensible answers preserve credibility and reveal a practical measurement plan.
8. **Alternative Approaches** — CI artifacts, telemetry dashboards and repeatable benchmarks can close evidence gaps.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Playwright is a dependency used for PDF rendering; calling it E2E test coverage would misrepresent the repository.
10. **Follow-Up Questions with Answers** — **Can you state seven tests?** Seven `[Fact]` methods are present, but pass/fail is unmeasured. **Can you state 86 APIs?** Only 86 HTTP attributes, including a template controller; not 86 tested APIs.
11. **Short Interview-Ready Answer** — “I distinguish implemented mechanisms from measured outcomes. The repo has seven auth unit-test facts, but no recorded run or coverage report, and no performance/deployment evidence. I describe code behavior concretely and state the gaps plainly.”
