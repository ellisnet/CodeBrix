# <img src="icon-codebrix-128.png" alt="CodeBrix icon" width="48" height="48"> CodeBrix

**CodeBrix is a family of open source .NET libraries and two application frameworks: CodeBrix.Platform, for desktop and Android applications that run natively on Windows, Linux, macOS and Android from a single codebase, and CodeBrix.WebPlatform, for web applications with a C#/.NET backend and a Rust frontend compiled to WebAssembly.** A CodeBrix.Platform application is written once against the WinUI XAML API surface - the same `Microsoft.UI.Xaml.*` controls, XAML, code-behind and data binding you would use in a Windows App SDK application - and CodeBrix.Platform renders it through a Skia-based engine on six platform heads. A CodeBrix.WebPlatform application is an ASP.NET Core backend, one or more Rust frontends that call it through client code generated from the backend on every build, and a small .NET build program that ties them together, with no Node.js anywhere. Around the frameworks sits a catalog of general-purpose libraries - PDF documents and spreadsheets, audio and video, imaging and SVG, cryptography, SQLite, PostgreSQL, Redis, SSH, Docker, parsing, charts, testing - that are equally usable from a console application, a background service, a web backend or a native WinUI application. Everything in the family requires .NET 10 or later.

This repository is the documentation for all of it: two curricula - one for desktop and Android applications, one for web applications - that take you from an empty folder to a shipped application, one full page for every library, the reference applications you can open and read, and an entry point written for AI coding agents. Nothing here builds - the code lives in the repositories each page links to, and every package comes from nuget.org.

## What CodeBrix.Platform applications look like

A few of the reference applications, captured on the Linux X11 head. The same applications run unchanged on the other five heads.

