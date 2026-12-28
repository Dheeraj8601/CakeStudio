# Round 6 — React, delivery and operations

## R76. How is the frontend organized?

1. **Question** — Describe the main React structure.
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Component, page and shared-state organization.
4. **Detailed Explanation** — Pages represent routes; reusable components encapsulate UI; contexts/hooks expose shared state and behavior. Avoid interpreting file count as page count.
5. **How This Project Implements It** — `src/pages`, `components`, `context`, `hooks`, `services`, `routes` and constants are separate areas. There are 20 page directories and 253 JSX source files total.
6. **Actual Source File and Method References** — `CakeStudio_React/src/main.jsx`, `src/routes/Route.js`, `src/context/AuthContext.jsx`. Snippet: `import { CartProvider } from "./context/CartContext";`.
7. **Why This Approach Was Selected** — Feature-oriented folders keep page UI and shared behavior discoverable.
8. **Alternative Approaches** — Feature modules containing route/components/hooks together, or server components in a framework that supports them.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — A shared context rerender can affect many consumers; profile before changing state architecture.
10. **Follow-Up Questions with Answers** — **State library?** React Context and hooks are evident; no Redux evidence. **253 pages?** No, JSX count includes components.
11. **Short Interview-Ready Answer** — “The frontend is a Vite React SPA with route pages, reusable components, contexts, hooks and a shared service client. I distinguish the 20 page directories from the larger JSX file count, which includes components.”

## R77. How are routes and protected pages handled?

1. **Question** — How does navigation separate customer and admin experiences?
2. **Difficulty** — Senior.
3. **Technical Concept** — Client route guards versus server authorization.
4. **Detailed Explanation** — Frontend guards improve navigation UX but cannot secure data; backend must independently enforce access. Deep links need correct SPA fallback routing in hosting.
5. **How This Project Implements It** — `src/routes/Route.js` and `adminRoutes.js` define route components; auth context supplies current user state.
6. **Actual Source File and Method References** — `CakeStudio_React/src/routes/Route.js`, `adminRoutes.js`, `AuthContext.jsx`. Snippet: `import { Routes, Route } from "react-router-dom";`.
7. **Why This Approach Was Selected** — React Router provides client navigation within the single-page app.
8. **Alternative Approaches** — Route metadata/policy component, server-rendered app shell, or framework-level server guards.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — User may directly call API despite hidden admin route; repository has inconsistent backend role attributes.
10. **Follow-Up Questions with Answers** — **Which is security boundary?** API. **What hosting config?** No static host rewrite config is present, so deep-link fallback is unverified.
11. **Short Interview-Ready Answer** — “React Router manages customer/admin navigation, but route guards are only UX. The API must authorize every request, and because there is no hosting config in the repo I can’t claim production deep-link rewrite behavior.”

## R78. How does shared cart state work?

1. **Question** — What is the role of CartContext and `useCart`?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Context-backed shared state and custom hooks.
4. **Detailed Explanation** — Context makes state accessible across component tree; custom hooks package state transitions/API calls. Avoid placing high-frequency unrelated state in one broad context.
5. **How This Project Implements It** — `CartContext.jsx` and `useCart.js` support cart features; service client routes requests to backend for authenticated cart.
6. **Actual Source File and Method References** — `CakeStudio_React/src/context/CartContext.jsx`, `src/hooks/useCart.js`. Snippet: `export const CartContext = createContext(...)` (context declaration).
7. **Why This Approach Was Selected** — Cart data is consumed across catalog, cart and checkout pages.
8. **Alternative Approaches** — Reducer context, Zustand/Redux, query cache for server state and local state for guest cart.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Guest local cart and server cart can diverge after login; merge policy and stale prices need explicit behavior.
10. **Follow-Up Questions with Answers** — **Where source of truth?** Guest state in browser, authenticated data from API; reconciliation details require checking hook. **How reduce rerenders?** Split contexts or memoize selectors.
11. **Short Interview-Ready Answer** — “The cart uses shared context and a custom hook so catalog, cart and checkout views can coordinate. Guest and authenticated carts have different persistence, so login reconciliation and server-side price validation are important edge cases.”

