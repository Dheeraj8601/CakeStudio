# CakeStudio CSRF and HttpOnly Cookie Security Deep Dive

## Scope and evidence

This guide is based on the current source under `backend/CakeStudio.API`, `backend/CakeStudio.Infrastructure`, and `CakeStudio_React`, plus repository configuration and the previous audit reports. It does not change application files.

**Verified in current source:** JWT bearer authentication reads an `access_token` cookie; access and refresh cookies are HttpOnly, Secure and `SameSite=None`; ASP.NET Core antiforgery is registered globally for unsafe MVC requests; a request token is returned from `GET /api/Csrf/token`; Axios sends it as `X-CSRF-TOKEN`; CORS allows credentialed requests only from `https://localhost:5173`.

**Runtime evidence caveat:** `backend/CakeStudio.API/Logs/log-20261004.txt` contains historical `InvalidOperationException` entries saying the `AutoValidateAntiforgeryTokenAuthorizationFilter` service was not registered, followed later in that file by antiforgery authorization failures. These are local runtime logs and may reflect an earlier build/configuration than current source. Current `Program.cs` uses `AddControllersWithViews` and `AddAntiforgery`; this source inspection does not establish a fresh successful run. No tests were executed for this guide.

**Not evidenced:** production origin, reverse proxy, rewrite rules, deployed TLS, data-protection key persistence/sharing, or production cookie behavior. No NGINX, Vercel, Netlify, Docker, or hosting configuration was found. The frontend runtime `public/config.js` currently points to local API URLs; do not treat it as production configuration.

## 1. CSRF fundamentals

Cross-Site Request Forgery (CSRF) tricks a user’s browser into sending a request to a site where the user is already authenticated. The attacker usually cannot read the response because of the browser’s same-origin policy, but reading is not required to cause a state change.

Example attack sequence:

1. A user signs in to CakeStudio. The browser stores `access_token` and `refresh_token` cookies for `localhost` (or, in a real deployment, the API host).
2. The user visits an attacker-controlled page while still signed in.
3. That page attempts to submit a form or issue a request to the API, such as a payment/refund/order mutation.
4. If cookie policy allows the relevant cookie to accompany that request, the browser supplies it automatically. The attacker does not need to know the JWT value.
5. If the server accepts the cookie-authenticated state change without another proof, it may process the action as the user.

Browsers attach cookies according to cookie scope and request context; JavaScript on the attacking site does not need to read the cookie. This is why `HttpOnly` alone does not stop CSRF.

State-changing methods such as `POST`, `PUT`, `PATCH`, and `DELETE` are the normal CSRF protection target. `GET`, `HEAD`, and other safe methods should not change application state. If a `GET` endpoint performs a mutation, it is unsafe by design and cookie/CSRF protections will be weaker or skipped by frameworks. CakeStudio’s Axios interceptor adds an antiforgery header to POST/PUT/PATCH/DELETE. ASP.NET’s `AutoValidateAntiforgeryTokenAttribute` validates unsafe methods and intentionally does not require a token for safe methods.

## 2. Why CSRF protection is needed — and when it is not

CakeStudio authenticates requests using cookies, which are ambient browser credentials: the browser may attach them even when a request is initiated from another site. If a state-changing API route accepts only the cookie, an attacker can potentially cause a logged-in browser to submit an unwanted operation.

This is different from:

- **XSS:** attacker-controlled script executes in the trusted application origin. XSS can read page data and issue authenticated requests. HttpOnly limits direct access to auth-cookie values, but XSS can still perform actions from the page and read accessible API responses.
- **CSRF:** attacker-controlled origin induces the browser to send a request with ambient credentials. It often cannot read the response.
- **CORS:** browser policy controls whether cross-origin scripts can read responses and, for non-simple requests, whether preflight permits the request. CORS is not a general CSRF defense; a cross-site HTML form can send some requests without permission to read the result. Non-browser clients are not constrained by CORS.

CSRF token defenses are usually unnecessary for credentials that the browser does not attach automatically, such as a bearer token deliberately added from JavaScript to an `Authorization` header. That reduces classic CSRF exposure but makes token theft through XSS more direct. Cookie authentication should keep CSRF protection even when cookies are HttpOnly.

