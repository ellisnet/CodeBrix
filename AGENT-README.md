<sub>[CodeBrix](README.md) › For AI agents</sub>

# CodeBrix for AI coding agents

**This page is the entry point for an AI coding agent asked to build or modify a CodeBrix application.** It gives the order to read each guide in, the rules that make CodeBrix.Platform code and CodeBrix.WebPlatform code correct, how to fetch the authoritative API reference for any library in one request, and a table of every library documented here. Read this page first, then fetch only what the task needs.

## What this repository is

This repository is documentation and nothing else. It holds no code, no project files and no packages. It exists so that a human or an agent can learn the whole CodeBrix universe from one place and then go straight to the right repository, the right package and the right API guide.

The repository has three parts, and a task usually lives in one of them.

- **CodeBrix.Platform** is a cross-platform desktop UI application framework. An application is written once against the WinUI XAML API surface and runs on six platform heads across Windows, Linux and macOS. Its curriculum is [Build a CodeBrix.Platform application](docs/platform/README.md). The same application ships to Android - Googlebooks, docked phones, tablets and phones - through the CodeBrix.Android packages; see [15 - Android and Googlebooks](docs/platform/15-android.md).
- **CodeBrix.WebPlatform** is a web application framework: C#/.NET on the backend and Rust compiled to WebAssembly on the frontend, with as little JavaScript as possible. An application is an ASP.NET Core backend of REST controllers and SignalR hubs, one or more Dioxus frontends that call it through client code generated from the compiled backend on every build, and a small .NET build program. Node.js is not required, not recommended and not supported as the backend - the framework is explicitly designed to be a no-Node.js framework. Its curriculum is [Build a CodeBrix.WebPlatform web application](docs/webplatform/README.md).
- **The standalone libraries** are ordinary .NET libraries - PDF, spreadsheets, audio, video, imaging, SVG, cryptography, SQLite, Redis, SSH, Docker, parsing, charts, testing and more. They are usable from a CodeBrix.Platform application, a CodeBrix.WebPlatform backend, a console application, a service or a native WinUI, WPF or .NET MAUI application. Their catalog is [Libraries](docs/libraries/README.md).

Everything requires .NET 10 or later.

## Reading order for building a CodeBrix.Platform application

Read in this order the first time. Each page is self-contained afterwards.

| Read | Page | What you get from it |
| --- | --- | --- |
| 1 | [01 - What CodeBrix.Platform is](docs/platform/01-what-is-codebrix-platform.md) | The API surface, the two packages an application starts with, and what is out of scope |
| 2 | [02 - Runs on every laptop](docs/platform/02-runs-on-every-laptop.md) | Each head's package, bootstrap call, operating-system requirements, render paths and limits |
| 3 | [03 - Your first application](docs/platform/03-your-first-application.md) | Every file of a working application, verbatim - copy these rather than inventing project files |
| 4 | [04 - Project architecture](docs/platform/04-project-architecture.md) | Which package goes where, project and head naming, and libraries under `src/libs` |
| 5 | [05 - MVVM the right way](docs/platform/05-mvvm-the-right-way.md) | View models, commands, the design-mode guard, and marshalling background work back to the UI thread |
| 6 | [06 - Views and styling](docs/platform/06-views-and-styling.md) | XAML pages, converters, theming, fonts and controls you write yourself |
| 7 | [07 - Platform services](docs/platform/07-platform-services.md) | Windowing, dispatching, pickers, the clipboard and dialogs, and the bridges a view model reaches them through |
| 8 | [08 - Add-ins](docs/platform/08-add-ins.md) | Every add-in package and the heads each one is live on - then read only the add-in page the task needs |

If the task is narrow and the solution already exists, the three chapters that decide whether the result is correct are [03 - Your first application](docs/platform/03-your-first-application.md), [04 - Project architecture](docs/platform/04-project-architecture.md) and [05 - MVVM the right way](docs/platform/05-mvvm-the-right-way.md).

Then, by task: [09 - Graphics, media and vision](docs/platform/09-graphics-media-and-vision.md), [10 - Testing your application](docs/platform/10-testing-your-application.md) and, for UI tests, [PlayTest](docs/platform/playtest/README.md), [11 - Packaging and shipping](docs/platform/11-packaging-and-shipping.md), [13 - Reference applications](docs/platform/13-reference-applications.md), [14 - Sharing code with native frameworks](docs/platform/14-sharing-code-with-native-frameworks.md), [15 - Android and Googlebooks](docs/platform/15-android.md).

Two pages are worth loading before debugging anything. [12 - Troubleshooting](docs/platform/12-troubleshooting.md) lists the failures that have a known cause - blank windows, missing pickers, duplicate types, missing engines. [Blueprints](docs/samples/blueprints.md) maps a task ("show a file dialog from a view model", "run a long job with progress and cancel") onto a recipe mined from a working application, with the file it came from.

## Reading order for building a CodeBrix.WebPlatform web application

