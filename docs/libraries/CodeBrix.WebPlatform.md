<sub>[CodeBrix](../../README.md) › [Libraries](README.md) › CodeBrix.WebPlatform</sub>

# CodeBrix.WebPlatform

**CodeBrix.WebPlatform is a platform for building web applications with a C#/.NET backend - REST
controllers and SignalR hubs on ASP.NET Core - and one or more frontend applications written in Rust and
compiled to WebAssembly, with as little JavaScript as possible.** Avoiding JavaScript in the frontend is a
goal of the framework: the only JavaScript in a platform application is the glue the Rust toolchain
generates to connect WebAssembly to the browser. Node.js is not required, not recommended and not
supported as the backend; CodeBrix.WebPlatform is explicitly designed to be a no-Node.js framework, and
nothing in it uses, needs or talks to Node.js. The frontend's client code for the backend is generated
from the backend itself on every build, the backend gets the platform's plumbing from one services call
and one pipeline call, and a small .NET build program checks the machine, writes the generated code and
the crates into the frontends and builds or serves the site with prebuilt tools that arrive in NuGet
packages.

| | |
| --- | --- |
| **Repository** | [ellisnet/CodeBrix.WebPlatform](https://github.com/ellisnet/CodeBrix.WebPlatform) |
| **Packages** | [`CodeBrix.WebPlatform.Core.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Core.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.Backend.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Backend.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever) |
| **License** | Apache License 2.0; see [License](#license) |
| **Requires** | .NET 10 or later. To build a frontend: the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for (build-essential on Linux, the Xcode Command Line Tools on macOS, the Visual Studio Build Tools' "Desktop development with C++" on Windows). The rest of the frontend toolchain - `dx`, `wasm-bindgen`, the packaged Tailwind and `wasm-opt` - arrives in NuGet packages, so nothing else is installed and Node.js never is |
| **Use it from** | CodeBrix.WebPlatform web applications |
| **Platforms** | Build machines: Linux x64 and ARM64, Windows x64, macOS on Apple Silicon and Intel (one host-tools package each). The built site is served by the ASP.NET Core backend wherever it runs |

## What it does

- Lets the backend's controllers and hubs BE the contract: attributes on controllers, hubs and contract
  classes say what may be null, which Rust type a value becomes, which action answers with a file and
  where a hub is served - nobody writes a contract document or an API client by hand.
- Reads a compiled backend without running it - every attribute-routed REST controller and every typed
  SignalR hub, with the classes and enums they use - and refuses a backend whose contract is not fully
  declared, listing every gap in one pass.
- Writes the typed Rust client code for that backend on every build: a struct per contract class, a
  function per REST endpoint, and per hub a function for each method and a handler and a latest-value
  hook for each message, plus one set-up call for the frontend generated from what the backend declares.
- Gives the backend its plumbing in one services call and one pipeline call: serving the frontend
  applications with their deep links, the standard error body, the request-marker check on
  state-changing requests, the Origin check on hub connections and the security headers - each piece on
  by default and each one can be switched off.
- Ships a shared Rust crate every platform frontend compiles in: the REST transport with session refresh
  and retry, a SignalR client for the browser (the JSON hub protocol over WebSockets, no JavaScript), the
  error type, query strings, calendar dates, browser helpers and a shared timeline through which audio and
  graphics packages keep pictures and sound together.
- Carries the platform's Rust crates inside the FrontendBuilder package, so a frontend builds offline;
  materializing a frontend writes the generated code, the shared crate, the crates and the cargo
  configuration into it, after which plain `cargo check`, `cargo test` and `cargo build` work there.
- Builds the servable site of every frontend application into the backend project's `frontend-built/`
  folder, or serves one with hot reload, with the Dioxus build tool - release builds shrunk by the
  packaged `wasm-opt`, and the built files given Brotli and gzip copies at build time.
- Serves several frontend applications from one backend - one at the site root, each other one below its
  name (`/sales`, `/admin`) - sharing the API, the session cookie, the crates and the one build, and cuts
  an application into a main file and pieces that download when a page is first opened.
- Serves file sources - a named set of files declared by one line in the backend - without a controller,
  with content types, ETags, conditional requests and range requests, fetched by the generated frontend
  code by file name.
- Lets a NuGet package bring Rust crates of its own to the frontend as a crate bundle, under one strict
  rule: one version of each crate, with the same content wherever it comes from.
- Checks the build machine and says what is missing, and how to fix it, without installing anything.
- Hands the build program the third-party notices for everything the platform compiles into a site, to
  serve with the site.

## When to use it

Reach for CodeBrix.WebPlatform when you are building a web application whose server side is C#/.NET and
whose pages should run as compiled code in the browser rather than as JavaScript. A platform application
has ONE backend and one or more frontend applications; frontend applications that need different
backends are separate platform applications. For a desktop or Android application, use
[CodeBrix.Platform](CodeBrix.Platform.md) and the [CodeBrix.Platform track](../platform/README.md)
instead.

The add-ins of the family plug into the same build:
[CodeBrix.WebPlatform.WebGpu](CodeBrix.WebPlatform.WebGpu.md) for GPU graphics, 3D scenes and animation,
[CodeBrix.WebPlatform.Audio](CodeBrix.WebPlatform.Audio.md) for sound,
[CodeBrix.WebPlatform.GameEngine](CodeBrix.WebPlatform.GameEngine.md) for games,
[CodeBrix.WebPlatform.Plotter](CodeBrix.WebPlatform.Plotter.md) for charts,
[CodeBrix.WebPlatform.PlayTest](CodeBrix.WebPlatform.PlayTest.md) for browser tests, and the two build
tools every application already gets, [CodeBrix.WebPlatform.Styling](CodeBrix.WebPlatform.Styling.md)
(the packaged Tailwind) and [CodeBrix.WebPlatform.WasmShrink](CodeBrix.WebPlatform.WasmShrink.md) (the
packaged `wasm-opt`).

What it does not do:

- It does not run, host or configure the backend. The Backend package adds the platform's plumbing to the
  pipeline; HSTS, rate limiting, authentication, authorization, CORS, the controllers and the hub mapping
  are the application's.
- It supplies no interface components (forms, dialogs, toasts, icons) and no session handling: those are
  the application's own code.
- It does not deploy: no containers, no database, no hosting. Publishing the backend is the application's
  own step, and the Backend package carries `frontend-built/` into the publish output by itself.
- It does not map minimal-API endpoints (`app.MapGet`), Razor Pages, MVC views, gRPC or anything but
  attribute-routed controllers and typed hubs, and it does not read run-time configuration: conventional
  routes, global filters, serializer options and policies are invisible to it.
- Its SignalR client speaks the JSON hub protocol over WebSockets only: no long polling, server-sent
  events or MessagePack, and no result returned when the server invokes the client and waits for one.
- It generates code in no language but Rust, and it does not check the licenses of crates an application
  adds or a crate bundle brings.

```mermaid
flowchart LR
  BP[build program] -->|reads| BE[compiled backend]
  BP -->|writes client code and crates| FE[Rust frontends]
  BP -->|builds with dx| FB[frontend-built folder]
  BE -->|serves| FB
  FE -->|REST and SignalR| BE
```

## Getting started

```bash
dotnet add package CodeBrix.WebPlatform.Backend.ApacheLicenseForever
dotnet add package CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever
dotnet add package CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever
```

The first goes into the backend and brings Core; the other two go into the build program. The last one
is the host-tools package of the machine the frontend is built on: `LinuxX64`, `LinuxArm64`,
`WindowsX64`, `MacOSArm64` or `MacOSX64`. The package IDs carry the `.ApacheLicenseForever` suffix; the
assembly names and root namespaces do not (`CodeBrix.WebPlatform.Core`, `CodeBrix.WebPlatform.Backend`,
`CodeBrix.WebPlatform.BackendMapper`, `CodeBrix.WebPlatform.FrontendBuilder`).

Declare the contract in the backend: `[WireRequired]` on the contract class, `[WireOptional]` on the
member that may be null, and on the controller the route, who may call it and the success answer.

```csharp
using CodeBrix.WebPlatform.Core.Mapping;

[WireRequired]
public sealed class Note
{
    public Guid Id { get; set; }
    public string Title { get; set; }
    [WireOptional]
    public string Body { get; set; }
}

[ApiController]
[Authorize]
[Route("api/notes")]
public sealed class NotesController : ControllerBase
{
    [HttpGet]
    [ProducesResponseType(typeof(IReadOnlyList<Note>), StatusCodes.Status200OK)]
    public async Task<IActionResult> List(CancellationToken cancellationToken) { /* ... */ }
}
```

Add the platform's plumbing to the backend with its two calls, in this order relative to the backend's
own routing:

```csharp
using CodeBrix.WebPlatform.Backend;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddSignalR();
builder.Services.AddPlatformBackend(options => options.ContentSecurityPolicy =
    "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; "
    + "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'");
var app = builder.Build();

app.UsePlatformBackend(); // the frontend applications in frontend-built/, wwwroot/, error bodies, checks, headers
app.UseRouting();         // then the backend's own routing, sign-in, controllers and hubs
app.MapControllers();
app.Run();
```

Build the frontend from the build program: check the machine, materialize, build.

```csharp
using CodeBrix.WebPlatform.FrontendBuilder;

var frontend = new PlatformFrontend(new PlatformFrontendOptions
{
    FrontendDirectory = "frontend",
    BackendProjectPath = "backend/MyApp.Api/MyApp.Api.csproj",
    Output = Console.Out,
});

var report = await frontend.CheckPrerequisitesAsync(); // what is missing, and how to fix it
if (report.IsReady)
{
    await frontend.MaterializeAsync(); // generated client code, shared crate, the platform's crates
    await frontend.BuildAsync(FrontendConfiguration.Release, "backend/MyApp.Api");
}
```

Call the backend from the Rust frontend: the one set-up call in the root component, then the generated
functions.

```rust
#[component]
fn App() -> Element {
    // the one set-up call, generated from the backend
    use_hook(|| generated::configure_platform(session::update_user, session::session_ended));
    rsx! { Router::<Route> {} }
}
```

```rust
use crate::generated::api::notes;

let all = notes::list().await?; // Vec<Note>, or an ApiError that is always fit to show
```

Notice what the frontend does not contain: no address, no request marker, no refresh path and no JSON
handling. All of it comes from the backend's declarations through the generated code.
[Your first web application](../webplatform/02-your-first-web-application.md) builds this from an empty
folder, every file in order.

<details>
<summary>The minimum project files: contract library, build program, backend and the frontend's Cargo.toml</summary>

A contract library that the backend references:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.Core.ApacheLicenseForever" />
  </ItemGroup>
</Project>
```

The build program, shown for a Linux x64 machine (reference the host-tools package of the machine it is
built on):

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <RollForward>Major</RollForward>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever" />
    <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever" />
  </ItemGroup>
</Project>
```

The backend:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.Backend.ApacheLicenseForever" />
  </ItemGroup>
</Project>
```

The frontend crate keeps a small Cargo.toml of its own:

```toml
[dependencies]
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "...", default-features = false,
           features = ["web", ...] }   # + "wasm-split" for CODE SPLITTING
# ... a registered crate bundle's crates it uses, and, with
# CrateMode.ApplicationAddsCrates, any crate of its own

[features]
devtools = ["dioxus/devtools"]      # for ServeAsync's hot reload
```

The backend's Backend and Core and the build program's FrontendBuilder and host-tools package come from
the same release. The application's repository also needs a `global.json` of its own at its root that
pins the .NET 10 SDK the projects are built with; a copy of one of the repository's samples has none,
because the samples build with the `global.json` at the repository's root.

</details>

## Key concepts

### Which project references which package

| Project | References | What it gets |
| --- | --- | --- |
| The backend (an ASP.NET Core project) | `CodeBrix.WebPlatform.Backend.ApacheLicenseForever` | The plumbing in one services call and one pipeline call; brings Core |
| Every other project that holds contract classes or hub client interfaces | `CodeBrix.WebPlatform.Core.ApacheLicenseForever` | The contract attributes, the standard error body, the frontend-application names, crate bundles and file sources; no dependency but .NET |
| The build program | `CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever` and the machine's host-tools package | The check, materialize, build and serve steps; brings BackendMapper and Core |
| The frontend applications (Rust) | none | Rust source and the platform's crates, written into them by the build |

Core is a plain .NET library with no web framework dependency. Backend is the one package with ASP.NET
Core code; it depends on Core and on [CodeBrix.TomlParse](CodeBrix.TomlParse.md), which reads the
frontend manifest. BackendMapper is a build-time library that reads the compiled backend's metadata (the
backend is never run) and writes the Rust client code; it depends on Core,
[CodeBrix.Templating](CodeBrix.Templating.md) (the template engine the Rust code is written with) and
`System.Reflection.MetadataLoadContext`. FrontendBuilder is the build-time library the build program
calls; it depends on BackendMapper and on [CodeBrix.WebPlatform.WasmShrink](CodeBrix.WebPlatform.WasmShrink.md),
among others. Neither build-time library is part of the built application. A backend may leave the
Backend package out and write that plumbing itself; it then references Core alone.

### The host-tools packages

The `dx`, `wasm-bindgen` and Tailwind programs a build runs are native programs, so they are not in
FrontendBuilder: there is one host-tools package per build machine, and the build program references the
one for the machine that builds and runs it - not the server the site is deployed to. Each copies its
programs beside the build program as `frontend-tools/<rid>/dx[.exe]` and
`frontend-tools/<rid>/wasm-bindgen[.exe]`, and depends on the matching
[CodeBrix.WebPlatform.Styling](CodeBrix.WebPlatform.Styling.md) package, which copies the standalone
Tailwind program beside them. Nothing is compiled or installed for them, and no C compiler is needed.

| Build machine | Host-tools package |
| --- | --- |
| Linux x64 | `CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever` |
| Linux ARM64 | `CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever` |
| Windows x64 | `CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever` |
| macOS, Apple Silicon | `CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever` |
| macOS, Intel | `CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever` |

Those five are the only machines a platform application can be built on. A build program that is built on
more than one kind of machine names all five, each under an MSBuild condition for its own platform, so
that it restores everywhere:

```xml
<ItemGroup Condition="$([MSBuild]::IsOSPlatform('Linux')) And
    '$([System.Runtime.InteropServices.RuntimeInformation]::ProcessArchitecture)' == 'X64'">
  <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever" />
</ItemGroup>
```

The same pattern follows for `'Linux'` / `'Arm64'`, `'Windows'` / `'X64'`, `'OSX'` / `'Arm64'` and
`'OSX'` / `'X64'`. `CheckPrerequisitesAsync` says which package the programs came from, or which one to
add.

### The platform rules

BackendMapper reads metadata, so whatever a backend configures at run time is invisible to it. A platform
backend therefore follows a short set of rules; the mapper enforces the ones it can see.

| Area | Rule |
| --- | --- |
| JSON | camelCase property names, always; an enum is its number unless the enum type carries `[JsonConverter(typeof(JsonStringEnumConverter))]`; never a global enum converter |
| Routing | Attribute routing only; every controller has `[ApiController]`; one HTTP method attribute and one route per action |
| Who may call | Every action is covered by `[Authorize]` or `[AllowAnonymous]`, every hub class carries one, every file-source line states its access; a global filter or fallback policy does not count |
| Answers | Every action declares its success answer; every error answer is an `ApiProblem` as `application/problem+json`, except a 401 meaning "not signed in", which has an empty body |
| Request marker | A state-changing request carries `X-Requested-With` with the value declared once by `[assembly: WireRequestMarker]` |
| Sign-in | A backend with anything that needs sign-in also marks the one action that renews an expired session with `[WireSessionRefresh]` |
| Hubs | Every hub derives from `Hub<TClient>` with an interface naming each message it sends, and carries `[WireHub("/path")]` |

[The backend contract and the generated client](../webplatform/04-the-backend-contract-and-the-generated-client.md)
teaches each rule with the code that satisfies it.

### The contract attributes

All live in `CodeBrix.WebPlatform.Core.Mapping`; they are read by BackendMapper and have no effect at run
time (except `WireHubAttribute.GetPath` and `WireRequestMarkerAttribute.GetValue`, which the backend calls
itself).

| Attribute | Says |
| --- | --- |
| `[WireRequired]` / `[WireOptional]` | Whether a reference-type value may be null (`T` or `Option<T>` in Rust); the nearest declaration wins - member, then method, then class |
| `[WireType("RustType")]` | The Rust type of one value, with an optional `Import` path and serde `With` module |
| `[WireFile]` / `[WireFile(CanSeek = true)]` | The action answers with a file: the generated code gets `<name>_url`, `<name>_bytes` and `<name>_stream`, and with `CanSeek` also `<name>_range` and `<name>_stream_from` |
| `[WireIgnore]` | Leave a controller or member out of the generated code |
| `[WireHub("/api/hubs/x")]` | Where a hub is served |
| `[assembly: WireRequestMarker("MyApp")]` | The value the backend demands in `X-Requested-With` |
| `[WireSessionRefresh]` | The one action that renews an expired session |
| `[assembly: WireFileSource(...)]` | A file source the backend serves |

### The standard error body

Every error answer is one shape, `ApiProblem` (in `CodeBrix.WebPlatform.Core.Problems`): a `Title` fit to
show the user, the `Status`, a stable machine-readable `Code` and, for validation, `Errors` per camelCase
field name. `ApiProblemCodes` holds the standard codes - `validation_failed`, `invalid_credentials`,
`forbidden`, `forbidden_origin`, `not_found`, `conflict`, `rate_limited`, `offline`, `server_error` and
the others - and an application adds codes of its own beside them. The frontend's shared error type,
`ApiError`, reads exactly this shape, and its `message()` is always fit to show.

### The build program's steps

The build program describes the frontend once in `PlatformFrontendOptions` and calls the steps on a
`PlatformFrontend`:

| Step | What it does |
| --- | --- |
| `CheckPrerequisitesAsync` | Checks the machine and reports each item as OK, NOTE or MISSING, with how to fix it; installs nothing |
| `MaterializeAsync` | Builds and maps the backend, writes `src/generated`, the shared crate and the platform's crates under `platform/`, the cargo configuration and, when it is missing, the Tailwind stylesheet - rewriting only what changed |
| `BuildAsync` | Builds every application (or one, by name) into the backend project's `frontend-built/` folder with `dx`, shrunk and compressed for a Release build |
| `ServeAsync` | Serves one application with hot reload (never split, never compressed) |

`FrontendBuildException` carries a message that says what failed and what to do. The lower-level APIs -
`BackendMapper.Map`, `RustClientGenerator.Generate` and `WriteTo`, `SharedRustCrate.ExtractTo` - do the
same steps by hand. [Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md)
walks through every step and the files each one writes.

### The shared Rust crate and the platform's crates

Every platform frontend compiles in one crate of shared code, `codebrix-webplatform`, whose source travels
inside the FrontendBuilder assembly; `MaterializeAsync` writes it out as build output. It holds the REST
client, the SignalR client with a fake hub for plain `cargo test`, the browser helpers
(`browser::set_title`, `browser::navigate`, the local date and clock), calendar dates and the shared
timeline. The platform's crates - every crate a platform frontend may use without adding its own, an XML
reader and a DEFLATE / zlib / gzip compressor and decompressor among them - travel as one archive with the
package, with their notices, and are written into one vendor folder so the frontend builds offline.

The default crate mode, `CrateMode.PlatformCratesOnly`, builds from the platform's crates and the
registered crate bundles only. `CrateMode.ApplicationAddsCrates` lets an application add crates of its own
beside them; a crate that would conflict with a provided one is refused with an explanation, and a
provided crate is never replaced.

### Crate bundles

A crate bundle is a set of Rust crates that a NuGet package brings to the frontend - the frontend half of
an add-in. The build program references the package and makes its one registration call BEFORE
`MaterializeAsync`; nothing registers itself. The strict rule: a crate is identified by name and version,
the same name and version must have the same content wherever it comes from, and a bundle must not bring
a crate the platform or another bundle carries in a different version. On a violation nothing is written,
and one exception lists every such crate.

### Several frontend applications and code splitting

A platform application has one backend and one or more frontend applications, each its own Dioxus crate
in its own folder. The one with no name is served at the site root; each named one below its name. Names
are lowercase letters, digits and hyphens and start with a letter; `app`, `api` and `assets` are
reserved.
Moving between applications is a full page load. Any application can also be split, with
`WasmSplit = true` and the dioxus `wasm-split` feature, into a main file and pieces that download when a
page is first opened.

```csharp
using CodeBrix.WebPlatform.FrontendBuilder.Applications;

var options = new PlatformFrontendOptions { BackendProjectPath = "backend/MyApp.Api/MyApp.Api.csproj" };
options.Applications.Add(new FrontendApplicationOptions { FrontendDirectory = "frontends/home" });              // https://host/
options.Applications.Add(new FrontendApplicationOptions { Name = "sales", FrontendDirectory = "frontends/sales", WasmSplit = true }); // /sales
options.Applications.Add(new FrontendApplicationOptions { Name = "admin", FrontendDirectory = "frontends/admin" }); // /admin
```

The backend names no application: it serves whatever the build wrote into `frontend-built/`, read from the
build's manifest at start-up. [Splitting for size and speed](../webplatform/13-splitting-for-size-and-speed.md)
covers when and how to split.

### File sources

A file source is a named set of files - an add-in's artwork, a game's sounds, a folder of the developer's
own - that a class implementing `IFileSource` lists and opens. One assembly-level line in the backend
declares it and says who may call it; the platform serves it below `/api/file-sources/<name>` with content
types, ETags, conditional and range requests, and the generated frontend code fetches its files by name
(`generated::file_sources::<source>::bytes(name)`, `url(name)`, `list()` and the streaming forms).

```csharp
[assembly: WireFileSource(typeof(MyArt), FileSourceAccess.AllowAnonymous)]
```

### Compression, the offline file and build output

A Release build writes Brotli and gzip copies beside the built files, once, at build time, and the backend
serves the copy a browser accepts (`ServePrecompressedFiles`, on by default). Compressing the backend's
own answers is off by default (`CompressResponses`). Putting `wwwroot/app-offline.html` in place takes the
site offline for maintenance - a 503 page, and the `offline` code for the API - with no restart.
Everything the build writes - `src/generated/`, `platform/codebrix-webplatform/`, `platform/vendor/`,
`.cargo/`, `target/`, `assets/generated/` and the backend's `frontend-built/` - ignores itself in git; the
application writes no ignore rules for them.

## Examples

A contract class, a controller with a JSON list, a create action and a file download, a hub with its
client interface, and the session-refresh action, from the complete examples of the repository's
AGENT-README.txt:

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using CodeBrix.WebPlatform.Core.Mapping;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.SignalR;

[WireRequired]
public sealed class Note
{
    public Guid Id { get; set; }
    public string Title { get; set; }
    [WireOptional]
    public string Body { get; set; }
    public DateOnly Day { get; set; }
}

[WireRequired]
public sealed class NoteRequest
{
    public string Title { get; set; }
    [WireOptional]
    public string Body { get; set; }
}

[ApiController]
[Authorize]
[Route("api/notes")]
public sealed class NotesController : ControllerBase
{
    [HttpGet]
    [ProducesResponseType(typeof(IReadOnlyList<Note>), StatusCodes.Status200OK)]
    public Task<IActionResult> List([FromQuery] DateOnly? day,
        CancellationToken cancellationToken) => throw new NotImplementedException();

    [HttpPost]
    [ProducesResponseType(typeof(Note), StatusCodes.Status201Created)]
    public Task<IActionResult> Create([FromBody] NoteRequest request,
        CancellationToken cancellationToken) => throw new NotImplementedException();

    [HttpGet("export.csv")]
    [WireFile]
    public IActionResult Export() => throw new NotImplementedException();
}

[WireRequired]
public interface INotesClient
{
    Task Added(Note note);
}

[WireHub("/api/hubs/notes")]
[Authorize]
public sealed class NotesHub : Hub<INotesClient>
{
}

[ApiController]
[Route("api/auth")]
public sealed class AuthController : ControllerBase
{
    [HttpPost("refresh")]
    [AllowAnonymous]
    [WireSessionRefresh]       // renews an expired session; 401 when it cannot
    [ProducesResponseType(typeof(UserResponse), StatusCodes.Status200OK)]
    public Task<IActionResult> Refresh(CancellationToken cancellationToken)
        => throw new NotImplementedException();
}

// WireDeclarations.cs (no namespace):
//     [assembly: WireRequestMarker("MyApp")]
```

The action bodies throw because only the declarations matter to the mapper; the hub has nothing to call,
only a message to send.

The backend's `Program.cs` with the two Backend calls, the application's own sign-in and the hub mapped at
the path its attribute declares:

```csharp
using CodeBrix.WebPlatform.Backend;
using CodeBrix.WebPlatform.Core.Mapping;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

public partial class Program
{
    public const string ContentSecurityPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; "
        + "style-src 'self'; img-src 'self' data:; connect-src 'self'; "
        + "base-uri 'self'; form-action 'self'; frame-ancestors 'none'";

    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        builder.Services.AddControllers();
        builder.Services.AddSignalR();
        // the application's own sign-in:
        //     builder.Services.AddAuthentication(...); AddAuthorization();
        builder.Services.AddPlatformBackend(options =>
            options.ContentSecurityPolicy = ContentSecurityPolicy);
        var app = builder.Build();

        if (!app.Environment.IsDevelopment())
        {
            app.UseHsts();
        }

        // serves the frontend applications the build wrote into
        // frontend-built/ (read from its manifest) and the files of
        // wwwroot/, the error bodies, the X-Requested-With and Origin
        // checks, the security headers
        app.UsePlatformBackend();

        app.UseRouting();
        app.UseAuthentication();
        app.UseAuthorization();
        app.MapControllers();
        app.MapHub<NotesHub>(WireHubAttribute.GetPath(typeof(NotesHub)));
        app.Run();
    }
}
```

Nothing in the backend names a frontend application, and its `wwwroot/` holds only the developer's own
files.

A complete build program that reports the machine check, materializes, builds a Release site and writes
the notices the site serves:

```csharp
using System;
using System.IO;
using System.Threading;
using System.Threading.Tasks;
using CodeBrix.WebPlatform.FrontendBuilder;
using CodeBrix.WebPlatform.FrontendBuilder.Crates;