## 3. HttpOnly cookies, SameSite and the trade-off

### HttpOnly

`HttpOnly=true` prevents normal page JavaScript from reading a cookie with `document.cookie`. That reduces straightforward token exfiltration during an XSS incident. The browser still attaches that cookie to eligible requests, so HttpOnly is not a CSRF control.

### Storage trade-offs

| Storage/transport | XSS token theft | Classic CSRF | Project relevance |
|---|---|---|---|
| `localStorage` bearer token | JavaScript executing in origin can read and exfiltrate token | Usually less exposed because browser does not automatically attach it; app code must add header | Not the current auth-token design |
| HttpOnly auth cookie | Direct JS read blocked; XSS can still act as user | Vulnerable without SameSite and/or request-token defenses | Current access and refresh token design |
| In-memory bearer token | Less persistent; XSS can still read/use while page lives | Usually not automatically attached | Not the current design |

There is no universal “secure” storage choice: cookie transport trades reduced direct token readability for the need to defend state-changing requests against CSRF.

### SameSite

- `Strict`: cookie is withheld in most cross-site navigations/requests. Strong CSRF reduction but can disrupt inbound links and federated flows.
- `Lax`: generally sent for same-site requests and some top-level safe navigations; not a complete defense for all application behavior.
- `None`: permits cross-site cookie sending and requires `Secure` in modern browsers. Use only when a genuinely cross-site frontend/API deployment needs it, and pair it with CSRF validation.

CakeStudio sets access, refresh and antiforgery cookies to `SameSite=None` and `Secure=true`. Its current Vite origin is `https://localhost:5173` and the API is configured for `https://localhost:7120`: these are **cross-origin** because ports differ, while they are generally **same-site** because scheme and host match. Ports are part of an origin but not the site calculation. The code comments in `AuthCookieService` still mention frontend `http://localhost:5173`, which conflicts with current Vite HTTPS and CORS config; treat the comments as stale.

### Secure, Path and Domain

- `Secure=true` restricts sending to HTTPS. It protects transport in normal browser behavior; it does not prevent CSRF.
- `Path="/"` makes the cookie available across API paths on its host.
- No `Domain` is assigned in `AuthCookieService`, so cookies are host-only. Cookies are not scoped by port; a cookie for `localhost` can be sent to the API port if other rules permit.
- Access cookie expiry is `JwtSettings:ExpiryMinutes`; refresh expiry is set to seven days. There is no explicit `Domain` or `MaxAge` configuration in the shown auth cookie code.

### Antiforgery token pattern

CakeStudio uses ASP.NET Core’s built-in antiforgery mechanism. `GetAndStoreTokens` returns a request token in JSON and sets the paired antiforgery cookie. The cookie itself is HttpOnly; JavaScript keeps the **request token** in module memory and echoes it in a custom header. The backend validates the cookie/request-token pair. This is not a JavaScript-readable double-submit cookie implementation.

## 4. CakeStudio request and authentication flow

### Login

1. React calls `POST Auth/login` through the shared Axios client.
2. `AuthService.LoginAsync` looks up the user and verifies the submitted password using `IPasswordService`; successful auth creates access/refresh tokens and stores refresh-token state.
3. `AuthController.Login` calls `IAuthCookieService.SetAuthCookies` and responds with success/message, not raw token values.
4. `AuthCookieService` sets HttpOnly Secure access/refresh cookies. It also sets a non-HttpOnly `has_session` cookie with `SameSite=Lax` as a client-visible session hint. This hint is not a credential and must not be used as authorization evidence.

### CSRF bootstrap and state-changing call

1. The first unsafe Axios request calls `getCsrfToken()` if the module-level token is not already present.
2. Axios sends `GET Csrf/token` with credentials (`withCredentials: true`).
3. `CsrfController.GetToken` calls `IAntiforgery.GetAndStoreTokens(HttpContext)` and returns `tokens.RequestToken`; the framework also sets its antiforgery cookie.
4. Axios stores the request token in memory and puts it into `X-CSRF-TOKEN` for POST/PUT/PATCH/DELETE.
5. ASP.NET’s globally registered `AutoValidateAntiforgeryTokenAttribute` validates unsafe MVC requests. The authenticated JWT is separately extracted from `access_token` by JwtBearer’s `OnMessageReceived` event.

