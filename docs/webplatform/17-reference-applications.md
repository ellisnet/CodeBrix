<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Reference applications</sub>

# Reference applications

**By the end of this chapter you will know which complete web application to open for the thing you are building, what each one demonstrates, how to run it, and which blueprint files are drawn from it.** Every application named here is a whole CodeBrix.WebPlatform application - a backend, a build program and one or more frontends - that consumes the libraries as published packages from nuget.org exactly as your application will, so the shape you copy is the shape that ships.

Every one of them is C#/.NET on the backend and Rust compiled to WebAssembly on the frontend, with no JavaScript of its own: the only JavaScript in each built site is the glue the Rust toolchain generates. None of them uses, needs or installs Node.js, because CodeBrix.WebPlatform is explicitly designed to be a no-Node.js framework - Node.js is not required, not recommended and not supported as the backend. Each one is built by a .NET program, and its frontend toolchain arrives in NuGet packages.

The applications live inside the repositories of the family, each in its own `samples/` folder. Each repository's blueprint files - how-to recipes drawn from its samples, each naming the file it came from - are the task-shaped way into them; the [blueprints index](../samples/blueprints.md) of this documentation lists where they live.

## Start with these two

**WorkSite** is the complete signed-in business application: a time tracker with public pages and a signed-in area, a PostgreSQL database behind its REST backend, nine SignalR hubs, lists, forms, a dashboard, a CSV export, a full backend test suite and a Docker deployment. Read it when you want to see how every part of a real application fits together, and read it beside [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) and [11 - Security and sign-in](11-security-and-sign-in.md).

**ApplicationSplitter** is the smallest whole application in the family: one backend with no database and no sign-in, and three frontend applications - one at the site root, two below their names, one of them split into pieces that load when a page is first opened. Read it when you want the minimum shape of a working application with nothing else in the way, and when you want to make a site smaller and faster.

> [!TIP]
> Every application requires what any CodeBrix.WebPlatform application requires: the .NET SDK (.NET 10 or later) and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for; for most that is the whole list. Each application folder is self-contained - its own solution, its own maintainer guide, its own notices where it carries third-party files - and it is not part of its repository's root solution, so you can build it, and copy it out, on its own.

## The applications at a glance