public static class Program
{
    public static async Task<int> Main()
    {
        var frontend = new PlatformFrontend(new PlatformFrontendOptions
        {
            FrontendDirectory = "frontend",
            BackendProjectPath = "backend/MyApp.Api/MyApp.Api.csproj",
            ServeFeatures = { "devtools" },
            Output = Console.Out,
        });
        using var stop = new CancellationTokenSource();
        Console.CancelKeyPress += (_, e) =>
        {
            e.Cancel = true;
            stop.Cancel();
        };

        var report = await frontend.CheckPrerequisitesAsync(stop.Token);
        foreach (var item in report.Items)
        {
            Console.WriteLine("  " + item);       // OK / NOTE / MISSING
        }

        if (!report.IsReady)
        {
            return 1;
        }

        try
        {
            // backend -> src/generated; shared crate and the platform's
            // crates -> platform/; .cargo/config.toml (offline)
            await frontend.MaterializeAsync(stop.Token);
            // the site, shrunk, copied into the backend project's
            // frontend-built/ folder
            var built = await frontend.BuildAsync(
                FrontendConfiguration.Release,
                "backend/MyApp.Api",
                stop.Token);
            // the notices the site serves: the application's, then the
            // platform's - build output, after every build
            frontend.WriteBuiltFile("backend/MyApp.Api",
                "THIRD-PARTY-NOTICES.txt",
                File.ReadAllText("THIRD-PARTY-NOTICES.txt") + "\n\n\n"
                    + PlatformCrates.ReadNotices(),
                FrontendConfiguration.Release, stop.Token);
            Console.WriteLine($"Built {built.BuiltFileCount} files.");
            // for development instead:
            //     return await frontend.ServeAsync(stop.Token);
            return 0;
        }
        catch (FrontendBuildException e)
        {
            Console.Error.WriteLine(e.Message);   // what failed, what to do
            return 1;
        }
    }
}
```

The argument to `BuildAsync` is the backend PROJECT's folder; the library appends `frontend-built` itself.

Using the generated code in the frontend: the set-up call, a page title set the way the
Content-Security-Policy allows, REST calls, a file download and a hub feed.

```rust
// main.rs
mod generated;

