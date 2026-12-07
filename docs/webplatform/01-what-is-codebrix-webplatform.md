<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › What CodeBrix.WebPlatform is</sub>

# What CodeBrix.WebPlatform is

**By the end of this chapter you will know what CodeBrix.WebPlatform gives you, the three parts every application is made of, which package goes into which part, and the rules a backend follows so that its frontend can be generated from it.** It also covers what the framework deliberately leaves to the application, and the add-ins that make a frontend draw, animate, play games, make sound and chart data.

## C# on the server, Rust in the browser, and no Node.js

CodeBrix.WebPlatform is a platform for building web applications with a C#/.NET backend and one or more frontend applications written in Rust and compiled to WebAssembly, with as little JavaScript as possible. The backend is an ordinary ASP.NET Core application that serves REST controllers and SignalR hubs and renders no UI. The frontend is a Dioxus application in Rust. A small .NET build program ties the two together.

Avoiding JavaScript in the frontend is a goal of the framework. The frontend is Rust, and it reaches the browser through the Rust browser bindings; the only JavaScript in a platform application is the glue the Rust toolchain generates to connect WebAssembly to the browser. An application writes none of its own.

> [!IMPORTANT]
> Node.js is not required, not recommended and not supported as the backend. The CodeBrix.WebPlatform web application framework is explicitly designed to be a no-Node.js framework: no package uses, relies on or talks to Node.js, and the platform assumes none is installed. The backend is ASP.NET Core, the build is a .NET program, and the frontend toolchain arrives in NuGet packages.

What a developer installs to build an application is short: the .NET SDK, and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for. There is no Tailwind to install, no C compiler to install for the platform's tools, and no network access needed for the platform's crates. Everything else arrives as NuGet packages.

## The idea: the backend is the contract

Nobody writes or maintains a contract document, and nobody writes the frontend's API client by hand. The backend's controllers and hubs ARE the contract, and the frontend's client code is generated from them on every build.

That splits every application cleanly into three kinds of code:

| Whose | What | Where it comes from |
| --- | --- | --- |
| The platform's | HOW to talk to a backend: the REST transport with session refresh and retry, the SignalR client, the error type, the browser helpers | A shared Rust crate every platform frontend compiles in, written out at build time |
| Generated | The DESCRIPTION of this particular backend: a Rust struct per contract class, a function per REST endpoint, a function per hub method and a handler per hub message | Written from the compiled backend on every build |
| The application's | WHAT THE APPLICATION DOES with the answers: its pages, components, forms, dialogs, session handling, and its controllers, hubs, sign-in and data | Written by you |

The platform supplies no interface components (forms, dialogs, toasts, icons) and no session handling: those are the application's. The backend's plumbing - serving the frontend applications, the standard error answers, the cross-site checks, the security headers - is the platform's.

Declaring the contract is a matter of attributes on code the backend already has. The repository's [README](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/README.md) shows a contract class and a controller:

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

Notice what the attributes say. `[WireRequired]` on the class and `[WireOptional]` on `Body` tell the generator which members may be null, which a .NET reference type cannot say by itself; `[Authorize]` says who may call; `[ProducesResponseType]` declares the success answer. The generator reads all of it from the compiled assembly without running the backend, and [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) takes every attribute in turn.

## The three parts of an application

A platform application has ONE backend, ONE OR MORE frontend applications, and ONE build program.

```mermaid
flowchart LR
    Build["Build program (.NET)"] -->|reads the compiled backend| Backend["Backend (ASP.NET Core)"]
    Build -->|writes generated client and crates| Front["Frontend applications (Rust)"]
    Build -->|builds the site into frontend-built/| Backend
    Browser["Browser"] -->|loads the site| Backend
    Browser -->|runs| Front
    Front -->|REST and SignalR| Backend
```

### The backend

