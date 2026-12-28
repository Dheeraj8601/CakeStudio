# Round 2 — C# and ASP.NET Core implementation

## R16. Describe the ASP.NET Core request pipeline.

1. **Question** — In what order does middleware run in CakeStudio?
2. **Difficulty** — Senior.
3. **Technical Concept** — Middleware pipeline and short-circuit behavior.
4. **Detailed Explanation** — Middleware wraps downstream work; ordering affects routing, CORS, authentication, rate limiting, authorization and exception handling. Response unwinds in reverse order.
5. **How This Project Implements It** — Startup configures HTTPS/static files/routing/CORS, exception middleware, authentication, limiter, authorization, Hangfire dashboard and controllers.
6. **Actual Source File and Method References** — `backend/CakeStudio.API/Program.cs`. Snippet: `app.UseAuthentication(); app.UseRateLimiter(); app.UseAuthorization();`.
7. **Why This Approach Was Selected** — Authentication must establish the principal before authorization; limiter placement follows routing so endpoint policies apply.
8. **Alternative Approaches** — Endpoint filters for endpoint-local behavior, exception handler middleware, or reverse-proxy rate limiting.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Moving rate limiting before routing can prevent named endpoint policies from being selected as expected.
10. **Follow-Up Questions with Answers** — **Where is global CSRF?** MVC filter added through `AddControllersWithViews`. **Does auth precede limiter?** Yes in current pipeline, so policy can see connection but it partitions by IP.
11. **Short Interview-Ready Answer** — “The pipeline routes, applies CORS and exception handling, authenticates, rate limits, authorizes, and maps controllers. Middleware order is deliberate: authentication establishes claims before authorization, and routing is in place before endpoint-specific limiter policies execute.”

## R17. Why use interfaces and dependency injection?

