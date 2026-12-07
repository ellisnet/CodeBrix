<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Your first web application</sub>

# Your first web application

**By the end of this chapter you will have a CodeBrix.WebPlatform web application on disk, built by its own build program, served by its own backend, and open in your browser - and you will have grown it with a REST action that the Rust frontend calls through the client code generated from the C# backend, a second page, a style of your own and the development server.** Every file is given in the order you create it, each followed by what to notice. Follow the steps top to bottom with a terminal open; nothing depends on a step you have not done yet. A coding agent can follow the page the same way.

CodeBrix.WebPlatform is C#/.NET on the backend and Rust compiled to WebAssembly on the frontend, with as little JavaScript as possible. Avoiding JavaScript in the frontend is a goal of the framework: the only JavaScript in a platform application is the glue the Rust toolchain generates to connect WebAssembly to the browser, and your application writes none. Node.js is not required, not recommended and not supported as the backend - the CodeBrix.WebPlatform web application framework is explicitly designed to be a no-Node.js framework. The backend is an ordinary ASP.NET Core application, the build is a small .NET program, and the frontend toolchain - the Dioxus build tool, wasm-bindgen, wasm-opt and the standalone Tailwind program - arrives in NuGet packages. Nothing in the platform uses, needs or talks to Node.js.

## What you will have at the end

A platform application is three things that work together, each in a folder of its own:

| Part | What it is | Written in |
| --- | --- | --- |
| The backend | An ASP.NET Core project that serves REST controllers (and, later, SignalR hubs), serves the built frontend, and renders no UI | C# |
| The frontend | A Rust crate that the build compiles to WebAssembly; the browser runs it as the page | Rust, with Dioxus |
| The build program | A small .NET console program that checks the machine, reads the backend, writes the generated client code into the frontend, and builds the frontend into the backend's folder | C# |

```mermaid
flowchart LR
  B[Backend project] -->|read by| P[Build program]
  P -->|writes generated client| F[Frontend crate]
  P -->|builds with dx| W[WebAssembly site]
  W -->|copied into| FB[frontend-built folder]
  FB -->|served by| B
  B -->|page and API| BR[Browser]
```

The arrow that matters most is the first one. Nobody writes a contract document and nobody writes the frontend's API client by hand: the backend's controllers ARE the contract, and on every build the build program reads the compiled backend and writes the typed Rust client from it. When you add an action to a controller, the next build gives the frontend a Rust function that calls it.

## Words you will meet

Each of these is explained again where it first matters; this table is here to come back to.

| Term | What it means here |
| --- | --- |
| WebAssembly | A compact binary program format that every current browser runs inside the page. Your Rust frontend is compiled to one WebAssembly file (`.wasm`) that the browser downloads and runs. |
| Rust, cargo | The language the frontend is written in, and its build tool. `cargo check`, `cargo test` and `cargo build` work in the frontend folder once the build program has prepared it. |
| Crate | Rust's unit of code: a folder with a `Cargo.toml` and source files. The frontend is a crate; the code it uses comes from other crates. |
| Dioxus, dx | The Rust interface library the frontend is written with (components written in `rsx!`, signals, a router), and its build tool `dx`, which turns the crate into a servable site. dx comes prebuilt in a NuGet package. |
| The build program | Your small .NET console program under `build/`. It references the FrontendBuilder package and calls its steps: check the machine, materialize, build, serve. |
| Materialize | The build program's step that writes everything the frontend needs and does not write itself: the generated client code, the shared crate, the platform's crates and the cargo configuration. After it, plain cargo works in the frontend folder, offline. |
| The generated client | The Rust code in `frontend/src/generated/` that the build writes from the compiled backend: a struct per contract class, a function per REST action, and the one set-up call. It is build output: never edit it. |
| The shared crate | `codebrix-webplatform`, a crate of code every platform frontend compiles in: the REST transport, the SignalR client, the error type, browser helpers. It travels inside the FrontendBuilder package and is written into the frontend by materialize. |
| The platform's crates | Every crate a platform frontend may use without adding crates of its own (Dioxus and the browser bindings among them). They come with the FrontendBuilder package, so the frontend builds offline. |
| Host-tools package | The NuGet package that carries the prebuilt dx and wasm-bindgen programs for one build machine, and brings the standalone Tailwind program through its Styling dependency. |
| `frontend-built/` | The folder inside the backend project that the build fills with the built site. The backend serves it. It is build output. |

## What you need

Install these, and nothing else. The build program checks all of them, says what is missing and how to fix it, and installs nothing itself.

- **The .NET SDK.** CodeBrix.WebPlatform requires .NET 10 or later (an LTS release); the libraries target `net10.0`.
- **Rust (rustup), with the WebAssembly target.** Install Rust with rustup, at the platform's minimum Rust version or later (`FrontendRequirements.MinimumRustVersion` holds it, and the check says when yours is older), then add the target the browser build compiles for:

  ```bash
  rustup target add wasm32-unknown-unknown
  ```

- **The system linker Rust asks for when it is installed.** Rust links build scripts and macros for the build machine itself: build-essential on Linux, the Xcode Command Line Tools on macOS, the Visual Studio Build Tools' "Desktop development with C++" on Windows. Nothing in the platform compiles C code.

Everything else arrives with the NuGet packages: dx and wasm-bindgen in the host-tools package, wasm-opt in [CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever), the standalone Tailwind program in the Styling package of your machine, and the platform's crates in the FrontendBuilder package. You do not install Tailwind, a C compiler or Node.js, and the platform's crates need no network access.

The build machine must be one of the five the host-tools packages are made for: Linux x64, Linux ARM64, Windows x64, macOS on Apple Silicon, or macOS on Intel. That is the machine that BUILDS the frontend; the server the site is later deployed to can be anything that runs ASP.NET Core.

## The files you are about to create

Replace `MyApp` with your application's name throughout. The paths below are the ones the AGENT-README's complete examples use, and the sample applications are laid out the same way:

```text
MyApp/                              the application folder; run every command from here
  global.json                       pins the .NET SDK
  THIRD-PARTY-NOTICES.txt           your application's own notices
  backend/
    MyApp.Api/
      MyApp.Api.csproj              the ASP.NET Core project
      Program.cs                    the two platform calls
      WireDeclarations.cs           what the backend declares about itself
  build/
    MyApp.BuildFrontend/
      MyApp.BuildFrontend.csproj    the build program's project
      Program.cs                    check, materialize, build
  frontend/
    Cargo.toml                      the frontend crate
    Dioxus.toml                     dx's settings: the page title
    index.html                      the host page dx builds around the WebAssembly
    tailwind.css                    the stylesheet input
    assets/
      favicon.ico                   the site icon
    src/
      main.rs                       the root component, the router, the first page
```