CodeBrix.WebPlatform is C#/.NET on the backend and Rust compiled to WebAssembly on the frontend, with as little JavaScript as possible; avoiding JavaScript in the frontend is a goal of the framework. Node.js is not required, not recommended and not supported as the backend: the framework is explicitly designed to be a no-Node.js framework. To build, the machine needs the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for; `dx`, `wasm-bindgen`, the packaged Tailwind and `wasm-opt` arrive in NuGet packages, so nothing else is installed.

Read in this order the first time. Each page is self-contained afterwards.

| Read | Page | What you get from it |
| --- | --- | --- |
| 1 | [01 - What CodeBrix.WebPlatform is](docs/webplatform/01-what-is-codebrix-webplatform.md) | The three parts of an application, the packages and where each goes, the platform rules, and what the framework deliberately does not do |
| 2 | [02 - Your first web application](docs/webplatform/02-your-first-web-application.md) | Every file of a working application, verbatim and in order - copy these rather than inventing project files, `Cargo.toml` or `index.html` |
| 3 | [03 - Project architecture and the build program](docs/webplatform/03-project-architecture-and-the-build-program.md) | The layout on disk, the build program's steps, the platform's crates and crate bundles, and what is build output |
| 4 | [04 - The backend contract and the generated client](docs/webplatform/04-the-backend-contract-and-the-generated-client.md) | The contract attributes, the generated Rust client and how to call it, the standard error body and validation |
| 5 | [08 - The frontend: structure, routing and state](docs/webplatform/08-the-frontend-structure-routing-and-state.md) | `main.rs` and the one set-up call, layouts, routes, signals, context, loading data and browser interop |

If the task is narrow and the application already exists, the chapters that decide whether the result is correct are [02 - Your first web application](docs/webplatform/02-your-first-web-application.md), [04 - The backend contract and the generated client](docs/webplatform/04-the-backend-contract-and-the-generated-client.md) and [08 - The frontend: structure, routing and state](docs/webplatform/08-the-frontend-structure-routing-and-state.md).

Then, by task:

| Task | Page |
| --- | --- |
| Any kind of REST action, parameter, answer or model | [05 - Endpoint kinds](docs/webplatform/05-endpoint-kinds.md) |
| Live updates, groups, streams and per-user pushes | [06 - Live updates with SignalR](docs/webplatform/06-live-updates-with-signalr.md) |
| Assets, file answers, downloads, and CSV, zip, PDF and Excel files built on the backend | [07 - Files, downloads and generated documents](docs/webplatform/07-files-downloads-and-generated-documents.md) |
| Components, forms, modals, lists, accessibility, Tailwind and fonts | [09 - Components, forms and styling](docs/webplatform/09-components-forms-and-styling.md) |
| PostgreSQL and Redis behind the API | [10 - Data with PostgreSQL and Redis](docs/webplatform/10-data-postgresql-and-redis.md) |
| Sign-in, sessions, authorization and the Content-Security-Policy | [11 - Security and sign-in](docs/webplatform/11-security-and-sign-in.md) |
| Backend tests, database containers, native Rust tests and in-page self-tests | [12 - Testing your web application](docs/webplatform/12-testing-your-web-application.md) |
| Several frontend applications, code splitting and lazy loading | [13 - Splitting for size and speed](docs/webplatform/13-splitting-for-size-and-speed.md) |
| Release builds, shrinking, size budgets and Docker deployment | [14 - Building, shrinking and deploying](docs/webplatform/14-building-shrinking-and-deploying.md) |
| Choosing and combining the graphics, animation, game, sound and chart add-ins | [15 - Graphics, animation, games, sound and charts](docs/webplatform/15-graphics-animation-games-sound-and-charts.md) |
| One add-in in depth | [WebGpu](docs/webplatform/add-ins/WebGpu.md), [Graphics3D](docs/webplatform/add-ins/Graphics3D.md), [Animation](docs/webplatform/add-ins/Animation.md), [GameEngine](docs/webplatform/add-ins/GameEngine.md), [CardsAndDice](docs/webplatform/add-ins/CardsAndDice.md), [Audio](docs/webplatform/add-ins/Audio.md), [Plotter](docs/webplatform/add-ins/Plotter.md), [Styling](docs/webplatform/add-ins/Styling.md), [WasmShrink](docs/webplatform/add-ins/WasmShrink.md) |
| Browser tests written in C# | [PlayTest](docs/webplatform/playtest/README.md), then [getting started](docs/webplatform/playtest/getting-started.md), [locators, actions and assertions](docs/webplatform/playtest/locators-actions-and-assertions.md), [forms, input, dialogs and files](docs/webplatform/playtest/forms-input-dialogs-and-files.md), [network, state and environment](docs/webplatform/playtest/network-state-and-environment.md), [canvas, audio and evidence](docs/webplatform/playtest/canvas-audio-and-evidence.md) and [making pages testable](docs/webplatform/playtest/making-pages-testable.md) |
| A whole application to copy from | [17 - Reference applications](docs/webplatform/17-reference-applications.md) |

Load [16 - Troubleshooting](docs/webplatform/16-troubleshooting.md) before debugging anything: it lists the failures that have a known cause, by symptom. Each chapter also links the BLUEPRINTS file - how-to recipes drawn from the sample applications, each naming the file it came from - that holds every variation of what it teaches.