1. **Question** — What does the `AddInfrastructure` composition root provide?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Dependency inversion and composition root.
4. **Detailed Explanation** — Consumers depend on abstractions and the host chooses concrete implementations at startup. This supports substitution and mocking, though interfaces alone do not guarantee good boundaries.
5. **How This Project Implements It** — `DependencyInjection.AddInfrastructure` registers scoped repositories, services, processors, jobs and security components.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/DependencyInjection.cs`. Snippet: `services.AddScoped<IOrderService, OrderService>();`.
7. **Why This Approach Was Selected** — It centralizes wiring and makes service dependencies explicit in constructors.
8. **Alternative Approaches** — Built-in concrete registrations, modules per feature, or mediator/handler registration. Avoid unnecessary abstraction for stable details.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Registering three `IPaymentProcessor` implementations and injecting a single instance is ambiguous; the factory correctly consumes `IEnumerable<IPaymentProcessor>`.
10. **Follow-Up Questions with Answers** — **Why scoped?** Services commonly depend on request-scoped DbContext. **What if singleton?** Capturing scoped DbContext creates lifetime errors and unsafe sharing.
11. **Short Interview-Ready Answer** — “The host calls a single infrastructure registration extension, where implementations are mapped to application interfaces with scoped lifetimes. The payment factory receives all processor registrations, which is why multiple implementations can coexist.”

## R18. Explain the payment processor factory.

1. **Question** — How does the application select COD, card, or UPI behavior?
2. **Difficulty** — Senior.
3. **Technical Concept** — Strategy plus factory patterns.
4. **Detailed Explanation** — Each strategy implements a common contract; a factory selects the implementation by a discriminator. The factory reduces branching at call sites but should reject unsupported names and avoid hidden coupling.
5. **How This Project Implements It** — DI registers COD, Stripe and UPI implementations; `PaymentProcessorFactory` searches `IEnumerable<IPaymentProcessor>` case-insensitively.
6. **Actual Source File and Method References** — `PaymentProcessorFactory.GetProcessor`, `CodPaymentProcessor`, `StripePaymentProcessor`, `UpiPaymentProcessor`. Snippet: `_processors.FirstOrDefault(x => x.PaymentMethod.Equals(paymentMethod, StringComparison.OrdinalIgnoreCase))`.
7. **Why This Approach Was Selected** — New payment methods can implement the contract without expanding a central switch in every caller.
8. **Alternative Approaches** — Keyed DI registrations, discriminated union, explicit switch, or separate checkout orchestrators.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — `Equals` on a null `PaymentMethod` could fail if an implementation violates the contract; unsupported string throws a generic exception.
10. **Follow-Up Questions with Answers** — **Does Stripe processor call Stripe?** Its visible implementation only leaves status Pending; PaymentService performs Checkout API interaction. **Improve errors?** Use a domain BadRequest/unsupported-method result.
11. **Short Interview-Ready Answer** — “Processors encapsulate method-specific behavior behind `IPaymentProcessor`, and a factory selects from all DI registrations. The Stripe strategy itself initializes pending state; the separate payment service handles Stripe Checkout and webhook calls.”

## R19. How does the API use DTOs?

1. **Question** — Why not expose EF entities directly from controllers?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — API contracts and serialization boundary.
4. **Detailed Explanation** — Request/response DTOs control client-visible fields and validation while persistence entities model relationships and storage. Mapping costs are traded for contract stability and reduced over-posting.
5. **How This Project Implements It** — DTO directories group auth, order, payment, cake, address and other API contracts; services map entities into response shapes.
6. **Actual Source File and Method References** — `backend/CakeStudio.Application/DTOs/`, `CakeController`, `CakeService`. Snippet: `public class CreateOrderRequestDto` (type in Order DTO folder).
7. **Why This Approach Was Selected** — The application has distinct request/response shapes such as paged results and invoice data.
8. **Alternative Approaches** — Generated OpenAPI clients, records/value types, or mapping library with explicit profile tests.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If API accepts entity-shaped input, a client may submit fields like role or payment status that should be server-controlled.
10. **Follow-Up Questions with Answers** — **Where validation?** `[ApiController]` and DTO annotations can validate but completeness is not established. **How avoid mapping drift?** Mapping tests and contract snapshots.
11. **Short Interview-Ready Answer** — “DTOs form the HTTP contract, while EF entities represent persistence. This limits exposure and lets responses carry purpose-specific data, but validation and mapping coverage should be tested per endpoint.”

## R20. How does global exception handling work?

1. **Question** — How are expected and unexpected errors translated to HTTP?
2. **Difficulty** — Senior.
3. **Technical Concept** — Centralized exception-to-response mapping.
4. **Detailed Explanation** — A boundary middleware catches exceptions, maps known domain/application errors to suitable status codes, logs unexpected failures, and avoids leaking stack traces.
5. **How This Project Implements It** — `GlobalExceptionMiddleware` maps NotFound, BadRequest and Unauthorized exception types; unknown exceptions return generic 500 JSON.
6. **Actual Source File and Method References** — `backend/CakeStudio.API/Middleware/GlobalExceptionMiddleware.cs`, `InvokeAsync`, `HandleExceptionAsync`. Snippet: `response.Message = "Something went wrong.";`.
7. **Why This Approach Was Selected** — Central mapping avoids repeating try/catch response code in every controller.
8. **Alternative Approaches** — ASP.NET `IExceptionHandler`, ProblemDetails, typed result unions, or endpoint-specific handling for validation.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If headers/body have already started, writing a new JSON error response can fail; middleware should check `Response.HasStarted`.
10. **Follow-Up Questions with Answers** — **Does it log?** It logs unhandled exceptions. **Are all exceptions mapped?** No; generic unexpected exceptions become 500 and some controllers catch their own errors differently.
11. **Short Interview-Ready Answer** — “The custom middleware maps known application exceptions to 404, 400, and 401 and logs unexpected exceptions while returning a generic 500. I’d consider ProblemDetails and handling already-started responses for more consistent behavior.”

## R21. What does `[ApiController]` provide?

1. **Question** — What does this attribute change on controllers?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — ASP.NET Core API conventions and model binding.
4. **Detailed Explanation** — It adds API-specific behaviors such as automatic 400 for invalid model state and binding-source inference. It does not create validation rules that DTOs do not define.
5. **How This Project Implements It** — Most controllers declare `[ApiController]`; action methods accept DTOs and route parameters.
6. **Actual Source File and Method References** — `AuthController`, `PaymentController`, `CakeCatalogController`. Snippet: `[ApiController]`.
7. **Why This Approach Was Selected** — It gives consistent API binding/error conventions with fewer controller checks.
8. **Alternative Approaches** — Explicit binding attributes and manual validation, or FluentValidation integration.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — A request DTO with no range annotation can still accept a negative quantity despite `[ApiController]`.
10. **Follow-Up Questions with Answers** — **Does this validate business rules?** No; service/domain validation is still needed. **How inspect generated schema?** Development Swagger/OpenAPI.
11. **Short Interview-Ready Answer** — “`[ApiController]` provides model-binding conventions and automatic invalid-model responses, but it only validates declared constraints. Checkout invariants like stock and ownership remain service responsibilities.”

## R22. How is the API surface organized?

1. **Question** — What can you infer from its REST routes and action count?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Resource-oriented HTTP contracts.
4. **Detailed Explanation** — Route and verb pair define an operation; action count is source metadata, not unique production endpoints or test coverage. Resource naming and status codes should be consistent.
5. **How This Project Implements It** — Routes cover `/api/orders`, `/api/payment`, `/api/webhooks/stripe`, `/api/cake-catalog`, `/api/admin/inventory`, etc. Source has 86 HTTP attributes across 23 controllers.
6. **Actual Source File and Method References** — Controller route attributes. Snippet: `[Route("api/webhooks/stripe")]`.
7. **Why This Approach Was Selected** — Resource-oriented routes keep browser/API communication simple and documentable via Swagger.
8. **Alternative Approaches** — Versioned routes, minimal APIs, GraphQL for varied read projections.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Similar cake operations exist in catalog/admin/controller areas; duplicated route conventions can confuse callers.
10. **Follow-Up Questions with Answers** — **API tested count?** Not measured. **Versioning?** No explicit route versioning is visible in the cited routes.
11. **Short Interview-Ready Answer** — “The API is controller-based REST with resource routes, DTOs and Swagger in Development. There are 86 HTTP action attributes in source, including a template controller, and I would not equate that count with tested or deployed endpoints.”

## R23. How does configuration enter the app?

1. **Question** — Where do runtime settings come from?
2. **Difficulty** — Senior.
3. **Technical Concept** — Configuration providers and secret injection.
4. **Detailed Explanation** — .NET configuration can combine JSON, environment variables, user secrets, and command-line providers. Secrets should be injected outside source control and validated at startup.
5. **How This Project Implements It** — `Program.cs` reads `StripeSettings:SecretKey`, `StripeSettings:WebhookSecret` in controller, JWT section and `ConnectionStrings:DefaultConnection`; email settings are read in service.
6. **Actual Source File and Method References** — `backend/CakeStudio.API/Program.cs`, `EmailService`, `StripeWebhookController`. Snippet: `builder.Configuration.GetConnectionString("DefaultConnection")`.
7. **Why This Approach Was Selected** — Central framework configuration lets host provide environment-specific settings without hardcoding service objects.
8. **Alternative Approaches** — Options pattern with validation, secret vault provider, managed identity, typed settings.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Startup explicitly throws when Stripe secret missing; JWT signing key is null-forgiven and can fail later during UTF-8 conversion.
10. **Follow-Up Questions with Answers** — **Are production secrets configured?** Unverified. **What improve?** `ValidateOnStart`, secret provider, key rotation and safe diagnostics that never print values.
11. **Short Interview-Ready Answer** — “The API reads SQL, Stripe and JWT settings through .NET configuration, and email service reads an EmailSettings section. The repository does not prove production secret management, so I’d add typed options with startup validation and a managed secret source.”

## R24. What async patterns are used?

1. **Question** — Why are controller and EF methods asynchronous?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Non-blocking I/O and cancellation.
4. **Detailed Explanation** — Async I/O frees request threads while awaiting database/network completion. It does not make CPU-bound PDF rendering faster; cancellation should flow through long operations.
5. **How This Project Implements It** — Controllers/services use `async Task<IActionResult>` and EF `ToListAsync`, `FirstOrDefaultAsync`; webhook reads body asynchronously.
6. **Actual Source File and Method References** — `CakeCatalogController`, `CakeService.GetCatalogAsync`, `StripeWebhookController.Webhook`. Snippet: `await query.CountAsync()`.
7. **Why This Approach Was Selected** — SQL and HTTP calls are I/O-bound, so async improves thread utilization under concurrent requests.
8. **Alternative Approaches** — Synchronous I/O is simpler but blocks threads; dedicated worker for CPU-intensive PDF generation.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Many service calls omit `CancellationToken`, so client disconnect may not stop database work.
10. **Follow-Up Questions with Answers** — **Does async increase throughput always?** No; DB pool and external service limits still constrain. **PDF?** Playwright render is an external process operation and may consume significant resources.
11. **Short Interview-Ready Answer** — “Async is used for EF and external I/O so the server can release request threads while waiting. It doesn’t remove database or provider bottlenecks, and cancellation-token propagation is an area I would improve.”

## R25. Where are application boundaries leaky?

1. **Question** — What prevents this from being strict Clean Architecture?
2. **Difficulty** — Senior.
3. **Technical Concept** — Dependency direction and persistence abstraction.
4. **Detailed Explanation** — A clean application core should depend on interfaces and domain types, with infrastructure implementing persistence ports. Referencing DbContext in high-level services couples business logic to EF.
5. **How This Project Implements It** — API, Application, Domain, Infrastructure, Persistence projects exist, yet services such as PaymentService and InvoiceService directly inject `CakeStudioDbContext`.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/Services/PaymentService.cs`, `InvoiceService.cs`, project references. Snippet: `private readonly CakeStudioDbContext _context;`.
7. **Why This Approach Was Selected** — Direct EF access can be pragmatic for a portfolio application and reduces repository boilerplate; rationale is not documented.
8. **Alternative Approaches** — Application-owned unit-of-work/repository/query interfaces or feature handlers with persistence adapters.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Service tests need EF behavior and database setup when a service directly depends on DbContext, making isolated tests harder.
10. **Follow-Up Questions with Answers** — **Would you abstract every query?** No; abstract stable business ports, not every EF call. **What first?** Isolate payment write transaction and invoice read query behind explicit interfaces if boundary matters.
11. **Short Interview-Ready Answer** — “The code is layered but not strict Clean Architecture. Interfaces exist, but multiple infrastructure services directly depend on EF DbContext. I’d extract only the persistence operations that represent meaningful application ports rather than mechanically wrap every query.”