## R79. How does catalog UI state map to API filters?

1. **Question** — How do filter controls become server-side query parameters?
2. **Difficulty** — Senior.
3. **Technical Concept** — URL/UI state and query contract.
4. **Detailed Explanation** — Filters need a canonical state model, serialization, debouncing where useful, and server validation. URL state enables back/forward and shareable links.
5. **How This Project Implements It** — `useCakeFilters` and `useCakeCatalog` organize filter/catalog behavior; API catalog DTO supports category, price, rating, search, sort and paging.
6. **Actual Source File and Method References** — `CakeStudio_React/src/hooks/useCakeFilters.js`, `useCakeCatalog.js`, `CakeCatalogController`. Snippet: `request.CategoryIds` handling in `CakeService.GetCatalogAsync`.
7. **Why This Approach Was Selected** — Catalog filtering is a multi-control UI and query belongs on server for paging.
8. **Alternative Approaches** — URLSearchParams as sole state, React Query cache, or search service for advanced facets.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Rating average/floor semantics on server can differ from user’s intuitive “at least N stars” filter.
10. **Follow-Up Questions with Answers** — **How avoid stale requests?** Abort/cancel or sequence responses. **Measured frontend performance?** No bundle/Lighthouse data is recorded.
11. **Short Interview-Ready Answer** — “Catalog filters are maintained by custom hooks and sent to a paginated API. I’d ensure filter state is reflected in URL, cancel stale responses and test the UI’s rating semantics against backend aggregation.”

## R80. What does the Axios client centralize?

1. **Question** — Why use a configured API client rather than raw fetch everywhere?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Cross-cutting client concerns and interceptors.
4. **Detailed Explanation** — Shared client centralizes base URL, credentials, headers and error/refresh behavior so components focus on feature state.
5. **How This Project Implements It** — `Service.js` creates an Axios instance with `withCredentials: true` and adds CSRF header through interceptors.
6. **Actual Source File and Method References** — `CakeStudio_React/src/services/Service.js`. Snippet: `const api = axios.create({ ... withCredentials: true });`.
7. **Why This Approach Was Selected** — Cookie auth and shared API settings need consistent application.
8. **Alternative Approaches** — Fetch wrapper, generated client from OpenAPI, or query library layered over Axios.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Concurrent 401 responses can each attempt refresh and race token rotation; request queue/single-flight logic is important.
10. **Follow-Up Questions with Answers** — **CSRF bootstrap?** Service fetches token and sets header; inspect failure path. **Retry policy?** Must avoid infinite retry and distinguish safe/idempotent methods.
11. **Short Interview-Ready Answer** — “The shared Axios instance sends credentials and adds the antiforgery header, keeping cookie and API behavior out of individual components. I’d pay special attention to single-flight refresh so multiple 401s don’t race token rotation.”

## R81. How does the frontend obtain a CSRF token?

1. **Question** — Trace token acquisition and use.
2. **Difficulty** — Senior.
3. **Technical Concept** — Antiforgery cookie/request-token pair.
4. **Detailed Explanation** — Client obtains request token from server, stores it in memory and echoes it in a custom header; browser also sends antiforgery cookie. Token lifecycle must handle reload/expiry.
5. **How This Project Implements It** — `CsrfController.Token` calls antiforgery service; Axios service installs `X-CSRF-TOKEN` header for state-changing requests.
6. **Actual Source File and Method References** — `CsrfController.GetToken`, `src/services/Service.js`. Snippet: `options.HeaderName = "X-CSRF-TOKEN";`.
7. **Why This Approach Was Selected** — It matches ASP.NET Core antiforgery validation with credentialed browser requests.
8. **Alternative Approaches** — SameSite cookie plus BFF/CSRF token service, or bearer Authorization header with no cookie ambient auth.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — If CSRF bootstrap call fails, mutations should fail safely and UI should handle refresh rather than silently remove validation.
10. **Follow-Up Questions with Answers** — **Does CORS permit custom header?** `AllowAnyHeader` is configured for current origin. **Token in localStorage?** Inspect client service; antiforgery request token is not an auth token, but storage strategy matters.
11. **Short Interview-Ready Answer** — “The API issues an antiforgery request token and the Axios client attaches it as `X-CSRF-TOKEN`; browser sends the paired cookie. Credentialed CORS allows the request. A failed token bootstrap should block mutations and provide a recoverable error.”