## Finding the authoritative API guide for a library

Every CodeBrix package ships an `AGENT-README.txt`: a complete API reference and usage guide written for machine readers, listing types, members, signatures, the first working example, the pitfalls and the test file that demonstrates each feature area. It is the authoritative source for that library's API - ahead of any page in this repository, which summarizes it.

The same file exists in two places, and either is fine:

- **In the repository**, at the root: `https://github.com/ellisnet/<Repo>/blob/main/AGENT-README.txt`.
- **Inside the package**, in the package root, so a restored package on disk already has it.

A repository that produces more than one package carries one `AGENT-README.txt` per package - the root file covers the primary package, and the others sit beside their own project, for example `src/CodeBrix.PdfDocCreate/AGENT-README.txt`. [The repository directory](docs/repo-directory.md) lists every one of them as a direct link, including the per-add-in guides inside the CodeBrix.Platform repository.

The CodeBrix.WebPlatform repositories follow the same pattern. The core repository's one root `AGENT-README.txt` covers all of its packages - Core, Backend, BackendMapper, FrontendBuilder and the five host-tools packages - and so do the root files of CodeBrix.WebPlatform.WebGpu (WebGpu, Graphics and Animation) and CodeBrix.WebPlatform.Styling (the five platform packages and the Sources package). CodeBrix.WebPlatform.GameEngine has a second one for its CardsAndDice package, at `src/CodeBrix.WebPlatform.GameEngine.CardsAndDice/AGENT-README.txt`. Each package carries its guide inside it too.

For how a web application is put together, each CodeBrix.WebPlatform repository also carries **BLUEPRINTS** files at its root: `BLUEPRINTS-Index.md` lists the files, the conventions their code blocks follow and every recipe by title, and one `BLUEPRINTS-<Topic>.md` per topic holds the recipes. A block marked `// From` is verbatim from the sample file it names, `// Adapted from` was trimmed or recast from it, and `// Pattern` shows a technique no sample application demonstrates. The `AGENT-README.txt` of the package that owns an API is the authority for names and behavior; the BLUEPRINTS files are the authority for how an application is put together. CodeBrix.WebPlatform.Styling and CodeBrix.WebPlatform.WasmShrink have no sample of their own, and their `BLUEPRINTS-Index.md` points at the core repository's files. [Blueprints](docs/samples/blueprints.md#web-application-blueprints) lists every web blueprint file.

```text
https://raw.githubusercontent.com/ellisnet/CodeBrix.WebPlatform/main/AGENT-README.txt
https://raw.githubusercontent.com/ellisnet/CodeBrix.WebPlatform/main/BLUEPRINTS-Index.md
```

Two more root files are worth knowing: `README-INDEX.txt` maps every document in a repository, and `THIRD-PARTY-NOTICES.txt` is the provenance and licensing record for the open source code the packages include.

> [!TIP]
> A repository's test project is its worked-example set. Each `AGENT-README.txt` names the test file that demonstrates each feature area, so "how do I do X" is answered by opening the test file named for X, under `tests/` in that repository.

## Fetching a file from GitHub

Every in-scope repository lives at `https://github.com/ellisnet/<Repo>` on branch `main`. Three URL forms cover everything.

```text
raw file    https://raw.githubusercontent.com/ellisnet/<Repo>/main/<path>
file page   https://github.com/ellisnet/<Repo>/blob/main/<path>
folder      https://github.com/ellisnet/<Repo>/tree/main/<folder>
```

Fetch the raw form when you want the content and the file page when you want a link a human will click.

```text
https://raw.githubusercontent.com/ellisnet/CodeBrix.Audio/main/AGENT-README.txt
https://raw.githubusercontent.com/ellisnet/CodeBrix.Platform/main/AGENT-README.txt
https://raw.githubusercontent.com/ellisnet/CodeBrix.Samples/main/BLUEPRINTS-Index.md
```

A repository that produces more than one package carries one `AGENT-README.txt` per package, and the
extra ones sit beside the project they document rather than at the repository root:

```text
https://raw.githubusercontent.com/ellisnet/CodeBrix.Audio/main/src/CodeBrix.Audio.ModestSynth/AGENT-README.txt
```

Each repository's `README-INDEX.txt` is the map of which file covers which package.

A package's page on nuget.org is `https://www.nuget.org/packages/<PackageId>`.

## Package IDs and how to reference them

These rules are absolute, and getting one wrong is the most common way an otherwise correct file fails to restore.

