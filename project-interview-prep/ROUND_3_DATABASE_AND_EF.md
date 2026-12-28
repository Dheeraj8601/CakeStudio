# Round 3 — SQL Server, EF Core and data access

## R31. How is the database schema represented?

1. **Question** — Describe the persistence model and mapping location.
2. **Difficulty** — Intermediate.
3. **Technical Concept** — ORM entity model and relational constraints.
4. **Detailed Explanation** — EF entities represent rows/relationships; fluent model configuration controls keys, defaults, indexes and delete behavior. A deployed DB can drift without migrations.
5. **How This Project Implements It** — 20 entity classes and 20 DbSets; `OnModelCreating` configures relationships/defaults.
6. **Actual Source File and Method References** — `backend/CakeStudio.Persistence/DbContext/CakeStudioDbContext.cs`. Snippet: `public virtual DbSet<Order> Orders { get; set; }`.
7. **Why This Approach Was Selected** — Relational storage fits order, payment and inventory joins and integrity constraints.
8. **Alternative Approaches** — Code-first migrations, database-first scaffolding with maintained schema scripts, or document storage for selected aggregates.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Context contains a commented developer-local connection string; runtime uses configuration. Ensure no environment silently relies on that stale local value.
10. **Follow-Up Questions with Answers** — **Migration history?** No migration source found. **How prove production schema?** Inspect the authorized target DB and deployment record, not only entity classes.
11. **Short Interview-Ready Answer** — “EF Core maps 20 entities through a DbContext, with relationships and defaults configured fluently. The repo has no migration source, so I cannot claim a reproducible schema deployment path.”

## R32. Which important relationships are configured?

1. **Question** — Explain order/payment and user/cart cardinality.
2. **Difficulty** — Senior.
3. **Technical Concept** — Cardinality and referential integrity.
4. **Detailed Explanation** — One-to-one means at most one dependent per principal; one-to-many supports collections. FK/delete behavior defines whether deletes cascade or preserve historical records.
5. **How This Project Implements It** — User-Cart and Order-Payment use `WithOne`; Order-OrderItems, Cake-Reviews and other relations use collections.
6. **Actual Source File and Method References** — `CakeStudioDbContext.OnModelCreating`. Snippet: `entity.HasOne(d => d.User).WithOne(p => p.Cart)`.
7. **Why This Approach Was Selected** — A single cart per user and one payment summary per order model primary workflows.
8. **Alternative Approaches** — Multiple carts per user, payment attempt table with many attempts, or immutable event history beside current payment projection.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Retrying a Stripe session while keeping one Payment row means provider attempts need careful replacement/history rules.
10. **Follow-Up Questions with Answers** — **Does one-to-one enforce unique DB FK?** EF model typically creates a unique FK when schema generated, but deployed schema is not verified. **Delete behavior?** Several relations use ClientSetNull to preserve explicit handling.
11. **Short Interview-Ready Answer** — “The EF model configures one cart per user and one payment per order, while orders contain multiple order items. The one-payment shape is simple, but retry/attempt history needs deliberate modeling if multiple provider attempts must be retained.”

## R33. Why are provider identifiers indexed uniquely?

1. **Question** — What do the four explicit unique indexes protect?
2. **Difficulty** — Senior.
3. **Technical Concept** — Database-enforced uniqueness and idempotent integration identity.
4. **Detailed Explanation** — Unique indexes reject duplicates under concurrency, unlike an application-only check. Filtered indexes allow multiple nulls while requiring non-null provider IDs to be unique.
5. **How This Project Implements It** — Payment checkout-session and intent IDs, refund Stripe ID, and User GoogleId have unique filtered indexes.
6. **Actual Source File and Method References** — `CakeStudioDbContext.OnModelCreating`. Snippet: `HasIndex(e => e.StripePaymentIntentId, "UX_Payments_StripePaymentIntentId").IsUnique().HasFilter("([StripePaymentIntentId] IS NOT NULL)")`.
7. **Why This Approach Was Selected** — These values identify external operations and should not be bound to two local rows.
8. **Alternative Approaches** — Composite provider/account key, dedupe table, or nonunique index plus serialized application check.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Two concurrent requests can both pass a pre-check; unique constraint is final protection, but exception should become an idempotent lookup.
10. **Follow-Up Questions with Answers** — **Does this prove idempotency?** It provides uniqueness, not full exactly-once processing. **What measure?** Concurrent duplicate webhook/session tests and SQL constraint inspection.
11. **Short Interview-Ready Answer** — “Four unique filtered indexes protect Stripe session, payment-intent, refund and Google identity identifiers. They make duplicate IDs fail at the database boundary, but end-to-end idempotency also needs transactional event processing and duplicate-event tests.”

