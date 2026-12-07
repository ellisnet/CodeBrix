<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Project architecture and the build program</sub>

# Project architecture and the build program

**By the end of this chapter you will know where every file of a CodeBrix.WebPlatform application lives, which project references which package, what the build program does at each of its steps, and which folders are yours and which belong to the build.** It covers the three parts of an application - the ASP.NET Core backend, the Rust frontend applications and the .NET build program - then the solution and folder layout, the backend project file, the frontend crate's `Cargo.toml`, `Dioxus.toml` and `index.html`, the build program's project file, options and command line, the four FrontendBuilder steps (check, materialize, build, serve), the platform's crates and the crate bundles of the add-ins, and what git must never see.

[02 - Your first web application](02-your-first-web-application.md) builds a small application file by file. This chapter explains the layout it uses and takes it as far as an application with several add-ins, several frontend applications, its own tests and its own deployment steps. Release builds, shrinking and containers are the subject of [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md).

## The three parts of an application

A CodeBrix.WebPlatform application is C#/.NET on the backend and Rust compiled to WebAssembly on the frontend, with as little JavaScript as possible. Nothing in it uses, needs or talks to Node.js; the build is a .NET program and the frontend toolchain arrives in NuGet packages.

| Part | What it is | What it references |
| --- | --- | --- |
| The backend | An ASP.NET Core Web SDK project: REST controllers and SignalR hubs, no UI. It also serves the built frontend | [`CodeBrix.WebPlatform.Backend.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Backend.ApacheLicenseForever), which brings Core |
| Contract libraries | Plain class libraries beside the backend holding the classes that cross the wire and the hubs' client interfaces | [`CodeBrix.WebPlatform.Core.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Core.ApacheLicenseForever) |
| The frontend applications | One or more Rust crates (Dioxus applications) compiled to WebAssembly | No NuGet package: they get Rust source and the platform's crates from the build program |
| The build program | A small .NET console program under `build/` that checks the machine, writes the generated code and crates into the frontends, and builds or serves the site | [`CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever) and the host-tools package of the machine it runs on |

The split of responsibility is the idea the whole layout serves. HOW to talk to a backend is the platform's (the shared Rust crate). The DESCRIPTION of a particular backend - its endpoints, hubs, contract types, request marker and session-refresh path - is generated from the compiled backend on every build. Only WHAT THE APPLICATION DOES with the answers is your code. Nobody writes a contract document, and nobody writes the frontend's API client by hand.

```mermaid
flowchart LR
    Contract[Contract library: Core]
    Api[Backend: Backend package]
    Build[Build program: FrontendBuilder]
    Tools[Host-tools package: dx, wasm-bindgen, Tailwind]
    Front[Frontend crate: Rust]
    Built[frontend-built folder]
    Api -->|project reference| Contract
    Build -->|builds and reads| Api
    Build -->|package reference| Tools
    Build -->|writes generated code and crates| Front
    Build -->|runs dx, fills| Built
    Api -->|serves| Built
```

Notice the direction of every arrow. The backend never references the build program or the frontend; the build program reads the backend's compiled assembly (its metadata only - the backend is never run) and writes into the frontend; the built site lands in a folder of the backend project, which the backend serves and publishing carries along.

## Which project references which package

The packages are few, and each belongs to exactly one kind of project.

| Project | Package | Brings with it |
| --- | --- | --- |
| The backend | `CodeBrix.WebPlatform.Backend.ApacheLicenseForever` | Core, a TOML reader for the frontend manifest, and the ASP.NET Core shared framework |
| Every other project holding contract classes or hub client interfaces | `CodeBrix.WebPlatform.Core.ApacheLicenseForever` | Nothing but .NET |
| The build program | `CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever` | Core, BackendMapper, [CodeBrix.WebPlatform.WasmShrink](add-ins/WasmShrink.md) (wasm-opt), the libgit2 library dx needs to start, and Rust toolchain detection |
| The build program | One host-tools package per build machine (below) | dx and wasm-bindgen, and through its Styling dependency the standalone [Tailwind program](add-ins/Styling.md) |
| The frontend applications | None | Rust source and the platform's crates, written into them by the build program |

> [!IMPORTANT]
> The package IDs carry the `.ApacheLicenseForever` suffix. There are no packages named plain `CodeBrix.WebPlatform.Core`, `CodeBrix.WebPlatform.Backend`, `CodeBrix.WebPlatform.BackendMapper` or `CodeBrix.WebPlatform.FrontendBuilder`; those are the assembly names and root namespaces. The backend's Backend and Core references and the build program's FrontendBuilder and host-tools references all come from the same release - the backend reads the manifest the frontend build writes, and the generated code is written against Core's attributes.

[`CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever) is a build-time library that arrives with FrontendBuilder; you never reference it yourself unless you want to map a backend outside the build program. A backend may also leave the Backend package out and write the platform's plumbing itself; it then references Core alone. [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) covers what the contract attributes say.

### The host-tools package of the build machine

dx (the Dioxus build tool) and wasm-bindgen are native programs, so they come in one package per build platform. The build program references the one for the machine that BUILDS and runs it - not the server the site is deployed to.