That is the whole application: two .NET projects, one Rust crate, and four small files around them. The build writes more folders into `frontend/` and `backend/MyApp.Api/` the first time it runs; Step 6 shows them.

## Step 1 - Create the application folder and pin the SDK

```bash
mkdir -p MyApp/backend/MyApp.Api MyApp/build/MyApp.BuildFrontend MyApp/frontend/src MyApp/frontend/assets
cd MyApp
dotnet --list-sdks
```

The application's folder needs a `global.json` at its root that pins the .NET SDK the projects are built with; without it the newest SDK on the machine is used. Create `global.json` with this content, putting the version of a .NET 10 SDK from the `dotnet --list-sdks` output in place of the placeholder:

```json
{
  "sdk": { "version": "<an installed .NET 10 SDK>",
           "rollForward": "latestFeature" }
}
```

`"rollForward": "latestFeature"` accepts later .NET 10 SDKs too. The same file matters later if you start an application from a copy of one of the repository's samples: the samples build with the `global.json` at the repository's root, which is not copied with them.

## Step 2 - Create the backend project

The backend is an ordinary ASP.NET Core project that references one platform package, [CodeBrix.WebPlatform.Backend.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Backend.ApacheLicenseForever), which brings [CodeBrix.WebPlatform.Core.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Core.ApacheLicenseForever) with it. Note that the package IDs carry the `.ApacheLicenseForever` suffix; there is no package named plain `CodeBrix.WebPlatform.Backend`. The assembly and root namespace is `CodeBrix.WebPlatform.Backend`.

### The project file

Create `backend/MyApp.Api/MyApp.Api.csproj`. This is the smallest backend project the AGENT-README gives:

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

Two things to notice. It is a `Microsoft.NET.Sdk.Web` project - an ordinary web project - and nothing in it names a frontend application. And its project folder is the folder the build program builds into: the built site lands in `backend/MyApp.Api/frontend-built/`, which the Backend package serves and carries into the build and publish output by itself, so the project file names nothing for it.

Every sample backend adds a few properties to that `PropertyGroup`. This is the ApplicationSplitter sample's, from [ApplicationSplitter.Api.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/ApplicationSplitter.Api.csproj), with its own name and version lines left out:

```xml
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>disable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <!--
      The built frontend applications are in frontend-built/ beside this file (build output: the
      build program writes them there, and the folder ignores itself in git). The Backend package
      serves them as plain files and carries the folder into the build and publish output. The
      SDK's static-web-assets layer is switched off so that a development or test host serves
      exactly those files and nothing else from this project folder.
    -->
    <StaticWebAssetsEnabled>false</StaticWebAssetsEnabled>
  </PropertyGroup>
```

Use it in place of the minimal `PropertyGroup`. `StaticWebAssetsEnabled` set to false is the one setting worth knowing: it makes a development or test host serve exactly the built files and nothing else from the project folder. `Nullable` and `ImplicitUsings` off are the family's .NET conventions, and the files below are written for them - they spell out every `using`, and the contract classes you write later never put `?` on a string property.

### What the backend declares about itself

Every request that changes state (anything but GET and HEAD) must carry an `X-Requested-With` header with your application's value, or the Backend package refuses it. You declare that value - the request marker - once, as an assembly attribute in a file of its own. Create `backend/MyApp.Api/WireDeclarations.cs`, adapted from the WorkSite sample's [WireDeclarations.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/WireDeclarations.cs) with the AGENT-README's example value:

```csharp
using CodeBrix.WebPlatform.Core.Mapping;

[assembly: WireRequestMarker("MyApp")]
```

Nobody types the value anywhere else. The build reads it into the generated client code, which sends it on every state-changing request, and `UsePlatformBackend` reads it back from the backend's assembly for its check - so the two can never drift apart. A backend where nothing needs sign-in, like this one, declares a marker all the same: without it, and with the check left on (the default), `UsePlatformBackend` throws at start-up. A valid value is visible ASCII with single spaces, at most 100 characters.

### Program.cs: the two platform calls

Create `backend/MyApp.Api/Program.cs`. This is the AGENT-README's complete example 2, "The backend's Program.cs (the two Backend calls)", with the lines for sign-in and the hub left out - the same shape as the SoundAndPicture sample's backend, which has neither:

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
        app.MapControllers();
        app.Run();
    }
}
```

This file is the whole of the platform's footprint on the backend: one services call and one pipeline call. Five things to notice.

`AddPlatformBackend` registers the platform's options and MVC settings - the standard error body for a request that cannot be read, among them. Its order relative to `AddControllers()` does not matter.

`UsePlatformBackend` adds the platform's part of the pipeline: the security headers, the standard error bodies for answers the framework writes by itself, the X-Requested-With check on every state-changing request below `/api`, the Origin check on every request below `/api/hubs`, and the serving of the built frontend from `frontend-built/`. A frontend application without a name is served at the site root, and every path the API does not answer goes to its `index.html`, so a deep link into the frontend reaches its router instead of a server 404. Each piece is on by default and each can be switched off in the options.

The order is fixed. Whatever must touch every answer (`UseHsts` outside Development) goes BEFORE `UsePlatformBackend`. Everything of your own goes AFTER it, starting with your own `app.UseRouting()`. Call `UseRouting` yourself: without it routing goes to the very start of the pipeline, and a controller would then win over a served file at the same address. When the application grows sign-in, the order after the platform's call is routing, rate limiter, authentication, authorization, controllers, hubs.

The Content-Security-Policy is the one a platform site needs. `'wasm-unsafe-eval'` is what lets the browser compile WebAssembly, and nothing else of a platform frontend needs more. The platform sends exactly the policy you give and none by default. `style-src 'self'` means no inline styles anywhere - every look comes from the generated stylesheet (Step 11).

`Program` is `public partial`, with its constant public, so a test host can name it later. `AddSignalR()` is there for the hubs you may add later and costs nothing until then.

> [!IMPORTANT]
> If your backend's root namespace ends in `.WebApplication` (`MyApp.WebApplication`), the plain name `WebApplication` in its files means that namespace, not ASP.NET Core's type, and `WebApplication.CreateBuilder(args)` does not compile. Spell the type out there: `Microsoft.AspNetCore.Builder.WebApplication.CreateBuilder(args)`. The `MyApp.Api` name used on this page avoids the problem.

## Step 3 - Create the build program

The build program is the piece that makes everything else work. It is a small .NET console program beside the application that calls one library, the FrontendBuilder, to check the machine, read the backend, write the generated code and the crates into the frontend, and build or serve the site - the same way on Windows, macOS and Linux, with no shell scripts. It is used while the application is built and is not part of the built application.

### The project file

Create `build/MyApp.BuildFrontend/MyApp.BuildFrontend.csproj`. This is the AGENT-README's minimum build program, shown for a Linux x64 machine:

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

The first reference, [CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever), is the library. It brings the BackendMapper (which reads the compiled backend), the WasmShrink package (wasm-opt), the libgit2 library dx needs to start, and the Rust tooling detection, and copies the platform's crates beside the program. `RollForward` lets the build program run on a newer .NET than it was built for.

The second reference is the host-tools package of the machine that BUILDS and runs the build program - not of the server the site is deployed to. Change it for your machine:

| Build machine | Host-tools package |
| --- | --- |
| Linux x64 | [CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever) |
| Linux ARM64 | [CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever) |
| Windows x64 | [CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever) |
| macOS, Apple Silicon | [CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever) |
| macOS, Intel | [CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever) |

Each host-tools package copies its programs beside the build program as `frontend-tools/<rid>/dx` and `frontend-tools/<rid>/wasm-bindgen`, and depends on the Styling package of the same platform (for Linux x64, [CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever)), which copies the standalone Tailwind program beside them as `tailwind/<rid>/tailwindcss`. That is why nothing is installed for them, and why a Tailwind installed on the machine is never used.

A build program that is built on more than one kind of machine names all five, each only on its own platform, so that it restores everywhere. The AGENT-README gives the form for Linux x64:

```xml
<ItemGroup Condition="$([MSBuild]::IsOSPlatform('Linux')) And
    '$([System.Runtime.InteropServices.RuntimeInformation]::ProcessArchitecture)' == 'X64'">
  <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever" />
