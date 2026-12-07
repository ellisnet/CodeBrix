<sub>[CodeBrix](../../README.md) › Libraries</sub>

# Libraries

**This is the catalog of every CodeBrix library, grouped by topic.** Each row gives what the
library does in a line, the packages it produces and its license, and links to the library's own
page - where you will find its capabilities, its first working example and its pitfalls. Most of
these libraries are usable from any .NET 10 application as well as from a CodeBrix.Platform
application or a CodeBrix.WebPlatform backend; where one also has a CodeBrix.Platform add-in that
wraps it in a XAML element, the pairing is listed at the end of this page. The CodeBrix.WebPlatform
web application framework and its add-ins have a group of their own.

## Choosing a package family

The family has four parts, and which one you need depends on the kind of application you are
building.

| What you are building | What to reference |
| --- | --- |
| A cross-platform desktop application (Windows, Linux, and/or macOS) from one shared codebase | The CodeBrix.Platform framework family: your `.Core` library references [`CodeBrix.Platform.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.ApacheLicenseForever) plus any optional add-ins, and each per-platform head executable references exactly one head package |
| The same CodeBrix.Platform application on Android - Googlebooks, docked phones, tablets and phones | [CodeBrix.Android](CodeBrix.Android.md): the Android head and the Android target framework of `.Core` reference [`CodeBrix.Android.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.ApacheLicenseForever) instead of the CodeBrix.Platform package, plus the Android package of each add-in |
| A native WinUI 3 / Windows App SDK application | The `CodeBrix.Platform.WinUI.*` toolkit family |
| A WPF application | [`CodeBrix.Platform.WPF.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.WPF.ApacheLicenseForever) |
| A .NET MAUI application | [`CodeBrix.Platform.Mobile.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Mobile.ApacheLicenseForever) |
| A web application with a C#/.NET backend and a Rust frontend compiled to WebAssembly, with no Node.js | The CodeBrix.WebPlatform family: the backend references [`CodeBrix.WebPlatform.Backend.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Backend.ApacheLicenseForever), the build program references [`CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever) and the host-tools package of its build machine, and the frontend add-ins listed [below](#web-applications-codebrixwebplatform) are registered in the build program - see [Build a CodeBrix.WebPlatform web application](../webplatform/README.md) |
| Any .NET 10 application that needs a specific capability | The matching library from the catalog below - these are UI-framework-agnostic |

Two rules govern the first five rows:

- Do not mix the two UI-framework families in one application head. A given application head
  (executable) uses one family or the other, never both.
- The two families share an identical "Simple" MVVM API across the Skia-based framework, WinUI,
  WPF and MAUI, so an application shipping the CodeBrix.Platform heads and/or the native WinUI,
  WPF and MAUI heads can share its view models across all of them. The native heads add the
  matching toolkit package to get it; [14 - Sharing code with native frameworks](../platform/14-sharing-code-with-native-frameworks.md)
  shows the pattern end to end.

> [!NOTE]
> Several libraries in the catalog carry a `CodeBrix.Platform.*` name because they exist primarily
> to support the framework - the font packages, the Unicode/ICU packages and
> [CodeBrix.Platform.Extensions](CodeBrix.Platform.Extensions.md). Others with that name -
> [CodeBrix.Platform.MediaPlayerCore](CodeBrix.Platform.MediaPlayerCore.md),
> [CodeBrix.Platform.LinuxDBus](CodeBrix.Platform.LinuxDBus.md) and
> [CodeBrix.Platform.OpenGL](CodeBrix.Platform.OpenGL.md) - are fully usable on their own in any
> .NET 10 application.

Every library on this page requires .NET 10 or later.

## Platform companions

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.Platform](CodeBrix.Platform.md) | Cross-platform desktop UI framework: write once against the WinUI XAML API surface, render natively on Windows, Linux and macOS | [`CodeBrix.Platform.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.ApacheLicenseForever), plus the head, add-in and native-toolkit packages listed below | Apache 2.0, with two exceptions named below |
| [CodeBrix.Android](CodeBrix.Android.md) | Builds CodeBrix.Platform applications as native, desktop-first Android applications - Googlebooks, docked phones, tablets and phones - with Material Components views and adaptive layout | [`CodeBrix.Android.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.ApacheLicenseForever), plus one `CodeBrix.Android.<AddIn>.ApacheLicenseForever` package per add-in, listed below | Apache 2.0 |
| [CodeBrix.Platform.Extensions](CodeBrix.Platform.Extensions.md) | Functional helpers, a disposables toolkit, collection extensions, comparers, `ILogger` extensions and lock-free threading primitives in one assembly | [`CodeBrix.Platform.Extensions.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Extensions.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.ServiceLocator](CodeBrix.ServiceLocator.md) | An abstraction over IoC containers: resolve services by type, or by type plus a string key, with no hard reference on a container | [`CodeBrix.ServiceLocator.MsplLicenseForever`](https://www.nuget.org/packages/CodeBrix.ServiceLocator.MsplLicenseForever) | Ms-PL |
| [CodeBrix.Platform.Unicode](CodeBrix.Platform.Unicode.md) | Delivers the ICU native runtime and its data archive to a .NET application on Windows and on macOS | [`CodeBrix.Platform.Unicode.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Unicode.ApacheLicenseForever)<br>[`CodeBrix.Platform.UnicodeMacOs.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.UnicodeMacOs.ApacheLicenseForever) | Apache 2.0 and Unicode 3.0 |
| [CodeBrix.Platform.LinuxDBus](CodeBrix.Platform.LinuxDBus.md) | Low-level D-Bus protocol library for Linux: connect to the session or system bus and send, receive and dispatch raw messages | [`CodeBrix.Platform.LinuxDBus.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.LinuxDBus.MitLicenseForever) | MIT |