- **Every package ID ends in a `.{license}LicenseForever` suffix** - `CodeBrix.Audio.MitLicenseForever`, `CodeBrix.Sqlite.ApacheLicenseForever`, `FreePPlus.LgplLicenseForever`. There is no package named plain `CodeBrix.Audio`, and none named plain `CodeBrix.Platform`.
- **Namespaces never carry the suffix.** You reference `CodeBrix.Audio.MitLicenseForever` and you write `using CodeBrix.Audio;`. No namespace contains the word `LicenseForever`.
- **Do not guess a package ID.** Every ID in the family is listed with its repository in [the repository directory](docs/repo-directory.md) and by topic in [the library catalog](docs/libraries/README.md). If an ID is not there, it does not exist.
- **Reference packages with no `Version` attribute** and let NuGet resolve them. The family is published together.
- **The suffix is a permanent guarantee**: a package with that exact ID will never have its license change. That is what lets you read a project file and know the licensing position of the whole application. [Licensing](docs/licensing.md) states the guarantee, lists every library's license, and sets out what the LGPL and GPL packages require.
- **Some packages set NuGet's license-acceptance flag**, so a restore may ask for acceptance before it completes. That is expected, not an error.
- **A run-time message may name a package informally.** Match the name it gives against the catalog and install the verified ID.

## Rules for writing CodeBrix.Platform code

A CodeBrix.Platform solution is built from three kinds of project, and the packaging rules below are what keep it correct. [04 - Project architecture](docs/platform/04-project-architecture.md) is the full treatment.

**Which package goes where**

- The `.Core` project - a class library - holds application logic, view models, services, and ALL NuGet package references for the framework and its add-ins. It never references a platform head package.
- Each head project references EXACTLY ONE `CodeBrix.Platform.Runtime.Skia.*` package, plus the `.Core` project and the `.UI` shared project, and nothing else that is UI-related. One head project equals one head package.
- Register add-ins in `.Core`: an add-in package is referenced exactly once, there, and flows to every head transitively. Never add an add-in to a head project. An add-in that only works on some heads is inert on the others and never breaks a build.
- The shared XAML lives in the `.UI` shared project - a `.shproj` with a sibling `.projitems`, imported by each head. Do not move the Views into `.Core`: the XAML source-generator and build-task wiring does not flow across a `ProjectReference`, so the XAML must be compiled INTO each head.

**Project and build settings**

- Define `HAS_CODEBRIX` and `HAS_CODEBRIX_WINUI` in `.Core` and in every head.
- Declare `.xaml` files as `<Page>` items in each head, and import the `.UI` `.projitems`.
- The WPF head targets the Windows-specific target framework moniker rather than the plain one, and must NOT set `<UseWPF>true</UseWPF>`. Its project file in [03 - Your first application](docs/platform/03-your-first-application.md) shows the exact moniker. Force the software render surface on that head right after `Build()`; the default OpenGL renderer produces a blank window on many systems.
- Head projects are never named `MyApp.Windows`. A segment matching a top-level SDK namespace - above all `Windows`, and also `System` - shadows the global namespace on that one head. The Skia-on-Win32 head is named `.Win32Skia`.

**Application code**

- Call `App.InitializeLogging()` from each head's `Program.Main` BEFORE `CodeBrixPlatformHostBuilder.Create()`.
- Write standard WinUI XAML with the standard namespace URIs, `http://schemas.microsoft.com/winfx/2006/xaml/presentation` and `xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"`. Toolkit and converter types use `using:` XAML namespaces.
- All UI access happens on the UI thread. Capture `DispatcherQueue` on the UI thread and marshal back with `TryEnqueue`.
- Set `XamlRoot` on every `ContentDialog` before `ShowAsync()`; the framework does not fill it in, and a second dialog shown while one is open throws.
- Set `Application.RequestedTheme` only in the `App` constructor before `InitializeComponent()`; afterwards the setter throws. Per-element, `FrameworkElement.RequestedTheme` can change at run time.
- On the frame-buffer head, pickers, the software keyboard and the text clipboard are opt-in on the host builder. Without them the standard picker APIs throw on that head.
- Every WinUI and UWP type and member exists so that code and XAML compile unchanged, but some are not backed by an implementation and throw a "not implemented" exception naming the exact member. Read the member name out of the message and use an implemented alternative or guard the call.

> [!IMPORTANT]
> Do not mix the two UI-framework families in one application head. A given executable uses the CodeBrix.Platform head packages or the native WinUI, WPF and .NET MAUI toolkit packages, never both. The two families share an identical "Simple" MVVM API, so one view model can drive heads from both - see [14 - Sharing code with native frameworks](docs/platform/14-sharing-code-with-native-frameworks.md).

## Rules for writing CodeBrix.WebPlatform code

The generator reads the compiled backend's metadata, so whatever a backend configures at run time in `Program.cs` is invisible to it. A platform backend follows these rules; the generator enforces the ones it can see and lists every gap at once. [01 - What CodeBrix.WebPlatform is](docs/webplatform/01-what-is-codebrix-webplatform.md) is the full treatment.

**The framework**

- Do not use, install or add Node.js, npm or any Node.js tool, for the backend or for the build. CodeBrix.WebPlatform is explicitly designed to be a no-Node.js framework.
- Do not add JavaScript to the frontend. The frontend is Rust; it reaches the browser through the Rust browser bindings and the shared crate's browser helpers, and the only JavaScript in the site is the glue the Rust toolchain generates.
- Do not install Tailwind or `wasm-opt`: the platform uses only the packaged programs. Do not hand-write the frontend's API client: it is generated from the backend on every build, and everything under `src/generated/` is build output.