## R34. How does catalog pagination work, and what are its limits?

1. **Question** — Explain the current paging mechanics and scale trade-off.
2. **Difficulty** — Senior.
3. **Technical Concept** — Offset pagination versus keyset pagination.
4. **Detailed Explanation** — Offset paging uses ordered Skip/Take and supports arbitrary page numbers but can scan/skip many rows and shift during concurrent writes. Keyset paging uses last-seen key for stable sequential traversal.
5. **How This Project Implements It** — `CakeService.GetCatalogAsync` counts results then applies `Skip((Page-1)*PageSize).Take(PageSize)`.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/CakeService.cs`, `GetCatalogAsync`. Snippet: `var totalRecords = await query.CountAsync();`.
7. **Why This Approach Was Selected** — Page numbers and total counts support conventional catalog UI controls.
8. **Alternative Approaches** — Keyset cursor by `(CreatedAt, Id)` or search index for larger catalogs.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Large `Page` can make SQL offset expensive; non-unique sort by name can reorder tied items across pages.
10. **Follow-Up Questions with Answers** — **How improve deterministic order?** Add ID tie-breaker. **Claim current speed?** No benchmark exists; compare plans/reads under representative data.
11. **Short Interview-Ready Answer** — “The catalog uses offset pagination with a separate total count. That is convenient for page navigation, but deep pages and concurrent updates can be costly or unstable. I’d benchmark it and consider keyset pagination for sequential browsing.”

## R35. Where is `AsNoTracking` used and why?

1. **Question** — Why disable EF tracking for reads?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Change tracker overhead and read-only query semantics.
4. **Detailed Explanation** — Tracking queries maintain identity/change state for updates; no-tracking avoids that work for read-only projections. It is not a universal performance fix and can change graph identity behavior.
5. **How This Project Implements It** — Invoice and some repository reads use `AsNoTracking`, while mutation services intentionally load tracked entities.
6. **Actual Source File and Method References** — `InvoiceService.GenerateInvoiceAsync`, `OrderRepository.GetPaymentByOrderIdAsync`. Snippet: `_context.Orders.AsNoTracking().Include(x => x.Address)`.
7. **Why This Approach Was Selected** — Invoice generation reads an order graph without saving changes.
8. **Alternative Approaches** — DTO projection to avoid loading entities, or normal tracking where subsequent updates are required.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If a no-tracking entity is later passed to SaveChanges expecting tracked mutations, changes will not persist without attach/update.
10. **Follow-Up Questions with Answers** — **Measure benefit?** Compare allocations/latency using representative queries. **Can include cause N+1?** Include generally asks EF to load related data; inspect generated SQL and split-query behavior.
11. **Short Interview-Ready Answer** — “Read-only invoice/payment queries use no-tracking where appropriate, while update paths need tracked entities. The benefit is reduced change-tracker work, but any performance claim requires profiling the actual SQL and allocations.”

## R36. How does invoice data loading avoid incomplete data?

1. **Question** — What related data is loaded to build an invoice?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Eager loading and projection.
4. **Detailed Explanation** — An invoice needs order, address, payment, items and cake names. Eager loading retrieves required navigation data; projection can reduce selected columns and duplication.
5. **How This Project Implements It** — Invoice service uses no-tracking plus Include/ThenInclude for Address, Payment, OrderItems and Cake, then builds `InvoiceDto`.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/InvoiceService.cs`, `GenerateInvoiceAsync`. Snippet: `.Include(x => x.OrderItems).ThenInclude(x => x.Cake)`.
7. **Why This Approach Was Selected** — It avoids accessing unloaded navigation properties during HTML rendering.
8. **Alternative Approaches** — Single DTO projection query, compiled query, or a prebuilt immutable invoice snapshot.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Missing Address returns a BadRequest; missing related cake due to referential corruption could fail while mapping items.
10. **Follow-Up Questions with Answers** — **Why not render inside query?** PDF requires HTML and browser process; keep DB mapping separate. **How avoid sensitive leaks?** Authorize invoice access before calling generator.
11. **Short Interview-Ready Answer** — “The invoice query eagerly loads address, payment, order items and cakes, then maps those values into a DTO before rendering. For a high-volume path I’d compare it with a projection and snapshot invoice data at purchase time.”

