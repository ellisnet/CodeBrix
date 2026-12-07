<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › Plotter</sub>

# Plotter

**The Plotter add-in brings charts, graphs and plots to the Rust-to-WebAssembly frontend of a CodeBrix.WebPlatform application, drawn through WebGPU: a plot model of axes, series, annotations and legends, its rendering, and interaction - pan, zoom, a tracker and selection - built in.** It is a frontend-only library. Your backend sends its data in its own types over its ordinary API, and the frontend puts that data into a plot model and shows it with one component. This page is the full working guide: from the first plot to every axis and series family, live data, data from the backend end to end, export, elements of your own and testing.

| | |
| --- | --- |
| **Package** | [`CodeBrix.WebPlatform.Plotter.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Plotter.ApacheLicenseForever), referenced from the application's build program only |
| **Adds** | The Rust crate `codebrix-plotter` for the frontend - `PlotModel` and `SharedPlotModel`, every axis, series, annotation and legend type, the `PlotCanvas` Dioxus component and the `PlotLayer` canvas layer, the controller and tracker, PNG and SVG output - and, for the build program, `PlotterCrates.Register()` and `PlotterCrates.ReadNotices()` |
| **Requires** | .NET 10 or later and the prerequisites of any CodeBrix.WebPlatform application; a browser with WebGPU; fonts the application supplies as bytes. The package depends on `CodeBrix.WebPlatform.Core.ApacheLicenseForever` and `CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever` (which brings `CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`), each at exactly the version it was built against |

The package follows the platform's rules. Nothing of it runs on the backend, and no backend package of the family knows about plots: there is no plot-description format. The crate reaches the browser through Rust's browser bindings with no JavaScript, never fetches anything and keeps nothing. It draws through WebGPU only - a browser without WebGPU shows the family's "WebGPU is not available" message where the plot would be - and it draws text only in fonts your application hands it.

## Add it to your application

Three things make a frontend able to plot: the package in the build program, one registration call before the frontend is materialized, and the crate named in the frontend's `Cargo.toml`.

### The build program

Add the package to the build program - the program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend. That is where the crates are needed: the package copies its `plotter-crates/` folder (the crate archive and its notices) beside the build program, and the registration call opens the archive from there. The backend and the frontend do not reference the package.

```bash
dotnet add package CodeBrix.WebPlatform.Plotter.ApacheLicenseForever
```

The build program's project file needs the FrontendBuilder and the Plotter package and nothing else. This is the minimum project file from the [AGENT-README](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/AGENT-README.txt):

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever" />
    <PackageReference Include="CodeBrix.WebPlatform.Plotter.ApacheLicenseForever" />
  </ItemGroup>

</Project>
```

Take the FrontendBuilder of the platform version the Plotter package pins: the package depends on Core and on the WebGpu.Animation package at exact versions, and NuGet reports a conflict otherwise. In C# the namespace is `CodeBrix.WebPlatform.Plotter` - the package ID is not a namespace.

### Register the crate bundle before anything is materialized

`PlotterCrates.Register()` registers the WebGpu.Animation package's crate bundle (which registers the WebGpu package's first) and then this package's bundle, named `plotter`. Call it before `MaterializeAsync` and before any build or serve that materializes. Nothing registers itself: a package that is only referenced adds no crate, and the frontend's dependency on `codebrix-plotter` is then "no matching package" for cargo. This complete build program is from the AGENT-README; it registers, materializes, builds and writes the built site's notices.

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

Notice the notices step. The crates this package brings are compiled into the application's WebAssembly file, so their notices belong with the site, and neither the platform's notices nor those of the WebGpu packages cover them. Serve `PlotterCrates.ReadNotices()` after the application's own, the platform's and the WebGpu and Animation packages' notices. Calling `Register()` a second time changes nothing, and `Register()` only records the bundle: the archive is read when the build needs it. After materializing, `MaterializeResult.CrateBundles` holds one outcome per bundle; the one named `plotter` lists the crates it added.

PlotterDemo's build program is a fuller version with the commands `check`, `generate`, `build`, `run` and `serve`; it is the recipe "Register the Plotter crate bundle in the build program before anything is materialized" in [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-ApplicationAndBuild.md). [03 - Project architecture and the build program](../03-project-architecture-and-the-build-program.md) explains crate bundles and the build program's steps.

### Name the crate in the frontend

The frontend names `codebrix-plotter` in its own `Cargo.toml`, beside the Animation crate whose font registry it fills. This is the form the repository's README gives:

```toml
[dependencies]
codebrix-plotter = "..."            # the version the package's archive carries
codebrix-webgpu-animation = "..."   # the font registry the plots' text is drawn with
```

A version requirement that the carried crate meets is enough (`"x.y"`); `MaterializeResult.CrateBundles` lists the versions. Name `codebrix-webgpu` as well only when the frontend uses the canvas host itself - PNG output, several plots on one canvas, or a layer of your own. Do not name the plotter's own dependencies (its palette, geometry, GPU and browser-binding crates): it uses them through its dependencies. Dates and time spans on the date and time-span axes are the `time` crate's types; to name `time` yourself, use exactly the version the platform's crate set carries, with the `parsing` feature when you read RFC 3339 text.

## Using it

The crate's modules follow its areas: the crate root holds `PlotModel`, `SharedPlotModel`, the value types (`DataPoint`, `ScreenPoint`, `PlotterRect`), the colors, pens and line styles, and the input model; `axes`, `series`, `annotations` and `legends` hold the element types; `rendering` holds the drawing trait, the WebGPU context and the exporters; `utilities` holds the format-string translators and date conversions; `animation` holds the opt-in animation options; and `browser` holds `PlotCanvas`, `PlotLayer` and the download helpers. The crate has three parts: a browser-free core (plain Rust, built and tested on the host), `rendering` (also builds on the host), and `browser`, whose component and browser calls compile for `wasm32` only.

### Your first plot

A plot is a model in a `SharedPlotModel`, the fonts, and a size from the page's CSS. This component is the AGENT-README's minimum viable plot:

```rust
use codebrix_plotter::axes::{AxisPosition, LinearAxis};
use codebrix_plotter::browser::PlotCanvas;
use codebrix_plotter::series::LineSeries;
use codebrix_plotter::{DataPoint, PlotModel, SharedPlotModel};
use codebrix_webgpu_animation::text::FontRegistry;
use dioxus::prelude::*;

#[component]
pub fn SinePlot(fonts: FontRegistry) -> Element {
    // One model per mounted component (use_hook): the canvas keeps it; the page changes it.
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
    rsx! {
        // Size the element around the canvas: the canvas fills it.
        PlotCanvas { model: model.clone(), fonts, class: "h-96 w-full" }
    }
}
```

That plot already pans with a drag, zooms with the wheel over the plot area (Ctrl + wheel finer), draws a zoom rectangle with Shift + drag, resets with a double-click, shows a snapping tracker while the pointer hovers, and on touch pans, pinches and tracks. It idles: a frame is drawn only when something changed.

### The plot model and how it changes

`PlotModel` is a plain owned value with four collections - `axes`, `series`, `annotations` and `legends`. You build it, change it and render it; `SharedPlotModel` is the cheap handle that a view and your code both hold (clones are the same model).

The conventions of the crate are worth learning first, because every literal you write follows them:

- **Settings are public fields with defaults.** An empty `String` means "none", and `NaN` means "automatic" for axis limits, steps and font sizes, or "undefined" for a data point (a NaN point breaks a line).
- **Each element holds a common struct and dereferences to it.** A `LinearAxis` holds `axis: AxisCommon`; a `LineSeries` holds `series: SeriesCommon`. So `axis.minimum = 0.0` and `line.title = "a".into()` work directly, but a struct literal nests one level: `LinearAxis { axis: AxisCommon { position: AxisPosition::Left, ..Default::default() }, ..Default::default() }`. Every type also has a short constructor (`LinearAxis::new(position)`, `LineSeries::from_points(..)`, `BarSeries::from_values(..)`).
- **Write every literal with `..Default::default()`.** The public structs gain fields as the crate grows.
- **What the library computes is read through getters** - `actual_minimum()`, `plot_area()`, `actual_color()` - after an update or a render.
- **Errors are captured, never thrown.** Where a call can fail it returns a `Result` whose message says what to do; what goes wrong while updating or rendering is recorded in the model and read with `get_last_plot_error()`. The library never panics on data.
- **There is no change notification.** After you change a model, invalidate it.

The rule of change is one call. Change the model through the handle, then call `invalidate_plot(true)` when the data changed or `invalidate_plot(false)` when only the look or layout did. This function from the AGENT-README appends one point:

```rust
pub fn add_point(shared: &SharedPlotModel, x: f64, y: f64) {
    shared.update(|m| {
        if let Some(line) = m.series.get_as_mut::<LineSeries>(0) {
            line.points.push(DataPoint::new(x, y));
        }
    });
    shared.invalidate_plot(true); // true: the data changed; false: only the look or layout
}
```

Many invalidations before a frame cost one update and one scene. Notice the typed access: `get_as_mut::<LineSeries>(index)` turns the boxed element back into your concrete type, and `get_axis_as_mut::<LinearAxis>(key)` does the same for an axis by key.

> [!WARNING]
> While a model is drawn or updated it is mutably borrowed. A closure the model calls during that time - a label formatter, a filter, a rendering decorator, a function series' function, your own series' code - must not reach the model through its `SharedPlotModel` with `read`, `update`, `borrow` or `borrow_mut`: they panic, and a panic aborts the WebAssembly page. Use `try_read` or `try_update` there (they answer `None` or `Err` while the model is busy), or give the closure what it needs by value. `invalidate_plot` never borrows and is safe from anywhere.

Outside a view, `model.update(true)` and `model.render(&mut rc, rect)` are plain methods. `update` also creates the default axes: an XY series with no horizontal (vertical) axis gets a `LinearAxis` at the bottom (left), a bar-family series with no vertical axis gets a `CategoryAxis` on the left, and a polar plot gets a magnitude and an angle axis. After a render, geometry is readable: `plot_area()`, `plot_bounds()`, `actual_plot_margins()`.

### Show it in a page with PlotCanvas

`PlotCanvas` is the package's one component: a WebGPU canvas with one plot layer, a controller and the input wiring, inside its own WebGPU boundary. Its properties:

| Property | What it is |
| --- | --- |
| `model` | Required: the `SharedPlotModel`. A different handle replaces the shown model |
| `fonts` | Required: the `FontRegistry` the plot's text is drawn in |
| `class` | The size: the classes of the element around the canvas, which the canvas fills |
| `controller` | An `Rc<RefCell<PlotController>>`; default `PlotController::new()`, the web bindings. Share it to change bindings at any time |
| `display_only` | A still plot: no controller, no input, the page keeps the wheel |
| `leave_wheel_to_page` | The plain wheel scrolls the page; Ctrl + wheel, a pinch and the keys zoom |
| `on_tracker` | Receives `Option<TrackerHitResult>` as the tracker shows, moves and hides |
| `on_layer` | Receives the plot's `PlotLayer` once (for export, statistics, the tracker) |
| `layer` | A `PlotLayer` you built yourself (your own looks, a font resolver) |
| `clock` | Your application's canvas clock to drive the plot's animation |
| `layers_below`, `layers_above` | Layers of your own drawn below or above the plot |
| `text_rendering` | Coverage text (the default) or glyph outlines |
| `id`, `label`, `unavailable_class` | The element id, the accessible name (default "Plot": say what it shows), and the class of the box shown without WebGPU |

`fonts`, `controller`, `display_only`, `layer`, `layers_below`, `layers_above` and `clock` are taken at the first render. The model's `background` is the canvas background; left undefined, the page shows through.

PlotterDemo's gallery shows every plot through one card component. This is from [`frontend/src/shell.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/shell.rs); `PlotEntry` is the sample's registry entry (an id, a description and a builder function) and `reference::picture` is the sample's optional reference image beside the plot:

```rust
/// One plot of a gallery page: its catalogue id and description above it, the live plot (800 x 500 CSS pixels, the
/// size of the reference pictures) and, when the reference pictures were chosen, the picture of the same id beside it.
/// The plots take the web bindings, but leave the plain wheel to the page (a gallery page is long and scrolls): zoom
/// with Ctrl + wheel, drag to pan, double-click to reset.
#[component]
fn PlotCard(id: &'static str, fonts: codebrix_webgpu_animation::text::FontRegistry) -> Element {
    let Some(entry): Option<&'static PlotEntry> = crate::pages::entry(id) else {
        return rsx! { p { "There is no plot \"{id}\"." } };
    };
    let model = use_hook(|| SharedPlotModel::new((entry.build)()));
    let picture = reference::picture(id);
    rsx! {
        figure { id: "card-{id}", class: "rounded border border-slate-200 p-3",
            figcaption { class: "mb-2",
                span { class: "font-mono text-sm font-semibold text-slate-800", "{id}" }
                span { class: "ml-2 text-sm text-slate-600", "{entry.description}" }
            }
            div { class: "flex flex-wrap gap-4",
                div { class: "flex flex-col gap-1",
                    if picture.is_some() {
                        span { class: "text-xs text-slate-500", "Live (this library, WebGPU)" }
                    }
                    PlotCanvas { model, fonts, id: "plot-{id}", label: "Catalogue plot {id}", leave_wheel_to_page: true, class: "h-[500px] w-[800px]", unavailable_class: "w-[800px] rounded border border-amber-400 bg-amber-50 p-4 text-amber-900" }
                }
                if let Some(src) = picture {
                    div { class: "flex flex-col gap-1",
                        span { class: "text-xs text-slate-500", "Reference ({id}.png)" }
                        img { id: "reference-{id}", src, width: "800", height: "500", alt: "The reference picture of {id}", class: "h-[500px] w-[800px] border border-slate-200" }
                    }
                }
            }
        }
    }
}
```

Notice that the model is built inside `use_hook`, once per mounted component. Built in the component body instead, every render would make a new model and the canvas would replace the shown one, resetting the view. Notice also `leave_wheel_to_page: true` - right for a long page of plots that scrolls.

A dashboard with many charts does not need a route and a component per chart. PlotterDemo keeps each chart as a plain `fn() -> PlotModel` with an id and a description, grouped into pages in one registry that the navigation, the routes and the self-test all read; the recipe "Keep many charts in a registry: one file per page, one line per page" in [BLUEPRINTS-Plotter-GettingStarted.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-GettingStarted.md) has the whole of it.

### Fonts: one registry, supplied by the application