### Refresh

On a 401, the Axios response interceptor avoids refreshing login, refresh, Google-login and logout calls. For other requests, it marks the original request `_retry`, posts to `Auth/refresh-token`, and retries the original request after the API replaces cookies. The refresh POST passes through the request interceptor and therefore receives a CSRF token. The server reads `refresh_token` from the HttpOnly cookie, validates/rotates it through AuthService, and returns no token in JSON.

### Stripe webhook exception

The global antiforgery filter would normally protect unsafe MVC actions, but Stripe cannot fetch the browser CSRF token. `StripeWebhookController.Webhook` is explicitly marked `[IgnoreAntiforgeryToken]`; it verifies the `Stripe-Signature` header using the configured webhook secret before processing. This is a narrow exception with a different authenticating mechanism, not an unprotected browser route.

## 5. Exact source snippets and explanation

### Global antiforgery registration — `backend/CakeStudio.API/Program.cs` (104–130)

```csharp
builder.Services.AddControllersWithViews(options =>
{
    options.Filters.Add(
        new AutoValidateAntiforgeryTokenAttribute());
});

builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-CSRF-TOKEN";
    options.Cookie.Name = "XSRF-TOKEN-COOKIE";
    options.Cookie.HttpOnly = true;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.SameSite = SameSiteMode.None;
});
```

- `AddControllersWithViews` registers MVC services and applies the filter globally.
- `AutoValidateAntiforgeryTokenAttribute` validates unsafe HTTP methods; GET/HEAD/OPTIONS are normally exempt.
- `HeaderName` tells ASP.NET to accept the request token in the custom header used by Axios.
- `Cookie.Name` names the framework antiforgery cookie. It is distinct from auth cookies.
- `HttpOnly=true` protects the antiforgery cookie from direct JavaScript reads; the separate request token is returned by the endpoint.
- `SecurePolicy.Always` requires HTTPS for that cookie.
- `SameSite=None` allows cross-site requests to carry this cookie and therefore relies on the request-token validation. Since the current local pair is cross-origin but same-site, `None` may be broader than necessary for this exact local topology.

### Antiforgery token endpoint — `backend/CakeStudio.API/Controllers/CsrfController.cs` (23–35)

```csharp
[HttpGet("token")]
public IActionResult GetToken()
{
    var tokens = _antiforgery.GetAndStoreTokens(HttpContext);
    return Ok(new { token = tokens.RequestToken });
}
```

- This is a safe GET that bootstraps the pair; it should not mutate business state.
- `GetAndStoreTokens` causes ASP.NET Core to create/store the cookie token and returns a request token.
- The request token is returned in the same-origin API response body to the allowed frontend. It is held in JS memory, then echoed in the configured header.
- Token endpoint should remain callable before authentication because login/register are themselves unsafe requests. It must remain CORS-restricted and must not expose secrets.

### Auth cookie creation — `backend/CakeStudio.Infrastructure/Services/AuthCookieService.cs` (25–97)

```csharp
response.Cookies.Append("access_token", accessToken,
    new CookieOptions
    {
        HttpOnly = true,
        Secure = true,
        SameSite = SameSiteMode.None,
        Path = "/",
        Expires = DateTimeOffset.UtcNow.AddMinutes(accessTokenExpiryMinutes),
        IsEssential = true
    });

response.Cookies.Append("refresh_token", refreshToken,
    new CookieOptions
    {
        HttpOnly = true,
        Secure = true,
        SameSite = SameSiteMode.None,
        Path = "/",
        Expires = DateTimeOffset.UtcNow.AddDays(7),
        IsEssential = true
    });

response.Cookies.Append("has_session", "1",
    new CookieOptions
    {
        HttpOnly = false,
        Secure = true,
        SameSite = SameSiteMode.Lax,
        Path = "/"
    });
```