## R26. How does logging work?

1. **Question** — What logging sinks and styles are configured?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Structured operational logging.
4. **Detailed Explanation** — Structured logs retain fields for querying; sinks determine storage and retention. Sensitive identifiers should be minimized and failures correlated across request/job boundaries.
5. **How This Project Implements It** — Serilog writes to console and rolling daily files; services use ILogger templates. Some webhook failure code also prints exception text to Console.
6. **Actual Source File and Method References** — `Program.cs`, `AuthService`, `EmailService`, `StripeWebhookController`. Snippet: `.WriteTo.File("Logs/log-.txt", rollingInterval: RollingInterval.Day)`.
7. **Why This Approach Was Selected** — Console and local files are simple for development visibility.
8. **Alternative Approaches** — Centralized OpenTelemetry logs, Application Insights, Loki/ELK, with retention and redaction policies.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Local daily files can grow and may expose recipient addresses; no retention/central monitoring config is evidenced.
10. **Follow-Up Questions with Answers** — **Correlation IDs?** No explicit implementation identified. **What avoid?** Log tokens, payment secrets, passwords, or full PII.
11. **Short Interview-Ready Answer** — “Serilog is configured for console and rolling daily files, and services use structured ILogger calls. I’d add correlation IDs, centralized retention/alerting, and review PII fields before claiming production observability.”