The backend is an ASP.NET Core project with REST controllers and SignalR hubs. It references the Backend package, which adds the platform's plumbing in one services call and one pipeline call: serving the frontend applications with their deep links (never for an API address), the standard error body for unknown API addresses, framework-produced errors and unreadable requests, the request-marker check on state-changing requests, the Origin check on hub connections and the security headers. Each piece is on by default and each one can be switched off.

This is the backend's `Program.cs` from the repository's README:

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

The order is the point. `UsePlatformBackend()` comes first, and everything that is the application's - its own `UseRouting()`, rate limiter, authentication, authorization, controllers and hubs - comes after it. Anything that must be on every answer, such as HSTS, goes before it. The Content-Security-Policy is the site's own; `'wasm-unsafe-eval'` is what lets the browser compile WebAssembly.

The backend serves the built frontend from its project's `frontend-built/` folder, which is build output, kept apart from the developer's own files in `wwwroot/`. Publishing the backend carries `frontend-built/` into the publish output by itself.

### The frontend applications

Each frontend application is a separate Dioxus application: its own Rust crate in its own folder, with its own `Cargo.toml`, `Cargo.lock`, `Dioxus.toml` and pages, compiled to WebAssembly. It holds application code only. It makes ONE set-up call, generated from the backend, and then calls the generated client:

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

The set-up call configures the REST and SignalR clients together from what the backend declares; the application passes only what it does when a session is renewed or ends. After that, `notes::list()` is the controller action above, typed end to end. A hub is the same: the generated hub type connects while the component is mounted, and its message handlers run inside the Dioxus runtime, so they may update any signal:

```rust
use codebrix_webplatform::signalr::use_subscription;
use crate::generated::hubs::NotesHub;

#[component]
fn NotesFeed() -> Element {
    let hub = NotesHub::use_hub(); // connected while the component is mounted
    let titles = use_signal(Vec::<String>::new);
    use_subscription(|| {
        hub.on_added(move |note| {
            let mut titles = titles;
            titles.write().push(note.title); // runs inside the Dioxus runtime
        })
    });
    rsx! { for title in titles() { p { "{title}" } } }
}
```

The SignalR client speaks the JSON hub protocol over WebSockets, with no JavaScript: one shared connection per hub with keep-alive and reconnection, sign-in that renews an expired session through the same refresh as the REST calls, and streams that cancel when dropped. It also ships a fake hub for plain `cargo test`.

### The build program

The build program is a small .NET console program that references the FrontendBuilder package and the host-tools package for the machine it runs on. It calls one library to check the machine, write the generated code and the crates into the frontends, and build or serve the site:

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

Three steps carry the whole build:

- **Check.** `CheckPrerequisitesAsync` says what the machine has and lacks, and how to fix it, without installing anything.
- **Materialize.** `MaterializeAsync` builds the backend, reads it, and writes into each frontend the generated client code, the shared Rust crate, the platform's crates and the cargo configuration - rewriting only what changed - and the Tailwind stylesheet when it is missing. After it, plain `cargo check`, `cargo test` and `cargo build` work in the frontend folder, offline, on a fresh clone too.
- **Build or serve.** `BuildAsync` builds the servable site of every frontend application into the backend project's `frontend-built/` folder with the Dioxus build tool, `dx`; release builds are shrunk by `wasm-opt` and given Brotli and gzip copies of the built files. `ServeAsync` serves one application with hot reload instead.

Every folder the build writes ignores itself in git, so an application writes no ignore rules for build output. The sample applications wrap these calls in a command line - `check`, `generate`, `build`, `run`, `serve` - and [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) shows how.

## The packages

The platform is four library packages plus five host-tools packages, one per build machine. Every package ID carries the `.ApacheLicenseForever` suffix; the assembly names and root namespaces do not.