<details>
<summary>Every package produced from the CodeBrix.Platform repository</summary>

The core framework, required by every CodeBrix.Platform application:

- [`CodeBrix.Platform.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.ApacheLicenseForever)

The platform heads - one per head executable:

- [`CodeBrix.Platform.Runtime.Skia.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.ApacheLicenseForever) - the shared Skia runtime every head builds on; application projects never reference it directly
- [`CodeBrix.Platform.Runtime.Skia.Win32.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.Win32.ApacheLicenseForever)
- [`CodeBrix.Platform.Runtime.Skia.Wpf.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.Wpf.ApacheLicenseForever)
- [`CodeBrix.Platform.Runtime.Skia.X11.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.X11.ApacheLicenseForever)
- [`CodeBrix.Platform.Runtime.Skia.Wayland.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.Wayland.ApacheLicenseForever)
- [`CodeBrix.Platform.Runtime.Skia.FrameBuffer.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.FrameBuffer.ApacheLicenseForever)
- [`CodeBrix.Platform.Runtime.Skia.MacOS.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.MacOS.ApacheLicenseForever)
- [`CodeBrix.Platform.Runtime.Skia.FrameBuffer.Emulated.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Runtime.Skia.FrameBuffer.Emulated.ApacheLicenseForever) - an off-screen variant of the frame-buffer head used by tooling; never reference it directly

The add-ins - added once in `.Core`:

- [`CodeBrix.Platform.Graphics2DSK.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Graphics2DSK.ApacheLicenseForever)
- [`CodeBrix.Platform.Graphics3DGL.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Graphics3DGL.ApacheLicenseForever)
- [`CodeBrix.Platform.Lottie.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Lottie.ApacheLicenseForever)
- [`CodeBrix.Platform.Svg.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Svg.ApacheLicenseForever)
- [`CodeBrix.Platform.SkiaSharp.Views.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.SkiaSharp.Views.MitLicenseForever)
- [`CodeBrix.Platform.TextLayout.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.TextLayout.ApacheLicenseForever)
- [`CodeBrix.Platform.AdvancedTextEdit.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.AdvancedTextEdit.ApacheLicenseForever)
- [`CodeBrix.Platform.FlexPanel.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.FlexPanel.ApacheLicenseForever)
- [`CodeBrix.Platform.CommandBar.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.CommandBar.ApacheLicenseForever)
- [`CodeBrix.Platform.TerminalView.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.TerminalView.ApacheLicenseForever)
- [`CodeBrix.Platform.PlotterView.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.PlotterView.ApacheLicenseForever)
- [`CodeBrix.Platform.AppSettings.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.AppSettings.ApacheLicenseForever)
- [`CodeBrix.Platform.WebView.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.WebView.ApacheLicenseForever)
- [`CodeBrix.Platform.MediaPlayer.LgplLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.MediaPlayer.LgplLicenseForever)
- [`CodeBrix.Platform.AudioPlayer.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.AudioPlayer.ApacheLicenseForever)
- [`CodeBrix.Platform.VideoPlayer.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.VideoPlayer.ApacheLicenseForever)

The UI test head - referenced from a `.PlayTests` test project only, never from an application or head project (see [PlayTest](../platform/playtest/README.md)):

- [`CodeBrix.Platform.PlayTest.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.PlayTest.ApacheLicenseForever) - runs the application's real XAML offscreen and drives it with Playwright-style locators, actions and retrying assertions
- [`CodeBrix.Platform.PlayTest.OpenGL.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.PlayTest.OpenGL.ApacheLicenseForever) - real OpenGL contexts in PlayTests, for applications that use the Graphics3DGL add-in

The native-framework toolkits, for applications built on Microsoft's own UI frameworks:

- [`CodeBrix.Platform.WinUI.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.WinUI.ApacheLicenseForever)
- [`CodeBrix.Platform.WinUI.Skia.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.WinUI.Skia.ApacheLicenseForever)
- [`CodeBrix.Platform.WinUI.Lottie.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.WinUI.Lottie.ApacheLicenseForever)
- [`CodeBrix.Platform.WPF.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.WPF.ApacheLicenseForever)
- [`CodeBrix.Platform.Mobile.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Mobile.ApacheLicenseForever)

Every one of these is Apache 2.0 except `CodeBrix.Platform.SkiaSharp.Views.MitLicenseForever`
(MIT) and `CodeBrix.Platform.MediaPlayer.LgplLicenseForever` (LGPL-2.1-or-later) - and, as
everywhere in the family, the package ID says which.

</details>

<details>
<summary>Every package produced from the CodeBrix.Android repository</summary>

The framework package, referenced by the Android head and by the Android target framework of `.Core`:

- [`CodeBrix.Android.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.ApacheLicenseForever)

One Android package per CodeBrix.Platform add-in, referenced from the Android target framework in place of the add-in's CodeBrix.Platform package:

- [`CodeBrix.Android.AdvancedTextEdit.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.AdvancedTextEdit.ApacheLicenseForever)
- [`CodeBrix.Android.AppSettings.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.AppSettings.ApacheLicenseForever)
- [`CodeBrix.Android.AudioPlayer.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.AudioPlayer.ApacheLicenseForever)
- [`CodeBrix.Android.CommandBar.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.CommandBar.ApacheLicenseForever)
- [`CodeBrix.Android.FlexPanel.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.FlexPanel.ApacheLicenseForever)
- [`CodeBrix.Android.Graphics2DSK.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.Graphics2DSK.ApacheLicenseForever)
- [`CodeBrix.Android.Graphics3DGL.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.Graphics3DGL.ApacheLicenseForever)
- [`CodeBrix.Android.Lottie.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.Lottie.ApacheLicenseForever)
- [`CodeBrix.Android.MediaPlayer.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.MediaPlayer.ApacheLicenseForever)
- [`CodeBrix.Android.PlotterView.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.PlotterView.ApacheLicenseForever)
- [`CodeBrix.Android.SkiaSharp.Views.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.SkiaSharp.Views.ApacheLicenseForever)
- [`CodeBrix.Android.Svg.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.Svg.ApacheLicenseForever)
- [`CodeBrix.Android.TerminalView.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.TerminalView.ApacheLicenseForever)
- [`CodeBrix.Android.TextLayout.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.TextLayout.ApacheLicenseForever)
- [`CodeBrix.Android.VideoPlayer.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.VideoPlayer.ApacheLicenseForever)
- [`CodeBrix.Android.WebView.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Android.WebView.ApacheLicenseForever)

Every one of these is Apache 2.0, and every package of one release depends on the others of that release at exactly the same version. [Android and Googlebooks](../platform/15-android.md#add-ins-on-android) maps each one to its CodeBrix.Platform counterpart.

</details>

## Web applications (CodeBrix.WebPlatform)

CodeBrix.WebPlatform is C#/.NET on the backend and Rust compiled to WebAssembly on the frontend,
with as little JavaScript as possible, and it is explicitly designed to be a no-Node.js framework.
The frontend add-ins bring their Rust crates to the frontend as crate bundles that the application's
build program registers; the build add-ins reach every build program through the platform's own
dependencies. [Build a CodeBrix.WebPlatform web application](../webplatform/README.md) is the guide.

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.WebPlatform](CodeBrix.WebPlatform.md) | The web application platform: a C#/.NET backend of REST controllers and SignalR hubs on ASP.NET Core, Rust frontends compiled to WebAssembly that call it through client code generated from the backend on every build, and a .NET build program that checks the machine and builds the site | [`CodeBrix.WebPlatform.Core.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Core.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.Backend.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Backend.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.BackendMapper.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.WebPlatform.WebGpu](CodeBrix.WebPlatform.WebGpu.md) | WebGPU in the browser frontend: the GPU canvas with its layers, clock, input and text; 2D and 3D graphics with glTF models, lights, shadows and water; and real-time 2D animation with SVG documents, Lottie animations and painterly strokes | [`CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.WebPlatform.GameEngine](CodeBrix.WebPlatform.GameEngine.md) | A 2D and 2.5D game engine with built-in game controller support for the browser frontend, and a CardsAndDice package with cards, decks, piles, dice and an animated tabletop, its artwork served by the backend in one line | [`CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.WebPlatform.Audio](CodeBrix.WebPlatform.Audio.md) | Plays pre-recorded MP3, WAV, FLAC and Ogg/Vorbis sound in the browser frontend, tightly in step with the graphics: effects at exact times, streamed tracks, mixing, positional sound and analysis | [`CodeBrix.WebPlatform.Audio.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Audio.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.WebPlatform.Plotter](CodeBrix.WebPlatform.Plotter.md) | Draws charts, graphs and plots through WebGPU in the browser frontend, from a model of axes, series, annotations and legends, with pan, zoom, a tracker, live data and PNG and SVG export | [`CodeBrix.WebPlatform.Plotter.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Plotter.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.WebPlatform.Styling](CodeBrix.WebPlatform.Styling.md) | The prebuilt standalone Tailwind CSS program, one package per build machine, so a build needs no Tailwind installed and no Node.js | [`CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.Sources`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.Sources) | MIT for the five platform packages; the Sources package carries the source archives under their own licenses |
| [CodeBrix.WebPlatform.WasmShrink](CodeBrix.WebPlatform.WasmShrink.md) | The `wasm-opt` WebAssembly size optimizer for every supported build machine, with a small .NET library that finds it and runs it, so a build shrinks its WebAssembly with nothing installed | [`CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.WebPlatform.PlayTest](CodeBrix.WebPlatform.PlayTest.md) | User-level tests of CodeBrix.WebPlatform applications, written in C# with xUnit v3, driving a real installed Chrome, Edge or Firefox with locators, auto-waiting actions and retrying assertions, with no Node.js | [`CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever) | Apache 2.0 |

## Fonts