- Access token lifetime comes from `JwtSettings:ExpiryMinutes`; refresh lifetime is seven days here.
- Auth tokens are HttpOnly; `has_session` is intentionally readable but only a UI hint.
- `Path="/"` includes all paths on cookie host. `Domain` is absent, so host-only.
- Secure + None is a valid pair for cross-site cookie transport; it requires HTTPS.
- The frontend/API origin comments earlier in this file say HTTP for the frontend, while Vite/CORS currently use HTTPS. Update comments/config only as a separate code change; this guide does not modify them.
- Deletion code uses matching Secure/SameSite/Path options, important because cookie deletion must target the same cookie scope.

### JWT cookie extraction — `backend/CakeStudio.API/Program.cs` (267–307)

```csharp
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = jwtSettings["Issuer"],
        ValidAudience = jwtSettings["Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(jwtSettings["Key"]!))
    };
    options.Events = new JwtBearerEvents
    {
        OnMessageReceived = context =>
        {
            if (context.Request.Cookies.TryGetValue("access_token", out var accessToken))
                context.Token = accessToken;
            return Task.CompletedTask;
        }
    };
});
```

Validation checks issuer, audience, expiration and signature key. The event explicitly reads the cookie because the default bearer handler normally expects an Authorization header. CSRF token validation and JWT authentication are separate: the first proves request origin knowledge; the second authenticates the user.

### Axios credentials and CSRF header — `CakeStudio_React/src/services/Service.js` (17–22, 33–64, 94–121)

```javascript
const api = axios.create({
  baseURL: CS_API_BASE_URL,
  withCredentials: true,
});

let csrfToken = null;
let csrfTokenPromise = null;

const getCsrfToken = async () => {
  if (csrfToken) return csrfToken;
  if (!csrfTokenPromise) {
    csrfTokenPromise = api.get("Csrf/token", { skipCsrf: true })
      .then((response) => {
        csrfToken = response.data.token;
        return csrfToken;
      })
      .finally(() => { csrfTokenPromise = null; });
  }
  return csrfTokenPromise;
};

const requiresCsrf = ["post", "put", "patch", "delete"].includes(method);
if (requiresCsrf) {
  const token = await getCsrfToken();
  config.headers["X-CSRF-TOKEN"] = token;
}
```

- `withCredentials` instructs Axios/browser to include cookies on cross-origin requests and accept cookie-setting responses where allowed.
- The promise memoization avoids simultaneous initial token requests; once fulfilled, the token is cached in module memory.
- Only the CSRF bootstrap request skips the interceptor to avoid recursion.
- Mutating methods receive the request token. Safe GET calls do not need it under the framework convention.
- Token cache has no explicit expiration/reacquisition policy beyond a page/module lifetime; a 400 antiforgery failure currently does not appear to clear token and retry bootstrap. This is a hardening opportunity.

### Credentialed CORS and middleware — `backend/CakeStudio.API/Program.cs` (88–98, 331–350)

```csharp
policy.WithOrigins("https://localhost:5173")
    .AllowAnyHeader()
    .AllowAnyMethod()
    .AllowCredentials();

app.UseRouting();
app.UseCors("ReactPolicy");
app.UseGlobalExceptionMiddleware();
app.UseAuthentication();
app.UseRateLimiter();
app.UseAuthorization();
app.MapControllers();
```

`AllowCredentials` is paired with one exact origin rather than `*`. CORS controls browser cross-origin access; it does not replace CSRF validation. Routing runs before CORS/endpoint-aware middleware. The frontend origin is hard-coded to local HTTPS, so production origin behavior is not configured here.

### Webhook antiforgery exception — `backend/CakeStudio.API/Controllers/StripeWebhookController.cs` (47–78)

```csharp
[IgnoreAntiforgeryToken]
[HttpPost]
public async Task<IActionResult> Webhook()
{
    var json = await new StreamReader(Request.Body).ReadToEndAsync();
    stripeEvent = EventUtility.ConstructEvent(
        json, Request.Headers["Stripe-Signature"], webhookSecret);
}
```

The exception is appropriate because Stripe is a server-to-server caller without the browser antiforgery pair. Signature verification is mandatory before event handling. Do not copy `[IgnoreAntiforgeryToken]` to browser-facing POST actions.

### Reference hardening example (not current repository code)