| | |
| --- | --- |
| ![Doom.Brix: the shareware episode running as a CodeBrix.Platform application](docs/images/doombrix-linux-x11.png) | ![Fresco.Brix: a score typed in the editor and engraved in process in the Music View](docs/images/frescobrix-linux-x11.png) |
| **Doom.Brix** - the classic shareware episode, rendered through the game engine library ([CodeBrix.Samples.Gpl2](docs/samples/README.md#codebrixsamplesgpl2)) | **Fresco.Brix** - a music-notation editor that engraves the score in process ([CodeBrix.Samples.Gpl3](docs/samples/README.md#codebrixsamplesgpl3)) |
| ![Pinta.Brix: a layered raster paint editor with tools, palette, layers and history](docs/images/pintabrix-linux-x11.png) | ![PainDiagram: a body-map drawing application with three highlighter layers](docs/images/paindiagram-linux-x11.png) |
| **Pinta.Brix** - a layered raster paint and image editor ([CodeBrix.Samples](docs/samples/README.md#codebrixsamples)) | **PainDiagram** - symptom mapping over a medical body map ([CodeBrix.Samples](docs/samples/README.md#codebrixsamples)) |
| ![GitHubIssueFinder: unassigned issues grouped by repository, in the Light color scheme](docs/images/githubissuefinder-linux-x11.png) | |
| **GitHubIssueFinder** - unclaimed issues across an owner's public repositories ([CodeBrix.Samples](docs/samples/README.md#codebrixsamples)) | |

## Runs on every laptop

One `.Core` library and one `.UI` shared project of XAML drive every platform. A head is a thin executable project that supplies only its platform plumbing: a `Program.cs` and exactly one runtime package. Windows is served by a Win32 head and a WPF-hosted head, Linux by an X11 head, a native Wayland head and a frame-buffer head for kiosk and embedded devices with no desktop at all, and macOS by a head that runs on Apple Silicon and Intel. Adding a platform means adding one more head folder; nothing else in the application changes.

| Head | Head package | Bootstrap call |
| --- | --- | --- |
| Windows (Win32) | [`CodeBrix.Platform.Runtime.Skia.Win32.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.Win32.ApacheLicenseForever) | `.UseWindowsWin32()` |
| Windows (WPF) | [`CodeBrix.Platform.Runtime.Skia.Wpf.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.Wpf.ApacheLicenseForever) | `.UseWindowsWpf()` |
| Linux (X11) | [`CodeBrix.Platform.Runtime.Skia.X11.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.X11.ApacheLicenseForever) | `.UseLinuxX11()` |
| Linux (native Wayland) | [`CodeBrix.Platform.Runtime.Skia.Wayland.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.Wayland.ApacheLicenseForever) | `.UseLinuxWayland()` |
| Linux (frame buffer) | [`CodeBrix.Platform.Runtime.Skia.FrameBuffer.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.FrameBuffer.ApacheLicenseForever) | `.UseLinuxFrameBuffer()` |
| macOS | [`CodeBrix.Platform.Runtime.Skia.MacOS.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.MacOS.ApacheLicenseForever) | `.UseMacOS()` |

Each head draws with the GPU where the machine offers one and with software Skia otherwise: OpenGL on Win32 and X11, Vulkan on Wayland, OpenGL ES over DRM and GBM on the frame buffer, and Metal on macOS. [02 - Runs on every laptop](docs/platform/02-runs-on-every-laptop.md) gives each head's operating-system requirements, render-path options and known limits.

The same application also runs on Android, with the desktop as a first-class form factor. [CodeBrix.Android](docs/libraries/CodeBrix.Android.md) targets Googlebooks - the Android laptops from Google and its partners - and phones docked in desktop mode, and treats tablets and phones as first-class targets too. The pages, view models and code-behind compile unchanged and are shown with native Material Components views that adapt to the window size; an Android head references [`CodeBrix.Android.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.ApacheLicenseForever), `.Core` gains an Android target framework, and each add-in has an Android package of its own. [15 - Android and Googlebooks](docs/platform/15-android.md) walks through it.

## Five-minute quick start

Every file below is verbatim from the framework's own guide. Replace `MyApp` with your application name.

**1. Create the solution and the `.Core` library, and add the one required package.**

```bash
dotnet new sln -n MyApp
dotnet new classlib -n MyApp.Core --framework net10.0
cd MyApp.Core
dotnet add package CodeBrix.Platform.ApacheLicenseForever
# add optional add-in packages here as needed (see their AGENT-READMEs)
cd ..
```

[`CodeBrix.Platform.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.ApacheLicenseForever) is self-contained: one reference delivers the whole framework. Reference it with no version attribute and let NuGet resolve it.

**2. Create one head project and add its single head package.**

```bash
dotnet new console -n MyApp.Win32Skia --framework net10.0
cd MyApp.Win32Skia
dotnet add package CodeBrix.Platform.Runtime.Skia.Win32.ApacheLicenseForever
dotnet add reference ../MyApp.Core/MyApp.Core.csproj
cd ..
```

That is the whole starting position: the framework package in `.Core`, and one head package in each head. To target a different platform, change only the head package and the `.Use...()` call in the table above.

**3. Write the head's `Program.cs`: build a host, run it.**

```csharp
using CodeBrix.Platform.UI.Hosting;
using System;

namespace MyApp;

internal class Program
{
    [STAThread]
    public static void Main(string[] args)
    {
        App.InitializeLogging();

        var host = CodeBrixPlatformHostBuilder.Create()
            .App(() => new App())
            .UseWindowsWin32()
            .Build();

        host.Run();
    }
}
```

**4. Write a page. This is ordinary WinUI XAML, with the standard namespace URIs.**

```xml
<Page
    x:Class="MyApp.Views.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">
        <TextBlock Text="Hello from CodeBrix.Platform" />
        <Button Content="Click me" Click="OnClick" />
    </StackPanel>
</Page>
```

```csharp
using Microsoft.UI.Xaml.Controls;

namespace MyApp.Views;

public sealed partial class MainPage : Page
{
    public MainPage() => InitializeComponent();
    void OnClick(object sender, Microsoft.UI.Xaml.RoutedEventArgs e) { /* ... */ }
}
```

**5. Build and run.**

```bash
dotnet build MyApp.Win32Skia/MyApp.Win32Skia.csproj
dotnet run --project MyApp.Win32Skia/MyApp.Win32Skia.csproj
```

What completes the application is the shared XAML the quick start does not show - `App.xaml` and `App.xaml.cs`, in the `.UI` shared project that carries them into every head. [03 - Your first application](docs/platform/03-your-first-application.md) gives every file in full, in order, and then adds an add-in package to the result.

> [!TIP]
> The rule that keeps a solution correct as it grows: the `.Core` library holds the framework package and every add-in package and never a head package, and each head project holds exactly one head package. One head project equals one head package.

## Build a web application

CodeBrix.WebPlatform is C#/.NET on the backend and Rust compiled to WebAssembly on the frontend, with as little JavaScript as possible. Avoiding JavaScript in the frontend is a goal of the framework: the only JavaScript in a platform application is the glue the Rust toolchain generates to connect WebAssembly to the browser, and the application writes none of its own. The backend's controllers and hubs ARE the contract - nobody writes a contract document, and nobody writes the frontend's API client by hand.

> [!IMPORTANT]
> Node.js is not required, not recommended and not supported as the backend. The CodeBrix.WebPlatform web application framework is explicitly designed to be a no-Node.js framework: nothing in it uses, needs, installs or talks to Node.js. The backend is ASP.NET Core, the build is a .NET program, and the frontend toolchain arrives in NuGet packages.

A CodeBrix.WebPlatform application has three parts:

| Part | What it is | Written in |
| --- | --- | --- |
| The backend | An ASP.NET Core project that serves REST controllers and SignalR hubs, serves the built frontend, and renders no UI. One services call and one pipeline call bring the platform's plumbing | C# |
| The frontend applications | One or more Dioxus applications compiled to WebAssembly, each calling the backend through client code generated from the compiled backend on every build | Rust |
| The build program | A small .NET console program that checks the machine, reads the compiled backend, writes the generated client code and the platform's crates into each frontend, and builds the site into the backend project | C# |

What you install, and what arrives in packages:

| You install | Arrives in NuGet packages |
| --- | --- |
| The .NET SDK - CodeBrix.WebPlatform requires .NET 10 or later | `dx` and `wasm-bindgen`, prebuilt, in the host-tools package of your build machine |
| Rust (rustup) with the WebAssembly target, `rustup target add wasm32-unknown-unknown` | The standalone Tailwind program, through the Styling package |
| The system linker Rust asks for when it is installed: build-essential on Linux, the Xcode Command Line Tools on macOS, the Visual Studio Build Tools' "Desktop development with C++" on Windows | `wasm-opt`, through the WasmShrink package |
| | The shared Rust crate and every crate a platform frontend may use, inside the FrontendBuilder package |

Nothing else is installed: no Tailwind, no C compiler for the platform's tools, and never Node.js. The build program checks the machine, says what is missing and how to fix it, and installs nothing itself. The frontend builds offline.

The add-ins make a frontend draw, animate, play games, make sound and chart data. Each brings its Rust crate to the frontend as a crate bundle that the build program registers with one call; the two build add-ins, Styling and WasmShrink, reach every application through the build program's own dependencies.

| Add-in | Package | What it adds |
| --- | --- | --- |
| [WebGpu](docs/webplatform/add-ins/WebGpu.md) | [CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever) | The GPU canvas: the device, the canvas host with its layers, clock and input, the no-WebGPU path, shaders, text and sprites |
| [Graphics3D](docs/webplatform/add-ins/Graphics3D.md) | [CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever) | 3D scenes: lit meshes, glTF models, image-based light, shadows, picking, particles, water and glow |
| [Animation](docs/webplatform/add-ins/Animation.md) | [CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever) | Real-time 2D animation: drawing sessions, shapes and paths, text and captions, masks, pictures, SVG and Lottie, painterly strokes and water |
| [GameEngine](docs/webplatform/add-ins/GameEngine.md) | [CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever) | A 2D and 2.5D game engine: the loop, scenes and tiles, input with game controllers, drawing, sound and music |
| [CardsAndDice](docs/webplatform/add-ins/CardsAndDice.md) | [CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever) | Cards, decks, piles and dice on an animated tabletop, with artwork the backend serves in one line |
| [Audio](docs/webplatform/add-ins/Audio.md) | [CodeBrix.WebPlatform.Audio.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Audio.ApacheLicenseForever) | Sound files played in step with the pictures: effects at exact times, streamed tracks, mixing, positional sound and analysis |
| [Plotter](docs/webplatform/add-ins/Plotter.md) | [CodeBrix.WebPlatform.Plotter.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Plotter.ApacheLicenseForever) | Charts, graphs and plots drawn through WebGPU, with pan, zoom, a tracker, live data and PNG and SVG export |
| [Styling](docs/webplatform/add-ins/Styling.md) | `CodeBrix.WebPlatform.Styling.Tailwind4.<Platform>.MitLicenseForever` | The standalone Tailwind program, packaged per build machine, so Tailwind is never installed |
| [WasmShrink](docs/webplatform/add-ins/WasmShrink.md) | [CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever) | The `wasm-opt` program that shrinks every release build's WebAssembly, with nothing installed |

Browser tests of a web application - written in C# with xUnit, driving a real installed browser, with no Node.js - are the job of [CodeBrix.WebPlatform.PlayTest](docs/webplatform/playtest/README.md).

### Your first web application

Three package lines start an application, as the CodeBrix.WebPlatform README gives them:

```bash
dotnet add package CodeBrix.WebPlatform.Backend.ApacheLicenseForever
dotnet add package CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever
dotnet add package CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever
```

The first goes into the backend and brings Core. The other two go into the build program; the last one is the host-tools package of the machine the frontend is built on - `LinuxX64`, `LinuxArm64`, `WindowsX64`, `MacOSArm64` or `MacOSX64`. The frontend references no NuGet package at all: the build program writes its generated client code and its crates into its folder. This is the backend's `Program.cs` from the same README:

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

`UsePlatformBackend()` comes first, and everything that is the application's own - its routing, sign-in, controllers and hubs - comes after it. [02 - Your first web application](docs/webplatform/02-your-first-web-application.md) takes it from there: every file of a working application, verbatim and in order - the backend, the build program, the Rust frontend - to a page in the browser that calls the backend, then a REST action, a second page and a first style. [01 - What CodeBrix.WebPlatform is](docs/webplatform/01-what-is-codebrix-webplatform.md) explains the parts and the rules a backend follows so that its frontend can be generated from it.

## Start here

| If you want to | Go to |
| --- | --- |
| Learn the framework in order, from what it is to shipping it | [Build a CodeBrix.Platform application](docs/platform/README.md) |
| Have a running window today | [03 - Your first application](docs/platform/03-your-first-application.md) |
| Build a web application with a C#/.NET backend and a Rust-to-WebAssembly frontend, from what it is to deploying it | [Build a CodeBrix.WebPlatform web application](docs/webplatform/README.md) |
| Have a web page calling your backend today | [02 - Your first web application](docs/webplatform/02-your-first-web-application.md) |
| Add graphics, animation, a game, sound or charts to a web frontend | [15 - Graphics, animation, games, sound and charts](docs/webplatform/15-graphics-animation-games-sound-and-charts.md) |
| Test a web application in a real browser, from C# | [PlayTest for web applications](docs/webplatform/playtest/README.md) |
| Find a library that does one specific thing | [The library catalog](docs/libraries/README.md) |
| Add a capability to a page: 3D, video, a browser, a terminal, charts | [Add-ins](docs/platform/08-add-ins.md) |
| Read complete applications that use all of this for real | [Reference applications](docs/samples/README.md) · [Web reference applications](docs/webplatform/17-reference-applications.md) |
| Copy a recipe for the task in front of you | [Blueprints](docs/samples/blueprints.md) |
| Test a desktop application's UI with locators, actions and assertions | [PlayTest](docs/platform/playtest/README.md) |
| Know what you may ship and on what terms | [Licensing](docs/licensing.md) |
| Jump to a repository, its tests or its API guide | [Repository directory](docs/repo-directory.md) |

## The CodeBrix universe at a glance

```mermaid
flowchart LR
    Windows["Windows: Win32 and WPF heads"] --> Platform["CodeBrix.Platform"]
    Linux["Linux: X11, Wayland and frame-buffer heads"] --> Platform
    MacOS["macOS head"] --> Platform
    Platform --> AddIns["Add-in packages"]
    Platform --> Fonts["Bundled font packages"]
    Platform --> Native["Native toolkits for WinUI, WPF and MAUI"]
    AddIns --> Libraries["Standalone .NET libraries"]
    Web["CodeBrix.WebPlatform: ASP.NET Core backend, Rust frontends, web add-ins"] -->|the backend uses| Libraries
    Libraries --> Graphics["Graphics, imaging and SVG"]
    Libraries --> Media["Audio, video, games and vision"]
    Libraries --> Documents["Documents, PDF and spreadsheets"]
    Libraries --> Data["Parsing, data, storage and networking"]
    Libraries --> Tools["Languages, terminals and developer tools"]
```

The add-ins are the packages that make the framework do more. Many of them are a XAML element wrapped around a standalone library, and that library is equally usable on its own from any .NET application: the [Svg add-in](docs/platform/add-ins/Svg.md) over [CodeBrix.SkiaSvg](docs/libraries/CodeBrix.SkiaSvg.md), the [TerminalView add-in](docs/platform/add-ins/TerminalView.md) over [CodeBrix.Terminal](docs/libraries/CodeBrix.Terminal.md), the [PlotterView add-in](docs/platform/add-ins/PlotterView.md) over [CodeBrix.Plotter](docs/libraries/CodeBrix.Plotter.md). Use the add-in when the capability belongs on a page, and the library directly when it does not.

A CodeBrix.WebPlatform backend is ordinary .NET, so the same libraries work in it unchanged: the web track uses [CodeBrix.PostgresClient](docs/libraries/CodeBrix.PostgresClient.md) and [CodeBrix.Redis](docs/libraries/CodeBrix.Redis.md) for data, [CodeBrix.Compression](docs/libraries/CodeBrix.Compression.md), [CodeBrix.PdfDocuments](docs/libraries/CodeBrix.PdfDocuments.md) and [FreePPlus](docs/libraries/FreePPlus.md) for generated documents, and [CodeBrix.Docker](docs/libraries/CodeBrix.Docker.md), [CodeBrix.TestMocks](docs/libraries/CodeBrix.TestMocks.md) and [SilverAssertions](docs/libraries/SilverAssertions.md) for tests. Its own add-ins run in the browser, as Rust crates the build program brings to the frontend.

| Topic | Libraries |
| --- | --- |
| Web applications | [CodeBrix.WebPlatform](docs/libraries/CodeBrix.WebPlatform.md) · [CodeBrix.WebPlatform.WebGpu](docs/libraries/CodeBrix.WebPlatform.WebGpu.md) · [CodeBrix.WebPlatform.GameEngine](docs/libraries/CodeBrix.WebPlatform.GameEngine.md) · [CodeBrix.WebPlatform.Audio](docs/libraries/CodeBrix.WebPlatform.Audio.md) · [CodeBrix.WebPlatform.Plotter](docs/libraries/CodeBrix.WebPlatform.Plotter.md) · [CodeBrix.WebPlatform.Styling](docs/libraries/CodeBrix.WebPlatform.Styling.md) · [CodeBrix.WebPlatform.WasmShrink](docs/libraries/CodeBrix.WebPlatform.WasmShrink.md) · [CodeBrix.WebPlatform.PlayTest](docs/libraries/CodeBrix.WebPlatform.PlayTest.md) |
| Platform companions | [CodeBrix.Platform](docs/libraries/CodeBrix.Platform.md) · [CodeBrix.Android](docs/libraries/CodeBrix.Android.md) · [CodeBrix.Platform.Extensions](docs/libraries/CodeBrix.Platform.Extensions.md) · [CodeBrix.ServiceLocator](docs/libraries/CodeBrix.ServiceLocator.md) · [CodeBrix.Platform.Unicode](docs/libraries/CodeBrix.Platform.Unicode.md) · [CodeBrix.Platform.LinuxDBus](docs/libraries/CodeBrix.Platform.LinuxDBus.md) |
| Fonts | [Fluent](docs/libraries/CodeBrix.Platform.Fonts.Fluent.md) · [Merriweather](docs/libraries/CodeBrix.Platform.Fonts.Merriweather.md) · [NotoMusic](docs/libraries/CodeBrix.Platform.Fonts.NotoMusic.md) · [OpenSans](docs/libraries/CodeBrix.Platform.Fonts.OpenSans.md) · [Roboto](docs/libraries/CodeBrix.Platform.Fonts.Roboto.md) · [RobotoMono](docs/libraries/CodeBrix.Platform.Fonts.RobotoMono.md) |
| SVG, imaging and drawing | [CodeBrix.Imaging](docs/libraries/CodeBrix.Imaging.md) · [CodeBrix.Imaging.Drawing](docs/libraries/CodeBrix.Imaging.Drawing.md) · [CodeBrix.SkiaSvg](docs/libraries/CodeBrix.SkiaSvg.md) · [CodeBrix.SvgParse](docs/libraries/CodeBrix.SvgParse.md) · [CodeBrix.PolygonTools](docs/libraries/CodeBrix.PolygonTools.md) |
| Audio, media core, graphics and games | [CodeBrix.Audio](docs/libraries/CodeBrix.Audio.md) · [CodeBrix.Audio.ModestSynth](docs/libraries/CodeBrix.Audio.ModestSynth.md) · [CodeBrix.Audio.MusicGeneration](docs/libraries/CodeBrix.Audio.MusicGeneration.md) · [CodeBrix.Audio.Opus](docs/libraries/CodeBrix.Audio.Opus.md) · [CodeBrix.Platform.MediaPlayerCore](docs/libraries/CodeBrix.Platform.MediaPlayerCore.md) · [CodeBrix.Platform.OpenGL](docs/libraries/CodeBrix.Platform.OpenGL.md) · [CodeBrix.Platform.GameEngine](docs/libraries/CodeBrix.Platform.GameEngine.md) |
| Video playback, processing and vision | [CodeBrix.VideoPlayback](docs/libraries/CodeBrix.VideoPlayback.md) · [CodeBrix.VideoPlayback.Dav1d](docs/libraries/CodeBrix.VideoPlayback.Dav1d.md) · [CodeBrix.VideoProcessing](docs/libraries/CodeBrix.VideoProcessing.md) · [CodeBrix.VideoProcessing.OpenCV5](docs/libraries/CodeBrix.VideoProcessing.OpenCV5.md) |
| Documents, PDF and spreadsheets | [CodeBrix.PdfDocuments](docs/libraries/CodeBrix.PdfDocuments.md) · [CodeBrix.Texinfo](docs/libraries/CodeBrix.Texinfo.md) · [CodeBrix.Templating](docs/libraries/CodeBrix.Templating.md) · [FreePPlus](docs/libraries/FreePPlus.md) · [CodeBrix.NotionApi](docs/libraries/CodeBrix.NotionApi.md) |
| Parsing and compression | [CodeBrix.MarkupParse](docs/libraries/CodeBrix.MarkupParse.md) · [CodeBrix.StyleSheetParse](docs/libraries/CodeBrix.StyleSheetParse.md) · [CodeBrix.YamlParse](docs/libraries/CodeBrix.YamlParse.md) · [CodeBrix.Json.Extensions](docs/libraries/CodeBrix.Json.Extensions.md) · [CodeBrix.Compression](docs/libraries/CodeBrix.Compression.md) |
| Data, storage, networking and services | [CodeBrix.Sqlite](docs/libraries/CodeBrix.Sqlite.md) · [CodeBrix.Redis](docs/libraries/CodeBrix.Redis.md) · [CodeBrix.Docker](docs/libraries/CodeBrix.Docker.md) · [CodeBrix.SSH](docs/libraries/CodeBrix.SSH.md) · [CodeBrix.Cryptography](docs/libraries/CodeBrix.Cryptography.md) |
| Music notation, Scheme, scripting and terminals | [CodeBrix.LilyPort](docs/libraries/CodeBrix.LilyPort.md) · [CodeBrix.LilyScheme](docs/libraries/CodeBrix.LilyScheme.md) · [CodeBrix.Platform.TclTk](docs/libraries/CodeBrix.Platform.TclTk.md) · [CodeBrix.Python](docs/libraries/CodeBrix.Python.md) · [CodeBrix.Terminal](docs/libraries/CodeBrix.Terminal.md) |
| Testing, command line, assemblies and charts | [SilverAssertions](docs/libraries/SilverAssertions.md) · [CodeBrix.TestMocks](docs/libraries/CodeBrix.TestMocks.md) · [CodeBrix.ArgumentParser](docs/libraries/CodeBrix.ArgumentParser.md) · [CodeBrix.AssemblyTools](docs/libraries/CodeBrix.AssemblyTools.md) · [CodeBrix.Plotter](docs/libraries/CodeBrix.Plotter.md) |

[The library catalog](docs/libraries/README.md) gives every row above a one-line description, its package IDs and its license, and names the add-in that hosts it where one exists.

## How the repositories are organized

Every library lives in its own repository on GitHub, and every one of them is laid out the same way. That predictability is the point: once you have read one repository you can navigate all of them.

| At the root of every library repository | What it is |
| --- | --- |
| `README.md` | The human-facing overview, shown on GitHub and on nuget.org |
| `AGENT-README.txt` | The complete API reference and usage guide, written for AI coding agents - one per package, and it ships inside the package as well |
| `README-INDEX.txt` | The map of every document in the repository |
| `THIRD-PARTY-NOTICES.txt` | The provenance and licensing record for the open source code the packages include |

Underneath those, the library's source lives in `src/`, its tests in `tests/`, and - where a repository has them - runnable samples and utilities in `samples/` and `tools/`. The test project is worth knowing about: each `AGENT-README.txt` names the test file that demonstrates each feature area, so "how do I do X" is answered by opening the test file named for X.

Package IDs carry their license in the name. Every one ends in a `.{license}LicenseForever` suffix - `CodeBrix.Audio.MitLicenseForever`, `CodeBrix.Sqlite.ApacheLicenseForever`, `FreePPlus.LgplLicenseForever` - and that suffix is a permanent guarantee: a package with that exact ID will never have its license change. The suffix appears in package IDs only. Namespaces do not carry it: you reference `CodeBrix.Audio.MitLicenseForever` and you write `using CodeBrix.Audio;`.

[The repository directory](docs/repo-directory.md) lists every repository with its packages, its documents, its tests and its samples, each one a direct link.

## For AI agents

[AGENT-README.md](AGENT-README.md) is the entry point for an AI coding agent working in this universe. It gives the reading order for building a CodeBrix.Platform application and the reading order for building a CodeBrix.WebPlatform web application - from [01 - What CodeBrix.WebPlatform is](docs/webplatform/01-what-is-codebrix-webplatform.md) and [02 - Your first web application](docs/webplatform/02-your-first-web-application.md) through the backend contract and the frontend, then by task - the rules an agent must follow when writing code for each, how to find the authoritative API guide for any library, the raw-URL pattern for fetching a file straight from GitHub, the package-ID rules, and a table of every library page with its purpose.

Two facts make agent work here reliable. Every package ships an `AGENT-README.txt` in its root - a complete API reference written for machine readers, present both in the repository and inside the package - so the authoritative answer for any library is one fetch away. And every package ID names its own license, so an agent can read a project file and know the licensing position of the whole application without opening a single license file. For a web application there is a third: every CodeBrix.WebPlatform repository carries blueprint files, starting at its `BLUEPRINTS-Index.md` - how-to recipes drawn from its sample applications, each naming the file it came from - which are the authority for how an application is put together, as the `AGENT-README.txt` files are for names and behavior.

## License

This documentation repository is licensed under the Apache License, Version 2.0; the `LICENSE` file at its root carries the text.

The libraries it documents are licensed individually, and each package ID names its own license: MIT, Apache 2.0, BSD, Ms-PL, zlib and the SIL Open Font License across most of the family, with a small number of LGPL and GPL packages that carry obligations worth understanding before you reference one. [Licensing](docs/licensing.md) states the guarantee behind the package-ID suffix, lists every library and its license, and sets out exactly what the copyleft packages ask of you.