## R37. What query shape is used for admin order paging?

1. **Question** — Walk through filtering and page materialization.
2. **Difficulty** — Senior.
3. **Technical Concept** — Query composition, count and page.
4. **Detailed Explanation** — Apply filters while still queryable, count matching rows, then order and page. `Include` of collections can increase SQL row volume; DTO projection may be better.
5. **How This Project Implements It** — `OrderRepository.GetPagedOrdersAsync` includes user/items/cake, filters search and statuses, counts, sorts newest, skips/takes.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Repositories/OrderRepository.cs`, `GetPagedOrdersAsync`. Snippet: `.Skip((request.PageNumber - 1) * request.PageSize).Take(request.PageSize)`.
7. **Why This Approach Was Selected** — Admin UI needs status/search filters and page metadata.
8. **Alternative Approaches** — Project only the admin response DTO, keyset paging, or separate count endpoint.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — `x.Id.ToString().Contains(request.Search)` can inhibit index use and may translate differently; inspect SQL Server plan.
10. **Follow-Up Questions with Answers** — **How search optimize?** Separate numeric ID parse from name search, use appropriate index/full text. **What is measured?** No query latency or plan recorded.
11. **Short Interview-Ready Answer** — “Admin order search composes status/search filters, counts matches and loads a newest-first page with user and item data. I’d inspect generated SQL, replace stringified ID search with numeric matching, and project only fields the UI needs.”

## R38. Are indexes sufficient for the filters?

1. **Question** — What can be said about query indexes from source?
2. **Difficulty** — Senior.
3. **Technical Concept** — Workload-driven indexing and query plans.
4. **Detailed Explanation** — Indexes help selective predicates/order but cost writes/storage. The index should follow real query predicates and sort order, verified with execution plan and statistics.
5. **How This Project Implements It** — Four unique filtered indexes are explicitly configured; no broad catalog/order indexes are declared in this context.
6. **Actual Source File and Method References** — `CakeStudioDbContext.OnModelCreating`, `CakeService.GetCatalogAsync`, `OrderRepository.GetPagedOrdersAsync`. Snippet: `HasIndex(e => e.GoogleId, "IX_Users_GoogleId").IsUnique()`.
7. **Why This Approach Was Selected** — External identifiers require uniqueness; broader performance indexes need workload evidence.
8. **Alternative Approaches** — Composite indexes for common filter/sort combinations, full-text index, or precomputed aggregates.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Rating filter calculates average review rating; an index on Reviews(CakeId, Rating) may help some aggregates but must be measured.
10. **Follow-Up Questions with Answers** — **Add indexes now?** Not blindly. **Evidence to collect?** Query Store, actual plans, logical reads, representative data distributions.
11. **Short Interview-Ready Answer** — “The source has four explicit unique filtered indexes for provider/identity IDs. I don’t infer catalog performance from that. I’d capture plans for real filter combinations and add indexes based on measured reads and write trade-offs.”

## R39. What is the transaction boundary during checkout?

1. **Question** — Does the order workflow run as one transaction?
2. **Difficulty** — Staff.
3. **Technical Concept** — Atomicity and external side effects.
4. **Detailed Explanation** — A DB transaction can make related SQL writes atomic, but cannot atomically include Stripe/SMTP without distributed transaction or saga/outbox patterns. Side effects should occur after durable state or via outbox.
5. **How This Project Implements It** — Order service has several `SaveChangesAsync` points; Stripe session creation is an external API operation. No explicit encompassing transaction/outbox was identified in audit.
6. **Actual Source File and Method References** — `OrderService.CheckoutAsync`, `PaymentService.CreateSessionAsync`. Snippet: `await _context.SaveChangesAsync();`.
7. **Why This Approach Was Selected** — EF SaveChanges provides a transaction per save by default for that batch, but multi-step workflow intent is not documented.
8. **Alternative Approaches** — Explicit transaction for SQL writes, plus outbox/saga for Stripe workflow.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Address may be saved before later order creation fails, leaving an orphan address; confirm active branch’s exact path.
10. **Follow-Up Questions with Answers** — **Can transaction span Stripe?** Not safely as ordinary SQL transaction. **How test?** Inject failure after each persistence/external boundary and assert recoverable state.
11. **Short Interview-Ready Answer** — “EF wraps each SaveChanges batch, but the workflow spans multiple database operations and Stripe, so I would not call it one atomic transaction. A durable state machine/outbox can coordinate retries without pretending the external API participates in SQL transactions.”

## R40. How are duplicate Stripe events stored and detected?

1. **Question** — What database structures support webhook idempotency?
2. **Difficulty** — Senior.
3. **Technical Concept** — Idempotency keys and unique event processing.
4. **Detailed Explanation** — Webhooks are at-least-once; the handler should record event identity and apply state update once. Check-and-insert must be atomic under concurrent duplicate delivery.
5. **How This Project Implements It** — `StripeWebhookEvent` entity exists and `PaymentService.IsEventProcessedAsync` checks event ID; service methods receive Stripe event ID.
6. **Actual Source File and Method References** — `PaymentService.IsEventProcessedAsync`, `StripeWebhookController.Webhook`. Snippet: `AnyAsync(x => x.StripeEventId == stripeEventId)`.
7. **Why This Approach Was Selected** — Persisting provider IDs allows retry recognition across process restarts.
8. **Alternative Approaches** — Unique event-ID constraint with insert-first transaction, inbox table, or provider idempotency key for outbound requests.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Two concurrent deliveries can both pass `AnyAsync` before either saves unless unique constraint/transaction prevents duplicate effect.
10. **Follow-Up Questions with Answers** — **Exactly once?** Not guaranteed by check alone. **Hardening?** Unique event ID, atomic insert + state mutation, transaction and replay test.
11. **Short Interview-Ready Answer** — “The service checks persisted Stripe event IDs and passes the event ID into payment outcome operations. That is an idempotency mechanism, but I’d verify a unique constraint and transaction around insert plus state change to close concurrent duplicate races.”

## R41. What are SQL Server defaults used for?

1. **Question** — Why configure timestamp/status defaults in EF?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Database-generated values and consistency.
4. **Detailed Explanation** — Defaults apply when inserts omit a value and centralize initial values at DB level; application also sets some values, so ownership should be clear.
5. **How This Project Implements It** — `CreatedAt` defaults use UTC SQL functions; Order statuses default Pending; Cake availability and User role/active have defaults.
6. **Actual Source File and Method References** — `CakeStudioDbContext.OnModelCreating`. Snippet: `entity.Property(e => e.CreatedAt).HasDefaultValueSql("(sysutcdatetime())");`.
7. **Why This Approach Was Selected** — Database defaults provide a fallback for all insertion paths.
8. **Alternative Approaches** — SaveChanges interceptor, application clock abstraction, computed columns.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Some service code sets `DateTime.UtcNow` itself while database has default; inconsistent clocks can complicate audit ordering.
10. **Follow-Up Questions with Answers** — **Testing time?** Inject `TimeProvider` for application-owned timestamps. **UTC consistency?** SQL uses UTC default in many entities; verify all columns.
11. **Short Interview-Ready Answer** — “The model has SQL defaults for timestamps and initial states. That protects inserts that omit fields, though some services also assign timestamps in application code; I’d standardize clock ownership and use a testable clock abstraction.”

## R42. How should schema migrations be handled here?

1. **Question** — What is the current migration evidence, and how would you add it?
2. **Difficulty** — Senior.
3. **Technical Concept** — Versioned schema evolution.
4. **Detailed Explanation** — Migration source makes schema changes reviewable, repeatable and ordered. Production rollout needs backward-compatible expand/migrate/contract sequencing and verified backups.
5. **How This Project Implements It** — EF tooling dependency exists, but no migration source directory/files were found. Runtime does not show `Database.Migrate()` in startup.
6. **Actual Source File and Method References** — `CakeStudio.Persistence.csproj`, `Program.cs`. Snippet: `<PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="9.0.0" />`.
7. **Why This Approach Was Selected** — Not knowable from source; tooling alone does not prove migrations are managed.
8. **Alternative Approaches** — EF migrations, reviewed SQL scripts, DACPAC, or schema management tool.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Changing an entity property without a migration can leave app model and SQL schema mismatched at runtime.
10. **Follow-Up Questions with Answers** — **Would auto-migrate in prod?** Usually avoid uncontrolled startup schema mutation; run gated deployment step. **Evidence?** Migration files plus deployment application logs.
11. **Short Interview-Ready Answer** — “EF tools are referenced, but the repository has no migration files and startup does not evidence schema migration. I’d add reviewed migrations and a separate, gated database deployment stage.”

## R43. How would you test EF query behavior?

1. **Question** — Why is an in-memory provider insufficient for all query tests?
2. **Difficulty** — Senior.
3. **Technical Concept** — Provider semantics and integration testing.
4. **Detailed Explanation** — EF InMemory is not relational SQL Server; translation, constraints, filtered indexes and transaction behavior differ. SQLite or disposable SQL Server gives stronger integration fidelity.
5. **How This Project Implements It** — Current test project contains only AuthService unit tests with mocks; no EF integration suite was found.
6. **Actual Source File and Method References** — `backend/CakeStudio.Tests/Unit/Application/Services/AuthServiceTests.cs`. Snippet: `new Mock<IUserRepository>()`.
7. **Why This Approach Was Selected** — Mocked service tests are fast and isolate auth orchestration; database behavior remains unverified.
8. **Alternative Approaches** — Testcontainers SQL Server, ephemeral local SQL, SQLite relational tests, or repository contract suite.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Filtered unique index behavior is central to Stripe ID uniqueness and needs actual SQL Server verification.
10. **Follow-Up Questions with Answers** — **What test?** Duplicate concurrent event IDs and paging/rating translation. **Do not run now?** Audit was read-only; test commands are recommendations only.
11. **Short Interview-Ready Answer** — “Existing tests mock service dependencies, so they don’t validate EF translation or SQL constraints. I’d add SQL Server integration tests for filtered uniqueness, pagination and webhook deduplication.”

## R44. How do delete behaviors affect historical commerce data?

1. **Question** — Why use `ClientSetNull` on several relationships?
2. **Difficulty** — Senior.
3. **Technical Concept** — Referential actions and retention.
4. **Detailed Explanation** — Cascade deletion can erase dependent business history; restrict/client-side nulling forces deliberate behavior. Required FK + ClientSetNull can still fail if deleting without nulling dependents.
5. **How This Project Implements It** — Address/user/order/payment/item relationships include configured `ClientSetNull`; several business rows reference retained orders/cakes.
6. **Actual Source File and Method References** — `CakeStudioDbContext.OnModelCreating`. Snippet: `.OnDelete(DeleteBehavior.ClientSetNull)`.
7. **Why This Approach Was Selected** — Preserving historical records is important for invoices, payment audit and inventory history.
8. **Alternative Approaches** — Soft delete, restrict, cascade only for nonhistorical owned records, archival strategy.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Deleting a Cake referenced by OrderItem can violate FK; soft-delete flags are safer for purchased items.
10. **Follow-Up Questions with Answers** — **Can user be physically deleted?** Review FK paths and privacy policy; likely anonymize/soft-delete. **How test?** Integration test deletion behavior with dependent records.
11. **Short Interview-Ready Answer** — “The model avoids broad cascade behavior on important relationships, which helps preserve commerce history. It means deletion paths must intentionally null or reject references; I’d document retention rules and test them against SQL Server.”

## R45. How would you improve data consistency across order and payment?

1. **Question** — How should a payment event update both payment and order?
2. **Difficulty** — Staff.
3. **Technical Concept** — Aggregate consistency, transaction and inbox/outbox.
4. **Detailed Explanation** — A single SQL transaction can update local Payment and Order records atomically. Event inbox prevents repeated application; outbox handles subsequent notifications. Provider remains outside local transaction.
5. **How This Project Implements It** — PaymentService uses one DbContext to update payment/order and checks StripeWebhookEvent; exact transaction boundaries must be inspected per handler.
6. **Actual Source File and Method References** — `PaymentService.PaymentSuccessAsync`, `PaymentFailedAsync`, `CheckoutExpiredAsync`. Snippet: `await _context.SaveChangesAsync();`.
7. **Why This Approach Was Selected** — Shared DbContext makes related local state updates convenient.
8. **Alternative Approaches** — Explicit transaction + inbox unique key, event sourcing, or saga orchestration.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Process can save payment but fail before order status update if separate saves are used; webhook retry must safely finish the transition.
10. **Follow-Up Questions with Answers** — **What inspect?** SaveChanges boundaries and transaction creation inside each payment method. **What must be idempotent?** Both state mutation and email enqueue.
11. **Short Interview-Ready Answer** — “The payment service owns both local payment and order state, so it can update them with one DbContext transaction. I’d verify the specific SaveChanges boundaries and make event insertion, state update, and notification scheduling recoverable as one unit.”