## R82. How does guest auth handling affect API calls?

1. **Question** — Why avoid protected requests for guests?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Auth-aware request orchestration.
4. **Detailed Explanation** — Calling protected APIs before session state is known causes noise and misleading 401s. UI should distinguish anonymous public requests from authenticated resources.
5. **How This Project Implements It** — Git history contains a guest-auth API fix; AuthContext and shared service manage session state; customer cart endpoints require Customer role.
6. **Actual Source File and Method References** — `AuthContext.jsx`, `Service.js`, commit `7e044ec`. Snippet: `[Authorize(Roles = "Customer")]` on CartController.
7. **Why This Approach Was Selected** — Guest users can browse without authentication and should not trigger customer-only calls.
8. **Alternative Approaches** — Public endpoint returning optional user data or declarative query enable flags.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Auth state starts unknown during page load; premature request may redirect an unauthenticated visitor before `/Auth/me` resolves.
10. **Follow-Up Questions with Answers** — **How avoid flash?** Model loading/authenticated/guest states. **What is evidence?** Commit message establishes change intent; source and tests still needed to prove all paths.
11. **Short Interview-Ready Answer** — “Guest browsing should not issue customer-only requests. The history records a fix to prevent protected calls for guests; I’d model auth initialization separately from anonymous state and test cold-load navigation.”

## R83. What does Vite configure for local development?

1. **Question** — Why enable HTTPS and a specific port?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Dev server, TLS and browser cookie constraints.
4. **Detailed Explanation** — Secure cookies require secure contexts, and cross-origin frontend/API requests require CORS. Local TLS provides a closer browser behavior match, though self-signed certificates are not production TLS.
5. **How This Project Implements It** — Vite uses React and Basic SSL plugins, HTTPS true, port 5173.
6. **Actual Source File and Method References** — `CakeStudio_React/vite.config.js`. Snippet: `server: { https: true, port: 5173 }`.
7. **Why This Approach Was Selected** — Local testing of Secure cookies and CSRF behavior.
8. **Alternative Approaches** — Local reverse proxy with trusted dev cert, or same-origin dev proxy.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — API CORS allows only localhost:5173; changing the dev port/origin breaks credentialed browser calls.
10. **Follow-Up Questions with Answers** — **Is certificate production-ready?** No; Basic SSL is local dev. **Where frontend hosted?** Unverified.
11. **Short Interview-Ready Answer** — “Vite serves HTTPS on port 5173 through Basic SSL so the browser can exercise Secure cookies. That is local setup only; production TLS and frontend hosting are not configured in this repository.”

## R84. What test tooling exists on the frontend?

1. **Question** — Are React UI tests configured?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Test tooling evidence versus runtime dependency.
4. **Detailed Explanation** — UI tests require a runner/assertion/DOM environment and test files. A browser automation dependency used by server code does not establish frontend test coverage.
5. **How This Project Implements It** — `package.json` defines dev/build/lint/preview only; no Vitest/Jest/Testing Library script or test files identified.
6. **Actual Source File and Method References** — `CakeStudio_React/package.json`. Snippet: `"lint": "eslint ."`.
7. **Why This Approach Was Selected** — Repository currently emphasizes manual UI/build/lint workflow; rationale not recorded.
8. **Alternative Approaches** — Vitest + React Testing Library; Playwright browser tests in a separate test project.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Guest-to-auth cart merge and CSRF interceptor behavior can regress without UI/API integration tests.
10. **Follow-Up Questions with Answers** — **Tests run?** No recorded run in audit. **What add first?** Cart, login, checkout and payment pending states.
11. **Short Interview-Ready Answer** — “The frontend manifest has build and ESLint scripts but no UI test runner/script. I would add component tests for auth/cart and browser tests for checkout; server-side Playwright PDF rendering is not frontend E2E coverage.”