| Package | Referenced by | What it does |
| --- | --- | --- |
| [CodeBrix.WebPlatform.Core.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Core.ApacheLicenseForever) | Every project that holds contract classes or hub client interfaces | The attributes a backend declares its contract with, the standard error body (`ApiProblem`) and its codes, the description of the frontend applications, the registry of crate bundles, and file sources. A plain .NET library with no web framework dependency |
| [CodeBrix.WebPlatform.Backend.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Backend.ApacheLicenseForever) | The backend | The ASP.NET Core plumbing in one services call and one pipeline call. Brings Core |
| [CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever) | The build program, through FrontendBuilder | Build time only: reads the compiled backend's metadata, refuses a backend whose contract is not fully declared, and writes the typed Rust client code |
| [CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever) | The build program | Build time only: checks the machine, materializes every frontend application and builds or serves it. Carries the shared Rust crate and the platform's crates. Brings BackendMapper and Core |
| `CodeBrix.WebPlatform.FrontendBuilder.<Platform>.ApacheLicenseForever` | The build program, the one for its machine | Build time only: the prebuilt `dx` and `wasm-bindgen` programs for one build machine |

The five host-tools packages are [LinuxX64](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever), [LinuxArm64](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever), [WindowsX64](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever), [MacOSArm64](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever) (Apple Silicon) and [MacOSX64](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever) (Intel). Those five are the only machines a platform application can be built on. Add the package of the machine that BUILDS and runs the build program - not of the server the site is deployed to. Each one depends on the matching `CodeBrix.WebPlatform.Styling.Tailwind4.<Platform>.MitLicenseForever` package, which puts the standalone Tailwind program beside the build program, and FrontendBuilder depends on [CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever) for `wasm-opt`. None of them is part of the built application.

Three package lines start an application, as the README gives them:

```bash
dotnet add package CodeBrix.WebPlatform.Backend.ApacheLicenseForever
dotnet add package CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever
dotnet add package CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever
```

The first goes into the backend and brings Core. The other two go into the build program; swap `LinuxX64` for your build machine. The frontend references no NuGet package at all: it gets Rust source and the platform's crates, written into its folder by the build program.

> [!NOTE]
> There are no packages named plain `CodeBrix.WebPlatform.Core`, `CodeBrix.WebPlatform.Backend`, `CodeBrix.WebPlatform.BackendMapper` or `CodeBrix.WebPlatform.FrontendBuilder`. Those are the namespaces. Use the same release for the backend's Backend and Core and the build program's FrontendBuilder and host-tools package: the backend reads the manifest the frontend build writes, and the generated code is written against Core's attributes.

## What you install, and what arrives in packages

FrontendBuilder checks all of this and says what is missing; it installs nothing.

| You install | Arrives in packages |
| --- | --- |
| The .NET SDK (the libraries target .NET 10; CodeBrix.WebPlatform requires .NET 10 or later) | `dx` and `wasm-bindgen`, prebuilt, in the host-tools package |
| Rust (rustup) with the WebAssembly target, `rustup target add wasm32-unknown-unknown` | The standalone Tailwind program, through the Styling package |
| The system linker Rust asks for when it is installed: build-essential on Linux, the Xcode Command Line Tools on macOS, the Visual Studio Build Tools' "Desktop development with C++" on Windows | `wasm-opt`, through the WasmShrink package |
| | The libgit2 library `dx` needs to start, which FrontendBuilder supplies through a package dependency |
| | The shared Rust crate and every crate a platform frontend may use, inside FrontendBuilder |

A Tailwind installed on the machine is never used, and Node.js is never involved. The minimum Rust version is published by the library as `FrontendRequirements.MinimumRustVersion`, and the check reports it.

## The platform rules

The generator reads metadata. Whatever a backend configures at run time in `Program.cs` is invisible to it, so a platform backend follows a short list of rules. The generator enforces the ones it can see, lists every gap at once with the controller, action or member it is in, and the generated client assumes the rest.