</ItemGroup>
```

and "the same with 'Linux' / 'Arm64' -> LinuxArm64, 'Windows' / 'X64' -> WindowsX64, 'OSX' / 'Arm64' -> MacOSArm64, 'OSX' / 'X64' -> MacOSX64". Every sample's build program project names all five this way; [WorkSite.BuildFrontend.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/WorkSite.BuildFrontend.csproj) is one to copy from.

Use the same version for the FrontendBuilder and the host-tools package (they are published together), and the same release for the backend's Backend package. The backend reads the manifest the frontend build writes, and the generated code is written against Core's attributes. The samples keep one MSBuild property per project file, `WebPlatformPackageVersion`, and point every platform reference at it.

### Program.cs: check, materialize, build

Create `build/MyApp.BuildFrontend/Program.cs`. This is the AGENT-README's complete example 3, "The build program (builds the frontend)", in full:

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

The options object is the whole description of your frontend for the platform, and the rest is three steps in a fixed order. Read it as a list of what will happen when you run it.

- **`PlatformFrontendOptions`.** `FrontendDirectory` is the frontend crate's folder; with no `ApplicationName`, its application has no name and is served at the site root. `BackendProjectPath` is the backend's project file, which the materialize step builds in Release so its contract can be read. `ServeFeatures` names the frontend's `devtools` cargo feature, which the development server switches on for hot reload (Step 12) and a build never does. `Output` receives the progress lines. The paths are relative, so run the program from the application folder.
- **Step 1, `CheckPrerequisitesAsync`.** It probes the machine and NEVER throws for something missing. The report has one item per prerequisite - Rust, Tailwind, wasm-opt, the host tools, libgit2 - each printing as a ready-made line with its status, `OK`, `NOTE` or `MISSING`, and for `MISSING` a sentence that says how to fix it. `IsReady` is false when anything is missing, and the program stops with exit code 1 before any slow work.
- **Step 2, `MaterializeAsync`.** It builds the backend, reads its contract, and writes everything the frontend needs and does not write itself (Step 6 lists it).
- **Step 3, `BuildAsync`.** It runs dx to build the Release site, shrunk by wasm-opt, and copies it into `backend/MyApp.Api/frontend-built/` with Brotli and gzip copies of the built files. Its folder argument is the backend PROJECT folder; the library appends `frontend-built` itself.
- **The notices.** `WriteBuiltFile` writes `THIRD-PARTY-NOTICES.txt` into `frontend-built/`: your own notices file, then the notices of the third-party code the platform compiles into the site. The Backend package serves it at `/THIRD-PARTY-NOTICES.txt`. A full build removes what it did not write itself, so the file is written again after every build.
- **Failures.** Every failure of a step is a `FrontendBuildException` whose message says what failed and what to do. Ctrl+C cancels the token every step takes.

The commented line near the end is the development server: Step 12 uses it.

### Your own notices file

The build program reads `THIRD-PARTY-NOTICES.txt` from the application folder, so create it there. It holds your application's own notices - for crates you add, fonts you ship and anything else of your own - and the platform's notices are appended after it. Your first application adds nothing of its own, so the file can start empty; `File.ReadAllText` then reads an empty string.

```bash
touch THIRD-PARTY-NOTICES.txt
```

(On Windows, create the folders of Step 1 and this empty file in your editor or file manager; every other command on this page is the same on all three operating systems.)

### A solution file

The two .NET projects build and run from their own project files, so a solution file is for your editor and for `dotnet build` and `dotnet test --solution` across both. Create one and add the projects:

```bash
dotnet new sln -n MyApp
dotnet sln add backend/MyApp.Api/MyApp.Api.csproj
dotnet sln add build/MyApp.BuildFrontend/MyApp.BuildFrontend.csproj
```

The Rust frontend is not in it. The samples put the build program in a `/Build/` solution folder and every test project in `/Tests/`; this is the WorkSite sample's [WorkSite.slnx](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/WorkSite.slnx), which shows the shape a grown application reaches:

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

## Step 4 - Create the frontend crate

The frontend is a Rust crate: a folder with a `Cargo.toml` that describes it and a `src/` folder with its code. Around it sit three small files of dx's and yours - `Dioxus.toml`, `index.html` and `tailwind.css` - and an icon. You write five files here; the build writes the rest.

### Cargo.toml

Create `frontend/Cargo.toml`. This is adapted from the WorkSite sample's [frontend/Cargo.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/Cargo.toml), as the blueprints give it:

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

Make two changes before you save it. Give the `[package]` your own `name` and `description` (and the license of your choice). And replace the elided `=...` in the `dioxus` line with the exact version the platform's crates carry, copied from the `dioxus` line of the sample's [Cargo.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/Cargo.toml) - the samples build on the published packages, and the application's own `Cargo.toml` is the source of truth for the version.

What to notice, line by line:

- **`codebrix-webplatform`** is the shared crate, named by PATH. That folder does not exist yet: the materialize step writes it into `platform/codebrix-webplatform`, and the generated client code uses it.
- **`dioxus`** is pinned with `=` to the exact version the platform's crates are built against, with `default-features = false` and only the features the application uses. `document` gives `document::Stylesheet` and its siblings (every frontend needs it for the stylesheet), `router` gives the router, `mounted` gives `onmounted`, `asset` gives `asset!()`.
- **`serde` and `serde_json`** are the JSON crates the generated models are written with.
- **`web-sys`** is the Rust browser bindings. The shared crate switches on the features its own code needs; name only the ones YOUR code uses.
- **`[features] devtools`** exists only for hot reload under the development server. It must never be enabled for a build that ships, and the build program's `ServeFeatures` is what switches it on, for `serve` only.
- **`[profile.release]`** optimizes for size. There is no `strip`: wasm-bindgen needs the custom sections the linker writes, and wasm-opt shrinks the file afterwards.

Every crate named here is among the platform's crates, so the frontend builds offline from them. A crate that is not among them is refused until you switch the build program's crate mode (see "What went wrong" below).

### Dioxus.toml

Create `frontend/Dioxus.toml`. This is the SoundAndPicture sample's [Dioxus.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/Dioxus.toml); give `name` and `title` your own values:

```toml
# Settings for `dx` (the Dioxus build tool). Only the page title is set here (it fills `{app_title}` in index.html).
[application]
name = "soundandpicture"