Current source already has explicit antiforgery tokens. If frontend and API remain same-site (same scheme/host, different ports), a possible hardening direction is to use `SameSite=Lax` for auth cookies and antiforgery cookie, then verify browser behavior on all supported flows. If production places frontend/API on different sites, `None; Secure` may be necessary and the explicit antiforgery token must remain.

```csharp
// Reference only: do not paste without validating deployment topology.
options.Cookie.HttpOnly = true;
options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
options.Cookie.SameSite = SameSiteMode.Lax; // only for same-site deployment

// Also validate all origins from environment-specific typed configuration,
// keep AllowCredentials, and never combine credentials with a wildcard origin.
```

For a multi-instance API, persist/share ASP.NET Core Data Protection keys securely so antiforgery tokens remain decryptable across replicas and restarts. Current repository does not show that setup. Consider token refresh on antiforgery 400, explicit startup validation for JWT/CSRF configuration, and an authorized Hangfire dashboard. These are recommendations, not implemented behavior.

## 6. Alternatives to traditional CSRF tokens

| Mechanism | How it works | Pros | Cons | Fit for CakeStudio |
|---|---|---|---|---|
| Synchronizer token | Server creates unpredictable request token bound to session/cookie; client echoes it in header/form | Strong established pattern; server can rotate/revoke | Server-side state/session or framework token machinery; token bootstrap needed | Current ASP.NET antiforgery setup is framework-managed and returns request token + cookie pair |
| Double-submit cookie | Server sets token cookie; client reads value and echoes it; server compares cookie/header, preferably signed/bound | Stateless validation possible; works with APIs | Cookie must be JS-readable, increasing exposure; naive equality is vulnerable to cookie injection; signed variant more complex | Not the current pattern; antiforgery cookie is HttpOnly and request token comes from JSON |
| SameSite | Browser withholds cookies in cross-site contexts according to Strict/Lax/None | Low complexity defense-in-depth | Compatibility/federated navigation nuance; not a complete app-level proof; None allows cross-site | Current auth and antiforgery cookies use None, so token validation is essential |
| Custom request header | Browser scripts cannot usually send non-simple custom headers cross-site without a successful CORS preflight | Useful API layer signal; works well with token | CORS is not universal CSRF defense; simple form requests can still be sent; must validate header/token | Current `X-CSRF-TOKEN` is backed by actual antiforgery validation, not header presence alone |
| Authorization bearer header | JavaScript explicitly attaches token; browser does not add it automatically to attacker form | Reduces classic CSRF | Token accessible to JS is vulnerable to XSS if stored/readable; cross-origin CORS still applies | Not current design; JWT is read from cookie |
| Fetch Metadata (`Sec-Fetch-Site`) | Server rejects suspicious cross-site unsafe requests based on browser-supplied metadata | Low-cost defense-in-depth; no token bootstrap | Not supported uniformly by all clients; does not replace auth/CSRF token for legacy or non-browser clients | Could supplement current antiforgery checks; no Fetch Metadata policy found |

## 7. Security strengths, edge cases and gaps

### Strengths verified in source

- Access and refresh tokens are stored in HttpOnly Secure cookies and not returned by the login/refresh controller response bodies.
- JWT validation checks issuer, audience, lifetime and signing key.
- A dedicated request-token endpoint plus `X-CSRF-TOKEN` header and global unsafe-method validation is configured.
- The Stripe webhook has a narrowly scoped antiforgery exemption and verifies Stripe signature.
- Credentialed CORS is limited to one exact current local origin, rather than wildcard plus credentials.
- The Axios refresh interceptor marks the original request to avoid repeated retry and excludes auth endpoints from refresh recursion.

### Gaps or points to validate