| Area | The rule |
| --- | --- |
| JSON | camelCase property names on the wire, always - do not change the serializer's naming policy. An enum is written as its number unless the enum type carries `[JsonConverter(typeof(JsonStringEnumConverter))]`; do not register an enum converter globally. `[JsonPropertyName]` and `[JsonIgnore]` are honored |
| Routing | Attribute routing only: `[Route]` on the controller and one HTTP method attribute and one route per action. Every controller has `[ApiController]` |
| Who may call | Every action is covered by `[Authorize]` or `[AllowAnonymous]`, on the action or its controller; every hub class carries one of them; every file-source line states its access. A global authorization filter or fallback policy cannot be seen and does not count |
| Answers | Every action declares its success answer. Every error answer is an `ApiProblem` written as `application/problem+json` - except a 401 that means "not signed in" or "the session has ended", which has an EMPTY body |
| State changes | A request that changes state (anything but GET or HEAD) is refused unless it carries the `X-Requested-With` header with the application's value, declared once with `[assembly: WireRequestMarker]`; the generated client sends it |
| Sign-in | A backend with anything that needs sign-in declares its request marker and marks the one action that renews an expired session with `[WireSessionRefresh]`: a POST anyone may call, that takes nothing and answers 401 with an empty body when the session cannot be renewed |
| Hubs | Every hub derives from `Hub<TClient>` with an interface that names each message it sends, and carries `[WireHub("/path")]`. Hubs live below `/api/hubs`, where the session cookie reaches them and the Origin check guards them |

The answers come from ASP.NET Core code, and the Backend package has all of it: a backend that makes its two calls gets the problem bodies for what the framework answers by itself, the model-binding answer, the unknown-API answer, the `X-Requested-With` check, the hub Origin check, the security headers and the serving of the frontend applications.

> [!TIP]
> Declare the request marker even when nothing needs sign-in. The Backend package's `X-Requested-With` check is on by default and needs a marker either way; the ApplicationSplitter sample, which has no sign-in at all, declares one for exactly this reason.

## The Rust side: the platform's crates and crate bundles

A frontend builds offline. FrontendBuilder carries the platform's crates - every crate a platform frontend may use, an XML reader and a DEFLATE, zlib and gzip compressor and decompressor among them - and writes them into the frontend with a cargo configuration that builds from them, offline. The default crate mode, `CrateMode.PlatformCratesOnly`, is the one every sample application uses.

A NuGet package can bring Rust crates of its own to the frontend as a **crate bundle**. The build program registers the bundle with one call before it materializes, and the crates are written beside the platform's crates under one strict rule: one version of each crate, with the same content wherever it comes from. This is how every frontend add-in arrives:

```csharp
using CodeBrix.WebPlatform.FrontendBuilder;
using CodeBrix.WebPlatform.WebGpu;

WebGpuCrates.Register();

var frontend = new PlatformFrontend(new PlatformFrontendOptions
{
    FrontendDirectory = "frontend",
    BackendProjectPath = "backend/MyApp.Api/MyApp.Api.csproj",
});
await frontend.MaterializeAsync();
```

That is the CodeBrix.WebPlatform.WebGpu README's registration; the frontend then names `codebrix-webgpu` in its own `Cargo.toml` and draws with it. Every add-in also hands the build program its crates' third-party notices, which the site serves beside the platform's own.

## Several frontend applications, one backend

The application that is given no name is served at the site root, which is what an application with one frontend normally has. A named application is served below its name - `sales` at `https://host/sales` - and every application shares the backend, the API, the session cookie, the generated client, the crates and the one build. Moving between applications is a full page load, so a link to another application is a plain anchor, not the router's `Link`. One application can also be cut into a main WebAssembly file and pieces that the browser downloads when a page is first opened.