**Which package goes where**

- The backend references `CodeBrix.WebPlatform.Backend.ApacheLicenseForever`, which brings Core, and makes its two calls: `AddPlatformBackend` and `UsePlatformBackend`, with `UsePlatformBackend()` before its own `UseRouting()`.
- The build program references `CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever` and the host-tools package of the machine that BUILDS the frontend, not of the server the site is deployed to. Use the same release for the backend's Backend package and the build program's FrontendBuilder and host-tools package.
- The frontend references no NuGet package. Each frontend add-in is a package the build program references and registers with one call before `MaterializeAsync`; the frontend then names the add-in's crate in its `Cargo.toml`.

**The backend contract**

- JSON is camelCase on the wire, always; do not change the serializer's naming policy, and do not register an enum converter globally.
- Attribute routing only: `[ApiController]` and `[Route]` on every controller, one HTTP method attribute and one route per action.
- Every action is covered by `[Authorize]` or `[AllowAnonymous]`, on the action or its controller, and every hub class carries one of them. A global authorization filter or fallback policy cannot be seen and does not count.
- Every action declares its success answer. Every error answer is an `ApiProblem` written as `application/problem+json`, except a 401 that means "not signed in" or "the session has ended", which has an empty body.
- Declare the request marker once with `[assembly: WireRequestMarker]`, even when nothing needs sign-in; a backend with sign-in marks its one session-renewal action with `[WireSessionRefresh]`.
- Every hub derives from `Hub<TClient>` with an interface that names each message it sends, carries `[WireHub("/path")]`, and lives below `/api/hubs`.

> [!IMPORTANT]
> Minimal-API endpoints (`app.MapGet`), Razor Pages, MVC views and gRPC are not mapped, and the generated client is Rust only. A backend action the frontend must call is an attribute-routed controller action.

## Every library page

One page per library. Each page carries the library's capabilities, its first working example, its key concepts, its pitfalls, and links to its repository, its `AGENT-README.txt`, its tests and its samples. A repository that produces an add-on package alongside its main one has a page for each, and a library with a large surface has sub-pages under its own folder - [CodeBrix.Audio](docs/libraries/CodeBrix.Audio.md) and [CodeBrix.Platform.GameEngine](docs/libraries/CodeBrix.Platform.GameEngine.md) are the ones that do.