- **Historical filter failure:** local `log-20261004.txt` records a missing `AutoValidateAntiforgeryTokenAuthorizationFilter` service. Current source appears to register MVC views and antiforgery services, but no fresh runtime validation was performed. Reproduce with a clean launch/test in an authorized development environment before claiming the issue is fixed.
- **SameSite breadth:** `None` is used on auth and antiforgery cookies despite current local frontend/API being same-site (different ports). This permits cookies in cross-site contexts where browser policy allows; explicit CSRF token remains necessary. Choose based on actual production site topology.
- **Origin config:** CORS allows only `https://localhost:5173`; `public/config.js` points at `https://localhost:7120`. No production origins/proxy config found. API and client must be configured together for a real deployment.
- **Stale comments:** AuthCookieService comments mention an HTTP frontend while Vite config uses HTTPS and CORS uses HTTPS.
- **Antiforgery token lifecycle:** frontend caches token in module memory. A stale/expired token can produce a rejected mutation; current source does not visibly clear/re-fetch on antiforgery failure.
- **Cross-tab/concurrent refresh:** refresh rotation plus concurrent 401s can cause requests to race; the interceptor has `_retry` per request but no evident shared refresh promise for all failing requests.
- **Data Protection:** ASP.NET antiforgery relies on data-protection keys. Shared persistence/rotation for replicas is not evidenced.
- **Authorization:** CSRF proves request originated with access to token flow, not that user may perform action. Route/resource authorization is inconsistent in some controllers and must be audited separately.
- **Password storage:** independent critical issue: `PasswordService` uses unsalted SHA-256. HttpOnly/CSRF do not fix password-at-rest risks.
- **GET semantics:** ensure all GET endpoints remain side-effect free; global auto validation excludes safe methods.
- **Dashboard:** Hangfire dashboard is mapped without visible auth filter; deployment/network exposure is unknown.

## 8. Project-specific interview questions and answers

### Q1. Why does CakeStudio need CSRF protection if its JWT is HttpOnly?

**Detailed answer:** HttpOnly prevents JavaScript from reading the token, reducing direct cookie theft through `document.cookie`. The browser still attaches it automatically, so a hostile site could try to trigger a state-changing request. CakeStudio therefore uses ASP.NET antiforgery request tokens in addition to HttpOnly cookies. The request token is read by the legitimate React origin and echoed in `X-CSRF-TOKEN`; the API validates it with its antiforgery cookie.

**30-second answer:** “HttpOnly protects token confidentiality from ordinary JavaScript, but the browser still sends the cookie automatically. That creates CSRF risk. CakeStudio pairs its HttpOnly auth cookies with an ASP.NET antiforgery token sent in `X-CSRF-TOKEN` for unsafe requests.”

### Q2. Trace a mutating request from React to controller authorization.

**Detailed answer:** Axios is configured with `withCredentials`. Its request interceptor detects POST/PUT/PATCH/DELETE, fetches `GET Csrf/token` once if needed, caches the returned request token, and adds `X-CSRF-TOKEN`. Browser sends the auth and antiforgery cookies to the API. JwtBearer reads `access_token`; the global MVC antiforgery filter validates the pair; endpoint authorization then checks user/role policy. CORS permits the local exact origin and credentialed response access.

**30-second answer:** “The Axios client sends credentials and adds an antiforgery header on unsafe methods. ASP.NET validates the CSRF pair, JWT middleware extracts the access cookie, and authorization policies decide access. CORS allows only the configured local frontend origin.”

### Q3. Is CORS the CSRF defense in this project?

**Detailed answer:** No. CORS allows `https://localhost:5173` with credentials and permits headers/methods. It controls whether browser JavaScript can access cross-origin responses and whether certain requests pass preflight. It does not stop every request from being sent, particularly simple form submissions, and does not constrain non-browser clients. The actual CSRF control is the antiforgery filter plus request token.

**30-second answer:** “CORS is not the CSRF defense. It limits which browser origin can use/read credentialed API responses. The backend’s antiforgery validation checks a request token on unsafe methods, which protects against forged form-style requests as well.”

### Q4. Why is the Stripe webhook exempt from antiforgery validation?

**Detailed answer:** Stripe’s server cannot obtain CakeStudio’s browser antiforgery token, and the callback is not authenticated by the browser’s auth cookie. The controller uses `[IgnoreAntiforgeryToken]` only on the webhook and validates the `Stripe-Signature` against the configured webhook secret before processing. The exemption must remain narrowly scoped; browser-facing POST routes still need CSRF.

**30-second answer:** “The webhook is server-to-server, so browser CSRF tokens do not apply. It has a narrow antiforgery exemption and verifies Stripe’s signature before handling events. I would not exempt other POST routes.”

### Q5. Are the local frontend and API same-origin or cross-origin?