| Application | Repository | What it is | Address after `run` |
| --- | --- | --- | --- |
| [WorkSite](#worksite) | CodeBrix.WebPlatform | A time tracker with sign-in, PostgreSQL, hubs and a Docker deployment | printed by `run` (HTTPS, in containers) |
| [ApplicationSplitter](#applicationsplitter) | CodeBrix.WebPlatform | One backend, three frontend applications, one of them code-split | `http://localhost:5210/` |
| [SoundAndPicture](#soundandpicture) | CodeBrix.WebPlatform | The graphics add-ins and the Audio add-in on one shared timeline | `http://localhost:5240/` |
| [GraphicsDemo](#graphicsdemo) | CodeBrix.WebPlatform.WebGpu | A scene for every area of the WebGpu, Graphics and Animation packages | `http://localhost:5220/` |
| [AudioDemo](#audiodemo) | CodeBrix.WebPlatform.Audio | One page per feature group of the audio engine, with no canvas | `http://localhost:5230/` |
| [GameEngineDemo](#gameenginedemo) | CodeBrix.WebPlatform.GameEngine | One page and one small game per feature group of the engine | `http://localhost:5270/` |
| [BrixInvaders](#brixinvaders) | CodeBrix.WebPlatform.GameEngine | A complete arcade game with keyboard, gamepads, touch and streamed music | `http://localhost:5250/` |
| [CardsAndDiceDemo](#cardsanddicedemo) | CodeBrix.WebPlatform.GameEngine | A playable card and dice game on the CardsAndDice add-in | `http://localhost:5280/` |
| [GoddessTempleDiscovery](#goddesstemplediscovery) | CodeBrix.WebPlatform.GameEngine | An educational cards-and-dice board game with a PDF Field Journal | `http://localhost:5260/` |
| [PlotterDemo](#plotterdemo) | CodeBrix.WebPlatform.Plotter | A gallery of plots, backend data, live data, export and a self-test | `http://localhost:5290/` |
| [ControlGallery](#controlgallery) | CodeBrix.WebPlatform.PlayTest | Every kind of control and interaction, and the browser tests that drive them | `http://127.0.0.1:5270/` |

The Styling and WasmShrink add-ins have no sample of their own: every application above is styled by the packaged Tailwind and, in a release build, shrunk by the packaged `wasm-opt`.

## How every sample is run

Every sample is run through its own build program, from inside its own folder. The build program is a thin .NET caller of the platform's FrontendBuilder library, and every sample gives it the same command line:

| Command | What it does |
| --- | --- |
| `check` | Says what the machine has and lacks for a build - Rust and its WebAssembly target, Tailwind, `wasm-opt`, `dx` and `wasm-bindgen`, the libgit2 library `dx` needs - and installs nothing |
| `generate` | Builds the backend and materializes each frontend: the generated client code, the shared crate, the platform's crates and those of the registered add-ins, the cargo configuration and a missing Tailwind stylesheet. Afterwards plain `cargo check` works in each frontend folder, offline |
| `build [name]` | Generates, then builds every frontend application - or only the one named - into the backend project's `frontend-built/` folder, and writes the notices the site serves beside it. Release by default; `--debug` for a debug build |
| `run` | Builds, then starts the backend at the sample's address. Ctrl+C stops it |
| `serve [name]` | Generates, then runs the development server with hot reload for one application |

For ApplicationSplitter, from `samples/ApplicationSplitter`:

```bash
dotnet run --project build/ApplicationSplitter.BuildFrontend -- check
dotnet run --project build/ApplicationSplitter.BuildFrontend -- generate
dotnet run --project build/ApplicationSplitter.BuildFrontend -- build [name]
dotnet run --project build/ApplicationSplitter.BuildFrontend -- run
dotnet run --project build/ApplicationSplitter.BuildFrontend -- serve [name]
```

Every other sample is the same with its own name in the project path. Three things hold for all of them:

- **A fresh clone needs `generate` first.** The frontends do not compile, with cargo or with `dx`, until `generate` has written the generated client, the platform's crates, the cargo configuration and the stylesheet. So: clone, `generate`, `cargo check`.
- **Restart the backend after a new frontend build.** The backend reads the build's manifest once, when it starts.
- **The backend alone builds with plain dotnet.** `dotnet build <Name>.slnx` builds the .NET projects of the sample - the backend, its libraries, the build program and any test projects - without touching the frontends.

The samples build with the `global.json` at their repository's root, which pins the .NET SDK. An application started from a copy of a sample has none, so copy one beside it, or write one.

> [!NOTE]
> The graphics, game and chart samples need a browser with WebGPU, such as a current Chrome or Edge; a browser without it shows each application's "WebGPU is not available" message instead, which is the correct behavior. Chrome on a Debian-based Linux machine often hands out no WebGPU adapter with its default settings; start it with the Vulkan switch to see the pages draw:
>
> ```bash
> google-chrome --enable-features=Vulkan http://localhost:5220/
> ```

## The applications in CodeBrix.WebPlatform

The platform's own repository carries three applications, and its [blueprint files](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Index.md) are drawn from them. Each has a `MAINTAINER-README.txt` in its folder: its rules, its layout, how it is built and run, and what to check in a browser.

### WorkSite

WorkSite is a complete web application built on the platform, and the test-bed the platform is proved on: a time tracker with public pages and a signed-in area. It is the application to copy when you are building a business application with a database and accounts.

| | |
| --- | --- |
| Folder | [samples/WorkSite](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/WorkSite) |
| Uses | The Backend and FrontendBuilder packages, [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) for its data, and [CodeBrix.Docker](../libraries/CodeBrix.Docker.md), xUnit and [SilverAssertions](../libraries/SilverAssertions.md) in its tests |
| Needs, beyond the SDK and Rust | Docker with Compose, and the ASP.NET Core HTTPS development certificate trusted by your browsers |

What it demonstrates:

- **A declared contract.** Every action has its route, its access and its success answer; every class that crosses the wire lives in the `WorkSite.Core` library with `[WireRequired]` and `[WireOptional]`; the health probe is `[WireIgnore]`; the CSV export is a `[WireFile]` action; the request marker is declared once in `WireDeclarations.cs` and the session refresh on `AuthController.Refresh`.
- **Nine SignalR hubs.** World clocks pushed to everyone each second, live figures, a call with a result and errors fit to show, a running timer that ticks in every tab of its user, "your data changed" notices sent by the REST controllers, reminders shown as toasts, a cancelable stream of progress steps, groups per project, and "this session has ended" so other tabs sign out.
- **Where a class lives.** Anything that crosses the wire is in `WorkSite.Core`; anything only the server sees - the user with its password hash, sessions, all SQL - stays in `WorkSite.DataAccess` or the API project.
- **Its own typeface.** The site's text is set in a font the application carries itself, served from a fixed-name assets folder, with its license file beside it - an application supplying its own font, as any application may.
- **Tests.** Backend test projects that start a throw-away PostgreSQL container through CodeBrix.Docker and fail, rather than skip, when Docker is not available; a test clock in place of the system clock; native `cargo test` of the frontend's hub handling against the platform's fake hub.
- **Deployment.** One command from a fresh clone to a site answering over HTTPS in two containers, with a settings file of random secrets that git ignores.

From `samples/WorkSite`:

```bash
dotnet run --project build/WorkSite.BuildFrontend -- check
dotnet run --project build/WorkSite.BuildFrontend -- run
dotnet run --project build/WorkSite.BuildFrontend -- stop
```

`run` creates the settings file with random secrets if it is missing, exports the development certificate for the web container, materializes and builds the frontend, publishes the backend, builds the web image, starts the two containers, waits for the site to answer and prints its address. `stop` removes the containers and keeps the database volume. The demo account's password is in the generated settings file. The other commands are `generate`, `build`, `serve`, `env` and `cert`, and `--help` lists them.

Blueprint files drawn from it: [AppStructureAndStartup](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-AppStructureAndStartup.md), [ProjectLayoutAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md), [BackendContractAndClient](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md), [EndpointKinds-RequestsAndAnswers](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md), [EndpointKinds-ModelsAndTypeMapping](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md), [LiveUpdates-HubsAndClients](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md), [LiveUpdates-MessagesGroupsAndStreams](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md), [FilesAndFileSources](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-FilesAndFileSources.md), [BackendGeneratedDocuments](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md), [StateAndDataFlow](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StateAndDataFlow.md), [ComponentsAndForms](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ComponentsAndForms.md), [ListsFiltersAndDashboards](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ListsFiltersAndDashboards.md), [StylingAndTheming](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md), [BrowserInterop](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BrowserInterop.md), [BackendDataAndServices](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendDataAndServices.md), [PostgreSqlDataAccess](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-PostgreSqlDataAccess.md), [SecurityAndAuth](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md), [Testing-ProjectsAndAssertions](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ProjectsAndAssertions.md), [Testing-EndpointsSecurityAndHubs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md), [Testing-DatabaseContainers](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DatabaseContainers.md), [Testing-ControllersHubsAndSeams](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md), [Testing-BuildProgramAndFrontend](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md), [DeploymentAndSize](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md) and [DockerDeployment](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DockerDeployment.md).

### ApplicationSplitter

ApplicationSplitter is a deliberately small application that proves two platform features: several frontend applications in one platform application, and code splitting. One backend, one build program, one build, and three separate Dioxus applications under `frontends/` that share the backend, its API, the generated client code and the platform's crates.

| | |
| --- | --- |
| Folder | [samples/ApplicationSplitter](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/ApplicationSplitter) |
| Uses | The Backend and FrontendBuilder packages only |
| Needs, beyond the SDK and Rust | Nothing |

The three applications:

| Application | Served at | What it shows |
| --- | --- | --- |
| home | `/` - it has no name | A landing page that links to the other two; not split |
| sales | `/sales` | Built WITH code splitting - every route a piece, plus pieces split by hand - in a light theme, with a formatting self-check and the clock hub's live time |
| admin | `/admin` | Built as one WebAssembly file, in a theme that is always dark, with the one state-changing action |

What it demonstrates:

- **The names live in one place.** The backend names no frontend application; it serves what the build wrote into its `frontend-built/` folder, read from the manifest. The base path is not in `Dioxus.toml` either: the build program hands each application's name to `dx`.
- **Moving between applications is a full page load.** A link to another application is a plain anchor, never the router's `Link`.
- **What is deliberately missing.** No database, no sign-in - every controller and the hub are `[AllowAnonymous]` - and no containers. It still declares its request marker, because the Backend package's `X-Requested-With` check is on.
- **The development proxy.** Under `serve sales`, `dx` passes every request below `/api` to the backend, which lists the development server's origin for its hub check in Development only.
- **Lazy loading you can watch.** In the browser's network log, the first page of sales requests the main WebAssembly file, the shared chunks its piece uses and its own piece only; opening another page requests that page's piece; admin is one file with no pieces.

The `build` command takes an application name - `app` (the platform's name for the application at the site root), `sales` or `admin` - to build only that one. `serve` takes no name for home, or `sales` or `admin`, at `http://localhost:8080`; serving never splits. To use the proxy, start the backend in Development in a second terminal:

```bash
dotnet run --project backend/ApplicationSplitter.Api -- --environment Development --urls http://localhost:5210
```

Blueprint files drawn from it: [SplittingIntoSeveralApplications](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md), [CodeSplittingAndLazyLoading](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md), [LazyLoadingStatesAndPreloading](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md), [RoutingAndNavigation](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RoutingAndNavigation.md), [ComponentsAndForms](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ComponentsAndForms.md), [EndpointKinds-ModelsAndTypeMapping](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md), [BackendContractAndClient](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md), [LiveUpdates-HubsAndClients](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md), [StylingAndTheming](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md), [DeploymentAndSize](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md) and [Testing-BuildProgramAndFrontend](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md).

### SoundAndPicture

SoundAndPicture is the application that uses the platform's graphics packages and its sound package together. The two families know nothing of each other: they meet only in the platform's shared timeline, where the audio engine registers itself as the clock and sound provider and the canvas clock follows it. The sample proves that meeting page by page, and its self-test measures it.

| | |
| --- | --- |
| Folder | [samples/SoundAndPicture](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/SoundAndPicture) |
| Uses | The [WebGpu](add-ins/WebGpu.md) and [Graphics3D](add-ins/Graphics3D.md) add-ins and the [Audio](add-ins/Audio.md) add-in, registered together in one build program |
| Needs, beyond the SDK and Rust | A browser with WebGPU |

Its pages:

| Page | What it shows |
| --- | --- |
| `/` - One timeline | The application's one canvas clock controls the timeline: pause, resume, seek and speed move the music and the picture together, and a speed change changes the pitch |
| `/visualizer` | Music streamed from a `[WireFile(CanSeek = true)]` action, with a layer drawing its spectrum, waveform and a pulse on every beat from the frame's analysis |
| `/hits` | A ball that hits the floor every second and shapes on a beat grid, each a named point of a canvas clock with a sound cued at it |
| `/positional` | A camera the visitor moves with the keys, and a sound source circling the middle; every frame the application hands the camera and the source to the audio engine |
| `/graphics-only` | Opened directly, no audio engine is made - and nothing breaks |
| `/self-test` | Every check, measured with numbers, without a person |

Before the first click, tap or key, the pictures animate on frame time and the layout says the audio has not started; the first action starts the sound and the timeline carries on without a jump. Its sound files are its own work and its pictures are shapes drawn in code, so it carries no third-party files.

From `samples/SoundAndPicture`, `dotnet run --project build/SoundAndPicture.BuildFrontend -- run` builds the site and starts the backend at `http://localhost:5240/`. The self-test runs at `/self-test?selftest`, writes one PASS or FAIL line per check, and ends the page's title with "DONE n passed, m failed"; `/graphics-only?selftest` runs the checks without an engine.

Blueprint files drawn from it: [SoundAndPictureInStep](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SoundAndPictureInStep.md), [GpuInContentPages](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-GpuInContentPages.md), [FilesAndFileSources](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-FilesAndFileSources.md), [StateAndDataFlow](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StateAndDataFlow.md), [RoutingAndNavigation](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RoutingAndNavigation.md), [AppStructureAndStartup](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-AppStructureAndStartup.md), [ProjectLayoutAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md), [BrowserInterop](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BrowserInterop.md) and [Testing-BuildProgramAndFrontend](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md).

## The graphics application

### GraphicsDemo

GraphicsDemo uses the WebGpu, Graphics and Animation packages the way any application does: a small backend that serves the scenes' files, a build program that registers the crate bundles, and two named frontend applications. A plain page of the developer's own at the site root links to both and to the site's two notices files.

| | |
| --- | --- |
| Folder | [samples/GraphicsDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo) in [CodeBrix.WebPlatform.WebGpu](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu) |
| Uses | The [WebGpu](add-ins/WebGpu.md), [Graphics3D](add-ins/Graphics3D.md) and [Animation](add-ins/Animation.md) add-ins; [CodeBrix.Imaging](../libraries/CodeBrix.Imaging.md) on the backend to decode a picture |
| Needs, beyond the SDK and Rust | A browser with WebGPU |

The two applications:

- **graphics** - a scene for every area of the graphics crate. "Viewer" opens first: a complete scene of models with animated actors under an orbit camera, drawn with physically based shading, lit by image-based light from a procedural sky or an HDR panorama, rendered through an HDR target and tone mapped. Beside it: two independent layers on one clock, every built-in shader compiled by the browser, textured quads, the sprite batch, text from the glyph atlas, lit shapes, a skinned model, morph targets, render bundles, compute-driven particles, animated textures, GPU timers, and models drawn on a transparent canvas over the page; then a row of feature demos - lights, shadows, culling, translucency, glow and bloom, particles, picking and labels, anti-aliasing, level of detail and water - with a frame-timings panel.
- **animation** - a catalog of scenes drawn by the Animation crate on the page's clock, with keys to pause, seek and move between scenes and a debug overlay; scenes of SVG documents that animate themselves and of Lottie files; feature scenes with controls for render-time looks and wipes, fixed-width strokes, painterly stroke sets, live color pickup from a 3D scene and stroke-level transitions; and water scenes, among them ripples on a pool floor where a click drops a stone.

Every model, panorama, font, picture, caption file, SVG document and Lottie file is a resource of the backend that reaches the frontends through API calls; none ships inside a frontend. Without WebGPU, each application shows "WebGPU is not available in this browser".

From `samples/GraphicsDemo`, `dotnet run --project build/GraphicsDemo.BuildFrontend -- run` starts the backend at `http://localhost:5220/`, with graphics at `/graphics` and animation at `/animation`. `build graphics`, `build animation`, `serve graphics` and `serve animation` work on one application.

Blueprint files drawn from it - every file of the [WebGpu blueprints](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Index.md): [ApplicationAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ApplicationAndBuild.md), [GpuSetupAndSurfaces](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-GpuSetupAndSurfaces.md), [DrawingAndShaders](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-DrawingAndShaders.md), [ScenesAndModels](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ScenesAndModels.md), [LightingAndEffects](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-LightingAndEffects.md) and [ModelAndAssetDelivery](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ModelAndAssetDelivery.md) for the graphics crate, and the twelve Animation files from [Animation-SessionsLayersAndTime](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md) to [Animation-WaterRipplesAndReflections](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md).

## The sound application

### AudioDemo

AudioDemo plays sound in the browser through the audio engine and draws nothing on a GPU. It proves that a backend which knows nothing about sound serves what the engine needs - short sounds as whole files, and Ogg/Vorbis tracks from a `[WireFile(CanSeek = true)]` action returning the file from disk with an entity tag - and it exercises every feature of the engine, one page per feature group, each usable by a person.

| | |
| --- | --- |
| Folder | [samples/AudioDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/samples/AudioDemo) in [CodeBrix.WebPlatform.Audio](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio) |
| Uses | The [Audio](add-ins/Audio.md) add-in |
| Needs, beyond the SDK and Rust | A browser - it uses no canvas and draws nothing on a GPU |

Its pages cover starting the audio on the first click; effects scheduled at exact times on the timeline; the same sound as FLAC, WAV and MP3; a two-minute track streamed, paused, sought and played from a slow server; loops; groups, mutes, fades, cross-fades and pan; a sound circling the listener; the browser's filters, echo, reverb, compression and distortion; sound the page makes itself; waveform, spectrum, loudness and beats shown without a canvas; the timeline's state and rate; and a self-test page. Its sound files were made for the sample.

From `samples/AudioDemo`, `dotnet run --project build/AudioDemo.BuildFrontend -- run` starts the backend at `http://localhost:5230/`. The self-test runs at `/self-test?selftest`: it runs every feature without a person, records what the engine plays and measures it.

Blueprint files drawn from it - every file of the [Audio blueprints](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Index.md): [Audio-GettingStarted](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-GettingStarted.md), [Audio-LoadingAndPlayingSounds](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-LoadingAndPlayingSounds.md), [Audio-MixingAndEffects](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-MixingAndEffects.md), [Audio-StreamingLongTracks](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-StreamingLongTracks.md), [Audio-TimelineTimingAndSync](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TimelineTimingAndSync.md), [Audio-PositionalSoundAndAnalysis](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-PositionalSoundAndAnalysis.md), [Audio-RawSamplesAndProcessing](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-RawSamplesAndProcessing.md), [Audio-ServingAudioFiles](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-ServingAudioFiles.md), [Audio-TestingAudioInThePage](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TestingAudioInThePage.md) and [ApplicationAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-ApplicationAndBuild.md).

## The games

The four game samples live in [CodeBrix.WebPlatform.GameEngine](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine), and its [blueprint files](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-Index.md) are drawn from all of them. Each is a whole application - backend, build program, frontend and tests - with its own `README.md`, `MAINTAINER-README.txt` and `THIRD-PARTY-NOTICES.txt`. Each opens waiting for its start action: a browser lets a page start its sound, and read a game controller, only after a click, tap or key, and that one action starts both. Each needs a browser with WebGPU.

The complete games share one shape worth copying: the rules in a Rust crate with no dependencies, the rest of the game in a browser-free crate tested natively with `cargo test`, and only a thin frontend in the page.

### GameEngineDemo

GameEngineDemo shows the engine at work, one feature group per page, each page a small game of its own with a short description and live read-outs. Its backend serves the demo's pictures, sounds, music, font and maps as one file source.

| | |
| --- | --- |
| Folder | [samples/GameEngineDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GameEngineDemo) |
| Uses | The [GameEngine](add-ins/GameEngine.md) add-in |
| Address | `http://localhost:5270/` |

Its pages: the first run with a Continue splash; the fixed-step loop, pause and the hidden page; drawing - pictures, atlas regions, shapes, transforms, clips, blend modes, render targets, text and wrapped text boxes, letterboxing and hit regions; input - keys by physical position, the mouse, touch gestures, on-screen controls, gamepads and the action map; a live gamepad view with rumble; sound effects, buses and the music director; scenes with tile layers, parallax, sprites and collisions; particles, darkness and display effects; a Tiled map played as a platformer level; the pixel-frame presenter; fullscreen, pointer lock and the wake lock; saving a running game and restoring it; three small sample games; and a self-test page that runs every check of the engine in the browser.

From `samples/GameEngineDemo`:

```bash
dotnet run --project build/GameEngineDemo.BuildFrontend -- run
```

Blueprint files drawn mostly from it: [GameHostingAndLoop](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameHostingAndLoop.md), [GameGraphicsAndText](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameGraphicsAndText.md), [GameSoundAndMusic](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameSoundAndMusic.md), [InputAndControls](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-InputAndControls.md), [ApplicationAndBuild-PagesAndPanes](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-PagesAndPanes.md) and [TestingGames-InPageSelfTests](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-InPageSelfTests.md).

### BrixInvaders

BrixInvaders is an arcade game in the spirit of the classic invaders games - waves of enemy formations, bosses, power-ups, five sectors, four difficulties and a high-score table for each - and the browser edition of the desktop game of the same name in [CodeBrix.Samples](../platform/13-reference-applications.md). It is the application to read for a complete game: keyboard, gamepads with two button profiles, on-screen touch controls, music streamed while it plays, and settings and high scores kept in the browser's local storage, with nothing kept on the server.

| | |
| --- | --- |
| Folder | [samples/BrixInvaders](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/BrixInvaders) |
| Uses | The [GameEngine](add-ins/GameEngine.md) add-in |
| Address | `http://localhost:5250/` |

The backend has no controller: one file source serves every picture, font, sound and music track the game loads, and the game crate's asset manifest names every file, so a test fails when the folder and the manifest disagree. The rules crate holds the playfield, formations, enemies, bosses, scoring and the screen flow in pure Rust; the game crate puts them on the engine without a browser. The ships, sounds and planets are Kenney's, under their own license, listed in the sample's notices; the music is original to the repository.

From `samples/BrixInvaders`, `dotnet run --project build/BrixInvaders.BuildFrontend -- run`. Opening `http://localhost:5250/?selftest` runs its in-page self-test, which an autopilot plays through the player's own input path.

Blueprint files drawn mostly from it: [GameRulesCratesAndState](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameRulesCratesAndState.md), [TestingGames-RulesAndBackendTests](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-RulesAndBackendTests.md), [SavesSettingsAndAssets](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-SavesSettingsAndAssets.md), [InputAndControls](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-InputAndControls.md), [GameGraphicsAndText](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameGraphicsAndText.md) and [ApplicationAndBuild-BackendAssetsAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-BackendAssetsAndBuild.md).

### CardsAndDiceDemo

CardsAndDiceDemo - the Fortune Table - is the playable tour of the CardsAndDice package: seven tables of traditional playing cards, minimal playing cards, the tarot, composed element cards with wrapped text, dice, a gallery of every artwork the package carries, and a dealer table with three players and a free board. Cards can be dragged between areas and inspected at a larger size, and the footer turns the sound on and off, turns animation down and changes its speed.

| | |
| --- | --- |
| Folder | [samples/CardsAndDiceDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/CardsAndDiceDemo) |
| Uses | The [GameEngine](add-ins/GameEngine.md) and [CardsAndDice](add-ins/CardsAndDice.md) add-ins |
| Address | `http://localhost:5280/` |

The backend has no code of its own for the artwork. One line in its `WireDeclarations.cs` serves every card, die, symbol, sound and the catalog, and the generated client fetches them by name:

```csharp
[assembly: WireFileSource(typeof(CardsAndDiceFileSource), FileSourceAccess.AllowAnonymous)]
```

Each deck is fetched when its table is first chosen, and an action asked for before a deck is ready waits with a progress bar. From `samples/CardsAndDiceDemo`, `dotnet run --project build/CardsAndDiceDemo.BuildFrontend -- run`; `http://localhost:5280/?selftest` runs its unattended walkthrough.

Blueprint files drawn mostly from it: [CardsAndDice](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-CardsAndDice.md) and [TestingGames-InPageSelfTests](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-InPageSelfTests.md).

### GoddessTempleDiscovery

Goddess Temple Discovery! is an educational cards-and-dice board game for two to four archaeological expeditions at Warka, the ancient city of Uruk in southern Iraq, through the real pre-war campaigns of the German excavations of Eanna, the precinct of Holy Inanna. Every find opens as an EXTRA! edition of the Warka Herald, every Tablet read and every Favor of the Goddess has its page, and the whole game can be printed as a Field Journal: a PDF of every edition the game produced. It is the browser edition of the desktop game of the same name in [CodeBrix.Samples](../platform/13-reference-applications.md).

| | |
| --- | --- |
| Folder | [samples/GoddessTempleDiscovery](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GoddessTempleDiscovery) |
| Uses | The [GameEngine](add-ins/GameEngine.md) and [CardsAndDice](add-ins/CardsAndDice.md) add-ins; [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) on the backend for the Field Journal; xUnit and [SilverAssertions](../libraries/SilverAssertions.md) in its tests |
| Address | `http://localhost:5260/` |

It is the sample to read when a game's rules deserve a crate of their own and its backend must build a document. The rules live in a Rust crate with no dependency, tested on the host; the backend serves two file sources - the game's art and fonts, and the CardsAndDice artwork - and builds the Field Journal from a record the frontend sends, with its art drawn as vectors and its fonts embedded. Computer opponents of three temperaments take seats beside people, and panes over the canvas carry the newspaper, the journal, the gallery and the settings.

Its fonts show the fonts rule at work: Merriweather is the font of the [CodeBrix.Platform.Fonts.Merriweather](../libraries/CodeBrix.Platform.Fonts.Merriweather.md) package, and Noto Sans Cuneiform is the game's own font, supplied by the sample itself, as any application may - each with its license file beside it, and every cuneiform sign on the card faces drawn from that font's outlines. The game opens with a note on cultural heritage and history, which it also prints in every Field Journal and shows on its Credits pane.

From `samples/GoddessTempleDiscovery`, `dotnet run --project build/GoddessTempleDiscovery.BuildFrontend -- run`.

> [!WARNING]
> `http://localhost:5260/?selftest` plays an unattended walkthrough that EMPTIES the game's local storage first. Never open it in the browser profile you play in.

Blueprint files drawn mostly from it: [BackendGeneratedDocuments](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md), [GameRulesCratesAndState](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameRulesCratesAndState.md), [CardsAndDice](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-CardsAndDice.md), [ApplicationAndBuild-BackendAssetsAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-BackendAssetsAndBuild.md), [ApplicationAndBuild-PagesAndPanes](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-PagesAndPanes.md) and [TestingGames-RulesAndBackendTests](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-RulesAndBackendTests.md).

## The charts application

### PlotterDemo

PlotterDemo uses the Plotter package the way any application does: a backend that serves the frontend, its fonts and the data of a simulated weather station and knows nothing about plots; the station's own wire types in a library of their own; a build program that registers the Plotter crate bundle; and one frontend application.

| | |
| --- | --- |
| Folder | [samples/PlotterDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/samples/PlotterDemo) in [CodeBrix.WebPlatform.Plotter](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter) |
| Uses | The [Plotter](add-ins/Plotter.md) add-in, which brings the WebGpu and Animation crates; SignalR for a stream of live readings |
| Address | `http://localhost:5290/` |

Its pages:

| Page | What it shows |
| --- | --- |
| The gallery | One page per feature group: every series, axis and annotation type |
| Interaction | Pan, zoom, the tracker and reset, the desktop preset one click away, and the wheel left to the page |
| The station | Data from the backend in the application's own types: a request for the history and a SignalR stream of live readings, plotted in a rolling time window |
| Custom elements | A series, an axis and an annotation written in the application against the plotter's public traits only |
| Export | PNG and SVG downloads, and the SVG read back beside the live plot |
| Animation | Eased pan, zoom and reset, data transitions and entrances, and a plot on the page's own clock |
| Live | Simulated signals streamed into a rolling window, the decimator on or off, and a benchmark of frame time against point count |
| `/text` | The library's two ways of drawing text side by side, with the browser's own text in the same font beneath them |
| `/self-test` | Drives all of it in the browser and writes "DONE n passed, m failed" into the page's title |

From `samples/PlotterDemo`, `dotnet run --project build/PlotterDemo.BuildFrontend -- run`.

Blueprint files drawn from it - every file of the [Plotter blueprints](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Index.md): [Plotter-GettingStarted](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-GettingStarted.md), [ApplicationAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-ApplicationAndBuild.md), [Plotter-Axes](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Axes.md), [Plotter-LineAreaAndScatterSeries](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md), [Plotter-BarPieAndStatisticalSeries](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md), [Plotter-ColourAxesAndGridSeries](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-ColourAxesAndGridSeries.md), [Plotter-FinancialAndPolarPlots](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-FinancialAndPolarPlots.md), [Plotter-LegendsAnnotationsAndText](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md), [Plotter-ShowcasesAndPlotPages](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-ShowcasesAndPlotPages.md), [Plotter-BackendDataEndToEnd](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BackendDataEndToEnd.md), [Plotter-LiveData](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LiveData.md), [Plotter-AnimationAndInteraction](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-AnimationAndInteraction.md), [Plotter-CustomElements](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-CustomElements.md), [Plotter-Export](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Export.md) and [Plotter-TestingPlots](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-TestingPlots.md).

## The browser-testing application

### ControlGallery

ControlGallery is a normal CodeBrix.WebPlatform application - an ASP.NET Core backend under the platform's strict Content-Security-Policy, its build program and a Rust frontend that calls the backend through the generated client - with one page per group of controls and interactions, and the browser tests that drive every one of them with [CodeBrix.WebPlatform.PlayTest](playtest/README.md). Every control has a role, an accessible name and a test id, which makes it the reference for building pages a test can drive.

| | |
| --- | --- |
| Folder | [samples/ControlGallery](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery) in [CodeBrix.WebPlatform.PlayTest](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest) |
| Uses | The Backend and FrontendBuilder packages, the [WebGpu](add-ins/WebGpu.md) add-in for its canvas page, and PlayTest, xUnit and [SilverAssertions](../libraries/SilverAssertions.md) in its tests |
| Needs, beyond the SDK and Rust | Google Chrome installed; Microsoft Edge and Mozilla Firefox for the tests that run on several browsers |

Its pages cover buttons, links, text inputs, checkboxes, radio groups, select lists, sliders, date and file inputs, dialogs, menus, tabs, tables and lists; click, hover, typing and key chords, drag and drop, scrolling, the clipboard, uploads and downloads; navigation, sign-in, live updates over a SignalR hub for two users, delayed and failing responses, light and dark themes, landscape and portrait layouts, a WebGPU canvas and a page with plain browser audio. Every page with actions writes what happened into a status line and an event log of fixed height, so writing to them never moves the controls below.

The test project `tests/ControlGallery.PlayTests` references PlayTest as a package, hosts the backend inside the test process with one call, and gives each test a page in a fresh browser context. Its `PlayTestOnly` folder holds the worked examples a consumer copies from: one result row per browser across Chrome, Edge and Firefox, portrait and landscape orientations, stable screenshots measured with pixel statistics, a WebGPU canvas and sound.

The sample has its own solution and `global.json`; build and run it from its own folder, never from the repository root. Build the frontend before the tests, because the tests do not build it:

```bash
dotnet run --project build/ControlGallery.BuildFrontend -- build
dotnet test --project tests/ControlGallery.PlayTests
dotnet test --project tests/ControlGallery.PlayTests --browser firefox
```

`run` builds the site and starts the backend at `http://127.0.0.1:5270/`. The demonstration users are `alice` and `bob`, with the passwords `alice-password` and `bob-password`.

Blueprint files drawn from it - every file of the [PlayTest blueprints](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-Index.md): [PlayTest-SetupAndFixtures](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-SetupAndFixtures.md), [PlayTest-LocatorsAndActions](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-LocatorsAndActions.md), [PlayTest-FormsKeyboardAndPointer](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-FormsKeyboardAndPointer.md), [PlayTest-DialogsFilesAndPopups](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-DialogsFilesAndPopups.md), [PlayTest-NetworkAndRealTime](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-NetworkAndRealTime.md), [PlayTest-StateAndEnvironment](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-StateAndEnvironment.md), [PlayTest-CanvasAudioAndEvidence](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-CanvasAudioAndEvidence.md), [PlayTest-MakingPagesTestable](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-MakingPagesTestable.md), [ApplicationStructure](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-ApplicationStructure.md), [ControlsAndBrowserBehaviours](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-ControlsAndBrowserBehaviours.md) and [BackendAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-BackendAndBuild.md).

## Blueprint files that no sample contains

Some subjects no application in the family demonstrates, and the platform's blueprints cover them with patterns: illustrative code that keeps the platform's real types and calls and names no source file. Six of its files are patterns throughout:

| Blueprint file | What it covers |
| --- | --- |
| [Building3DApplications](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Building3DApplications.md) | The structure of a data-driven real-time 3D application on the WebGpu add-in |
| [AnimationPlayersAndFilms](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-AnimationPlayersAndFilms.md) | Long animations drawn by the Animation crate, and the player that shows them |
| [DeveloperTools](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeveloperTools.md) | Generators and tools kept beside an application, outside its solution |
| [Testing-MockingBasics](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md) | Unit tests with [CodeBrix.TestMocks](../libraries/CodeBrix.TestMocks.md) in a project that needs no Docker |
| [Testing-DocumentsCachesAndContent](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md) | Testing generated files, a Redis cache, embedded content and what a page downloads |
| [Testing-FrontendNativeAndInPage](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-FrontendNativeAndInPage.md) | Testing a frontend's Rust code natively and making its pictures repeatable |

Other files mix the two: the Redis cache in [RedisCaching](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RedisCaching.md), and the zip, PDF and Excel recipes of [BackendGeneratedDocuments](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md) beside WorkSite's CSV export, are patterns too. The chapters of this track that quote a pattern say so.

## Reading a sample

Every sample folder has a `MAINTAINER-README.txt` - the detailed guide to that application: its purpose, its own rules, its layout, how it is built and run, and what to look for in a browser - and the game samples add a `README.md` with how to play. A sample that carries third-party files has a `THIRD-PARTY-NOTICES.txt`, and every built site serves its notices at `/THIRD-PARTY-NOTICES.txt`.

Read in this order: the blueprint recipe tells you which application and which file solves your problem, the application's maintainer guide tells you how that file fits its application, and the file itself is the code. Nothing in the blueprints is invented. A block introduced by "From" is verbatim from the file it names, one introduced by "Adapted from" was trimmed or recast from it, and one introduced by "Pattern" shows a technique no application demonstrates.

A sample's own rules - only approved packages, the platform's crates only, no shell scripts - are that application's choices, not requirements the platform places on yours. What every sample does share is the platform's: no Node.js, no JavaScript of its own, styling through Tailwind classes with no inline style attributes under the site's Content-Security-Policy, and build and run steps written as .NET programs so they work the same on Windows, macOS and Linux.

## What no sample covers yet

Each repository keeps an explicit list of what its samples do not yet demonstrate, so a reader looking for one of these knows the gap is known rather than hidden in another file - and, for most items, which section of the `AGENT-README.txt` documents it:

- [CodeBrix.WebPlatform](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) - among others, a light and dark switch the visitor chooses, text and dates formatted for another culture, optimistic updates, a focus trap in a dialog, a production deployment behind a reverse proxy with a real certificate, and Redis beyond a cache and publish/subscribe
- [CodeBrix.WebPlatform.WebGpu](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-NotYetCovered.md)
- [CodeBrix.WebPlatform.Audio](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-NotYetCovered.md)
- [CodeBrix.WebPlatform.GameEngine](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-NotYetCovered.md)
- [CodeBrix.WebPlatform.Plotter](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-NotYetCovered.md)
- [CodeBrix.WebPlatform.PlayTest](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-NotYetCovered.md)

## Checklist

- [ ] The application you are copying from is the one whose problem matches yours, not the first one that opened
- [ ] You ran `check` before `build`, and installed what it said was missing
- [ ] On a fresh clone you ran `generate` before opening the frontend in an editor or running `cargo check`
- [ ] You restarted the backend after every new frontend build
- [ ] A copied application has a `global.json` of its own beside it
- [ ] You copied the sample's project structure and code, not its local rules, and your own application carries its own notices for any third-party files it adds
- [ ] You opened a game sample's `?selftest` address only in a scratch browser profile, because GoddessTempleDiscovery's walkthrough empties the game's local storage

---

**Where to go next**

- [Build a CodeBrix.WebPlatform web application](README.md) - back to the track index and its chapters
- [02 - Your first web application](02-your-first-web-application.md) - build the smallest application yourself, file by file
- [Blueprints](../samples/blueprints.md) - the task-shaped index into every recipe these applications teach
- [CodeBrix.WebPlatform on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - source, tests, samples and blueprints