| Page | What the library does |
| --- | --- |
| [CodeBrix.Android](docs/libraries/CodeBrix.Android.md) | Builds CodeBrix.Platform applications as native, desktop-first Android applications for Googlebooks, docked phones, tablets and phones, with an Android package for every add-in |
| [CodeBrix.ArgumentParser](docs/libraries/CodeBrix.ArgumentParser.md) | Turns a `string[] args` into invocations of callbacks you register, generates the matching `--help` text, and models whole sub-command suites |
| [CodeBrix.AssemblyTools](docs/libraries/CodeBrix.AssemblyTools.md) | Reads, writes and rewrites .NET assemblies: IL, metadata and debug symbols, in a single managed assembly |
| [CodeBrix.Audio](docs/libraries/CodeBrix.Audio.md) | Reads WAV, MP3, Ogg Vorbis, FLAC and AIFF, reads and writes Standard MIDI Files, plays media and sound effects, plays SoundFont, SFZ and Decent Sampler instruments, and plays a multi-track song of recordings and MIDI performances |
| [CodeBrix.Audio.Android](docs/libraries/CodeBrix.Audio.Android.md) | The Android platform package for CodeBrix.Audio: device playback and capture, native codecs, audio focus, MIDI 1.0 ports and extraction of packaged sample libraries from the APK, referenced in place of the desktop package |
| [CodeBrix.Audio.ModestSynth](docs/libraries/CodeBrix.Audio.ModestSynth.md) | Adds synthesis to CodeBrix.Audio: ten oscillator waveforms, seven creative effects, a patch model and a polyphonic synthesizer that plays a patch from MIDI |
| [CodeBrix.Audio.MusicGeneration](docs/libraries/CodeBrix.Audio.MusicGeneration.md) | Produces music as MIDI events that arrive while it is still being written - from a model such as SkyTNT or MuPT, or from a piece it carries - voices it through a CodeBrix.Audio instrument library, and plays it or renders it to a file |
| [CodeBrix.Audio.Opus](docs/libraries/CodeBrix.Audio.Opus.md) | Adds Ogg Opus decoding and encoding to CodeBrix.Audio, in pure managed code with no native binaries |
| [CodeBrix.Audio.Samples.FluidR3Gm](docs/libraries/CodeBrix.Audio.Samples.FluidR3Gm.md) | A recorded General MIDI instrument library for CodeBrix.Audio: the FluidR3_GM SoundFont, registered as `FluidR3Gm` in one line |
| [CodeBrix.Compression](docs/libraries/CodeBrix.Compression.md) | Creates, reads and extracts Zip, GZip, Tar and BZip2 archives, with AES encryption and Zip64, and decompresses legacy DCL and `.Z` data |
| [CodeBrix.Cryptography](docs/libraries/CodeBrix.Cryptography.md) | General-purpose cryptography: ciphers, digests, MACs, signatures, key agreement, post-quantum algorithms, TLS and DTLS, OpenPGP, CMS and X.509 |
| [CodeBrix.Docker](docs/libraries/CodeBrix.Docker.md) | A typed, async client for the Docker Engine API over a Unix socket, a Windows named pipe, TCP or an SSH tunnel |
| [CodeBrix.Graphics3D.Gltf2](docs/libraries/CodeBrix.Graphics3D.Gltf2.md) | Reads, writes and builds glTF 2.0 3D models (`.gltf` and `.glb`), with mesh, material and scene builders and runtime helpers for renderers |
| [CodeBrix.Imaging](docs/libraries/CodeBrix.Imaging.md) | Loads, saves, converts, resizes, transforms, filters, quantizes, composites and annotates raster images, and rasterizes text onto them |
| [CodeBrix.Imaging.Drawing](docs/libraries/CodeBrix.Imaging.Drawing.md) | Captures pointer input as calibrated strokes on named, colored layers and renders them with translucent highlighter compositing |
| [CodeBrix.Json.Extensions](docs/libraries/CodeBrix.Json.Extensions.md) | Adds attribute-driven polymorphic deserialization and object-identity preservation to `System.Text.Json`, using only its public surface |
| [CodeBrix.LilyPort](docs/libraries/CodeBrix.LilyPort.md) | A managed music engraving engine: notation source in, SVG pages and Standard MIDI Files out, entirely in process |
| [CodeBrix.LilyScheme](docs/libraries/CodeBrix.LilyScheme.md) | A managed Scheme implementation: `syntax-case` macro expansion, the module system, the numeric tower, ports and a modern exception API |
| [CodeBrix.MarkupParse](docs/libraries/CodeBrix.MarkupParse.md) | Parses HTML into a navigable DOM tree you query with CSS selectors, traverse, modify and serialize back to HTML |
| [CodeBrix.NotionApi](docs/libraries/CodeBrix.NotionApi.md) | A managed client for the Notion API: every endpoint group, the full object model, and high-level authoring helpers |
| [CodeBrix.Ollama.ModelManager](docs/libraries/CodeBrix.Ollama.ModelManager.md) | Downloads large language models into a local store laid out exactly as Ollama's own, derives ONNX, converted-GGUF and quantized models from them, and resolves a model name to the files on disk |
| [CodeBrix.Ollama.ModelRunner](docs/libraries/CodeBrix.Ollama.ModelRunner.md) | Runs a GGUF model in-process over a native engine it ships - chat, tools, embeddings, constrained output - and runs ONNX graphs, MIDI music generation and text generation on managed code with nothing installed |
| [CodeBrix.PdfDocuments](docs/libraries/CodeBrix.PdfDocuments.md) | A PDF stack that runs from drawing a glyph at an exact coordinate to turning a finished page back into a PNG |
| [CodeBrix.Platform](docs/libraries/CodeBrix.Platform.md) | The cross-platform desktop UI framework: write once against the WinUI XAML API surface, render natively on Windows, Linux and macOS |
| [CodeBrix.Platform.Extensions](docs/libraries/CodeBrix.Platform.Extensions.md) | Functional helpers, a disposables toolkit, collection extensions, comparers, `ILogger` extensions and lock-free threading primitives |
| [CodeBrix.Platform.Fonts.Fluent](docs/libraries/CodeBrix.Platform.Fonts.Fluent.md) | The default symbols (icon) font behind `SymbolIcon`, `FontIcon` and the `SymbolThemeFontFamily` theme resource |
| [CodeBrix.Platform.Fonts.Merriweather](docs/libraries/CodeBrix.Platform.Fonts.Merriweather.md) | The Merriweather serif family, with matching serif companions for the scripts it does not cover |
| [CodeBrix.Platform.Fonts.NotoMusic](docs/libraries/CodeBrix.Platform.Fonts.NotoMusic.md) | A musical-notation symbols font, referenced alongside a text font and never instead of one |
| [CodeBrix.Platform.Fonts.OpenSans](docs/libraries/CodeBrix.Platform.Fonts.OpenSans.md) | The Open Sans variable font plus a curated set of static instances |
| [CodeBrix.Platform.Fonts.Roboto](docs/libraries/CodeBrix.Platform.Fonts.Roboto.md) | The Roboto family, with matching sans companions for the scripts it does not cover |
| [CodeBrix.Platform.Fonts.RobotoMono](docs/libraries/CodeBrix.Platform.Fonts.RobotoMono.md) | The Roboto Mono monospace family plus three companion families, for terminals and code editors |
| [CodeBrix.Platform.GameEngine](docs/libraries/CodeBrix.Platform.GameEngine.md) | A managed 2D / 2.5D game engine: tile maps, sprites, layered scenes, cameras, animation, physics, input, audio and a save system, with optional add-ons for [gamepads](docs/libraries/gameengine/gamepads.md), [Kenney asset packs](docs/libraries/gameengine/kenney-assets.md), [generated music](docs/libraries/gameengine/generated-music.md) and [cards and dice](docs/libraries/gameengine/cards-and-dice.md) |
| [CodeBrix.Platform.LinuxDBus](docs/libraries/CodeBrix.Platform.LinuxDBus.md) | Low-level D-Bus protocol library for Linux: connect to the session or system bus and send, receive and dispatch raw messages |
| [CodeBrix.Platform.MediaPlayerCore](docs/libraries/CodeBrix.Platform.MediaPlayerCore.md) | Renders video, outputs audio, captures from a webcam and controls playback on Windows, Linux and macOS desktops |
| [CodeBrix.Platform.OpenGL](docs/libraries/CodeBrix.Platform.OpenGL.md) | A managed OpenGL Core-profile binding, with native-library resolution and the vector, matrix and scalar math the signatures need |
| [CodeBrix.Platform.TclTk](docs/libraries/CodeBrix.Platform.TclTk.md) | A managed Tcl interpreter, its `sqlite3` and `pdf4tcl` command extensions, and the classic Tk widget toolkit drawn on SkiaSharp |
| [CodeBrix.Platform.Unicode](docs/libraries/CodeBrix.Platform.Unicode.md) | Delivers the ICU native runtime and its data archive to a .NET application on Windows and on macOS |
| [CodeBrix.Plotter](docs/libraries/CodeBrix.Plotter.md) | Draws charts from a `PlotModel` of axes, series, annotations and legends onto a SkiaSharp canvas, or exports them to PNG, JPEG, PDF or SVG |
| [CodeBrix.PolygonTools](docs/libraries/CodeBrix.PolygonTools.md) | 2D polygon clipping and offsetting: the four boolean operations, and inflate or deflate with miter, round or square joins |
| [CodeBrix.PostgresClient](docs/libraries/CodeBrix.PostgresClient.md) | A fully managed ADO.NET data provider for PostgreSQL - pooled data sources, batching, COPY, notifications, replication, multi-host failover and rich type mapping - with a built-in lightweight object mapper |
| [CodeBrix.Python](docs/libraries/CodeBrix.Python.md) | Embeds a CPython interpreter in a .NET process, marshals values across the boundary, and lets Python code call .NET APIs |
| [CodeBrix.Redis](docs/libraries/CodeBrix.Redis.md) | A managed Redis client: the RESP protocol, the connection multiplexer, the full command surface, and a distributed lock |
| [CodeBrix.Sdl3](docs/libraries/CodeBrix.Sdl3.md) | C# bindings for SDL3 - windows, input, gamepads, audio, cameras, 2D rendering and the GPU API - with the SDL3 native library for Windows, macOS, Linux and Android inside the package |
| [CodeBrix.ServiceLocator](docs/libraries/CodeBrix.ServiceLocator.md) | An abstraction over IoC containers: resolve services by type, or by type plus a string key, with no hard reference on a container |
| [CodeBrix.SkiaSvg](docs/libraries/CodeBrix.SkiaSvg.md) | Loads SVG documents and Android VectorDrawable XML and renders them to SkiaSharp canvases, bitmaps and documents, with hit testing and animation |
| [CodeBrix.Sqlite](docs/libraries/CodeBrix.Sqlite.md) | A managed SQLite library that adds selective encryption, a row mapper, blind-index search and safe live backup to an ordinary SQLite file |
| [CodeBrix.SSH](docs/libraries/CodeBrix.SSH.md) | A managed SSH-2 client: remote command execution, an interactive shell, SFTP, SCP, port forwarding and NETCONF |
| [CodeBrix.StyleSheetParse](docs/libraries/CodeBrix.StyleSheetParse.md) | Turns CSS text into a strongly typed object model you can query, manipulate and serialize back to CSS, with selector specificity |
| [CodeBrix.SvgParse](docs/libraries/CodeBrix.SvgParse.md) | A renderer-agnostic SVG document object model: parse, query, style, modify and re-serialize SVG |
| [CodeBrix.Swarm](docs/libraries/CodeBrix.Swarm.md) | Runs a swarm of worker processes across many hosts under one coordinator, as three role libraries: Queen, Hive and Worker |
| [CodeBrix.Templating](docs/libraries/CodeBrix.Templating.md) | Parses templates, binds them to a .NET object model and renders them to text - code generation, HTML, e-mail bodies, reports, SQL |
| [CodeBrix.Terminal](docs/libraries/CodeBrix.Terminal.md) | An in-memory VT100/VT220/xterm terminal engine: escape-sequence parsing, buffer and scrollback, mouse tracking and Unicode text tools |
| [CodeBrix.TestMocks](docs/libraries/CodeBrix.TestMocks.md) | Mocking, dynamic proxies, auto-generated test data and xUnit v3 data attributes in one package |
| [CodeBrix.Texinfo](docs/libraries/CodeBrix.Texinfo.md) | Turns GNU Texinfo documentation into a formatted PDF, in managed code, with nothing to install on any operating system |
| [CodeBrix.TomlParse](docs/libraries/CodeBrix.TomlParse.md) | Reads, parses, validates, updates and creates TOML 1.1 files: an object serializer, an untyped document model, a lossless syntax tree, and a source generator for trimmed and NativeAOT applications |
| [CodeBrix.VideoPlayback](docs/libraries/CodeBrix.VideoPlayback.md) | Plays AV1 video from WebM and Matroska and from the `.cbv` container, with Ogg Vorbis or Opus sound and text caption tracks |
| [CodeBrix.VideoPlayback.Dav1d](docs/libraries/CodeBrix.VideoPlayback.Dav1d.md) | AV1 decoding for CodeBrix.VideoPlayback: it bundles the dav1d AV1 decoder and is wired in with one call at start-up |
| [CodeBrix.VideoProcessing](docs/libraries/CodeBrix.VideoProcessing.md) | Analyzes, converts, transcodes and muxes media and pipes raw frames, by driving the external `ffmpeg` and `ffprobe` executables |
| [CodeBrix.VideoProcessing.OpenCV5](docs/libraries/CodeBrix.VideoProcessing.OpenCV5.md) | A managed binding for OpenCV 5: image processing, video capture, camera calibration, object detection, machine learning and the contrib modules |
| [CodeBrix.WebPlatform](docs/libraries/CodeBrix.WebPlatform.md) | The web application framework: a C#/.NET backend of REST controllers and SignalR hubs on ASP.NET Core, Rust frontends compiled to WebAssembly that call it through generated client code, and a .NET build program - with no Node.js |
| [CodeBrix.WebPlatform.Audio](docs/libraries/CodeBrix.WebPlatform.Audio.md) | Plays MP3, WAV, FLAC and Ogg/Vorbis sound in the browser frontend of a CodeBrix.WebPlatform application, tightly in step with its graphics |
| [CodeBrix.WebPlatform.GameEngine](docs/libraries/CodeBrix.WebPlatform.GameEngine.md) | A 2D and 2.5D game engine with game controller support for a CodeBrix.WebPlatform frontend, and a CardsAndDice package for cards, dice and an animated tabletop |
| [CodeBrix.WebPlatform.PlayTest](docs/libraries/CodeBrix.WebPlatform.PlayTest.md) | User-level tests of CodeBrix.WebPlatform applications, written in C# with xUnit, driving a real installed browser with no Node.js |
| [CodeBrix.WebPlatform.Plotter](docs/libraries/CodeBrix.WebPlatform.Plotter.md) | Charts, graphs and plots drawn through WebGPU in a CodeBrix.WebPlatform frontend, with pan, zoom, a tracker, live data and export |
| [CodeBrix.WebPlatform.Styling](docs/libraries/CodeBrix.WebPlatform.Styling.md) | The standalone Tailwind CSS program, packaged per build machine, so a CodeBrix.WebPlatform build needs no Tailwind installed |
| [CodeBrix.WebPlatform.WasmShrink](docs/libraries/CodeBrix.WebPlatform.WasmShrink.md) | The `wasm-opt` WebAssembly size optimizer for every supported build machine, with a small .NET library that runs it |
| [CodeBrix.WebPlatform.WebGpu](docs/libraries/CodeBrix.WebPlatform.WebGpu.md) | WebGPU in a CodeBrix.WebPlatform frontend: the GPU canvas, 3D graphics with glTF models, lights and shadows, and real-time 2D animation with SVG and Lottie |
| [CodeBrix.YamlParse](docs/libraries/CodeBrix.YamlParse.md) | Reads and writes YAML at three levels: object serialization, a document tree, and a constant-memory streaming scanner, parser and emitter |
| [FreePPlus](docs/libraries/FreePPlus.md) | Reads and writes Excel `.xlsx` and `.xlsm` files through the Office Open XML format, with no Office component installed |
| [SilverAssertions](docs/libraries/SilverAssertions.md) | States the expected outcome of a unit test as one readable, chainable expression, and throws your test framework's assertion exception |

The add-in pages - the XAML elements and services these libraries appear as inside a CodeBrix.Platform application - are indexed in [08 - Add-ins](docs/platform/08-add-ins.md). The add-ins of a CodeBrix.WebPlatform frontend are indexed in [Build a CodeBrix.WebPlatform web application](docs/webplatform/README.md#the-add-ins).

---

**Where to go next**

- [Build a CodeBrix.Platform application](docs/platform/README.md) - the curriculum, in the order above
- [Build a CodeBrix.WebPlatform web application](docs/webplatform/README.md) - the web curriculum, in the order above
- [Blueprints](docs/samples/blueprints.md) - a task-to-recipe index over every BLUEPRINTS file - the per-topic files under CodeBrix.Samples' `BLUEPRINTS-Index.md`, the Gpl2 and Gpl3 `BLUEPRINTS.md`, CodeBrix.Audio.MusicGeneration's `BLUEPRINTS-GeneratingMusic.md`, and the blueprint files of the CodeBrix.WebPlatform repositories - with the file each recipe came from
- [Repository directory](docs/repo-directory.md) - every repository's `AGENT-README.txt`, tests and samples as direct links
- [Licensing](docs/licensing.md) - what the package-ID suffix guarantees and what the copyleft packages require
