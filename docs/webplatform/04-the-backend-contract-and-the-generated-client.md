<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › The backend contract and the generated client</sub>

# The backend contract and the generated client

**By the end of this chapter you will be able to declare a REST controller that the platform turns into typed Rust functions, call those functions from a page, answer every error with the platform's one standard error body, and validate a form on both sides with the same field names.** The contract between the C#/.NET backend and the Rust frontends is never written down twice: it lives as attributes on the backend's controllers and contract classes, and the frontend's client code is generated from the compiled backend on every build. There is no contract document to keep in step and no API client to maintain by hand.

This chapter teaches the path and the reasons. [05 - Endpoint kinds](05-endpoint-kinds.md) is the companion catalog: every kind of action, parameter, answer and model, each end to end. Hubs have their own chapter, [06 - Live updates with SignalR](06-live-updates-with-signalr.md), and so do files, [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md).

## How the contract travels

A CodeBrix.WebPlatform application has one ASP.NET Core backend and one or more frontend applications written in Rust and compiled to WebAssembly. The build program builds the backend first, then reads the compiled backend assembly - without running it - and writes the Rust client code into every frontend.

```mermaid
flowchart LR
    A["Controllers and contract classes"] --> B["Compiled backend assembly"]
    B --> C["BackendMapper reads it"]
    C --> D["RustClientGenerator writes src/generated"]
    D --> E["Pages call api functions"]
    E --> F["Shared crate's REST client"]
    F --> G["The backend's /api"]
```

Four packages and one Rust crate take part. Core and Backend run in the backend and the shared crate is compiled into every frontend; BackendMapper and FrontendBuilder are used only while the application is built.

| Piece | Where it is referenced | What it does in the contract |
|---|---|---|
| [CodeBrix.WebPlatform.Core.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Core.ApacheLicenseForever) | Every project that holds contract classes (it comes with the Backend package) | The contract attributes (`CodeBrix.WebPlatform.Core.Mapping`) and the standard error body (`CodeBrix.WebPlatform.Core.Problems`); no dependency beyond .NET |
| [CodeBrix.WebPlatform.Backend.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Backend.ApacheLicenseForever) | The backend | `AddPlatformBackend` and `UsePlatformBackend`: the problem bodies for what ASP.NET Core answers by itself, the request-marker check, the hub Origin check, the security headers; `ApiProblems`, the standard error answers |
| [CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever) | The build program only (through FrontendBuilder) | `BackendMapper.Map` reads the compiled backend; `RustClientGenerator` writes the Rust code |
| [CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever) | The build program | Calls the mapper and the generator on every `generate`, `build` and `serve`, and writes out the shared crate |
| The shared crate `codebrix_webplatform` | Every frontend (written out at build time) | The one REST client every generated function goes through, the error type `ApiError`, query strings, calendar dates and browser helpers |

> [!WARNING]
> Never reference BackendMapper from the backend. It is a build-time library; only the build program references it.

## The platform rules the mapper reads

BackendMapper reads metadata. Whatever the backend configures at run time in `Program.cs` is invisible to it, so a platform backend follows a few rules. The mapper enforces the ones it can see, and the generated client assumes the rest.

| Area | The rule |
|---|---|
| JSON | camelCase property names on the wire, always; do not change the serializer's naming policy. An enum is written as its number unless the enum type carries `[JsonConverter(typeof(JsonStringEnumConverter))]`; never register an enum converter globally. `[JsonPropertyName]` and `[JsonIgnore]` on a property are honored |
| Routing | Attribute routing only: `[Route]` on the controller, one of `[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpDelete]`, `[HttpPatch]` on each action. Every controller has `[ApiController]`. One HTTP method attribute and one route per action |
| Who may call | Every action is covered by `[Authorize]` or `[AllowAnonymous]`, on the action or its controller. A global authorization filter or fallback policy cannot be seen and does not count |
| Answers | Every action declares its success answer. Every error answer is an `ApiProblem` written as `application/problem+json`; the one exception is a 401 that means "not signed in" or "the session has ended", which has an empty body. A request that changes state (anything but GET and HEAD) is refused unless it carries `X-Requested-With` with the application's value |
| Sign-in | A backend with anything that needs sign-in declares its request marker (`[assembly: WireRequestMarker]`) and marks the one action that renews an expired session (`[WireSessionRefresh]`) |
| Hubs | Every hub derives from `Hub<TClient>` and carries `[WireHub("/path")]` - see [06 - Live updates with SignalR](06-live-updates-with-signalr.md) |

The answers come from ASP.NET Core code, and the Backend package has all of it: a backend that makes its two calls, `builder.Services.AddPlatformBackend` and `app.UsePlatformBackend`, gets the problem bodies for what the framework answers by itself, the model-binding answer, the unknown-API answer and the request-marker check. Each piece can be switched off in `PlatformBackendOptions`.

## Write a controller that BackendMapper can read

Every action must say, in attributes, its method and route, who may call it and what it answers on success. Here is the start of WorkSite's clients controller, from [ClientsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ClientsController.cs):

```csharp
/// <summary>The signed-in user's clients.</summary>
[ApiController]
[Authorize]
[Route("api/clients")]
public sealed class ClientsController : WorkSiteControllerBase
{
    private const string NameTaken = "You already have a client with that name.";
    private const string HasProjects = "This client still has projects. Archive it instead.";

    private readonly IClientRepository _clients;
    private readonly ChangeNotifier _changes;

    /// <summary>Creates the controller.</summary>
    /// <param name="clients">The client store.</param>
    /// <param name="changes">Tells the user's other tabs about a change.</param>
    public ClientsController(IClientRepository clients, ChangeNotifier changes)
    {
        _clients = clients;
        _changes = changes;
    }

    /// <summary>Lists the clients, ordered by name.</summary>
    /// <param name="includeArchived">Whether archived clients are included (default false).</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the clients.</returns>
    [HttpGet]
    [ProducesResponseType(typeof(IReadOnlyList<Client>), StatusCodes.Status200OK)]
    public async Task<IActionResult> List([FromQuery] bool? includeArchived, CancellationToken cancellationToken)
        => Ok(await _clients.ListAsync(CurrentUserId, includeArchived ?? false, cancellationToken));

    /// <summary>Reads one client.</summary>
    /// <param name="id">The client id.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the client; 404.</returns>
    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(Client), StatusCodes.Status200OK)]
    public async Task<IActionResult> Get(Guid id, CancellationToken cancellationToken)
    {
        var client = await _clients.GetAsync(CurrentUserId, id, cancellationToken);
        return client == null ? ItemNotFound() : Ok(client);
    }
```

Notice what carries the contract: `[ApiController]`, `[Authorize]` and `[Route("api/clients")]` on the class; one HTTP method attribute with its route template on each action; `[ProducesResponseType(typeof(T), status)]` for the success answer of an action that returns `IActionResult`. Route values travel in the path, `[FromQuery]` values as query values, and the `CancellationToken` parameter is skipped. No error answer is declared, because every error answer is the standard problem body.

The generator turns each action into one async function in a module named after the controller. This is build output, adapted from the WorkSite frontend's `src/generated/api.rs` in [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md), shown so you can see the result:

```rust
/// `WorkSite.Api.Controllers.ClientsController`
pub mod clients {
    use super::*;

    /// `GET /api/clients` (needs sign-in).
    pub async fn list(include_archived: Option<bool>) -> ApiResult<Vec<Client>> {
        // ...
    }

    pub async fn get(id: &str) -> ApiResult<Client> { /* ... */ }
    pub async fn create(request: &ClientRequest) -> ApiResult<Client> { /* ... */ }
    pub async fn update(id: &str, request: &ClientRequest) -> ApiResult<Client> { /* ... */ }
    pub async fn delete(id: &str) -> ApiResult<()> { /* ... */ }
}
```

Four things to notice:

- The `:guid` route constraint is dropped from the generated path; the id travels as `&str`.
- A `bool?` query parameter is optional (`Option<bool>`) in the generated function, and the action supplies the default (`includeArchived ?? false`).
- An action that returns `Task<IActionResult>` says nothing about its answer by itself: without `[ProducesResponseType]` the mapper reports a problem and the build fails, listing every gap.
- One success shape per action: 201 with a `Client`, or 204 with no body, never both.

### What the mapper needs from each action

The AGENT-README's DECLARING A REST ACTION section is the authority; this is its content in table form.

| Part | What the mapper reads |
|---|---|
| HTTP method and route | `[HttpGet("{id:guid}")]` on the action, joined to the controller's `[Route("api/clients")]`. `[controller]` and `[action]` tokens are replaced. An action template that starts with `/` or `~/` stands alone. Route constraints are dropped from the generated path |
| Route parameters | A parameter whose name matches a route token, or `[FromRoute]` |
| Body | `[FromBody]`, or a class-type parameter without an attribute; at most one |
| Query values | `[FromQuery]`, or a single-value parameter without an attribute. A class read with `[FromQuery]` is spread into one query value per settable single-value property |
| Skipped | `CancellationToken`, `[FromServices]`, `[FromKeyedServices]` |
| Who may call | `[Authorize]` or `[AllowAnonymous]` on the action or the controller; `[AllowAnonymous]` anywhere wins |
| Success answer | `[ProducesResponseType(typeof(T), StatusCodes.Status200OK)]`, `[ProducesResponseType<T>(StatusCodes.Status201Created)]`, `[ProducesResponseType(StatusCodes.Status204NoContent)]` for no body, or a return type of `ActionResult<T>`, `T`, `Task<T>` or `ValueTask<T>` |
| Error answers | Need no declaration. A declared one (`[ProducesResponseType(typeof(ApiProblem), 400)]`) must have `ApiProblem` or no body type |