```csharp
using CodeBrix.WebPlatform.FrontendBuilder.Applications;

var options = new PlatformFrontendOptions { BackendProjectPath = "backend/MyApp.Api/MyApp.Api.csproj" };
options.Applications.Add(new FrontendApplicationOptions { FrontendDirectory = "frontends/home" });              // https://host/
options.Applications.Add(new FrontendApplicationOptions { Name = "sales", FrontendDirectory = "frontends/sales", WasmSplit = true }); // /sales
options.Applications.Add(new FrontendApplicationOptions { Name = "admin", FrontendDirectory = "frontends/admin" }); // /admin
```

The names exist in one place, the build program; the backend reads them from the manifest the build writes. A developer who wants different backends makes separate platform applications. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) covers both kinds of splitting.

## What CodeBrix.WebPlatform deliberately does not do

Knowing the edges is part of knowing the framework.

- **It does not run, host or configure the backend.** The Backend package adds the platform's plumbing to the pipeline; HSTS, rate limiting, authentication, authorization, CORS, the controllers and the hub mapping are the application's.
- **It has one backend per application.** Frontend applications that need different backends are separate platform applications.
- **It does not deploy.** FrontendBuilder builds the site; there are no containers, no database and no hosting in it. Publishing the backend is the application's own step, and [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) shows the Docker deployment a sample uses.
- **It installs nothing.** Rust and its WebAssembly target are the developer's to install; the check says what is missing.
- **It maps attribute-routed controllers and typed hubs only.** Minimal-API endpoints (`app.MapGet`), Razor Pages, MVC views and gRPC are not mapped, and run-time configuration - conventional routes, global filters, serializer options and policies - is invisible to it.
- **Its SignalR client speaks the JSON hub protocol over WebSockets only.** There is no long polling, server-sent events or MessagePack, and it returns no result when the server invokes the client and waits for one.
- **It generates Rust only.** The generated client is Rust code for the Rust frontends.
- **It supplies no interface components and no session handling.** Forms, dialogs, toasts, icons and what a page does when a session ends are the application's.
- **It does not check the licenses of crates an application or a crate bundle brings.** An application's own code and crates are the application's, and a bundle's are its package's.
- **It does not use, need or talk to Node.js.**

## The add-ins at a glance

The add-ins extend the frontend. Each is a NuGet package whose crates arrive as a crate bundle; the build program registers it with one call, and the frontend names the crate in its `Cargo.toml`.

| Add-in | Registered in the build program with | Frontend crate | What it brings |
| --- | --- | --- | --- |
| [WebGpu](add-ins/WebGpu.md) | `WebGpuCrates.Register()` | `codebrix-webgpu` | WebGPU in the browser through `wgpu`: the context, the canvas host with its layers, one clock and input, text from font bytes the application supplies, and the "WebGPU is not available" path - WebGPU only, with no WebGL fallback |
| [Graphics3D](add-ins/Graphics3D.md) | `GraphicsCrates.Register()` | `codebrix-webgpu-graphics` | Sprites, lit meshes, glTF models with physically based shading, shadows, image-based light, particles, water and animation playback |
| [Animation](add-ins/Animation.md) | `AnimationCrates.Register()` | `codebrix-webgpu-animation` | Real-time 2D animation: drawing sessions, shapes, paths, text and captions, masks and effects, pictures, SVG documents and Lottie animations, painterly strokes |
| [GameEngine](add-ins/GameEngine.md) | `GameEngineCrates.Register()` | `codebrix-gameengine` | A 2D and 2.5D game engine with a fixed-step loop, input with up to four game controllers, drawing, scenes and tiles, sound and music |
| [CardsAndDice](add-ins/CardsAndDice.md) | `CardsAndDiceCrates.Register()` | `codebrix-gameengine-cardsanddice` | Cards, decks, piles and dice on an animated tabletop; the backend serves the artwork with one file-source line |
| [Audio](add-ins/Audio.md) | `AudioCrates.Register()` | `codebrix-audio` | Pre-recorded sound (MP3, WAV, FLAC, Ogg/Vorbis) through the browser's Web Audio engine, tightly in step with the graphics |
| [Plotter](add-ins/Plotter.md) | `PlotterCrates.Register()` | `codebrix-plotter` | Charts, graphs and plots drawn through WebGPU, with interaction, live data and export |
| [Styling](add-ins/Styling.md) | nothing: it arrives with the host-tools package | none | The standalone Tailwind program that compiles the frontend's stylesheet |
| [WasmShrink](add-ins/WasmShrink.md) | nothing: FrontendBuilder depends on it | none | The `wasm-opt` program that shrinks release builds |