Font packages ship font binaries as build-time content assets. They contain no managed API you
call: you add a `PackageReference` and then reference a font by URI.

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.Platform.Fonts.Fluent](CodeBrix.Platform.Fonts.Fluent.md) | The default symbols (icon) font behind `SymbolIcon`, `FontIcon` and the `SymbolThemeFontFamily` theme resource | [`CodeBrix.Platform.Fonts.Fluent.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Fonts.Fluent.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.Platform.Fonts.Merriweather](CodeBrix.Platform.Fonts.Merriweather.md) | The Merriweather serif family, with matching serif companions for the scripts it does not cover | [`CodeBrix.Platform.Fonts.Merriweather.OflLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Fonts.Merriweather.OflLicenseForever) | SIL OFL 1.1 |
| [CodeBrix.Platform.Fonts.NotoMusic](CodeBrix.Platform.Fonts.NotoMusic.md) | A musical-notation symbols font - clefs, noteheads, rests, accidentals, dynamics - referenced alongside a text font, never instead of one | [`CodeBrix.Platform.Fonts.NotoMusic.OflLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Fonts.NotoMusic.OflLicenseForever) | SIL OFL 1.1 |
| [CodeBrix.Platform.Fonts.OpenSans](CodeBrix.Platform.Fonts.OpenSans.md) | The Open Sans variable font plus a curated set of static instances | [`CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Fonts.OpenSans.ApacheLicenseForever) | Apache 2.0 and SIL OFL 1.1 |
| [CodeBrix.Platform.Fonts.Roboto](CodeBrix.Platform.Fonts.Roboto.md) | The Roboto family, with matching sans companions for the scripts it does not cover | [`CodeBrix.Platform.Fonts.Roboto.OflLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Fonts.Roboto.OflLicenseForever) | SIL OFL 1.1 |
| [CodeBrix.Platform.Fonts.RobotoMono](CodeBrix.Platform.Fonts.RobotoMono.md) | The Roboto Mono monospace family plus three companion families, for terminals and code editors | [`CodeBrix.Platform.Fonts.RobotoMono.OflLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.Fonts.RobotoMono.OflLicenseForever) | SIL OFL 1.1 |