| Build machine | Host-tools package | Runtime identifier |
| --- | --- | --- |
| Linux x64 | [`CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever) | `linux-x64` |
| Linux ARM64 | [`CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever) | `linux-arm64` |
| Windows x64 | [`CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever) | `win-x64` |
| macOS, Apple Silicon | [`CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever) | `osx-arm64` |
| macOS, Intel | [`CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever) | `osx-x64` |

Each package copies its programs beside the build program as `frontend-tools/<rid>/dx` and `frontend-tools/<rid>/wasm-bindgen` (with `.exe` on Windows). Each depends on the matching `CodeBrix.WebPlatform.Styling.Tailwind4.<Platform>.MitLicenseForever` package, which copies the standalone Tailwind program beside them as `tailwind/<rid>/tailwindcss`. Those five are the only machines a platform application is built on.

### What you install

To build a platform application you install the .NET SDK and Rust (rustup) with its WebAssembly target. Everything else arrives with the packages: no Tailwind, no C compiler for the platform's tools, and no network access for the platform's crates. The build program checks all of it and says what is missing; it installs nothing.

```bash
rustup target add wasm32-unknown-unknown
```

Rust itself needs the system linker it asks for when it is installed, because build scripts and macros are linked for the build machine: build-essential on Linux, the Xcode Command Line Tools on macOS, the Visual Studio Build Tools' "Desktop development with C++" on Windows. CodeBrix.WebPlatform requires .NET 10 or later.

## The folders on disk

An application is one folder holding one solution, its backend and libraries, its frontend crate or crates, its build program and its tests. The WorkSite sample - a complete application with a PostgreSQL database, sign-in, hubs and a container deployment - is the reference layout. Its maintainer file describes it like this:

```text
  WorkSite.slnx                 every .NET project of the sample (the root
                                CodeBrix.WebPlatform.slnx does NOT include it)
  MAINTAINER-README.txt         this file
  THIRD-PARTY-NOTICES.txt       WorkSite's own notices, written by hand (see
                                NOTICES)
  .env.example                  the settings the containers need (no values)
  backend/
    WorkSite.Api/               the REST backend and the hubs; also serves
                                the built frontend
      frontend-built/           BUILD OUTPUT: the built frontend, the
                                manifest and the notices the site serves
                                (written by `build`). There is no wwwroot/:
                                WorkSite has no files of its own to serve
                                (wwwroot/ would hold only files written by
                                hand)
      Controllers/, Hubs/       the contract BackendMapper reads
    libs/WorkSite.Core/         everything that crosses the wire: the model,
                                request and response classes, the hubs'
                                message classes and client interfaces. It
                                references CodeBrix.WebPlatform.Core.
    libs/WorkSite.DataAccess/   all SQL, the versioned schema, demo data, and
                                the classes only the server sees
    tests/                      the three backend test projects
  frontend/                     the Dioxus crate (Rust): Cargo.toml, its own
                                Cargo.lock, Dioxus.toml, tailwind.css, assets
    assets/fonts/               the site's typeface, Roboto.ttf, with its
                                licence file OFL.txt (see THE TYPEFACE)
    src/main.rs                 the app root: the one set-up call
                                (generated::configure_platform, with
                                WorkSite's session hooks), the stylesheet,
                                the router and the start-up splash
    src/generated/              BUILD OUTPUT: the client code generated from
                                the backend
    platform/                   BUILD OUTPUT: the platform's shared Rust
                                crate (codebrix-webplatform/) and the
                                platform's crates (vendor/)
    .cargo/config.toml          BUILD OUTPUT: tells cargo to build from
                                platform/vendor, offline
    assets/generated/           BUILD OUTPUT: the stylesheet Tailwind
                                generates (tailwind.css), which main.rs
                                names
    target/                     BUILD OUTPUT: cargo's and dx's (dx keeps
                                its data in target/dx-home)
  docker/                       Dockerfile and compose.yaml
  build/
    WorkSite.BuildFrontend/     the sample's build program, a thin caller of
                                the platform's FrontendBuilder library plus
                                WorkSite's own steps (containers, .env,
                                development certificate, notices)
    WorkSite.BuildFrontend.Tests/
                                its tests (and the proof that the real
                                backend's contract is fully declared)
  artifacts/                    build output of the build program (ignored)
```

That excerpt is trimmed from [samples/WorkSite/MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/MAINTAINER-README.txt). Notice the rule hiding in the two libraries: anything that crosses the wire to the frontend belongs in the contract library (`WorkSite.Core`), and anything only the server sees - the user with its password hash, sessions, repository inputs, all SQL - stays in the data library or the backend. Notice too how much of the tree is marked BUILD OUTPUT: every one of those folders is written by the build program and ignores itself in git.

### One solution, with Tests and Build folders

The solution lists the backend, its libraries, the build program in a `/Build/` solution folder, and every test project in a `/Tests/` folder. The Rust frontend is not in it. This is WorkSite's, from [samples/WorkSite/WorkSite.slnx](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/WorkSite.slnx):

```xml
<Solution>
  <Folder Name="/Tests/">
    <Project Path="backend/tests/WorkSite.Api.Tests/WorkSite.Api.Tests.csproj" />
    <Project Path="backend/tests/WorkSite.Core.Tests/WorkSite.Core.Tests.csproj" />
    <Project Path="backend/tests/WorkSite.DataAccess.Tests/WorkSite.DataAccess.Tests.csproj" />
    <Project Path="build/WorkSite.BuildFrontend.Tests/WorkSite.BuildFrontend.Tests.csproj" />
  </Folder>
  <Project Path="backend/libs/WorkSite.Core/WorkSite.Core.csproj" />
  <Project Path="backend/libs/WorkSite.DataAccess/WorkSite.DataAccess.csproj" />
  <Project Path="backend/WorkSite.Api/WorkSite.Api.csproj" />
  <Folder Name="/Build/">
    <Project Path="build/WorkSite.BuildFrontend/WorkSite.BuildFrontend.csproj" />
  </Folder>
</Solution>
```

Notice that the solution file does two jobs. Plain `dotnet build WorkSite.slnx` and `dotnet test --solution WorkSite.slnx` build and test the whole .NET side, and the build program finds the application folder by looking for that file. The frontend's own unit tests run separately, with `cargo test --offline` in `frontend/`, once the build program's `generate` command has run.

An application whose frontend draws with the WebGpu packages and plays sound with the Audio package has the same shape, plus a library that owns the files the backend serves. This is from [samples/SoundAndPicture/SoundAndPicture.slnx](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/SoundAndPicture.slnx):

```xml
<Solution>
  <Folder Name="/Solution Items/">
    <File Path="MAINTAINER-README.txt" />
    <File Path="backend/SoundAndPicture.Assets/Sounds/SOUND-FILES.txt" />
  </Folder>
  <Folder Name="/Build/">
    <Project Path="build/SoundAndPicture.BuildFrontend/SoundAndPicture.BuildFrontend.csproj" />
  </Folder>
  <Project Path="backend/SoundAndPicture.Api/SoundAndPicture.Api.csproj" />
  <Project Path="backend/SoundAndPicture.Assets/SoundAndPicture.Assets.csproj" />
  <Folder Name="/Tests/">
    <Project Path="tests/SoundAndPicture.Assets.Tests/SoundAndPicture.Assets.Tests.csproj" />
  </Folder>
</Solution>
```

Notice the plain class library `SoundAndPicture.Assets` beside the backend: it owns the files the backend serves, so they have one obvious place and a test project of their own. [15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) covers what such an application does with them.

### A global.json of its own

An application's repository needs a `global.json` at its root that pins the .NET SDK the projects are built with; without one the newest SDK on the machine is used. An application started from a copy of one of the samples has none, because the samples build with the `global.json` at the root of their repository. The AGENT-README gives the shape:

```json
{
  "sdk": { "version": "<an installed .NET 10 SDK>",
           "rollForward": "latestFeature" }
}
```

Notice the placeholder: write the version of a .NET 10 SDK installed on your machine. `"rollForward": "latestFeature"` accepts later .NET 10 SDKs too.

## The backend project

A platform backend is an ordinary ASP.NET Core Web SDK project with one platform package. The one setting worth knowing is the static web assets switch. This is adapted from [samples/WorkSite/backend/WorkSite.Api/WorkSite.Api.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/WorkSite.Api.csproj); the blueprint replaces the package identifiers with descriptions, and the project file itself is the source of truth:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>disable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <!--
      The built frontend is in frontend-built/ beside this file (build output: FrontendBuilder
      writes it there, and the folder ignores itself in git). The Backend package serves it as
      plain files and carries the folder into the build and publish output. The SDK's
      static-web-assets layer is switched off so that a development or test host serves exactly
      those files and nothing else from this project folder.
    -->
    <StaticWebAssetsEnabled>false</StaticWebAssetsEnabled>
    <RootNamespace>WorkSite.Api</RootNamespace>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\libs\WorkSite.Core\WorkSite.Core.csproj" />
    <ProjectReference Include="..\libs\WorkSite.DataAccess\WorkSite.DataAccess.csproj" />
  </ItemGroup>

  <ItemGroup>
    <!--
      The published package. The same version as CodeBrix.WebPlatform.Core in
      ..\libs\WorkSite.Core\WorkSite.Core.csproj and WebPlatformPackageVersion in
      ..\..\build\WorkSite.BuildFrontend\WorkSite.BuildFrontend.csproj.
    -->
    <PackageReference Include="(the Backend library)" />
    <PackageReference Include="(ASP.NET Core JwtBearer authentication)" />
  </ItemGroup>

</Project>
```

Notice what the project does NOT name: nothing for `frontend-built/`. The Backend package brings a build file that copies that folder into the build and publish output, and keeps its files out of the SDK's default items so the Web SDK's own globs never take them twice. Notice too the comment above the package reference: it says where the other two places that must name the same version are, which is the thing a reader moving a version needs to know.

The samples keep that one version in one property per project file. This is adapted from [samples/SoundAndPicture/backend/SoundAndPicture.Api/SoundAndPicture.Api.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Api/SoundAndPicture.Api.csproj), with the value elided:

```xml
  <PropertyGroup>
    <!--
      ONE version for every CodeBrix.WebPlatform package, the same as in the build program's project file
      (build/SoundAndPicture.BuildFrontend): published, from nuget.org (see MAINTAINER-README.txt, THE PACKAGES).
    -->
    <WebPlatformPackageVersion>...</WebPlatformPackageVersion>
  </PropertyGroup>

  <ItemGroup>
    <!-- The platform's backend library; it brings CodeBrix.WebPlatform.Core with it. -->
    <PackageReference Include="(the Backend library)" Version="$(WebPlatformPackageVersion)" />
  </ItemGroup>
```

Notice that the property, not each reference, carries the value. The platform's packages are published together; the WebGpu packages and the Audio package each pin CodeBrix.WebPlatform.Core exactly, so an add-in package must pin the same platform version as the FrontendBuilder and the Backend package you reference, or NuGet reports a version conflict. Set a new version only once nuget.org serves it.

### frontend-built and wwwroot

The backend serves files from two folders of its content root, and the difference between them matters for everything that follows.

| Folder | Whose | What it holds |
| --- | --- | --- |
| `frontend-built/` | The build's | The built applications, their Brotli and gzip copies, the `codebrix-frontends.toml` manifest the backend reads once at start-up, and the folder's own `.gitignore`. A full build leaves exactly the built applications in it |
| `wwwroot/` | Yours | Only the files you write by hand: a page of your own at `/` when every application has a name, the offline file and what it uses. The build never writes into it, and it need not exist |

The name `frontend-built` is fixed by the platform (`BuiltFrontend.FolderName` in Core); there is no option to change it. Restart the backend after building the frontend: it reads the manifest once, in `UsePlatformBackend`. WorkSite has no `wwwroot/` at all, because it has no hand-written files to serve.

> [!TIP]
> Build the frontend BEFORE building or publishing the backend. The build and publish output carry whatever `frontend-built/` holds at that moment, so a publish that runs before the frontend build ships the previous site.

## The frontend crate

Each frontend application is a separate Dioxus application: its own Rust crate, in its own folder, with its own `Cargo.toml`, `Cargo.lock`, `Dioxus.toml` and pages. The crate keeps a SMALL `Cargo.toml`: the platform's shared crate as a path dependency, `dioxus` with the features it uses, the platform crates its own code names directly, and the crates of any registered add-in bundle it uses.

### Cargo.toml

This is adapted from [samples/WorkSite/frontend/Cargo.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/Cargo.toml), with the Dioxus version elided:

```toml
[package]
name = "worksite-frontend"
version = "0.1.0"
edition = "2021"
publish = false
description = "The WorkSite web frontend: Rust and Dioxus compiled to WebAssembly."
license = "Apache-2.0"

[dependencies]
# The platform's shared crate (the one set-up call, REST transport, SignalR client, error type,
# query strings, dates, browser helpers), written into `platform/` by the frontend build; the
# generated client code (src/generated) uses it.
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus ={ version = "=...", default-features = false, features = ["minimal", "web", "router", "document", "mounted", "asset"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
# Already part of the Dioxus dependency tree. Named here to switch on the browser bindings this
# application and dioxus-web's router history need (the platform's dioxus-web uses `Location` without
# enabling it unless its `devtools` feature is on). The shared crate switches on what its own
# code (the SignalR client among it) needs.
web-sys = { version = "0.3", features = [
    "Document", "DomTokenList", "Element", "HtmlElement", "Location", "Window",
] }

[features]
# Hot reload for `dx serve`; never enabled for a build that ships.
devtools = ["dioxus/devtools"]

[profile.release]
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
# No `strip`: wasm-bindgen needs the custom sections the linker writes; wasm-opt shrinks the file afterwards.
```

Notice five things. The shared crate `codebrix-webplatform` is named by PATH, because the build program writes it into `platform/`. `dioxus` is pinned with `=` to the exact version the platform's crates are built against - the application's own `Cargo.toml` is the source of truth for it. `web-sys` names only the browser features THIS code uses; the shared crate switches on what its own code needs. The `devtools` feature exists only for hot reload under `dx serve` and must never be enabled for a build that ships. And the release profile is tuned for a small file, with no `strip`, for the reason the comment gives; [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) takes the profile apart.

Every sample names `dioxus` with `default-features = false` and a small set of features, adding to it only where the application needs it:

| Feature | What it gives |
| --- | --- |
| `minimal`, `web` | The core and the browser renderer |
| `router` | The router; left out by one-page applications that switch views by state |
| `document` | `document::Stylesheet` and `document::Link`; every frontend needs it for the stylesheet |
| `mounted` | `onmounted`, for example to focus a button |
| `asset` | `asset!()` |
| `wasm-split` | Code splitting; goes together with `WasmSplit = true` in the build program |

`wasm-split` in `Cargo.toml` and `WasmSplit = true` in the build program go together; one without the other is not a split build. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) covers both.