use crate::generated::models::UserResponse;

#[component]
fn App() -> Element {
    // the one set-up call, generated from the backend: marker and refresh
    // path are the backend's; what happens next is the application's
    use_hook(|| generated::configure_platform(
        |user: UserResponse| { /* store the renewed user */ },
        || { /* the session is gone: show the sign-in page */ }));
    rsx! { /* the router */ }
}

// a page sets its title through the browser binding (CSP-safe)
codebrix_webplatform::browser::set_title("Notes \u{00b7} MyApp");

// a page
use crate::generated::api::notes;
use crate::generated::models::NoteRequest;

async fn add(title: &str) -> Result<(), String> {
    let request = NoteRequest { title: title.to_string(), body: None };
    notes::create(&request).await.map_err(|e| e.message())?;
    let all = notes::list(None).await.map_err(|e| e.message())?;
    let _ = all.len();
    Ok(())
}

fn download() {
    codebrix_webplatform::browser::navigate(&notes::export_url());
}

// the hub: a component that lists notes as other tabs add them
use codebrix_webplatform::signalr::use_subscription;
use crate::generated::hubs::NotesHub;

#[component]
fn NotesFeed() -> Element {
    let hub = NotesHub::use_hub();               // connects while mounted
    let titles = use_signal(Vec::<String>::new);
    // runs inside the Dioxus runtime: writing the signal is fine
    use_subscription(|| hub.on_added(move |note| {
        let mut titles = titles;
        titles.write().push(note.title);
    }));
    let latest = NotesHub::use_added();         // or just the latest one
    rsx! { for title in titles() { p { "{title}" } } "{latest:?}" }
}
```

The `[WireFile]` action became `export_url`, and the hub's `Added` message became `on_added` and
`use_added` - every name follows from the backend.

## Using it in a CodeBrix.WebPlatform application

This repository is the platform itself, and the [Build a CodeBrix.WebPlatform web application](../webplatform/README.md)
track is its guide. Each part of the packages is taught in a chapter:

| Subject | Chapter |
| --- | --- |
| What the platform is, its parts and rules | [What CodeBrix.WebPlatform is](../webplatform/01-what-is-codebrix-webplatform.md) |
| From an empty folder to a page that calls the backend | [Your first web application](../webplatform/02-your-first-web-application.md) |
| Solution layout, the build program, crates and crate bundles | [Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) |
| Contract attributes, the generated client, the error body | [The backend contract and the generated client](../webplatform/04-the-backend-contract-and-the-generated-client.md) |
| Every kind of action, parameter, answer and model | [Endpoint kinds](../webplatform/05-endpoint-kinds.md) |
| Hubs, the generated hub client, groups and streams | [Live updates with SignalR](../webplatform/06-live-updates-with-signalr.md) |
| File answers, file sources and generated documents | [Files, downloads and generated documents](../webplatform/07-files-downloads-and-generated-documents.md) |
| `main.rs`, routing, state and browser interop | [The frontend: structure, routing and state](../webplatform/08-the-frontend-structure-routing-and-state.md) |
| Components, forms and the packaged Tailwind | [Components, forms and styling](../webplatform/09-components-forms-and-styling.md) |
| PostgreSQL and Redis behind the API | [Data with PostgreSQL and Redis](../webplatform/10-data-postgresql-and-redis.md) |
| Sign-in, the request marker, Origin checks, security headers | [Security and sign-in](../webplatform/11-security-and-sign-in.md) |
| Backend, frontend and browser tests | [Testing your web application](../webplatform/12-testing-your-web-application.md) |
| Several applications and code splitting | [Splitting for size and speed](../webplatform/13-splitting-for-size-and-speed.md) |
| Release builds, shrinking, compression and Docker | [Building, shrinking and deploying](../webplatform/14-building-shrinking-and-deploying.md) |
| The add-ins for graphics, games, sound and charts | [Graphics, animation, games, sound and charts](../webplatform/15-graphics-animation-games-sound-and-charts.md) |
| The failures with a known cause | [Troubleshooting](../webplatform/16-troubleshooting.md) |

The recipes behind every chapter are the repository's blueprint files, drawn from its sample
applications; start at
[BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Index.md).

## Pitfalls

- A contract with gaps is refused, with every gap listed: put `[WireRequired]` on each contract class and
  hub client interface and `[WireOptional]` on the members that may be null; declare each action's success
  answer (`[ProducesResponseType]`, or a return type of `ActionResult<T>`); cover each action with
  `[Authorize]` or `[AllowAnonymous]` - a fallback policy in `Program.cs` does not count.
- `[WireRequired]` is a promise the backend must keep. A required string that arrives as null shows in the
  frontend as an answer the page could not read; never send null, or declare the member `[WireOptional]`.
- Changing the JSON naming policy or registering `JsonStringEnumConverter` globally makes the generated
  code silently disagree with the backend. Put the converter attribute on the enum type.
- Do not edit a generated file or the extracted crate, and do not put hand-written Rust in the generated
  folder: both are rewritten on the next build, and the writer refuses a folder holding a file without its
  marker. Change the backend, the type map or a template instead.
- Reference BackendMapper and FrontendBuilder from the build program only, never from the backend.
- "dx and wasm-bindgen were not found" means the build program has no host-tools package for the machine
  it was built on: add the package the message names and rebuild the build program. Use the same version
  for FrontendBuilder and the host-tools package.
- Do not install Tailwind, neither the npm package nor the standalone program: the platform uses only the
  packaged one and never one installed on the machine. Do not set `tailwind_input` or `tailwind_output` in
  `Dioxus.toml`; the stylesheet asset is `asset!("/assets/generated/tailwind.css")`.
- On a fresh clone, run the build program once before cargo or an editor: the frontend does not compile
  until `MaterializeAsync` has written `src/generated`, the shared crate, the vendor folder and
  `.cargo/config.toml`.
- Setting the page title with Dioxus's `document::Title` fails under the platform's Content-Security-Policy;
  use `codebrix_webplatform::browser::set_title`.
- Declare the request marker and the session-refresh action in the backend, never type them into the
  frontend, and do not call `api::client::configure` and the SignalR configuration by hand: the generated
  `configure_platform` makes the one set-up call.
- The pipeline order matters: `UseHsts`, then `UsePlatformBackend`, then your own `UseRouting`, rate
  limiter, authentication, authorization, controllers and hubs. Without your own `UseRouting` after
  `UsePlatformBackend`, a controller wins over a served file at the same address.
- The platform sends the Content-Security-Policy you give it and none by default.
- Map hubs below `/api/hubs`: only there does the Backend package check their Origin, and a session cookie
  scoped to `/api` reaches them.
- A running backend reads the build's manifest once, at start-up: restart it after a frontend build. Never
  edit, commit or delete `codebrix-frontends.toml` or anything else in `frontend-built/`.
- Name the site-root application nothing at all; `app`, `api`, `assets` and names with capitals are
  refused. Link to another application with a plain anchor, not the router's `Link`.
- Splitting needs both `WasmSplit = true` and the dioxus `wasm-split` feature, and a `SuspenseBoundary`
  around the router so a page whose piece is downloading has a loading state. `ServeAsync` never splits
  and never compresses; look at a `BuildAsync` build served by the backend.
- A package that brings a crate bundle must have its registration call made before `MaterializeAsync`, or
  cargo reports "no matching package".
- Pass `BuildAsync` the backend project's folder, never `wwwroot` or `frontend-built`.
- `decimal` maps to `f64` by default; it is not exact in the frontend unless the type map says otherwise.

## Samples and tools in the repository

| Name | What it demonstrates | Where |
| --- | --- | --- |
| WorkSite | A complete application and the test-bed the platform is proved on: a time tracker with public pages and a signed-in area, a REST backend with SignalR hubs and PostgreSQL behind it, a Dioxus frontend styled with Tailwind and its own typeface, and a build program that also handles its containers, settings file, development certificate and notices | [`samples/WorkSite`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/WorkSite) |
| ApplicationSplitter | One backend with three frontend applications - one at the site root, one below `/sales` built with code splitting, one below `/admin` as one WebAssembly file - and a build program that names them | [`samples/ApplicationSplitter`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/ApplicationSplitter) |
| SoundAndPicture | The WebGpu graphics packages and the Audio package used together on the platform's shared timeline, one page per thing the pair must show, with a self-test in the page | [`samples/SoundAndPicture`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/SoundAndPicture) |
| Library tests | Core, Backend, BackendMapper, FrontendBuilder and the host tools, xUnit v3 | [`tests`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/tests) |
| Mapper sample backends | Two small backends the tests read: one using every feature the mapper supports, one with every problem it reports - the shortest complete examples of a declared and an undeclared contract | [`tests/CodeBrix.WebPlatform.BackendMapper.Tests.SampleBackend`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/tests/CodeBrix.WebPlatform.BackendMapper.Tests.SampleBackend), [`tests/CodeBrix.WebPlatform.BackendMapper.Tests.BrokenBackend`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/tests/CodeBrix.WebPlatform.BackendMapper.Tests.BrokenBackend) |
| Backend sample backend | The shortest example of a backend that makes the two Backend calls: public and signed-in controllers, a hub, a stand-in sign-in scheme and file sources | [`tests/CodeBrix.WebPlatform.Backend.Tests.SampleBackend`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/tests/CodeBrix.WebPlatform.Backend.Tests.SampleBackend) |
| File-source add-in stand-in | A class library that references Core only, with one `IFileSource`, proving a source type may live in an assembly of its own | [`tests/CodeBrix.WebPlatform.Tests.FileSourceAddIn`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/tests/CodeBrix.WebPlatform.Tests.FileSourceAddIn) |
| The shared Rust crate | The crate's source and its Rust unit tests, including the SignalR client's tests against the fake hub | [`src/CodeBrix.WebPlatform.FrontendBuilder/Rust/codebrix-webplatform`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/src/CodeBrix.WebPlatform.FrontendBuilder/Rust/codebrix-webplatform) |
| The native build of dx and wasm-bindgen | How the programs of the host-tools packages are built, gated and adopted | [`tools/dx-native-tools`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/tools/dx-native-tools) |
| The maintainer tool | The repository's license and vendoring gate; not packable and never published | [`libs/CodeBrix.WebPlatform.LibraryChecker`](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/libs/CodeBrix.WebPlatform.LibraryChecker) |

Each sample is a consuming application with its own solution, built from its own folder and consuming the
libraries as NuGet packages; its `MAINTAINER-README.txt` says how to build, run and check it.
[Reference applications](../webplatform/17-reference-applications.md) describes all of them, and the
repository's [blueprint files](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Index.md)
turn them into recipes, each naming the sample file it came from.

## Documentation and source

| Document | Where |
| --- | --- |
| Overview (README) | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/README.md) |
| Complete API guide for every package (ships inside the packages too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt) |
| How-to recipes from the sample applications | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Index.md) |
| Topics no sample demonstrates yet | [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) |
| Non-package content in the repository | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/EXTRAS-README.txt) |
| Map of every document in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/README-INDEX.txt) |
| Tests (worked examples of every API) | [tests](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/tests) |
| Samples | [samples](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples) |

XML documentation ships alongside each assembly, so every type and member is available to IntelliSense.

## License

CodeBrix.WebPlatform is licensed under the Apache License 2.0, and every package carries it, named in its
package ID (`.ApacheLicenseForever`). For the provenance and licensing of open source code included in
this library, see
[THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/THIRD-PARTY-NOTICES.txt)
in the repository.

---

**Where to go next**

- [Build a CodeBrix.WebPlatform web application](../webplatform/README.md) - the track that teaches the platform chapter by chapter
- [Your first web application](../webplatform/02-your-first-web-application.md) - from an empty folder to a page that calls the backend
- [Library catalog](README.md) - every CodeBrix library by topic
- [ellisnet/CodeBrix.WebPlatform on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - source, tests and samples