A registration that builds on another registers that one first: `GraphicsCrates.Register()` and `AnimationCrates.Register()` register the WebGpu bundle, `CardsAndDiceCrates.Register()` registers the engine's crates, and `PlotterCrates.Register()` registers the WebGpu and Animation bundles. The graphics packages and the Audio package know nothing of each other; they meet only in the platform's shared timeline, which keeps pictures and sound together. [15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) is the chapter on choosing and combining them.

Text is always drawn in fonts the application hands over as bytes - never a system font, and no fallback font. An application may supply and use its own fonts: that is intended and supported, and the sample applications do it. The libraries themselves use only fonts that ship in a CodeBrix.* NuGet package.

## Where it sits in the CodeBrix family

The CodeBrix family has three themes, and you pick by what you are building.

| You are building | You want | Where to read |
| --- | --- | --- |
| A web application with a .NET backend and a browser frontend | CodeBrix.WebPlatform and its add-ins | This track, starting at [02 - Your first web application](02-your-first-web-application.md) |
| A cross-platform desktop application from one shared codebase | The CodeBrix.Platform framework | [Build a CodeBrix.Platform application](../platform/README.md) |
| Any .NET 10 application that needs one specific capability | A general-purpose CodeBrix library | [The standalone libraries](../libraries/README.md) |

The general-purpose libraries belong in a platform backend as much as anywhere. The sample applications use [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) for their database, [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) for PDF files the backend builds, [CodeBrix.Docker](../libraries/CodeBrix.Docker.md) for throw-away database containers in tests, and [SilverAssertions](../libraries/SilverAssertions.md) for test assertions; the blueprints add [CodeBrix.Compression](../libraries/CodeBrix.Compression.md), [FreePPlus](../libraries/FreePPlus.md), [CodeBrix.Redis](../libraries/CodeBrix.Redis.md) and [CodeBrix.TestMocks](../libraries/CodeBrix.TestMocks.md) as patterns.

## Checklist

- [ ] The backend references `CodeBrix.WebPlatform.Backend.ApacheLicenseForever` and makes its two calls, `AddPlatformBackend` and `UsePlatformBackend`, with `UsePlatformBackend()` before its own `UseRouting()`
- [ ] Projects that hold contract classes reference `CodeBrix.WebPlatform.Core.ApacheLicenseForever`
- [ ] The build program references `CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever` and the host-tools package of the machine it is built on
- [ ] The frontend references no NuGet package; its crates come from the build program
- [ ] Every controller is attribute-routed with `[ApiController]`, and every action declares who may call it and its success answer
- [ ] Every error answer is an `ApiProblem`, except the empty 401
- [ ] The backend declares its request marker with `[assembly: WireRequestMarker]`
- [ ] Every hub is a typed `Hub<TClient>` with `[WireHub]` below `/api/hubs`
- [ ] Each add-in the frontend uses is registered in the build program before `MaterializeAsync`
- [ ] Nothing in the application uses Node.js, and the application writes no JavaScript of its own

---

**Where to go next**

- [02 - Your first web application](02-your-first-web-application.md) - the next chapter: every file, verbatim, from an empty folder to a page that calls the backend
- [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) - the layout on disk and every step the build program takes
- [17 - Reference applications](17-reference-applications.md) - complete applications to read alongside the chapters
- [CodeBrix.WebPlatform on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - source, tests, samples and blueprints