[web.app]
title = "SoundAndPicture"
```

It sets only the application name and the page title; everything else keeps dx's defaults. Never set `tailwind_input` or `tailwind_output` here: the platform's Tailwind paths are fixed, and the build refuses the setting.

### index.html

Create `frontend/index.html`, the host page dx builds around the WebAssembly. This is the SoundAndPicture sample's [index.html](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/index.html):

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

Keep it this small: everything else is done from Rust. `{app_title}` is filled from `Dioxus.toml`. The Tailwind classes on `html` and `body` make the page dark from the first paint, before the WebAssembly has started. The icon link names a fixed address, which works because `main.rs` declares that asset without a hash suffix. The `div` with the id `main` is where Dioxus mounts the application. There are no script tags, because the application writes no JavaScript, and no inline `style` attributes, because the site's Content-Security-Policy forbids them.

### tailwind.css

Create `frontend/tailwind.css`, the stylesheet input. This is the SoundAndPicture sample's [tailwind.css](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/tailwind.css), in full:

```css
@import "tailwindcss";
@source "./src/**/*.rs";
```

Tailwind is a stylesheet generator: you write its utility class names (`text-2xl`, `bg-slate-950`) in your Rust components, and it writes a stylesheet holding exactly the classes you used. The first line imports Tailwind; the `@source` line tells it to read your Rust files for class names. This file is yours and is committed. The generated stylesheet goes to `frontend/assets/generated/tailwind.css` - a fixed path, written by the build, never edited. You never install or run Tailwind yourself: the build program runs the packaged program. [The Styling add-in page](add-ins/Styling.md) has the details.

### The icon

`main.rs` names `assets/favicon.ico`, and the build fails when a named asset is missing. Put an icon of your own at `frontend/assets/favicon.ico`, or copy the one in the SoundAndPicture sample's [frontend/assets](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/SoundAndPicture/frontend/assets) folder.

### src/main.rs

Create `frontend/src/main.rs`. Every line of it comes from three sample files. The top - the modules, the two assets, `main` and the root component - is the sales application's [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/main.rs) in the ApplicationSplitter sample, with the modules and the self-check of that larger application left out. The route enum is the WorkSite sample's [routes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/routes.rs) cut down to its first route. The page is the PlotterDemo sample's start page from [shell.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/shell.rs), cut down to its heading:

```rust
mod generated;

use dioxus::prelude::*;

/// The stylesheet the platform generates with Tailwind (build output, in assets/generated/).
const TAILWIND_CSS: Asset = asset!("/assets/generated/tailwind.css");
/// The site icon (the CodeBrix icon as an .ico file). Served without a hash suffix, at the fixed
/// path `index.html` also links, so the browser finds it before the application has started.
const FAVICON: Asset = asset!("/assets/favicon.ico", AssetOptions::builder().with_hash_suffix(false));

fn main() {
    dioxus::launch(App);
}

#[component]
fn App() -> Element {
    // The platform's REST and SignalR clients, set up for this backend, on the first render.
    use_hook(generated::configure_platform);
    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        document::Link { rel: "icon", r#type: "image/x-icon", href: FAVICON }
        Router::<Route> {}
    }
}

#[derive(Clone, Debug, PartialEq, Routable)]
#[rustfmt::skip]
pub enum Route {
        #[route("/")]
        Home {},
}

#[component]
pub fn Home() -> Element {
    rsx! {
        h1 { id: "page-title", class: "text-2xl font-semibold", "PlotterDemo" }
    }
}
```

Put your own words in the heading in place of "PlotterDemo". Then read the file from the top; every part of it is one of the platform's conventions.

- **`mod generated;`** declares the generated client code, which the build writes into `src/generated/`. It does not exist until the materialize step has run, which is why the frontend does not compile with cargo or dx before then.
- **The two assets.** `asset!("/assets/generated/tailwind.css")` names the generated stylesheet - always that path, never `/assets/tailwind.css`. The icon is declared without a hash suffix so its address is the fixed one `index.html` links.
- **`main`** hands Dioxus the root component, `App`.
- **The one set-up call.** `use_hook(generated::configure_platform)` sets up the platform's REST and SignalR clients for this backend, once, on the first render, before any request. `configure_platform` is generated from the backend: it fills in the request marker you declared in `WireDeclarations.cs`. A backend where nothing needs sign-in gets a `configure_platform()` with no arguments; when the backend gains sign-in, the generated function gains two arguments - what the application does when a session is renewed or ends - and the compiler points at this one line.
- **The markup.** `document::Stylesheet` and `document::Link` put the stylesheet and the icon into the page's head; `Router::<Route>` renders the page the address names.
- **The route enum.** A Dioxus router is driven by one enum that derives `Routable`; each variant is a page, its `#[route]` attribute is the address, and a component of the same name renders it. `#[rustfmt::skip]` keeps the indentation that shows which routes a layout holds once you add one.
- **The page.** A component is a Rust function marked `#[component]` that returns `rsx!` markup. The `class` attribute holds Tailwind classes; the `@source` line in `tailwind.css` finds them here.

> [!WARNING]
> Never set the page title with Dioxus's `document::Title`: under the platform's Content-Security-Policy the browser refuses the script it runs and the title never changes. Use `codebrix_webplatform::browser::set_title(..)`, the shared crate's browser helper.