## R27. What does the refresh-token cleanup hosted service do?

1. **Question** — Explain how the cleanup service is scheduled.
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Hosted worker lifecycle and scoped dependencies.
4. **Detailed Explanation** — A BackgroundService is long-lived; scoped DbContext must be created within a scope each execution. Cancellation must stop delay and DB work cleanly.
5. **How This Project Implements It** — The worker creates DI scope, queries expired refresh tokens, removes them, saves, logs and waits 24 hours.
6. **Actual Source File and Method References** — `backend/CakeStudio.Infrastructure/BackgroundServices/RefreshTokenCleanupService.cs`, `ExecuteAsync`. Snippet: `await Task.Delay(TimeSpan.FromHours(24), stoppingToken);`.
7. **Why This Approach Was Selected** — It periodically removes expired rows without a separate scheduler dependency.
8. **Alternative Approaches** — Hangfire recurring job, SQL Agent cleanup, indexed batch deletes, or retention policy.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — A large expired-token set is loaded fully with `ToListAsync`, possibly causing memory/long transaction pressure.
10. **Follow-Up Questions with Answers** — **Runs in multi-instance deployment?** Every API replica would run the worker; duplicate deletes can race. **How address?** Distributed schedule/lease or idempotent batched delete.
11. **Short Interview-Ready Answer** — “The hosted service opens a scope for DbContext, deletes expired tokens, logs count, then sleeps for 24 hours. It is simple for a single instance, but multiple replicas and large batches need coordination and bounded delete batches.”