## R85. What CI stages are configured?

1. **Question** — What does the GitHub Actions pipeline run?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Continuous integration evidence.
4. **Detailed Explanation** — CI is automated validation on pushes/PRs; CD deploys artifacts. Workflow files provide exact steps and triggers.
5. **How This Project Implements It** — `.github/workflows` is empty; no pipeline steps or automated gates are evidenced.
6. **Actual Source File and Method References** — `.github/workflows/` directory; `package.json` scripts. Snippet: `"build": "vite build"`.
7. **Why This Approach Was Selected** — No CI configuration is present; do not invent rationale.
8. **Alternative Approaches** — GitHub Actions job for dotnet test, npm lint/build, artifact upload, and later deployment gates.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Local modified build outputs cannot prove a clean build or CI result.
10. **Follow-Up Questions with Answers** — **Test status?** Seven test facts in source, execution unmeasured. **Pipeline build duration?** Not measured.
11. **Short Interview-Ready Answer** — “There is no workflow under `.github/workflows`, so I can’t claim CI or CD. The project exposes npm lint/build scripts and a .NET test project, which are candidates for a future pipeline.”

## R86. What is the actual deployment topology?

1. **Question** — Trace local code to production deployment.
2. **Difficulty** — Senior.
3. **Technical Concept** — Deployment architecture and evidence boundaries.
4. **Detailed Explanation** — A deployable topology requires app hosts, database, network/TLS, secrets, static routing, observability and release process. Repository source may only evidence local development.
5. **How This Project Implements It** — README describes local dotnet/Vite commands and says live frontend/API “Coming soon”; no Docker/hosting config/workflow is present.
6. **Actual Source File and Method References** — `README.md`, `vite.config.js`, `Program.cs`. Snippet: `builder.Services.AddHangfireServer();`.
7. **Why This Approach Was Selected** — Deployment intent is not established by source; avoid attributing infrastructure.
8. **Alternative Approaches** — Containerized API/worker and static frontend on cloud hosting, or managed App Service + SQL.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Local CORS origin and HTTPS settings will not automatically match hosted frontend/API origins.
10. **Follow-Up Questions with Answers** — **Environment count?** Only local evidenced. **Successful deployments?** Not verified.
11. **Short Interview-Ready Answer** — “I can describe local development and the API’s runtime configuration, but this repository does not show a production host or pipeline. I would first document frontend/API/database environments, secret injection, CORS and routing, then capture release evidence.”

## R87. How should SPA routing and API routing coexist?

1. **Question** — What deployment rewrite behavior is needed?
2. **Difficulty** — Senior.
3. **Technical Concept** — Client-side route fallback versus API route ownership.
4. **Detailed Explanation** — Deep links to React routes must return SPA `index.html`, while `/api/*` must route to backend and static assets must remain static. Incorrect catch-all can mask API 404s.
5. **How This Project Implements It** — React Router handles client routes; API maps controllers. No production reverse proxy/host rewrite config exists in repo.
6. **Actual Source File and Method References** — `src/routes/Route.js`, `Program.cs`. Snippet: `app.MapControllers();`.
7. **Why This Approach Was Selected** — SPA navigation uses client-side routing; actual host routing is unknown.
8. **Alternative Approaches** — Same-origin reverse proxy, separate domains with explicit CORS, server-side rendered routing.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Refreshing `/my-account/orders` can return host 404 if fallback rewrite is absent.
10. **Follow-Up Questions with Answers** — **How verify?** Deploy and request deep link plus `/api` path, record status/body. **Could UseStaticFiles conflict?** API host serves its wwwroot, but separate frontend hosting is unverified.
11. **Short Interview-Ready Answer** — “React Router needs the static host to fall back to `index.html` for frontend paths while preserving API routing. There is no hosting rewrite file in the repo, so deep-link behavior is an unverified deployment requirement.”