## Step 5 - Check the machine

From the application folder, run the build program:

```bash
dotnet run --project build/MyApp.BuildFrontend
```

`dotnet run` restores the packages (the host-tools package copies dx, wasm-bindgen and Tailwind beside the program, and the FrontendBuilder copies the platform's crates as `frontend-crates/platform-crates.zip`), builds the build program and starts it. The first thing it prints is the prerequisite report: one line per item, each starting with its status.

| Item | What it checks |
| --- | --- |
| Rust | `rustc` at the minimum version or later, with the WebAssembly target. A missing piece comes with the commands that install it. |
| Tailwind | The packaged program is beside the build program and reports its version. A Tailwind on PATH is never looked at; a missing one names the package to add. |
| WasmOpt | Where wasm-opt comes from: normally the WasmShrink package. |
| HostTools | dx and wasm-bindgen, or which host-tools package to add. |
| Libgit2 | The libgit2 library dx needs to start: it is prepared and dx is started once with it, so a passing check means dx really starts. |

When any line says `MISSING`, the program stops there with exit code 1. Fix what the line says - install Rust or its target, add the host-tools package the message names and rebuild - and run it again. The check installs nothing.

## Step 6 - Generate and build

When the check passes, the same run goes on to materialize and build. The first run is the slow one: it builds the backend in Release and compiles the platform's crates for the browser; later runs reuse cargo's compiled crates in `target/`.

**Materialize** does this, once for the whole application and then in the frontend folder:

1. Builds `backend/MyApp.Api/MyApp.Api.csproj` with `dotnet build -c Release`.
2. Reads the compiled backend with the BackendMapper - its metadata only; the backend is never run - and refuses a backend whose contract is not fully declared, listing every gap at once.
3. Writes the platform's crates into `frontend/platform/vendor/`.
4. Writes the generated client code into `frontend/src/generated/`. With no controllers yet, that is `mod.rs` (with the set-up call) and `models.rs`; `api.rs` appears with your first REST action, and `hubs.rs` with your first hub.
5. Writes the shared crate into `frontend/platform/codebrix-webplatform/`.
6. Writes the cargo configuration, `frontend/.cargo/config.toml`, which points cargo at the vendor folder and switches it to offline mode.
7. Writes `frontend/Cargo.lock` when there is none, as a starting point with the platform's versions and a marker line as its third line.
8. Runs the packaged Tailwind once to write `frontend/assets/generated/tailwind.css` when it is missing.

Only changed files are rewritten, so cargo does not rebuild for nothing.

**Build** then runs dx in the frontend folder - with the packaged Tailwind first on its PATH, its own data folder in `target/dx-home`, and the libgit2 library on its loader path - and:

- builds the Release site, shrunk by wasm-opt (a build fails when shrinking fails);
- copies it into `backend/MyApp.Api/frontend-built/`, with the manifest `codebrix-frontends.toml` that tells the backend what was built;
- writes Brotli (`.br`) and gzip (`.gz`) copies beside each compressible built file, once, at build time;
- prints the Rust compiler's warnings, if any, and a size line for each WebAssembly file, with the sizes of its compressed copies.

The program then writes the notices file and prints `Built N files.` with the number of files dx produced, and exits with code 0.

After this first run your application folder holds the build's own folders as well:

```text
frontend/src/generated/                 the generated client code
frontend/platform/codebrix-webplatform/ the shared Rust crate
frontend/platform/vendor/               the platform's crates
frontend/.cargo/                        the cargo configuration
frontend/target/                        cargo's and dx's output
frontend/assets/generated/              the generated Tailwind stylesheet
backend/MyApp.Api/frontend-built/       the built site
```

All of them are build output: never edit them and never commit them. Each holds a `.gitignore` of the platform's - a header saying what wrote it, then the single line `*` - so your application needs no ignore rules for any of them. What you commit is everything you wrote in Steps 1 to 4, plus `frontend/Cargo.lock`. The lock file is your own; its third line is the platform's marker line, which lets the build keep it in step when a package upgrade moves a platform crate. Commit what the build changes there, and never move the line.

From now on plain cargo works in the frontend folder, offline - and so does your editor's Rust support:

```bash
cd frontend
cargo check --target wasm32-unknown-unknown
cd ..
```

On a fresh clone the order is the same: clone, run the build program (or its materialize step), then cargo.

## Step 7 - Run the backend and open the page

Start the backend from the application folder:

```bash
dotnet run --project backend/MyApp.Api -- --environment Development --urls http://localhost:5210
```

That is the command the ApplicationSplitter sample's maintainer notes use for its backend, with your project's path. Open `http://localhost:5210/` in a browser.

What happens: at start-up `UsePlatformBackend` reads the manifest in `frontend-built/` - once - and serves the frontend application without a name at the site root. The browser asks for `index.html`, then the WebAssembly file; the backend answers with its Brotli or gzip copy when the browser accepts one. The WebAssembly starts, `App` makes the one set-up call, the router reads the address and renders `Home`, and your heading appears in the dark page `index.html` set up. Every answer carries the security headers and your Content-Security-Policy. Any other address below the site - `http://localhost:5210/anything` - also gets `index.html`, so the router decides what it shows; an unknown address below `/api` gets the platform's standard 404 error body instead.

That is the whole loop: you write C# in the backend and Rust in the frontend, run the build program, and start the backend.

The backend reads the manifest once, at start-up: after a new frontend build, restart the backend to serve it.

The rest of the chapter grows the application, one capability at a time.

## Step 8 - Add a first REST action

A REST action is a method on an ASP.NET Core controller. In a platform backend each action must say, in attributes, everything the BackendMapper needs to write the Rust function for it - because the mapper reads the compiled backend's metadata and cannot see anything your `Program.cs` configures at run time.

### The contract rules

| What | How you say it |
| --- | --- |
| A controller the mapper reads | `[ApiController]` on the class, and attribute routing only: `[Route("api/...")]` on the controller |
| The method and address | One HTTP method attribute with its route template per action: `[HttpGet]`, `[HttpPost("{id:int}/toggle")]`, `[HttpPut]`, `[HttpDelete]`, `[HttpPatch]` |
| Who may call it | `[Authorize]` or `[AllowAnonymous]` on the action or its controller; a global fallback policy cannot be seen and does not count |
| The success answer | `[ProducesResponseType(typeof(T), StatusCodes.Status200OK)]`, or a return type of `ActionResult<T>`, `T`, `Task<T>` or `ValueTask<T>`; `StatusCodes.Status204NoContent` for no body |
| What may be null | `[WireRequired]` on each contract class, `[WireOptional]` on the members that may be null |
| Error answers | Nothing: every error answer is the platform's standard error body |

The attributes `WireRequired` and `WireOptional` are the platform's, in `CodeBrix.WebPlatform.Core.Mapping`. A .NET reference type (a `string`, a class, a list) says nothing about whether it can be null, but the Rust code must hold either a value or an `Option` of one, so every reference-type property of the contract needs one of the two. The practical way is the AGENT-README's: `[WireRequired]` on the class, `[WireOptional]` on the few members that may be null. Its complete example 1 shows a contract class written that way:

```csharp
[WireRequired]
public sealed class Note
{
    public Guid Id { get; set; }
    public string Title { get; set; }
    [WireOptional]
    public string Body { get; set; }
    public DateOnly Day { get; set; }
}
```

`Id` and `Day` are value types and need neither attribute. `Title` is required because the class says so; `Body` becomes an `Option<String>` in Rust. A `DateOnly` becomes the shared crate's calendar date type. `[WireRequired]` is a promise the backend must keep: a required string that arrives as null makes the frontend report that the server sent an answer the page could not read.

### The controller

The smallest complete REST API among the samples is the ApplicationSplitter sample's admin controller: no sign-in, no database, a list of made-up accounts in memory, one GET that reads them and one POST that changes one. These are its key parts, from [AdminController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Controllers/AdminController.cs):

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

To add it to your backend, copy the whole of [AdminController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Controllers/AdminController.cs) into `backend/MyApp.Api/Controllers/`, and its contract class `TeamMember` from the sample's [Contracts](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Contracts) folder into `backend/MyApp.Api/Contracts/` (the samples keep one contract type per file there). Change their namespaces to your own. The files hold the `Members` list and the usings that the parts above leave out.

What to notice:

- **`[AllowAnonymous]` on the class** answers "who may call it" for every action at once. Every function the build generates for it is then open to everyone, with no session handling.
- **`ActionResult<T>` declares the success answer by itself**, so these actions need no `[ProducesResponseType]`. A collection type becomes a `Vec` in Rust. An action that returns plain `IActionResult` tells the mapper nothing and needs the attribute.
- **`return NotFound();` still produces the standard error body** below `/api`: the Backend package gives every bodiless 4xx answer one, so the page's error message is a sentence.
- **The POST changes state**, so it must carry the request marker. The generated client sends it; nothing in your page handles it.
- **The route constraint `:int`** is dropped from the generated address; the `id` travels in the path.

### The generated Rust

Run the build program again (Step 6). Materialize reads the new controller and writes `api.rs` into `frontend/src/generated/`, with one module per controller - named after the controller without "Controller", in snake_case - and one async function per action. This is what it writes for the two actions, adapted from the sample's generated `api.rs` (it is build output, shown here so you can see what the generator produces):

```rust
/// `ApplicationSplitter.Api.Controllers.AdminController`
pub mod admin {
    use super::*;

    /// `GET /api/admin/users` (open to everyone).
    pub async fn users() -> ApiResult<Vec<TeamMember>> {
        client::send_json(Method::GET, "/api/admin/users", None, Auth::Public).await
    }
```

```rust
    /// `POST /api/admin/users/{id}/toggle` (open to everyone).
    pub async fn toggle(id: i32) -> ApiResult<TeamMember> {
        client::send_json(Method::POST, &format!("/api/admin/users/{}/toggle", encode(&id.to_string())), None, Auth::Public).await
    }
```

The arguments are the route values in path order, then the body, then the query values; an `int` becomes an `i32` taken by value. Each function returns an `ApiResult<T>`: the decoded answer, or an `ApiError` whose `message()` is always a sentence fit to show. `TeamMember` is a generated struct in `models.rs`, with snake_case fields. Never edit these files: they are written again on every build. To change them, change the backend.

### Calling it from a component

A page reaches the generated functions through `crate::generated`. The README's example shows the shape of the imports and the call:

```rust
use crate::generated::api::notes;

let all = notes::list().await?; // Vec<Note>, or an ApiError that is always fit to show
```

For the admin controller the module is `crate::generated::api::admin` and the struct is `crate::generated::models::TeamMember`. The sample's users page keeps where the list is in a small enum, and loads it when the page opens, from [users.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/users.rs):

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

Read it as three moves. A **signal** (`use_signal`) is a value the component reads and writes; writing it renders the component again. `load` sets the list to `Loading`, then `spawn`s the GET and sets `Ready` with the list or `Failed` with the error's sentence; `use_hook(load)` runs it once, when the page first renders. `toggle` `spawn`s the POST for one row, marks that row busy, and writes the server's answer over the matching item through `accounts.write()` - so the list changes without a reload.

The rest of the page - the table that renders `Accounts::Ready`, the error panel with its retry, and the switch on each row - is in [users.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/users.rs), and the small interface components it uses are in the admin frontend's `src/components/` folder. Copy the page and those components into your frontend to see it run as the sample does.

For a page that only reads, `use_resource` is the shorter form; the sales application's overview page calls its generated function this way:

```rust
#[component]
pub fn Overview() -> Element {
    let mut summary = use_resource(|| async { sales::summary().await });
```

and renders by matching on `&*summary.read()`: `None` while the call is under way, `Some(Ok(..))` with the answer, `Some(Err(e))` with `e.message()`; `summary.restart()` runs the call again. Use `use_resource` for a list that is only read, and a signal of its own for a list the page also changes.

[04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) covers every attribute, model and error body in depth, and [05 - Endpoint kinds](05-endpoint-kinds.md) catalogs every kind of action the platform maps.

## Step 9 - Add a second page and a route

A page is a component plus a variant in the route enum. Pages that share a frame - a header with navigation - sit inside a layout: a component that renders `Outlet::<Route> {}` where the page goes, named on the routes with `#[layout(...)]`. This is the admin application's whole route enum, from [routes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/routes.rs), with the users page from Step 8 as its first route:

```rust
/// The pages, in the order of the navigation.
#[derive(Clone, Debug, PartialEq, Routable)]
#[rustfmt::skip]
pub enum Route {
    #[layout(AdminShell)]
        #[route("/")]
        Users {},
        #[route("/audit")]
        Audit {},
        #[route("/system")]
        System {},
        #[route("/settings")]
        Settings {},
}
```

And this is where the SoundAndPicture sample's layout puts the page, from its [layout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/layout.rs):

```rust
            main { class: "mx-auto max-w-5xl px-4 py-6", Outlet::<Route> {} }
```

To give your application its users page, add a variant named `Users` with a `#[route]` of its own beside `Home` in your enum - a new address such as `/users` - and put the `Users` component where the enum can see it. The variant's name is the component's name, and the router builds the address from the attribute.

Links inside the application go through the router's `Link`, which changes the page without reloading the WebAssembly. The WorkSite sample's not-found page links home this way:

```rust
                Link { to: Route::Home {}, class: BTN_PRIMARY, "Go to the home page" }
```

A link to your users page has the same shape with `Route::Users {}`. A link to ANOTHER frontend application of the same site is a plain anchor instead (`a { href: "/sales" }`), because moving between applications is a full page load.

Because the backend answers every address the API does not with the application's `index.html`, a visitor who opens `http://localhost:5210/users` directly, or reloads it, reaches the same page. [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) covers layouts, not-found pages, query strings and state.

## Step 10 - Give the frontend source a shape

One file is enough for a first page. As the frontend grows, the samples give `main.rs` the root component only and declare one module per role. The WorkSite sample's [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs) opens with this list:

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

`generated` is the build's client code; `routes` the route enum; `pages` one module per page; `layouts` the frames pages render in; `components` reusable interface pieces; `state` application-wide signals; `util` pure helpers with no browser or framework dependency, which `cargo test` runs on the build machine. Keep anything that decides something in a pure function there, and keep components thin. The family's Rust convention is a `//!` comment at the top of every module saying what it is, and no warnings from `cargo check --target wasm32-unknown-unknown`.

## Step 11 - Add a first style

Every look comes from Tailwind classes in the `class` attribute of your markup; the build generates the stylesheet from them. The site's Content-Security-Policy says `style-src 'self'`, so there are no inline styles - no `style` attribute, no `<style>` element - and a stylesheet or font from another site is refused. Anything a class cannot say goes into `tailwind.css`.

Tailwind reads your source files as text and generates a class only when its complete name appears somewhere. So keep whole class names in the source. The cleanest way is a named constant per look, as the ControlGallery sample's [ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/ui.rs) does:

```rust
/// The class of a button.
pub const BUTTON: &str = "rounded-md bg-sky-700 px-3 py-1 text-sm text-white hover:bg-sky-600 disabled:bg-slate-400";

/// The class of a text input.
pub const INPUT: &str = "rounded border border-slate-400 bg-white px-2 py-1 text-sm text-slate-900 dark:bg-slate-800 dark:text-slate-100";

/// The class of a read-out line.
pub const READOUT: &str = "font-mono text-sm";

/// The class of a link in a page's text.
pub const LINK: &str = "text-sky-800 underline dark:text-sky-300";
```

A constant goes into markup as the value of `class`, as the `Link` in Step 9 uses `BTN_PRIMARY`; interpolating a whole constant is fine too (`class: "{BUTTON} gallery-slide"`). What never works is a class name assembled at run time from fragments, such as `format!("bg-{colour}-600")`: the full name never appears in the source, so Tailwind never generates it and the element silently goes unstyled. When a look depends on state, write both whole lists, as the GraphicsDemo sample does:

```rust
    let canvas_class = if hidden() { "invisible absolute inset-0 block h-full w-full touch-none select-none" } else { "absolute inset-0 block h-full w-full touch-none select-none" };
```

Run the build program again and the new classes are in the generated stylesheet. Under the development server (next step) dx rewrites it each time it rebuilds. [09 - Components, forms and styling](09-components-forms-and-styling.md) covers themes, fonts and the design-system recipes.

## Step 12 - Use the development server for fast iteration

A full build takes a while. For working on pages, the development server rebuilds and hot-reloads the frontend as you edit. `ServeAsync` runs `dx serve` in the frontend folder with the same packaged tools and environment as a build, with the `ServeFeatures` from your options - here the `devtools` feature, which switches on hot reload - and returns dx's exit code when you stop it with Ctrl+C.

The build program you wrote names it in a comment. To serve instead of build, materialize and then return `ServeAsync`, as that comment says:

```csharp
            // for development instead:
            //     return await frontend.ServeAsync(stop.Token);
```

Always materialize before you serve, never during: neither `BuildAsync` nor `ServeAsync` materializes by itself. dx serves the page at `http://localhost:8080`.

The page's REST calls need the running backend. The development server passes `/api` on to it with a `[[web.proxy]]` table in the frontend's `Dioxus.toml`. This is the sales application's [Dioxus.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/Dioxus.toml) in the ApplicationSplitter sample, whose backend runs at the port you used in Step 7:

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

Add the `[[web.proxy]]` table to your own `Dioxus.toml`, and start the backend in a second terminal with the Step 7 command. The path of the backend address is the prefix that is passed on: `/api` and everything below it go to that host and port with their full path and query. REST calls work through the proxy as they are, the request marker included. A build ignores the table.

Three things the development server does differently from a build. It never splits the WebAssembly into pieces and never compresses anything, so look at a real build served by the backend to judge sizes. And a SignalR hub, once you add one, answers 403 `forbidden_origin` through the proxy, because the browser's origin is the development server's: list that origin in the backend's options, in Development only, and leave the Origin check on:

```csharp
builder.Services.AddPlatformBackend(options =>
{
    if (builder.Environment.IsDevelopment())
    {
        options.AdditionalHubOrigins.Add("http://localhost:8080");
    }
});
```

### Give the build program its commands

The samples' build programs all grow the same command line: `check`, `generate`, `build`, `run` and `serve`, so that one program does every job and nothing needs editing between them. The SoundAndPicture sample's usage text is the plainest summary, from its [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs):

```csharp
    private const string Usage = """
        Usage: dotnet run --project build/SoundAndPicture.BuildFrontend -- <command>

          check            say what this machine has and what it lacks for a build
          generate         write the generated client code, the shared crate and the crates (the
                           platform's, the graphics bundles' and the audio bundle's) into the frontend
                           (after this, plain cargo works there)
          build [--debug]  generate, then build the frontend into the backend project's
                           frontend-built folder
          run [--debug]    build, then start the backend (http://localhost:5240/)
          serve            generate, then run `dx serve` (hot reload)
        """;
```

When you want those commands, copy that whole file into `build/MyApp.BuildFrontend/Program.cs` and change its names to yours: the sample folder it looks for (`SoundAndPicture.slnx`), its backend project, and its namespace. Leave out its two `Register()` calls and their comment - `GraphicsCrates.Register();` and `AudioCrates.Register();` - because they belong to the graphics and audio packages that sample references and your application does not. `generate` is the materialize step alone; `check` prints the report and exits with 1 when anything is missing; `run` builds and then starts the backend at a fixed address; an unknown command prints the usage and exits with 2. [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) walks through every command and option, and compares all the samples' build programs.

## What went wrong

The failures a first application meets, with their known causes. Every message the platform writes says what to do; this table says why.

| Symptom | Cause | Fix |
| --- | --- | --- |
| The check prints `MISSING` for Rust | Rust is older than the platform's minimum, or the WebAssembly target is missing | Run the commands the line gives, such as `rustup target add wasm32-unknown-unknown` |
| "dx and wasm-bindgen were not found. Add the ... package" | The build program has no host-tools package for the machine it was built on | Add the package the message names and rebuild the build program |
| "dx does not start without libgit2 ..." or "dx and the libgit2 library disagree on the library version ..." | The libgit2 file is not beside the build program, or the FrontendBuilder and host-tools packages are of different releases | Restore and build the build program again (never copy it without its `runtimes/` folder); use the same version for both packages |
| Tailwind installed, and the build still says the packaged one is missing | The platform uses only the packaged program | Do not install Tailwind; reference the machine's host-tools package, which brings it |
| cargo or the editor fails in `frontend/` on a fresh clone | Materialize has not run, so `src/generated`, `platform/` and `.cargo/config.toml` do not exist | Run the build program once, then cargo |
| "Asset at /assets/generated/tailwind.css doesn't exist" from cargo | The packaged Tailwind was not beside the build program, or it failed; the materialize result's stylesheet message says which | Reference the host-tools package, rebuild the build program, materialize again |
| The stylesheet never appears | `main.rs` names `asset!("/assets/tailwind.css")` | The path is `asset!("/assets/generated/tailwind.css")` |
| "... so that setting cannot be used: remove it from the file" | `Dioxus.toml` sets `tailwind_input` or `tailwind_output` | Remove the setting; the paths are fixed |
| "the reference type String is neither [WireRequired] nor [WireOptional]" | A contract class leaves a reference-type member undeclared | `[WireRequired]` on the class, `[WireOptional]` on the members that may be null |
| "the success answer is not declared" | The action returns `IActionResult` with no attribute | Add `[ProducesResponseType(typeof(T), StatusCodes.Status200OK)]`, or return `ActionResult<T>` |
| "neither the action nor its controller says who may call it" | No `[Authorize]` or `[AllowAnonymous]` | Add one; a fallback policy in `Program.cs` does not count |
| The backend throws at start-up: "... declares none. Add [assembly: WireRequestMarker(...)]" | The request-marker check is on and the backend declares no marker | Add `WireDeclarations.cs` (Step 2) |
| A controller answers where the page should, or a file where the API should | The pipeline is in the wrong order, or there is no `UseRouting` of your own | `UseHsts`; `UsePlatformBackend`; `UseRouting`; then authentication, authorization, controllers and hubs |
| `BuildAsync` writes in the wrong place | It was given `wwwroot` or `frontend-built` | Pass the backend PROJECT folder (`backend/MyApp.Api`) |
| A new build does not show in the browser | The backend reads the manifest once, at start-up | Restart the backend |
| An old page still shows, and the start-up log warns about clashing addresses | An old built site or a stray `index.html` sits in `wwwroot/` | Delete the `wwwroot/` copies; `wwwroot/` is for your own files only |
| "no matching package named `x` found" | The frontend names a crate that is not among the platform's, in the default crate mode | Set `CrateMode = CrateMode.ApplicationAddsCrates` in the build program's options and run it again |
| `WARNING: The Cargo.lock of the frontend '...' names versions of crates that the platform's crates and the registered crate bundles no longer hold` | A package upgrade moved a crate, and the lock file has no marker line | Run the exact `cargo update --offline -p ...` command the message gives, in the frontend folder, and commit the file |
| The page title never changes | `document::Title` was used | Use `codebrix_webplatform::browser::set_title(..)` |
| A change to a file in `src/generated/` disappears | Generated files are rewritten on every build; a hand-written file there makes the build refuse the whole folder | Change the backend instead; keep your own Rust outside `src/generated/` |
| The site sends no Content-Security-Policy | The platform sends the one you give and none by default | Set `ContentSecurityPolicy` in `AddPlatformBackend` (Step 2) |
| REST calls fail under the development server | `Dioxus.toml` has no `[[web.proxy]]` table, or the backend is not running | Add the table and start the backend (Step 12) |
| `WebApplication.CreateBuilder` does not compile | The backend's root namespace ends in `.WebApplication` | Spell out `Microsoft.AspNetCore.Builder.WebApplication` |

[16 - Troubleshooting](16-troubleshooting.md) has the full list, by symptom, from every package of the platform.

## Checklist

- [ ] The .NET SDK, Rust (rustup) with the `wasm32-unknown-unknown` target, and the system linker Rust asks for are installed, and nothing else
- [ ] `global.json` at the application folder pins an installed .NET 10 SDK
- [ ] The backend is a `Microsoft.NET.Sdk.Web` project that references `CodeBrix.WebPlatform.Backend.ApacheLicenseForever` and sets `StaticWebAssetsEnabled` to false
- [ ] `WireDeclarations.cs` declares the request marker with `[assembly: WireRequestMarker(...)]`
- [ ] `Program.cs` calls `AddPlatformBackend` with a Content-Security-Policy that allows `'wasm-unsafe-eval'`, and `UsePlatformBackend` before its own `UseRouting`
- [ ] The build program references the FrontendBuilder and the host-tools package of every machine it is built on, at one version
- [ ] The build program checks, then materializes, then builds into the backend PROJECT folder, and writes the notices after every build
- [ ] The frontend's `Cargo.toml` names the shared crate by path and pins `dioxus` to the platform's exact version, with a `devtools` feature for serving only
- [ ] `Dioxus.toml` sets no Tailwind paths; `tailwind.css` imports Tailwind and names the Rust sources
- [ ] `main.rs` makes the one set-up call in a `use_hook` of the root component and names `asset!("/assets/generated/tailwind.css")`
- [ ] No hand-written code lives in `src/generated/`, and none of the build's folders is committed
- [ ] `frontend/Cargo.lock` is committed, with its marker line on the third line
- [ ] Every controller has `[ApiController]`, a `[Route]`, `[Authorize]` or `[AllowAnonymous]`, and a declared success answer for each action
- [ ] Every contract class carries `[WireRequired]`, with `[WireOptional]` on the members that may be null
- [ ] Class names appear whole in the Rust source, and nothing uses an inline style
- [ ] The backend is restarted after each frontend build

---

**Where to go next**

- [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) - the next chapter: every folder, every build-program step and option, crates and crate bundles
- [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) - every contract attribute, the generated Rust client and the standard error body
- [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) - main.rs, layouts, routes, signals and loading data
- [The CodeBrix.WebPlatform repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - the source, the sample applications and the blueprints