### Naming an add-in's crates

An add-in package whose frontend half is Rust brings its crates as a crate bundle (see [Crate bundles](#crate-bundles-from-add-in-packages) below). The frontend names those crates by version like any crate, and the bundle supplies them offline. This is adapted from [samples/SoundAndPicture/frontend/Cargo.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/Cargo.toml), with the versions elided:

```toml
[dependencies]
# The platform's shared crate (the one set-up call, REST transport, the shared timeline), written into `platform/` by
# the build program; the generated client code (src/generated) uses it.
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "=...", default-features = false, features = ["minimal", "web", "router", "document", "mounted", "asset"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
# The WebGPU context, the canvas host with its layers and clock, and the maths, from the CodeBrix.WebPlatform.WebGpu
# package's crate bundle (the build program registers it through the Graphics package). It re-exports wgpu and glam.
codebrix-webgpu = "..."
# The graphics library (the GraphicsContext and its SpriteBatch of shapes), from the
# CodeBrix.WebPlatform.WebGpu.Graphics package's crate bundle.
codebrix-webgpu-graphics = "..."
# The audio engine, from the CodeBrix.WebPlatform.Audio package's crate bundle (the build program registers it).
codebrix-audio = "..."
# The browser bindings, at the versions the platform's crate set carries: the page's address (query switches), the
# clock and animation frames the pages wait on, the console and the title.
web-sys = { version = "=...", features = ["Document", "Element", "Location", "Node", "Performance", "Window", "console"] }
js-sys = "=..."
wasm-bindgen = "=..."
wasm-bindgen-futures = "=..."

[features]
# Hot reload for `dx serve`; never enabled for a build that ships.
devtools = ["dioxus/devtools"]
```

Notice what is missing: the crates the bundles need underneath. `codebrix-webgpu` re-exports wgpu and glam, so the frontend writes `codebrix_webgpu::glam` and `codebrix_webgpu::wgpu` rather than naming them. Use the version a bundle carries - the build program's materialize output lists it. Until the build program has run once, plain cargo and editor tooling report a bundle's crate as "no matching package".

### Dioxus.toml and index.html

`index.html` is the HTML page dx builds around the WebAssembly. Keep it as small as possible; everything else is done from Rust. This is WorkSite's, from [samples/WorkSite/frontend/index.html](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/index.html):

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>{app_title}</title>
        <meta content="text/html;charset=utf-8" http-equiv="Content-Type">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta charset="UTF-8">
        <link rel="icon" type="image/svg+xml" href="/assets/favicon.svg">
    </head>
    <body>
        <div id="main"></div>
    </body>
</html>
```

The `{app_title}` placeholder is filled from `Dioxus.toml`, which sets only the title and leaves everything else at dx's defaults. This is from [samples/WorkSite/frontend/Dioxus.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/Dioxus.toml):

```toml
# Settings for `dx` (the Dioxus build tool). Only the page title is set here (it fills
# `{app_title}` in index.html); everything else keeps dx's defaults.
[application]
name = "WorkSite"

[web.app]
title = "WorkSite"
```

Notice what the page does not have: no script tags (the application writes no JavaScript) and no inline `style` attribute (the site's Content-Security-Policy forbids them). The icon is linked at a fixed address; it works because the frontend declares that asset without a hash suffix.

A page that should be dark from the first paint, before the WebAssembly has started, puts Tailwind classes on `html` and `body` instead. This is from [samples/SoundAndPicture/frontend/index.html](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/index.html):

```html
<!DOCTYPE html>
<html lang="en" class="scheme-dark bg-slate-950">
    <head>
        <title>{app_title}</title>
        <meta content="text/html;charset=utf-8" http-equiv="Content-Type">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta charset="UTF-8">
        <link rel="icon" type="image/x-icon" href="/assets/favicon.ico">
    </head>
    <body class="min-h-dvh bg-slate-950 font-sans text-slate-100 antialiased">
        <div id="main"></div>
    </body>
</html>
```

Notice that the two forms differ only in classes. WorkSite puts its classes on `html` and `body` from Rust instead; [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) shows how.

> [!WARNING]
> Never set `tailwind_input` or `tailwind_output` in a frontend's `Dioxus.toml`. The Tailwind files have fixed places (`tailwind.css` and `assets/generated/tailwind.css` in the frontend folder), and a `Dioxus.toml` that moves them makes the materialize step fail first, with nothing written, and makes a build or serve fail before dx starts.

### Organizing the frontend source

A frontend that grows past a handful of pages keeps one module per role, so a newcomer can guess where anything is. WorkSite's `main.rs` declares them and keeps only the root component; this is from [samples/WorkSite/frontend/src/main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
//! The WorkSite web frontend: a single-page application written in Rust with Dioxus, compiled
//! to WebAssembly, styled with Tailwind CSS, talking to the .NET backend over REST (the client
//! code generated in `generated`) and SignalR (the platform's client, with the features in `live`).

mod api;
mod components;
mod generated;
mod layouts;
mod live;
mod pages;
mod platform;
mod routes;
mod state;
mod util;
```

| Module | What it holds |
| --- | --- |
| `api` | The doorway to the generated REST contract, plus helpers |
| `generated` | The build's client code (build output) |
| `components`, `layouts`, `pages` | Reusable interface pieces, the frames pages render in, one module per page (split into `public` and `app`) |
| `live` | What the application does with the SignalR hubs |
| `state` | Application-wide signals |
| `util` | Pure helpers with no browser or framework dependency, unit-tested natively |
| `platform` | The few browser calls that are the application's own |
| `routes` | The route enum |

Notice the split between `util` and the rest: keeping anything that decides something in a pure function, with no browser and no Dioxus, is what lets `cargo test` run on the build machine. [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) builds on this layout.

## The build program

Every platform application has one. The frontend is a Rust crate, but the client code it calls is generated from the compiled backend, the platform's crates have to be written into it, and dx has to run with the packaged tools. A small .NET console program does all of that with one command, the same way on Windows, macOS and Linux - no shell scripts.

### The project file

The AGENT-README's smallest build program references FrontendBuilder and one host-tools package. This is its template for a Linux x64 machine, with the `Version="*"` placeholders dropped:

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

Notice `RollForward`: it lets the build program run on a newer .NET than it was built for. The build program needs no other package for the frontend toolchain - Tailwind comes through the host-tools package's Styling dependency and wasm-opt through WasmShrink.

A build program that is built on more than one kind of machine names all five host-tools packages, each only on its own platform, so the solution restores everywhere and downloads only the programs of the machine it runs on. The AGENT-README gives the condition:

```xml
<ItemGroup Condition="$([MSBuild]::IsOSPlatform('Linux')) And
    '$([System.Runtime.InteropServices.RuntimeInformation]::ProcessArchitecture)' == 'X64'">
  <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever" />
</ItemGroup>
```

Repeat that group with `'Linux'` / `'Arm64'` for LinuxArm64, `'Windows'` / `'X64'` for WindowsX64, `'OSX'` / `'Arm64'` for MacOSArm64 and `'OSX'` / `'X64'` for MacOSX64. Every sample's build program carries the five groups, and every one keeps the version in one property, `WebPlatformPackageVersion`, that covers FrontendBuilder and the host-tools references - see [samples/WorkSite/build/WorkSite.BuildFrontend/WorkSite.BuildFrontend.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/WorkSite.BuildFrontend.csproj).

What the FrontendBuilder reference puts beside the build program when it is built:

| Folder beside the program | What it holds | From |
| --- | --- | --- |
| `frontend-crates/` | `platform-crates.zip` (the platform's crates) and `THIRD-PARTY-NOTICES-PlatformCrates.txt` | FrontendBuilder |
| `frontend-tools/<rid>/` | dx and wasm-bindgen, with their license and notices files | The host-tools package |
| `tailwind/<rid>/` | The standalone Tailwind program | The Styling package of the platform |
| `wasm-opt/<rid>/` | wasm-opt for every supported build platform | [WasmShrink](add-ins/WasmShrink.md) |

There is no `nuget.config` and no local feed in a sample: it builds on the published packages from nuget.org. If you copy a build program somewhere else, copy those folders with it.

### The options in one place

`PlatformFrontendOptions` is the whole description of the frontend for the platform. Building it in one static method gives the commands one source of truth and gives a test one thing to check. This is WorkSite's, from [samples/WorkSite/build/WorkSite.BuildFrontend/WorkSiteFrontend.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/WorkSiteFrontend.cs):

```csharp
public static class WorkSiteFrontend
{
    /// <summary>The frontend's cargo feature that switches on hot reload for <c>serve</c>.</summary>
    public const string DevToolsFeature = "devtools";

    /// <summary>
    /// The .NET-to-Rust type mapping WorkSite generates its client code with. It is the
    /// platform's default mapping; this is the place to change it for the whole application, for
    /// example <c>types.Map&lt;decimal&gt;(new RustType("Money") { Import = "crate::money::Money" })</c>.
    /// </summary>
    /// <returns>The mapping.</returns>
    public static RustTypeMap CreateTypeMap() => new RustTypeMap();

    /// <summary>
    /// The options WorkSite's frontend is built with.
    /// </summary>
    /// <param name="paths">The WorkSite paths.</param>
    /// <param name="output">Where progress lines go.</param>
    /// <returns>The options.</returns>
    public static PlatformFrontendOptions CreateOptions(BuilderPaths paths, TextWriter output)
        => new PlatformFrontendOptions
        {
            FrontendDirectory = paths.Layout.Frontend,
            BackendProjectPath = paths.ApiProject,
            BackendAssemblyPath = paths.ApiAssembly,
            Types = CreateTypeMap(),
            ServeFeatures = { DevToolsFeature },
            Output = output,
        };
}
```

Notice how little is set. The frontend crate folder, the backend project (which materialize builds in Release), the backend assembly to map, the type mapping, the cargo feature `serve` turns on, and where progress goes. Everything else - the crate mode, the tool paths, the folder layout inside the frontend - is the platform's default. Nothing about the backend itself (the request marker, the session-refresh path) is set here: the backend declares it with attributes and the generated code carries it. `ServeFeatures` is a get-only list, so add to it with the collection initializer, as here.

The options a build program is most likely to touch:

| Option | Default | What it does |
| --- | --- | --- |
| `FrontendDirectory` | - | The one application's crate folder; required unless `Applications` has entries |
| `ApplicationName` | none | Serves the one application below a name; with none it is at the site root |
| `Applications` | empty | Several applications, each a `FrontendApplicationOptions` |
| `BackendProjectPath` | - | The backend's `.csproj`, built in Release by `MaterializeAsync` |
| `BackendAssemblyPath` | what the Release build produces | The assembly to read; set it alone to read an assembly already built |
| `Types` | the platform's mapping | The .NET-to-Rust type mapping |
| `CrateMode` | `CrateMode.PlatformCratesOnly` | Where the frontend's crates come from (see below) |
| `WasmSplit` | off | Bundle splitting; see [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) |
| `Shrink` | null | Whether wasm-opt runs; see [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) |
| `CompressOutput` | null | Brotli and gzip copies for a Release build, none for Debug |
| `GenerateMissingStylesheet` | true | Materialize writes a missing Tailwind stylesheet |
| `ServeFeatures` | empty | Cargo features for `ServeAsync`, such as the one that enables `dioxus/devtools` |
| `Output` | none | Where progress lines go |

The paths inside the frontend are fixed and are not options: `src/generated`, `platform/codebrix-webplatform`, `platform/vendor`, `.cargo/config.toml`, `target/dx-home`, `tailwind.css` and `assets/generated/tailwind.css`. The options object exposes them as read-only properties (`GeneratedClientDirectory`, `SharedCrateDirectory`, `CargoConfigurationFile`, `DxHomeDirectory`, `TailwindInputFile`, `TailwindOutputFile`, `VendorDirectory`) so a build program and its tests can name them.

### One application, or several

ONE application: set `FrontendDirectory` (and `ApplicationName` to serve it below a name). This is SoundAndPicture's, from [samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs):

```csharp
    /// <summary>
    /// The sample's one frontend application, frontend/, without a name: it is served at the site root, and the
    /// backend answers every path its API does not with the application's page. Its Cargo.toml declares the
    /// <c>devtools</c> feature, which <c>serve</c> switches on for hot reload.
    /// </summary>
    /// <param name="root">The sample's folder.</param>
    /// <param name="output">Where progress is written.</param>
    /// <returns>The options for the platform's FrontendBuilder.</returns>
    public static PlatformFrontendOptions CreateOptions(string root, TextWriter output) => new PlatformFrontendOptions
    {
        FrontendDirectory = Path.Combine(root, "frontend"),
        BackendProjectPath = BackendProject(root),
        CrateMode = CrateMode.PlatformCratesOnly,
        ServeFeatures = { "devtools" },
        Output = output,
    };
```

SEVERAL: leave `FrontendDirectory` and `ApplicationName` unset and add one `FrontendApplicationOptions` per application to `Applications`, first one first. This is from [samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs):

```csharp
    public static PlatformFrontendOptions CreateOptions(string root, TextWriter output)
    {
        var options = new PlatformFrontendOptions
        {
            BackendProjectPath = BackendProject(root),
            CrateMode = CrateMode.PlatformCratesOnly,
            ServeFeatures = { "devtools" },
            Output = output,
        };
        options.Applications.Add(new FrontendApplicationOptions { FrontendDirectory = Path.Combine(root, "frontends", "home") });
        options.Applications.Add(new FrontendApplicationOptions { Name = "sales", FrontendDirectory = Path.Combine(root, "frontends", "sales"), WasmSplit = true });
        options.Applications.Add(new FrontendApplicationOptions { Name = "admin", FrontendDirectory = Path.Combine(root, "frontends", "admin"), WasmSplit = false });
        return options;
    }
```

Notice that moving from one application to several changes only `CreateOptions` and the folder layout (`frontend/` becomes `frontends/<name>/`); the backend changes not at all. The application with no name is served at the site root, `sales` at `/sales` and every address below it, `admin` at `/admin`. Set `WasmSplit` on each application explicitly, as both samples with several applications do: a setting on the first application is also the default of every later one that sets none. Names are lowercase letters, digits and hyphens, start with a letter, and never `app`, `api` or `assets`. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) covers when to split an application into several.

### Finding the application folder

The build program is started with `dotnet run --project build/...` from the application folder, from a repository root, or from an editor whose working folder is the program's output folder. It finds the application in all of those cases by looking for the solution file. This is from [samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs):

```csharp
    /// <summary>
    /// The sample's folder (the one with SoundAndPicture.slnx): above the program's own folder, or - when the program
    /// was built elsewhere, with --artifacts-path - the current folder or one above it.
    /// </summary>
    private static string FindSampleRoot()
    {
        foreach (var start in new[] { AppContext.BaseDirectory, Directory.GetCurrentDirectory() })
        {
            for (var directory = new DirectoryInfo(start); directory != null; directory = directory.Parent)
            {
                if (File.Exists(Path.Combine(directory.FullName, "SoundAndPicture.slnx")))
                {
                    return directory.FullName;
                }
            }
        }

        throw new InvalidOperationException("The sample's folder (the one with SoundAndPicture.slnx) was not found above " + AppContext.BaseDirectory + " or the current folder. Run the build program from inside the sample's folder.");
    }
```

Notice that the failure message says what to do. Build every other path from the root with `Path.Combine`, never from the current folder: the program's own folder is its build output folder, and the current folder is wherever it happened to be started. WorkSite goes one step further and names every path it uses once, as a property computed from the root, in [BuilderPaths.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/BuilderPaths.cs):

```csharp
    /// <summary>The backend project folder.</summary>
    public string ApiProjectDirectory => Path.Combine(Layout.Backend, "WorkSite.Api");

    /// <summary>The backend project file.</summary>
    public string ApiProject => Path.Combine(ApiProjectDirectory, "WorkSite.Api.csproj");

    /// <summary>The backend assembly the client code is generated from (the Release build).</summary>
    public string ApiAssembly => Path.Combine(ApiProjectDirectory, "bin", "Release", "net10.0", "WorkSite.Api.dll");

    /// <summary>
    /// The folder the frontend build writes the built site into: frontend-built in the backend
    /// project folder (build output; the folder ignores itself in git). The backend serves it,
    /// and publishing the backend carries it along.
    /// </summary>
    public string BuiltFrontend => Path.Combine(ApiProjectDirectory, CodeBrix.WebPlatform.Core.Applications.BuiltFrontend.FolderName);

    /// <summary>The folder the build program writes build artifacts to (git ignores it).</summary>
    public string Artifacts => Path.Combine(Layout.Root, "artifacts");

    /// <summary>The published backend, which is the web image's build context.</summary>
    public string PublishDirectory => Path.Combine(Artifacts, "publish");
```

Notice that the built-frontend folder uses the platform's fixed name from Core rather than a string of its own, and that the assembly to map is the Release build, because materialize builds the backend in Release. A test can then pin the whole layout in a few assertions.

### The command line and exit codes

A build program is run by people, by editors and by other programs. A usage text, a fixed set of commands, Ctrl+C that cancels the running step, and exit codes that tell "failed" from "used wrongly" make it pleasant in all three. This is WorkSite's usage text, from [samples/WorkSite/build/WorkSite.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Program.cs):

```csharp
    private const string Usage = """
        WorkSite.BuildFrontend - builds and runs the WorkSite sample. Works the same on Windows, macOS and Linux.

        Usage:  dotnet run --project build/WorkSite.BuildFrontend -- <command> [--root <WorkSite folder>]

        Everyday:
          run            check, build everything, start the two containers, print the site's address
                         (--skip-build reuses the frontend already built into the backend)
          stop           stop and remove the containers (the database is kept)
          build          generate, then build the frontend, with the notices, into the backend
                         project's frontend-built folder
          generate       build the backend, generate the Rust client code for its endpoints and hubs,
                         and write the platform's shared crate, crates and cargo configuration into
                         the frontend (after this, plain cargo works there, offline)
          serve          dx serve with hot reload, for frontend development
          check          report whether everything needed is installed, and where dx, wasm-bindgen,
                         Tailwind, wasm-opt and the libgit2 library dx needs come from (installs
                         nothing)

        Set-up:
          env            create .env with random secrets, if it does not exist
          cert           export the HTTPS development certificate for the web container

        Exit code 0 on success, 1 when a step failed, 2 for a usage error.
        """;
```

The dispatch is a plain `switch` on the first argument, wrapped so that the two expected exception types become a one-line message and exit code 1:

```csharp
        using var cancellation = new CancellationTokenSource();
        Console.CancelKeyPress += (_, e) =>
        {
            e.Cancel = true;
            cancellation.Cancel();
        };
        var builder = new Builder(layout, Console.Out);
        try
        {
            switch (command.ToLowerInvariant())
            {
                case "check":
                    return await builder.CheckAsync(cancellation.Token).ConfigureAwait(false) ? 0 : 1;
                case "generate":
                    await builder.GenerateAsync(cancellationToken: cancellation.Token).ConfigureAwait(false);
                    return 0;
                case "build":
                    await builder.BuildAsync(cancellation.Token).ConfigureAwait(false);
                    return 0;
                case "serve":
                    return await builder.ServeAsync(cancellation.Token).ConfigureAwait(false);
                case "env":
                    builder.CreateEnvFile();
                    return 0;
                case "cert":
                    await builder.ExportCertificateAsync(cancellation.Token).ConfigureAwait(false);
                    return 0;
                case "run":
                    await builder.RunAsync(skipBuild, cancellation.Token).ConfigureAwait(false);
                    return 0;
                case "stop":
                    await builder.StopAsync(cancellation.Token).ConfigureAwait(false);
                    return 0;
                default:
                    Console.Error.WriteLine($"Unknown command '{command}'.{Environment.NewLine}{Environment.NewLine}{Usage}");
                    return 2;
            }
        }
        catch (Exception exception) when (exception is BuilderException or FrontendBuildException)
        {
            Console.Error.WriteLine();
            Console.Error.WriteLine("FAILED: " + exception.Message);
            return 1;
        }
        catch (OperationCanceledException)
        {
            Console.Error.WriteLine("Cancelled.");
            return 1;
        }
```

Notice that only the application's own `BuilderException` and the platform's `FrontendBuildException` are caught: every failure of a platform step is a `FrontendBuildException` whose message says what failed and what to do, and anything else is a bug that keeps its stack trace. The arguments are parsed by hand, with no command-line package. `serve` returns dx's own exit code; cancelling the token stops dx.

Every sample's build program shares one skeleton. The commands map onto the platform's calls like this:

| Command | Calls | What it is for |
| --- | --- | --- |
| `check` | `CheckPrerequisitesAsync` (plus your own checks) | Say what the machine has and lacks; exit 1 when anything is missing |
| `generate` | `MaterializeAsync` | Write the generated code, shared crate, crates and cargo configuration; after it, plain cargo works offline |
| `build` | `MaterializeAsync`, `BuildAsync`, then `WriteBuiltFile` for the notices | Build the site into the backend's `frontend-built/` |
| `run` | `build`, then start the backend (or, in WorkSite, the containers) | See the whole application |
| `serve` | `MaterializeAsync`, then `ServeAsync` | dx's development server with hot reload |

In the single-file build programs, `run` starts the backend in Release at a fixed address with `--no-launch-profile --urls`, so the address is the build program's constant and not a launch profile's. WorkSite's `run` and `stop` start and stop containers instead; [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) walks through them.

### Commands in classes

A build program with steps of its own - containers, a settings file, a certificate, a notices file - keeps the commands in one `Builder` class, with each generic step a call on a `PlatformFrontend` the class creates lazily. This is the start of WorkSite's, from [samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs):

```csharp
public sealed class Builder
{
    private readonly ToolRunner _runner;
    private readonly BuilderPaths _paths;
    private readonly Prerequisites _prerequisites;
    private readonly DevCertificateStep _certificate;
    private readonly ContainerStep _containers;
    private PlatformFrontend _frontend;

    /// <summary>
    /// Creates the builder for a WorkSite folder.
    /// </summary>
    /// <param name="layout">The WorkSite folders.</param>
    /// <param name="output">Where progress and program output go.</param>
    public Builder(WorkSiteLayout layout, TextWriter output)
    {
        _runner = new ToolRunner(output);
        _paths = new BuilderPaths(layout);
        _prerequisites = new Prerequisites(_runner, _paths);
        _certificate = new DevCertificateStep(_runner);
        _containers = new ContainerStep(_runner, _paths);
    }

    /// <summary>The paths this builder works with.</summary>
    public BuilderPaths Paths => _paths;

    /// <summary>
    /// The platform's frontend builder with WorkSite's settings. Created on first use.
    /// </summary>
    public PlatformFrontend Frontend
        => _frontend ??= new PlatformFrontend(WorkSiteFrontend.CreateOptions(_paths, _runner.Output));
```

Notice what stays in the application: its command line, its paths and settings, the containers, the settings file, the certificate, the notices file, and the small process runner those steps use. The generic frontend work is the platform's. When to copy which sample's build program: WorkSite's when you want settings in their own class, checks of your own and tests; SoundAndPicture's (or the sample of the add-in you use) for a single file; ApplicationSplitter's for several applications. [12 - Testing your web application](12-testing-your-web-application.md) covers the build program's own tests.

The application's own steps start `dotnet` and `docker` through one small runner that passes arguments as a list, captures the output for error messages, kills the whole process tree on cancel, and tells "not found" from "failed". Its result type, from [ToolResult.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/ToolResult.cs):

```csharp
public sealed class ToolResult
{
    /// <summary>The program's exit code; -1 when it could not be started.</summary>
    public int ExitCode { get; init; }

    /// <summary>True when the program was not found.</summary>
    public bool NotFound { get; init; }

    /// <summary>Everything the program wrote, standard output and standard error together.</summary>
    public string Output { get; init; } = string.Empty;

    /// <summary>True when the program ran and exited with code 0.</summary>
    public bool Succeeded => !NotFound && ExitCode == 0;
}
```

Notice `NotFound`: it is what lets a message say "install Docker" rather than "Docker failed". The runner closes standard input at once, so a program that asks a question cannot hang the build. The frontend build itself does not go through it - the FrontendBuilder runs dx.

## The FrontendBuilder steps

The build program describes the frontend once and calls the steps in order. Call `MaterializeAsync` before `BuildAsync` or `ServeAsync`; neither does it by itself, so a build program may run checks of its own in between.

```mermaid
flowchart LR
    Check[Step 1: CheckPrerequisitesAsync]
    Mat[Step 2: MaterializeAsync]
    Build[Step 3: BuildAsync]
    Serve[Step 3: ServeAsync]
    Notices[WriteBuiltFile]
    Check --> Mat
    Mat --> Build
    Mat --> Serve
    Build --> Notices
```

The README's own example shows the whole sequence in a few lines:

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

Notice the second argument of `BuildAsync`: the backend PROJECT FOLDER (its content root), not `frontend-built/`. The library appends the fixed folder name itself.

### Step 1: check the machine

`CheckPrerequisitesAsync` probes the machine and NEVER throws for something missing. Its report has one item per prerequisite, in this order:

| Kind | What it checks |
| --- | --- |
| `Rust` | rustc at the platform's minimum version or later, with the WebAssembly target; a missing piece comes with the commands that install it |
| `Tailwind` | The packaged program is beside the build program and starts; a Tailwind on PATH is never looked at |
| `WasmOpt` | Where wasm-opt comes from: `Package` (normal), `Installed` (one on PATH is used - a note), or `Missing` |
| `HostTools` | dx and wasm-bindgen, or which package to add |
| `Libgit2` | The libgit2 library dx needs to start; dx is started once with it (`dx --version`), so a passing check means dx really starts |

Each item has a `Status` (`Ok`, `Note`, `Missing`) and a `Message` fit to show; for `Missing` the message says how to fix it. The report's `IsReady` is true when nothing is missing, and `Problems` lists the messages of the missing items. `BuildAsync` and `ServeAsync` run the same check themselves and refuse, before anything is started, when something they need is missing - but calling it yourself first still pays, because materialize builds the backend, which is slow.

An application adds its own checks beside the platform's. This is WorkSite's `check`, from [Builder.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs), which adds Docker with Compose:

```csharp
    public async Task<bool> CheckAsync(CancellationToken cancellationToken = default)
    {
        var report = await Frontend.CheckPrerequisitesAsync(cancellationToken).ConfigureAwait(false);
        var problems = new List<string>(report.Problems);
        foreach (var item in report.Items)
        {
            _runner.Say("  " + item);
        }

        var containers = await _prerequisites.CheckContainersAsync(cancellationToken).ConfigureAwait(false);
        foreach (var problem in containers)
        {
            _runner.Say("  MISSING  " + problem);
        }

        problems.AddRange(containers);
        _runner.Say(problems.Count == 0 ? "Everything required is installed." : $"{problems.Count} required item(s) missing.");
        return problems.Count == 0;
    }
```

Notice that each `PrerequisiteItem` prints as a ready-made line through its `ToString()`, and that the two lists are merged so one run tells a new developer everything missing. The build program installs nothing; every message says how to install.

### Step 2: materialize

`MaterializeAsync` - the `generate` command - writes everything the frontend applications need and do not write themselves. ONCE for the whole application it:

1. builds `BackendProjectPath` with `dotnet build -c Release`;
2. maps the backend assembly with BackendMapper, using `Types`;
3. checks the registered crate bundles against the platform's crates and writes the platform's crates and the bundles' into ONE vendor folder that every application uses, unpacked only when an archive changed.

And FOR EACH frontend application, in its own folder, it:

4. writes the generated client code into `src/generated` (`api.rs`, `hubs.rs`, `models.rs`, `mod.rs` and a `.gitignore`) - the same code for every application;
5. writes the shared Rust crate into `platform/codebrix-webplatform`;
6. writes the cargo configuration, `.cargo/config.toml`, for the crate mode;
7. writes a starting `Cargo.lock` when there is none, and brings a marked one in step (see below);
8. starts the packaged Tailwind once when the frontend uses Tailwind and the generated stylesheet is missing;
9. writes a `.gitignore` into every folder it owns.

Only changed files are rewritten, so cargo does not rebuild for nothing. Afterwards plain `cargo check`, `cargo test` and `cargo build` work in every frontend folder, offline, on a fresh clone too - and so does an editor's Rust support.

WorkSite's build program test shows what materialize writes, and that a second run writes nothing. This is adapted from [WorkSiteFrontendTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/WorkSiteFrontendTests.cs):

```csharp
        //Act
        var first = await frontend.MaterializeAsync(TestContext.Current.CancellationToken);
        var second = await frontend.MaterializeAsync(TestContext.Current.CancellationToken);

        //Assert
        first.GeneratedFiles.Should().HaveCount(4);
        second.WasUpToDate.Should().BeTrue();
        Directory.EnumerateFiles(options.GeneratedClientDirectory).Select(Path.GetFileName).Order(StringComparer.Ordinal).Should().Equal(".gitignore", "api.rs", "hubs.rs", "mod.rs", "models.rs");
        File.ReadAllText(Path.Combine(options.GeneratedClientDirectory, RustClientGenerator.IgnoreFileName)).Should().Be(RustClientGenerator.IgnoreFileText, "the generated folder ignores itself in git");
        File.ReadAllText(Path.Combine(options.GeneratedClientDirectory, "hubs.rs")).Should().Contain("use codebrix_webplatform::signalr::{self as signalr,");
        File.ReadAllText(Path.Combine(options.GeneratedClientDirectory, "mod.rs")).Should()
            .Contain("pub const REQUEST_MARKER: &str = \"WorkSite\";")
            .And.Contain("pub const SESSION_REFRESH_PATH: &str = \"/api/auth/refresh\";")
            .And.Contain("pub fn configure_platform(on_session_refreshed: impl Fn(UserResponse) + 'static, on_session_ended: impl Fn() + 'static)");
        File.Exists(Path.Combine(options.SharedCrateDirectory, "src", "lib.rs")).Should().BeTrue();
        File.Exists(Path.Combine(options.SharedCrateDirectory, "src", "signalr", "mod.rs")).Should().BeTrue();
        first.VendorChanged.Should().BeTrue();
        // ... (a check that a dioxus-<version> folder exists under VendorDirectory, whatever the version)
        File.ReadAllText(options.CargoConfigurationFile).Should().Contain("directory = \"platform/vendor\"");
```

Notice the generated `mod.rs`: the request marker, the session-refresh path and the one set-up call `configure_platform` all come from what the backend declares, so the frontend never types them.

Materialize FAILS, listing every gap, when the backend's contract is not fully declared. That is the moment a contract change reaches the frontend: run `generate`, then fix what the Rust compiler reports in the pages. It also fails when a frontend folder has no `Cargo.toml`, when its `Dioxus.toml` moves the Tailwind files, when the backend does not build, when the platform's crates are not beside the build program, or when a crate bundle breaks the strict rule. When the packaged Tailwind is missing it does NOT fail: the result says the stylesheet was not generated, and cargo fails on the `asset!()` until a build has run.

> [!TIP]
> On a fresh clone the order is: clone, `generate`, `cargo check`. Until materialize has run, the frontend does not compile with cargo or with dx, because the generated client code, the shared crate, the vendored crates, the cargo configuration and the generated stylesheet are all build output.

### Step 3: build

`BuildAsync` builds EVERY application, one after the other, by running dx in its frontend folder, each from a clean `target/dx` folder. dx gets an environment of the platform's - only dx's process gets it; the build program's own environment is not changed:

| Variable | What the platform puts there |
| --- | --- |
| `PATH` | The packaged Tailwind's folder first (so a Tailwind installed on the machine is never the one dx runs), then the packaged wasm-opt's folder, then wasm-bindgen's folder, then the existing PATH |
| `DX_HOME` | The application's own `target/dx-home`, because dx looks in its own data folder before PATH and a wasm-opt some other dx once downloaded there would be used instead |
| The loader's search variable | `LD_LIBRARY_PATH` on Linux, `DYLD_LIBRARY_PATH` on macOS, `PATH` on Windows, with the folder holding the libgit2 library first |
| `DX_SKIP_WASM_OPT` | `1` for an unsplit Release build with `Shrink = false`, `0` otherwise, so a value in your own environment never decides it |

Before dx is started, `BuildAsync` checks that no frontend's `Cargo.lock` is stale, and refuses with the exact `cargo update --offline -p ...` command when one is - so you read that message instead of cargo's "failed to select a version" from inside dx's output.

Once every application is built, `BuildAsync` fills `frontend-built/` in the backend project folder. The root application's site goes into `frontend-built/` itself, a named application's into `frontend-built/<name>/`, and the manifest `codebrix-frontends.toml` beside them. The folder belongs to the build entirely: everything else in it is removed, except its `.gitignore`. Then, beside each compressible file, the build writes the Brotli and gzip copies a Release build gets by default.

This is WorkSite's `build` command, from [Builder.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs):

```csharp
    public async Task BuildAsync(CancellationToken cancellationToken = default)
    {
        Require((await Frontend.CheckPrerequisitesAsync(cancellationToken).ConfigureAwait(false)).Problems);
        await GenerateAsync(cancellationToken).ConfigureAwait(false);
        if (!File.Exists(_paths.Layout.NoticesFile))
        {
            throw new BuilderException($"{_paths.Layout.NoticesFile} does not exist; it is WorkSite's own notices file and is part of the sample.");
        }

        var built = await Frontend.BuildAsync(FrontendConfiguration.Release, _paths.ApiProjectDirectory, cancellationToken).ConfigureAwait(false);
        // After every build (a full build removes the files it did not write itself); written
        // with its compressed copies, as the build writes its own files.
        Frontend.WriteBuiltFile(_paths.ApiProjectDirectory, BuilderPaths.BuiltNoticesFileName,
            CombineNotices(File.ReadAllText(_paths.Layout.NoticesFile), PlatformCrates.ReadNotices()), FrontendConfiguration.Release, cancellationToken);
        _runner.Say($"The frontend is built: {built.BuiltFileCount + 1} files in {built.BuiltFrontendDirectory}");
    }
```

Notice the order: check, materialize, build, then the build program's own file. A full build removes everything in `frontend-built/` it did not write itself, so the notices file is written again after EVERY build, with `WriteBuiltFile`, which gives it the same compressed copies a build would. `built.BuiltFileCount` counts dx's files only, which is why WorkSite adds one for its notices file. The notices themselves are the subject of [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md).

A build program can also build one application of several with `BuildAsync(applicationName, configuration, backendProjectDirectory)`. Only that application's part of `frontend-built/` is replaced; the others' output stays as it is. The AGENT-README's form for offering it as an argument:

```csharp
        var built = name == null
            ? await frontend.BuildAsync(FrontendConfiguration.Release, backend)
            : await frontend.BuildAsync(name, FrontendConfiguration.Release,
                backend);
```

Notice that `null`, `""` and `"app"` all mean the root application. A build that succeeds shows none of dx's own output, so `BuildAsync` reads the Rust compiler's warnings out of it, writes them to `Output` and hands them over in `CompilerWarnings`; most sample build programs print them after a build. A build that fails shows the end of dx's output. After every build the result also carries a size report of every WebAssembly file, covered in [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md).

### Step 3: serve, with hot reload

`ServeAsync` runs `dx serve --platform web` in an application's folder, with the same environment, the cargo features listed in `ServeFeatures`, and `--base-path <name>` for a named application. It passes dx's output to `Output` and returns dx's exit code when you cancel the token. This is WorkSite's, from [Builder.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs):

```csharp
    /// <summary>
    /// <c>serve</c>: runs <c>dx serve</c> with hot reload for frontend development. The REST
    /// calls and the hubs need a backend; the frontend's Dioxus.toml sets no proxy for
    /// <c>/api</c>, so under <c>serve</c> they fail.
    /// </summary>
    /// <param name="cancellationToken">Stops dx.</param>
    /// <returns>dx's exit code.</returns>
    public async Task<int> ServeAsync(CancellationToken cancellationToken = default)
    {
        Require((await Frontend.CheckPrerequisitesAsync(cancellationToken).ConfigureAwait(false)).Problems);
        await GenerateAsync(cancellationToken).ConfigureAwait(false);
        return await Frontend.ServeAsync(cancellationToken).ConfigureAwait(false);
    }
```

Notice the comment: under `serve` the pages come from dx's development server, but their REST calls and hubs need a real backend. Two things follow from hot reload. `serve` never splits and never compresses: it serves one unshrunk WebAssembly file, so use `build` to see the real output. And the `devtools` feature is switched on for `serve` only - the frontend's `Cargo.toml` declares `devtools = ["dioxus/devtools"]`, the build program lists it in `ServeFeatures`, and `BuildAsync` never passes it.

To reach the backend from the development server, a `[[web.proxy]]` table in the frontend's `Dioxus.toml` passes `/api` on to it. This is from [samples/ApplicationSplitter/frontends/sales/Dioxus.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/Dioxus.toml):

```toml
# Settings for `dx` (the Dioxus build tool). The page title is set here (it fills `{app_title}` in
# index.html), and the development proxy below. The application's base path is NOT set here: the
# build program gives dx the application's name, so the name is written in one place only.
[application]
name = "splitter-sales"

[web.app]
title = "Sales"

# For `serve sales` only (dx's development server, http://localhost:8080/sales): dx passes every
# request below /api - the REST calls and the clock hub - on to the backend, which must be running
# at this address (the port `run` uses). A build ignores this. For the hub to connect through the
# proxy, the backend accepts the dx server's origin in Development (backend Program.cs).
[[web.proxy]]
backend = "http://localhost:5210/api"
```

Notice the last sentence of the comment. REST calls work through the proxy as they are - the request marker header passes through - but the hubs answer 403 `forbidden_origin`, because the browser's Origin is the development server's. The backend lists the development server's origin, in Development only, and leaves the hub Origin check on:

```csharp
        builder.Services.AddPlatformBackend(options =>
        {
            if (builder.Environment.IsDevelopment())
            {
                options.AdditionalHubOrigins.Add("http://localhost:8080");
            }
        });
```

The backend then runs in a second terminal, in Development, at the port the proxy names, and serves the last build's sites too. [11 - Security and sign-in](11-security-and-sign-in.md) explains the Origin check.

## The platform's crates

The platform's crates are every crate a platform frontend may use without adding crates of its own: the shared crate's dependencies (dioxus with the features the platform offers, serde, serde_json, web-sys, js-sys, wasm-bindgen, wasm-bindgen-futures and what they need), an XML reader (roxmltree) and a DEFLATE, zlib and gzip reader and writer (flate2). FrontendBuilder carries them as one archive beside the build program, with their third-party notices, and materialize writes them into the frontend.

`PlatformFrontendOptions.CrateMode` decides where a frontend's crates come from:

| Mode | What it means |
| --- | --- |
| `CrateMode.PlatformCratesOnly` (the default) | Every crate comes from the vendored folder - the platform's crates and the registered bundles' - and cargo never uses the network. A crate (or version) that is not there is an error ("no matching package") |
| `CrateMode.ApplicationAddsCrates` | For a frontend that names crates of its own. The provided crates are still written and used exactly as in the default mode; the crates the frontend adds are worked out, fetched into the same folder, and sit beside them. A crate that would conflict with a provided one is refused with an explanation; git dependencies and other registries are refused. Every build still runs offline from the one folder |

Every sample uses the default mode. In it, the cargo configuration that materialize writes looks like this - it is build output, rewritten every time, shown here so you can recognize it. This is adapted from `samples/SoundAndPicture/frontend/.cargo/config.toml`, a generated file:

```toml
# Written by CodeBrix.WebPlatform.FrontendBuilder when the frontend is materialized.
# Build output: never edit it and do not commit it; it is rewritten from the build program's
# options (PlatformFrontendOptions.CrateMode) every time.
#
# CrateMode.PlatformCratesOnly: every crate comes from the vendored folder (the platform's crates
# and those of the crate bundles the build program registered) and cargo never uses the network.
# A crate that is not in that folder is an error; to add crates of the application's own, switch
# the build program to CrateMode.ApplicationAddsCrates.
[source.crates-io]
replace-with = "codebrix-webplatform-crates"

[source.codebrix-webplatform-crates]
directory = "platform/vendor"

[net]
offline = true

# The platform's shared crate by NAME: a path crate of the application's own that names
# codebrix-webplatform or codebrix-webplatform-types by version gets this frontend's own copy, the
# crate the frontend compiles in, so that their types are the same.
[patch.crates-io]
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
codebrix-webplatform-types = { path = "platform/codebrix-webplatform/types" }
```

Notice the patch table at the end. It is what lets a path crate of your own, shared by several frontends, name the shared crate by name with any version and still get each frontend's own copy, so their types are the same. A cargo setting of your own belongs in a `.cargo/config.toml` in a folder ABOVE the frontend; cargo reads both.

The platform's web-sys has its additive newer declarations released: a declaration that hides behind web-sys's global unstable switch is available behind its ordinary cargo feature. Name the feature in `Cargo.toml` as for any web-sys feature, and never set `--cfg=web_sys_unstable_apis` - it is not needed and it would switch some stable forms to their replacements. The AGENT-README's section WEB-SYS: THE RELEASED DECLARATIONS lists what stays hidden.

### The frontend's Cargo.lock

Each frontend's `Cargo.lock` is the application's own and is committed. The first materialize writes the platform's lock file as the starting point, with a MARKER LINE as its third line. This is the head of one, from [samples/ApplicationSplitter/frontends/sales/Cargo.lock](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/Cargo.lock):

```toml
# This file is automatically @generated by Cargo.
# It is not intended for manual editing.
# CodeBrix.WebPlatform keeps this file in step with the platform's crates. Remove this line to manage the file yourself.
version = 4
```

While the marker is there, materialize runs `cargo update --offline -p <crate>` for exactly the entries a package upgrade made stale, and nothing else; commit what it changed. Remove the line and the file is yours: the build never changes it, reports a stale entry with the exact command to run, and refuses to start dx until you have run it.

> [!IMPORTANT]
> Never MOVE the marker line. cargo keeps a comment on the third line, but deletes one at the end of the file. Removing it is how you take the file over; putting it back as the third line hands it to the platform again.

## Crate bundles from add-in packages

A crate bundle is a set of Rust crates that a NuGet package brings to the frontend, beside the platform's own - the way [WebGpu](add-ins/WebGpu.md), [Audio](add-ins/Audio.md) and the other add-ins with a Rust half deliver it. The build program references the package, and makes the package's ONE registration call before anything is materialized. Nothing registers itself: a package that is only referenced adds no crate. This is from [samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs):

```csharp
        // The crate bundles: registered BEFORE anything is materialized, or the frontend's dependencies on
        // codebrix-webgpu, codebrix-webgpu-graphics and codebrix-audio are "no matching package". The order does not
        // matter; crates two bundles both carry (the browser binding crates) are written once.
        GraphicsCrates.Register();
        AudioCrates.Register();
```

Notice that `GraphicsCrates.Register()` covers two bundles: it registers the WebGpu package's bundle first, so the graphics package's one call brings both. The project file references the packages that carry the bundles beside the FrontendBuilder; this is adapted from [SoundAndPicture.BuildFrontend.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/SoundAndPicture.BuildFrontend.csproj), with the package identifiers replaced by the libraries' names:

```xml
  <ItemGroup>
    <PackageReference Include="(the FrontendBuilder package)" Version="$(WebPlatformPackageVersion)" />
    <!--
      The graphics crate codebrix-webgpu-graphics as a crate bundle, and through its dependency the WebGpu package's
      bundle (wgpu, glam and the canvas host codebrix-webgpu): the packages copy webgpu-graphics-crates/ and
      webgpu-crates/ beside this program, and Program registers them (GraphicsCrates.Register registers the WebGpu
      bundle first).
    -->
    <PackageReference Include="(the CodeBrix.WebPlatform.WebGpu.Graphics package)" Version="$(WebGpuPackageVersion)" />
    <!--
      The audio crates (codebrix-audio, lewton, ogg and the browser binding crates at the platform's versions) as a
      crate bundle: the package copies audio-crates/ beside this program, and Program registers the bundle.
    -->
    <PackageReference Include="(the CodeBrix.WebPlatform.Audio package)" Version="$(AudioPackageVersion)" />
  </ItemGroup>
```

Notice the three version properties: one per package family. Each add-in family pins CodeBrix.WebPlatform.Core exactly, so its version must be one built against the same platform release as your FrontendBuilder.

Materialize reports what each bundle brought. Printing it after every materialize is the first thing to look at when a crate is missing or a clash is reported:

```csharp
    private static async Task MaterializeAsync(PlatformFrontend frontend, CancellationToken cancellationToken)
    {
        var materialized = await frontend.MaterializeAsync(cancellationToken);
        // What each crate bundle brought: the crates it added to the vendor folder, and the ones the platform (or an
        // earlier bundle) already carried identically, of which one copy is kept.
        foreach (var bundle in materialized.CrateBundles)
        {
            Console.WriteLine($"  crate bundle \"{bundle.Name}\" from {bundle.Origin}: {bundle.AddedCrates.Count} crates added, {bundle.SharedCrates.Count} shared");
            Console.WriteLine("    added:  " + string.Join(", ", bundle.AddedCrates));
            Console.WriteLine("    shared: " + string.Join(", ", bundle.SharedCrates));
        }
    }
```

That method is from the same [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs). Notice that `generate`, `build`, `run` and `serve` all go through it, so every command shows the bundles.

THE STRICT RULE. A crate is identified by its name and version; the same name and version must have the same content wherever it comes from, and ONE copy is written however many bundles carry it. A bundle must not bring a version of a crate that the platform or another bundle carries in a different version. On a violation NOTHING is written, and one `FrontendBuildException` lists every such crate with the versions and the packages. The answer is to use versions of those packages built against the same platform release, or to leave one of them out.

After moving to a new add-in package whose crate version did not change, remove `frontend/target/` (or at least that crate's entries) before building: cargo keeps its compiled copy of a vendored crate whose version and path are unchanged.

### Sharing Rust code between frontends

Several frontend applications that share code of their own - a palette, components, page parts - keep it in a local path crate beside them, which each frontend names in its `Cargo.toml`:

```text
    frontends/
        shared/      Cargo.toml, src/      the application's own crate
        home/        Cargo.toml:  shared = { path = "../shared" }
        sales/       Cargo.toml:  shared = { path = "../shared" }
```

It works in the default crate mode provided its own dependencies are all in the vendored set. It names the platform's shared crate BY NAME, never by path, so each frontend's patch table gives it that frontend's copy:

```toml
        # shared/Cargo.toml
        [dependencies]
        codebrix-webplatform = "*"
```

Tailwind does not see class names in a folder outside the frontend, so each frontend that uses the path crate adds an `@source` line to its `tailwind.css`, with the path relative to `tailwind.css`:

```css
        @import "tailwindcss";
        @source "../shared/src";
```

Both of those come from the AGENT-README's section SHARING RUST CODE BETWEEN FRONTENDS. The path crate is your folder: the library writes nothing into it, and you commit it. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) shows it in an application split into several.

## What is build output

Every folder the build writes is build output - never edited, never committed - and every one of them ignores itself in git.

| Folder | What wrote it |
| --- | --- |
| `<frontend>/src/generated/` | The generated client code |
| `<frontend>/platform/codebrix-webplatform/` | The shared Rust crate |
| `<first frontend>/platform/vendor/` | The platform's and the bundles' crates |
| `<frontend>/.cargo/` | The cargo configuration |
| `<frontend>/target/` | cargo's and dx's output (dx's data in `target/dx-home`) |
| `<frontend>/assets/generated/` | The generated Tailwind stylesheet |
| `<backend project>/frontend-built/` | The built site, its compressed copies, the manifest and the notices |

The library writes a `.gitignore` into each of those folders - a header saying what wrote it, then the single line `*`, which ignores the `.gitignore` too - whenever it is missing or differs. This one is adapted from `samples/WorkSite/frontend/src/generated/.gitignore`:

```text
# Written by CodeBrix.WebPlatform.BackendMapper: this folder is generated code (build output).
# Git ignores everything in it, this file included. Never edit or commit what is here; it is
# generated again from the backend, and this file is written again when it is missing.
*
```

Notice the consequence: an application needs NO ignore rules for any of those folders. Its own ignore rules cover only what is its own - in WorkSite, the secrets file `.env` and the build program's `artifacts/` folder. Tailwind honors the same files, so it never reads class names out of build output.

WHAT THE APPLICATION COMMITS, per frontend: `Cargo.toml`, `Cargo.lock`, its own `src/` (everything but `src/generated/`), `tailwind.css`, `Dioxus.toml`, `index.html` and its own assets (everything in `assets/` but `assets/generated/`). And the backend project with its `wwwroot/` files, the build program, the contract projects, and any path crate the frontends share. The library never writes into a folder you own - not the frontend folder itself, not `src/`, `assets/` or `platform/`, not `wwwroot/`, not a path crate.

A repository that committed one of those folders before it ignored itself keeps tracking what is committed. Untrack it once and commit the change; the folder's own `.gitignore` keeps it out afterwards. The AGENT-README's command:

```bash
git rm -r --cached frontend/target backend/MyApp.Api/frontend-built
```

Notice `--cached`: it removes the files from git only; the folders stay on disk.

## Pitfalls

- **A fresh clone does not compile.** Until `generate` has run, the generated code, the shared crate, the vendored crates, the cargo configuration and the generated stylesheet do not exist. Clone, `generate`, `cargo check`.
- **A contract change does not reach the frontend.** Run `generate` after changing a controller, hub or contract class, then fix what the Rust compiler reports. Materialize refuses an undeclared contract and lists every gap.
- **The backend serves an old site.** It reads the manifest once at start-up: restart it after building the frontend. After a `build`, build the backend again before starting it with `--no-build`, because its output folder carries a copy of `frontend-built/`.
- **A publish ships the previous frontend.** Build the frontend before publishing the backend; what is copied is what `frontend-built/` holds at that moment.
- **A file written into frontend-built/ disappears.** A full build removes anything it did not write. Write your own files (the notices) with `WriteBuiltFile` after every build, and never into `wwwroot/`.
- **"no matching package" for an add-in's crate.** The bundle was not registered, or was registered after `MaterializeAsync`. Make the package's one registration call first.
- **A version conflict between add-in packages.** Each add-in family pins Core exactly; choose versions built against the same platform release as your FrontendBuilder.
- **The Tailwind files moved.** Never set `tailwind_input` or `tailwind_output` in `Dioxus.toml`; their places are fixed.
- **The hubs answer 403 under serve.** List the development server's origin in `AdditionalHubOrigins`, in Development only.
- **A build program copied without its folders.** `frontend-crates/`, `frontend-tools/`, `tailwind/` and `wasm-opt/` must sit beside it.
- **The marker line moved.** Leave the third line of each `Cargo.lock` where it is.

[16 - Troubleshooting](16-troubleshooting.md) has the full list by symptom, and the recipes behind this chapter - each with its source file - are in [BLUEPRINTS-ProjectLayoutAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md).

## Checklist

- [ ] The application folder holds one solution with the backend, its libraries, the build program in `/Build/` and every test project in `/Tests/`
- [ ] A `global.json` at the repository root pins an installed .NET 10 SDK
- [ ] The backend references the Backend package, sets `StaticWebAssetsEnabled` to false, and names nothing for `frontend-built/`
- [ ] Every class that crosses the wire is in a contract library that references Core; everything only the server sees stays out of it
- [ ] The backend, the contract libraries and the build program name one platform version, and every add-in family pins the same one
- [ ] The build program references FrontendBuilder and the five host-tools packages, each on its own platform
- [ ] The build program keeps its `PlatformFrontendOptions` in one method, finds the application by its solution file, and exits 0, 1 or 2
- [ ] Every crate bundle is registered before `MaterializeAsync`
- [ ] Each frontend's `Cargo.toml` names the shared crate by path, `dioxus` with `default-features = false`, and a `devtools` feature listed in `ServeFeatures`
- [ ] No `Dioxus.toml` sets `tailwind_input` or `tailwind_output`
- [ ] `index.html` has no script tag and no inline style
- [ ] Each frontend's `Cargo.lock` is committed with the marker line as its third line
- [ ] Nothing the build writes is committed, and no ignore rule for those folders is written by hand
- [ ] The frontend is built before the backend is built for release or published

---

**Where to go next**

- [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) - the next chapter: what materialize reads from the backend and what it writes
- [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) - release builds, the size report and the container deployment the build program drives
- [Styling add-in](add-ins/Styling.md) and [WasmShrink add-in](add-ins/WasmShrink.md) - the packaged Tailwind and wasm-opt the build program runs
- [CodeBrix.WebPlatform on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - the samples, the AGENT-README and the blueprints