Every text of a plot - titles, labels, legends, annotations, the tracker - is drawn in fonts of one `FontRegistry` (the Animation crate's type) that your application fills from the bytes of TrueType or OpenType files it downloaded itself. The crate never fetches a font and never uses a system font, and there is no fallback font. Until a font is registered, the plot is drawn without its text and the model's last plot error says what is missing.

Which fonts is your choice: an application may supply and use fonts of its own, carrying each font file with its license file and naming it in its own notices. The package ships no font. PlotterDemo carries Roboto and Open Sans, taken from the [CodeBrix.Platform.Fonts.Roboto](../../libraries/CodeBrix.Platform.Fonts.Roboto.md) and [CodeBrix.Platform.Fonts.OpenSans](../../libraries/CodeBrix.Platform.Fonts.OpenSans.md) repositories, on its backend, and fetches them once at start-up with a generated REST call. From [`frontend/src/fonts.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/fonts.rs):

```rust
use codebrix_webgpu_animation::text::FontRegistry;
use dioxus::prelude::*;

use crate::generated::api::fonts;

/// The fonts: the backend's file name and the family name the registry knows it by, in registration order.
pub const FONT_FILES: [(&str, &str); 3] = [("roboto-regular.ttf", "Roboto"), ("roboto-bold.ttf", "Roboto Bold"), ("opensans-regular.ttf", "Open Sans")];

/// Fetches and registers the fonts.
pub async fn load_fonts() -> Result<FontRegistry, String> {
    let registry = FontRegistry::new();
    for (file, family) in FONT_FILES {
        let bytes = fonts::font_file_bytes(file).await.map_err(|e| format!("The font {family} ({file}) could not be read from the backend: {}", e.message()))?;
        registry.register_font(bytes, Some(family))?;
    }
    Ok(registry)
}

/// The page's font registry, once the fonts are in (a context the application provides).
pub fn use_fonts() -> Option<FontRegistry> {
    let fonts: Resource<Result<FontRegistry, String>> = use_context();
    let state = fonts.read();
    match &*state {
        Some(Ok(registry)) => Some(registry.clone()),
        _ => None,
    }
}

/// Shows what the fonts are doing while they are not there yet.
#[component]
pub fn FontsPending() -> Element {
    let fonts: Resource<Result<FontRegistry, String>> = use_context();
    let state = fonts.read();
    match &*state {
        Some(Err(message)) => rsx! { p { id: "fonts-failed", class: "text-red-700", "{message}" } },
        _ => rsx! { p { id: "fonts-pending", class: "text-sm text-slate-500", "Loading the fonts..." } },
    }
}
```

The root component starts the download once and puts the resource - not its value - into context, from [`frontend/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/main.rs):

```rust
    // The fonts, fetched once from the backend (fonts.rs) and shared by every plot.
    let fonts: Resource<Result<FontRegistry, String>> = use_resource(fonts::load_fonts);
    use_context_provider(|| fonts);
```

and a page waits for them in one line, from [`frontend/src/shell.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/shell.rs):

```rust
    let Some(fonts) = use_fonts() else { return rsx! { FontsPending {} } };
```

How a font is chosen:

- Every element has a `font` (empty means the model's `default_font`) and a `font_weight`; the model's `default_font` empty means the registry's **first** registered font.
- A weight of 600 or more (plot titles are 700) uses a registered "*family* Bold" when there is one. So register the bold face under that name: first font "Roboto", then "Roboto Bold", and bold titles are bold without setting `default_font`.
- An unknown family is not drawn, and the context reports it. A character the font lacks is drawn as the font's missing-glyph box and reported once per font and character.
- Fonts registered later are used from the next scene: invalidate the model after registering them.

`FontRegistry` is a cheap handle, so cloning it into each `PlotCanvas` shares one registry. For full control of the mapping from the family names a plot asks for to registered fonts, `FontTextMeasurer::with_resolver(fonts, resolver)` takes a closure; give such a measurer to a layer with `PlotLayer::with_measurer` and pass the layer to `PlotCanvas`'s `layer` property. The AGENT-README section "FONTS: FROM BYTES, NEVER FROM THE SYSTEM" has the resolver's code, and [09 - Components, forms and styling](../09-components-forms-and-styling.md) covers fonts in the rest of the page.

PlotterDemo gives every model the same background and default font with one helper that each builder ends with. It appears in most of the sample code on this page, so here it is, from [`frontend/src/pages/mod.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/mod.rs):

```rust
/// What the catalogue's harness sets on EVERY model before it is drawn: a white background and the default font
/// "Roboto" (the reference pictures are drawn that way).
pub fn as_in_the_catalogue(mut model: PlotModel) -> PlotModel {
    model.background = codebrix_plotter::PlotterColors::WHITE;
    model.default_font = "Roboto".into();
    model
}
```

The `background` is not painted by the model itself: the view clears with it (the plot layer, the PNG and the SVG output do). An opaque background also helps text quality, because coverage text corrects its edges for the fill under it.

### Sizing and the look of the plot area

`PlotCanvas` fills the element its `class` sizes, so the size of a plot is ordinary CSS: `class: "h-[500px] w-[800px]"` for a fixed size, or a fixed height with `w-full` for a plot that follows the page's width. A parent with no height shows nothing. Screen units throughout the crate are CSS pixels with a top-left origin; the device pixel ratio is the renderer's business, so a plot is sharp on any screen.

Inside the canvas, the model decides the layout. `padding` surrounds everything; `plot_area_border_thickness`, `plot_area_border_color` and `plot_area_background` style the frame; `plot_margins` fixes the margins (NaN on a side is automatic) so that several plots line up exactly. Each axis' `minimum_padding` and `maximum_padding` (fractions of the range, 0.01 by default) give the data room inside the axes. From [`frontend/src/pages/axes_linear.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/axes_linear.rs), where `axis` is the file's helper that makes a `LinearAxis` at a position:

```rust
fn linear_padding() -> PlotModel {
    let mut m = PlotModel {
        title: "Padding and plot area".into(),
        padding: PlotterThickness::new(40.0, 20.0, 40.0, 20.0),
        plot_area_border_thickness: PlotterThickness::uniform(2.0),
        plot_area_border_color: PlotterColors::DARK_GRAY,
        plot_area_background: PlotterColor::from_rgb(250, 245, 230),
        ..Default::default()
    };
    m.axes.push(axis(AxisPosition::Bottom, AxisCommon { minimum_padding: 0.1, maximum_padding: 0.1, ..Default::default() }));
    m.axes.push(axis(AxisPosition::Left, AxisCommon { minimum_padding: 0.1, maximum_padding: 0.1, ..Default::default() }));
    let mut s = LineSeries::from_points([(0.0, 0.0), (1.0, 2.0), (2.0, 1.0), (3.0, 3.0), (4.0, 2.0), (5.0, 4.0)].map(|(x, y)| DataPoint::new(x, y)));
    s.marker_type = MarkerType::Square;
    m.series.push(s);
    as_in_the_catalogue(m)
}
```

`PlotterThickness::new` takes left, top, right, bottom. The title and subtitle are model fields too - `title`, `subtitle`, `title_horizontal_alignment` (`CenteredWithinPlotArea` by default, or `CenteredWithinView`), `title_color`, `title_font_size`, `subtitle_color`, `subtitle_font_size` and their fonts and weights. The recipes "Style the plot title and subtitle" and "Set padding, the plot-area frame and background, and fixed margins" in [BLUEPRINTS-Plotter-GettingStarted.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-GettingStarted.md) have both.

### Axes: linear axes and the options every axis shares

All axis types are in `codebrix_plotter::axes` and implement the trait `Axis`; each holds `axis: AxisCommon` and dereferences to it. The basic plot - a title, two titled linear axes and one titled line - is this, from [`frontend/src/pages/axes_linear.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/axes_linear.rs):

```rust
fn axis(position: AxisPosition, common: AxisCommon) -> LinearAxis {
    LinearAxis { axis: AxisCommon { position, ..common }, ..Default::default() }
}

fn titled(position: AxisPosition, title: &str) -> LinearAxis {
    axis(position, AxisCommon { title: title.into(), ..Default::default() })
}

fn points(range: std::ops::RangeInclusive<i32>, f: impl Fn(i32) -> (f64, f64)) -> Vec<DataPoint> {
    range.map(|i| {
        let (x, y) = f(i);
        DataPoint::new(x, y)
    }).collect()
}

/// The model linear-basic.
pub fn linear_basic() -> PlotModel {
    let mut m = PlotModel { title: "Linear axes".into(), ..Default::default() };
    m.axes.push(titled(AxisPosition::Bottom, "x"));
    m.axes.push(titled(AxisPosition::Left, "y"));
    let mut s = LineSeries::from_points(points(0..=100, |i| (0.1 * i as f64, (0.1 * i as f64).sin())));
    s.title = "sin(x)".into();
    m.series.push(s);
    as_in_the_catalogue(m)
}
```

The series names no axis keys, so it uses the default axes of each orientation. When the automatic range and ticks are not what the reader needs, fix them: `minimum`, `maximum`, `major_step` and `minor_step` (NaN, the default, means automatic). From the same file:

```rust
fn linear_explicit_steps() -> PlotModel {
    let mut m = PlotModel { title: "Explicit range and steps".into(), ..Default::default() };
    m.axes.push(axis(
        AxisPosition::Bottom,
        AxisCommon { minimum: 0.0, maximum: 10.0, major_step: 2.0, minor_step: 0.5, major_gridline_style: LineStyle::Solid, minor_gridline_style: LineStyle::Dot, ..Default::default() },
    ));
    m.axes.push(axis(AxisPosition::Left, AxisCommon { minimum: -1.5, maximum: 1.5, major_step: 0.5, minor_step: 0.1, major_gridline_style: LineStyle::Solid, ..Default::default() }));
    m.series.push(LineSeries::from_points(points(0..=200, |i| {
        let x = 0.05 * i as f64;
        (x, x.sin())
    })));
    as_in_the_catalogue(m)
}
```

Notice that gridlines are off by default (`LineStyle::None`): `major_gridline_style` and `minor_gridline_style` switch them on. A pan or zoom sets the axis' view range, which wins over `minimum` and `maximum` until `reset()` - which a double-click does.

The members every axis shares, grouped:

| Group | Members |
| --- | --- |
| Identity and place | `position` (Left, Right, Top, Bottom), `position_tier`, `key`, `title`, `unit`, `title_format_string`, `layer` (below or above the series) |
| Range | `minimum`, `maximum`; `absolute_minimum`, `absolute_maximum` (hard pan and zoom limits); `minimum_range`, `maximum_range` (how far a user may zoom); `minimum_padding`, `maximum_padding` |
| Ticks | `major_step`, `minor_step`, `interval_length` (roughly 60 screen units per major step), `maximum_major_interval_count`, `major_tick_size`, `minor_tick_size`, `tick_style` |
| Lines | `major_gridline_style`, `minor_gridline_style`, `axisline_style`, `extra_gridlines` and their colors and thicknesses; `position_at_zero_crossing` (axes through the origin) |
| Labels | `string_format`, `label_formatter`, `angle` (label rotation), `use_super_exponential_format`, `filter_function`, `filter_min_value`, `filter_max_value` |
| Behavior | `is_axis_visible`, `is_pan_enabled`, `is_zoom_enabled`; `start_position`, `end_position` (fractions of the plot area, for stacked sub-plots) |

A reversed axis is `start_position` 1 and `end_position` 0. From code, every axis has `pan(delta)`, `zoom(scale)`, `zoom_range(x0, x1)`, `zoom_at(factor, x)` and `reset()`, and the model has `pan_all_axes`, `zoom_all_axes` and `reset_all_axes`; a meaningless pan or zoom is ignored, and after a change by your code you invalidate the plot with `false`. `set_view_range(min, max)` on the common struct sets the view directly. Every axis setting, with a plot for each - axes on the top and the right, reversal, tick density, axes through the origin, extra gridlines, axes above the series, titles and units, turned labels - is in [BLUEPRINTS-Plotter-Axes.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Axes.md).

### Logarithmic axes

For data that spans orders of magnitude - exponential growth, power laws, frequencies - use `LogarithmicAxis::new(position)` (base 10) or `LogarithmicAxis::with_base(position, 2.0)`. From [`frontend/src/pages/axes_log.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/axes_log.rs):

```rust
fn log_axis(position: AxisPosition, title: &str, minor: LineStyle) -> LogarithmicAxis {
    let mut a = LogarithmicAxis::new(position);
    a.title = title.into();
    a.major_gridline_style = LineStyle::Solid;
    a.minor_gridline_style = minor;
    a
}

fn log_y() -> PlotModel {
    let mut m = PlotModel { title: "Logarithmic y axis".into(), ..Default::default() };
    m.axes.push(LinearAxis { axis: AxisCommon { position: AxisPosition::Bottom, title: "x".into(), ..Default::default() }, ..Default::default() });
    m.axes.push(log_axis(AxisPosition::Left, "10^x", LineStyle::Dot));
    m.series.push(LineSeries::from_points((0..=50).map(|i| {
        let x = 0.1 * i as f64;
        DataPoint::new(x, 10f64.powf(x))
    })));
    as_in_the_catalogue(m)
}
```

The same file draws a log-log plot of two power laws with `log_axis` on both sides. Minor gridlines mark the values between the powers. Values of zero or below are not valid on a logarithmic axis: they are left out of its range and not drawn, so keep the data positive. A logarithmic axis pans and zooms in log space, keeping the point under the pointer in place.

### Category axes

Discrete categories - months, regions, products - go on a `CategoryAxis`, usually under bars or columns. `labels` holds one label per category in order; `gap_width` is the gap between neighboring categories' bars as a fraction of the bar width; `is_tick_centered` puts the ticks and gridlines on the categories instead of between them. This example is from the AGENT-README:

```rust
let mut c = CategoryAxis::with_labels(AxisPosition::Bottom, ["North", "South", "East", "West"]);
c.key = "regions".into();
c.gap_width = 0.5;
```

Category values are the category indexes 0, 1, 2 and so on; a value that is not an integer names no category. Long labels turn with `angle` (degrees). Bars and columns on a category axis are under "Bar and column series" below, and the recipe "Label a category axis and draw columns on it" in [BLUEPRINTS-Plotter-Axes.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Axes.md) shows angled labels, gap widths and centered ticks.

### Date and time axes

A `DateTimeAxis` plots day numbers - days since 1899-12-30, with fractions for the time of day - not Unix seconds. Convert with the axis' functions over the `time` crate's types: `DateTimeAxis::to_double(PrimitiveDateTime)`, `to_double_utc(OffsetDateTime)`, `create_data_point(date, y)`, and `to_date_time(v, precision)` back. `with_interval(position, interval_type, format)` sets the tick unit (`DateTimeIntervalType::Auto`, `Milliseconds`, `Seconds`, `Minutes`, `Hours`, `Days`, `Weeks`, `Months`, `Years`) and the label format. This plot of thirty days is from the AGENT-README:

```rust
use time::macros::datetime;   // or OffsetDateTime::parse(text, &Rfc3339) with the `parsing` feature
use time::Duration;

let mut model = PlotModel::new();
let mut x = DateTimeAxis::with_interval(AxisPosition::Bottom, DateTimeIntervalType::Days, "yyyy-MM-dd");
x.key = "time".into();
model.axes.push(x);
model.axes.push(LinearAxis::new(AxisPosition::Left));
let start = datetime!(2026-01-01 0:00);
model.series.push(LineSeries {
    series: SeriesCommon { x_axis_key: "time".into(), ..Default::default() },
    points: (0..30).map(|day| DateTimeAxis::create_data_point(start + Duration::days(day), (day as f64).sqrt())).collect(),
    ..Default::default()
});
```

Notice the key: the axis is keyed "time" and the series names it in `x_axis_key`. An empty format takes the interval type's default format, and `DateTimeIntervalType::Auto` chooses everything. The axis also has `minor_interval_type`, `first_day_of_week`, `calendar_week_rule`, and `time_zone` - a fixed `time::UtcOffset` that moves the labels, not the ticks. A window of 60 seconds on this axis is `60.0 / 86_400.0` axis units. Days, weeks, months with turned labels and the automatic interval are each a plot in the recipe "Plot against dates and times" in [BLUEPRINTS-Plotter-Axes.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Axes.md).

### Time-span axes

When the x axis is a duration - elapsed minutes of a run, seconds of a recording - use a `TimeSpanAxis`. Its values are seconds, converted with `TimeSpanAxis::to_double(Duration)` and back with `to_time_span(v)`. From the AGENT-README:

```rust
let mut x = TimeSpanAxis::new(AxisPosition::Bottom);
x.string_format = "h:mm".into(); // the axis escapes ':' and '.' itself
let points: Vec<DataPoint> = (0..=8).map(|i| DataPoint::new(TimeSpanAxis::to_double(Duration::minutes(15 * i)), i as f64)).collect();
```

In a time-span format every character other than the placeholders must be quoted or escaped; the axis escapes `:` and `.` itself, so `"h:mm"` works on it. The utility `format_time_span` does not, so there you write `"hh\\:mm\\:ss"` in Rust source.

### Several axes: keys, stacked sub-plots and tiers

A series picks its axes by key (`x_axis_key`, `y_axis_key`; empty means the default axis of that orientation). Several axes on one side share it by `start_position` and `end_position` (fractions of the plot area) - stacked sub-plots that pan together in x - or stack outwards by `position_tier`. From the AGENT-README:

```rust
model.axes.push(LinearAxis::new(AxisPosition::Bottom));
model.axes.push(LinearAxis { axis: AxisCommon { position: AxisPosition::Left, key: "upper".into(), start_position: 0.55, end_position: 1.0, ..Default::default() }, ..Default::default() });
model.axes.push(LinearAxis { axis: AxisCommon { position: AxisPosition::Left, key: "lower".into(), start_position: 0.0, end_position: 0.45, ..Default::default() }, ..Default::default() });
model.series.push(LineSeries { series: SeriesCommon { y_axis_key: "upper".into(), ..Default::default() }, points: upper_points, ..Default::default() });
model.series.push(LineSeries { series: SeriesCommon { y_axis_key: "lower".into(), ..Default::default() }, points: lower_points, ..Default::default() });
```

The same mechanism draws a price pane over a volume pane (under "Financial series" below) and a Bode plot's two panes on one shared logarithmic x axis (the recipe "Stack two panes on one shared logarithmic x axis (a Bode plot)" in [BLUEPRINTS-Plotter-ShowcasesAndPlotPages.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-ShowcasesAndPlotPages.md)). `PlotType::Cartesian` on the model gives the default axes the same scale, so a circle stays round.

### Label formats

A label is the axis' `label_formatter` closure's text when there is one, otherwise `string_format` translated by the library. The format strings are .NET format strings - for axis `string_format`, `label_format_string`, `tracker_format_string` and `title_format_string` - translated under the invariant culture (`.` decimal point, `,` group separator; there is no culture setting). The translators are public in `codebrix_plotter::utilities`, and these lines from the AGENT-README show what each format gives:

```rust
assert_eq!(format_number(1234.5678, "N2")?, "1,234.57");
assert_eq!(format_number(0.125, "0.00")?, "0.13");
assert_eq!(format_date_time(datetime!(2026-03-04 05:06:07), "yyyy-MM-dd HH:mm")?, "2026-03-04 05:06");
assert_eq!(format_time_span(Duration::seconds(3725), "hh\\:mm\\:ss")?, "01:02:05");
assert_eq!(format_composite("{0}: {1:0.0} °C", &[&"Probe", &21.456])?, "Probe: 21.5 °C");
assert!(format_number(5.0, "C2").is_err()); // currency depends on a culture: refused, with a message
```

A format the translator cannot handle - the currency format `C`, the integer formats `D`, `X` and `B`, an unknown letter, an unclosed quote, `z` on a date without an offset - is an error that names it, reported through `get_last_plot_error()` while the plot is still drawn; never a silent guess. A closure is the full escape, from the AGENT-README:

```rust
let mut y = LinearAxis::new(AxisPosition::Left);
y.label_formatter = Some(Rc::new(|v: f64| format!("{:.0} k", v / 1000.0)));
```

Three switches cover common needs without a closure: `use_super_exponential_format` writes large values as powers of ten with a superscript; `format_as_fractions` with `fraction_unit = PI` and `fraction_unit_symbol = "π"` labels in fractions of pi; and `filter_min_value`, `filter_max_value` or `filter_function` hide some labels. Labels, titles and units are drawn as math text, so `x^{2}` works in an axis title. Each switch has a plot in [BLUEPRINTS-Plotter-Axes.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Axes.md).

### The series families at a glance

All series are in `codebrix_plotter::series` and implement the trait `Series`. The most common mistake is guessing the member you fill, so this table pairs each series with it. There is no data binding: fill these directly from your own data, for example `data.iter().map(|d| DataPoint::new(d.t, d.v)).collect()`.

| Series | Fill | Item type and constructor |
| --- | --- | --- |
| `LineSeries`, `StairStepSeries`, `StemSeries` | `points` | `DataPoint`; `from_points(iter)` |
| `AreaSeries` | `points`, plus `points2` or `constant_y2` | `DataPoint`; `from_points(iter)` |
| `TwoColorLineSeries`, `ThreeColorLineSeries`, `TwoColorAreaSeries` | `points` and the limits | `DataPoint` |
| `ExtrapolationLineSeries` | `points`, `intervals` | `DataPoint`, `DataRange` |
| `LinearBarSeries` | `points` | `DataPoint` |
| `FunctionSeries` | the constructor | `new(f, x0, x1, dx, title)`, `with_count`, `parametric` |
| `ScatterSeries` | `points` | `ScatterPoint::new(x, y).with_size(s).with_value(v)` |
| `ScatterErrorSeries` | `points` | `ScatterErrorPoint::new(x, y, ex, ey)` |
| `BarSeries` | `items` | `BarItem::new(v)`; `from_values(..)` |
| `ErrorBarSeries`, `IntervalBarSeries`, `TornadoBarSeries`, `RectangleBarSeries` | `items` | `ErrorBarItem`, `IntervalBarItem`, `TornadoBarItem`, `RectangleBarItem` |
| `BoxPlotSeries` | `items` | `BoxPlotItem::new(x, lower_whisker, box_bottom, median, box_top, upper_whisker)` |
| `HistogramSeries` | `items` | `HistogramItem`; `HistogramHelpers::collect` |
| `HeatMapSeries` | `data`, `x0`, `x1`, `y0`, `y1` | `ValueGrid`; `new(x0, x1, y0, y1, data)` |
| `ContourSeries` | `data`, `column_coordinates`, `row_coordinates` | `ValueGrid`, `Vec<f64>` |
| `RectangleSeries`, `VectorSeries` | `items` | `RectangleItem`, `VectorItem` |
| `HighLowSeries`, `CandleStickSeries` | `items` | `HighLowItem::new(x, high, low, open, close)` |
| `VolumeSeries` | `items` (or `append(item)`) | `OhlcvItem::new(x, open, high, low, close, buy_volume, sell_volume)` |
| `PieSeries` | `slices` | `PieSlice::new(label, value)`; `from_slices([(label, value), ..])` |

Every series has `title` (in the legend), `is_visible`, `render_in_legend`, `legend_key`, `series_group_name`, `tracker_format_string`, `x_axis_key` and `y_axis_key`. A color left at `PlotterColors::AUTOMATIC` - the default of `color`, `fill` and `marker_fill` - takes the next color of the model's `default_colors` cycle at update; read what was chosen with `actual_color()` afterwards. Transposition is driven by the axes: a series whose x axis is vertical is drawn transposed.

### Line series

A line series has `points`, `color`, `stroke_thickness` (2), `line_style`, `dashes` (in multiples of the thickness), markers (`marker_type`, `marker_size`, `marker_fill`, `marker_stroke`), smoothing (`interpolation_algorithm`), point labels (`label_format_string`: `{0}` x, `{1}` y) and `line_legend_position` (the title at the line's end instead of a legend). This literal from the AGENT-README sets most of them:

```rust
LineSeries {
    series: SeriesCommon { title: "Measured".into(), ..Default::default() },
    points: vec![DataPoint::new(0.0, 1.0), DataPoint::new(1.0, 3.0), DataPoint::new(2.0, 2.0)],
    color: PlotterColors::STEEL_BLUE,   // AUTOMATIC (the default) takes the model's next colour
    line_style: LineStyle::Dash,
    marker_type: MarkerType::Circle,
    marker_size: 4.0,
    interpolation_algorithm: Some(InterpolationAlgorithms::canonical_spline()), // smoothing
    label_format_string: "{1:0.0}".into(), // a label at every point: {0} x, {1} y
    ..Default::default()
}
```

A NaN point breaks the line; `broken_line_color`, `broken_line_style` and `broken_line_thickness` bridge the gap instead. For many points, the decimator draws one segment per pixel column:

```rust
let mut s = LineSeries::from_points(samples.iter().enumerate().map(|(i, v)| DataPoint::new(i as f64, *v)));
s.decimator = Some(Rc::new(Decimator::decimate)); // one segment per pixel column
s.marker_type = MarkerType::None;
```

A line whose x values are sorted is culled to the visible window by binary search, so a zoomed-in view of a long line draws only what is in view. `FunctionSeries` samples a function into its line, and its `parametric` form draws curves such as a circle:

```rust
let explicit = FunctionSeries::new(|x| (-x * x).exp(), -3.0, 3.0, 0.01, "exp(-x²)");
let circle = FunctionSeries::parametric(f64::cos, f64::sin, 0.0, std::f64::consts::TAU, 0.01, "circle");
```

The line family has more members: `TwoColorLineSeries` (above and below a `limit`), `ThreeColorLineSeries` (`limit_lo`, `limit_hi`), `ExtrapolationLineSeries` (dashed `intervals`), `StairStepSeries`, `StemSeries` (stems from a `base`) and `LinearBarSeries` (bars on a numeric x axis). Each composed series holds a `LineSeries` and reaches its members through `Deref`, so `stair.color = ..` works. Every style, dash pattern, marker (including a custom outline), gap, spline, label and the hundred-thousand-point decimator plot is in [BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md).

### Area series

`AreaSeries` fills under a line: down to a baseline (`constant_y2`, 0 by default) or to a second line (`points2`) for a band; `fill` is automatic (the line's color at reduced alpha). `TwoColorAreaSeries` fills above and below a limit in two colors. From the AGENT-README, an area and a two-color line:

```rust
let mut area = AreaSeries::from_points((0..50).map(|i| DataPoint::new(i as f64, (i as f64 / 5.0).sin() + 2.0)));
area.constant_y2 = 0.0; // filled down to y = 0 (or fill `points2` for a band)
let mut two = TwoColorLineSeries::from_points((0..50).map(|i| DataPoint::new(i as f64, (i as f64 / 5.0).sin())));
two.limit = 0.0; // above in `color`, below in `color2`
two.color = PlotterColors::RED;
two.color2 = PlotterColors::BLUE;
```

A broken area (NaN points) is filled run by run. Bands between two lines, stacked areas and two-color areas are recipes in [BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md).

### Scatter series

`ScatterSeries` draws a marker per `ScatterPoint`: a size of its own (NaN means `marker_size`), a value (which picks the fill through a color axis), and a tag. `marker_type` defaults to `Square`; `bin_size` above 0 draws one marker per screen cell for dense clouds. From the AGENT-README, a spiral with per-point sizes:

```rust
let mut s = ScatterSeries::from_points((0..200).map(|i| {
    let t = i as f64 * 0.1;
    ScatterPoint::new(t.cos() * t, t.sin() * t).with_size(2.0 + (i % 5) as f64)
}));
s.marker_type = MarkerType::Diamond;
```

`ScatterErrorSeries` adds `error_x` and `error_y` per point (the bar's whole length). Markers are `None`, `Circle`, `Square`, `Diamond`, `Triangle`, `Cross`, `Plus`, `Star` and `Custom`; the stroke-only `Cross`, `Plus` and `Star` are drawn in the series' color with the automatic stroke. Bubble charts, points colored by value and error bars are in [BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LineAreaAndScatterSeries.md).

### Bar and column series

`BarSeries` is one transposable series for bars and columns. Its **x axis is the value axis and its y axis the category axis**: put the `CategoryAxis` at the bottom for columns, on the left for bars. Bar series on one category axis share each category's slot side by side; `is_stacked` series of one `stack_group` stack. This stacked, labeled column chart is from the AGENT-README:

```rust
let mut model = PlotModel::new();
// Columns: the categories at the bottom; bars: put the category axis on the left instead.
let mut quarters = CategoryAxis::with_labels(AxisPosition::Bottom, ["Q1", "Q2", "Q3", "Q4"]);
quarters.key = "q".into();
model.axes.push(quarters);
model.axes.push(LinearAxis { axis: AxisCommon { position: AxisPosition::Left, key: "v".into(), minimum_padding: 0.0, ..Default::default() }, ..Default::default() });
for (title, values) in [("2025", [5.0, 7.0, 6.0, 8.0]), ("2026", [6.0, 8.0, 7.5, 9.0])] {
    model.series.push(BarSeries {
        series: SeriesCommon { title: title.into(), x_axis_key: "v".into(), y_axis_key: "q".into(), ..Default::default() },
        items: values.iter().map(|v| BarItem::new(*v)).collect(),
        is_stacked: true,               // the two series stack per quarter
        label_format_string: "{0}".into(),
        label_placement: LabelPlacement::Inside,
        ..Default::default()
    });
}
```

Notice the keys: `x_axis_key` names the value axis "v", `y_axis_key` the category axis "q". With the category axis on the left and only one axis per orientation, no keys are needed - this horizontal bar chart from [`frontend/src/pages/series_bar.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/series_bar.rs) names none:

```rust
const REGIONS: [&str; 4] = ["North", "South", "East", "West"];

fn titled(title: &str, values: impl IntoIterator<Item = f64>) -> BarSeries {
    BarSeries { series: SeriesCommon { title: title.into(), ..Default::default() }, ..BarSeries::from_values(values) }
}

fn bar_horizontal() -> PlotModel {
    let mut m = PlotModel { title: "Horizontal bars".into(), ..Default::default() };
    m.axes.push(CategoryAxis::with_labels(AxisPosition::Left, REGIONS));
    m.axes.push(LinearAxis { axis: AxisCommon { position: AxisPosition::Bottom, minimum_padding: 0.0, maximum_padding: 0.06, extra_gridlines: vec![0.0], ..Default::default() }, ..Default::default() });
    m.series.push(titled("2025", [120.0, 95.0, 140.0, 70.0]));
    m.series.push(titled("2026", [150.0, 88.0, 165.0, 102.0]));
    m.legends.push(Legend::new(LegendPosition::BottomRight, LegendPlacement::Inside));
    as_in_the_catalogue(m)
}
```

> [!TIP]
> `SeriesCommon { title, ..Default::default() }` inside a bar-family literal replaces the bar series' own tracker format with the XY one. To keep it, write `..BarSeries::default().series` inside the `SeriesCommon` literal instead.

Bars also take `negative_fill_color`, `base_value`, `label_placement` (`Outside`, `Inside`, `Middle`, `Base`), `label_angle` and `label_color`. The bar family adds `ErrorBarSeries` (whiskers), `IntervalBarSeries` (a Gantt-like chart), `TornadoBarSeries` (a sensitivity chart) and `RectangleBarSeries` (free rectangles on two value axes). Grouping, stack groups, negative bars, labels, bars from a base value and each of the family are in [BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md).

### Pie and donut charts

A pie is not an XY series: its model has no axes. `PieSeries::from_slices([(label, value), ..])` makes the slices; `inner_diameter` above 0 makes a donut; a slice's `is_exploded` with the series' `exploded_distance` pulls it out; `start_angle` and `angle_span` draw a half pie or gauge. PlotterDemo's pie page builds every chart with one helper that takes a closure to change the series, from [`frontend/src/pages/series_pie.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/series_pie.rs):

```rust
fn pie(title: &str, set: impl FnOnce(&mut PieSeries)) -> PlotModel {
    let mut s = PieSeries::from_slices([("Africa", 1030.0), ("Americas", 929.0), ("Asia", 4157.0), ("Europe", 739.0), ("Oceania", 35.0)]);
    set(&mut s);
    let mut m = PlotModel { title: title.into(), ..Default::default() };
    m.series.push(s);
    as_in_the_catalogue(m)
}
```

and a donut with a color per slice from the same file:

```rust
fn pie_donut() -> PlotModel {
    pie("Donut", |p| {
        p.inner_diameter = 0.5;
        p.stroke = PlotterColors::WHITE;
        p.stroke_thickness = 2.0;
        p.inside_label_position = 0.75;
        for (slice, fill) in p.slices.iter_mut().zip([PlotterColors::STEEL_BLUE, PlotterColors::DARK_ORANGE, PlotterColors::SEA_GREEN, PlotterColors::INDIAN_RED, PlotterColors::MEDIUM_PURPLE]) {
            slice.fill = fill;
        }
    })
}
```

The label formats take `{0}` the value, `{1}` the label and `{2}` the percentage: `inside_label_format` is `"{1}"` and `outside_label_format` `"{2:0} %"` by default. A negative `angle_span` draws the slices counter-clockwise. Exploded slices, label formats and the half pie are in [BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md).

### Statistical series

`BoxPlotSeries` draws distributions side by side - median, quartiles, whiskers, outliers and an optional mean - and `HistogramSeries` draws binned counts. `HistogramHelpers::create_uniform_bins(start, end, count)` makes the bin edges and `HistogramHelpers::collect(samples, bins, &options)` counts samples into items; both return a `Result`. From the AGENT-README:

```rust
let bins = HistogramHelpers::create_uniform_bins(0.0, 10.0, 20)?;
let options = BinningOptions::new(BinningOutlierMode::CountOutliers, BinningIntervalType::InclusiveLowerBound, BinningExtremeValueMode::IncludeExtremeValues);
let histogram = HistogramSeries::from_items(HistogramHelpers::collect(samples.iter().copied(), bins, &options)?);
let boxes = BoxPlotSeries::from_items([
    BoxPlotItem::new(0.0, 1.0, 2.5, 3.0, 3.8, 5.0).with_mean(3.1).with_outliers([6.5, 7.0]),
    BoxPlotItem::new(1.0, 0.5, 2.0, 2.6, 3.0, 4.0),
]);
```

Box plots style with `fill`, `stroke`, `box_width`, `whisker_width`, `show_median_as_dot`, `show_mean_as_dot`, `outlier_type` and `outlier_size`. A histogram's `color_mapping` closure colors each bin by a rule. PlotterDemo writes a helper error into the plot's subtitle so the reader sees why a histogram is empty; that and the styled box plot are in [BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BarPieAndStatisticalSeries.md).

### Heat maps and contours

Grid series read a `utilities::ValueGrid`, indexed `grid[(i, j)]` with `i` along x: `ValueGrid::new(width, height)`, `from_fn(w, h, |i, j| ..)` or `from_columns(columns)`. `ArrayBuilder::create_vector(x0, x1, n)` and `ArrayBuilder::evaluate(f, &xs, &ys)` build axes and fields. A `HeatMapSeries` colors the grid through a color axis; a `ContourSeries` traces its iso-lines. From the AGENT-README, a contour plot over a heat map of the same field:

```rust
let mut model = PlotModel::new();
model.axes.push(LinearColorAxis::new(AxisPosition::Right, PlotterPalettes::jet(100)));
let xs = ArrayBuilder::create_vector(-3.0, 3.0, 61);
let ys = ArrayBuilder::create_vector(-3.0, 3.0, 61);
let peaks = ArrayBuilder::evaluate(|x, y| (-(x * x + y * y)).exp() * (2.0 * x).cos(), &xs, &ys);
// data[i, j]: i runs along x, j along y.
model.series.push(HeatMapSeries::new(-3.0, 3.0, -3.0, 3.0, peaks.clone()));
let mut contours = ContourSeries::new(peaks, xs, ys);
contours.contour_level_step = 0.2;
contours.color = PlotterColors::BLACK;
model.series.push(contours);
```

A heat map has `interpolate` (true by default), `coordinate_definition` (`Center`: x0..x1 are the first and last cell centers; `Edge`: the outer edges) and `render_method` (`Bitmap`, one picture rebuilt only when the data changes - never on a pan or zoom - or `Rectangles`, with optional cell labels sized by `label_font_size` as a fraction of the cell height). A contour series takes explicit `contour_levels` or a `contour_level_step`, `contour_colors`, and labels with `label_format_string` and `label_background`. `RectangleSeries` colors irregular rectangles by value and `VectorSeries` draws arrows over a grid; both are in [BLUEPRINTS-Plotter-ColourAxesAndGridSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-ColourAxesAndGridSeries.md), with every heat map form.

### Financial series

`HighLowSeries` and `CandleStickSeries` both take `HighLowItem::new(x, high, low, open, close)`; candles add `increasing_color`, `decreasing_color` and `candle_width` (0: 0.8 of the smallest x step). `VolumeSeries` takes `OhlcvItem`s with buy and sell volume, drawn `Combined`, `Stacked` or `PositiveNegative`, and `append(item)` adds a bar while streaming (an item out of x order is an error). From the AGENT-README:

```rust
let mut s = CandleStickSeries::from_items((0..30).map(|day| {
    let x = day as f64;
    let open = 100.0 + (x / 3.0).sin() * 5.0;
    let close = open + (x / 2.0).cos() * 2.0;
    HighLowItem::new(x, open.max(close) + 1.0, open.min(close) - 1.0, open, close)
}));
s.increasing_color = PlotterColors::SEA_GREEN;
```

The classic trading chart - price above, volume below, on one date axis - is two panes on the left. From [`frontend/src/pages/series_financial.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/series_financial.rs), where `high_low_items` and `volume_items` turn the sample's pseudo-random walk into items:

```rust
/// A left axis with a key, a title and a start / end position (a pane).
fn pane(key: &str, start: f64, end: f64, title: &str) -> LinearAxis {
    let mut a = LinearAxis::new(AxisPosition::Left);
    a.key = key.into();
    a.start_position = start;
    a.end_position = end;
    a.title = title.into();
    a
}
```

```rust
fn candlestick_volume() -> PlotModel {
    let mut m = PlotModel { title: "OHLC with volume".into(), ..Default::default() };
    let mut t = DateTimeAxis::new(AxisPosition::Bottom);
    t.string_format = "MM-dd".into();
    t.key = "t".into();
    m.axes.push(t);
    m.axes.push(pane("price", 0.30, 1.0, "Price"));
    m.axes.push(pane("volume", 0.0, 0.25, "Volume"));
    // t(i) = ToDouble(date(2026,1,5) + i days).
    let start = PrimitiveDateTime::new(Date::from_calendar_date(2026, Month::January, 5).unwrap_or(Date::MIN), Time::MIDNIGHT);
    let t = move |i: usize| DateTimeAxis::to_double(start + Duration::days(i as i64));
    let mut c = CandleStickSeries::from_items(high_low_items(t));
    c.x_axis_key = "t".into();
    c.y_axis_key = "price".into();
    c.increasing_color = PlotterColors::DARK_GREEN;
    c.decreasing_color = PlotterColors::RED;
    m.series.push(c);
    let mut v = VolumeSeries::from_items(volume_items(t));
    v.x_axis_key = "t".into();
    v.y_axis_key = "volume".into();
    v.volume_style = VolumeStyle::PositiveNegative;
    m.series.push(v);
    as_in_the_catalogue(m)
}
```

Items sorted by x are culled to the visible window. The volume styles are in [BLUEPRINTS-Plotter-FinancialAndPolarPlots.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-FinancialAndPolarPlots.md).

### Polar plots

Set `plot_type: PlotType::Polar` and give an `AngleAxis` and a `MagnitudeAxis` (or let the model create them). A polar point is `DataPoint(x = MAGNITUDE, y = ANGLE)` in the angle axis' units, the magnitude axis being the series' x axis; line, area and scatter series draw in a polar plot unchanged. From the AGENT-README:

```rust
let mut model = PlotModel { plot_type: PlotType::Polar, ..Default::default() };
model.axes.push(AngleAxis::with_range(0.0, 360.0, 0.0, 360.0, 45.0)); // degrees, a spoke every 45
model.axes.push(MagnitudeAxis::new());
model.series.push(LineSeries::from_points((0..=360).map(|a| DataPoint::new(a as f64 / 36.0, a as f64))));
```

`AngleAxis::with_range(min, max, start_angle, end_angle, major_step)` maps a value range onto drawn angles, so a half circle is 0..180 on both and radians are `with_range(0.0, 2.0 * PI, 0.0, 360.0, PI / 4.0)` with fraction labels. `MagnitudeAxis::with_range(0.0, f64::NAN)` takes its maximum from the data. Pan and zoom are off on the polar axes by default; the full-plot-area variants (`AngleAxisFullPlotArea`, `MagnitudeAxisFullPlotArea`, with `midshift_h` and `midshift_v`) fill the rectangle and pan. Each form is in [BLUEPRINTS-Plotter-FinancialAndPolarPlots.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-FinancialAndPolarPlots.md).

### Color axes and palettes

A color axis maps a value to a color for the heat map, contour, rectangle, vector, scatter and scatter-error series. A series finds it by `color_axis_key` or takes the model's first color axis; no color axis is an XY axis, and its position is where it draws its color bar. There are four:

| Color axis | For |
| --- | --- |
| `LinearColorAxis::new(position, palette)` | A continuous scale; `minimum`, `maximum`, `high_color` and `low_color` for values outside it, `invalid_number_color` |
| `LogarithmicColorAxis::new(position, palette)` | Data spanning decades |
| `CategoryColorAxis::new(position, labels, palette)` | Named classes, one color each |
| `RangeColorAxis` | Explicit value bands: `add_range(lower, upper, color)` |

A scatter plot colored by a value, from the AGENT-README:

```rust
let mut model = PlotModel::new();
model.axes.push(LinearColorAxis::new(AxisPosition::Right, PlotterPalettes::viridis(200)));
model.series.push(ScatterSeries::from_points((0..100).map(|i| {
    let x = i as f64 / 10.0;
    ScatterPoint::new(x, x.sin()).with_value(x) // the value picks the colour
})));
```

and explicit bands with distinct colors outside them, from [`frontend/src/pages/colour_axes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/colour_axes.rs), where `xy` is the sample's helper that makes a model with two linear axes and `Lcg` its seeded pseudo-random source:

```rust
fn coloraxis_range() -> PlotModel {
    let mut m = xy("Range colour axis");
    let mut r = RangeColorAxis::new(AxisPosition::Right);
    r.key = "r".into();
    r.low_color = PlotterColors::BLACK;
    r.high_color = PlotterColors::MAGENTA;
    r.add_range(-5.0, 0.0, PlotterColors::BLUE);
    r.add_range(0.0, 5.0, PlotterColors::GREEN);
    r.add_range(5.0, 10.0, PlotterColors::RED);
    m.axes.push(r);
    let mut rng = Lcg(71);
    let mut s = ScatterSeries { marker_type: MarkerType::Circle, marker_size: 5.0, color_axis_key: "r".into(), ..Default::default() };
    for _ in 0..150 {
        let x = 10.0 * rng.u();
        let y = 10.0 * rng.u();
        // ScatterPoint(x, y, size = NaN, value = x + y - 7): NaN size = the series' marker size.
        s.points.push(ScatterPoint::new(x, y).with_value(x + y - 7.0));
    }
    m.series.push(s);
    as_in_the_catalogue(m)
}
```

`render_as_image = true` draws a color bar of many colors as one cached picture. The palettes are `PlotterPalettes` makers that take a number of colors - `black_white_red`, `blue_white_red`, `cool`, `gray`, `hot`, `hue`, `hue_distinct`, `jet`, `rainbow`, and the perceptual `viridis`, `inferno`, `magma`, `plasma` and `cividis` - plus the fixed `blue_white_red31()`, `hot64()` and `hue64()`. Make your own from the AGENT-README's forms:

```rust
PlotterPalettes::viridis(256)
PlotterPalettes::jet(64).reverse()
PlotterPalette::interpolate(100, &[PlotterColors::NAVY, PlotterColors::WHITE, PlotterColors::DARK_RED])
```

`PlotterColor` is straight-alpha sRGB bytes, made with `from_rgb`, `from_argb` (alpha first), `from_hsv` or `parse` (`"#RGB"`, `"#RRGGBB"`, `"#AARRGGBB"`, `"r,g,b"` and the color names), and changed with `interpolate`, `change_opacity`, `change_intensity` and their siblings. Two sentinels matter: `PlotterColors::UNDEFINED` draws nothing, and `PlotterColors::AUTOMATIC` takes the color from the model's cycle. Translucent colors blend in linear light, the WebGpu family's canvas convention, so a see-through fill over white looks paler than the same color blended in sRGB values; give a fill more alpha, or an opaque lighter color, where that matters. A dark plot is a dark `background`, a light `text_color` and a color cycle of your own in `default_colors`. Every color axis form and the palette strip are in [BLUEPRINTS-Plotter-ColourAxesAndGridSeries.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-ColourAxesAndGridSeries.md).

### Legends

A model shows each legend in `model.legends` while `is_legend_visible`. `Legend::new(position, placement)` places it at one of twelve positions (`TopLeft`, `TopCenter`, `TopRight`, `BottomLeft`, `BottomCenter`, `BottomRight`, `LeftTop`, `LeftMiddle`, `LeftBottom`, `RightTop` by default, `RightMiddle`, `RightBottom`), `Inside` the plot area or `Outside`, where it takes space from the plot. From the AGENT-README:

```rust
let mut legend = Legend::new(LegendPosition::BottomCenter, LegendPlacement::Outside);
legend.legend_orientation = LegendOrientation::Horizontal;
legend.legend_title = "Probes".into();
legend.legend_background = PlotterColor::from_argb(200, 255, 255, 255);
legend.legend_border = PlotterColors::GRAY;
model.legends.push(legend); // every series with an empty legend_key belongs to it
```

A series belongs to every legend whose `key` equals its `legend_key` (empty matches only empty), which splits the series between two legends; a series with `render_in_legend` false or an empty title takes no entry. Series of one `series_group_name` are listed under that name as a heading. A legend also takes `legend_item_order`, `legend_symbol_placement`, `legend_item_alignment`, `legend_max_width` (a horizontal legend wraps into rows) and its own fonts and colors - legend text uses the legend's font, not the series'. Each is a recipe in [BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md).

### Annotations

Annotations are drawn in data coordinates through their axes, so they pan and zoom with the plot. Each has a `layer` (`BelowAxes`, `BelowSeries`, or `AboveSeries` by default), axis keys, and `clip_by_x_axis` / `clip_by_y_axis` (false lets it reach outside that axis' range, still inside the model's area). The types:

| Annotation | Draws |
| --- | --- |
| `TextAnnotation::new(text, position)` | Text in a box (a black one-pixel box by default; `stroke_thickness` 0 for none), with rotation, padding and offset |
| `LineAnnotation::horizontal(y)`, `vertical(x)`, `linear(slope, intercept)` | A reference line with optional text, limited by `minimum_x` .. `maximum_y` |
| `FunctionAnnotation::new(type, f)` | `y = f(x)` across the x axis (`EquationX`) or `x = f(y)` (`EquationY`) |
| `ArrowAnnotation::new(start, end)` | An arrow with text |
| `PolylineAnnotation`, `PolygonAnnotation` | A path or a filled shape from points |
| `RectangleAnnotation::new(min_x, max_x, min_y, max_y)` | A box; an infinite bound is the axis' end, so a vertical band is `NEG_INFINITY..INFINITY` in y |
| `EllipseAnnotation::new(x, y, width, height)` | An ellipse in data units |
| `PointAnnotation::new(x, y)` | A marker with text |
| `ImageAnnotation::new(image, x, y)` | A picture, positioned in data, screen or relative units |

A reference line, a shaded band, a note, an arrow and a function line, from the AGENT-README:

```rust
let mut limit = LineAnnotation::horizontal(0.8);
limit.text = "limit".into(); // the text members come through Deref (Path -> Textual)
limit.color = PlotterColors::RED;
limit.line_style = LineStyle::Solid;
model.annotations.push(limit);

let mut band = RectangleAnnotation::new(2.0, 4.0, f64::NEG_INFINITY, f64::INFINITY); // infinite = the axis' end
band.fill = PlotterColor::from_argb(40, 30, 144, 255);
band.layer = AnnotationLayer::BelowSeries;
model.annotations.push(band);

model.annotations.push(TextAnnotation::new("peak", DataPoint::new(1.57, 1.0)));

let mut arrow = ArrowAnnotation::new(DataPoint::new(3.0, -0.5), DataPoint::new(4.71, -1.0));
arrow.text = "minimum".into();
model.annotations.push(arrow);

// EquationX draws y = f(x) across the x axis' range.
model.annotations.push(FunctionAnnotation::new(FunctionAnnotationType::EquationX, |x| 0.1 * x));
```

Notice `band.layer = AnnotationLayer::BelowSeries`: a shaded band belongs under the data. Pictures are `PlotterImage` values of decoded straight-alpha RGBA pixels (`PlotterImage::from_rgba(width, height, pixels)`); decode a PNG or JPEG file with the WebGpu crate's `decode_png` or `decode_jpeg`, because the library has no codecs of its own. Every annotation type, its styling, its layer and the reach outside the axes are in [BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md).

### Text: math text, coverage text and the hand-drawn style

**Math text.** `x^{2}` is a superscript and `H_{2}O` a subscript. The braces are required (`x^2` stays literal); braces do not nest and there is no escape. The model's title and subtitle, axis titles and labels, legend titles and entries, and text annotations are drawn as math text; path and shape annotations, series labels, heat-map and contour labels and the tracker are plain. An element of your own calls `draw_math_text` with `draw_text`'s arguments.

**Coverage text or outlines.** Every text the plot draws - on the canvas and in a PNG - is coverage text by default: each glyph is rasterized once into the renderer's glyph atlas at its size in device pixels and placed on whole device pixels, so small, upright, repeated plot text is crisp and matches the weight of the page's own text. Glyph outlines are one setting away, and the layout is the same either way. From the AGENT-README, the setting in each place it applies:

```rust
PlotCanvas { model, fonts, text_rendering: TextRendering::Outlines, .. }   // plot and tracker
layer.set_text_rendering(TextRendering::Outlines)          // a PlotLayer (scene built again)
PngExporter { text_rendering: TextRendering::Outlines, ..PngExporter::new(w, h) }
context.set_text_rendering(TextRendering::Outlines)        // a WebGpuRenderContext of your own
```

Coverage text falls back to outlines by itself for a text turned by an angle that is not a quarter turn (labels at 45 degrees), for a glyph above 64 device pixels, and in a few other cases; nothing breaks. An opaque model background gives coverage text the best edges.

**The hand-drawn style.** One call draws lines, polygons, rectangles and ellipses wobbly, seeded per shape so a still plot never shimmers:

```rust
model.use_hand_drawn_style(XkcdRenderingOptions { distortion_factor: 5.0, ..Default::default() });
```

It leaves the fonts alone unless you register a hand-written font and name it in the options. A rendering decorator of your own (`model.rendering_decorator`) wraps the context a plot is drawn into, and the AGENT-README section "RENDERING" shows one that draws every text in gray. The recipes for math text, coverage or outline text and the hand-drawn style are in [BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LegendsAnnotationsAndText.md).

### Interaction: pan, zoom and the controller

A `PlotController` turns gestures into commands, and `PlotController::new()` - what `PlotCanvas` uses - holds the web bindings a web user expects:

| Gesture | Command |
| --- | --- |
| Pointer over the plot, no button | The tracker follows, snapping to points |
| Left drag | Pan |
| Shift + left drag | Zoom to a rectangle |
| Left double-click | Reset the axes under the pointer |
| Wheel; Ctrl + wheel | Zoom; zoom finer (over the plot only) |
| Touch | One finger pans, a pinch zooms about its center, a tap or hold shows the tracker |
| A or Home | Reset |
| Arrows; Ctrl + arrows | Pan; pan finer |
| `+` or `=`, `-` (main keyboard and keypad); with Ctrl | Zoom in, zoom out; finer |
| Right, middle, Back and Forward buttons; PageUp, PageDown | Nothing: the browser keeps its context menu, auto-scroll, navigation and page scrolling |

A wheel notch zooms by a factor of 1.12, the zoom keys by a factor of 1 plus or minus 0.12 about the middle, the arrows pan by a tenth of the plot area, and the tracker finds a series within 20 screen units. The keys act while the canvas has the focus (it takes the focus when pressed), and only the keys the controller binds are kept from the page. The wheel is claimed only where it would act - over the plot area, or over an axis that can zoom - so elsewhere on the canvas the page scrolls; `leave_wheel_to_page` gives the plain wheel to the page everywhere.

`PlotController::with_desktop_bindings()`, or `bind_desktop_defaults()` on an existing controller, switches to a desktop preset: the left button tracks (Ctrl: a free tracker, Shift: points only), the right button or Alt + left pans, the middle button or Ctrl + right zooms to a rectangle, and the Back and Forward buttons zoom; `bind_web_defaults()` goes back. PlotterDemo's interaction page shares one controller with its canvas and switches at run time, from [`frontend/src/pages/interaction.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/interaction.rs):

```rust
/// The page.
#[component]
pub fn InteractionPage() -> Element {
    let model = use_hook(|| SharedPlotModel::new(interaction_model()));
    let controller = use_hook(|| Rc::new(RefCell::new(PlotController::new())));
    let mut desktop = use_signal(|| false);
    let mut leave_wheel = use_signal(|| false);
    let mut tracker = use_signal(|| Option::<TrackerHitResult>::None);
    let Some(fonts) = use_fonts() else { return rsx! { FontsPending {} } };
    let toggle_bindings = {
        let controller = controller.clone();
        move |_| {
            let now_desktop = !desktop();
            if now_desktop {
                controller.borrow_mut().bind_desktop_defaults();
            } else {
                controller.borrow_mut().bind_web_defaults();
            }
            desktop.set(now_desktop);
        }
    };
```

and the page's reset button, from the same file:

```rust
    let reset = {
        let model = model.clone();
        move |_| {
            model.update(|m| m.reset_all_axes());
            model.invalidate_plot(false);
        }
    };
```

Notice that the change counts at once because the canvas holds the same controller - including whether the right button keeps the browser's context menu. `PlotCanvas` takes `controller` at its first render, so change bindings on the shared controller, never by handing in a new one.

You build a table of your own from `PlotController::without_bindings()`, and unbind single gestures with `unbind_mouse_down`, `unbind_mouse_enter`, `unbind_command` and their siblings. From the AGENT-README:

```rust
let mut own = PlotController::without_bindings(); // nothing bound: build your own table
own.bind_mouse_down(PlotterMouseButton::Left, PlotCommands::zoom_rectangle());
own.bind_mouse_down_clicks(PlotterMouseButton::Left, PlotterModifierKeys::NONE, 2, PlotCommands::reset_at());
own.bind_mouse_wheel(PlotCommands::zoom_wheel());
own.bind_key_down_modifiers(PlotterKey::R, PlotterModifierKeys::CONTROL, PlotCommands::reset());
```

A command of your own is a `DelegatePlotCommand`, bound like any command; the argument type decides the gesture kind. This one, from the AGENT-README, puts the view back when Space is pressed:

```rust
// A command of the application's own: Space puts the view back and redraws.
let home = DelegatePlotCommand::new("Home view", |view: &mut dyn PlotView, _controller: &mut PlotController, args: &mut PlotterKeyEventArgs| {
    if let Some(model) = view.actual_model() {
        model.update(|m| m.reset_all_axes());
        view.invalidate_plot(false);
    }
    args.handled = true;
});
controller.bind_key_down(PlotterKey::Space, home);
```

No command of the library writes the clipboard; a command of yours may, through `view.set_clipboard_text(..)`, and the browser may refuse (no user gesture, an insecure page) - then `browser::last_clipboard_error()` says why. Switching presets, leaving the wheel to a scrolling page, a reset button and a key bound to a clipboard command are in [BLUEPRINTS-Plotter-AnimationAndInteraction.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-AnimationAndInteraction.md).

### The tracker, hit testing and selection

The tracker is drawn in the canvas and also handed to `PlotCanvas`'s `on_tracker` as a `TrackerHitResult` - the series and item, the data point, the screen position and `text`, the series' `tracker_format_string` filled in - and `None` when it hides. Showing its text in the page takes a signal and one property, from [`frontend/src/pages/interaction.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/interaction.rs):

```rust
    let mut tracker = use_signal(|| Option::<TrackerHitResult>::None);
```

```rust
            on_tracker: move |hit: Option<TrackerHitResult>| tracker.set(hit),
            id: "interaction-plot",
            label: "An interactive plot: drag to pan, wheel to zoom, Shift + drag to zoom a rectangle, double-click to reset",
            class: "mt-3 h-[480px] w-full rounded border border-slate-200",
            unavailable_class: "mt-3 rounded border border-amber-400 bg-amber-50 p-4 text-amber-900",
        }
        p { id: "tracker-readout", class: "mt-2 min-h-6 font-mono text-sm text-slate-700",
            match tracker() {
                Some(hit) => hit.text.replace('\n', "  "),
                None => "(no tracker)".to_string(),
            }
        }
```

The tracker's look is replaceable: `layer.set_tracker_look(Some(..))` takes a closure that draws through the render context, and the default look is `draw_default_tracker`. From the AGENT-README, a ring of your own and then the default box and lines:

```rust
layer.set_tracker_look(Some(Rc::new(|rc: &mut dyn RenderContext, hit, ctx| {
    // A marker ring of our own, then the default box and lines.
    let p = hit.position;
    rc.draw_ellipse(PlotterRect::new(p.x - 8.0, p.y - 8.0, 16.0, 16.0), PlotterColors::UNDEFINED, PlotterColor::from_rgb(220, 20, 60), 2.0, EdgeRenderingMode::Automatic);
    draw_default_tracker(rc, hit, ctx);
})));
```

For an HTML tooltip of your own, take the hit from `on_tracker` and set a look that draws nothing; the library ships no HTML widget.

**Hit testing** answers from what each element drew last, so it is valid after a render: `model.hit_test_first(&HitTestArguments::new(point, tolerance))` returns the topmost `HitTestResult`, whose `element` is an `ElementRef` (`Series(i)`, `Annotation(i)`, `Legend(i)`, `Axis(i)`) and whose `item` is the item index. Series and annotations answer, and a legend answers its entries. **Selection** is on every element: `select()`, `select_item(i)`, `clear_selection()`, `is_item_selected(i)`; a selected element or item is drawn in `model.selection_color`. This helper from the AGENT-README selects what is under a point:

```rust
pub fn select_under(model: &mut PlotModel, point: ScreenPoint) -> Option<ElementRef> {
    // Valid after a render: elements answer from what they drew last; topmost first.
    let hit = model.hit_test_first(&HitTestArguments::new(point, 10.0))?;
    model.clear_selection();
    let element = model.element_mut(hit.element)?; // the PlotElementCommon of what was hit
    match (element.selection_mode, hit.item) {
        (SelectionMode::All, _) | (_, None) => element.select(),
        (_, Some(item)) => element.select_item(item), // one bar, one point ...
    }
    Some(hit.element) // drawn in model.selection_color at the next render
}
```

A gesture holds one command, so binding a click command to the left button replaces the drag-to-pan. To keep the pan, PlotterDemo's custom-elements page selects from DOM handlers on a wrapper around the `PlotCanvas`: `onmousedown` notes where the button went down, and `onclick` selects only when the pointer has not moved, running the hit test inside `model.try_update(..)` and then `invalidate_plot(false)`. That page, with a "what is under the pointer" readout, is the recipe "Select the element or item under a click, but not after a drag" in [BLUEPRINTS-Plotter-AnimationAndInteraction.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-AnimationAndInteraction.md).

### Animation

Three kinds of plot animation are opt-in and off by default - with them off the library behaves exactly as without them: **eased view** (pan, zoom and reset ease), **data transitions** (after `invalidate_plot(true)` the old values ease into the new) and **entrances** (lines draw on, bars grow, a pie sweeps). The switch is the model's `animation` field, a `PlotAnimationOptions`. From the AGENT-README, each kind with a curve of its own:

```rust
pub fn animate(model: &mut PlotModel) {
    model.animation = PlotAnimationOptions {
        eased_view: Some(PlotAnimationOptions::DEFAULT_EASED_VIEW), // pan, zoom and reset ease (0.25 s)
        data_transitions: Some(AnimationCurve::new(0.4, EasingKind::CubicInOut)), // old data eases into new
        entrance: Some(EntranceOptions { stagger: 0.1, ..PlotAnimationOptions::DEFAULT_ENTRANCE }), // lines draw on, bars grow
        ..Default::default() // honour_reduced_motion: true
    };
}
```

`PlotAnimationOptions::all()` switches every kind on with its default curve, and `PlotAnimationOptions::none()` is the default. `honour_reduced_motion` is true by default: nothing animates for a visitor whose browser asks for reduced motion (`layer.set_reduced_motion_override` answers for the browser when you need to). `PlotCanvas` runs its own clock only while something animates, so a still plot still costs no frame.

Programmatic changes ease the same way as the user's gestures. From [`frontend/src/pages/animation.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/animation.rs), the reset, zoom and replay buttons over several models:

```rust
    let on_reset = {
        let models = models.clone();
        move |_| {
            for model in &models {
                model.update(|m| m.ease_view_change(|m| m.reset_all_axes()));
                model.invalidate_plot(false);
            }
        }
    };
    let on_zoom = {
        let models = models.clone();
        move |_| {
            for model in [&models[0], &models[3]] {
                model.update(|m| m.ease_view_change(|m| m.zoom_all_axes(1.6)));
                model.invalidate_plot(false);
            }
        }
    };
    let on_replay = {
        let models = models.clone();
        move |_| {
            for model in &models {
                model.update(|m| m.replay_entrance());
                model.invalidate_plot(false);
            }
        }
    };
```

The axis' view holds the target, so the end of an eased zoom is exactly what the same call gives without animation, and wheel notches during an ease add up on the target. For data transitions, replace each series' values in place and invalidate with `true`: values of the same length ease point by point, added points grow, and removed points drop at once. Box plots, high/low, candlesticks, volume, heat maps, contours, rectangles and vectors are not animated.

Nothing drawn reads a clock: every animation runs on the model's animation clock, which the views move with their canvas clocks before each frame. Give `PlotCanvas` your application's `clock` to drive a plot from the page's own clock - pause, step, seek and slow motion all follow. Exports show the final states even in the middle of an animation. Turning kinds on per choice, pushing options into every model, feeding new data and driving a plot from the page's clock are in [BLUEPRINTS-Plotter-AnimationAndInteraction.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-AnimationAndInteraction.md).

> [!IMPORTANT]
> Keep data transitions off for streaming plots: every batch of new values would start a new transition.

### Live and streaming data

The plot is drawn as vector geometry by the Animation crate's GPU renderer, and the library does the work that keeps a still plot free and a moving one light: a still plot draws no frame (its canvas idles), a scene is built only when something changed, series keep their screen buffers between frames, a line with sorted x is culled to the view by binary search, text is measured and laid out once, and a heat map picture is rebuilt only with its data.

The streaming recipe has five parts:

1. **Append in place.** Push the new values onto the series' `points` and drop the points that left the window; reserve the capacity once.
2. **Set the axis limits explicitly** to the window, so the axes do not re-range from the data each frame.
3. **Keep x sorted**, so the visible window is found by binary search.
4. **Give dense traces a decimator**, so what is drawn stays about one segment per pixel column whatever the point count.
5. **Invalidate once per batch** of values with `invalidate_plot(true)`, not once per value.

PlotterDemo's live page streams four simulated signals at rates up to a million samples a second into a rolling window. Its model has explicit limits on both axes and one line per channel, from [`frontend/src/pages/live/signals.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/live/signals.rs):

```rust
/// The live plot's model: a time axis (bottom, seconds) and a voltage axis (left), both with explicit limits, one line
/// series per trace (1 px, the channel's colour), a legend inside at the top left.
pub fn live_model(settings: &LiveSettings) -> PlotModel {
    let mut m = PlotModel { title: "Live signals".into(), ..Default::default() };
    m.axes.push(LinearAxis {
        axis: AxisCommon { position: AxisPosition::Bottom, key: "t".into(), title: "Time".into(), unit: "s".into(), major_gridline_style: LineStyle::Solid, major_gridline_color: PlotterColors::GAINSBORO, minimum: 0.0, maximum: settings.window_seconds, ..Default::default() },
        ..Default::default()
    });
    m.axes.push(LinearAxis {
        axis: AxisCommon { position: AxisPosition::Left, key: "v".into(), title: "Signal".into(), unit: "V".into(), major_gridline_style: LineStyle::Solid, major_gridline_color: PlotterColors::GAINSBORO, minimum: -5.0, maximum: 5.0, ..Default::default() },
        ..Default::default()
    });
    for (i, (title, color)) in CHANNEL_LOOKS.iter().enumerate().take(settings.traces.clamp(1, CHANNELS)) {
        let series = SeriesCommon { title: (*title).into(), x_axis_key: "t".into(), y_axis_key: "v".into(), is_visible: settings.shown[i], ..Default::default() };
        m.series.push(LineSeries { series, color: *color, stroke_thickness: 1.0, ..Default::default() });
    }
    m.legends.push(Legend::new(LegendPosition::TopLeft, LegendPlacement::Inside));
    m.background = PlotterColors::WHITE;
    m.default_font = "Roboto".into();
    m
}
```

The function is browser-free, so the page, its benchmark and native tests all call it. The heart of the page appends every sample up to the frame's data time and rolls the window in place, from the same file:

```rust
    /// Appends every sample up to data time `t` to every series (in place), drops the points that left the window
    /// when a series is full, updates the block summaries. A jump of more than a window (a tab that was hidden)
    /// starts at the newest window. The number of samples appended per channel.
    pub fn advance_to(&mut self, model: &mut PlotModel, t: f64) -> u64 {
        let rate = self.settings.sample_rate;
        let end = (t * rate).floor() as u64 + 1;
        let w = self.settings.window_points() as u64;
        if end <= self.next_index {
            return 0;
        }
        if end - self.next_index > w {
            self.next_index = end - w;
            for i in 0..model.series.len() {
                if let Some(s) = model.series.get_as_mut::<LineSeries>(i) {
                    s.points.clear();
                }
            }
            for b in &mut self.blocks {
                b.clear();
            }
        }
        let start = self.next_index;
        let hold = self.hold_limit();
        let window_start = (end - 1) as f64 / rate - self.settings.window_seconds;
        for c in 0..model.series.len() {
            let Some(s) = model.series.get_as_mut::<LineSeries>(c) else { continue };
            for i in start..end {
                let v = sample(c, i, rate);
                s.points.push(DataPoint::new(i as f64 / rate, v));
                let blocks = &mut self.blocks[c];
                match blocks.back_mut() {
                    Some(b) if b.last / self.block_size == i / self.block_size => {
                        b.last = i;
                        b.min = b.min.min(v);
                        b.max = b.max.max(v);
                    }
                    _ => blocks.push_back(Block { last: i, min: v, max: v }),
                }
            }
            if s.points.len() > hold {
                // Keep one point before the window so the line runs in from the left edge.
                let keep_from = s.points.partition_point(|p| p.x < window_start).saturating_sub(1);
                let n = s.points.len();
                s.points.copy_within(keep_from..n, 0);
                s.points.truncate(n - keep_from);
            }
            let oldest = (window_start * rate).floor().max(0.0) as u64;
            let blocks = &mut self.blocks[c];
            while blocks.front().is_some_and(|b| b.last < oldest) {
                blocks.pop_front();
            }
        }
        self.next_index = end;
        self.data_time = (end - 1) as f64 / rate;
        self.appended += end - start;
        end - start
    }
```

Notice three things. The old points are moved down with `copy_within` and `truncate` only when a series holds more than two windows, so the move's cost is spread over a window's worth of appends and nothing is allocated per frame. `partition_point` relies on x being sorted, as the plotter's own culling does. And the small per-block summaries made while appending are what the page's y-axis **rescaler** reads: it grows the range at once when data leaves it and shrinks it only after the data has used less than half of it for a second, without ever walking the window.

After appending, the page writes both axes' explicit limits and resets the view, from the same file:

```rust
    /// Sets both axes' explicit limits: the time axis to the window (or its newest `view_percent`), the voltage axis
    /// to the rescaler's range after it has looked at the data. Any pan or zoom view is forgotten. True when the y
    /// range moved.
    pub fn set_axes(&mut self, model: &mut PlotModel) -> bool {
        let moved = self.rescaler.observe(self.extent(), self.data_time);
        let t = self.data_time;
        let shown = self.settings.window_seconds * (self.settings.view_percent / 100.0).clamp(0.0001, 1.0);
        let (y0, y1) = self.rescaler.range;
        for (i, (lo, hi)) in [(t - shown, t), (y0, y1)].into_iter().enumerate() {
            if let Some(axis) = model.axes.get_mut(i) {
                axis.reset();
                let c = axis.common_mut();
                c.minimum = lo;
                c.maximum = hi;
            }
        }
        moved
    }
```

`reset()` forgets the user's pan and zoom at every append, so a streaming plot is pannable and zoomable while it is paused. Settings that change no data - which channels show, the decimator on or off - are applied by setting each series' `is_visible` and `decimator` without restarting the stream.

**Pausing.** The live page is a `PlotLayer` on a canvas of the page's own, and Pause pauses that canvas clock: the driver appends up to the frame's time, so a paused clock appends nothing, and the canvas idles while its clock is paused. Pan, zoom and the tracker still work on the paused plot. Pausing a canvas clock does not stop a stream whose data comes from elsewhere - a stream from a backend is paused at its source or buffered.

**Performance.** The decimator keeps the renderer's work flat: with it, dense noisy data draws about one segment per pixel column; without it, the renderer's work grows with the point count. `update(true)` walks the data once per frame to find its extent, even with explicit axis limits, so for very long windows update less often than you draw, or keep fewer points. Prefer solid lines for very long traces (dashes become many small strokes), give dense scatter plots a `bin_size`, and keep one `FontTextMeasurer` and one render context per plot. The page's frame-cost readout, its off-screen benchmark against point count, the hysteresis rescaler and the layer between timing layers are all recipes in [BLUEPRINTS-Plotter-LiveData.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LiveData.md).

### Data from the backend, end to end

The backend sends data, never plots: its ordinary API - a REST request for history and a SignalR stream of new values - in the application's own wire types, through the platform's generated client. The frontend puts that data into a `PlotModel` and invalidates it. PlotterDemo's station page does exactly that with a simulated weather station.

```mermaid
flowchart LR
  Station[WeatherStation readings] --> Controller[StationController: history]
  Station --> Hub[StationHub: live stream]
  Controller --> Rest[generated REST call]
  Hub --> Stream[generated hub stream]
  Rest --> Append[append into the model]
  Stream --> Append
  Append --> Canvas[PlotCanvas]
```

**The wire type** is a plain class marked `[WireRequired]`, in a backend library that references only the platform's Core package. From [`backend/PlotterDemo.Station/SensorReading.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/backend/PlotterDemo.Station/SensorReading.cs):

```csharp
using System;
using CodeBrix.WebPlatform.Core.Mapping;

namespace PlotterDemo.Station;

/// <summary>
/// One reading of the weather station: when it was taken and what the sensors measured. A wire type of the
/// application's own (the frontend's generated client has a struct of the same shape); nothing in it knows about
/// plots - the frontend decides what to draw from it.
/// </summary>
[WireRequired]
public sealed class SensorReading
{
    /// <summary>The reading's number: 0 for the station's first reading, one more for each reading after it.</summary>
    public long Sequence { get; set; }

    /// <summary>When the reading was taken (UTC; on the wire an ISO 8601 / RFC 3339 text).</summary>
    public DateTimeOffset TakenAt { get; set; }

    /// <summary>The air temperature, in degrees Celsius.</summary>
    public double TemperatureCelsius { get; set; }

    /// <summary>The relative humidity, in percent.</summary>
    public double HumidityPercent { get; set; }

    /// <summary>The dew point, in degrees Celsius (from the temperature and the humidity).</summary>
    public double DewPointCelsius { get; set; }
}
```

A `ReadingBatch` beside it carries the station's name, the interval and a list of readings. **The history** is an ordinary controller action that returns the batch, or the platform's standard problem body for a count out of range. From [`backend/PlotterDemo.Api/Controllers/StationController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/backend/PlotterDemo.Api/Controllers/StationController.cs):

```csharp
[ApiController]
[AllowAnonymous]
[Route("api/station")]
public sealed class StationController : ControllerBase
{
    private readonly WeatherStation station;

    /// <summary>Creates the controller.</summary>
    /// <param name="station">The station (one for the backend).</param>
    public StationController(WeatherStation station)
    {
        this.station = station;
    }

    /// <summary>The station's first <paramref name="count"/> readings, oldest first.</summary>
    /// <param name="count">How many readings (1 to 10000).</param>
    /// <returns>The batch, or 400 with the standard problem body when the count is out of range.</returns>
    [HttpGet("history")]
    [ProducesResponseType(typeof(ReadingBatch), StatusCodes.Status200OK)]
    public IActionResult History([FromQuery] int count)
    {
        if (count < 1 || count > WeatherStation.MaximumBatchSize)
        {
            return new ApiProblemResult(ApiProblems.Validation("count", "The count must be from 1 to " + WeatherStation.MaximumBatchSize + "."));
        }

        return Ok(station.History(count));
    }
}
```

**The live stream** is a hub method that returns an `IAsyncEnumerable`; the frontend asks for the stream from the reading after the last one it has, and dropping the stream on the frontend cancels it here. From [`backend/PlotterDemo.Api/Hubs/StationHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/backend/PlotterDemo.Api/Hubs/StationHub.cs):

```csharp
[WireHub("/api/hubs/station")]
[AllowAnonymous]
[WireRequired]
public sealed class StationHub : Hub<IStationClient>
{
    private readonly WeatherStation station;
    private readonly TimeProvider time;

    /// <summary>Creates the hub.</summary>
    /// <param name="station">The station (one for the backend).</param>
    /// <param name="time">The clock the stream waits on.</param>
    public StationHub(WeatherStation station, TimeProvider time)
    {
        this.station = station;
        this.time = time;
    }

    /// <summary>The station's readings from number <paramref name="fromSequence"/> on, one each interval, without end.</summary>
    /// <param name="fromSequence">The first reading's number (0 or more).</param>
    /// <param name="cancellationToken">Cancelled when the frontend drops the stream.</param>
    /// <returns>The readings, as they are taken.</returns>
    /// <exception cref="HubException"><paramref name="fromSequence"/> is negative.</exception>
    public IAsyncEnumerable<SensorReading> Live(long fromSequence, CancellationToken cancellationToken)
    {
        if (fromSequence < 0)
        {
            throw new HubException("The first reading's number must be 0 or more.");
        }

        return Readings(fromSequence, cancellationToken);
    }

    private async IAsyncEnumerable<SensorReading> Readings(long fromSequence, [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        for (long n = fromSequence; !cancellationToken.IsCancellationRequested; n++)
        {
            await Task.Delay(TimeSpan.FromMilliseconds(WeatherStation.IntervalMilliseconds), time, cancellationToken);
            yield return station.Reading(n);
        }
    }
}
```

The validation sits in `Live`, outside the iterator, so a bad argument fails the call at once; `[EnumeratorCancellation]` lets the client's cancellation reach the wait; and the injected `TimeProvider` keeps the hub testable. The hub is mapped after `UsePlatformBackend`, at the path its attribute declares, from [`backend/PlotterDemo.Api/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/backend/PlotterDemo.Api/Program.cs):

```csharp
        // The controllers (FontsController: api/fonts; StationController: api/station) and the hub (StationHub, below
        // /api/hubs, where the platform checks the Origin of every hub request).
        app.UseRouting();
        app.MapControllers();
        app.MapHub<StationHub>(WireHubAttribute.GetPath(typeof(StationHub)));
```

The build generates a Rust `SensorReading` struct (its `taken_at` is the RFC 3339 text of the `DateTimeOffset`), the call `station::history(count)`, and `StationHub::use_hub()` with `hub.live(from_sequence)`. **The frontend's model** is a date axis keyed "time" and two value axes, with no data yet. From [`frontend/src/pages/station.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/station.rs):

```rust
/// How many readings the page asks for first (one minute at four readings a second).
pub const HISTORY_COUNT: i32 = 240;

/// The width of the rolling time window, in seconds.
pub const WINDOW_SECONDS: f64 = 60.0;

const SECONDS_PER_DAY: f64 = 86_400.0;

/// The series, in the model's order: title, y axis key.
const SERIES: [(&str, &str); 3] = [("Temperature", "t"), ("Dew point", "t"), ("Humidity", "h")];

/// The station's model: no data yet.
pub fn station_model(station_name: &str) -> PlotModel {
    let mut m = PlotModel { title: station_name.into(), subtitle: "History by a request, then live readings over SignalR".into(), ..Default::default() };
    let mut time_axis = DateTimeAxis::with_interval(AxisPosition::Bottom, DateTimeIntervalType::Seconds, "HH:mm:ss");
    time_axis.key = "time".into();
    time_axis.title = "Time (UTC)".into();
    time_axis.major_gridline_style = LineStyle::Solid;
    time_axis.major_gridline_color = PlotterColors::GAINSBORO;
    m.axes.push(time_axis);
    m.axes.push(LinearAxis { axis: AxisCommon { position: AxisPosition::Left, key: "t".into(), title: "Temperature".into(), unit: "°C".into(), ..Default::default() }, ..Default::default() });
    m.axes.push(LinearAxis { axis: AxisCommon { position: AxisPosition::Right, key: "h".into(), title: "Humidity".into(), unit: "%".into(), ..Default::default() }, ..Default::default() });
    for (title, key) in SERIES {
        let series = SeriesCommon { title: title.into(), x_axis_key: "time".into(), y_axis_key: key.into(), ..Default::default() };
        m.series.push(LineSeries { series, stroke_thickness: 1.5, ..Default::default() });
    }
    let mut legend = Legend::new(LegendPosition::BottomCenter, LegendPlacement::Outside);
    legend.legend_orientation = LegendOrientation::Horizontal;
    m.legends.push(legend);
    as_in_the_catalogue(m)
}
```

Each reading goes in through one function: the RFC 3339 text becomes the date axis' day number, a point is pushed onto each series, the points that left the window are dropped (keeping one, so the lines run in from the left edge), and the date axis' explicit limits move. From the same file:

```rust
/// The day number (the date/time axis' data value) of a reading's time; None when the text is not RFC 3339.
pub fn data_value(reading: &SensorReading) -> Option<f64> {
    OffsetDateTime::parse(&reading.taken_at, &Rfc3339).ok().map(DateTimeAxis::to_double_utc)
}
```

```rust
/// Adds one reading to the model's three series, moves the rolling window so that it ends at the reading, and drops
/// the points that left the window (keeping one so the lines run in from the left edge). False when the reading's
/// time could not be read (nothing changes then).
pub fn append(model: &mut PlotModel, reading: &SensorReading) -> bool {
    let Some(x) = data_value(reading) else { return false };
    let window_start = x - WINDOW_SECONDS / SECONDS_PER_DAY;
    let values = [reading.temperature_celsius, reading.dew_point_celsius, reading.humidity_percent];
    for (i, value) in values.into_iter().enumerate() {
        if let Some(series) = model.series.get_as_mut::<LineSeries>(i) {
            series.points.push(DataPoint::new(x, value));
            let keep_from = series.points.iter().position(|p| p.x >= window_start).unwrap_or(0).saturating_sub(1);
            if keep_from > 0 {
                series.points.drain(..keep_from);
            }
        }
    }
    if let Some(axis) = model.axes.get_as_mut::<DateTimeAxis>(0) {
        axis.minimum = window_start;
        axis.maximum = x;
    }
    true
}

/// Puts a fetched batch into the model (oldest first); the number of readings that went in.
pub fn fill(model: &mut PlotModel, batch: &ReadingBatch) -> usize {
    batch.readings.iter().filter(|r| append(model, r)).count()
}
```

`position` scans from the front on every reading - fine for a few hundred points; at high rates use the in-place window of the live page above. **The page** fetches the history once when it opens, from the same file:

```rust
    // The history, once, when the page opens.
    let history_model = model.clone();
    use_hook(move || {
        spawn(async move {
            match station::history(HISTORY_COUNT).await {
                Ok(batch) => {
                    let added = history_model.update(|m| {
                        m.title = batch.station_name.clone();
                        fill(m, &batch)
                    });
                    history_model.invalidate_plot(true);
                    from_batch.set(added);
                    next_sequence.set(batch.readings.last().map_or(0, |r| r.sequence + 1));
                    latest.set(batch.readings.last().cloned());
                    phase.set(Phase::Ready);
                }
                Err(error) => phase.set(Phase::Failed(format!("The station's history could not be fetched: {}", error.message()))),
            }
        })
    });
```

and Start follows the live stream from the reading after the last one shown, while Stop cancels the task - dropping the stream with it tells the backend to stop:

```rust
    let start_model = model.clone();
    let start = move |_| {
        if *phase.peek() != Phase::Ready {
            return;
        }
        phase.set(Phase::Streaming);
        let mut stream = hub.live(*next_sequence.peek());
        let model = start_model.clone();
        task.set(Some(spawn(async move {
            while let Some(item) = stream.next().await {
                match item {
                    Ok(reading) => {
                        if model.update(|m| append(m, &reading)) {
                            model.invalidate_plot(true);
                        }
                        next_sequence.set(reading.sequence + 1);
                        streamed += 1;
                        latest.set(Some(reading));
                    }
                    Err(error) => {
                        phase.set(Phase::Failed(format!("The live readings stopped: {}", error.message())));
                        task.set(None);
                        return;
                    }
                }
            }
            phase.set(Phase::Ready);
            task.set(None);
        })));
    };
    let stop = move |_| {
        // Dropping the stream (with the task) tells the backend to stop.
        if let Some(running) = task.take() {
            running.cancel();
        }
        if *phase.peek() == Phase::Streaming {
            phase.set(Phase::Ready);
        }
    };
```

Notice that `invalidate_plot(true)` runs only when a reading went in, and that the hub connection (`StationHub::use_hub()`) lives as long as the page is mounted. The whole frontend half is [BLUEPRINTS-Plotter-BackendDataEndToEnd.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BackendDataEndToEnd.md); the backend half - the wire types, the deterministic data source, the controller, the hub and the generated client - is in [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-ApplicationAndBuild.md). [04 - The backend contract and the generated client](../04-the-backend-contract-and-the-generated-client.md) and [06 - Live updates with SignalR](../06-live-updates-with-signalr.md) teach both halves for any data.

### Export: PNG and SVG

Two formats are drawn from the model the way the live plot is drawn:

- **SVG** - `rendering::SvgExporter`, browser-free and synchronous. Give it the plot's `FontTextMeasurer` so the document's text is measured as the plot's; without one the SVG has no text. `text_mode` is `SvgTextMode::Text` (`<text>` naming the family: small, but the viewer needs the font) or `SvgTextMode::Outlines` (glyph paths: exact anywhere).
- **PNG** - `rendering::PngExporter`, drawn with the WebGPU render context into a texture, read back and encoded. It is asynchronous and on the GPU, so it needs the page's GPU context (`use_gpu()` inside a `WebGpuBoundary`) and a `FontTextMeasurer`. `scale` is pixels per CSS pixel: 2 makes a picture twice as wide and high with the same layout.

From a plot layer, `export_svg(&layer, &exporter)` and `export_png(&layer, &gpu, &measurer, &exporter).await` draw the layer's model at the exporter's size (0 means the layer's rectangle), and `offer_download` and `offer_text_download` hand the browser a file to save. This page from the AGENT-README offers both; `readings_model` and `web_log` stand for the application's own model builder and logging:

```rust
/// The page part: the GPU boundary that `use_gpu` needs (the plot canvas inside has one of its own).
#[component]
pub fn ExportPage(fonts: FontRegistry) -> Element {
    rsx! {
        WebGpuBoundary {
            fallback: move |reason: GpuUnavailable| rsx! { WebGpuUnavailable { reason } },
            ExportablePlot { fonts }
        }
    }
}

#[component]
fn ExportablePlot(fonts: FontRegistry) -> Element {
    let model = use_hook(|| SharedPlotModel::new(readings_model()));
    let gpu = use_gpu(); // the page's GPU context (inside a WebGpuBoundary)
    let mut layer = use_signal(|| Option::<PlotLayer>::None);
    let measurer = use_hook(|| FontTextMeasurer::new(fonts.clone()));

    let svg_measurer = measurer.clone();
    let save_svg = move |_| {
        let Some(l) = layer() else { return };
        let exporter = SvgExporter { text_measurer: Some(svg_measurer.clone()), text_mode: SvgTextMode::Text, ..SvgExporter::new(0.0, 0.0) }; // 0: the layer's size
        if let Err(e) = export_svg(&l, &exporter).and_then(|doc| offer_text_download(&doc, "plot.svg", "image/svg+xml")) {
            web_log(e.message());
        }
    };
    let save_png = move |_| {
        let (Some(l), gpu, measurer) = (layer(), gpu.clone(), measurer.clone()) else { return };
        spawn(async move {
            let exporter = PngExporter { scale: 2.0, ..PngExporter::new(0.0, 0.0) }; // twice the CSS size in pixels
            match export_png(&l, &gpu, &measurer, &exporter).await {
                Ok(bytes) => {
                    let _ = offer_download(&bytes, "plot.png", "image/png");
                }
                Err(e) => web_log(e.message()),
            }
        });
    };
    rsx! {
        button { onclick: save_png, "Download PNG" }
        button { onclick: save_svg, "Download SVG" }
        PlotCanvas { model: model.clone(), fonts, on_layer: move |l| layer.set(Some(l)), class: "h-96 w-[640px]" }
    }
}
```

Notice where the boundary is. `PlotCanvas` has a WebGPU boundary of its own, but that does not help `use_gpu()` in its parent, so the exporting component sits inside a `WebGpuBoundary` of its own. `on_layer` hands over the plot's layer once, and the measurer is made from the same `FontRegistry` the plot draws with. An export shows the final state of any running animation and leaves the live view as it was.

The SVG exporter also works on the host, with no browser. From the AGENT-README:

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

JPEG and PDF are not in the crate: a browser has no PDF route, and nothing here encodes JPEG. If an application needs them, its own backend code makes them - send the PNG bytes from `export_png` to an endpoint of your own with the generated client, as any upload, and convert or embed them there, or send the SVG to a backend that converts it. [07 - Files, downloads and generated documents](../07-files-downloads-and-generated-documents.md) covers generating documents on the backend. The export page, exporting from `on_layer` once the plot has drawn its first frame, and reading an SVG export back with the Animation crate's SVG reader are in [BLUEPRINTS-Plotter-Export.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-Export.md).

### Custom series, axes and annotations

The traits are public and enough: an application can write a series, an axis, an annotation or a legend of its own, and the model, the controller (pan, zoom, tracker), hit testing, selection and every output treat it like the library's own. Each trait requires `common()`, `common_mut()`, `as_any()`, `as_any_mut()` and `render()`; every other member has a default. You push it like any element and reach it again with `get_as::<YourType>(index)`.

**A series** holds `series: SeriesCommon`. It reports its data extent in `update_max_min`, widens the axes only in `update_axis_max_min` (the axis-range contract), takes its automatic color from the model's cycle in `set_default_values`, draws in `render`, and optionally draws a legend symbol and answers the tracker. This complete series from the AGENT-README draws dots of a fixed screen size:

```rust
/// Dots of a fixed screen size at data points: a series of the application's own.
#[derive(Clone, Debug)]
pub struct DotSeries {
    pub series: SeriesCommon, // title, axis keys, tracker format, selection ...
    pub points: Vec<DataPoint>,
    pub color: PlotterColor, // AUTOMATIC: the model's next colour
    pub radius: f64,
    actual_color: PlotterColor,
    dots: Vec<PlotterRect>, // kept between frames: no allocation per point while drawing
}

impl DotSeries {
    pub fn new(title: &str, points: Vec<DataPoint>) -> DotSeries {
        DotSeries {
            series: SeriesCommon { title: title.into(), ..Default::default() },
            points,
            color: PlotterColors::AUTOMATIC,
            radius: 4.0,
            actual_color: PlotterColors::BLACK,
            dots: Vec::new(),
        }
    }
}

impl Series for DotSeries {
    fn common(&self) -> &SeriesCommon {
        &self.series
    }
    fn common_mut(&mut self) -> &mut SeriesCommon {
        &mut self.series
    }
    fn as_any(&self) -> &dyn Any {
        self
    }
    fn as_any_mut(&mut self) -> &mut dyn Any {
        self
    }

    // The data extent (the model asks in update(true)).
    fn update_max_min(&mut self) {
        self.series.set_data_extent_from_points(self.points.iter());
    }

    // THE AXIS-RANGE CONTRACT: widen the axes only here, only with values they accept.
    fn update_axis_max_min(&self, sink: &mut AxisRangeSink<'_>) {
        sink.include_points(self.series.x_axis_index(), self.series.y_axis_index(), self.points.iter());
    }

    fn set_default_values(&mut self, cycle: &mut DefaultValueCycle<'_>) {
        self.actual_color = if self.color.is_automatic() { cycle.next_color() } else { self.color };
    }

    fn render(&mut self, rc: &mut dyn RenderContext, ctx: &PlotContext<'_>) -> Result<(), PlotterError> {
        let c = &self.series;
        let (Some(x), Some(y)) = (ctx.axis(c.x_axis_index()), ctx.axis(c.y_axis_index())) else { return Ok(()) };
        self.dots.clear();
        let r = self.radius;
        for p in &self.points {
            if x.is_valid_value(p.x) && y.is_valid_value(p.y) {
                let s = x.transform_xy(p.x, p.y, y); // handles transposed and polar axes too
                self.dots.push(PlotterRect::new(s.x - r, s.y - r, 2.0 * r, 2.0 * r));
            }
        }
        let color = self.series.selectable_color(self.actual_color, &ctx.defaults);
        rc.draw_ellipses(&self.dots, color, PlotterColors::UNDEFINED, 0.0, EdgeRenderingMode::Automatic);
        Ok(())
    }

    fn render_legend(&self, rc: &mut dyn RenderContext, legend_box: PlotterRect, ctx: &PlotContext<'_>) {
        let c = legend_box.center();
        let color = self.series.selectable_color(self.actual_color, &ctx.defaults);
        rc.draw_ellipse(PlotterRect::new(c.x - 3.0, c.y - 3.0, 6.0, 6.0), color, PlotterColors::UNDEFINED, 0.0, EdgeRenderingMode::Automatic);
    }

    fn get_nearest_point(&self, ctx: &PlotContext<'_>, point: ScreenPoint, interpolate: bool) -> Option<TrackerHitResult> {
        if interpolate {
            return None; // nothing between the dots: the tracker asks again with false
        }
        let c = &self.series;
        let (xi, yi) = (c.x_axis_index(), c.y_axis_index());
        let (x, y) = (ctx.axis(xi)?, ctx.axis(yi)?);
        let (i, _) = nearest_index(self.points.iter().enumerate().map(|(i, p)| (i, x.transform_xy(p.x, p.y, y))), point)?;
        let p = self.points[i];
        let (xv, yv) = (x.get_value(p.x), y.get_value(p.y));
        let args: [&dyn FormatArgument; 5] = [&c.title.as_str(), &axis_title_or(x, "X"), &*xv, &axis_title_or(y, "Y"), &*yv];
        let text = format_item(&c.tracker_format_string, &args, &[]).unwrap_or_else(|e| e.message().to_string());
        Some(hit_result(ctx, xi, yi, p, x.transform_xy(p.x, p.y, y), i as f64, Some(i), text))
    }
}
```

It uses `std::any::Any`; `codebrix_plotter::rendering::RenderContext`; `codebrix_plotter::series::tracking::{axis_title_or, format_item, hit_result, nearest_index}`; `codebrix_plotter::series::{AxisRangeSink, DefaultValueCycle, Series, SeriesCommon}`; `codebrix_plotter::utilities::FormatArgument`; and the crate root's `DataPoint`, `EdgeRenderingMode`, `PlotContext`, `PlotterColor`, `PlotterColors`, `PlotterError`, `PlotterRect`, `ScreenPoint` and `TrackerHitResult`. Notice `transform_xy`: it handles transposed and polar axes, so the series works in any orientation. A series that generates points (splines, a function) must bound that work to what can be seen; a series that draws through `rc` inside `model.render` is clipped by the model.

**An axis** holds `axis: AxisCommon` and overrides only what differs. For a non-linear scale that is `transform`, `inverse_transform` and `update_transform`, built on the default behavior in `axes::defaults`; the trait's default ticks, labels, measuring, drawing, pan, zoom and reset all go through the axis' own transform, so the controller's drag, wheel and reset work with no code of the axis' own. The AGENT-README's square-root axis is the whole pattern, and PlotterDemo's custom-elements page uses one like it.

**An annotation** holds `annotation: AnnotationCommon` (or one of the family bases) and implements `render`; the model resolves its axis keys, so it pans and zooms with the plot. This one from the AGENT-README draws a vertical marker with a label:

```rust
/// A vertical marker at an x value with a label at its top.
#[derive(Clone, Debug)]
pub struct MarkerLine {
    pub annotation: AnnotationCommon, // layer, axis keys, clipping, font, selection ...
    pub x: f64,
    pub label: String,
}

impl Annotation for MarkerLine {
    fn common(&self) -> &AnnotationCommon {
        &self.annotation
    }
    fn common_mut(&mut self) -> &mut AnnotationCommon {
        &mut self.annotation
    }
    fn as_any(&self) -> &dyn Any {
        self
    }
    fn as_any_mut(&mut self) -> &mut dyn Any {
        self
    }
    fn render(&mut self, rc: &mut dyn RenderContext, ctx: &PlotContext<'_>) -> Result<(), PlotterError> {
        let c = &self.annotation;
        let (Some(x), Some(y)) = (ctx.axis(c.x_axis_index()), ctx.axis(c.y_axis_index())) else { return Ok(()) };
        if !x.is_valid_value(self.x) {
            return Ok(());
        }
        let (bottom, top) = (y.common().clip_minimum(), y.common().clip_maximum());
        let (a, b) = (x.transform_xy(self.x, bottom, y), x.transform_xy(self.x, top, y));
        let color = c.selectable_color(PlotterColors::DARK_SLATE_GRAY, &ctx.defaults);
        rc.draw_line(&[a, b], color, 1.0, c.edge_rendering_mode, Some(&[4.0, 2.0]), LineJoin::Miter);
        let font = c.actual_font(&ctx.defaults);
        rc.draw_text(ScreenPoint::new(b.x + 3.0, b.y + 2.0), &self.label, c.actual_text_color(&ctx.defaults), font, c.actual_font_size(&ctx.defaults), c.font_weight, 0.0, HorizontalAlignment::Left, VerticalAlignment::Top, None);
        Ok(())
    }
}
```

Custom elements mix with the library's own in one model. From [`frontend/src/custom/mod.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/custom/mod.rs), where `SqrtAxis`, `LollipopSeries` and `BracketAnnotation` are the page's own types:

```rust
/// The plot of the page: the custom lollipop series and the library's line series on a linear x axis and the custom
/// square-root y axis, the custom bracket annotation, a legend.
pub fn custom_model() -> PlotModel {
    let mut m = PlotModel { title: "Custom elements".into(), subtitle: "a lollipop series, a square-root axis and a bracket annotation, written in this application".into(), ..Default::default() };
    let mut x = LinearAxis::new(AxisPosition::Bottom);
    x.title = "Month".into();
    x.minimum = 0.0;
    x.maximum = 13.0;
    x.major_step = 1.0;
    x.major_gridline_style = LineStyle::Dot;
    m.axes.push(x);
    let mut y = SqrtAxis::new(AxisPosition::Left);
    y.axis.title = "Requests (square-root scale)".into();
    y.axis.major_gridline_style = LineStyle::Dot;
    y.axis.maximum_padding = 0.05;
    m.axes.push(y);
    let items = REQUESTS.iter().enumerate().map(|(i, (label, v))| Lollipop::new(i as f64 + 1.0, *v, *label)).collect();
    m.series.push(LollipopSeries::new("requests", items));
    // y = 70 x^2 is a straight line on the square-root axis.
    let mut trend = LineSeries::from_points((0..=26).map(|i| {
        let x = i as f64 / 2.0;
        DataPoint::new(x, 70.0 * x * x)
    }));
    trend.title = "70 x², straight on this axis".into();
    trend.color = PlotterColors::DARK_ORANGE;
    trend.line_style = LineStyle::Dash;
    m.series.push(trend);
    let (x0, x1, y, text) = BRACKET;
    m.annotations.push(BracketAnnotation::new(x0, x1, y, text));
    m.legends.push(Legend::new(LegendPosition::TopLeft, LegendPlacement::Inside));
    as_in_the_catalogue(m)
}
```

Notice that the custom axis' common fields are reached through its `axis` field (`y.axis.title`), because the page's `SqrtAxis` does not implement `Deref`. The lollipop series - items with a label each, whole and item selection, a legend symbol, a tracker with a `{Label}` placeholder of its own and a hit test by its drawn shapes - the square-root axis and the bracket annotation are each a recipe in [BLUEPRINTS-Plotter-CustomElements.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-CustomElements.md). A legend of your own implements `LegendBase`, and a bar series of your own takes part in the shared bar layout through `BarLayoutParticipant`; the AGENT-README documents both.

### Testing plots

Plots are tested at three levels, each cheaper than the next.

**On the host, with no browser.** The crate's core is plain Rust, so a model can be updated and rendered into a `RecordingRenderContext` in a native `cargo test`. The recording context lists every draw call and measures text as 0.6 x 1.2 of the size. From the AGENT-README, a styled model and what it draws:

```rust
use codebrix_plotter::axes::{AxisCommon, AxisPosition, LinearAxis};
use codebrix_plotter::rendering::RecordingRenderContext;
use codebrix_plotter::series::{LineSeries, SeriesCommon};
use codebrix_plotter::{DataPoint, LineStyle, PlotModel, PlotterColors, PlotterRect, PlotterThickness};

pub fn styled_model() -> PlotModel {
    let mut model = PlotModel {
        title: "Readings".into(),
        subtitle: "last hour".into(),
        default_font: "Roboto".into(),       // a family registered in the FontRegistry
        default_font_size: 12.0,
        background: PlotterColors::WHITE,    // the view clears with it (the model does not paint it)
        plot_area_border_color: PlotterColors::GRAY,
        padding: PlotterThickness::uniform(12.0),
        ..Default::default()
    };
    model.axes.push(LinearAxis {
        axis: AxisCommon {
            position: AxisPosition::Left,
            key: "y".into(),
            title: "Temperature".into(),
            unit: "°C".into(),
            major_gridline_style: LineStyle::Solid,
            minimum: 0.0,                    // NaN (the default) = automatic
            ..Default::default()
        },
        ..Default::default()
    });
    model.axes.push(LinearAxis::new(AxisPosition::Bottom));
    model.series.push(LineSeries {
        series: SeriesCommon { title: "Probe 1".into(), y_axis_key: "y".into(), ..Default::default() },
        points: vec![DataPoint::new(0.0, 20.5), DataPoint::new(1.0, 21.0), DataPoint::new(2.0, f64::NAN), DataPoint::new(3.0, 22.4)],
        stroke_thickness: 1.5,
        ..Default::default()
    });
    model
}

pub fn texts_of_the_styled_model() -> Vec<String> {
    let mut model = styled_model();
    model.update(true);
    let mut rc = RecordingRenderContext::new();
    model.render(&mut rc, PlotterRect::new(0.0, 0.0, 800.0, 500.0));
    assert!(model.get_last_plot_error().is_none());
    rc.texts().into_iter().map(str::to_string).collect() // title, subtitle, axis titles, labels
}
```

Keep the logic around your plots browser-free and it tests the same way. PlotterDemo's streaming code uses only the plotter's browser-free model, so its native tests prove that 600 frames of appends never change any series' capacity and keep x strictly increasing. From [`frontend/src/pages/live/signals.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/live/signals.rs):

```rust
    #[test]
    fn the_window_rolls_in_place_without_growing_the_capacity() {
        let s = settings(1000.0, 1.0);
        let mut model = live_model(&s);
        let mut state = LiveState::new(s);
        state.restart(&mut model, s, 1.0);
        let caps: Vec<usize> = (0..4).map(|i| model.series.get_as::<LineSeries>(i).unwrap().points.capacity()).collect();
        let mut t = 1.0;
        for _ in 0..600 {
            t += 1.0 / 60.0;
            state.advance_to(&mut model, t);
            state.set_axes(&mut model);
        }
        for i in 0..4 {
            let s = model.series.get_as::<LineSeries>(i).unwrap();
            assert_eq!(s.points.capacity(), caps[i], "series {i} reallocated");
            assert!(s.points.len() <= state.hold_limit());
            assert!(s.points.windows(2).all(|w| w[0].x < w[1].x));
            assert!(s.points.first().unwrap().x <= t - 1.0);
            assert!((s.points.last().unwrap().x - state.data_time).abs() < 1e-12);
        }
        assert!((model.axes[0].common().maximum - state.data_time).abs() < 1e-12);
        assert!((model.axes[0].common().maximum - model.axes[0].common().minimum - 1.0).abs() < 1e-9);
        assert_eq!(LiveState::points_in_view(&model), 1001);
    }
```

The controller is browser-free too: drive it on the host through the `PlotView` trait with event arguments a test builds (`PlotterMouseDownEventArgs`, `PlotterMouseWheelEventArgs`, `PlotterKeyEventArgs`); the axes must have been laid out - the model rendered once - before a pan or zoom acts. A `PlotLayer` made with `PlotLayer::interactive` needs no canvas and takes input through `handle_input`.

**In the browser, in the page.** Most of what can go wrong with WebGPU drawing shows only in a real browser with a real GPU. PlotterDemo has a self-test page (`/self-test`) that runs every check without a person, writes one PASS or FAIL line per check into the page and the console, and puts "DONE n passed, m failed" into the page title where a headless browser can read it; `?only=` picks groups. Its checks prove that every registered plot draws text and lines with no plot error, that input acts and claims only what it acts on, that an idle plot draws nothing and wakes on an invalidation, that custom elements are treated like the library's own, that exports have the right structure, size and pixels, that animations end exactly at the still drawing, and that live and backend data roll, pause and stay bounded. Every check, and how to run such a page headless, is in [BLUEPRINTS-Plotter-TestingPlots.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-TestingPlots.md).

**From outside, as a user.** Browser tests written in C# with xUnit drive the whole application with [CodeBrix.WebPlatform.PlayTest](../playtest/README.md); [Canvas, audio and evidence](../playtest/canvas-audio-and-evidence.md) covers canvas and WebGPU pages. Give each plot an `id` and a `label`, and show what the plot knows (the tracker's text, the selection) in ordinary page elements a test can read. The backend's libraries are tested with xUnit and [SilverAssertions](../../libraries/SilverAssertions.md), one test project per library; [12 - Testing your web application](../12-testing-your-web-application.md) covers all of it.

## Pitfalls

- **Referencing the package from the backend or a library** instead of the build program. The `plotter-crates/` folder is copied beside the program that references the package.
- **Calling `PlotterCrates.Register()` after `MaterializeAsync`, or not at all.** The frontend's `codebrix-plotter = ...` is then "no matching package" for cargo. Register first.
- **A FrontendBuilder of another platform version** than the Core the package pins. NuGet reports a conflict; use the platform packages of the version the package (and its WebGpu.Animation dependency) pins.
- **Using the package ID as a namespace.** `using CodeBrix.WebPlatform.Plotter.ApacheLicenseForever;` does not compile; write `using CodeBrix.WebPlatform.Plotter;`.
- **No text in the plot.** No font is registered yet, or a family name is not registered. The plot draws without text and says so in `get_last_plot_error()` or `layer.last_plot_error()`. Register fonts before the plot shows, or invalidate after registering them.
- **Bold titles drawn regular.** No "*family* Bold" is registered for the family they resolve to. Register the bold face as "Roboto Bold" beside "Roboto", or give a resolver.
- **Changing the model and seeing nothing.** There is no change notification: call `invalidate_plot` (`true` for data, `false` for the look) after every change.
- **A panic saying the shared plot model is borrowed.** A closure that runs inside the model called `read`, `update` or `borrow` on its own `SharedPlotModel`. Use `try_read` or `try_update` there, or capture what it needs by value.
- **Building the model in the component body** instead of `use_hook`. Every render makes a new model and the canvas replaces the shown one, resetting the view.
- **A `SharedPlotModel` property that "does not update".** Handles compare by identity, so a component renders again when it is handed another model, not when the model it shows changes. Invalidate after a change; hand a new handle only to show another model.
- **An invisible plot.** `PlotCanvas` fills the element its `class` sizes, and a parent of no height shows nothing. Give the class a height.
- **Struct literals that do not compile.** The common members are one level down: `LinearAxis { axis: AxisCommon { position: AxisPosition::Left, ..Default::default() }, ..Default::default() }`, or the short constructor and fields.
- **Reading `actual_minimum()`, `plot_area()` or `actual_color()` too early.** Before an update or render they are NaN or empty.
- **A bar series whose `x_axis_key` names the category axis.** That is an update error: a `BarSeries`' x axis is the value axis and its y axis the category axis.
- **Polar points as (angle, radius).** They are `DataPoint(x = MAGNITUDE, y = ANGLE)`.
- **Math text as `x^2`.** The braces are required: `x^{2}`.
- **Date-axis values as Unix seconds.** A `DateTimeAxis` plots day numbers; a `TimeSpanAxis` plots seconds.
- **A format string the translator refuses** (`"C2"`, `"D"`, `"X"`, an unclosed quote, `z` on a date without an offset). It is reported as the plot's error and the label falls back; use a translatable format or a `label_formatter`.
- **Hit-testing a model that was never rendered.** Elements answer from what they drew last, so nothing hits.
- **A plot in a long scrolling page "stealing" the wheel.** It claims the wheel over the plot area; set `leave_wheel_to_page` (Ctrl + wheel then zooms).
- **A `PlotLayer` on a canvas of your own that never redraws.** The canvas idles and nobody asked for a frame: call `layer.attach(&layers)`, take the canvas properties from `layer.canvas_settings()`, call `layer.pointer_left()` from `pointerleave`, and route the context menu and extra buttons through the layer. Or keep `PlotCanvas` and give it `layers_below` / `layers_above`.
- **`export_png` outside a `WebGpuBoundary`.** `use_gpu()` has no context there; put the exporting component inside one.
- **An SVG without text.** The `SvgExporter`'s `text_measurer` was `None`; give it the plot's `FontTextMeasurer`.
- **Eased commands that seem to do nothing** on a page that paused its own canvas clock. An eased command waits at its start until the clock moves (drags act at once); resume or step the clock, or turn `eased_view` off while it is paused.
- **Two views of one model driven with `set_animation_time` from two clocks.** The model's clock jumps between them; give each view its own `AnimationViewId` and use `advance_animation_clock` (the plot layer does this).
- **Data transitions on a streaming plot.** Every batch starts a new transition; keep them off.
- **Translucent fills paler than expected.** The WebGpu family blends in linear light; use more alpha or an opaque lighter color where it matters.
- **Waiting for events.** There are none; use `on_tracker`, commands of your own and the hit test.
- **Values a logarithmic axis cannot show** (zero or below) are left out of its range and not drawn.
- **A Content-Security-Policy without `'wasm-unsafe-eval'`.** The browser cannot compile the frontend's WebAssembly. WebGPU itself needs nothing more; the recipe "Write a Content-Security-Policy that lets a WebGPU frontend run" in [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-ApplicationAndBuild.md) has the policy, and [11 - Security and sign-in](../11-security-and-sign-in.md) explains it.

## Related

- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - choosing among the add-ins, and a plot beside other GPU work on one clock
- [13 - Splitting for size and speed](../13-splitting-for-size-and-speed.md) - loading the plotter's code only on the pages that plot
- [Animation](Animation.md) - the package whose renderer, font registry and easing kinds the plotter uses
- [WebGpu](WebGpu.md) - the canvas host, `use_gpu`, `WebGpuBoundary` and `CanvasClock`, for several plots on one canvas or a layer of your own
- [CodeBrix.WebPlatform.Plotter](../../libraries/CodeBrix.WebPlatform.Plotter.md) - the library page: facts, packages and license
- [CodeBrix.Platform.Fonts.Roboto](../../libraries/CodeBrix.Platform.Fonts.Roboto.md) and [CodeBrix.Platform.Fonts.OpenSans](../../libraries/CodeBrix.Platform.Fonts.OpenSans.md) - the font families PlotterDemo carries
- [Canvas, audio and evidence](../playtest/canvas-audio-and-evidence.md) - browser tests of canvas and WebGPU pages with PlayTest

## The sample: PlotterDemo

[PlotterDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/samples/PlotterDemo) is a complete CodeBrix.WebPlatform application that uses the Plotter package the way any application does: a backend that serves the frontend, its fonts and the data of a simulated weather station and knows nothing about plots; the station's own wire types; an assets project with the fonts; a build program that registers the package's crate bundle and serves the crates' notices with the site; one Rust and Dioxus frontend; and the backend libraries' tests. Its pages:

| Page | What it shows |
| --- | --- |
| Gallery (`/gallery/<slug>`) | One page per feature group: every series, axis and annotation type, legends, color axes, palettes, polar plots, the hand-drawn style and finished showcase plots |
| Interaction (`/interaction`) | Pan, zoom, the tracker and reset with the web bindings, the desktop preset one click away, the wheel left to the page |
| Station (`/station`) | Data from the backend in the application's own types: a request for the history and a SignalR stream of live readings in a rolling time window |
| Custom elements (`/custom`) | A series, an axis and an annotation written in the application against the public traits, with hit testing and selection |
| Export (`/export`) | PNG and SVG downloads, and the SVG read back beside the live plot |
| Animation (`/animation`) | Eased pan, zoom and reset, data transitions and entrances, and a plot on the page's own clock |
| Live (`/live`) | Simulated signals streamed into a rolling window, the decimator on or off, pause by the canvas clock, a frame-cost readout and a benchmark |
| Text (`/text`) | Coverage text and glyph outlines side by side, with the browser's own text beneath them |
| Self-test (`/self-test`) | Every check, run without a person, with the summary in the page title |

Run it from `samples/PlotterDemo` in the repository:

```bash
dotnet build PlotterDemo.slnx
dotnet test --solution PlotterDemo.slnx
dotnet run --project build/PlotterDemo.BuildFrontend -- check
dotnet run --project build/PlotterDemo.BuildFrontend -- generate
dotnet run --project build/PlotterDemo.BuildFrontend -- build
dotnet run --project build/PlotterDemo.BuildFrontend -- run
```

`check` says what the machine has and lacks for a build; `generate` writes the generated client code, the shared crate and the crates into the frontend, after which plain cargo works there offline; `build` builds the frontend into the backend project; and `run` builds, then starts the backend at `http://localhost:5290/`. `serve` runs the hot-reload development server. In a browser without WebGPU each plot shows "WebGPU is not available". [17 - Reference applications](../17-reference-applications.md) lists the samples of every repository of the family.

## Documentation and source

| Document | Where |
| --- | --- |
| Overview | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/README.md) |
| Complete API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/AGENT-README.txt) |
| How-to recipes from PlotterDemo, by topic | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Index.md) |
| Topics no sample shows yet, with the AGENT-README section for each | [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-NotYetCovered.md) |
| Map of every README in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/README-INDEX.txt) |
| The sample, the tests and the other non-package content | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/EXTRAS-README.txt) |
| The sample | [samples/PlotterDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/samples/PlotterDemo) |
| Tests | [tests/CodeBrix.WebPlatform.Plotter.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/tests/CodeBrix.WebPlatform.Plotter.Tests) |
| The crate's source, with its unit tests beside each module | [codebrix-plotter/src](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/src/CodeBrix.WebPlatform.Plotter/Rust/codebrix-plotter/src) |
| Package | [`CodeBrix.WebPlatform.Plotter.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Plotter.ApacheLicenseForever) |

The crate's own doc comments are its full reference: run `cargo doc` in a materialized frontend, adding `--target wasm32-unknown-unknown` to include `PlotCanvas`. The package is licensed under the Apache License 2.0, the `codebrix-plotter` crate included. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [Styling](Styling.md) - the next add-in: the packaged Tailwind that styles the page around your plots
- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - the chapter that puts the plotter beside the other GPU add-ins
- [All add-ins](../README.md) - the whole set at a glance
- [CodeBrix.WebPlatform.Plotter on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter) - source, tests, the PlotterDemo sample and the blueprint files