A query parameter is optional when it is a nullable value type, has a default value, or is a reference type marked `[WireOptional]`. Only the controllers in the backend assembly itself are mapped; contract classes may live in any assembly the backend references.

Not supported, and reported as a problem: catch-all route parameters (`{*rest}`), optional route parameters (`{id?}`), route default values (`{page=1}`), more than one method or route on an action, `[HttpHead]` and `[HttpOptions]`, `[FromHeader]`, `[FromForm]`, `ref` and `out` parameters, and a collection in the query string.

> [!IMPORTANT]
> An empty text value arrives as a missing one. ASP.NET Core binds a query value that is empty or blank (`name=`) exactly as a missing value - null for a string - and the generated client never sends an empty one. An action whose `[WireRequired]` string query value may legitimately be empty must treat null as empty. [05 - Endpoint kinds](05-endpoint-kinds.md#a-required-text-query-value-that-may-be-empty) shows the shape.

## The contract attributes

All of them are in `CodeBrix.WebPlatform.Core.Mapping`. They are read by BackendMapper and have no effect at run time, except `WireHubAttribute.GetPath` and `WireRequestMarkerAttribute.GetValue`, which the backend calls itself.

| Attribute | Target | What it declares |
|---|---|---|
| `[WireRequired]` / `[WireOptional]` | Class, struct, interface, method, property, parameter, return value | Whether a reference-type value is always there (`T`) or may be missing (`Option<T>`) |
| `[WireType("RustType")]` | Property, parameter, return value | The Rust type for one value, overriding the type map |
| `[WireFile]` / `[WireFile(CanSeek = true)]` | A REST action | The answer is a file, not JSON; with `CanSeek`, parts of it may be requested |
| `[WireIgnore]` | Class, method, property | Leaves a controller, hub, action, hub method or property out of the generated code |
| `[WireHub("/path")]` | A hub class | The path the hub is served at, read by both sides |
| `[assembly: WireRequestMarker("value")]` | The backend assembly, once | The value the backend demands in `X-Requested-With` |
| `[WireSessionRefresh]` | One REST action | The action that renews an expired session |

### WireRequired and WireOptional

A .NET reference type - a string, a class, a collection - says nothing about whether it can be null, but the Rust code must hold either `T` or `Option<T>`. So every reference-type property, parameter and return value of the contract needs one of the two. The nearest declaration wins: on the member itself, otherwise on the method, otherwise on the declaring class or interface.

The practical way is `[WireRequired]` on each contract class and `[WireOptional]` on the few members that may be null. This example is from the AGENT-README:

```csharp
    [WireRequired]
    public sealed class Client
    {
        public Guid Id { get; set; }             // value type: always present
        public string Name { get; set; }         // required (from the class)
        [WireOptional]
        public string Notes { get; set; }        // Option<String> in Rust
        public decimal? HourlyRate { get; set; } // nullable value: optional
    }
```

Value types need neither attribute: `int` is always present, `int?` is optional. What needs no marker at all: the items of a list and the values of a dictionary (always present), a request body parameter, a route parameter, and the success answer of a REST action.

There is one special case. `[WireRequired]` placed directly on a nullable value-type property or parameter declares that the frontend always sends the value even though the backend accepts null - so the backend can answer a missing value with its own validation message:

```csharp
    [WireRequired]
    public Guid? ProjectId { get; set; }         // Rust: project_id: String
```

A declaration on the method or the class does not have that effect. [Validation end to end](#validation-end-to-end) below shows the whole request class and the checks behind it.

> [!WARNING]
> `[WireRequired]` is a promise the backend must keep. A required string that arrives as null makes the frontend report "The server sent an answer this page could not read" (`ApiError::Decode`). Either never send null - WorkSite initializes such strings to `string.Empty` - or mark the member `[WireOptional]`.

### WireType

`[WireType]` overrides the Rust type for one value. `Import` is the path the generated code imports it from, and `With` names a module that reads and writes it as JSON:

```csharp
    [WireType("Money", Import = "crate::money::Money",
              With = "crate::money::as_text")]
    public decimal Amount { get; set; }
```

For an application-wide change, use the build program's `RustTypeMap` instead. Both are shown end to end in [05 - Endpoint kinds](05-endpoint-kinds.md#numbers-and-exact-money).

### WireFile

`[WireFile]` marks an action whose answer is a file. The action must answer GET, reads no body and needs no declared response type, and the generated code gets three functions for it: `<name>_url` (the address, for the browser), `<name>_bytes` (the whole file, through the shared client) and `<name>_stream` (the body in pieces as it arrives). `[WireFile(CanSeek = true)]` adds `<name>_range` and `<name>_stream_from`, and the Backend package answers range requests for the file. The summary is in [05 - Endpoint kinds](05-endpoint-kinds.md#files-and-downloads); the whole subject is [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md).

### WireIgnore: leave a health probe out of the client

An endpoint that exists for load balancers, container health checks or a build program that waits for the backend - never for the frontend - should not appear in the generated client. `[WireIgnore]` on the controller leaves it out, and it then needs no declared answer type. WorkSite's health probe, from [HealthController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/HealthController.cs):

```csharp
/// <summary>
/// Health check: whether the database answers, and its schema version. The build program's <c>run</c> waits on it before
/// it prints the site's address.
/// </summary>
[ApiController]
[AllowAnonymous]
[Route("api/health")]
[WireIgnore]
public sealed class HealthController : WorkSiteControllerBase
{
    private readonly SchemaVersionReader _schemaVersion;
    private readonly ILogger<HealthController> _logger;

    /// <summary>Creates the controller.</summary>
    /// <param name="schemaVersion">Reads the schema version.</param>
    /// <param name="logger">Where database failures are logged.</param>
    public HealthController(SchemaVersionReader schemaVersion, ILogger<HealthController> logger)
    {
        _schemaVersion = schemaVersion;
        _logger = logger;
    }

    /// <summary>Reports whether the database answers, and its schema version.</summary>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 <c>{ status: "ok", databaseVersion }</c>; 503 when the database does not answer.</returns>
    [HttpGet]
    public async Task<IActionResult> Get(CancellationToken cancellationToken)
    {
        try
        {
            var version = await _schemaVersion.GetCurrentVersionAsync(cancellationToken);
            return Ok(new HealthResponse { Status = "ok", DatabaseVersion = version });
        }
        catch (Exception e) when (e is not OperationCanceledException)
        {
            _logger.LogError(e, "The health check could not reach the database.");
            return StatusCode(503, new HealthResponse { Status = "unavailable", DatabaseVersion = 0 });
        }
    }
```

`[AllowAnonymous]` is still there: the probe is called without a session, and the rule that every action says who may call it is the application's rule too. Use `[WireIgnore]` the same way for a catch-all controller of your own, although with the Backend package none is needed - unknown `/api` addresses are answered for you.

### WireRequestMarker: declare the marker once

Every request that changes state must carry `X-Requested-With` with the application's value. The generated frontend code sends it and the Backend package's check demands it; declaring it once means the two can never drift apart. WorkSite declares it in a file of its own, [WireDeclarations.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/WireDeclarations.cs):

```csharp
using CodeBrix.WebPlatform.Core.Mapping;

//What WorkSite's backend declares about itself for the generated frontend code. The value is the
//one the platform backend (UsePlatformBackend) demands in X-Requested-With (it reads it back from here).
[assembly: WireRequestMarker("WorkSite")]
```

The generator writes the value into the frontend's `src/generated/mod.rs` (build output, adapted from the WorkSite frontend in [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md)):

```rust
/// The value the backend demands in `X-Requested-With` on every request that changes state
/// (its `[assembly: WireRequestMarker]`).
pub const REQUEST_MARKER: &str = "WorkSite";
```

A backend where everything is open to everyone declares a marker all the same, because the Backend package's check is on by default. SoundAndPicture's generated set-up call then passes only the marker to the shared crate, since there is no session to renew (generated code, adapted from the SoundAndPicture frontend's `src/generated/mod.rs` in the same blueprint file):

```rust
/// The value the backend demands in `X-Requested-With` on every request that changes state
/// (its `[assembly: WireRequestMarker]`).
pub const REQUEST_MARKER: &str = "SoundAndPicture";

/// Sets up the platform's REST and SignalR clients for this backend, in one call. Nothing of the
/// backend needs sign-in, so there is no session to renew. Call it once, on the application's
/// first render (for example in `use_hook`), before any request.
pub fn configure_platform() {
    codebrix_webplatform::configure(PlatformConfig {
        request_marker: Some(REQUEST_MARKER.to_string()),
        ..PlatformConfig::default()
    });
}
```

What to remember about the marker:

- It is required when anything of the backend needs sign-in, and the Backend package's check needs one even when nothing does (or switch the check off with `RequireRequestMarker = false`). Without a declared marker and with the check on, `UsePlatformBackend` throws at start-up.
- A valid value is visible ASCII with single spaces, at most 100 characters (`WireRequestMarkerAttribute.IsValidValue`).
- A state-changing request without it is answered 400 `missing_request_header`.
- The SignalR negotiate call is a POST under `/api`, so it needs the header too; the one set-up call makes the SignalR client send it.
- Never type the marker into the frontend, or a second copy into the backend. A check of your own reads it back with `WireRequestMarkerAttribute.GetValue(typeof(Program).Assembly)`.

### WireSessionRefresh

`[WireSessionRefresh]` marks the one action that renews an expired session. It must answer POST, be `[AllowAnonymous]`, take nothing, and answer 401 with an empty body when the session cannot be renewed. Its success answer is handed to the application through the one set-up call. Sessions and sign-in are the subject of [11 - Security and sign-in](11-security-and-sign-in.md); this is the declaration, from the AGENT-README:

```csharp
    [HttpPost("refresh")]
    [AllowAnonymous]
    [WireSessionRefresh]
    [ProducesResponseType(typeof(UserResponse), StatusCodes.Status200OK)]
    public async Task<IActionResult> Refresh(CancellationToken token)
```

## Create, update and delete with their standard answers

A resource the user can create, change and delete has to let the frontend tell "invalid", "not found", "already exists" and "cannot delete, still in use" apart. POST validates, creates and answers 201 with the new record; PUT reads the existing record (404 if missing), validates, updates and answers 200; DELETE answers 204, 404, or 409 when the record is still in use. The rest of WorkSite's clients controller, from [ClientsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ClientsController.cs):

```csharp
    /// <summary>Creates a client.</summary>
    /// <param name="request">The client's values.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>201 with the client; 400; 409 when the name is taken.</returns>
    [HttpPost]
    [ProducesResponseType(typeof(Client), StatusCodes.Status201Created)]
    public async Task<IActionResult> Create([FromBody] ClientRequest request, CancellationToken cancellationToken)
    {
        var (input, errors) = Read(request, isArchived: false);
        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        try
        {
            var client = await _clients.CreateAsync(CurrentUserId, input, cancellationToken);
            await _changes.NotifyAsync(CurrentUserId, ChangedEntity.Client, ChangeKind.Created, client.Id);
            return Created($"/api/clients/{client.Id}", client);
        }
        catch (DuplicateValueException)
        {
            return ProblemResult(ApiProblems.Conflict(NameTaken, "name", NameTaken));
        }
    }

    /// <summary>Replaces a client's values.</summary>
    /// <param name="id">The client id.</param>
    /// <param name="request">The new values; <c>isArchived</c> is kept when absent.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the client; 400; 404; 409 when the name is taken.</returns>
    [HttpPut("{id:guid}")]
    [ProducesResponseType(typeof(Client), StatusCodes.Status200OK)]
    public async Task<IActionResult> Update(Guid id, [FromBody] ClientRequest request, CancellationToken cancellationToken)
    {
        var userId = CurrentUserId;
        var existing = await _clients.GetAsync(userId, id, cancellationToken);
        if (existing == null)
        {
            return ItemNotFound();
        }

        var (input, errors) = Read(request, request?.IsArchived ?? existing.IsArchived);
        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        try
        {
            var client = await _clients.UpdateAsync(userId, id, input, cancellationToken);
            if (client == null)
            {
                return ItemNotFound();
            }

            await _changes.NotifyAsync(userId, ChangedEntity.Client, ChangeKind.Updated, client.Id);
            return Ok(client);
        }
        catch (DuplicateValueException)
        {
            return ProblemResult(ApiProblems.Conflict(NameTaken, "name", NameTaken));
        }
    }

    /// <summary>Deletes a client that has no projects.</summary>
    /// <param name="id">The client id.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>204; 404; 409 when the client still has projects.</returns>
    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    public async Task<IActionResult> Delete(Guid id, CancellationToken cancellationToken)
    {
        var outcome = await _clients.DeleteAsync(CurrentUserId, id, cancellationToken);
        if (outcome == DeleteOutcome.Deleted)
        {
            await _changes.NotifyAsync(CurrentUserId, ChangedEntity.Client, ChangeKind.Deleted, id);
        }

        return outcome switch
        {
            DeleteOutcome.Deleted => NoContent(),
            DeleteOutcome.InUse => ProblemResult(ApiProblems.Conflict(HasProjects, "projects", HasProjects)),
            _ => ItemNotFound(),
        };
    }
```

Notice three things. `ApiProblems.Conflict(title, field, message)` puts the message under the field name, so the frontend form can show it beside the right input. The change notice to the user's other tabs is sent only after the database change succeeded (the hub side is in [06 - Live updates with SignalR](06-live-updates-with-signalr.md)). And `Created(...)` takes the address of the new record, but the generated client reads only the body. `ProblemResult`, `Invalid` and `ItemNotFound` come from the sample's base controller, shown in [The standard error body](#the-standard-error-body).

## An anonymous controller over in-memory data

A small API with no sign-in and no database - a prototype, a demonstration - follows the same rules. ApplicationSplitter's admin controller marks the class `[AllowAnonymous]`, returns `ActionResult<T>` (so no attribute is needed for the answer), keeps the shared list in a static field guarded by a lock, and returns copies so callers never hold the live objects. From [AdminController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Controllers/AdminController.cs):

```csharp
/// <summary>Made-up user accounts for the admin application. They live in memory and start anew with the backend.</summary>
[ApiController]
[AllowAnonymous]
[Route("api/admin")]
public sealed class AdminController : ControllerBase
{
    private static readonly object Gate = new object();
```

```csharp
    /// <summary>Every account.</summary>
    /// <returns>The accounts, by number.</returns>
    [HttpGet("users")]
    public ActionResult<IReadOnlyList<TeamMember>> Users()
    {
        lock (Gate)
        {
            return Members.Select(Copy).ToArray();
        }
    }

    /// <summary>Switches an account between enabled and disabled.</summary>
    /// <param name="id">The account's number.</param>
    /// <returns>The account as it is now, or 404.</returns>
    [HttpPost("users/{id:int}/toggle")]
    public ActionResult<TeamMember> Toggle(int id)
    {
        lock (Gate)
        {
            var member = Members.FirstOrDefault(m => m.Id == id);
            if (member == null)
            {
                return NotFound();
            }

            member.Enabled = !member.Enabled;
            return Copy(member);
        }
    }
```

```csharp
    private static TeamMember Copy(TeamMember member)
        => new TeamMember { Id = member.Id, Name = member.Name, Email = member.Email, Role = member.Role, Enabled = member.Enabled };
```

The generator turns `[HttpPost("users/{id:int}/toggle")]` into `admin::toggle(id: i32)`. Even with no sign-in, the POST is a state-changing request and must carry the request marker; the generated client sends it. `return NotFound();` has no body of its own, but the Backend package gives every bodiless 4xx below `/api` the standard body, so the page still gets a sentence to show. The data starts anew with the backend: the sample has no database by design.

## One API for several frontend applications

A platform application has one backend and one or more frontend applications, and the generated client is written into every one of them. The backend names no application - the build program is the only place the names exist - but its controllers can follow the cut: `api/sales` for the sales application, `api/admin` for the admin one. From ApplicationSplitter's [SalesController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Controllers/SalesController.cs):

```csharp
/// <summary>Made-up sales data for the sales application.</summary>
[ApiController]
[AllowAnonymous]
[Route("api/sales")]
public sealed class SalesController : ControllerBase
```

GraphicsDemo groups the services it registers by the application they serve, from [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Api/Program.cs):

```csharp
        // The models (GraphicsDemo.Assets): one library for the backend, which serves the model
        // files unchanged (the browser's glTF loader reads them) and writes the blobs of the two
        // models built in code on first use; each is read or written once and kept.
        builder.Services.AddSingleton<ModelLibrary>();
        // The fonts of the "animation" application (TrueType files, served unchanged).
        builder.Services.AddSingleton<FontLibrary>();
        // The pictures of the "animation" application (decoded on the backend, served as pixels).
        builder.Services.AddSingleton<PictureLibrary>();
```

An application that needs another application's part of the API calls it; the client is the same in both. GraphicsDemo's animation application fetches the graphics part for its one 3D scene - adapted from `frontends/animation/src/main.rs` in [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md):

```rust
    // The "live-pickup" scene's 3D source: model files the graphics crate's glTF loader reads, and
    // the ground's blob (...; each file once).
    demo::live_pickup::fetch_scene_models().await?;
```

Do not try to give each application its own generated client: the build writes the same code into every one, and the generated module allows the unused items. Splitting the frontends never splits the backend; a developer who wants different backends makes separate platform applications. And keep route prefixes and application names apart in your head: an application at `/sales` and an API at `/api/sales` are unrelated to the platform; the matching names are a convention of the sample. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) covers the split itself.

## What the generator writes

`RustClientGenerator.Generate` returns these files, which the build program writes into each frontend's `src/generated` folder:

| File | What it holds |
|---|---|
| `mod.rs` | Declares the others, carries `#![allow(dead_code, unused_imports)]` because an application rarely calls every endpoint, and holds what the backend declares about itself (`REQUEST_MARKER`, `SESSION_REFRESH_PATH`) with the one set-up call, `configure_platform` |
| `models.rs` | One struct per contract class, one enum per enum |
| `api.rs` | One module per controller, one function per endpoint (left out when the backend has no endpoints) |
| `hubs.rs` | One descriptor and one type per hub (left out when there are no hubs) |
| `file_sources.rs` | One module per file source the backend declares (left out when it declares none) |

This is the shape of the generated code, from the AGENT-README's WHAT THE GENERATED CODE LOOKS LIKE:

```rust
    // models.rs
    #[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize)]
    #[serde(rename_all = "camelCase")]
    pub struct Client {
        pub id: String,
        pub name: String,
        #[serde(default)]
        pub notes: Option<String>,
        pub total_hours: f64,
    }

    // api.rs
    pub mod clients {
        /// `GET /api/clients` (needs sign-in).
        pub async fn list(include_archived: Option<bool>) -> ApiResult<Vec<Client>>
        /// `PUT /api/clients/{id}` (needs sign-in).
        pub async fn update(id: &str, request: &ClientRequest) -> ApiResult<Client>
        /// `DELETE /api/clients/{id}` (needs sign-in).
        pub async fn delete(id: &str) -> ApiResult<()>
        /// The address of `GET /api/clients/{id}/logo.png` (needs sign-in), ...
        pub fn logo_url(id: &str) -> String                      // [WireFile]
        /// `GET /api/clients/{id}/logo.png` (needs sign-in), the file read as bytes.
        pub async fn logo_bytes(id: &str) -> ApiResult<Vec<u8>>  // [WireFile]
        /// `GET /api/clients/{id}/logo.png` (needs sign-in), the file's ...
        pub async fn logo_stream(id: &str) -> ApiResult<client::ByteStream> // same
    }
```

The naming and shape rules:

| Generated item | Rule |
|---|---|
| Module | The controller's name without `Controller`, in snake_case |
| Function | The action's name in snake_case, without an `Async` suffix; a `[WireFile]` action gets `_url`, `_bytes` and `_stream` functions (and `_range`, `_stream_from` with `CanSeek`) |
| Arguments | Route values in path order, then the body (`&T`), then the query values. String-like values are taken as `&str`; numbers, flags, dates and enums by value; everything else by reference |
| Many query values | More query values than `RustClientOptions.MaxSeparateQueryArguments` (two by default) are taken as one generated struct named `<Action>Query` in the controller's module, with a `Default` |
| Struct fields | snake_case; a Rust keyword becomes a raw identifier (`r#type`); `Default` is derived when every field has a natural default |
| Enums | `ALL`, `as_str()`, `value()`, `from_value()` and `Display` (the member's name); `Copy`, with the first member as `Default` |
| Return type | `ApiResult<T>` (`codebrix_webplatform::api::ApiResult`), `ApiResult<()>` for no body |

Every generated function goes through the shared client with an `Auth` value: `Auth::Session` for an endpoint that needs sign-in, `Auth::Public` for one open to everyone. The doc comment on each function says which (`(needs sign-in)` or `(open to everyone)`).

> [!IMPORTANT]
> The generated code is build output: never edit it and do not commit it. Its folder carries its own `.gitignore`. `WriteTo` leaves unchanged files untouched (so cargo does not rebuild for nothing), deletes stale generated files, and refuses the whole folder - writing nothing - as soon as it finds a file without the generated marker, so hand-written Rust never belongs in `src/generated`. Change the backend, the type map or a template instead.

### The type mapping in brief

The default mapping turns `string`, `Guid`, `DateTime`, `DateTimeOffset`, `TimeOnly`, `TimeSpan`, `Uri`, `char` and `byte[]` into `String`; the integer and floating-point types into their Rust equivalents; `decimal` into `f64`; `DateOnly` into the shared crate's `Date`; `JsonElement` into `serde_json::Value`; collections into `Vec<T>`; `Dictionary<string, T>` into `BTreeMap<String, T>`; and the application's own classes and enums into generated structs and enums. Anything else - `object`, an interface or abstract class as a contract type, a dictionary with non-string keys - is a problem. The full table and every way to change it are in [05 - Endpoint kinds](05-endpoint-kinds.md#the-type-mapping-table).

### Options and templates

`RustClientOptions` holds `SharedCratePath` (`codebrix_webplatform`), `SignalRModulePath` (leave it alone), `MaxSeparateQueryArguments` (2) and `Templates`. Every file is written from a replaceable template in the CodeBrix.Templating language; start a changed template from `RustTemplates.BuiltIn(name)` with `"mod"`, `"models"`, `"api"`, `"hubs"` or `"file_sources"`. A template with a syntax error, or one that fails while it is applied, makes `Generate` throw `BackendMapException` naming the template. The AGENT-README lists every value a template sees.

### When the contract is incomplete

`BackendMapper.Map` throws `BackendMapException` for anything that goes wrong. When the contract is incomplete or uses something unsupported, its `Problems` list holds every problem found in the whole backend, in one throw, so they can all be fixed in one pass. Each `MappingProblem` has a `Location` (`"ClientsController.Update"`, `"TimeEntry.Description"`) and a `Message` saying what is missing and what to do. When the assembly cannot be read, `Problems` is empty and the message says what could not be read.

| The mapper says | The fix |
|---|---|
| "the reference type String is neither [WireRequired] nor [WireOptional]" | Put `[WireRequired]` on the contract class and `[WireOptional]` on the members that may be null |
| "the success answer is not declared" | Add `[ProducesResponseType(typeof(T), StatusCodes.Status200OK)]`, or `[ProducesResponseType(StatusCodes.Status204NoContent)]` when there is no body, or return `ActionResult<T>` |
| "neither the action nor its controller says who may call it" | Add `[Authorize]` or `[AllowAnonymous]`; a fallback policy in `Program.cs` does not count |
| "a [WireFile] action must answer GET" / "cannot read a body" | Make two actions: one that takes the body and answers an identifier, and a `[WireFile]` GET for that identifier |
| "the generated function '..._url' ... would have the same name as one generated for another action" | Rename one of the two actions |
| "actions or hubs of the backend need sign-in, but no action is marked [WireSessionRefresh]" | Declare the refresh action and the request marker - see [11 - Security and sign-in](11-security-and-sign-in.md) |

Point `BackendMapOptions.AssemblyPath` at the build or publish output, where the backend's other projects and packages sit beside it - never at an `obj/` folder or a lone copied DLL.

### Pin what the generator writes in the build program's tests

Contract changes - a route token, a generic model, a `[WireType]`, a new hub message shape - can be pinned by a fast test that needs no frontend build. The build program's test project references the backend, so the compiled backend assembly sits beside the tests; `BackendMapper.Map` reads it with the build program's own type map, and `RustClientGenerator.Generate` returns the files as text. These helpers are a pattern (no application in the repository contains them), from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
private static string BackendAssembly => System.IO.Path.Combine(System.AppContext.BaseDirectory, "WorkSite.Api.dll");

private static BackendMap MapBackend(RustTypeMap types = null)
    => BackendMapper.Map(new BackendMapOptions { AssemblyPath = BackendAssembly, Types = types ?? WorkSiteFrontend.CreateTypeMap() });

private static string Generated(BackendMap map, string file, RustClientOptions options = null)
    => RustClientGenerator.Generate(map, options).Single(f => f.RelativePath == file).Content;
```

A test built on them asserts on the `BackendMap` model - also a pattern, from [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md):

```csharp
[Fact]
public void the_controller_token_and_a_route_that_starts_with_a_slash_are_resolved()
{
    //Act
    var expenses = MapBackend().Controllers.Single(c => c.Name == "Expenses");

    //Assert
    expenses.Endpoints.Single(e => e.ActionName == "List").RouteTemplate.Should().Be("/api/Expenses");
    expenses.Endpoints.Single(e => e.ActionName == "Totals").RouteTemplate.Should().Be("/api/expense-totals");
    expenses.Endpoints.Single(e => e.ActionName == "Patch").HttpMethod.Should().Be("PATCH");
}
```

Generated text is compared with `\n` line endings, because the generator writes `\n` on every platform. Tests that pin counts of controllers, hubs or generated files must change with the contract. WorkSite's own build-program tests, which map the real backend, are in [WorkSiteFrontendTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/WorkSiteFrontendTests.cs); [12 - Testing your web application](12-testing-your-web-application.md) has the rest.

## Calling the generated client from a page

### The one set-up call

The frontend sets the platform's clients up once, on its first render, before any request, with one call - the one generated from its backend. This is the root component from the repository's README.md:

```rust
#[component]
fn App() -> Element {
    // the one set-up call, generated from the backend
    use_hook(|| generated::configure_platform(session::update_user, session::session_ended));
    rsx! { Router::<Route> {} }
}
```

The generated `configure_platform` fills in what the backend declares - its request marker and the path of its `[WireSessionRefresh]` action - and takes what the application does when a session is renewed (`on_session_refreshed`, given the refresh action's decoded answer) or ends (`on_session_ended`). A backend where nothing needs sign-in gets `configure_platform()` with no hooks. So when the backend gains or loses sign-in, the compiler points at the one call that must change. Never call the lower-level `api::client::configure` or `signalr::configure` in a platform application. [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) places this call in the application's start-up.

### Gather the generated client under one api module

Pages should name `api::clients::list()` and `api::models::Client` rather than reaching into `crate::generated`, and the place for helpers on top of the contract should be obvious. WorkSite's [api/mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/api/mod.rs):

```rust
//! The doorway to the backend's REST contract. The endpoint functions and the contract types are
//! generated from the backend (`crate::generated`); the transport and the error type come from
//! the platform's shared crate. This module only gathers them under one name, and `ext` adds the
//! few helpers this application wants on top.

pub mod ext;

pub use crate::generated::api::{auth, clients, dashboard, meta, projects, reports, time_entries};
pub use crate::generated::models;
// (`ApiResult<T>` is not re-exported: no hand-written code names it, and an unused re-export
// warns. The generated functions return it; reach it as `codebrix_webplatform::api::ApiResult`.)
pub use codebrix_webplatform::api::ApiError;
```

Re-export only what hand-written code names: an unused re-export warns. When the backend gains a controller, run the build program's `generate` (or any build) so `src/generated/api.rs` gains the new module, then add it to this line.

### Add the application's own helpers to generated types with traits

The generated models are rewritten on every build, so you cannot add methods to them in place. Small traits in `api/ext.rs`, implemented for the generated types and imported where they are used, do the job. From WorkSite's [api/ext.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/api/ext.rs):

```rust
/// The most time entries one page of the time log asks for (the backend's limit).
pub const MAX_PAGE_SIZE: i32 = 100;

/// A user's name as one line.
pub trait FullName {
    fn full_name(&self) -> String;
}

impl FullName for UserResponse {
    fn full_name(&self) -> String {
        format!("{} {}", self.first_name, self.last_name).trim().to_string()
    }
}

/// How many pages a list of time entries has.
pub trait PageCount {
    /// At least 1, even for an empty list.
    fn page_count(&self) -> i32;
}

impl PageCount for TimeEntryPage {
    fn page_count(&self) -> i32 {
        if self.page_size <= 0 {
            1
        } else {
            ((self.total_count + self.page_size - 1) / self.page_size).max(1)
        }
    }
}

/// The body of a `PUT` that keeps everything about an item but its archived flag.
pub trait ArchiveToggle<T> {
    fn archive_toggle(item: &T, archived: bool) -> Self;
}

impl ArchiveToggle<Client> for ClientRequest {
    fn archive_toggle(client: &Client, archived: bool) -> ClientRequest {
        ClientRequest {
            name: client.name.clone(),
            contact_name: client.contact_name.clone(),
            contact_email: client.contact_email.clone(),
            notes: client.notes.clone(),
            color: client.color.clone(),
            is_archived: Some(archived),
        }
    }
}
```

`ArchiveToggle` lists every field of the request explicitly, so a new field in the contract is a compile error here rather than a silently dropped value. Keep these helpers pure: they are tested natively, with plain `cargo test`.

### Load a list with a skeleton, an error panel and a retry

A page that shows data from one GET calls the generated function from a `use_resource` and matches on what it holds: `None` while loading, `Some(Ok(..))` with the data, `Some(Err(e))` with an `ApiError`. From ApplicationSplitter's sales [overview.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/overview.rs):

```rust
#[component]
pub fn Overview() -> Element {
    let mut summary = use_resource(|| async { sales::summary().await });
```

```rust
            section { "aria-label": "This month",
                match &*summary.read() {
                    Some(Ok(s)) => rsx! {
                        div { class: "grid gap-4 sm:grid-cols-2 lg:grid-cols-4",
                            Stat { label: "Revenue this month", value: money(s.revenue_this_month as i64), value_id: "revenue", change: "+7.2% on last month", icon: IconName::TrendUp }
                            Stat { label: "Open orders", value: thousands(s.open_orders as i64), change: "5 more than last week", icon: IconName::Receipt }
                            Stat { label: "New customers", value: thousands(s.new_customers as i64), change: "+3 on last month", icon: IconName::Users }
                            Stat { label: "Quote conversion", value: format!("{}%", s.conversion_percent), change: "-2 points on last month", up: false, icon: IconName::Pie }
                        }
                    },
                    Some(Err(e)) => rsx! {
                        div { class: "rounded-2xl bg-white ring-1 ring-gray-200",
                            ErrorPanel { message: e.message(), onretry: move |_| summary.restart() }
                        }
                    },
                    None => rsx! {
                        div { class: "grid gap-4 sm:grid-cols-2 lg:grid-cols-4",
                            StatSkeleton {}
                            StatSkeleton {}
                            StatSkeleton {}
                            StatSkeleton {}
                        }
                    },
                }
            }
```

`e.message()` is always a sentence fit to show, and `summary.restart()` runs the call again. The error panel takes its retry as an `EventHandler<()>`, from the same application's [components/ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/ui.rs):

```rust
/// Shown when loading failed, with a button to try again.
#[component]
pub fn ErrorPanel(message: String, onretry: EventHandler<()>) -> Element {
    rsx! {
        div { id: "error", class: "flex flex-col items-center px-6 py-12 text-center", role: "alert",
            span { class: "flex size-11 items-center justify-center rounded-full bg-red-50 text-red-700",
                Icon { name: IconName::Alert, class: "size-6" }
            }
            h3 { class: "mt-4 text-base font-semibold text-gray-900", "This could not be loaded" }
            p { class: "mt-1 max-w-sm text-sm text-gray-600", "{message}" }
            button { r#type: "button", class: "{BTN_SECONDARY} mt-5", onclick: move |_| onretry.call(()), "Try again" }
        }
    }
}
```

Two components of one page that call the same GET each make their own request; the sample does not cache. A "Refresh" button is the same `restart()`.

### Read public settings before the user signs in

The backend can decide something the public pages show - here, whether a demo account exists and its username - and the page should still work if the call fails. The resource keeps only the success with `.ok()`. From WorkSite's [sign_in.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/sign_in.rs):

```rust
    let meta = use_resource(|| async { api::meta::get().await.ok() });
    let demo_username = match &*meta.read() {
        Some(Some(meta)) if meta.demo_account.enabled && !meta.demo_account.username.is_empty() => {
            Some(meta.demo_account.username.clone())
        }
        _ => None,
    };
```

The backend action behind `api::meta::get()` is in [05 - Endpoint kinds](05-endpoint-kinds.md#anonymous-facts-about-the-application).

### Call a state-changing action and put the answer in its place

A row of a table has a switch that calls a POST; the server answers with the changed item, and the row is updated without reloading the list. A list the page also edits is kept in a signal of its own rather than a `use_resource`. From ApplicationSplitter's admin [users.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/users.rs):

```rust
/// Where the list of accounts is.
#[derive(Clone, Debug, PartialEq)]
enum Accounts {
    Loading,
    Ready(Vec<TeamMember>),
    Failed(String),
}
```

```rust
#[component]
pub fn Users() -> Element {
    let mut accounts = use_signal(|| Accounts::Loading);
    let mut busy = use_signal(|| None::<i32>);
    let mut notice = use_signal(|| None::<(String, bool)>);
    let mut inviting = use_signal(|| false);

    let mut load = move || {
        accounts.set(Accounts::Loading);
        spawn(async move {
            accounts.set(match admin::users().await {
                Ok(list) => Accounts::Ready(list),
                Err(e) => Accounts::Failed(e.message()),
            });
        });
    };
    use_hook(load);

    // Switches one account and puts the server's answer in its place in the list.
    let toggle = move |id: i32| {
        spawn(async move {
            busy.set(Some(id));
            match admin::toggle(id).await {
                Ok(member) => {
                    let word = if member.enabled { "enabled" } else { "disabled" };
                    notice.set(Some((format!("{} is now {word}.", member.name), false)));
                    if let Accounts::Ready(list) = &mut *accounts.write() {
                        if let Some(slot) = list.iter_mut().find(|m| m.id == member.id) {
                            *slot = member;
                        }
                    }
                }
                Err(e) => notice.set(Some((e.message(), true))),
            }
            busy.set(None);
        });
    };
```

The marker header is sent by the generated client; nothing in the page handles it. The `load` closure runs once through `use_hook(load)` and again from an error panel's retry.

### What the shared client does for every call

Every generated REST function goes through `codebrix_webplatform::api::client`, so every call gets the same treatment:

- Same-origin absolute URLs, so the browser sends the HttpOnly session cookies itself.
- The `X-Requested-With` header on every request that changes state.
- On a 401 from an endpoint that needs sign-in: one refresh call, shared by every request waiting on it, and one retry. When the server refuses the refresh, or the retry is 401 again, the application's `on_session_ended` hook runs and the request fails with `ApiError::Unauthorized`. When the refresh fails (no answer, a 5xx, 408 or 429), the session is left alone and the request fails with the refresh's own error.
- Any non-success answer becomes an `ApiError`, whichever function sent it.
- JSON calls are sent with the fetch cache mode "no-store" and never stored; only the `_bytes` and `_stream` functions of a file action use "no-cache" (see [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md)).

### Renew the session before sending a long form

A generated call refreshes an expired session by itself and retries, but a form the user may take a long time over can ask first, so a signed-out user is told before the form is sent. `codebrix_webplatform::api::client::refresh_session()` is the shared, single-flight refresh the REST and SignalR clients use. This helper is a pattern, from [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md):

```rust
use codebrix_webplatform::api::client::refresh_session;
use codebrix_webplatform::api::{ApiError, RefreshOutcome};

/// Makes sure the session is fresh before a long form is sent (the generated calls refresh by
/// themselves when an answer says the session expired; this asks first, so a long-typed form is
/// never the request that finds out). `Err` holds a sentence fit to show.
pub async fn ensure_session() -> Result<(), String> {
    match refresh_session().await {
        RefreshOutcome::Refreshed => Ok(()),
        RefreshOutcome::Refused => Err("Your session has ended. Sign in again, then send the form.".to_string()),
        RefreshOutcome::Failed(error) => Err(error.message()),
    }
}
```

| `RefreshOutcome` | Meaning |
|---|---|
| `Refreshed` | A 2xx; `on_session_refreshed` was handed the answer |
| `Refused` | A 4xx other than 408 and 429, or the application has no refresh path: the session is gone |
| `Failed(error)` | Not settled - no answer, a 5xx, 408, 429: the session is left alone |

`refresh_session()` itself does not call the application's `on_session_ended` hook; only a generated call whose own refresh is refused does. So a page that asks first decides what `Refused` means. Call it from inside the running application (a Dioxus task). Without the one set-up call - in a native test, say - it answers `Refused` at once.

## The standard error body

Every error answer of a platform backend is one shape, defined once in `CodeBrix.WebPlatform.Core.Problems` and read by the frontend's shared error type. This is the class, from the AGENT-README:

```csharp
    public sealed class ApiProblem
    {
        public const string ContentType = "application/problem+json";
        public string Title  { get; set; }   // a sentence fit to show the user
        public int    Status { get; set; }   // the HTTP status code
        public string Code   { get; set; }   // stable, machine-readable
        public IDictionary<string, string[]> Errors { get; set; }
            // messages per camelCase field name; left out of the JSON when null
    }
```

On the wire, serialized with `JsonSerializerOptions.Web` (camelCase), it looks like this:

```json
{"title":"One or more fields are invalid.","status":400,
 "code":"validation_failed","errors":{"email":["Enter a valid email."]}}
```

The standard codes are constants of `ApiProblemCodes`; an application adds codes of its own beside them.

| Code | Status | Meaning |
|---|---|---|
| `validation_failed` | 400 | One or more values are invalid; `errors` names the fields |
| `missing_request_header` | 400 | A state-changing request without the request marker |
| `invalid_credentials` | 401 | A wrong username or password - a 401 with a body |
| `forbidden` | 403 | The caller is known but may not do this |
| `forbidden_origin` | 403 | A hub request not from a page of this site |
| `not_found` | 404 | No such item, or no such API route |
| `conflict` | 409 | A unique value is taken, or the item is still in use |
| `rate_limited` | 429 | Too many requests |
| `offline` | 503 | The backend is offline for maintenance while its offline file is in place |
| `server_error` | 5xx | Any 5xx that carries no code of its own |

> [!NOTE]
> A 401 that means "not signed in" or "the session has ended" has an empty body, and the frontend reads it as `ApiError::Unauthorized`. A 401 with a body - a wrong password - is read as a problem with a message to show.

### Building problems on the backend

The Backend package's `ApiProblems` (in `CodeBrix.WebPlatform.Backend.Problems`) builds the standard bodies:

| Call | Answer |
|---|---|
| `ApiProblems.Validation(errors)` / `Validation(field, message)` | 400 `validation_failed` |
| `ApiProblems.MissingRequestHeader()` | 400 `missing_request_header` |
| `ApiProblems.Forbidden(title)` | 403 `forbidden`; the default title is "You are not allowed to do that." |
| `ApiProblems.ForbiddenOrigin()` | 403 `forbidden_origin` |
| `ApiProblems.NotFound(title)` | 404 `not_found`, with a default title when none is given |
| `ApiProblems.Conflict(title, field, message)` / `Conflict(title, errors)` | 409 `conflict` |
| `ApiProblems.RateLimited()` | 429 `rate_limited` |
| `ApiProblems.ForStatus(status)` | The body the platform gives a bodiless 4xx |

Return one from a controller action with `new ApiProblemResult(problem)`, whose status is the problem's; write one from middleware or an endpoint delegate with `await ApiProblemWriter.WriteAsync(httpContext, problem)`. A rate limiter's rejection is written that way, from the AGENT-README:

```csharp
    options.OnRejected = (context, token) => new ValueTask(
        ApiProblemWriter.WriteAsync(context.HttpContext,
            ApiProblems.RateLimited()));
```

You never write the bodies ASP.NET Core produces by itself. With the two calls in place, `UsePlatformBackend` gives the standard body to every 4xx below `/api` that the framework wrote without one (`AddProblemBodiesToStatusCodes`), answers every `/api` address nothing else answers with 404 `not_found` (`AnswerUnknownApiRoutes`), turns a model-binding failure into 400 `validation_failed` with one message per camelCase field (`AnswerModelBindingFailures`; a body that is not JSON at all is named `body`), and answers a request the server refuses while it is read - a body over the size limit, for example - with the standard body below `/api`.

### Share problem results and the user's id in a base controller

Several controllers answer the same standard bodies and all need the signed-in user's id. WorkSite's small abstract base keeps each action to one line per answer. From [WorkSiteControllerBase.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/WorkSiteControllerBase.cs):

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

    /// <summary>400 <c>validation_failed</c> with the collected messages.</summary>
    /// <param name="errors">The messages.</param>
    /// <returns>The result.</returns>
    protected static ObjectResult Invalid(ValidationErrors errors)
        => ProblemResult(ApiProblems.Validation(errors.ToDictionary()));

    /// <summary>400 <c>validation_failed</c> with one message.</summary>
    /// <param name="field">The camelCase field name.</param>
    /// <param name="message">The message.</param>
    /// <returns>The result.</returns>
    protected static ObjectResult Invalid(string field, string message)
        => ProblemResult(ApiProblems.Validation(field, message));

    /// <summary>404 <c>not_found</c>.</summary>
    /// <returns>The result.</returns>
    protected static ObjectResult ItemNotFound() => ProblemResult(ApiProblems.NotFound());
}
```

The bodies themselves come from `ApiProblems`; the base only turns them into results. `CurrentUserId` throws when the request is not signed in, so it is only used in `[Authorize]` controllers and actions.

### Add an error code of your own

When the standard codes do not say what happened, a static factory returns a new `ApiProblem` with title, status and code. The code can be one Core already names or a string of the application's own. From WorkSite's [WorkSiteProblems.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Infrastructure/WorkSiteProblems.cs):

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

The sign-in action returns it through the base controller, from [AuthController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/AuthController.cs):

```csharp
        var user = await _credentials.CheckAsync(request.Identifier, request.Password, cancellationToken);
        if (user == null)
        {
            return ProblemResult(WorkSiteProblems.InvalidCredentials());
        }

        await _sessionService.StartAsync(Response, user.Id, cancellationToken);
        return Ok(UserResponses.From(user));
```

### Answer 409 conflict when a unique value is taken, the race included

A username, email or name must be unique. Check first and collect every taken field; then create inside a `try`, and turn the data library's `DuplicateValueException` - which names the field - into the same 409, so two requests racing past the check get the same answer when the database's unique index refuses the second. From WorkSite's [AuthController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/AuthController.cs):

```csharp
        var conflicts = new ValidationErrors();
        if (await _users.UsernameExistsAsync(username, cancellationToken: cancellationToken))
        {
            conflicts.Add("username", UsernameTaken);
        }

        if (await _users.EmailExistsAsync(email, cancellationToken: cancellationToken))
        {
            conflicts.Add("email", EmailTaken);
        }

        if (conflicts.HasErrors)
        {
            return RegistrationConflict(conflicts);
        }

        User user;
        try
        {
            user = await _users.CreateAsync(new NewUser
            {
                FirstName = firstName,
                LastName = lastName,
                Email = email,
                Username = username,
                PasswordHash = _hasher.HashPassword(null, request.Password),
            }, cancellationToken);
        }
        catch (DuplicateValueException e)
        {
            conflicts.Add(e.Field, e.Field == "email" ? EmailTaken : UsernameTaken);
            return RegistrationConflict(conflicts);
        }
```

```csharp
    private static ObjectResult RegistrationConflict(ValidationErrors conflicts)
    {
        var errors = conflicts.ToDictionary();
        var title = errors.Count > 1
            ? "That username and email address are already in use."
            : errors.ContainsKey("email") ? EmailTaken : UsernameTaken;
        return ProblemResult(ApiProblems.Conflict(title, errors));
    }
```

`ApiProblems.Conflict(title, errors)` takes the whole dictionary when more than one field conflicts; `Conflict(title, field, message)` is the one-field form. When a user edits their own profile, the existence check takes the id to leave out (`_users.EmailExistsAsync(email, userId, cancellationToken)`), so their unchanged email does not count as taken; the `UpdateProfile` action in the same file shows it.

### Refuse a user with a policy, and one item with Forbidden

There are two kinds of "no". The user is known but not allowed to call the action at all: `[Authorize(Policy = ...)]` on the action, and ASP.NET Core answers 403, which the platform gives the standard `forbidden` body. Or the user may call it but not on this item: the action returns `ApiProblems.Forbidden(title)` with its own sentence. This is a pattern, from [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md):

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

A policy on the action does not change the generated function - it is still "needs sign-in" - so the frontend learns of the refusal only from the answer. A visitor who is not signed in still gets the empty 401. Policies and sessions are covered in [11 - Security and sign-in](11-security-and-sign-in.md).

### ApiError on the frontend

Every generated function returns `ApiResult<T>`, which is `Result<T, ApiError>`. This is the error type, from the AGENT-README:

```rust
      pub enum ApiError {
          Problem { status: u16, title: String, code: String,
                    errors: BTreeMap<String, Vec<String>> },   // an ApiProblem
          Unauthorized,   // 401 with an empty body: the session is gone
          Network { cause: String },  // sent, no (complete) answer: server
                                      // unreachable, connection failed,
                                      // fetch refused, body unreadable
          NotSent { cause: String },  // could not be built, nothing sent
                                      // (an address that is not a URL):
                                      // a defect of the page or its set-up
          Decode,         // an answer that could not be read
      }
```

| Method | What it gives |
|---|---|
| `message()` | A sentence fit to show, always |
| `status()` | The HTTP status, when there is one |
| `code()` | The problem's code; `"network"` for `Network` and `"not_sent"` for `NotSent` |
| `is_not_found()` | Whether the answer was 404 |
| `is_offline()` | `code() == "offline"`: the site is offline for maintenance |
| `cause()` | The transport's text for `Network` and `NotSent`, for the developer's log; never fit to show |
| `field(name)` | The first message for a field |
| `form_message(known_fields)` | The title plus the messages for fields the form does not show |
| `is_range_not_supported()` / `is_range_not_satisfiable()` | For ranged file reads - see [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) |

### Treat a not-found answer to a delete as already deleted

If the item was deleted in another tab a moment ago, the user's delete here should not end in an error. Match `Err(err) if err.is_not_found()` before the general error arm. From WorkSite's [time.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/time.rs):

```rust
    let mut confirm_delete = move |entry: TimeEntry| {
        deleting.set(true);
        delete_error.set(None);
        spawn(async move {
            let result = api::time_entries::delete(&entry.id).await;
            deleting.set(false);
            match result {
                Ok(()) => {
                    toast::success("Entry deleted.");
                    dialog.set(Dialog::None);
                    entries.restart();
                }
                Err(err) if err.is_not_found() => {
                    toast::info("That entry had already been deleted.");
                    dialog.set(Dialog::None);
                    entries.restart();
                }
                Err(err) => delete_error.set(Some(err.message())),
            }
        });
    };
```

### Keep the transport's cause for the developer

A failed call should show the user a sentence and leave the developer the real reason - connection refused, a URL that could not be built - for a log, without ever showing it. This is a pattern, from [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md):

```rust
/// What a failed expense call tells the user, and what it leaves for the developer's log (the
/// transport's own text: never shown, never matched on).
pub fn describe_failure(error: &ApiError) -> (String, Option<String>) {
    match error {
        ApiError::Network { .. } | ApiError::NotSent { .. } => (error.message(), error.cause().map(str::to_string)),
        ApiError::Problem { code, .. } if code == "forbidden" => (error.message(), None),
        _ if error.is_offline() => ("WorkSite is down for maintenance. Your expense was not saved.".to_string(), None),
        _ => (error.message(), None),
    }
}
```

Match `Network` and `NotSent` with `{ .. }`: both carry a cause. The cause is the transport's wording and changes between browsers; never decide anything on its text.

## Validation end to end

The backend validates every request and is the authority; the frontend catches the same mistakes before sending, with friendly sentences, and shows whatever the server still refuses beside the right input. The thread that ties the two together is the field name: the camelCase JSON name (`contactEmail`), used as the key of `errors` in the standard body.

### Validate a request body field by field

A `ValidationErrors` collector, keyed by camelCase field name, lets the user see every problem at once. From WorkSite's [ValidationErrors.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Validation/ValidationErrors.cs):

```csharp
/// <summary>Collects messages per camelCase field name for a 400 <c>validation_failed</c> answer.</summary>
public sealed class ValidationErrors
{
    private readonly Dictionary<string, List<string>> _errors = new(StringComparer.Ordinal);

    /// <summary>Whether any message has been added.</summary>
    public bool HasErrors => _errors.Count > 0;

    /// <summary>Adds a message for a field.</summary>
    /// <param name="field">The camelCase field name.</param>
    /// <param name="message">A sentence for the user.</param>
    public void Add(string field, string message)
    {
        if (!_errors.TryGetValue(field, out var messages))
        {
            messages = [];
            _errors[field] = messages;
        }

        messages.Add(message);
    }

    /// <summary>Whether the field already has a message.</summary>
    /// <param name="field">The camelCase field name.</param>
    /// <returns>True when it has one.</returns>
    public bool Has(string field) => _errors.ContainsKey(field);

    /// <summary>The messages in the contract's shape.</summary>
    /// <returns>Messages per field.</returns>
    public IDictionary<string, string[]> ToDictionary()
        => _errors.ToDictionary(e => e.Key, e => e.Value.ToArray(), StringComparer.Ordinal);
}
```

A static `InputRules` class holds one method per kind of field. Each records a message when the value is wrong and returns the cleaned value, so the action builds its input from the return values. From [InputRules.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Validation/InputRules.cs):

```csharp
/// <summary>The contract's field rules. Each method records a message when the value is invalid.</summary>
public static partial class InputRules
{
    /// <summary>The longest email address accepted.</summary>
    public const int MaxEmailLength = 254;

    /// <summary>The longest time entry description accepted.</summary>
    public const int MaxEntryDescriptionLength = 500;

    /// <summary>The longest client or project name accepted.</summary>
    public const int MaxNameLength = 120;

    /// <summary>The longest client notes or project description accepted.</summary>
    public const int MaxNotesLength = 4000;

    /// <summary>The highest hourly rate accepted.</summary>
    public const decimal MaxHourlyRate = 10000m;

    /// <summary>A required single-line text value; returns it trimmed.</summary>
    /// <param name="errors">Where messages go.</param>
    /// <param name="field">The camelCase field name.</param>
    /// <param name="value">The value.</param>
    /// <param name="label">How the field is named in messages ("First name").</param>
    /// <param name="maxLength">The longest value accepted.</param>
    /// <returns>The trimmed value ("" when missing).</returns>
    public static string RequiredText(ValidationErrors errors, string field, string value, string label, int maxLength)
    {
        var trimmed = (value ?? string.Empty).Trim();
        if (trimmed.Length == 0)
        {
            errors.Add(field, $"{label} is required.");
        }
        else if (trimmed.Length > maxLength)
        {
            errors.Add(field, $"{label} must be at most {maxLength} characters.");
        }

        return trimmed;
    }
```

A controller reads a whole body into its input type in one private method, treating a missing body as an empty one. From [ClientsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ClientsController.cs):

```csharp
    private static (ClientInput Input, ValidationErrors Errors) Read(ClientRequest request, bool isArchived)
    {
        request ??= new ClientRequest();
        var errors = new ValidationErrors();
        var input = new ClientInput
        {
            Name = InputRules.RequiredText(errors, "name", request.Name, "Name", InputRules.MaxNameLength),
            ContactName = InputRules.OptionalText(errors, "contactName", request.ContactName, "Contact name",
                InputRules.MaxNameLength),
            ContactEmail = InputRules.Email(errors, "contactEmail", request.ContactEmail, required: false),
            Notes = InputRules.OptionalText(errors, "notes", request.Notes, "Notes", InputRules.MaxNotesLength),
            Color = InputRules.Color(errors, request.Color),
            IsArchived = isArchived,
        };
        return (input, errors);
    }
```

What to notice: the field names are the camelCase JSON names; `request ??= new ClientRequest();` makes an empty or missing body produce "is required" messages rather than a null reference; passwords are never trimmed; and the patterns the rules use are `[GeneratedRegex]` methods on the `partial` class, compiled at build time. A body that is not JSON at all never reaches the action: the Backend package answers it with 400 `validation_failed`, the body named `body`.

### Check an always-sent value with your own message

A request value can be required while a missing one still gets your own message ("Choose a project.") rather than a model-binding failure. The .NET property is a nullable value type, so the backend accepts null; `[WireRequired]` directly on it makes the generated Rust field a plain value the frontend cannot leave out. Adapted from WorkSite's `TimeEntryRequest.cs` in [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md):

```csharp
[WireRequired]
public sealed class TimeEntryRequest
{
    /// <summary>The project the hours were worked on.</summary>
    [WireRequired]
    public Guid? ProjectId { get; set; }

    /// <summary>The day the work was done, at most one day in the future.</summary>
    [WireRequired]
    public DateOnly? WorkDate { get; set; }
    // ...
}
```

The action checks `HasValue` and records its own message. From [TimeEntriesController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/TimeEntriesController.cs):

```csharp
    private ValidationErrors Validate(TimeEntryRequest request, out string description)
    {
        var errors = new ValidationErrors();
        if (!request.ProjectId.HasValue)
        {
            errors.Add("projectId", "Choose a project.");
        }

        InputRules.WorkDate(errors, request.WorkDate, DateOnly.FromDateTime(_time.GetUtcNow().UtcDateTime));
        InputRules.Hours(errors, request.Hours);
        description = InputRules.OptionalText(errors, "description", request.Description, "Description",
            InputRules.MaxEntryDescriptionLength);
        return errors;
    }
```

And the two rules it calls, from [InputRules.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Validation/InputRules.cs):

```csharp
    /// <summary>Hours worked: more than 0, at most 24, at most two decimals.</summary>
    /// <param name="errors">Where messages go.</param>
    /// <param name="value">The value.</param>
    public static void Hours(ValidationErrors errors, decimal? value)
    {
        if (!value.HasValue)
        {
            errors.Add("hours", "Enter the hours worked.");
        }
        else if (value.Value <= 0 || value.Value > 24)
        {
            errors.Add("hours", "Hours must be more than 0 and at most 24.");
        }
        else if (decimal.Round(value.Value, 2) != value.Value)
        {
            errors.Add("hours", "Hours can have at most two decimals.");
        }
    }

    /// <summary>A work date: required, and not more than one day after <paramref name="today"/>.</summary>
    /// <param name="errors">Where messages go.</param>
    /// <param name="value">The value.</param>
    /// <param name="today">The server's UTC date.</param>
    public static void WorkDate(ValidationErrors errors, DateOnly? value, DateOnly today)
    {
        if (!value.HasValue)
        {
            errors.Add("workDate", "Enter the date the work was done.");
        }
        else if (value.Value > today.AddDays(1))
        {
            errors.Add("workDate", "The date can be at most one day in the future.");
        }
    }
```

After the checks pass, the action reads `.Value` safely; the checks are what make that safe. Notice that the work-date rule uses the server's UTC date, so it cannot be fooled by the client's clock. The same file shows a rule that depends on the database: a new entry may not be attached to an archived project, while an entry already on one may still be corrected (the check runs on update only when the project changes).

### Check a form post against limits the content declares

A contact form's labels, length limits and messages can be content rather than code: an editor changes "at most 2,000 characters" in the content file and the backend enforces the new limit with no code change. This controller is a pattern, from [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md); a static `NoteCheck.Problems` in the same recipe returns the dictionary of field names to messages:

```csharp
[ApiController]
[AllowAnonymous]
[Route("api/contact")]
public sealed class ContactController : ControllerBase
{
    /// <summary>Receives a note and acknowledges it, or answers 400 validation_failed with a message per field.</summary>
    [HttpPost]
    [ProducesResponseType(typeof(ContactAcknowledgement), StatusCodes.Status200OK)]
    public IActionResult Send([FromBody] ContactNote note)
    {
        ContentForm form = ContentLibrary.Embedded.FindPage(NoteCheck.ContactSlug).Form;
        IDictionary<string, string[]> problems = NoteCheck.Problems(form, note);
        if (problems.Count > 0) return new ApiProblemResult(ApiProblems.Validation(problems));
        return Ok(new ContactAcknowledgement { Message = form.Acknowledgement });
    }
}
```

The note is acknowledged and dropped - not stored, not forwarded, not logged. It is a POST, so the request-marker check applies and the generated client sends the marker. The field names live in two places, the content's form and the note class, so keep a test that they agree.

### Mirror the rules in pure functions on the frontend

The frontend keeps the contract's limits as constants and one function per rule returning `Result<_, String>` with a sentence fit to show. From WorkSite's [util/validate.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/validate.rs):

```rust
//! Client-side checks that mirror the API contract's validation rules, so most mistakes are
//! caught before a request is sent. The server stays the authority. Pure logic.

use codebrix_webplatform::dates::Date;

use crate::util::format::round2;

pub const PASSWORD_MIN: usize = 6;
pub const PASSWORD_MAX: usize = 200;
pub const NAME_MAX: usize = 100;
pub const EMAIL_MAX: usize = 254;
pub const USERNAME_MIN: usize = 3;
pub const USERNAME_MAX: usize = 32;
pub const CLIENT_NAME_MAX: usize = 120;
pub const PROJECT_NAME_MAX: usize = 120;
/// A time entry's description.
pub const DESCRIPTION_MAX: usize = 500;
pub const CONTACT_NAME_MAX: usize = 120;
/// A client's notes and a project's description.
pub const LONG_TEXT_MAX: usize = 4000;
pub const RATE_MAX: f64 = 10_000.0;
pub const HOURS_MAX: f64 = 24.0;

fn length(value: &str) -> usize {
    value.chars().count()
}

/// A required text of 1..=`max` characters (after trimming).
pub fn required(value: &str, label: &str, max: usize) -> Result<(), String> {
    let value = value.trim();
    if value.is_empty() {
        Err(format!("Enter {label}."))
    } else if length(value) > max {
        Err(format!("Use at most {max} characters."))
    } else {
        Ok(())
    }
}

/// An optional text of at most `max` characters.
pub fn optional(value: &str, max: usize) -> Result<(), String> {
    if length(value.trim()) > max {
        Err(format!("Use at most {max} characters."))
    } else {
        Ok(())
    }
}
```

The same file parses typed input - hours as `1.5`, `1,25` or `1:30` - and is tested natively with plain `cargo test`. Keep the constants in step with the backend's contract; when they drift, the server's message is still shown.

### Show the server's errors field by field

On submit, the form runs the local checks into an array of `Option<String>`, one per field, and stops if any is set. Otherwise it spawns the create or update call; on an `ApiError` it fills the same array from `err.field(name)` for each field the form shows, and puts `err.form_message(&FIELDS)` - the title plus messages for fields the form does not show - in the alert above the form. From WorkSite's [clients.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/clients.rs):

```rust
    let submit = move |e: FormEvent| {
        e.prevent_default();
        if busy() {
            return;
        }
        let checks = [
            validate::required(&name(), "a name", validate::CLIENT_NAME_MAX).err(),
            validate::optional(&contact_name(), validate::CONTACT_NAME_MAX).err(),
            validate::optional_email(&contact_email()).err(),
            validate::optional(&notes(), validate::LONG_TEXT_MAX).err(),
            None,
        ];
        let ok = checks.iter().all(Option::is_none);
        errors.set(checks);
        form_error.set(None);
        if !ok {
            return;
        }
        let body = ClientRequest {
            name: name().trim().to_string(),
            contact_name: contact_name().trim().to_string(),
            contact_email: contact_email().trim().to_string(),
            notes: notes().trim().to_string(),
            color: color(),
            is_archived: existing.as_ref().map(|c| c.is_archived),
        };
        let id = existing.as_ref().map(|c| c.id.clone());
        busy.set(true);
        spawn(async move {
            let result = match &id {
                Some(id) => api::clients::update(id, &body).await,
                None => api::clients::create(&body).await,
            };
            busy.set(false);
            match result {
                Ok(saved) => {
                    toast::success(if id.is_some() { format!("{} saved.", saved.name) } else { format!("{} added.", saved.name) });
                    onsaved.call(saved);
                }
                Err(err) => {
                    let mut next = [None, None, None, None, None];
                    for (slot, field) in next.iter_mut().zip(FIELDS) {
                        *slot = err.field(field);
                    }
                    errors.set(next);
                    form_error.set(Some(err.form_message(&FIELDS)));
                }
            }
        });
    };
```

`FIELDS` holds the names as the server's error body writes them (`contactEmail`), not the Rust field names. The last slot - the color - has no local check and is filled only by the server. The form element sets `novalidate: true` so the browser's own validation bubbles stay out of the way; the form fields that show these messages are in [09 - Components, forms and styling](09-components-forms-and-styling.md).

## Downloads from the page

A `[WireFile]` action gives the page a generated `<name>_url` function, so no address is ever written by hand. WorkSite's report filter builds both the JSON summary's query and the CSV export's address from one set of fields. From [api/ext.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/api/ext.rs):

```rust
/// The settings of the reports page: the summary's query and the CSV export's address.
#[derive(Clone, Debug, PartialEq)]
pub struct ReportFilter {
    pub from: Date,
    pub to: Date,
    pub group_by: GroupBy,
    pub client_id: Option<String>,
    pub project_id: Option<String>,
}

impl ReportFilter {
    /// The query of `GET /api/reports/summary`.
    pub fn summary_query(&self) -> SummaryQuery {
        SummaryQuery {
            from: Some(self.from),
            to: Some(self.to),
            group_by: Some(self.group_by.key().to_string()),
            client_id: self.client_id.clone(),
            project_id: self.project_id.clone(),
        }
    }

    /// The same-origin link the browser follows to download the CSV (cookies go with it).
    pub fn export_href(&self) -> String {
        reports::export_url(&ExportQuery {
            from: Some(self.from),
            to: Some(self.to),
            client_id: self.client_id.clone(),
            project_id: self.project_id.clone(),
        })
    }
}
```

A plain link cannot renew an expired session the way the REST client does, so WorkSite's download button first makes one cheap signed-in call (`api::auth::me()`), letting the client refresh on a 401, and then hands the address to `browser::navigate`. `ApiError::Unauthorized` gets no toast, because the session-ended hook has already acted. The button, the generated documents behind other downloads (CSV, zip, PDF and Excel), and the rule that a bad request gets the error body and never a half-made file are in [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md).

## Every recipe and where it is

The blueprint files hold every recipe of this chapter in full, with the variations it leaves out.

| Topic | Blueprint file |
|---|---|
| Controllers, the request marker, `[WireIgnore]`, one API for several applications, generator tests, the api module, helpers with traits, calling patterns, the standard error body, validation, downloads from the page | [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md) |
| Every kind of action, query and route value, success answer and file answer | [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md) |
| Contract classes, enums, dates and numbers, the type map | [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md) |
| Sessions, the refresh action and authorization behind the calls | [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md) |
| Testing the contract from the build program and the frontend | [BLUEPRINTS-Testing-BuildProgramAndFrontend.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md) |
| Every blueprint file and recipe title | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Index.md) |

The authority for every name and behavior in this chapter is [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt): THE PLATFORM RULES, CORE API REFERENCE (the contract attributes and the standard error body), DECLARING A REST ACTION, BACKEND API REFERENCE (the two calls, the options and the error bodies), BACKENDMAPPER API REFERENCE and THE SHARED RUST CRATE.

## Checklist

- [ ] Every controller has `[ApiController]`, a `[Route]` and `[Authorize]` or `[AllowAnonymous]`
- [ ] Every action has one HTTP method attribute and declares its success answer, by attribute or by return type
- [ ] Every contract class carries `[WireRequired]`, and only the members that may be null carry `[WireOptional]`
- [ ] A required string is never sent as null; strings that may be "nothing" are sent as `""`
- [ ] The backend declares `[assembly: WireRequestMarker]` once, in `WireDeclarations.cs`, and nothing types the value anywhere else
- [ ] Endpoints the frontend never calls (a health probe) carry `[WireIgnore]`
- [ ] The JSON naming policy is left alone and no enum converter is registered globally
- [ ] Every error answer is an `ApiProblem`, built with `ApiProblems` or a factory of the application's own
- [ ] Validation messages are keyed by the camelCase JSON field name, and every problem is reported at once
- [ ] The frontend makes the one set-up call, `configure_platform`, on its first render
- [ ] Pages reach the generated client through one `api` module, and helpers live in traits, never in `src/generated`
- [ ] Every failed call shows `message()`; `cause()` goes only to the developer's log
- [ ] Forms check locally, then show `err.field(name)` beside each input and `err.form_message(&FIELDS)` above the form
- [ ] The generated folder and the extracted crate are never edited or committed

---

**Where to go next**

- [05 - Endpoint kinds](05-endpoint-kinds.md) - the next chapter: every kind of action, parameter, answer and model, end to end
- [06 - Live updates with SignalR](06-live-updates-with-signalr.md) - hubs, the other way data reaches the frontend
- [11 - Security and sign-in](11-security-and-sign-in.md) - sessions, the refresh action and authorization behind these calls
- [The CodeBrix.WebPlatform repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - the samples, the blueprints and AGENT-README.txt
