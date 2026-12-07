<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Security and sign-in</sub>

# Security and sign-in

**By the end of this chapter you will be able to add sign-in to a CodeBrix.WebPlatform application - accounts, sessions that renew themselves, sign-out that takes effect at once in every tab - and to know exactly which protections the platform gives every site and which ones are your application's to write.** The backend half is ASP.NET Core with a few platform rules on top; the frontend half is a handful of Rust functions around one session signal. Every sample below is real code from the WorkSite sample in the CodeBrix.WebPlatform repository unless it is introduced as a pattern.

The chapter follows the order you would build it in: what the platform already does, the pipeline that holds it together, sign-in on the backend, authorization on actions and hubs, the request marker and the Origin check, the security headers and the Content-Security-Policy, sign-in in the frontend, and private downloads. The database half of sessions - the `sessions` table and its repository - is in [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md).

## What the platform does, and what is yours

A backend that makes the Backend library's two calls (`AddPlatformBackend` and `UsePlatformBackend`) gets a set of protections on every answer without writing them. Sign-in itself stays the application's: the platform does not choose how users prove who they are, it only fixes the rules every answer follows.

| Protection | Who provides it | Where in this chapter |
| --- | --- | --- |
| The X-Requested-With check on every state-changing request below `/api` | the platform, from the marker the backend declares | [The request marker](#the-request-marker) |
| The Origin check on every request below `/api/hubs` | the platform | [The hub Origin check](#the-hub-origin-check) |
| `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` | the platform | [Security headers](#security-headers) |
| The Content-Security-Policy | the platform sends it; the application supplies it (no default) | [The Content-Security-Policy](#the-content-security-policy) |
| The standard error body, and the empty 401 | the platform | [The platform rules for who may call](#the-platform-rules-for-who-may-call) |
| Renewing an expired session in the frontend, once, and retrying | the platform's shared crate, from the action the backend marks | [The one action that renews a session](#the-one-action-that-renews-a-session) |
| Authentication, sessions, password checks | the application (WorkSite: JWTs in HttpOnly cookies) | [Sign-in on the backend](#sign-in-on-the-backend) |
| Authorization on every record | the application | [Authorization on actions, records and hubs](#authorization-on-actions-records-and-hubs) |
| Rate limits, HSTS | the application | [Rate limits](#rate-limits), [The pipeline](#the-pipeline-holds-it-together) |

The frontend is WebAssembly served by the same site, so the session can ride in cookies the page's code can never read. That one fact shapes the whole design: there is no token in the frontend, no token in local storage, and nothing a script injected into the page could steal.

## The pipeline holds it together

The order of the middleware decides which answers get the security headers, which requests the platform's checks refuse before your code runs, and whether a controller or a built frontend file answers an address. The AGENT-README of the CodeBrix.WebPlatform repository gives the order in its example of the two calls, in [`AGENT-README.txt`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt), BACKEND API REFERENCE: THE TWO CALLS:

```csharp
    var builder = WebApplication.CreateBuilder(args);
    builder.Services.AddControllers();
    builder.Services.AddSignalR();
    builder.Services.AddAuthentication(...);      // the application's own
    builder.Services.AddAuthorization();
    builder.Services.AddPlatformBackend(options =>
    {
        options.ContentSecurityPolicy =
            "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; "
            + "style-src 'self'; img-src 'self' data:; connect-src 'self'; "
            + "base-uri 'self'; form-action 'self'; frame-ancestors 'none'";
    });
    var app = builder.Build();

    if (!app.Environment.IsDevelopment())
    {
        app.UseHsts();             // BEFORE: whatever must see every answer
    }

    app.UsePlatformBackend();      // the platform's part of the pipeline
    app.UseRouting();              // AFTER, in this order: the application's
    app.UseRateLimiter();          //   own routing, rate limiter,
    app.UseAuthentication();       //   authentication, authorization,
    app.UseAuthorization();        //   controllers and hubs
    app.MapControllers();
    app.MapHub<ClockHub>(WireHubAttribute.GetPath(typeof(ClockHub)));
    await app.RunAsync();
```

WorkSite keeps the same order in one extension method, [`WorkSitePipeline.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Startup/WorkSitePipeline.cs):

```csharp
/// <summary>Builds the request pipeline.</summary>
public static class WorkSitePipeline
{
    /// <summary>
    /// HSTS outside Development, the platform backend (security headers, contract error bodies,
    /// cross-site request protection for the API and for the hubs, the built frontend in
    /// frontend-built/ served as its manifest says, and any files of WorkSite's own in wwwroot/),
    /// rate limiting, authentication, the
    /// controllers and the hubs.
    /// </summary>
    /// <param name="app">The application.</param>
    /// <returns>The same application.</returns>
    public static WebApplication UseWorkSite(this WebApplication app)
    {
        if (!app.Environment.IsDevelopment())
        {
            app.UseHsts();
        }

        app.UsePlatformBackend();

        app.UseRouting();
        app.UseRateLimiter();
        app.UseAuthentication();
        app.UseAuthorization();

        app.MapControllers();
        app.MapWorkSiteHubs();
        return app;
    }
}
```

Three rules come with it. HSTS, and anything else that must be on every answer - the platform's own refusals and static files included - goes BEFORE `UsePlatformBackend`. Everything else of the application goes AFTER it, starting with its own `app.UseRouting()`: without that call `WebApplication` puts routing at the very start of the pipeline, and a controller then wins over a served file at the same address. And the application's part keeps the order routing, rate limiter, authentication, authorization, controllers, hubs.

Inside `UsePlatformBackend`, the pieces run in this order, each only when its option is on: the compression of the backend's answers (off by default), the security headers, the standard body for a request the server refuses while it is read, the standard body for bodiless 4xx answers below `/api`, the offline check, the X-Requested-With check, the hub Origin check, and the served frontend files. [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) covers the serving; the rest is this chapter.

## The platform rules for who may call

The generated frontend client is written from the backend's metadata, so whatever the backend configures at run time is invisible to it. The platform's rules for who may call are therefore declared on the code. From the AGENT-README's THE PLATFORM RULES:

- **Every action is covered by `[Authorize]` or `[AllowAnonymous]`**, on the action or on its controller. Every hub class carries one of them. A global authorization filter or fallback policy cannot be seen and does not count.
- **Every error answer is the standard error body** (`application/problem+json`), including the ones ASP.NET Core produces by itself. The one exception: a 401 that means "not signed in" or "the session has ended" has an EMPTY body.
- **A request that changes state** (anything but GET or HEAD) is refused unless it carries the `X-Requested-With` header with the application's value. The backend declares that value once, and the generated client sends it.
- **A backend with any action or hub that needs sign-in** declares its request marker and marks the one action that renews an expired session.

The empty 401 is how the frontend tells "the session is gone" from every other failure: the shared client reads it as `ApiError::Unauthorized` and answers with one session refresh and a retry. Any other 401 - WorkSite's wrong-password answer, for one - carries a body, and the frontend reads it as a problem with a message to show. [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) covers the error body itself.

## Sign-in on the backend

WorkSite signs users in with two tokens in two cookies: a short-lived access token that every API call carries, and a long-lived refresh token that only the sign-in routes see. The access token is a signed JWT that names the user and the session; every request checks that the session is still live in the database, so a sign-out takes effect at once. Only a hash of the refresh token is stored, and it is rotated on every refresh.

```mermaid
flowchart LR
  SignIn[POST /api/auth/login] --> Session[(sessions row)]
  SignIn --> Cookies[ws_access + ws_refresh cookies]
  Cookies --> Api[every /api call and hub]
  Api -->|JwtBearer reads ws_access| Live{session live?}
  Live -->|no| Empty[empty 401]
  Empty --> Refresh[POST /api/auth/refresh]
  Refresh -->|rotates the hash| Session
```

### The settings sign-in needs

The signing key, issuer and lifetimes are settings, checked once at start-up like the connection string ([10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) shows the whole settings pattern). From [`AuthSettings.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Configuration/AuthSettings.cs):

```csharp
/// <summary>Sign-in lifetimes and password rules (configuration section <c>Auth</c>).</summary>
public sealed class AuthSettings
{
    /// <summary>How long an access token is valid (<c>Auth__AccessTokenMinutes</c>, default 15).</summary>
    public int AccessTokenMinutes { get; set; } = 15;

    /// <summary>How long a refresh token is valid (<c>Auth__RefreshTokenDays</c>, default 14).</summary>
    public int RefreshTokenDays { get; set; } = 14;

    /// <summary>The shortest password accepted (<c>Auth__MinimumPasswordLength</c>, default 6).</summary>
    public int MinimumPasswordLength { get; set; } = 6;

    /// <summary>The longest password accepted.</summary>
    public int MaximumPasswordLength { get; set; } = 200;
}
```

The signing key is a secret: it arrives as the `Jwt__SigningKey` environment variable and never sits in `appsettings.json`. The start-up check refuses to run without it, and refuses one that is too short. From `Validate()` in [`WorkSiteSettings.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Configuration/WorkSiteSettings.cs):

```csharp
        if (string.IsNullOrWhiteSpace(Jwt.SigningKey))
        {
            problems.Add("Jwt__SigningKey is required: a random secret of at least 32 bytes used to sign access tokens.");
        }
        else if (Encoding.UTF8.GetByteCount(Jwt.SigningKey) < 32)
        {
            problems.Add("Jwt__SigningKey must be at least 32 bytes long.");
        }

        if (string.IsNullOrWhiteSpace(Jwt.Issuer))
        {
            problems.Add("Jwt__Issuer must not be empty.");
        }
```

The key is checked by its UTF-8 byte count, at least 32 bytes, the size HMAC-SHA256 needs. The messages name the environment-variable form, because that is how a container is configured.

### Two HttpOnly cookies scoped to the API

Both cookies are HttpOnly, Secure, SameSite=Strict and essential. The access token's cookie is scoped to `/api`, so every API call and every hub carries it; the refresh token's cookie is scoped to `/api/auth`, so it travels only to the sign-in routes. From [`AuthCookies.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/AuthCookies.cs):

```csharp
/// <summary>
/// The two authentication cookies. Both are HttpOnly, Secure and SameSite=Strict; the access
/// cookie is sent to every API route, the refresh cookie only to the auth routes.
/// </summary>
public static class AuthCookies
{
    /// <summary>The access token cookie.</summary>
    public const string AccessCookie = "ws_access";

    /// <summary>The refresh token cookie.</summary>
    public const string RefreshCookie = "ws_refresh";

    /// <summary>The path of the access cookie.</summary>
    public const string AccessPath = "/api";

    /// <summary>The path of the refresh cookie.</summary>
    public const string RefreshPath = "/api/auth";

    /// <summary>Sets both cookies.</summary>
    /// <param name="response">The response.</param>
    /// <param name="accessToken">The access token.</param>
    /// <param name="accessExpiresAt">When the access token expires (UTC).</param>
    /// <param name="refreshToken">The refresh token.</param>
    /// <param name="refreshExpiresAt">When the refresh token expires (UTC).</param>
    public static void Set(HttpResponse response, string accessToken, DateTime accessExpiresAt, string refreshToken,
        DateTime refreshExpiresAt)
    {
        response.Cookies.Append(AccessCookie, accessToken, Options(AccessPath, accessExpiresAt));
        response.Cookies.Append(RefreshCookie, refreshToken, Options(RefreshPath, refreshExpiresAt));
    }

    /// <summary>Tells the browser to drop both cookies.</summary>
    /// <param name="response">The response.</param>
    public static void Clear(HttpResponse response)
    {
        response.Cookies.Delete(AccessCookie, Options(AccessPath, null));
        response.Cookies.Delete(RefreshCookie, Options(RefreshPath, null));
    }

    private static CookieOptions Options(string path, DateTime? expiresAt) => new()
    {
        HttpOnly = true,
        Secure = true,
        SameSite = SameSiteMode.Strict,
        Path = path,
        Expires = expiresAt.HasValue ? new DateTimeOffset(expiresAt.Value, TimeSpan.Zero) : null,
        IsEssential = true,
    };
}
```

Notice that clearing uses the same options, so the browser matches the cookies it deletes.

> [!IMPORTANT]
> A browser sends a cookie only below its path. A hub that needs sign-in must therefore be served under `/api` - the platform's place for hubs is `/api/hubs` - or it will never see who is signed in. And Secure cookies need HTTPS in development too: WorkSite runs on the ASP.NET Core development certificate, and its test hosts use an `https` base address for the same reason.

### Short-lived signed access tokens

A singleton issuer signs a JWT with HMAC-SHA256 through `JsonWebTokenHandler`. The token carries the user id (`sub`), the session id (`sid`) and a random `jti`, with the issuer as its own audience and the configured lifetime. From [`AccessTokenIssuer.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/AccessTokenIssuer.cs):

```csharp
/// <summary>Issues the short-lived access tokens: HMAC-SHA256 JWTs carrying the user and session ids.</summary>
public sealed class AccessTokenIssuer
{
    private readonly JsonWebTokenHandler _handler = new();
    private readonly SigningCredentials _credentials;
    private readonly string _issuer;
    private readonly TimeSpan _lifetime;

    /// <summary>Creates the issuer.</summary>
    /// <param name="settings">The signing key, issuer and token lifetime.</param>
    public AccessTokenIssuer(WorkSiteSettings settings)
    {
        _credentials = new SigningCredentials(CreateKey(settings.Jwt.SigningKey), SecurityAlgorithms.HmacSha256);
        _issuer = settings.Jwt.Issuer;
        _lifetime = TimeSpan.FromMinutes(settings.Auth.AccessTokenMinutes);
    }

    /// <summary>The signing key for a configured secret.</summary>
    /// <param name="signingKey">The secret.</param>
    /// <returns>The key.</returns>
    public static SymmetricSecurityKey CreateKey(string signingKey)
        => new(Encoding.UTF8.GetBytes(signingKey));

    /// <summary>Issues a token for a session.</summary>
    /// <param name="userId">The user.</param>
    /// <param name="sessionId">The session.</param>
    /// <returns>The token and when it expires (UTC).</returns>
    public (string Token, DateTime ExpiresAt) Issue(Guid userId, Guid sessionId)
    {
        var now = DateTime.UtcNow;
        var expiresAt = now + _lifetime;
        var token = _handler.CreateToken(new SecurityTokenDescriptor
        {
            Issuer = _issuer,
            Audience = _issuer,
            IssuedAt = now,
            NotBefore = now,
            Expires = expiresAt,
            Claims = new Dictionary<string, object>
            {
                [AuthClaims.UserId] = userId.ToString(),
                [AuthClaims.SessionId] = sessionId.ToString(),
                [JwtRegisteredClaimNames.Jti] = Guid.NewGuid().ToString("N"),
            },
            SigningCredentials = _credentials,
        });
        return (token, expiresAt);
    }
}
```

`CreateKey` is public and static because the validating side must build the same key from the same setting.

### JwtBearer, reading the token from a cookie

ASP.NET Core's JwtBearer reads the `Authorization` header by default; here the token is in a cookie. WorkSite adds JwtBearer with no inline options and registers a configurator class that gets the settings by injection. From [`WorkSiteServices.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Startup/WorkSiteServices.cs):

```csharp
        services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer();
        services.AddSingleton<IConfigureOptions<JwtBearerOptions>, JwtBearerConfigurator>();
        services.AddAuthorization();
```

The configurator's three events read the token from the access cookie, fail validation when the token's session is not live in the database any more, and turn the challenge into the platform's bare 401. From [`JwtBearerConfigurator.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/JwtBearerConfigurator.cs):

```csharp
/// <summary>
/// Configures JwtBearer to read the token from the <c>ws_access</c> cookie, to check after
/// validation that the token's session is still live (so logging out takes effect at once), and
/// to answer 401 with an empty body.
/// </summary>
public sealed class JwtBearerConfigurator : IConfigureNamedOptions<JwtBearerOptions>
{
    private readonly WorkSiteSettings _settings;

    /// <summary>Creates the configurator.</summary>
    /// <param name="settings">The signing key and issuer.</param>
    public JwtBearerConfigurator(WorkSiteSettings settings)
    {
        _settings = settings;
    }

    /// <inheritdoc />
    public void Configure(string name, JwtBearerOptions options)
    {
        if (name == JwtBearerDefaults.AuthenticationScheme)
        {
            Configure(options);
        }
    }

    /// <inheritdoc />
    public void Configure(JwtBearerOptions options)
    {
        options.MapInboundClaims = false;
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = _settings.Jwt.Issuer,
            ValidateAudience = true,
            ValidAudience = _settings.Jwt.Issuer,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = AccessTokenIssuer.CreateKey(_settings.Jwt.SigningKey),
            ValidAlgorithms = [SecurityAlgorithms.HmacSha256],
            ValidateLifetime = true,
            RequireExpirationTime = true,
            ClockSkew = TimeSpan.FromSeconds(30),
            NameClaimType = AuthClaims.UserId,
        };
        options.Events = new JwtBearerEvents
        {
            OnMessageReceived = context =>
            {
                context.Token = context.Request.Cookies[AuthCookies.AccessCookie];
                return Task.CompletedTask;
            },
            OnTokenValidated = async context =>
            {
                var userId = AuthClaims.TryGetGuid(context.Principal, AuthClaims.UserId);
                var sessionId = AuthClaims.TryGetGuid(context.Principal, AuthClaims.SessionId);
                if (!userId.HasValue || !sessionId.HasValue)
                {
                    context.Fail("The access token does not name a user and a session.");
                    return;
                }

                var sessions = context.HttpContext.RequestServices.GetRequiredService<ISessionRepository>();
                if (!await sessions.IsLiveAsync(sessionId.Value, userId.Value, context.HttpContext.RequestAborted))
                {
                    context.Fail("The session has been signed out or has expired.");
                }
            },
            OnChallenge = context =>
            {
                //The contract's 401 has an empty body and no other detail.
                context.HandleResponse();
                context.Response.StatusCode = 401;
                return Task.CompletedTask;
            },
        };
    }
}
```

What to notice:

- `MapInboundClaims = false` keeps the claim names as written (`sub`, `sid`).
- `OnTokenValidated` calls the session repository on every authenticated request. That round trip is the price of an immediate sign-out: a copied access token stops working the moment its session is revoked, not when it expires. The repository's `IsLiveAsync` is a one-line `SELECT EXISTS`, shown in [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md).
- `OnChallenge` calls `HandleResponse()` so JwtBearer writes nothing of its own: the platform's 401 for "not signed in" is empty.
- Registering the configurator through dependency injection, instead of a lambda in `AddJwtBearer`, lets it take `WorkSiteSettings`, which are read lazily - so a test host's signing key reaches it.

### Read the user and session ids from the principal

Controllers, hubs and the SignalR user-id provider all need the signed-in user's id, and some need the session id, from the same claims. One static class holds the claim names and three helpers. From [`AuthClaims.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/AuthClaims.cs):

```csharp
/// <summary>The claims an access token carries, and helpers to read them.</summary>
public static class AuthClaims
{
    /// <summary>The user id claim (JWT <c>sub</c>).</summary>
    public const string UserId = "sub";

    /// <summary>The session id claim (JWT <c>sid</c>).</summary>
    public const string SessionId = "sid";

    /// <summary>The signed-in user's id.</summary>
    /// <param name="principal">The authenticated principal.</param>
    /// <returns>The user id.</returns>
    /// <exception cref="InvalidOperationException">The principal carries no valid user id.</exception>
    public static Guid GetUserId(this ClaimsPrincipal principal)
        => TryGetGuid(principal, UserId) ?? throw new InvalidOperationException("The request is not signed in.");

    /// <summary>The id of the signed-in session, or null.</summary>
    /// <param name="principal">The principal.</param>
    /// <returns>The session id, or null when not signed in.</returns>
    public static Guid? GetSessionId(this ClaimsPrincipal principal) => TryGetGuid(principal, SessionId);

    /// <summary>Reads a claim as a Guid.</summary>
    /// <param name="principal">The principal.</param>
    /// <param name="type">The claim type.</param>
    /// <returns>The value, or null when missing or not a Guid.</returns>
    public static Guid? TryGetGuid(ClaimsPrincipal principal, string type)
    {
        var value = principal?.FindFirst(type)?.Value;
        return Guid.TryParse(value, out var id) ? id : null;
    }
}
```

The throwing `GetUserId` is for code that requires sign-in; the null-safe `TryGetGuid` is for code that may run without a valid principal, such as the JwtBearer event above.

### Check a password without revealing which usernames exist

Sign-in accepts a username or an email. An attacker timing the answers must not learn which identifiers exist, and old password hashes should be upgraded as users sign in. The checker hashes a dummy password once at construction; an unknown identifier still costs one hash verification against it. From [`CredentialChecker.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/CredentialChecker.cs):

```csharp
/// <summary>
/// Checks a sign-in identifier and password. An unknown identifier still costs one hash
/// verification, so response times do not reveal which usernames exist.
/// </summary>
public sealed class CredentialChecker
{
    private readonly IUserRepository _users;
    private readonly IPasswordHasher<User> _hasher;
    private readonly string _dummyHash;

    /// <summary>Creates the checker.</summary>
    /// <param name="users">The user store.</param>
    /// <param name="hasher">The password hasher.</param>
    public CredentialChecker(IUserRepository users, IPasswordHasher<User> hasher)
    {
        _users = users;
        _hasher = hasher;
        _dummyHash = hasher.HashPassword(new User(), "not-a-real-password");
    }

    /// <summary>Returns the user when the password is right for the identifier; otherwise null.</summary>
    /// <param name="identifier">A username or an email address.</param>
    /// <param name="password">The password.</param>
    /// <param name="cancellationToken">Cancels the operation.</param>
    /// <returns>The user, or null.</returns>
    public async Task<User> CheckAsync(string identifier, string password, CancellationToken cancellationToken)
    {
        var user = await _users.FindByIdentifierAsync(identifier, cancellationToken);
        if (user == null)
        {
            _hasher.VerifyHashedPassword(new User(), _dummyHash, password ?? string.Empty);
            return null;
        }

        return await CheckAsync(user, password, cancellationToken) ? user : null;
    }

    /// <summary>Whether the password is right for the user; upgrades an outdated hash on success.</summary>
    /// <param name="user">The user.</param>
    /// <param name="password">The password.</param>
    /// <param name="cancellationToken">Cancels the operation.</param>
    /// <returns>True when the password matches.</returns>
    public async Task<bool> CheckAsync(User user, string password, CancellationToken cancellationToken)
    {
        var result = _hasher.VerifyHashedPassword(user, user.PasswordHash, password ?? string.Empty);
        if (result == PasswordVerificationResult.SuccessRehashNeeded)
        {
            await _users.UpdatePasswordHashAsync(user.Id, _hasher.HashPassword(user, password), cancellationToken);
        }

        return result != PasswordVerificationResult.Failed;
    }
}
```

`IPasswordHasher<User>` is registered as `PasswordHasher<User>` in the services extension. Only the hasher of ASP.NET Core Identity is used, not the rest of Identity. The user store's lookup by identifier is in [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md).

### Start a session when the user registers or signs in

Registration and sign-in both end with the user signed in: a session row and both cookies, in one place. `SessionService.StartAsync` creates the session with the hash of a new refresh token, issues an access token for it and sets both cookies. From [`SessionService.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/SessionService.cs):

```csharp
    /// <summary>Signs a user in: creates a session and sets both cookies.</summary>
    /// <param name="response">The response that carries the cookies.</param>
    /// <param name="userId">The user.</param>
    /// <param name="cancellationToken">Cancels the operation.</param>
    /// <returns>The new session.</returns>
    public async Task<Session> StartAsync(HttpResponse response, Guid userId, CancellationToken cancellationToken)
    {
        var refreshToken = RefreshTokens.Generate();
        var expiresAt = DateTime.UtcNow + _refreshLifetime;
        var session = await _sessions.CreateAsync(userId, RefreshTokens.Hash(refreshToken), expiresAt, cancellationToken);
        var (accessToken, accessExpiresAt) = _issuer.Issue(userId, session.Id);
        AuthCookies.Set(response, accessToken, accessExpiresAt, refreshToken, expiresAt);
        return session;
    }
```

The sign-in action checks the fields, checks the identifier and password, starts the session and answers the public user. From [`AuthController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/AuthController.cs):

```csharp
    /// <summary>Signs in with a username or email address and a password.</summary>
    /// <param name="request">The credentials.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the user; 400; 401 <c>invalid_credentials</c>.</returns>
    [HttpPost("login")]
    [AllowAnonymous]
    [EnableRateLimiting(RateLimitPolicies.SignIn)]
    [ProducesResponseType(typeof(UserResponse), StatusCodes.Status200OK)]
    public async Task<IActionResult> Login([FromBody] LoginRequest request, CancellationToken cancellationToken)
    {
        request ??= new LoginRequest();
        var errors = new ValidationErrors();
        if (string.IsNullOrWhiteSpace(request.Identifier))
        {
            errors.Add("identifier", "Enter your username or email address.");
        }

        if (string.IsNullOrEmpty(request.Password))
        {
            errors.Add("password", "Enter your password.");
        }

        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        var user = await _credentials.CheckAsync(request.Identifier, request.Password, cancellationToken);
        if (user == null)
        {
            return ProblemResult(WorkSiteProblems.InvalidCredentials());
        }

        await _sessionService.StartAsync(Response, user.Id, cancellationToken);
        return Ok(UserResponses.From(user));
    }
```

A wrong identifier or password gets the application's own `invalid_credentials` 401 WITH a body - one sentence that does not say which part was wrong. From [`WorkSiteProblems.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Infrastructure/WorkSiteProblems.cs):

```csharp
/// <summary>
/// The error bodies that are WorkSite's own. The general ones (validation, not found, conflict,
/// rate limited, ...) are the platform backend's <c>ApiProblems</c>.
/// </summary>
public static class WorkSiteProblems
{
    /// <summary>401 <c>invalid_credentials</c>.</summary>
    /// <returns>The problem.</returns>
    public static ApiProblem InvalidCredentials() => new()
    {
        Title = "The username or password is incorrect.",
        Status = StatusCodes.Status401Unauthorized,
        Code = ApiProblemCodes.InvalidCredentials,
    };
}
```

The register action has the same shape - `[AllowAnonymous]`, its own rate-limit policy, a 201 with the user - and also ends by calling `StartAsync`, so a new account is signed in at once.

### Let the frontend ask who is signed in

When the page loads, the frontend needs to know whether a session already exists, without any token readable by its code. `GET /api/auth/me` answers the public user, or an empty 401. From [`AuthController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/AuthController.cs):

```csharp
    /// <summary>The signed-in user.</summary>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the user; empty 401 when not signed in.</returns>
    [HttpGet("me")]
    [Authorize]
    [ProducesResponseType(typeof(UserResponse), StatusCodes.Status200OK)]
    public async Task<IActionResult> Me(CancellationToken cancellationToken)
    {
        var user = await _users.GetByIdAsync(CurrentUserId, cancellationToken);
        return user == null ? Unauthorized() : Ok(UserResponses.From(user));
    }
```

The frontend's shared client treats that empty 401 as "refresh once and retry", so a page opened after the access token expired still finds the session through the refresh cookie. A user deleted while signed in answers 401, the same as no session.

### The one action that renews a session

The frontend's shared REST client and SignalR client renew an expired session by themselves, once, and retry - they only need to know which action does it. `[WireSessionRefresh]` marks exactly one action in the backend. It must answer POST, be `[AllowAnonymous]`, take nothing (no route values, query values or body), and answer 401 with an empty body when the session cannot be renewed; BackendMapper reports each of those it can see, and more than one marked action. From [`AuthController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/AuthController.cs):

```csharp
    /// <summary>Exchanges the refresh cookie for new cookies.</summary>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the user; empty 401 when there is no valid refresh token.</returns>
    [HttpPost("refresh")]
    [AllowAnonymous]
    [WireSessionRefresh]
    [EnableRateLimiting(RateLimitPolicies.Refresh)]
    [ProducesResponseType(typeof(UserResponse), StatusCodes.Status200OK)]
    public async Task<IActionResult> Refresh(CancellationToken cancellationToken)
    {
        var user = await _sessionService.RefreshAsync(HttpContext, cancellationToken);
        return user == null ? Unauthorized() : Ok(UserResponses.From(user));
    }
```

`Unauthorized()` with no body is the right answer here; a body would make the frontend read it as a problem instead of "the session is gone". What the generator writes from the attribute is the frontend's one set-up call. This block is adapted from WorkSite's generated `frontend/src/generated/mod.rs`, as given in [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md) (generated code, shown for understanding):

```rust
/// Where an expired session is renewed: `WorkSite.Api.Controllers.AuthController.Refresh` (`[WireSessionRefresh]`).
pub const SESSION_REFRESH_PATH: &str = "/api/auth/refresh";

pub fn configure_platform(on_session_refreshed: impl Fn(UserResponse) + 'static, on_session_ended: impl Fn() + 'static) {
    codebrix_webplatform::configure(PlatformConfig {
        request_marker: Some(REQUEST_MARKER.to_string()),
        session_refresh_path: Some(SESSION_REFRESH_PATH.to_string()),
        on_session_refreshed: Some(codebrix_webplatform::setup::json_hook(on_session_refreshed)),
        on_session_ended: Some(Rc::new(on_session_ended)),
    });
}
```

The refresh action's success body (here the user) is handed to the application's `on_session_refreshed` hook. When a refresh is refused, `on_session_ended` is called. Neither the refresh path nor the request marker is ever typed into the frontend: the backend declares them, and the generated code carries them.

The AGENT-README's SESSION REFRESH OUTCOMES draws one line that matters for every page: a refresh that is REFUSED ends the session, and a refresh that FAILED leaves it alone.

| What the refresh got | Outcome | What happens |
| --- | --- | --- |
| A 2xx answer | Refreshed | `on_session_refreshed` gets the answer; the request is retried |
| A 4xx other than 408 and 429, or no refresh path | Refused | `on_session_ended` is called; the request fails with `Unauthorized` |
| No answer, a 5xx (503 `offline` while the site is offline), 408, 429 | Failed | The session is left alone; the request fails with that error, and the user can try again |

A 429 or a 503 answer to a refresh is therefore a failed refresh, not a refused one: the frontend keeps the user signed in. Before anyone has signed in, the page's first `GET /api/auth/me` and the refresh both answer 401; WorkSite's `MAINTAINER-README.txt` lists those as expected in the browser console.

### Store only a hash of the refresh token, and rotate it

A long-lived refresh token is a password in all but name: a stolen database must not yield usable tokens, and a stolen token replayed after the real browser used it should end the session. Tokens are 32 random bytes, base64url encoded; only their SHA-256 hash is stored. From [`RefreshTokens.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/RefreshTokens.cs):

```csharp
/// <summary>Creates refresh tokens and the SHA-256 hashes that are stored in their place.</summary>
public static class RefreshTokens
{
    /// <summary>The number of random bytes in a token.</summary>
    public const int TokenBytes = 32;

    /// <summary>A new random token, base64url encoded.</summary>
    /// <returns>The token.</returns>
    public static string Generate()
        => Convert.ToBase64String(RandomNumberGenerator.GetBytes(TokenBytes))
            .TrimEnd('=').Replace('+', '-').Replace('/', '_');

    /// <summary>The SHA-256 hash of a token, the only form that is stored.</summary>
    /// <param name="token">The token.</param>
    /// <returns>The 32-byte hash.</returns>
    public static byte[] Hash(string token)
        => SHA256.HashData(Encoding.UTF8.GetBytes(token ?? string.Empty));
}
```

A refresh presents the cookie, generates the next token, and asks the repository to swap the hashes in one step. Anything but "rotated" clears the cookies and answers 401. From [`SessionService.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/SessionService.cs):

```csharp
    /// <summary>
    /// Exchanges the refresh cookie for new cookies. Returns the user, or null (with the cookies
    /// cleared) when there is no valid refresh token.
    /// </summary>
    /// <param name="context">The request and response.</param>
    /// <param name="cancellationToken">Cancels the operation.</param>
    /// <returns>The signed-in user, or null.</returns>
    public async Task<User> RefreshAsync(HttpContext context, CancellationToken cancellationToken)
    {
        var presented = context.Request.Cookies[AuthCookies.RefreshCookie];
        if (string.IsNullOrEmpty(presented))
        {
            AuthCookies.Clear(context.Response);
            return null;
        }

        var refreshToken = RefreshTokens.Generate();
        var expiresAt = DateTime.UtcNow + _refreshLifetime;
        var result = await _sessions.RotateRefreshTokenAsync(RefreshTokens.Hash(presented), RefreshTokens.Hash(refreshToken),
            expiresAt, cancellationToken);
        if (result.Outcome != RefreshOutcome.Rotated)
        {
            AuthCookies.Clear(context.Response);
            return null;
        }

        var user = await _users.GetByIdAsync(result.Session.UserId, cancellationToken);
        if (user == null)
        {
            await _sessions.RevokeAsync(result.Session.Id, cancellationToken);
            AuthCookies.Clear(context.Response);
            return null;
        }

        var (accessToken, accessExpiresAt) = _issuer.Issue(user.Id, result.Session.Id);
        AuthCookies.Set(context.Response, accessToken, accessExpiresAt, refreshToken, expiresAt);
        return user;
    }
```

A refresh issues a new access token for the SAME session id, so the session stays revocable as one unit.

### Rotate in one UPDATE, and catch a reused token

The `sessions` table stores the SHA-256 hash of the current refresh token and of the one it replaced. Rotation is ONE UPDATE that matches the presented hash on a live session and moves it to "previous", so two refreshes racing with the same token cannot both succeed. If nothing matched but the hash is some session's PREVIOUS token, the token was reused - a sign it was stolen - and that session is revoked. From [`SessionRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/SessionRepository.cs):

```csharp
        //One statement, so two refreshes racing with the same token cannot both succeed.
        var rotated = await connection.QuerySingleOrDefaultAsync<Session>(
            "UPDATE sessions SET previous_refresh_token_hash = refresh_token_hash, " +
            "refresh_token_hash = @newHash, last_refreshed_at = @now, expires_at = @newExpiresAt " +
            "WHERE refresh_token_hash = @presentedHash AND revoked_at IS NULL AND expires_at > @now " +
            "RETURNING " + Columns,
            new { presentedHash, newHash, now, newExpiresAt = ToUtc(newExpiresAt) },
            cancellationToken: cancellationToken);
        if (rotated != null)
        {
            return new RefreshResult(RefreshOutcome.Rotated, rotated);
        }

        var replaced = await connection.QuerySingleOrDefaultAsync<Session>(
            "UPDATE sessions SET revoked_at = coalesce(revoked_at, @now) " +
            "WHERE previous_refresh_token_hash = @presentedHash RETURNING " + Columns,
            new { presentedHash, now }, cancellationToken: cancellationToken);
        return replaced != null
            ? new RefreshResult(RefreshOutcome.Reused, replaced)
            : new RefreshResult(RefreshOutcome.Invalid, null);
```

| Outcome | Meaning | The service's answer |
| --- | --- | --- |
| `Rotated` | The presented token was the current one on a live session | New cookies, the user |
| `Reused` | The presented token had already been replaced; the session is now revoked | Cleared cookies, empty 401 |
| `Invalid` | No session knows the token, or it is revoked or expired | Cleared cookies, empty 401 |

The table itself - `bytea` hash columns, a unique index on the current hash and a partial index on the previous one - is in [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md). The repository takes hashes, never tokens, and the passwords are ASP.NET Core Identity hashes computed by the caller; the data library never sees a secret in clear.

### Sign out at once, in every tab

Signing out must end the session on the server (so a copied access token stops working at once), clear the cookies, never fail even when already signed out, and sign out the other open tabs of the same session. From [`SessionService.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/SessionService.cs):

```csharp
    /// <summary>
    /// Signs out: revokes the session named by the access token and the one holding the refresh
    /// cookie, and clears both cookies. Never fails, even when nobody is signed in.
    /// </summary>
    /// <param name="context">The request and response.</param>
    /// <param name="cancellationToken">Cancels the operation.</param>
    /// <returns>A task that completes when the session is revoked.</returns>
    public async Task EndAsync(HttpContext context, CancellationToken cancellationToken)
    {
        var sessionId = context.User.GetSessionId();
        if (sessionId.HasValue)
        {
            await _sessions.RevokeAsync(sessionId.Value, cancellationToken);
        }

        var refreshToken = context.Request.Cookies[AuthCookies.RefreshCookie];
        if (!string.IsNullOrEmpty(refreshToken))
        {
            await _sessions.RevokeByRefreshTokenHashAsync(RefreshTokens.Hash(refreshToken), cancellationToken);
        }

        AuthCookies.Clear(context.Response);
    }
```

The action reads the session id before ending it, so it can tell the session's hub connections afterwards. From [`AuthController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/AuthController.cs):

```csharp
    /// <summary>Signs out: revokes the session and clears the cookies. Succeeds even when signed out.</summary>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>204.</returns>
    [HttpPost("logout")]
    [AllowAnonymous]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    public async Task<IActionResult> Logout(CancellationToken cancellationToken)
    {
        var sessionId = User.GetSessionId();
        await _sessionService.EndAsync(HttpContext, cancellationToken);
        if (sessionId.HasValue)
        {
            await _sessionNotifier.SignedOutAsync(sessionId.Value);
        }

        return NoContent();
    }
```

`[AllowAnonymous]` on logout means an expired access token cannot make sign-out fail; the refresh cookie still lets the server find and revoke the session. The session notifier tells exactly the hub connections of that one sign-in session that it ended, so every other tab of the session signs itself out; [06 - Live updates with SignalR](06-live-updates-with-signalr.md) shows the session hub, and [Sign-in in the frontend](#sign-in-in-the-frontend) shows what the tab does with the message.

### Change the password and end every other session

After a password change, every other browser signed in as the user must be signed out, while the browser that made the change stays signed in. From [`AuthController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/AuthController.cs):

```csharp
    /// <summary>Changes the signed-in user's password and signs out every other session.</summary>
    /// <param name="request">The current and new passwords.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>204; 400 when the current password is wrong or the new one is not allowed.</returns>
    [HttpPost("change-password")]
    [Authorize]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    public async Task<IActionResult> ChangePassword([FromBody] ChangePasswordRequest request,
        CancellationToken cancellationToken)
    {
        request ??= new ChangePasswordRequest();
        var errors = new ValidationErrors();
        if (string.IsNullOrEmpty(request.CurrentPassword))
        {
            errors.Add("currentPassword", "Enter your current password.");
        }

        InputRules.NewPassword(errors, "newPassword", request.NewPassword, _authSettings.MinimumPasswordLength,
            _authSettings.MaximumPasswordLength);
        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        var user = await _users.GetByIdAsync(CurrentUserId, cancellationToken);
        if (user == null)
        {
            return Unauthorized();
        }

        if (!await _credentials.CheckAsync(user, request.CurrentPassword, cancellationToken))
        {
            return Invalid("currentPassword", "The current password is incorrect.");
        }

        await _users.UpdatePasswordHashAsync(user.Id, _hasher.HashPassword(user, request.NewPassword), cancellationToken);
        var sessionId = User.GetSessionId();
        if (sessionId.HasValue)
        {
            await _sessions.RevokeOtherSessionsAsync(user.Id, sessionId.Value, cancellationToken);
            await _sessionNotifier.PasswordChangedAsync(user.Id, sessionId.Value);
        }

        return NoContent();
    }
```

A wrong current password is a validation message on the form (400 under `currentPassword`), not an authentication failure: the user IS signed in, and a 401 would make the frontend try to renew the session.

### Rate limits

The anonymous routes that check passwords or mint tokens need a limit per client, and a rejection must still be the platform's error body so the frontend shows its sentence. WorkSite uses ASP.NET Core's rate limiter with three named policies, each a fixed window partitioned by policy and remote address. From [`RateLimitPolicies.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Infrastructure/RateLimitPolicies.cs):

```csharp
/// <summary>
/// Fixed-window limits on sign-in, register and refresh, counted per client address and route.
/// Rejections answer 429 with the contract's <c>rate_limited</c> body and a Retry-After header.
/// </summary>
public static class RateLimitPolicies
{
    /// <summary>The policy on <c>POST /api/auth/login</c>.</summary>
    public const string SignIn = "sign-in";

    /// <summary>The policy on <c>POST /api/auth/register</c>.</summary>
    public const string Register = "register";

    /// <summary>The policy on <c>POST /api/auth/refresh</c>.</summary>
    public const string Refresh = "refresh";

    /// <summary>Adds the three policies and the rejection handler.</summary>
    /// <param name="options">The rate limiter options.</param>
    public static void Configure(RateLimiterOptions options)
    {
        options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
        options.OnRejected = OnRejectedAsync;
        options.AddPolicy(SignIn, context => Partition(context, SignIn));
        options.AddPolicy(Register, context => Partition(context, Register));
        options.AddPolicy(Refresh, context => Partition(context, Refresh));
    }
```

The partition reads its numbers per request from the settings, rather than capturing them while registering, so a test host can lower them:

```csharp
    private static RateLimitPartition<string> Partition(HttpContext context, string policy)
    {
        var settings = context.RequestServices.GetRequiredService<WorkSiteSettings>().RateLimiting;
        var address = context.Connection.RemoteIpAddress?.ToString() ?? "unknown";
        return RateLimitPartition.GetFixedWindowLimiter(policy + "|" + address, _ => new FixedWindowRateLimiterOptions
        {
            PermitLimit = settings.AuthPermitLimit,
            Window = TimeSpan.FromSeconds(settings.AuthWindowSeconds),
            QueueLimit = 0,
            AutoReplenishment = true,
        });
    }
```

And the rejection handler sets `Retry-After` from the lease and writes the platform's `rate_limited` body:

```csharp
    private static async ValueTask OnRejectedAsync(OnRejectedContext context, CancellationToken cancellationToken)
    {
        if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
        {
            context.HttpContext.Response.Headers.RetryAfter =
                ((int)Math.Ceiling(retryAfter.TotalSeconds)).ToString(CultureInfo.InvariantCulture);
        }

        await ApiProblemWriter.WriteAsync(context.HttpContext, ApiProblems.RateLimited());
    }
}
```

`QueueLimit = 0` refuses an over-limit request at once, never queues it. The services extension registers the limiter with `services.AddRateLimiter(RateLimitPolicies.Configure);`, the pipeline has `UseRateLimiter()` after `UseRouting()`, and each action opts in with `[EnableRateLimiting(...)]` - the login and refresh actions above carry it, and so does register:

```csharp
    [HttpPost("register")]
    [AllowAnonymous]
    [EnableRateLimiting(RateLimitPolicies.Register)]
    [ProducesResponseType(typeof(UserResponse), StatusCodes.Status201Created)]
    public async Task<IActionResult> Register([FromBody] RegisterRequest request, CancellationToken cancellationToken)
```

Other routes are not limited, and WorkSite's tests prove it. The partition is the connection's remote address; a backend behind a reverse proxy, where the visitor's real address arrives in forwarded headers, is one of the topics no sample shows (see [What the samples do not show](#what-the-samples-do-not-show)).

## Authorization on actions, records and hubs

### Every action declares who may call it

`[Authorize]` or `[AllowAnonymous]` covers every action, on the action or on its controller, and every hub class carries one of them - that is a platform rule, checked by BackendMapper. The signed-in user's id comes from one place, a property of WorkSite's base controller. From [`WorkSiteControllerBase.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/WorkSiteControllerBase.cs):

```csharp
/// <summary>Helpers shared by the WorkSite controllers.</summary>
public abstract class WorkSiteControllerBase : ControllerBase
{
    /// <summary>The signed-in user's id.</summary>
    protected Guid CurrentUserId => User.GetUserId();

    /// <summary>A contract error body with its status code.</summary>
    /// <param name="problem">The problem.</param>
    /// <returns>The result.</returns>
    protected static ObjectResult ProblemResult(ApiProblem problem)
        => new(problem) { StatusCode = problem.Status, ContentTypes = { ApiProblem.ContentType } };
```

`CurrentUserId` throws when the request is not signed in, so it is only used in `[Authorize]` controllers and actions.

### Scope every read and write to the signed-in user

Several users share one database. A user must never read, change or attach to another user's records, even by guessing an id. The user id comes only from the access token, never from the request; every repository call takes it, so another user's record is "not found". An id in the body that points at another record - a project's client - is looked up with the same user id before it is used. From [`ProjectsController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ProjectsController.cs):

```csharp
    /// <summary>Creates a project.</summary>
    /// <param name="request">The project's values.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>201 with the project; 400; 409 when the client already has a project with that name.</returns>
    [HttpPost]
    [ProducesResponseType(typeof(Project), StatusCodes.Status201Created)]
    public async Task<IActionResult> Create([FromBody] ProjectRequest request, CancellationToken cancellationToken)
    {
        var userId = CurrentUserId;
        var (input, errors) = Read(request, isArchived: false);
        if (!errors.HasErrors && await _clients.GetAsync(userId, input.ClientId, cancellationToken) == null)
        {
            errors.Add("clientId", UnknownClient);
        }

        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        try
        {
            var project = await _projects.CreateAsync(userId, input, cancellationToken);
            await _changes.NotifyAsync(userId, ChangedEntity.Project, ChangeKind.Created, project.Id);
            return Created($"/api/projects/{project.Id}", project);
        }
        catch (DuplicateValueException)
        {
            return ProblemResult(ApiProblems.Conflict(NameTaken, "name", NameTaken));
        }
        catch (ReferenceNotFoundException)
        {
            return Invalid("clientId", UnknownClient);
        }
    }
```

> [!IMPORTANT]
> Another user's record answers 404, not 403: the API does not confirm that the id exists. The data library's `ReferenceNotFoundException` covers the parent being deleted between the check and the insert, and the schema's composite foreign keys make a cross-user reference impossible even if a check were forgotten - [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) shows all three layers.

### Refuse a user with a policy, or one item with a 403

There are two kinds of "no". The user may be known but not allowed to call the action at all (staff-only approval), or allowed to call it but not on this item (an approved expense cannot be deleted). As a pattern from [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md), a policy beside the default one:

```csharp
/// <summary>The authorization policies beside the default one (any signed-in user).</summary>
public static class WorkSitePolicies
{
    /// <summary>Members of staff: a session whose token carries the staff role claim.</summary>
    public const string Staff = "staff";

    /// <summary>The claim that makes a member of staff.</summary>
    public const string RoleClaim = "worksite_role";

    /// <summary>Adds the policies.</summary>
    /// <param name="options">The authorization options.</param>
    public static void Configure(AuthorizationOptions options)
        => options.AddPolicy(Staff, policy => policy.RequireClaim(RoleClaim, "staff"));
}
```

It is registered with `services.AddAuthorization(WorkSitePolicies.Configure);`, and the actions use it and the item-level refusal like this, again as a pattern:

```csharp
[HttpPost("{id:guid}/approve")]
[Authorize(Policy = WorkSitePolicies.Staff)]
[ProducesResponseType(typeof(Expense), StatusCodes.Status200OK)]
public IActionResult Approve(Guid id)
// ...

[HttpDelete("{id:guid}")]
[ProducesResponseType(StatusCodes.Status204NoContent)]
public IActionResult Delete(Guid id)
{
    var expense = _book.Find(CurrentUserId, id);
    if (expense == null)
    {
        return ItemNotFound();
    }

    if (expense.IsApproved)
    {
        return ProblemResult(ApiProblems.Forbidden("An approved expense cannot be deleted."));
    }

    _book.Remove(expense);
    return NoContent();
}
```

For the policy, ASP.NET Core answers 403 and the platform gives it the standard body (`forbidden`). For the item, `ApiProblems.Forbidden(title)` is a 403 `forbidden` with the action's own sentence; without a title it says "You are not allowed to do that.". A visitor who is not signed in still gets the empty 401. A policy on the action does not change the generated function (it is still "needs sign-in"); the frontend learns of the refusal only from the answer, whose title is already the sentence to show.

### Hubs

Hubs follow the same rules as actions, with three differences:

- `[Authorize]` or `[AllowAnonymous]` goes on the hub CLASS only; on a hub method it is a problem BackendMapper reports.
- Every hub is served below `/api/hubs`, so the session cookie (scoped to `/api`) reaches it and the platform's Origin check covers it. WorkSite maps each hub at the path its `[WireHub]` attribute declares, read back with `WireHubAttribute.GetPath(typeof(THub))`.
- A hub method that takes an id looks the record up with the caller's user id before it acts - WorkSite's project-feed hub joins a group, and its timer hub starts a timer, only for the caller's own project.

The negotiate call is a POST under `/api`, so it needs `X-Requested-With` too; the frontend's one set-up call makes the SignalR client send it. When negotiate for a hub that needs sign-in answers 401, the client renews the session once through the same shared refresh the REST client uses. [06 - Live updates with SignalR](06-live-updates-with-signalr.md) covers declaring, mapping and joining hubs, and the ownership check on group joins.

## The request marker

Every request that changes state must carry `X-Requested-With` with the application's value. This check is the platform's cross-site request protection for the API, and it refuses a request without the value before any of your code runs. The backend declares the value once, as an assembly attribute in a file of its own; BackendMapper writes it into the generated client, and `UsePlatformBackend` reads it back for its check - so the two can never drift apart. From WorkSite's [`WireDeclarations.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/WireDeclarations.cs):

```csharp
using CodeBrix.WebPlatform.Core.Mapping;

//What WorkSite's backend declares about itself for the generated frontend code. The value is the
//one the platform backend (UsePlatformBackend) demands in X-Requested-With (it reads it back from here).
[assembly: WireRequestMarker("WorkSite")]
```

What the generator writes from it into the frontend is a constant the set-up call passes to the shared crate. Adapted from WorkSite's generated `frontend/src/generated/mod.rs`, as given in [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md) (build output, shown to show the result):

```rust
/// The value the backend demands in `X-Requested-With` on every request that changes state
/// (its `[assembly: WireRequestMarker]`).
pub const REQUEST_MARKER: &str = "WorkSite";
```

### Declare it even when nothing needs sign-in

A backend with no sign-in at all still has state-changing actions, and the Backend library's X-Requested-With check is on by default - so it still declares a marker. With no sign-in there is no `[WireSessionRefresh]` action and nothing to renew. From [`ApplicationSplitter.Api/WireDeclarations.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/WireDeclarations.cs):

```csharp
using CodeBrix.WebPlatform.Core.Mapping;

//What this backend declares about itself for the generated frontend code: the value every
//state-changing request must carry in X-Requested-With. The platform's backend library reads it
//back from here, and the generated client code of every frontend application sends it.
[assembly: WireRequestMarker("ApplicationSplitter")]
```

The marker the check demands is, in this order: `PlatformBackendOptions.RequestMarker`; the `[assembly: WireRequestMarker]` of `BackendAssembly`; the one of the application's own assembly. Normally both options stay null and the declaration is found on the backend assembly. A valid value is visible ASCII with single spaces inside, at most 100 characters. A request that fails the check gets 400 `missing_request_header`.

When the declaration is missing, start-up stops with "... declares none. Add [assembly: WireRequestMarker(...)]". Declare one, set `BackendAssembly` when it is declared on another assembly, or - only for a backend with no sign-in - set `RequireRequestMarker = false`. Never type the marker or the refresh path into the frontend, or keep a second copy in the backend: a check of your own reads the value with `WireRequestMarkerAttribute.GetValue`.

## The hub Origin check

A browser does not apply the same-origin policy to WebSockets, and it sends cookies with the handshake. Without a check, another site's page could open a hub connection with the user's cookies. The Backend library therefore checks the Origin header of every request below `/api/hubs` - public hubs too - and answers 403 `forbidden_origin` unless the Origin is the site's own scheme and host, or one of `AdditionalHubOrigins`.

During development, a page served by the dx dev server (`serve`) comes from another origin, `http://localhost:8080`, while its hub requests reach the backend through the dev server's proxy. The answer is to list that origin, in Development only, and leave the check on. From [`ApplicationSplitter.Api/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Program.cs):

```csharp
    /// <summary>The origin of dx's development server (<c>serve</c>), whose pages use the hub through its proxy.</summary>
    public const string DevServerOrigin = "http://localhost:8080";
```

```csharp
        builder.Services.AddPlatformBackend(options =>
        {
            options.ContentSecurityPolicy = ContentSecurityPolicy;
            if (builder.Environment.IsDevelopment())
            {
                // `serve sales`: the page comes from dx's development server, whose proxy
                // (frontends/sales/Dioxus.toml) passes /api on to this backend. The hub check
                // accepts only this site's own origin, so the dev server's is listed here - in
                // Development only, and with the check left on.
                options.AdditionalHubOrigins.Add(DevServerOrigin);
            }
        });
```

Each entry is an http or https origin: scheme, host and, when it is not the default, the port; a trailing slash is allowed. Matching is exact on scheme, host and port, without regard to case, and there are no wildcards. An entry with a path, a query, a fragment, a wildcard, user info or no scheme makes `UsePlatformBackend` throw at start-up. Use the port dx actually serves on. The build program's `run` command starts the backend with `--no-launch-profile`, so no launch profile sets the Development environment and the dev origin is not added there.

> [!WARNING]
> Never switch `RequireHubOrigin` off to make hubs work under the dev server. The check is what stops another site's page from using the hubs with the user's cookies. A hub mapped outside `/api/hubs` is not checked at all - and a session cookie scoped to `/api` never reaches it either.

## Security headers

With `SendSecurityHeaders` on (the default), the Backend library adds these to every answer - the built frontend files, the API, the platform's own refusals:

| Header | Value |
| --- | --- |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `Referrer-Policy` | `no-referrer` |
| `Content-Security-Policy` | the one the application gives; none when it gives none |

HSTS is the application's: `app.UseHsts()` outside Development, before `UsePlatformBackend`, as the pipeline above shows. Every switch in `PlatformBackendOptions` is on by default except `CompressResponses`; the options relevant to this chapter, from the AGENT-README's BACKEND API REFERENCE: THE OPTIONS:

| Option | Default | What it does |
| --- | --- | --- |
| `RequireRequestMarker` | on | X-Requested-With on every POST, PUT, PATCH and DELETE below `/api`; else 400 `missing_request_header` |
| `RequireHubOrigin` | on | Origin must be the site's own, or listed; else 403 `forbidden_origin` |
| `AdditionalHubOrigins` | empty | Other origins of the developer's own whose pages may use the hubs |
| `SendSecurityHeaders` | on | The headers above, on every answer |
| `ContentSecurityPolicy` | none | Sent exactly as given, on one line |
| `AddProblemBodiesToStatusCodes` | on | The standard body for every bodiless 4xx below `/api` - 401 stays EMPTY |
| `CompressResponses` | `None` | Compression of the backend's answers; read [The compression risk](#the-compression-risk) first |

## The Content-Security-Policy

Every platform site should answer with a strict Content-Security-Policy, and the platform sends none unless you give one. The policy a platform site needs allows scripts, styles and connections from the site only; `'wasm-unsafe-eval'` is the only relaxation, and it is what lets the browser compile WebAssembly - the main file of each application and every piece a split application loads later. WebGPU and Web Audio need nothing more, because the frontend draws and plays from its own WebAssembly with no script of its own. From [`SoundAndPicture.Api/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Api/Program.cs):

```csharp
    /// <summary>
    /// The Content-Security-Policy every answer carries. Scripts, styles and connections come from this site only;
    /// <c>'wasm-unsafe-eval'</c> is what lets a browser compile WebAssembly. WebGPU and Web Audio need nothing more:
    /// the frontend draws and plays from its own WebAssembly, with no script of its own.
    /// </summary>
    public const string ContentSecurityPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; "
        + "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'";
```

That constant is handed to `AddPlatformBackend` through `options.ContentSecurityPolicy`, and `UsePlatformBackend` puts it on every answer. It is the same with code splitting: the pieces are WebAssembly from the same site.

### As a setting an operator can change

WorkSite keeps the policy in configuration, with a safe built-in fallback. From [`SecuritySettings.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Configuration/SecuritySettings.cs):

```csharp
namespace WorkSite.Api.Configuration;

/// <summary>Response security settings (configuration section <c>Security</c>).</summary>
public sealed class SecuritySettings
{
    /// <summary>The policy used when <c>Security__ContentSecurityPolicy</c> is not set.</summary>
    public const string DefaultContentSecurityPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; " +
        "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'";

    /// <summary>The Content-Security-Policy header sent with every response.</summary>
    public string ContentSecurityPolicy { get; set; } = DefaultContentSecurityPolicy;
}
```

Loading the settings fills the default when the value is blank, and the options pattern copies the setting into the platform's options after `AddPlatformBackend()`, read when the pipeline is built. From [`WorkSiteServices.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Startup/WorkSiteServices.cs):

```csharp
        services.AddPlatformBackend();
        //WorkSite's Content-Security-Policy is its own setting, read when the pipeline is built.
        services.AddOptions<PlatformBackendOptions>()
            .Configure<WorkSiteSettings>((options, settings) => options.ContentSecurityPolicy = settings.Security.ContentSecurityPolicy);
```

The value must be one line, or `UsePlatformBackend` throws at start-up.

### What the policy means for frontend code

The policy is strict on purpose, and the frontend is written to live inside it. That is part of the framework's goal of as little JavaScript as possible: the only JavaScript in the page is the glue the Rust toolchain generates.

| The policy says | So the frontend |
| --- | --- |
| `script-src 'self' 'wasm-unsafe-eval'` | Runs no JavaScript of its own and no `eval`; everything is compiled WebAssembly |
| `style-src 'self'` (no `'unsafe-inline'`) | Uses no inline `style` attributes; it styles everything with Tailwind classes - [09 - Components, forms and styling](09-components-forms-and-styling.md) |
| `connect-src 'self'` | Talks only to its own backend, through the generated client |
| `default-src 'self'` with no `font-src` | Loads the site's own font with nothing extra |
| `frame-ancestors 'none'` | Cannot be framed by another site |

One Dioxus feature falls foul of the policy: `document::Title` runs script text, which the browser refuses, and the title never changes. Set the tab title with the platform's `browser::set_title` instead. ApplicationSplitter's admin application wraps it in a small component, from [`frontends/admin/src/components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/components/ui.rs):

```rust
/// Sets the browser tab's title through the platform's `browser::set_title` (Dioxus's own
/// `document::Title` runs script text, which the site's Content-Security-Policy refuses).
#[component]
pub fn PageTitle(title: String) -> Element {
    browser::set_title(&format!("{title} \u{00b7} Admin"));
    rsx! {}
}
```

`set_title` changes `document.title` only when it differs. The initial title, before the application starts, comes from `Dioxus.toml`'s `[web.app] title` through `{app_title}` in `index.html`.

> [!TIP]
> Open the browser console in every application of the site and look for policy violations. ApplicationSplitter's browser checklist requires a console with none - a refused script or style shows there, and nowhere else.

## Sign-in in the frontend

The frontend never sees a token. It knows only what the backend tells it: who is signed in, from `GET /api/auth/me` and from the answers of sign-in and refresh. WorkSite keeps that in one global signal, and every page reads it.

### The set-up call and the first question

Each application's root component makes the one set-up call - carrying the request marker, the refresh path and the application's two session hooks - on the first render, before any request, and then asks once who is signed in. From WorkSite's [`frontend/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
    // The platform's REST and SignalR clients, set up for this backend (its request marker and
    // session refresh are generated from it) with what WorkSite does when a session is renewed
    // or ends. On the first render, before any request.
    use_hook(|| generated::configure_platform(session::update_user, session::session_ended));
    use_hook(platform::prepare_document);
    // Ask once who is signed in; nothing else renders until the answer arrives.
    use_future(|| async { session::load().await });
```

The question itself, from [`frontend/src/state/session.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/session.rs):

```rust
/// Asks the server who is signed in (once, at startup).
pub async fn load() {
    match api::auth::me().await {
        Ok(user) => set(Session::SignedIn(user)),
        Err(_) => set(Session::SignedOut),
    }
}
```

Do not call `api::client::configure`, `signalr::configure` or `signalr::set_negotiate_headers` by hand: the generated `configure_platform` makes the one set-up call that does all three from what the backend declares. [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) covers the root component and the start-up splash.

### One session signal, and SignalR told when it changes

Who is signed in is a `GlobalSignal<Session>` with three states. Every change goes through one private `set`, which works out whether the SignalR client must be told - so the hubs that need sign-in connect only while someone is signed in. From [`frontend/src/state/session.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/session.rs):

```rust
#[derive(Clone, Debug, PartialEq)]
pub enum Session {
    /// `GET /api/auth/me` has not answered yet.
    Loading,
    SignedOut,
    SignedIn(UserResponse),
}

pub static SESSION: GlobalSignal<Session> = Signal::global(|| Session::Loading);

/// The notice shown when a session ends because the REST client could not renew it.
const EXPIRED_NOTICE: &str = "Your session has ended. Sign in again to continue.";

/// What the SignalR client must be told when the session goes from `before` to `after`.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum HubSession {
    Started,
    Ended,
}

fn hub_session_change(before: &Session, after: &Session) -> Option<HubSession> {
    match (before, after) {
        (Session::SignedIn(_), Session::SignedIn(_)) => None,
        (_, Session::SignedIn(_)) => Some(HubSession::Started),
        (Session::SignedOut, Session::SignedOut) => None,
        (_, Session::SignedOut) => Some(HubSession::Ended),
        (_, Session::Loading) => None,
    }
}

/// Replaces the session and tells the SignalR client when sign-in starts or ends.
fn set(next: Session) {
    let change = hub_session_change(&SESSION.peek(), &next);
    if *SESSION.peek() != next {
        *SESSION.write() = next;
    }
    match change {
        Some(HubSession::Started) => signalr::session_started(),
        Some(HubSession::Ended) => signalr::session_ended(),
        None => {}
    }
}
```

`signalr::session_ended()` closes every hub that needs sign-in and keeps it closed; `signalr::session_started()` reconnects those that still have shares. A profile change or a refresh replaces the user without telling the hubs (`SignedIn` to `SignedIn` is `None`), so the connections stay up. The hooks the set-up call was given are in the same file:

```rust
pub fn signed_in(user: UserResponse) {
    set(Session::SignedIn(user));
}

/// Replaces the stored user after a profile change or a session refresh (the platform's clients
/// call it with the refresh answer; see `main.rs`).
pub fn update_user(user: UserResponse) {
    let signed_in = matches!(*SESSION.peek(), Session::SignedIn(_));
    if signed_in {
        set(Session::SignedIn(user));
    }
}
```

`update_user` does nothing when nobody is signed in, so a late refresh answer cannot sign a page back in.

### Explain why a session ended

A page is signed out because its session could not be renewed, or because the user signed out or changed the password in another tab - and the user should be told which. From [`frontend/src/state/session.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/session.rs):

```rust
/// Signs this page out at once with `notice` (only if someone was signed in). The app shell then
/// goes to the sign-in page, which returns to where the user was.
fn end(notice: &str) {
    let was_signed_in = matches!(*SESSION.peek(), Session::SignedIn(_));
    if was_signed_in {
        toast::info(notice);
    }
    set(Session::SignedOut);
}

/// Called by the REST client when a request is still 401 after one refresh.
pub fn session_ended() {
    end(EXPIRED_NOTICE);
}

/// Called when the session hub says this session has ended somewhere else.
pub fn ended_elsewhere(reason: SessionEndReason) {
    end(end_notice(reason));
}

/// Why this page was signed out, as a sentence for the notice.
pub fn end_notice(reason: SessionEndReason) -> &'static str {
    match reason {
        SessionEndReason::SignedOut => "You signed out in another tab, so this page has been signed out too.",
        SessionEndReason::PasswordChanged => {
            "Your password was changed in another session, so this one has ended. Sign in with the new password."
        }
    }
}
```

`ended_elsewhere` is called by the session hub's handler, which the signed-in frame holds while someone is signed in; the backend sends it from the logout and change-password actions above. `end` only changes state - the app shell's redirect does the navigation.

### The sign-in page

The sign-in page checks the two fields, sends them, shows the server's answer, and on success continues to the page the visitor was sent away from (or `/app`). An effect, reactive to the target, navigates whenever the session is `SignedIn` - so the page leaves both when a signed-in user opens it and the moment the login answer signs the user in. The submit handler never navigates itself. From [`frontend/src/pages/public/sign_in.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/sign_in.rs):

```rust
#[component]
pub fn SignIn(next: String) -> Element {
    let target = safe_next(&next).unwrap_or_else(|| "/app".to_string());

    // Already signed in (or just signed in): go on to the app.
    use_effect(use_reactive!(|target| {
        if matches!(*SESSION.read(), Session::SignedIn(_)) {
            navigator().replace(target);
        }
    }));
```

The submit handler, from the same file:

```rust
    let submit = move |e: FormEvent| {
        e.prevent_default();
        if busy() {
            return;
        }
        let id_text = identifier().trim().to_string();
        let pw_text = password();
        identifier_error.set(id_text.is_empty().then(|| "Enter your username or email address.".to_string()));
        password_error.set(pw_text.is_empty().then(|| "Enter your password.".to_string()));
        form_error.set(None);
        if id_text.is_empty() || pw_text.is_empty() {
            return;
        }
        busy.set(true);
        spawn(async move {
            let result = api::auth::login(&LoginRequest { identifier: id_text, password: pw_text }).await;
            busy.set(false);
            match result {
                Ok(user) => {
                    toast::success(format!("Welcome back, {}.", user.first_name));
                    session::signed_in(user);
                }
                Err(err) if err.is_offline() => {
                    // The backend is offline for maintenance (its app-offline.html is in place):
                    // nothing is wrong with what was typed, so say only that.
                    form_error.set(Some("WorkSite is down for maintenance. Please try again in a few minutes.".to_string()));
                }
                Err(err) => {
                    if err.code() == "invalid_credentials" {
                        password.set(String::new());
                    }
                    identifier_error.set(err.field("identifier"));
                    password_error.set(err.field("password"));
                    form_error.set(Some(err.form_message(&["identifier", "password"])));
                }
            }
        });
    };
```

What to notice:

- `err.is_offline()` is true when the backend answers 503 with the code `offline` (its offline file is in place): say only that the site is down for maintenance.
- `err.code() == "invalid_credentials"` clears the password field; the field errors still come from `err.field(...)`.
- The server signs the user in by setting HttpOnly cookies; the page only stores the returned user in the session signal, which also tells SignalR.

The register page has the same shape: an effect that replaces the route with the dashboard whenever the session is `SignedIn`, every local check run before sending, and server errors placed on the fields by their contract names. It is [`frontend/src/pages/public/register.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/register.rs); [09 - Components, forms and styling](09-components-forms-and-styling.md) covers forms and validation display.

### Send a signed-out visitor to sign-in, and bring them back

A visitor who opens `/app/reports` while signed out, or whose session ends while they are there, should land on the sign-in page and come back to the same page afterwards. The signed-in layout reads the session signal; until the redirect happens it shows only a spinner, so no signed-in page renders for nobody. From [`frontend/src/layouts/app_shell.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/layouts/app_shell.rs):

```rust
#[component]
pub fn AppShell() -> Element {
    // When the session is gone (never signed in, or it ended), go to sign-in and come back.
    use_effect(move || {
        if *SESSION.read() == Session::SignedOut {
            let here = history().current_route();
            if here.starts_with("/app") {
                navigator().replace(sign_in_path(&here));
            }
        }
    });

    match &*SESSION.read() {
        Session::SignedIn(user) => rsx! { SignedInShell { user: user.clone() } },
        _ => rsx! {
            div { class: "flex min-h-dvh items-center justify-center bg-slate-50", role: "status",
                Spinner { class: "size-6 text-indigo-600" }
                span { class: "sr-only", "Opening the sign-in page" }
            }
        },
    }
}
```

The signed-in frame, `SignedInShell`, is a separate component mounted only while signed in, so the hubs it holds never connect for nobody. `replace` rather than `push` means Back does not return to the page that bounced. This is the frontend's half only: the backend refuses `/api` calls without a session regardless.

### Accept a return path only when it stays inside the application

A `?next=` parameter tells the sign-in page where to go afterwards, and it must not become an open redirect to another site. From [`frontend/src/util/query.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/query.rs):

```rust
//! The sign-in page's return path. (Query strings for API calls are built by the platform's
//! shared crate.) Pure logic.

use codebrix_webplatform::query::encode;

/// Accepts a return path only when it points inside the signed-in app (`/app` or `/app/...`),
/// so the sign-in page cannot be used to send someone to another site.
pub fn safe_next(next: &str) -> Option<String> {
    let next = next.trim();
    let inside_app = next == "/app" || next.starts_with("/app/");
    let suspicious = next.contains("//")
        || next.contains('\\')
        || next.contains("..")
        || next.contains('?')
        || next.contains('#')
        || next.chars().any(char::is_control);
    if inside_app && !suspicious {
        Some(next.to_string())
    } else {
        None
    }
}

/// The sign-in page, remembering where to return after signing in.
pub fn sign_in_path(next: &str) -> String {
    match safe_next(next) {
        Some(next) => format!("/sign-in?next={}", encode(&next)),
        None => "/sign-in".to_string(),
    }
}
```

The tests in the same file list the attacks, and run with plain `cargo test`:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn safe_next_accepts_only_app_paths() {
        assert_eq!(safe_next("/app"), Some("/app".to_string()));
        assert_eq!(safe_next("/app/time"), Some("/app/time".to_string()));
        for bad in ["", "/", "/apples", "https://evil.example/app", "//evil.example", "/app//x", "/app/../x", "/app\\x", "/app?x=1", "app/time"] {
            assert_eq!(safe_next(bad), None, "{bad}");
        }
    }

    #[test]
    fn sign_in_path_encodes_the_return_path() {
        assert_eq!(sign_in_path("/app/reports"), "/sign-in?next=%2Fapp%2Freports");
        assert_eq!(sign_in_path("/elsewhere"), "/sign-in");
    }
}
```

Notice that the rule is an allow-list - only `/app` or `/app/...` - and then a list of refusals for everything that could make an allowed-looking path leave the site.

### Sign out at once, and tell the server in a task that outlives the page

When the user presses "Sign out", the page should change at once, even if the server is slow, and the request must still complete after the page that sent it has unmounted. From [`frontend/src/state/session.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/session.rs):

```rust
/// Signs out: forget the session here at once (which also closes the hubs that need sign-in),
/// go to the sign-in page, and tell the server (which never refuses) in a root task that
/// outlives the page the user is leaving. Must be called from inside the router (it navigates).
pub fn sign_out() {
    set(Session::SignedOut);
    navigator().replace("/sign-in");
    spawn_forever(async {
        let _ = api::auth::logout().await;
        toast::success("You have signed out.");
    });
}
```

`spawn_forever` starts a root task that is not dropped with the component. Telling the SignalR client before the sign-out request is answered is fine: a hub that connects meanwhile waits for that request, because the cookies change when it is answered. The app shell's buttons call it from `onclick`:

```rust
                        button {
                            r#type: "button",
                            class: BTN_ICON,
                            "aria-label": "Sign out",
                            title: "Sign out",
                            onclick: move |_| session::sign_out(),
                            Icon { name: IconName::SignOut }
                        }
```

### Sign-in across several applications of one site

When a site is split into several frontend applications behind one backend ([13 - Splitting for size and speed](13-splitting-for-size-and-speed.md)), a visitor who signs in on one application and moves to another must not be asked again. The API (`/api`) and the session cookie are the same for every application, so the cookie a sign-in sets in one application is sent by the others too - whatever page address each is served at. What each application SHOWS about the session is its own code: after the full page load it starts from nothing and asks the backend who is signed in, exactly as WorkSite's `main.rs` does above.

No sample has sign-in and several applications at once; WorkSite (one application) shows both halves, which hold unchanged for several. Every application of a split site with sign-in needs the start-up question and its own session state; the generated `configure_platform` takes the session hooks in each (the same generated code is written into every one). The backend's sign-in rules - `[WireSessionRefresh]`, the request marker - are declared once and cover every application. A sign-out in one application does not reach another that is open in another tab until it next asks the backend; WorkSite tells its open pages through the session hub.

## Private downloads

### Keep one user's file out of every cache

Any download made of one user's data answers `Cache-Control: no-store`; that is the AGENT-README's rule. The generated download functions fetch with the cache mode "no-cache" - the browser may keep the answer and revalidate it, and the backend's header decides. WorkSite's CSV export sets it in one line. From [`ReportsController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ReportsController.cs):

```csharp
        var rows = await _reports.GetExportRowsAsync(CurrentUserId, start, end, clientId, projectId, cancellationToken);
        Response.Headers.ContentDisposition = $"attachment; filename=\"{CsvExport.FileName(start, end)}\"";
        Response.Headers.CacheControl = "no-store";
        return Content(CsvExport.Build(rows), "text/csv; charset=utf-8");
```

The header is set on the response before the body starts; a `File(...)` or `Content(...)` result keeps it. With several downloads, a small helper keeps the rule in one place. As a pattern from [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md):

```csharp
/// <summary>
/// The headers of a download that holds one user's own data: never stored by the browser or any
/// cache on the way (<c>Cache-Control: no-store</c>), and saved as a file under the given name.
/// </summary>
public static class PrivateDownload
{
    /// <summary>The Cache-Control value of every private download.</summary>
    public const string CacheControl = "no-store";

    /// <summary>Marks the response as not to be stored anywhere.</summary>
    /// <param name="response">The response, before its body starts.</param>
    public static void NoStore(HttpResponse response) => response.Headers.CacheControl = CacheControl;

    /// <summary>
    /// Sets the headers of a download whose body the action writes itself: the media type,
    /// <c>Content-Disposition: attachment</c> with the file name (plain and UTF-8 forms, as
    /// <c>File(bytes, type, name)</c> sends it) and <c>Cache-Control: no-store</c>.
    /// </summary>
    /// <param name="response">The response, before its body starts.</param>
    /// <param name="contentType">The media type.</param>
    /// <param name="fileName">The name the browser saves the file under.</param>
    public static void Attachment(HttpResponse response, string contentType, string fileName)
    {
        var disposition = new ContentDispositionHeaderValue("attachment");
        disposition.SetHttpFileName(fileName);
        response.ContentType = contentType;
        response.Headers.ContentDisposition = disposition.ToString();
        NoStore(response);
    }
}
```

And an action that builds a workbook uses it in one line before `File(...)`, again as a pattern:

```csharp
var bytes = await ReportWorkbook.BuildAsync(summary, rows, await OwnerAsync(cancellationToken), cancellationToken);
PrivateDownload.NoStore(Response);
return File(bytes, ReportWorkbook.ContentType, ReportWorkbook.FileName(start, end));
```

The platform's security headers are added to every answer by the Backend library; the action adds only `no-store`. Give every download of one user's data the same header, however it is built, and let a test helper make forgetting it fail a test. [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) covers building CSV, zip, PDF and Excel files.

### The compression risk

Compression of the backend's answers (`CompressResponses`) is OFF by default, and the AGENT-README's THE RISK explains why. Compressing, over HTTPS, an answer that holds a SECRET together with TEXT AN ATTACKER CONTROLS can leak the secret: an attacker who can make the victim's browser send requests and can see the sizes of the encrypted answers changes the text he controls - a search term, a name typed into the application - and watches the answer shrink when his guess matches part of the secret, one character after another. That is the BREACH class of attack.

Switch compression on only for answers that hold no secret, or no text anyone else can put into them - a public download, or an export made only of the signed-in user's own data. Never let an answer that carries a token or one user's data be compressed together with text from the request or from another user. The built frontend files carry no such risk: they are the same for everyone and are compressed once, at build time. A reverse proxy's own compression of the backend's answers carries the same risk. The AGENT-README lists archives and PDF among the types `FileAnswers` compression never compresses by default.

### User text that looks like a formula

A spreadsheet runs a cell that starts with `=` as a formula, so user text in an export must never become one. In CSV there is no type, so WorkSite's writer prefixes such text with an apostrophe. From [`CsvExport.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Infrastructure/CsvExport.cs):

```csharp
    /// <summary>A text field, made safe for spreadsheets and quoted when needed.</summary>
    /// <param name="value">The text.</param>
    /// <returns>The field.</returns>
    internal static string Text(string value)
    {
        var text = value ?? string.Empty;
        if (text.Length > 0 && (text[0] is '=' or '+' or '-' or '@' or '\t' or '\r'))
        {
            text = "'" + text;
        }

        return text.IndexOfAny([',', '"', '\r', '\n']) >= 0
            ? "\"" + text.Replace("\"", "\"\"", StringComparison.Ordinal) + "\""
            : text;
    }
```

In a workbook built with the FreePPlus library the type travels with the cell: a string assigned to `Value` is stored as text and never evaluated; only the `Formula` property makes a formula. So the description is assigned as it is, with no prefix, and the user sees exactly what was typed. As a pattern:

```csharp
sheet.Cells[r, 8].Value = row.Description;
```

Setting `Value` on a cell that has a `Formula` clears the formula, and the other way round; never build a `Formula` string from user text. A test can type `=SUM(A1)` as a description and check that it reads back as that text with no formula.

## Secrets and configuration

WorkSite's rule is short: NO SECRETS IN THE REPOSITORY. The signing key, the database password, the certificate password and the demo password live in `samples/WorkSite/.env`, which git ignores, and reach the backend as environment variables. `appsettings.json` repeats only the non-secret defaults - the issuer, the lifetimes, the rate limits and the Content-Security-Policy. The demo account's password is a setting that is never sent to a client: the anonymous meta action sends only the username. [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) shows the settings classes and the start-up check, and [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) shows how the build program creates `.env` with random secrets from a committed example.

## Testing what this chapter builds

WorkSite's API tests host the real backend and check every rule in this chapter from the outside, the way a browser would: every protected route answers an empty 401 when signed out; the sign-in cookies have the right path, flags and lifetime; a failed sign-in does not say which part was wrong; session revocation and refresh-token rotation behave with several clients; tokens and passwords never leave the server; a request without the marker, or with the wrong one, is refused and changes nothing; a factory with lowered limits proves the rate limits; the security headers are on every kind of response; and the hubs' Origin and sign-in rules hold. The frontend's pure functions - `safe_next`, `hub_session_change`, `end_notice` - are tested natively with `cargo test`. [12 - Testing your web application](12-testing-your-web-application.md) teaches the whole set, and [BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md) has every recipe.

## What the samples do not show

[BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) lists the security topics no sample demonstrates: a backend behind a reverse proxy (forwarded headers, and rate limits by the visitor's real address) and a limit on the size of a request body. WorkSite's own choices - JWTs in cookies, a session row per sign-in - are one way to authenticate; the platform requires only the rules in [The platform rules for who may call](#the-platform-rules-for-who-may-call).

## Every recipe and where it lives

| Topic | Blueprint file |
| --- | --- |
| Cookies, access tokens, JwtBearer, claims, passwords, sessions, refresh, sign-out, password change, rate limits | [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md) |
| The sign-in pages, return paths, sign-out and sign-in across applications in the frontend | [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md) |
| Every record scoped to its user, the request marker, the hub origin, the Content-Security-Policy, private downloads | [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md) |
| The request marker's declaration, the base controller, policies and `ApiProblems.Forbidden` | [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md) |
| The pipeline order and the services extension | [BLUEPRINTS-AppStructureAndStartup.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-AppStructureAndStartup.md) |
| The session signal and the end-of-session notices | [BLUEPRINTS-StateAndDataFlow.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StateAndDataFlow.md) |
| Hubs that need sign-in, telling SignalR about sign-in, the session hub | [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md), [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md) |
| Testing cookies, the marker, the headers, the rate limits and the hubs | [BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md) |

The options, the error bodies, the request marker, the session refresh outcomes and the session cookies are documented in full in the repository's [`AGENT-README.txt`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt).

## Checklist

- [ ] HSTS (outside Development) comes before `UsePlatformBackend`; routing, the rate limiter, authentication, authorization, controllers and hubs come after it, in that order
- [ ] Every action and every hub class carries `[Authorize]` or `[AllowAnonymous]`; no global filter or fallback policy is relied on
- [ ] A 401 that means "not signed in" or "session ended" has an empty body; every other error is the standard error body
- [ ] The session rides in HttpOnly, Secure, SameSite=Strict cookies; the access cookie is scoped to `/api`, the refresh cookie to `/api/auth`
- [ ] Every authenticated request checks that its session is still live, so sign-out takes effect at once
- [ ] Passwords are checked with the same cost for unknown identifiers, and a wrong password does not say which part was wrong
- [ ] Only a hash of each refresh token is stored; rotation is one UPDATE, and a reused token revokes the session
- [ ] Exactly one action is marked `[WireSessionRefresh]`: POST, `[AllowAnonymous]`, taking nothing, answering an empty 401 when it cannot renew
- [ ] The backend declares `[assembly: WireRequestMarker(...)]`, even when nothing needs sign-in
- [ ] Sign-in, register and refresh are rate-limited with the standard 429 body and `Retry-After`
- [ ] The user id comes only from the token; every repository call takes it; another user's record answers 404
- [ ] Every hub is mapped below `/api/hubs`; `RequireHubOrigin` stays on, and the dev server's origin is added in Development only
- [ ] The backend sends the platform's Content-Security-Policy, on one line, and the browser console shows no violations
- [ ] The frontend uses no inline styles, no JavaScript of its own, and sets the tab title with `browser::set_title`
- [ ] The frontend makes the generated set-up call once, asks who is signed in once, and tells SignalR when the session starts and ends
- [ ] A return path is accepted only when it stays inside the application
- [ ] Every download of one user's data answers `Cache-Control: no-store`, and compression stays off for answers that mix secrets with request text
- [ ] No secret is in the repository or in `appsettings.json`

---

**Where to go next**

- [12 - Testing your web application](12-testing-your-web-application.md) - the next chapter: testing the cookies, the marker, the headers and the hubs
- [06 - Live updates with SignalR](06-live-updates-with-signalr.md) - hubs that need sign-in, and the session hub that signs out every tab
- [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) - the sessions table and the per-user repositories
- [The CodeBrix.WebPlatform repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - the WorkSite sample and the AGENT-README
