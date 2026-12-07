<sub>[CodeBrix](../../README.md) › [Libraries](README.md) › CodeBrix.WebPlatform.Plotter</sub>

# CodeBrix.WebPlatform.Plotter

**CodeBrix.WebPlatform.Plotter draws charts, graphs and plots in the Rust-to-WebAssembly browser frontend of a CodeBrix.WebPlatform application, through WebGPU.** You describe a plot as a model of axes, series, annotations and legends; the library lays it out, draws it, and makes it interactive, with pan, zoom, a tracker and selection built in. The package brings the Rust crate `codebrix-plotter` to the frontend as a crate bundle that the application's build program registers, so the frontend still builds offline with nothing to download. This page is the catalog entry for the WebAssembly frontend add-in for CodeBrix.WebPlatform; for .NET and CodeBrix.Platform applications, the library to use is [CodeBrix.Plotter](CodeBrix.Plotter.md).

| | |
| --- | --- |
| **Repository** | [ellisnet/CodeBrix.WebPlatform.Plotter](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter) |
| **Packages** | [`CodeBrix.WebPlatform.Plotter.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Plotter.ApacheLicenseForever) |
| **License** | Apache License 2.0; see [License](#license) |
| **Requires** | .NET 10 or later, and what every CodeBrix.WebPlatform application requires: the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for. A browser with WebGPU to show the plots. The package pins `CodeBrix.WebPlatform.Core` and `CodeBrix.WebPlatform.WebGpu.Animation` (and through it `CodeBrix.WebPlatform.WebGpu`) at exact versions |
| **Use it from** | CodeBrix.WebPlatform web applications, through the [Plotter add-in](../webplatform/add-ins/Plotter.md) |

## What it does

- Holds a plot as a `PlotModel` of four collections - axes, series, annotations and legends - updated with its data, laid out and drawn into any rectangle, with every error captured and readable instead of thrown.
- Offers linear, logarithmic, category, date and time, time-span, polar angle and magnitude axes, and color axes (linear, logarithmic, category and value ranges), with gridlines, ticks, label formats, limits, several axes on a side and stacked sub-plots.
- Draws lines (with markers, dashes, gaps, smoothing, labels and a decimator for many points), areas, two- and three-color lines and areas, extrapolation lines, stair steps, stems, linear bars and functions.
- Draws scatter plots with sized and colored points and error bars; bars and columns, stacked and labeled; error, interval, tornado and rectangle bars; box plots and histograms with binning.
- Draws heat maps, contours, colored rectangles and vector fields, high/low, candlestick and volume charts, and pie and doughnut charts.
- Places text, arrow, line, function, polyline, polygon, rectangle, ellipse, point and picture annotations below or above the axes and series, and legends inside or outside the plot in twelve positions, with columns and groups.
- Ships the usual palettes, including the perceptual Viridis, Inferno, Magma, Plasma and Cividis maps, with pens and line styles.
- Draws through WebGPU with crisp gridlines on any screen, text in fonts the application supplies as bytes, sub- and superscripts in titles and labels, and an optional hand-drawn style - all through one drawing interface an application can implement or wrap.
- Handles input with the bindings a web user expects: hover to see values, drag to pan, the wheel to zoom over the plot only, Shift + drag to zoom to a box, double-click to reset, touch to pan, pinch and track, and keys while the plot has the focus. A desktop preset and commands of the application's own are a call away.
- Shows a plot with a Dioxus component, `PlotCanvas`, in a few lines, or as a `PlotLayer` among other layers of a WebGPU canvas - both idle while nothing changes.
- Exports PNG and SVG and hands a file to the browser to save.
- Animates on request, off by default: eased pan, zoom and reset, data transitions and entrance effects.
- Follows live data in rolling windows, with culling and decimation for long traces.
- Accepts series, axes and annotations of the application's own, through the same public traits the library's own elements use.

## When to use it

Use CodeBrix.WebPlatform.Plotter whenever a CodeBrix.WebPlatform frontend turns numbers into a picture: a dashboard, a live instrument trace, a report page, a heat map of measurements. It is a frontend-only library. Nothing of it runs on a backend, and no backend package of the family knows about plots: the backend sends its data as any data - its own request and answer types, SignalR streams - and the frontend puts that data into a `PlotModel`.

What it does not do:

- There is no backend part and no plot-description format.
- WebGPU only, with no WebGL or CPU fallback. A browser without WebGPU shows the family's "WebGPU is not available" message where the plot would be.
- No system fonts and no fallback font. Text is drawn only in fonts the application supplies as bytes; until a font is registered, text is not drawn and the model reports it.
- No JPEG, PDF or BMP output; an application's own backend can make those.
- No bidirectional text reordering within a line.
- No reflection binding (series are filled with values), no source-code generation, no threads and no public events - the tracker callback and commands are the hooks.
- No HTML widgets: the tracker and the zoom rectangle are drawn in the canvas.
- No 3D plots, no maps and no plot import.
- No change notification: after changing a model, the caller invalidates it.
- It fetches nothing, stores nothing and carries no JavaScript.

## Getting started

```bash
dotnet add package CodeBrix.WebPlatform.Plotter.ApacheLicenseForever
```

Add the package to the application's build program - the program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend. The package copies its `plotter-crates/` folder beside the build program; the backend and the frontend do not reference it. The package ID carries the license suffix and the namespace does not: you write `using CodeBrix.WebPlatform.Plotter;`, which holds `PlotterCrates` and `PlotterRustCrate`.

Register the crates before anything is materialized. `PlotterCrates.Register()` registers the WebGpu.Animation package's bundle - which registers the WebGpu package's first - and then its own:

```csharp
using CodeBrix.WebPlatform.Plotter;
using CodeBrix.WebPlatform.FrontendBuilder;

PlotterCrates.Register();                   // before the frontend is materialized
var frontend = new PlatformFrontend(options);
var result = await frontend.MaterializeAsync();
```

Name the crate in the frontend's `Cargo.toml`, beside the Animation crate whose font registry the plots' text is drawn with:

```toml
[dependencies]
codebrix-plotter = "..."            # the version the package's archive carries
codebrix-webgpu-animation = "..."   # the font registry the plots' text is drawn with
```

The smallest plot is a model in a `SharedPlotModel`, the fonts, and a size from the page's CSS:

```rust
use codebrix_plotter::axes::{AxisPosition, LinearAxis};
use codebrix_plotter::browser::PlotCanvas;
use codebrix_plotter::series::LineSeries;
use codebrix_plotter::{DataPoint, PlotModel, SharedPlotModel};
use codebrix_webgpu_animation::text::FontRegistry;
use dioxus::prelude::*;

#[component]
pub fn SinePlot(fonts: FontRegistry) -> Element {
    let model = use_hook(|| {
        let mut m = PlotModel { title: "A sine wave".into(), ..Default::default() };
        m.axes.push(LinearAxis::new(AxisPosition::Bottom));
        m.axes.push(LinearAxis::new(AxisPosition::Left));
        m.series.push(LineSeries::from_points((0..=200).map(|i| {
            let x = i as f64 * 0.05;
            DataPoint::new(x, x.sin())
        })));
        SharedPlotModel::new(m)
    });
    rsx! { PlotCanvas { model: model.clone(), fonts, class: "h-96 w-full" } }
}
```

That plot already pans, zooms, resets and tracks, and it idles: a frame is drawn only when something changed. The `class` sizes the element around the canvas, which the canvas fills.

## Key concepts

### A frontend-only library

The plots live entirely in the frontend. The backend serves its ordinary API in the application's own wire types, through the platform's generated client, and the frontend appends that data to a model and invalidates it. No package on the backend knows about plots, and no plot description travels.

### The model, the shared handle and invalidation

`PlotModel` is a plain owned value. `SharedPlotModel` is the one handle a view and the application both hold - clones are the same model. Nothing watches the model: after a change, call `invalidate_plot(true)` when the data changed or `invalidate_plot(false)` when only the look or layout changed. The view updates once before it draws, however many calls came.

```rust
model.update(|m| { /* change m */ });
model.invalidate_plot(true);        // true: the data changed; false: only the look or layout
```

### Rust conventions of the crate

Members are snake_case fields with their defaults, so `axis.minimum = 0.0` works directly. Each element family is one trait plus a common struct the element holds and dereferences to, so a struct literal nests one level - `LinearAxis { axis: AxisCommon { position: AxisPosition::Left, ..Default::default() }, ..Default::default() }` - and every type has a short constructor as well. Write every literal with `..Default::default()`, because public structs gain fields as the crate grows. Computed values are read through getters such as `actual_minimum()` and `plot_area()`, valid after an update.

### Fonts from bytes, never from the system

Every text of a plot is drawn in fonts of one `FontRegistry` - the Animation crate's - that the application fills from the bytes of TrueType or OpenType files it downloaded itself. Which fonts is the application's choice: it may supply and use fonts of its own, carrying each font file with its license file and naming it in its own notices. The package ships no font. Register the bold face as `"<family> Bold"` so that bold titles find it.

### Text rendering

Text on a canvas and in a PNG export is coverage text by default: each glyph is rasterized once at its size in device pixels and placed on whole device pixels, which keeps small labels as crisp as the page's own text. `TextRendering::Outlines` fills the glyph outlines instead, and text turned at an angle that is not a quarter turn, or above the coverage size limit, falls back to outlines by itself. SVG output writes text either as `<text>` naming the family or as glyph outlines.

### The view: PlotCanvas and PlotLayer

`PlotCanvas` is a Dioxus component that shows one plot on a canvas of its own, with its controller and input. `PlotLayer` is a layer of the [CodeBrix.WebPlatform.WebGpu](CodeBrix.WebPlatform.WebGpu.md) canvas host, for several plots on one canvas or a plot beside other drawing. A closure the model calls while it is drawn - a label formatter, a decorator, a custom series - must use `try_read` or `try_update` on its own `SharedPlotModel`; the plain borrows panic there, which aborts the page.

### Output, animation and live data

`SvgExporter` works anywhere, including on the host; `PngExporter` draws on the GPU and needs the page's GPU context from inside a WebGPU boundary. Animation is opt-in through the model's `animation` field and honors a visitor's reduced-motion setting by default. For streaming data, keep x sorted, append in place, drop old points, set explicit axis limits and use a decimator for dense lines.

## Examples

A frontend application that loads its fonts once, shows a plot and adds data from a button, from the package's AGENT-README:

```rust
use codebrix_plotter::axes::{AxisPosition, LinearAxis};
use codebrix_plotter::browser::PlotCanvas;
use codebrix_plotter::series::LineSeries;
use codebrix_plotter::{DataPoint, PlotModel, PlotterColors, SharedPlotModel};
use codebrix_webgpu_animation::text::FontRegistry;
use dioxus::prelude::*;

pub fn start() {
    dioxus::launch(App);
}

#[component]
fn App() -> Element {
    // The fonts, fetched once and shared (the plot draws no text before they are in).
    let fonts = use_resource(load_fonts); // load_fonts: see FONTS
    let state = fonts.read();
    match &*state {
        Some(Ok(fonts)) => rsx! { Dashboard { fonts: fonts.clone() } },
        Some(Err(message)) => rsx! { p { "The fonts could not be loaded: {message}" } },
        None => rsx! { p { "Loading..." } },
    }
}

#[component]
fn Dashboard(fonts: FontRegistry) -> Element {
    let model = use_hook(|| {
        let mut m = PlotModel { title: "Samples".into(), background: PlotterColors::WHITE, ..Default::default() };
        m.axes.push(LinearAxis::new(AxisPosition::Bottom));
        m.axes.push(LinearAxis::new(AxisPosition::Left));
        m.series.push(LineSeries::default());
        SharedPlotModel::new(m)
    });
    let add = {
        let model = model.clone();
        move |_| {
            model.update(|m| {
                if let Some(line) = m.series.get_as_mut::<LineSeries>(0) {
                    let x = line.points.len() as f64;
                    line.points.push(DataPoint::new(x, (x / 4.0).sin()));
                }
            });
            model.invalidate_plot(true); // the canvas draws one new frame
        }
    };
    rsx! {
        button { onclick: add, "Add a point" }
        PlotCanvas { model: model.clone(), fonts, class: "h-[480px] w-full" }
    }
}
```

The `load_fonts` function that example calls fetches the font files with the application's own call and registers them once; every plot shares the registry:

```rust
use codebrix_webgpu_animation::text::FontRegistry;

/// Fetches the font files (the application's own call: its backend, its generated client ...) and
/// registers them once; every plot shares the registry.
pub async fn load_fonts() -> Result<FontRegistry, String> {
    let fonts = FontRegistry::new();
    fonts.register_font(fetch_bytes("fonts/Roboto-Regular.ttf").await?, Some("Roboto"))?; // first = the default font
    fonts.register_font(fetch_bytes("fonts/Roboto-Bold.ttf").await?, Some("Roboto Bold"))?; // weight 600 and more
    Ok(fonts)
}
```

A build program that registers the crates, builds the site and writes the notices of every crate set the plots bring - the platform's, WebGpu's, Animation's and the Plotter's own - from the package's AGENT-README:

```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using CodeBrix.WebPlatform.FrontendBuilder;
using CodeBrix.WebPlatform.FrontendBuilder.Crates;
using CodeBrix.WebPlatform.Plotter;
using CodeBrix.WebPlatform.WebGpu;
using CodeBrix.WebPlatform.WebGpu.Animation;

public static class Program
{
    public static async Task<int> Main()
    {
        // Before anything is materialized, or the frontend's dependency on codebrix-plotter is
        // "no matching package". It registers the WebGpu and Animation bundles first.
        PlotterCrates.Register();

        var frontend = new PlatformFrontend(new PlatformFrontendOptions
        {
            FrontendDirectory = "frontend",
            BackendAssemblyPath = "backend/MyApp.Api/bin/Release/net10.0/MyApp.Api.dll",
            Output = Console.Out,
        });
        try
        {
            await frontend.MaterializeAsync();
            await frontend.BuildAsync(FrontendConfiguration.Release, "backend/MyApp.Api");
        }
        catch (FrontendBuildException exception)
        {
            Console.Error.WriteLine(exception.Message);
            return 1;
        }

        var notices = string.Join(
            "\n\n\n",
            File.ReadAllText("THIRD-PARTY-NOTICES.txt"),
            PlatformCrates.ReadNotices(),
            WebGpuCrates.ReadNotices(),
            AnimationCrates.ReadNotices(),
            PlotterCrates.ReadNotices());
        frontend.WriteBuiltFile("backend/MyApp.Api", "THIRD-PARTY-NOTICES.txt", notices, FrontendConfiguration.Release);
        return 0;
    }
}
```

An SVG document with the same text measurement the live plot uses, from the package's AGENT-README:

```rust
pub fn svg_document(model: &mut PlotModel, text_measurer: FontTextMeasurer) -> String {
    let exporter = SvgExporter {
        text_measurer: Some(text_measurer), // measured as the live plot measures (None: no text, reported)
        text_mode: SvgTextMode::Text,       // <text> naming the family; Outlines = glyph paths (exact anywhere)
        ..SvgExporter::new(800.0, 500.0)
    };
    exporter.export_to_string(model) // updates the model with its data first, as every exporter does
}
```

## Using it in a CodeBrix.WebPlatform application

The [Plotter add-in page](../webplatform/add-ins/Plotter.md) is the full guide: getting started, axes, the series families, legends and annotations, live data, animation and interaction, export, custom elements, backend data end to end and testing plots. Around it, the track covers the rest of a plotting application:

| Chapter | What it adds for charts |
| --- | --- |
| [03 - Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) | Where the build program registers crate bundles, and how the frontend's `Cargo.toml` names a bundle's crate |
| [04 - The backend contract and the generated client](../webplatform/04-the-backend-contract-and-the-generated-client.md) | The wire types and generated client calls that carry a chart's data to the page |
| [06 - Live updates with SignalR](../webplatform/06-live-updates-with-signalr.md) | Hub streams, the route for live readings into a rolling time window |
| [13 - Splitting for size and speed](../webplatform/13-splitting-for-size-and-speed.md) | Keeping a charting page's heavier code behind a split point |
| [15 - Graphics, animation, games, sound and charts](../webplatform/15-graphics-animation-games-sound-and-charts.md) | Choosing and combining the graphics add-ins, charts among them |

The package pins `CodeBrix.WebPlatform.Core` and `CodeBrix.WebPlatform.WebGpu.Animation` exactly. Take the `CodeBrix.WebPlatform.FrontendBuilder` package of the version of the Core it pins, or NuGet reports a conflict.

## Pitfalls

- Referencing the package from the backend or a library instead of the build program. The `plotter-crates/` folder is copied beside the program that references the package.
- Calling `PlotterCrates.Register()` after `MaterializeAsync`, or not at all. The frontend's `codebrix-plotter` dependency is then "no matching package" for cargo.
- No text in the plot. No font is registered yet, or the plot names a family that is not registered; the plot draws without text and says so in `model.get_last_plot_error()`. Register fonts before the plot shows, or invalidate after registering them.
- Bold titles drawn regular, because no `"<family> Bold"` face is registered for the family they resolve to.
- Changing the model and seeing nothing. There is no change notification; call `invalidate_plot` after every change.
- A panic `the shared plot model is borrowed just now` from a closure that runs inside the model and calls `read`, `update` or a borrow on its own `SharedPlotModel`. Use `try_read` or `try_update` there.
- Building the model in the component body instead of `use_hook`. Every render then makes a new model and the view resets.
- An invisible plot. `PlotCanvas` fills the element its `class` sizes, and a parent of no height shows nothing; give the class a height.
- Struct literals that do not compile, because the common members are one level down. Nest them in `AxisCommon` or `SeriesCommon`, or use the short constructors.
- A bar series whose X axis is the category axis. A `BarSeries`' X axis is the value axis and its Y axis the category axis: put the category axis at the bottom for columns, on the left for bars.
- Polar points as (angle, radius). They are `DataPoint(x = magnitude, y = angle)`.
- Math text as `x^2`. The braces are required: `x^{2}`.
- Date axis values as Unix seconds. A `DateTimeAxis` plots day numbers (`DateTimeAxis::to_double`); a `TimeSpanAxis` plots seconds.
- A plot on a long scrolling page that takes the wheel. Set `leave_wheel_to_page`, and Ctrl + wheel then zooms.
- `export_png` outside a `WebGpuBoundary`, where `use_gpu()` has no context, and an SVG without text because `SvgExporter`'s `text_measurer` was `None`.
- Treating `PlotterCrates.PackageVersion` as SemVer. It is a date stamp.

## Samples and tools in the repository

| Name | What it demonstrates | Where |
| --- | --- | --- |
| PlotterDemo | A complete CodeBrix.WebPlatform application that uses the package the way any application does: a backend that serves the frontend, its fonts and a simulated weather station's data while knowing nothing about plots, a build program that registers the crate bundle, and one Rust and Dioxus frontend | [`samples/PlotterDemo`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/samples/PlotterDemo) |
| PlotterDemo pages | The gallery (every series, axis and annotation type, one page per feature group), interaction, the station page (history by request and live readings by a SignalR stream in a rolling window), custom elements, PNG and SVG export, animation, live data with a benchmark, the two text renderings side by side, and a self-test that writes its result into the page's title | [`frontend/src/pages`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/samples/PlotterDemo/frontend/src/pages) |
| Custom elements | A series, an axis and an annotation written against the plotter's public traits only | [`frontend/src/custom`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/samples/PlotterDemo/frontend/src/custom) |
| Crate unit tests | The crate's own host tests, beside each module | [`codebrix-plotter/src`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/src/CodeBrix.WebPlatform.Plotter/Rust/codebrix-plotter/src) |
| Package tests | Registration, paths and notices, and a real frontend materialized with the bundle and built offline | [`tests/CodeBrix.WebPlatform.Plotter.Tests`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/tests/CodeBrix.WebPlatform.Plotter.Tests) |
| Library checker | The repository's license and vendoring gate, with its tests; maintainer material, not a package | [`libs/CodeBrix.WebPlatform.Plotter.LibraryChecker`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/libs/CodeBrix.WebPlatform.Plotter.LibraryChecker) |

PlotterDemo has its own solution, outside the root solution, its own MAINTAINER-README.txt (building, running, the self-test) and its own THIRD-PARTY-NOTICES.txt for the fonts it carries. It takes the package by exact version, never by a project reference into `src/`. Without WebGPU its plots show "WebGPU is not available".

The repository's blueprints are how-to recipes drawn from PlotterDemo, one file per topic, each recipe with its code and the sample file it came from. Start at [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Index.md):

| Blueprint file | What it covers |
| --- | --- |
| [BLUEPRINTS-Plotter-GettingStarted.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-GettingStarted.md) | The crates the frontend names, fonts fetched once, `PlotCanvas` sizing and input defaults, a registry of charts, and the plot model itself |
| [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-ApplicationAndBuild.md) | The application around the plots: the solution, the build program, the backend, routes, wire types, a controller and a SignalR stream, fonts and notices |
| [BLUEPRINTS-Plotter-Axes.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Axes.md) | Every axis setting, stacked sub-plots and tiers, the axis kinds and label formats |
| [BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md) | Lines, functions, two-color and extrapolated lines, stair steps, stems, areas and scatter plots |
| [BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md) | Columns and bars, the special bar kinds, pie and donut charts, box plots and histograms |
| [BLUEPRINTS-Plotter-ColourAxesAndGridSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-ColourAxesAndGridSeries.md) | Color axes and palettes, heat maps, contours, colored rectangles and vector fields |
| [BLUEPRINTS-Plotter-FinancialAndPolarPlots.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-FinancialAndPolarPlots.md) | High/low bars, candlesticks with a volume pane, and polar plots |
| [BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md) | Legends, every annotation kind, math text, coverage or outline text, and the hand-drawn style |
| [BLUEPRINTS-Plotter-ShowcasesAndPlotPages.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-ShowcasesAndPlotPages.md) | A long page of plots that leaves the wheel to the page, and finished showcase plots |
| [BLUEPRINTS-Plotter-BackendDataEndToEnd.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BackendDataEndToEnd.md) | A history fetched once and a SignalR stream appended to a rolling time window |
| [BLUEPRINTS-Plotter-LiveData.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LiveData.md) | Rolling windows at high rates, explicit limits, a plot layer on a canvas of the page's own, frame costs and benchmarks |
| [BLUEPRINTS-Plotter-AnimationAndInteraction.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-AnimationAndInteraction.md) | The opt-in animations, the input bindings, the tracker, hit tests and selection |
| [BLUEPRINTS-Plotter-CustomElements.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-CustomElements.md) | A series, an axis and an annotation of the application's own, mixed with the library's |
| [BLUEPRINTS-Plotter-Export.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Export.md) | PNG files drawn on the GPU and SVG documents, offered as downloads |
| [BLUEPRINTS-Plotter-TestingPlots.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-TestingPlots.md) | An in-page self-test and every check it runs, native Rust tests and the backend libraries' xUnit tests |
| [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-NotYetCovered.md) | The plotting topics no application in the repository demonstrates, with the AGENT-README section for each |

## Documentation and source

| Document | Where |
| --- | --- |
| Overview (README) | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/README.md) |
| Complete API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/AGENT-README.txt) |
| How-to recipes from the sample | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Index.md) |
| Non-package content in the repository | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/EXTRAS-README.txt) |
| Map of every document in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/README-INDEX.txt) |
| Tests (worked examples of the package) | [tests/CodeBrix.WebPlatform.Plotter.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/tests/CodeBrix.WebPlatform.Plotter.Tests) |
| Samples | [samples/PlotterDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/samples/PlotterDemo) |

The crate's own doc comments are its full reference: run `cargo doc` in a materialized frontend, with `--target wasm32-unknown-unknown` to include `PlotCanvas`. XML documentation ships alongside the .NET assembly.

## License

CodeBrix.WebPlatform.Plotter is licensed under the Apache License 2.0, and the license is also named in the package ID (`CodeBrix.WebPlatform.Plotter.ApacheLicenseForever`). For the provenance and licensing of open source code included in this library, see [THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/THIRD-PARTY-NOTICES.txt) in the repository.

---

**Where to go next**

- [Plotter add-in](../webplatform/add-ins/Plotter.md) - the full guide to charts in a CodeBrix.WebPlatform frontend
- [CodeBrix.WebPlatform.WebGpu](CodeBrix.WebPlatform.WebGpu.md) - the canvas host and the Animation crate the plots are drawn with
- [Library catalog](README.md) - every CodeBrix library by topic
- [ellisnet/CodeBrix.WebPlatform.Plotter on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter) - source, tests and the PlotterDemo sample