## R88. How does CORS support cookie requests?

1. **Question** — Why are credentials and a specific origin configured?
2. **Difficulty** — Senior.
3. **Technical Concept** — Browser cross-origin policy and credentialed requests.
4. **Detailed Explanation** — Credentialed CORS cannot use wildcard origin; server must allow exact origin and credentials, and preflight must allow methods/headers.
5. **How This Project Implements It** — `ReactPolicy` allows `https://localhost:5173`, any headers/methods, credentials; Axios uses `withCredentials`.
6. **Actual Source File and Method References** — `Program.cs`, `Service.js`. Snippet: `.WithOrigins("https://localhost:5173").AllowAnyHeader().AllowAnyMethod().AllowCredentials();`.
7. **Why This Approach Was Selected** — It supports local frontend/API origins with cookies and CSRF header.
8. **Alternative Approaches** — Same-origin reverse proxy to avoid CORS, or environment-specific allowlist.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Production frontend origin is not in this fixed policy; requests may fail once deployed elsewhere.
10. **Follow-Up Questions with Answers** — **Wildcard safe?** Not with credentials. **What test?** Browser preflight and cookie request across each environment.
11. **Short Interview-Ready Answer** — “The API permits one exact local HTTPS origin and credentials, while Axios opts into cookies. Production origin configuration is not shown, so it must be environment-specific and tested with preflight.”

## R89. What observability exists for operations?

1. **Question** — Can operators see health, errors and queue status?
2. **Difficulty** — Senior.
3. **Technical Concept** — Logs, metrics, traces and health probes.
4. **Detailed Explanation** — Logs capture events; metrics show rates/latency; traces connect dependencies; health probes support orchestration. These are distinct capabilities.
5. **How This Project Implements It** — Serilog console/daily file and ILogger messages; Hangfire dashboard is mapped. No health checks or centralized telemetry configuration was identified.
6. **Actual Source File and Method References** — `Program.cs`, `GlobalExceptionMiddleware`, background jobs. Snippet: `.WriteTo.Console()`.
7. **Why This Approach Was Selected** — Local logs and dashboard provide basic development visibility.
8. **Alternative Approaches** — OpenTelemetry instrumentation with metrics/traces and hosted collector; readiness/liveness probes.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — A healthy HTTP process may have broken SQL or failing queue; process-up alone is insufficient health.
10. **Follow-Up Questions with Answers** — **Monitoring tool?** Not evidenced. **Availability?** Not measured.
11. **Short Interview-Ready Answer** — “The project has Serilog logs and a Hangfire dashboard route, but no verified health endpoint or centralized metrics/tracing. Production troubleshooting would need dependency health and queue/job telemetry.”

## R90. What build and lint commands are declared?

1. **Question** — How would you validate the frontend and backend locally?
2. **Difficulty** — Intermediate.
3. **Technical Concept** — Reproducible local validation.
4. **Detailed Explanation** — Lockfiles and SDK versioning support reproducibility; build, lint and tests validate different concerns. A declared script is not a passing result.
5. **How This Project Implements It** — React package scripts include `npm run build`, `npm run lint`; .NET test csproj uses xUnit packages. No validation was executed during audit.
6. **Actual Source File and Method References** — `CakeStudio_React/package.json`, `backend/CakeStudio.Tests/CakeStudio.Tests.csproj`. Snippet: `"preview": "vite preview"`.
7. **Why This Approach Was Selected** — Vite scripts expose common dev/build/lint commands.
8. **Alternative Approaches** — CI matrix with locked SDK/Node, format/analyzer checks and artifact retention.
9. **Real-World / Project-Specific Failure or Edge-Case Example** — Existing bin/obj files are modified locally, so their presence does not prove a clean restore/build.
10. **Follow-Up Questions with Answers** — **Build status?** NOT MEASURED. **Test pass count?** NOT MEASURED.
11. **Short Interview-Ready Answer** — “The frontend declares Vite build and ESLint scripts, and the backend has an xUnit project. The audit intentionally did not run them, so I can state the commands exist but not that they currently pass.”