**Detailed answer:** Vite uses `https://localhost:5173`, and API config/CORS uses the same scheme/host with port 7120. They are different origins because ports differ, so CORS and Axios credentials are needed. They are generally same-site because scheme and host match; SameSite is not port-based. Auth cookies have no Domain setting, so are host-only; ports do not scope cookies. Current `SameSite=None` is broader than the local topology may need, but actual production topology is unknown.

**30-second answer:** “They’re cross-origin because the ports differ, but same-site because scheme and host match. CORS is still needed for the browser, while cookie SameSite calculation does not include the port. Production topology is not in the repository.”

### Q6. What does the `has_session` cookie do, and can it be trusted?

**Detailed answer:** `AuthCookieService` sets `has_session=1` as a non-HttpOnly, Secure, Lax cookie. It appears intended as a frontend-readable hint. It is not the JWT, may be forged by client-side code, and must never authorize API requests. The API authenticates using HttpOnly `access_token` and validates JWT claims.

**30-second answer:** “`has_session` is a readable UI hint only. It is not an authentication credential and can be modified client-side. Server authorization must rely on the validated JWT cookie and resource/role checks.”

### Q7. What happens when the CSRF token is stale?

**Detailed answer:** Axios caches a request token in module memory and sends it with unsafe requests. If ASP.NET rejects it, the client should surface the failure and ideally clear/re-fetch the token once before a safe retry. Current source does not visibly implement that antiforgery-specific refresh path. Blindly retrying non-idempotent actions is risky; use explicit failure handling and idempotency where relevant.

**30-second answer:** “The client caches the token for the page lifetime, but I don’t see a specific stale-token recovery path. I’d clear and fetch a new token after a CSRF rejection, while avoiding blind replay of non-idempotent actions.”

### Q8. What race can happen with refresh-token rotation?

**Detailed answer:** If several API requests fail with 401 simultaneously, each response interceptor can call refresh. Since backend rotates a persisted refresh token, one request may invalidate the cookie used by another. `_retry` prevents one request from retrying repeatedly, but it is not a shared single-flight refresh lock. A shared promise/queue and atomic server rotation are appropriate hardening steps.

**30-second answer:** “Multiple simultaneous 401s can trigger competing refresh requests and race token rotation. The client marks each original request once but has no obvious shared refresh promise. I’d serialize refresh and test concurrent failures.”

### Q9. What are the most important security improvements?

**Detailed answer:** First confirm a clean current runtime because historical logs record antiforgery filter registration errors. Then align CORS and URL config per environment, choose SameSite based on deployment site topology, add antiforgery token refresh behavior, persist Data Protection keys for replicas, serialize refresh rotation, audit all route/resource authorization, protect Hangfire dashboard, and replace unsalted SHA-256 password hashing. Add integration tests for missing/invalid CSRF, cookie flags, role/ownership matrix, webhook signature, and concurrent refresh.

**30-second answer:** “I’d validate the current antiforgery setup in a clean run, then address route authorization, password KDF, token refresh races, multi-instance Data Protection, and dashboard access. I’d add integration tests before making stronger security claims.”

## 9. Safe verification checklist

These are proposed checks, not actions performed during this analysis:

1. In a disposable development environment, confirm `GET /api/Csrf/token` returns a request token and sets the antiforgery cookie.
2. Confirm POST/PUT/PATCH/DELETE without a token is rejected, and the same request with cookie + header is accepted when otherwise authorized.
3. Confirm a rejected CORS origin cannot read credentialed responses; separately test that CORS is not being mistaken for the CSRF control.
4. Confirm login response body contains no JWTs and inspect Set-Cookie flags for `access_token`, `refresh_token`, `has_session`, and antiforgery cookie.
5. Test local HTTPS, production HTTPS, logout deletion, refresh expiry, stale antiforgery token, concurrent 401 refresh, and multiple API replicas if applicable.
6. Verify Stripe webhook invalid-signature requests fail and valid test-mode events process idempotently.
7. Review historical antiforgery error logs against the exact source commit/build that produced them; do not infer current behavior from old logs alone.

No production endpoint or destructive action is needed to read this guide. Use only a controlled test environment for runtime verification.