## R28. How is validation divided between model and service?

1. **Question** — Which layer should reject malformed versus invalid business requests?
2. **Difficulty** — Senior.
3. **Technical Concept** — Syntactic versus semantic validation.
4. **Detailed Explanation** — Model validation handles shape/range/required fields. Domain validation checks facts requiring state, like stock, ownership, status transition and payment method.
5. **How This Project Implements It** — API uses `[ApiController]` and DTOs; services throw custom BadRequest/NotFound/Unauthorized exceptions. Coverage is not comprehensive in evidence.
6. **Actual Source File and Method References** — `CreateOrderRequestDto`, `OrderService`, `GlobalExceptionMiddleware`. Snippet: `case BadRequestException: response.StatusCode = (int)HttpStatusCode.BadRequest;`.
7. **Why This Approach Was Selected** — Reusable exception mapping centralizes semantic failure responses.
8. **Alternative Approaches** — FluentValidation pipeline, domain result type, or endpoint validation filters.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Missing cake ID passed into `First` could become generic 500 instead of a 400 validation response.
10. **Follow-Up Questions with Answers** — **Does DTO validate stock?** It cannot know current DB state. **How ensure consistent 400?** Validator tests plus domain-specific exceptions.
11. **Short Interview-Ready Answer** — “DTO/model validation should reject malformed input, while services enforce database-dependent rules like ownership and inventory. The middleware maps custom domain exceptions; I’d add explicit validators for edge cases that currently may surface as generic exceptions.”

## R29. How would you evolve the API contract?

1. **Question** — How would breaking changes be introduced safely?
2. **Difficulty** — Senior.
3. **Technical Concept** — API versioning and compatibility.
4. **Detailed Explanation** — Preserve existing clients through additive changes or explicit versions; document schemas and deprecation. Contract tests catch accidental changes.
5. **How This Project Implements It** — Controller routes use `/api/...`; Swagger is enabled only in Development; no explicit versioning setup is visible.
6. **Actual Source File and Method References** — `Program.cs`, `AuthController` route. Snippet: `[Route("api/[controller]")]`.
7. **Why This Approach Was Selected** — A single client and portfolio scope may not require versioning; repo does not document the choice.
8. **Alternative Approaches** — URL version segments, header versioning, or additive compatibility policy.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Renaming a response property can break React pages even if backend still compiles.
10. **Follow-Up Questions with Answers** — **How detect?** OpenAPI diff and consumer contract tests. **Do you need versioning now?** Add when independently deployed clients or external consumers require compatibility.
11. **Short Interview-Ready Answer** — “Routes are currently unversioned and Swagger is development-only. For independent clients, I’d adopt an explicit versioning/deprecation policy and compare OpenAPI contracts in CI before removing fields.”

## R30. What is the practical role of `IHttpContextAccessor` and user context?

1. **Question** — How does service code obtain the current user?
2. **Difficulty** — Senior.
3. **Technical Concept** — Request context abstraction and ambient state.
4. **Detailed Explanation** — HttpContext is request-scoped ambient state. A small user-context abstraction can expose claims without making domain logic depend on MVC; background jobs have no request context.
5. **How This Project Implements It** — DI registers HttpContextAccessor and `IUserContext`/`UserContext`; services such as OrderService use user context.
6. **Actual Source File and Method References** — `DependencyInjection.cs`, `UserContext.cs`, `OrderService`. Snippet: `services.AddScoped<IUserContext, UserContext>();`.
7. **Why This Approach Was Selected** — It keeps claim extraction out of controllers and lets application services identify the customer.
8. **Alternative Approaches** — Pass actor/user ID explicitly in commands, especially for background workflows.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — A Hangfire job runs outside an HTTP request; accessing request user context there may be null or meaningless.
10. **Follow-Up Questions with Answers** — **How jobs get actor?** Pass durable IDs/data in job arguments. **How test?** Mock IUserContext for service unit cases.
11. **Short Interview-Ready Answer** — “A scoped user-context service wraps claims for request-driven services and is testable behind an interface. Background jobs should receive explicit user/order IDs instead of relying on HttpContext.”