## SVG, imaging and drawing

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.Imaging](CodeBrix.Imaging.md) | Loads, saves, converts, resizes, transforms, filters, quantizes, composites and annotates raster images, and rasterizes text onto them | [`CodeBrix.Imaging.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Imaging.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.Imaging.Drawing](CodeBrix.Imaging.Drawing.md) | Captures pointer input as calibrated strokes on named, colored layers and renders them with translucent highlighter compositing | [`CodeBrix.Imaging.Drawing.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Imaging.Drawing.ApacheLicenseForever)<br>[`CodeBrix.Imaging.Drawing.NoSkia.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Imaging.Drawing.NoSkia.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.SkiaSvg](CodeBrix.SkiaSvg.md) | Loads SVG documents and Android VectorDrawable XML and renders them to SkiaSharp canvases, bitmaps and documents, with hit testing and animation | [`CodeBrix.SkiaSvg.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.SkiaSvg.MitLicenseForever) | MIT |
| [CodeBrix.SvgParse](CodeBrix.SvgParse.md) | A renderer-agnostic SVG document object model: parse, query, style, modify and re-serialize SVG | [`CodeBrix.SvgParse.MsplLicenseForever`](https://www.nuget.org/packages/CodeBrix.SvgParse.MsplLicenseForever) | Ms-PL |
| [CodeBrix.PolygonTools](CodeBrix.PolygonTools.md) | 2D polygon clipping and offsetting: the four boolean operations, and inflate or deflate with miter, round or square joins | [`CodeBrix.PolygonTools.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.PolygonTools.MitLicenseForever) | MIT and BSL-1.0 |

## Audio, media core, graphics and games

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.Audio](CodeBrix.Audio.md) | Reads WAV, MP3, Ogg Vorbis, FLAC and AIFF, reads and writes Standard MIDI Files, plays media and sound effects, plays SoundFont, SFZ and Decent Sampler instruments, and plays a multi-track song of recordings and MIDI performances | [`CodeBrix.Audio.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.MitLicenseForever) (desktop)<br>[`CodeBrix.Audio.Core.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.Core.MitLicenseForever) | MIT |
| [CodeBrix.Audio.Android](CodeBrix.Audio.Android.md) | The Android platform package for CodeBrix.Audio: device playback and capture through Android's native low-latency audio path, native WAV, MP3, FLAC and Ogg Vorbis codecs, audio focus, MIDI 1.0 ports and extraction of packaged sample libraries from the APK, referenced in place of the desktop package | [`CodeBrix.Audio.Android.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.Android.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.Audio.ModestSynth](CodeBrix.Audio.ModestSynth.md) | Adds synthesis to CodeBrix.Audio: ten oscillator waveforms, seven creative effects, a patch model and a polyphonic synthesizer that plays a patch from MIDI | [`CodeBrix.Audio.ModestSynth.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.ModestSynth.MitLicenseForever) | MIT |
| [CodeBrix.Audio.MusicGeneration](CodeBrix.Audio.MusicGeneration.md) | Produces music as MIDI events that arrive while it is still being written - from a model such as SkyTNT or MuPT, or from a piece it carries - voices it through a CodeBrix.Audio instrument library, and plays it for as long as anybody listens or renders it to a file | [`CodeBrix.Audio.MusicGeneration.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.MusicGeneration.MitLicenseForever) | MIT |
| [CodeBrix.Audio.MusicGeneration](CodeBrix.Audio.MusicGeneration.md#the-model-adapters-and-the-model-packages) (SkyTNT model) | The SkyTNT music model, packaged with a one-call registration class for CodeBrix.Audio.MusicGeneration: writes MIDI events - electronica with drums - and runs on a managed engine | [`CodeBrix.Audio.MusicGeneration.SkyTNT.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.MusicGeneration.SkyTNT.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.Audio.MusicGeneration](CodeBrix.Audio.MusicGeneration.md#the-model-adapters-and-the-model-packages) (MuPT model) | The MuPT music model, packaged with a one-call registration class for CodeBrix.Audio.MusicGeneration: writes ABC notation - folk and dance tunes in parts, with no drums | [`CodeBrix.Audio.MusicGeneration.MuPT.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.MusicGeneration.MuPT.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.Audio.Opus](CodeBrix.Audio.Opus.md) | Adds Ogg Opus decoding and encoding to CodeBrix.Audio, in pure managed code with no native binaries | [`CodeBrix.Audio.Opus.BsdLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.Opus.BsdLicenseForever) | BSD 3-Clause |
| [CodeBrix.Audio.Samples.FluidR3Gm](CodeBrix.Audio.Samples.FluidR3Gm.md) | A recorded General MIDI instrument library for CodeBrix.Audio: carries the FluidR3_GM SoundFont, registered under the name `FluidR3Gm` in one line | [`CodeBrix.Audio.Samples.FluidR3Gm.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Audio.Samples.FluidR3Gm.MitLicenseForever) | MIT, the SoundFont included |
| [CodeBrix.Platform.MediaPlayerCore](CodeBrix.Platform.MediaPlayerCore.md) | Renders video, outputs audio, captures from a webcam and controls playback on Windows, Linux and macOS desktops | [`CodeBrix.MediaCore.LgplLicenseForever`](https://www.nuget.org/packages/CodeBrix.MediaCore.LgplLicenseForever)<br>[`CodeBrix.Platform.MediaPlayerCore.LgplLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.MediaPlayerCore.LgplLicenseForever)<br>[`CodeBrix.Webcam.LgplLicenseForever`](https://www.nuget.org/packages/CodeBrix.Webcam.LgplLicenseForever) | LGPL-2.1-or-later |
| [CodeBrix.Platform.OpenGL](CodeBrix.Platform.OpenGL.md) | A managed OpenGL Core-profile binding, with the native-library resolution and the vector, matrix and scalar math the signatures need | [`CodeBrix.Platform.OpenGL.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.OpenGL.MitLicenseForever) | MIT |
| [CodeBrix.Sdl3](CodeBrix.Sdl3.md) | C# bindings for SDL3 - windows, input, gamepads, audio, cameras, 2D rendering and the GPU API - with the SDL3 native library for Windows, macOS, Linux and Android inside the package | [`CodeBrix.Sdl3.ZlibLicenseForever`](https://www.nuget.org/packages/CodeBrix.Sdl3.ZlibLicenseForever) | MIT and zlib |
| [CodeBrix.Graphics3D.Gltf2](CodeBrix.Graphics3D.Gltf2.md) | Reads, writes and builds glTF 2.0 3D models (`.gltf` and `.glb`): the document model, mesh, material and scene builders, and runtime helpers that prepare a model for a renderer | [`CodeBrix.Graphics3D.Gltf2.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Graphics3D.Gltf2.MitLicenseForever) | MIT |
| [CodeBrix.Platform.GameEngine](CodeBrix.Platform.GameEngine.md) | A managed 2D / 2.5D game engine: tile maps, sprites, layered scenes, cameras, animation, physics, input, audio and a save system, with optional add-ons that each have a page: [gamepads](gameengine/gamepads.md), [Kenney asset packs](gameengine/kenney-assets.md) read from their downloaded zips, [generated music](gameengine/generated-music.md) an AI model writes while the game runs, and [cards and dice](gameengine/cards-and-dice.md) on an animated tabletop for card, dice and board-style games | [`CodeBrix.Platform.GameEngine.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.GameEngine.MitLicenseForever)<br>[`CodeBrix.Platform.GameEngine.Sdl2.ZlibLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.GameEngine.Sdl2.ZlibLicenseForever)<br>[`CodeBrix.Platform.GameEngine.KenneyAssets.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.GameEngine.KenneyAssets.MitLicenseForever)<br>[`CodeBrix.Platform.GameEngine.GeneratedMusic.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.GameEngine.GeneratedMusic.MitLicenseForever)<br>[`CodeBrix.Platform.GameEngine.CardsAndDice.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.GameEngine.CardsAndDice.MitLicenseForever) | MIT; the gamepad package is MIT and zlib |

## Video playback, processing and vision

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.VideoPlayback](CodeBrix.VideoPlayback.md) | Plays AV1 video from WebM and Matroska and from the `.cbv` container, with Ogg Vorbis or Opus sound and text caption tracks | [`CodeBrix.VideoPlayback.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.VideoPlayback.MitLicenseForever)<br>[`CodeBrix.VideoPlayback.Skia.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.VideoPlayback.Skia.MitLicenseForever)<br>[`CodeBrix.VideoPlayback.Authoring.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.VideoPlayback.Authoring.MitLicenseForever) | MIT |
| [CodeBrix.VideoPlayback.Dav1d](CodeBrix.VideoPlayback.Dav1d.md) | AV1 decoding for CodeBrix.VideoPlayback: it bundles the dav1d AV1 decoder and is wired in with one call at start-up | [`CodeBrix.VideoPlayback.Dav1d.BsdLicenseForever`](https://www.nuget.org/packages/CodeBrix.VideoPlayback.Dav1d.BsdLicenseForever) | BSD 2-Clause |
| [CodeBrix.VideoProcessing](CodeBrix.VideoProcessing.md) | Analyzes, converts, transcodes and muxes media, extracts snapshots and pipes raw frames, by driving the external `ffmpeg` and `ffprobe` executables | [`CodeBrix.VideoProcessing.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.VideoProcessing.MitLicenseForever) | MIT |
| [CodeBrix.VideoProcessing.OpenCV5](CodeBrix.VideoProcessing.OpenCV5.md) | A managed binding for OpenCV 5: image processing, video capture, camera calibration, object detection, machine learning and the contrib modules | [`CodeBrix.VideoProcessing.OpenCV5.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.VideoProcessing.OpenCV5.ApacheLicenseForever), a WPF bridge package and one native runtime package per OS and CPU pair - see the library page | Apache 2.0 |

## Documents, PDF and spreadsheets

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.PdfDocuments](CodeBrix.PdfDocuments.md) | A PDF stack that runs from drawing a glyph at an exact coordinate to turning a finished page back into a PNG | [`CodeBrix.PdfDocuments.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.PdfDocuments.MitLicenseForever)<br>[`CodeBrix.PdfDocCreate.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.PdfDocCreate.MitLicenseForever)<br>[`CodeBrix.PdfDocCreate.Html2Pdf.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.PdfDocCreate.Html2Pdf.MitLicenseForever)<br>[`CodeBrix.PdfDocCreate.Markdown2Pdf.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.PdfDocCreate.Markdown2Pdf.MitLicenseForever)<br>[`CodeBrix.PdfRasterizer.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.PdfRasterizer.MitLicenseForever) | MIT |
| [CodeBrix.Texinfo](CodeBrix.Texinfo.md) | Turns GNU Texinfo documentation into a formatted PDF, in managed code, with nothing to install on any operating system | [`CodeBrix.Texinfo2Html.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Texinfo2Html.MitLicenseForever)<br>[`CodeBrix.Texinfo2Pdf.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Texinfo2Pdf.MitLicenseForever) | MIT |
| [CodeBrix.Templating](CodeBrix.Templating.md) | Parses templates, binds them to a .NET object model and renders them to text - code generation, HTML, e-mail bodies, reports, SQL | [`CodeBrix.Templating.BsdLicenseForever`](https://www.nuget.org/packages/CodeBrix.Templating.BsdLicenseForever) | BSD 2-Clause |
| [FreePPlus](FreePPlus.md) | Reads and writes Excel `.xlsx` and `.xlsm` files through the Office Open XML format, with no Office component installed | [`FreePPlus.LgplLicenseForever`](https://www.nuget.org/packages/FreePPlus.LgplLicenseForever) | LGPL-3.0-or-later |
| [CodeBrix.NotionApi](CodeBrix.NotionApi.md) | A managed client for the Notion API: every endpoint group, the full object model, and high-level authoring helpers | [`CodeBrix.NotionApi.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.NotionApi.MitLicenseForever) | MIT |

## Parsing and compression

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.MarkupParse](CodeBrix.MarkupParse.md) | Parses HTML into a navigable DOM tree you query with CSS selectors, traverse, modify and serialize back to HTML | [`CodeBrix.MarkupParse.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.MarkupParse.MitLicenseForever) | MIT |
| [CodeBrix.StyleSheetParse](CodeBrix.StyleSheetParse.md) | Turns CSS text into a strongly typed object model you can query, manipulate and serialize back to CSS, with selector specificity | [`CodeBrix.StyleSheetParse.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.StyleSheetParse.MitLicenseForever) | MIT |
| [CodeBrix.YamlParse](CodeBrix.YamlParse.md) | Reads and writes YAML at three levels: object serialization, a document tree, and a constant-memory streaming scanner, parser and emitter | [`CodeBrix.YamlParse.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.YamlParse.MitLicenseForever) | MIT |
| [CodeBrix.TomlParse](CodeBrix.TomlParse.md) | Reads, parses, validates, updates and creates TOML 1.1 files: an object serializer, an untyped document model, a lossless syntax tree, and a source generator for trimmed and NativeAOT applications | [`CodeBrix.TomlParse.BsdLicenseForever`](https://www.nuget.org/packages/CodeBrix.TomlParse.BsdLicenseForever) | BSD 2-Clause |
| [CodeBrix.Json.Extensions](CodeBrix.Json.Extensions.md) | Adds attribute-driven polymorphic deserialization and object-identity preservation to `System.Text.Json`, using only its public surface | [`CodeBrix.Json.Extensions.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Json.Extensions.MitLicenseForever) | MIT |
| [CodeBrix.Compression](CodeBrix.Compression.md) | Creates, reads and extracts Zip, GZip, Tar and BZip2 archives, with AES encryption and Zip64, and decompresses legacy DCL and `.Z` data | [`CodeBrix.Compression.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Compression.MitLicenseForever) | MIT |

## Data, storage, networking and services

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.Sqlite](CodeBrix.Sqlite.md) | A managed SQLite library that adds selective encryption, a row mapper, blind-index search and safe live backup to an ordinary SQLite file | [`CodeBrix.Sqlite.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.Sqlite.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.PostgresClient](CodeBrix.PostgresClient.md) | A fully managed ADO.NET data provider for PostgreSQL - pooled data sources, batching, COPY, notifications, replication, multi-host failover and rich type mapping - with a built-in lightweight object mapper | [`CodeBrix.PostgresClient.PostgreSqlLicenseForever`](https://www.nuget.org/packages/CodeBrix.PostgresClient.PostgreSqlLicenseForever) | PostgreSQL License |
| [CodeBrix.Redis](CodeBrix.Redis.md) | A managed Redis client: the RESP protocol, the connection multiplexer with cluster, sentinel and replica awareness, the full command surface, and a distributed lock | [`CodeBrix.Redis.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Redis.MitLicenseForever) | MIT |
| [CodeBrix.Docker](CodeBrix.Docker.md) | A typed, async client for the Docker Engine API over a Unix socket, a Windows named pipe, TCP or an SSH tunnel | [`CodeBrix.Docker.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Docker.MitLicenseForever) | MIT |
| [CodeBrix.SSH](CodeBrix.SSH.md) | A managed SSH-2 client: remote command execution, an interactive shell, SFTP, SCP, port forwarding and NETCONF | [`CodeBrix.SSH.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.SSH.MitLicenseForever) | MIT |
| [CodeBrix.Cryptography](CodeBrix.Cryptography.md) | General-purpose cryptography: ciphers, digests, MACs, signatures, key agreement, post-quantum algorithms, TLS and DTLS, OpenPGP, CMS and X.509 | [`CodeBrix.Cryptography.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Cryptography.MitLicenseForever) | MIT |
| [CodeBrix.Ollama.ModelManager](CodeBrix.Ollama.ModelManager.md) | Downloads large language models into a local store laid out exactly as Ollama's own, derives ONNX, reduced-ONNX, converted-GGUF and quantized models from them, and resolves a model name to the files on disk | [`CodeBrix.Ollama.ModelManager.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Ollama.ModelManager.MitLicenseForever) | MIT |
| [CodeBrix.Ollama.ModelRunner](CodeBrix.Ollama.ModelRunner.md) | Runs a GGUF model in-process over a native engine it ships - chat, tools, embeddings, constrained output, quantizing - and runs ONNX graphs, MIDI music generation and text generation on managed code with nothing installed | [`CodeBrix.Ollama.ModelRunner.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Ollama.ModelRunner.MitLicenseForever) | MIT |
| [CodeBrix.Swarm](CodeBrix.Swarm.md) | Runs a swarm of worker processes across many hosts under one coordinator: a Queen that owns its own web host and sends one-way messages, a Hive per host that starts Workers while the host has room, and the Worker process itself | [`CodeBrix.Swarm.Queen.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Swarm.Queen.MitLicenseForever)<br>[`CodeBrix.Swarm.Hive.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Swarm.Hive.MitLicenseForever)<br>[`CodeBrix.Swarm.Worker.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Swarm.Worker.MitLicenseForever) | MIT |

## Music notation, Scheme, scripting and terminals

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [CodeBrix.LilyPort](CodeBrix.LilyPort.md) | A managed music engraving engine: notation source in, SVG pages and Standard MIDI Files out, entirely in process | [`CodeBrix.LilyPort.GplLicenseForever`](https://www.nuget.org/packages/CodeBrix.LilyPort.GplLicenseForever) | GPL-3.0-only |
| [CodeBrix.LilyScheme](CodeBrix.LilyScheme.md) | A managed Scheme implementation: `syntax-case` macro expansion, the module system, the numeric tower, ports and a modern exception API | [`CodeBrix.LilyScheme.LgplLicenseForever`](https://www.nuget.org/packages/CodeBrix.LilyScheme.LgplLicenseForever) | LGPL-3.0-or-later |
| [CodeBrix.Platform.TclTk](CodeBrix.Platform.TclTk.md) | A managed Tcl interpreter, its `sqlite3` and `pdf4tcl` command extensions, and the classic Tk widget toolkit drawn on SkiaSharp | [`CodeBrix.Platform.TclTk.BsdLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.TclTk.BsdLicenseForever)<br>[`CodeBrix.Platform.TclTk.Extras.BsdLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.TclTk.Extras.BsdLicenseForever)<br>[`CodeBrix.Platform.TkCanvas.BsdLicenseForever`](https://www.nuget.org/packages/CodeBrix.Platform.TkCanvas.BsdLicenseForever) | BSD 2-Clause |
| [CodeBrix.Python](CodeBrix.Python.md) | Embeds a CPython interpreter in a .NET process, marshals values across the boundary, and lets Python code call .NET APIs | [`CodeBrix.Python.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Python.MitLicenseForever) | MIT |
| [CodeBrix.Terminal](CodeBrix.Terminal.md) | An in-memory VT100/VT220/xterm terminal engine: escape-sequence parsing, buffer and scrollback, mouse tracking, input encoding and Unicode text tools | [`CodeBrix.Terminal.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Terminal.MitLicenseForever) | MIT |

## Testing, command line, assemblies and charts

| Library | What it is | Packages | License |
| --- | --- | --- | --- |
| [SilverAssertions](SilverAssertions.md) | States the expected outcome of a unit test as one readable, chainable expression, and throws your own test framework's assertion exception | [`SilverAssertions.ApacheLicenseForever`](https://www.nuget.org/packages/SilverAssertions.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.TestMocks](CodeBrix.TestMocks.md) | Mocking, dynamic proxies, auto-generated test data and xUnit v3 data attributes in one package | [`CodeBrix.TestMocks.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.TestMocks.ApacheLicenseForever) | Apache 2.0 |
| [CodeBrix.ArgumentParser](CodeBrix.ArgumentParser.md) | Turns a `string[] args` into invocations of callbacks you register, generates the matching `--help` text, and models whole sub-command suites | [`CodeBrix.ArgumentParser.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.ArgumentParser.MitLicenseForever) | MIT |
| [CodeBrix.AssemblyTools](CodeBrix.AssemblyTools.md) | Reads, writes and rewrites .NET assemblies: IL, metadata and debug symbols, in a single managed assembly | [`CodeBrix.AssemblyTools.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.AssemblyTools.MitLicenseForever) | MIT |
| [CodeBrix.Plotter](CodeBrix.Plotter.md) | Draws charts, graphs and plots from a `PlotModel` of axes, series, annotations and legends onto a SkiaSharp canvas, or exports them to PNG, JPEG, PDF or SVG | [`CodeBrix.Plotter.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.Plotter.MitLicenseForever) | MIT |

## Platform add-ins that host these libraries

An add-in is a package you reference once in your `.Core` library; it brings a XAML element or a
service, and it brings the standalone library underneath it as an automatic dependency. Use the
add-in when the capability belongs on a page, and the library directly when it does not.

| Add-in | Package | Library underneath |
| --- | --- | --- |
| [Svg](../platform/add-ins/Svg.md) | `CodeBrix.Platform.Svg.ApacheLicenseForever` | [CodeBrix.SkiaSvg](CodeBrix.SkiaSvg.md) |
| [TerminalView](../platform/add-ins/TerminalView.md) | `CodeBrix.Platform.TerminalView.ApacheLicenseForever` | [CodeBrix.Terminal](CodeBrix.Terminal.md) |
| [PlotterView](../platform/add-ins/PlotterView.md) | `CodeBrix.Platform.PlotterView.ApacheLicenseForever` | [CodeBrix.Plotter](CodeBrix.Plotter.md) |
| [AppSettings](../platform/add-ins/AppSettings.md) | `CodeBrix.Platform.AppSettings.ApacheLicenseForever` | [CodeBrix.Sqlite](CodeBrix.Sqlite.md) |
| [AudioPlayer](../platform/add-ins/AudioPlayer.md) | `CodeBrix.Platform.AudioPlayer.ApacheLicenseForever` | [CodeBrix.Audio](CodeBrix.Audio.md); add [CodeBrix.Audio.Opus](CodeBrix.Audio.Opus.md) yourself for `.opus`, and [CodeBrix.Audio.ModestSynth](CodeBrix.Audio.ModestSynth.md) for oscillator groups in a sampler preset |
| [VideoPlayer](../platform/add-ins/VideoPlayer.md) | `CodeBrix.Platform.VideoPlayer.ApacheLicenseForever` | [CodeBrix.VideoPlayback](CodeBrix.VideoPlayback.md); add [CodeBrix.VideoPlayback.Dav1d](CodeBrix.VideoPlayback.Dav1d.md) yourself for AV1 |
| [MediaPlayer](../platform/add-ins/MediaPlayer.md) | `CodeBrix.Platform.MediaPlayer.LgplLicenseForever` | [CodeBrix.Platform.MediaPlayerCore](CodeBrix.Platform.MediaPlayerCore.md) |
| [Graphics3DGL](../platform/add-ins/Graphics3DGL.md) | `CodeBrix.Platform.Graphics3DGL.ApacheLicenseForever` | [CodeBrix.Platform.OpenGL](CodeBrix.Platform.OpenGL.md) |
| [TextLayout](../platform/add-ins/TextLayout.md) | `CodeBrix.Platform.TextLayout.ApacheLicenseForever` | [CodeBrix.Platform.Unicode](CodeBrix.Platform.Unicode.md) supplies the ICU natives it needs |
| [AdvancedTextEdit](../platform/add-ins/AdvancedTextEdit.md) | `CodeBrix.Platform.AdvancedTextEdit.ApacheLicenseForever` | None; it builds on the TextLayout add-in |
| [CommandBar](../platform/add-ins/CommandBar.md) | `CodeBrix.Platform.CommandBar.ApacheLicenseForever` | None; it brings the Svg add-in, and through it [CodeBrix.SkiaSvg](CodeBrix.SkiaSvg.md), to draw vector icons |
| [Graphics2DSK](../platform/add-ins/Graphics2DSK.md) | `CodeBrix.Platform.Graphics2DSK.ApacheLicenseForever` | None |
| [SkiaSharpViews](../platform/add-ins/SkiaSharpViews.md) | `CodeBrix.Platform.SkiaSharp.Views.MitLicenseForever` | None |
| [Lottie](../platform/add-ins/Lottie.md) | `CodeBrix.Platform.Lottie.ApacheLicenseForever` | None |
| [FlexPanel](../platform/add-ins/FlexPanel.md) | `CodeBrix.Platform.FlexPanel.ApacheLicenseForever` | None |
| [WebView](../platform/add-ins/WebView.md) | `CodeBrix.Platform.WebView.ApacheLicenseForever` | None; on Linux it drives the system-installed WPE WebKit engine |

---

**Where to go next**

- [Build a CodeBrix.Platform application](../platform/README.md) - the curriculum that puts these libraries to work
- [Build a CodeBrix.WebPlatform web application](../webplatform/README.md) - the web curriculum and its add-ins
- [Add-ins](../platform/08-add-ins.md) - every add-in at a glance, with what each one adds to a page
- [Repository directory](../repo-directory.md) - each repository's source, tests, samples and documents
- [Licensing](../licensing.md) - the license families and what the package-ID suffix guarantees
