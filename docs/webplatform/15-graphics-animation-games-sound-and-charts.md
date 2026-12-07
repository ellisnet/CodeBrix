<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Graphics, animation, games, sound and charts</sub>

# Graphics, animation, games, sound and charts

**By the end of this chapter you will know which add-in to reach for when a page needs a GPU canvas, a 3D scene, a long animation, a game, sound or a chart, how to combine them on one clock, and how to keep every one of them out of the download of the pages that do not use it.** Every add-in here is Rust compiled to WebAssembly in the browser, drawn through WebGPU, and brought to your frontend by a NuGet package that the build program registers - so the frontend still builds offline, with nothing to download and no JavaScript to write.

The chapter is an overview that lets you choose and combine. Each add-in has its own page under [add-ins](README.md) with its full API story, and each section below links to the blueprint files on GitHub, where every recipe carries its complete code and the sample file it came from.

## Choosing an add-in

Seven packages make up the graphics, sound, game and chart family. They build on each other, so referencing one brings what it needs underneath.

| Add-in | What it is for | Page | Sample application |
| --- | --- | --- | --- |
| [`CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever) | The GPU canvas: the WebGPU context, one canvas host with its frame loop, input, layers and one clock, text from your own fonts, the "WebGPU is not available" path | [WebGpu](add-ins/WebGpu.md) | [GraphicsDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo) |
| [`CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever) | 2D sprites and shapes, lit 3D meshes, glTF models with physically based shading, lights, shadows, particles, water, skies and tone mapping | [Graphics3D](add-ins/Graphics3D.md) | GraphicsDemo, its "graphics" application |
| [`CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever) | Real-time 2D animation: drawing sessions of layers, shapes, paths, text, captions, masks, effects, SVG documents and Lottie files, driven by the frame's time | [Animation](add-ins/Animation.md) | GraphicsDemo, its "animation" application |
| [`CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever) | A 2D and 2.5D game engine: a fixed-step loop, a start action, input and game controllers, draw lists, tiles, sprites, collisions, particles, sound effects and a music director | [GameEngine](add-ins/GameEngine.md) | [GameEngineDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GameEngineDemo), [BrixInvaders](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/BrixInvaders) |
| [`CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever) | Cards, decks, piles and dice decided by seeded generators, an animated tabletop, and the card and dice artwork the backend serves with one line | [CardsAndDice](add-ins/CardsAndDice.md) | [CardsAndDiceDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/CardsAndDiceDemo), [GoddessTempleDiscovery](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GoddessTempleDiscovery) |
| [`CodeBrix.WebPlatform.Audio.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Audio.ApacheLicenseForever) | Pre-recorded sound (MP3, WAV, FLAC, Ogg/Vorbis) at exact times, streamed and seekable long tracks, mixing, effects, positional sound, analysis, and the shared timeline | [Audio](add-ins/Audio.md) | [AudioDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/samples/AudioDemo) |
| [`CodeBrix.WebPlatform.Plotter.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Plotter.ApacheLicenseForever) | Charts, graphs and plots: axes, series, annotations, legends, pan, zoom, a tracker, live data, PNG and SVG output | [Plotter](add-ins/Plotter.md) | [PlotterDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/tree/main/samples/PlotterDemo) |

One more sample shows two families working together: [SoundAndPicture](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/SoundAndPicture), in the platform repository, uses the WebGpu and Graphics packages and the Audio package in one application. The two families know nothing of each other; they meet only in the shared timeline of the platform's own crate.

The packages depend on each other like this:

```mermaid
flowchart LR
  Core[CodeBrix.WebPlatform.Core]
  WebGpu[WebGpu]
  Graphics[WebGpu.Graphics]
  Animation[WebGpu.Animation]
  Audio[Audio]
  Plotter[Plotter]
  Game[GameEngine]
  Cards[GameEngine.CardsAndDice]
  WebGpu --> Core
  Graphics --> WebGpu
  Animation --> WebGpu
  Audio --> Core
  Plotter --> Animation
  Game --> Graphics
  Game --> Audio
  Cards --> Game
  Cards --> Animation
```

Notice that Graphics and Animation never depend on each other. An application may use either or both, and only the application puts their renderers together, on one canvas with one clock.

How to choose:

- **A picture inside an ordinary page**, a decoration or a small diagram: the WebGpu canvas with a layer of your own, usually drawing through the Graphics package's `SpriteBatch`.
- **3D models, scenes, lights and cameras**: the Graphics package.
- **Animated 2D artwork, titles, captions, SVG and Lottie, films**: the Animation package.
- **A game, with input, a fixed-step loop, sprites and music**: the GameEngine package, which brings Graphics and Audio with it.
- **Sound effects or music without a game**: the Audio package.
- **A chart of the backend's data**: the Plotter package.

Every one of them is WebGPU only, with no WebGL fallback. A browser without WebGPU shows a message, a still picture, or nothing - your choice, covered below.

## Adding an add-in to your application

Adding an add-in takes three steps, and all three are required. Nothing registers itself: a package that is only referenced adds no crate.

1. Reference the package from the **build program** - the program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend - not from the backend.
2. Make the package's one registration call in the build program, **before** `MaterializeAsync`.
3. Name the crate in the frontend's own `Cargo.toml`.

From the [WebGpu repository's README](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu), the build program side is one line before the frontend is materialized:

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

Notice the order. A `Register()` call made after `MaterializeAsync` is not part of that build, and cargo then reports the frontend's dependency as "no matching package".

Every add-in has the same shape of call: `WebGpuCrates.Register()`, `GraphicsCrates.Register()`, `AnimationCrates.Register()`, `AudioCrates.Register()`, `GameEngineCrates.Register()`, `CardsAndDiceCrates.Register()` and `PlotterCrates.Register()`. A package's call registers the bundles of the packages it builds on first, so `GraphicsCrates.Register()` covers both WebGpu bundles and `CardsAndDiceCrates.Register()` covers the engine's. Registering the same bundle twice is harmless.

When two families are used together, each makes its call. The SoundAndPicture build program, from [`samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs), registers the graphics and the audio bundles:

```csharp
        // The crate bundles: registered BEFORE anything is materialized, or the frontend's dependencies on
        // codebrix-webgpu, codebrix-webgpu-graphics and codebrix-audio are "no matching package". The order does not
        // matter; crates two bundles both carry (the browser binding crates) are written once.
        GraphicsCrates.Register();
        AudioCrates.Register();
```

Notice that the order of the two calls does not matter. What does matter is that every add-in family pins `CodeBrix.WebPlatform.Core` exactly: the add-in packages must pin the same platform version as the FrontendBuilder the build program references, or NuGet reports a version conflict. A bundle may also not bring a version of a crate that the platform or another bundle carries in a different version; on such a clash nothing is written, and one `FrontendBuildException` lists every crate.

The frontend then names the crates it uses. This is adapted from SoundAndPicture's [`frontend/Cargo.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/Cargo.toml), with the version values elided as the blueprint elides them:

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
```

Notice what is not there: the frontend does not name the crates the bundles need underneath. `codebrix-webgpu` re-exports `wgpu` and `glam`, so you write `codebrix_webgpu::wgpu` and `codebrix_webgpu::glam`. Use the version each bundle carries: its folder in the package's crate archive names it, and the result of `MaterializeAsync` lists what every bundle added in `MaterializeResult.CrateBundles`.

> [!IMPORTANT]
> Each add-in's third-party notices are its own. The platform's notices do not cover a bundle's crates: serve `WebGpuCrates.ReadNotices()`, and `GraphicsCrates.ReadNotices()`, `AnimationCrates.ReadNotices()`, `AudioCrates.ReadNotices()`, `GameEngineCrates.ReadNotices()` or `PlotterCrates.ReadNotices()` for each add-in the site compiles in, beside the platform's own. [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) covers the notices file of a built site.

[03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) explains crate bundles, the vendor folder and the strict rule in full. The recipe "Register the crate bundles of two add-in families in one build program" in [BLUEPRINTS-ProjectLayoutAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md) has the project file too.

## A GPU canvas in a page

Everything in this chapter draws through one component: `WebGpuCanvas` from the `codebrix-webgpu` crate. It takes a GPU context, a list of layers and a clock. A layer is a renderer of yours that implements `CanvasRenderer`; the canvas host owns the frame loop, clears the canvas, and calls each layer in order with the frame's time from the one clock.

### The smallest canvas

The WebGpu README's first frontend sample asks the browser for a GPU context, makes a clock and two layers once, and shows the canvas or the message:

```rust
use codebrix_webgpu::{CanvasClock, CanvasLayers, GpuContext, RendererHandle, WebGpuCanvas, WebGpuUnavailable};
use dioxus::prelude::*;

#[component]
fn Page() -> Element {
    let gpu = use_resource(GpuContext::request);
    let clock = use_hook(CanvasClock::new);
    let layers = use_hook(|| CanvasLayers::new(vec![RendererHandle::new(Scene::new()), RendererHandle::new(Titles::new())]));
    let state = gpu.read();
    match &*state {
        None => rsx! { p { "Asking the browser for a WebGPU adapter..." } },
        Some(Err(reason)) => rsx! { WebGpuUnavailable { reason: reason.clone() } },
        Some(Ok(context)) => rsx! { WebGpuCanvas { context: context.clone(), layers, clock, class: "w-full aspect-video" } },
    }
}
```

Notice the three states. `Scene` and `Titles` are the application's renderers: each implements `CanvasRenderer` and draws with the `wgpu` device directly. The layers and the clock are made in `use_hook`, so they are made once, not on every render.

### Leave WebGPU content out where the browser has none

Most pages are better served by `WebGpuBoundary`. It makes its children only where WebGPU works; elsewhere it shows its `fallback`, or nothing at all when it has none. The children read the context with `use_gpu()`, and every boundary of a page shares one request to the browser. The README shows both forms:

```rust
use codebrix_webgpu::{use_gpu, CanvasClock, CanvasLayers, RendererHandle, WebGpuBoundary, WebGpuCanvas};
use dioxus::prelude::*;

#[component]
fn Page() -> Element {
    rsx! {
        h1 { "Welcome" }
        // An optional animation: where WebGPU is not available, it is simply not there.
        WebGpuBoundary { HeroAnimation {} }
        // A picture in its place instead.
        WebGpuBoundary {
            fallback: |_| rsx! { img { src: "/hero-still.webp" } },
            HeroAnimation {}
        }
    }
}

#[component]
fn HeroAnimation() -> Element {
    let gpu = use_gpu();
    let clock = use_hook(CanvasClock::new);
    let layers = use_hook(|| CanvasLayers::single(RendererHandle::new(Scene::new())));
    rsx! { WebGpuCanvas { context: gpu, layers, clock, class: "w-full aspect-video" } }
}
```

Notice that `use_gpu()` is called in a child of the boundary, never in the component that renders the boundary. It panics outside one. A page that needs more of the device - a power preference, features, limits - says so once with `set_page_gpu_options`, at the top of the root component.

The SoundAndPicture sample wraps every page's canvases in one component that shows a panel with the browser's reason where WebGPU is missing. From [`frontend/src/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/ui.rs):

```rust
/// The canvases of a page: made only where WebGPU works; elsewhere a panel that says so (the sound still plays).
#[component]
pub fn Pictures(children: Element) -> Element {
    rsx! {
        WebGpuBoundary {
            fallback: |reason: codebrix_webgpu::GpuUnavailable| rsx! {
                div { id: "no-webgpu", class: "mt-4 rounded-lg bg-slate-900 p-4 text-sm text-amber-200 ring-1 ring-white/10",
                    "WebGPU is not available in this browser ({reason.advice()}), so the pictures are not drawn; the sound and the timeline work as without them."
                }
            },
            {children}
        }
    }
}
```

Notice that the boundary shows nothing - never the fallback first - while the browser is still answering. Give the space a fixed size if the page must not move.

### Mount a canvas with its layer and the page's clock

A canvas on a content page passes its clock explicitly. From SoundAndPicture's [`frontend/src/pages/timeline.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/pages/timeline.rs):

```rust
#[component]
fn DialCanvas() -> Element {
    let site = use_site();
    let gpu = codebrix_webgpu::use_gpu();
    let report = use_hook(LayerReport::default);
    let layers = use_hook(|| CanvasLayers::single(RendererHandle::new(ShapeLayer::new(&gpu, DialScene::default(), report.clone()))));
    rsx! {
        WebGpuCanvas {
            context: gpu.clone(),
            layers,
            clock: site.clock.clone(),
            clear_color: wgpu::Color { r: 0.004, g: 0.005, b: 0.01, a: 1.0 },
            id: "timeline-canvas",
            label: "A dial, a beat lamp and the place in the track, drawn from the canvas clock's frame.",
            class: CANVAS,
        }
    }
}
```

Notice the `label`: it is the canvas's accessible name. A canvas without a clock of its own passed in gets a private one, which the page's seeks and transport never reach.

### One generic layer for every picture

When several pages draw 2D shapes made in code, write the batch, the render pass and the error handling once. SoundAndPicture's [`frontend/src/paint.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/paint.rs) declares a two-step `Scene` trait:

```rust
/// A picture of one page, drawn every frame.
pub trait Scene {
    /// Reads what this frame's picture needs from the frame (its time, points, timeline, analysis), before the batch
    /// is opened (the frame is then still free to read).
    fn read(&mut self, frame: &CanvasFrame<'_>);

    /// Draws the picture into the open batch. `size` is the canvas's size in CSS pixels.
    fn draw(&mut self, batch: &mut SpriteBatch, size: Vec2);

    /// The canvas's pointer, wheel and key input (nothing by default).
    fn input(&mut self, _input: &CanvasInput) {}
}
```

and one generic `ShapeLayer<S: Scene>` that implements the canvas host's `CanvasRenderer`:

```rust
impl<S: Scene> CanvasRenderer for ShapeLayer<S> {
    fn prepare(&mut self, _context: &GpuContext, _target: &CanvasTarget) {
        match SpriteBatch::new(&self.graphics) {
            Ok(batch) => self.batch = Some(batch),
            Err(error) => self.report.error(error.to_string()),
        }
    }

    fn render(&mut self, frame: &mut CanvasFrame<'_>) {
        if let Some(reason) = frame.context.lost_reason() {
            if !self.report.lost.replace(true) {
                let text = format!("the device was lost: {reason} (seen by a layer at its frame {}, {:.3} s after the page started)", *self.report.frames.borrow(), crate::web::now_ms() / 1000.0);
                crate::web::console_error(&text);
                self.report.error(text);
            }
        }
        self.scene.read(frame);
        let ratio = frame.info.pixel_ratio as f32;
        let size = Vec2::new(frame.info.width as f32 / ratio, frame.info.height as f32 / ratio);
        let graphics = self.graphics.clone();
        let mut failures = Vec::new();
        if let Some(batch) = self.batch.as_mut() {
            let mut graphics_frame = graphics.begin_canvas_frame(frame, None);
            // None: LOAD what the host cleared; a layer never clears.
            match graphics_frame.begin_render_pass(None, None) {
                Ok(mut pass) => {
                    let options = SpriteBatchBeginOptions { transform: Affine2::from_scale(Vec2::splat(ratio)), blend: BlendPreset::AlphaBlend };
                    if let Err(error) = batch.begin(&pass, options) {
                        failures.push(error.to_string());
                    }
                    self.scene.draw(batch, size);
                    if let Err(error) = batch.end(&mut pass) {
                        failures.push(error.to_string());
                    }
                }
                Err(error) => failures.push(error.to_string()),
            };
        }
        for error in failures {
            self.report.error(error);
        }
        for error in graphics.take_errors() {
            self.report.error(error.to_string());
        }
        *self.report.frames.borrow_mut() += 1;
    }

    fn input(&mut self, input: &CanvasInput) {
        self.scene.input(input);
    }
}
```

Notice four habits worth copying into any layer:

- Read the frame **before** opening the batch: the graphics frame borrows the canvas frame.
- `begin_render_pass(None, None)` loads what the host cleared. A layer never clears; the canvas's `clear_color` does.
- Draw in CSS pixels and let the batch's transform scale by the pixel ratio, so shapes keep their size on any display.
- Check `frame.context.lost_reason()` and drain `graphics.take_errors()` every frame, so a lost device or a failed draw is reported instead of a canvas going blank.

A layer also reads time from `frame.info.time`, never by adding up deltas: the first frame, the frame after a seek and the frame after a resume all have a delta of zero. Input arrives through the same layer as `CanvasInput` values; the canvas must have the focus for key input, and the canvas class shows keyboard focus with `focus-visible:`.

The recipes are in [BLUEPRINTS-GpuInContentPages.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-GpuInContentPages.md); the canvas host, layers, shaders, text and sprites are in [WebGpu](add-ins/WebGpu.md) and in the WebGpu repository's [BLUEPRINTS-GpuSetupAndSurfaces.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-GpuSetupAndSurfaces.md) and [BLUEPRINTS-DrawingAndShaders.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-DrawingAndShaders.md).

### The path when WebGPU is unavailable

There are three answers, from cheapest to richest:

| What the visitor without WebGPU sees | How |
| --- | --- |
| Nothing: the decoration is not there | `WebGpuBoundary` with no `fallback` |
| The add-in's own message | `WebGpuUnavailable { reason }`, or a fallback that uses `reason.advice()` |
| Still pictures of the same content | A fallback component that shows stills the backend serves, rendered offline from the same drawing code |

Where the GPU code sits behind a lazy loader, a better arrangement asks whether the browser has WebGPU **before** downloading anything, so a browser that cannot use the GPU piece never fetches it. That is covered in [Keeping heavy engines out of the first download](#keeping-heavy-engines-out-of-the-first-download) below.

## The structure of a real-time 3D application

A single scene in a page is a component and a layer. An application - several scenes of one kind, each built from data the backend sends, with loading states, a camera that rides, effects and a page around each - needs a structure. The recipes for it are in [BLUEPRINTS-Building3DApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Building3DApplications.md). Most of them are patterns: illustrative code with invented content that no application in the repository contains, given so you can see the shape.

```mermaid
flowchart LR
  Route[Route per scene] --> Page[Generic scene page]
  Page --> Loader[One lazy scene loader]
  Loader --> View[Scene window]
  View --> Layer[Canvas layer]
  Layer --> Core[Drawing core]
  View --> Load[Loader and byte cache]
  Load --> Api[Backend scene description]
```

### An engine module with one job per file

Keep the machinery every scene uses in one module, and keep pages away from the GPU. The pattern opens `src/engine/mod.rs` with a doc comment that is its map:

```rust
//! THE SCENE ENGINE: the machinery every scene uses. A scene is built from the backend's
//! DESCRIPTION (api/scenes/<id>) and the bytes it names.
//!
//! - `load`       the description and the files (model files and what they name, paths, skies)
//! - `cache`      the page's cache of those bytes, with a budget
//! - `scene_data` the loaded scene as plain data (no browser code)
//! - `renderer`   the frame: models, instances, clips, cameras, passes (no browser code)
//! - `layer`      the canvas layer: the page's controls in, the statistics out
//! - `view`       the scene window: canvas, control bar, keys, loading and failure states
//! - `sky`, `glow`, `shadow`, `water`, `particles`, `path`, `ride_camera`, `ride_clock`
//!                one feature each, called by `renderer`

pub mod cache;
pub mod controls;
pub mod glow;
pub mod layer;
pub mod load;
pub mod particles;
pub mod path;
pub mod renderer;
pub mod ride_camera;
pub mod ride_clock;
pub mod scene_data;
pub mod shadow;
pub mod sky;
pub mod view;
pub mod water;

// What pages may use: the scene component, its words, and what a page shares with it.
pub use controls::{LoadProgress, PageLink};
pub use load::SceneRequest;
pub use view::{ExampleScene, SceneLabels, WINDOW_HEIGHT};
```

Notice the rule that keeps it working: a new behavior is a new field of the scene description with its handling in `renderer`, never a special case in one page. A page passes an id, its words and a link of signals; everything else comes from the description.

### A drawing core with no browser code, wrapped in a thin layer

Split the frame in two. A core (`renderer.rs`) draws a frame from plain inputs into any `GraphicsFrame`; a canvas layer (`layer.rs`) turns the page's signals into those inputs and publishes what the core reports. The browser side of the pattern:

```rust
use codebrix_webgpu::{CanvasFrame, CanvasInput, CanvasRenderer, CanvasTarget, GpuContext};
use codebrix_webgpu_graphics::GraphicsContext;
use dioxus::prelude::*;

pub struct SceneLayer {
    graphics: GraphicsContext,
    core: SceneDrawing,
    controls: ControlSignals,
    errors: Signal<Vec<String>>,
}

impl CanvasRenderer for SceneLayer {
    fn prepare(&mut self, _context: &GpuContext, _target: &CanvasTarget) {
        self.core.prepare();
        self.publish_errors();
    }

    fn resize(&mut self, _context: &GpuContext, width: u32, height: u32) {
        self.core.resize(width, height);
        self.publish_errors();
    }

    fn render(&mut self, frame: &mut CanvasFrame<'_>) {
        let info = frame.info;
        let state = frame_controls(&self.controls);
        let report = {
            let mut graphics_frame = self.graphics.begin_canvas_frame(frame, None);
            self.core.draw(&mut graphics_frame, &info, &state, DrawTo::CANVAS)
        };
        self.publish_errors();
        let Some(report) = report else { return };
        if report.drawn && !*self.controls.ready.peek() {
            self.controls.ready.set(true);
        }
    }

    fn input(&mut self, input: &CanvasInput) {
        self.core.input(input);
    }
}
```

Notice that the layer reads signals with `peek` and writes `ready` only on a change. Keep `renderer`, the path maths, the clock and the camera maths free of `web_sys` and Dioxus: they then compile natively for unit tests and for an offscreen renderer that draws the same frames the page shows. Give the core the clock as a plain function pointer (`now: fn() -> f64`), so the layer passes the browser's clock and a native host passes its own. [12 - Testing your web application](12-testing-your-web-application.md) has the native tests.

When the overview of the application needs everything a scene layer does plus labels, hover, picking and a camera flight, do not fork the layer: wrap it in another `CanvasRenderer` that forwards `prepare`, `resize`, `render` and `input` and does its own work around them.

### Scenes the backend describes

The backend describes each scene as JSON - which model files to fetch, what stands where, the camera, the lights - and the frontend builds the scene from that description. On the backend side, the pattern keeps one catalog of scenes and answers one description per id:

```csharp
[HttpGet("{id}")]
[ProducesResponseType(typeof(SceneDescription), StatusCodes.Status200OK)]
public IActionResult Describe(string id)
{
    SceneDescription description = SceneIndex.Describe(library, id);
    if (description == null) return new ApiProblemResult(ApiProblems.NotFound("There is no scene named '" + id + "'."));
    return Ok(description);
}
```

Notice the not-found answer: an unknown id is the platform's standard error body, which the generated client reads as an `ApiError`. In the pattern, every scene's recipe resolves its model names against the embedded model files when the description is built and throws for a name that does not exist, so a typo is a clear error rather than a blank spot in the browser. The backend never opens a model file: the browser's graphics crate reads clips and triangles from it.

In the frontend, every file a scene names is fetched through one address dispatcher that maps an address to the right generated call, and the fetched bytes are kept for the page's life in a cache with a budget that never drops the open scene's bytes. The glTF files are read with `GltfDocument::parse` and built into one `GltfModelSet` per scene, so an image several models share is decoded and uploaded once; `max_texture_size` per model is the main lever on GPU memory. Delivering models from the backend is in [Graphics3D](add-ins/Graphics3D.md) and the WebGpu repository's [BLUEPRINTS-ModelAndAssetDelivery.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ModelAndAssetDelivery.md).

### One lazy loader shared by every scene page

If several routes show 3D scenes, put wgpu, the Graphics crate and your engine behind **one** `LazyLoader`. Code reached through a single piece is not shared, so the engine arrives once, as one named piece, with the first scene the visitor opens; pages that show no scene never download it. The pattern's `scene.rs` lives outside the engine:

```rust
use dioxus::prelude::*;

use crate::engine::{ExampleScene, PageLink, SceneLabels, SceneRequest};
use crate::gpu::GpuSlot;

/// What a page asks the scene piece to show.
#[derive(Clone, PartialEq)]
pub enum SceneView {
    Scene { request: SceneRequest, label: String, labels: SceneLabels, link: Option<PageLink> },
}

/// The loader of the scene piece: wgpu, the graphics crate and the engine live behind it.
static SCENE: wasm_split::LazyLoader<SceneView, Element> =
    wasm_split::lazy_loader!(extern "scene_piece" fn scene_view(view: SceneView) -> Element);

fn scene_view(view: SceneView) -> Element {
    match view {
        SceneView::Scene { request, label, labels, link } => rsx! {
            GpuSlot { labels: labels.clone(), link, ExampleScene { request, label, labels, link } }
        },
    }
}

/// The height of the scene window (repeated here: this file is outside the piece).
const WAITING_HEIGHT: &str = "h-[72svh] min-h-[24rem]";

#[component]
fn SceneLoader(view: SceneView, #[props(into)] waiting: String) -> Element {
    let loaded = use_resource(|| async { SCENE.load().await });
    match loaded() {
        Some(true) => match SCENE.call(view) {
            Ok(view) => view,
            Err(error) => rsx! { p { role: "alert", "The scene could not be shown: {error}" } },
        },
        _ => rsx! { div { class: "flex items-center justify-center {WAITING_HEIGHT}", "{waiting}" } },
    }
}

/// What a scene page puts in its body.
#[component]
pub fn LazyRideScene(#[props(into)] id: String, #[props(into)] label: String, labels: SceneLabels, link: PageLink, #[props(into)] waiting: String) -> Element {
    rsx! { SceneLoader { waiting, view: SceneView::Scene { request: SceneRequest { id }, label, labels, link: Some(link) } } }
}
```

Notice that the loader's function is the only place that names the engine. A page module must not `use` engine types except through the enum's plain-data fields: a page that calls an engine function pulls the engine into its own piece. The waiting box has the scene window's height, so the page does not jump when the scene arrives.

> [!WARNING]
> A piece that fails to download is never reported to your code. `load()` does not answer `false` - it never answers - so the waiting box stays, the browser's console shows "Failed to load wasm-split module", and only a reload of the page tries the piece again. Design the waiting state as what the visitor may see for good.

### A generic scene page

With a fixed set of scenes that all look and behave the same, one page component takes the id, and each route is one line. From the pattern in [BLUEPRINTS-RoutingAndNavigation.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RoutingAndNavigation.md):

```rust
#![allow(non_snake_case)]

use dioxus::prelude::*;

#[derive(Clone, Debug, PartialEq, Routable)]
#[rustfmt::skip]
pub enum Route {
    #[layout(SiteLayout)]
        #[route("/")]
        Home {},
        #[route("/ride/first-ride")]
        FirstRide {},
        #[route("/ride/second-ride")]
        SecondRide {},
        #[route("/:..segments")]
        NotFound { segments: UnknownPath },
}

// pages/first_ride.rs - the whole page.
#[component]
pub fn FirstRide() -> Element {
    rsx! { RidePage { id: "first-ride" } }
}
```

Notice that the routes are fixed rather than one parametrized `/ride/:id`: with bundle splitting each route is its own small piece, and a fixed set costs nothing extra. The generic `RidePage` reads the item's words through the generated client and renders `LazyRideScene` with its id. Adding an item is the backend's scene description and words, one route, and one id in a list.

### Loading stages

A scene takes seconds to arrive: the engine piece downloads, the description and the model files are fetched, then the first frame uploads the models and bakes the skies. A loading overlay that names the real stage is honest and calm - and because it must play before the engine piece arrives, it lives in the page, not in the engine. The pattern carries the stage in the page link:

```rust
#[derive(Clone, Debug, PartialEq)]
pub struct LoadProgress {
    /// "engine" while the piece arrives, then "models", "packs", "sky", then "ready".
    pub key: &'static str,
    pub done: u32,
    /// 0 while unknown.
    pub total: u32,
}

/// Tells `stage` where loading is, writing only a change.
fn report(stage: Option<Signal<LoadProgress>>, key: &'static str, done: u32, total: u32) {
    if let Some(mut stage) = stage {
        let next = LoadProgress::at(key, done, total);
        if *stage.peek() != next {
            stage.set(next);
        }
    }
}
```

Notice the `peek`-guarded write: every `set` re-renders the page. The first drawn frame sets `ready`; a failure also sets `ready`, so the overlay lifts and the error shows. Every message names what failed and where it came from ("The model file '...' could not be read from the backend: ..."), so a failure is diagnosable from the page alone. Honor reduced motion in the overlay's own CSS.

### The order of a frame

One picture with opaque and translucent models, your own multiplied ground decals, a sky, refracting water, particles, glows and tone mapping has exactly one correct order. Into an HDR `Rgba16Float` target with its own `Depth32Float` depth: every instance queued and `end_opaque`; the decals; the skybox, only where nothing covered it; then, with water, capture color and depth and draw the water in a second pass; then `end_blended` of the same renderer, back to front over the sky and the water; then particles, glows and additive passes; finally a tone-map pass into the canvas. The heart of the pattern:

```rust
    // Particle systems step outside any pass, before the pass that draws them.
    particles.update(graphics_frame, ride_time, delta)?;
    let timestamps = gpu.timer.as_ref().map(|t| t.pass(0)).transpose()?;
    let options = RenderPassOptions { label: Some("scene".to_string()), timestamps, ..RenderPassOptions::default() };
    let mut pass = graphics_frame.begin_render_pass_with_options(Some(&hdr.view()), Some(Color4::BLACK), Some(1.0), &options)?;
    gpu.renderer.begin(&pass, &camera, Some(&lighting))?;
    for placement in gpu.placements.iter().filter(|p| p.shown && group_visible(&groups, &p.group)) {
        for instance in &placement.instances {
            gpu.renderer.draw(instance)?;
        }
    }
    gpu.renderer.end_opaque(&mut pass)?;
    if shadows_on && !shadows_late {
        gpu.shadow.draw(&mut pass, &camera, aspect, shadow_darkness)?;
    }
    gpu.skybox.draw_environment(&mut pass, &camera, &environment, SkyboxDrawOptions { intensity: sky_intensity, rotation: 0.0, exposure: 1.0 })?;
    if let Some(water) = gpu.water.as_mut() {
        drop(pass);
        water.capture(graphics_frame, hdr)?;
        let timestamps = gpu.timer.as_ref().map(|t| t.pass(2)).transpose()?;
        let options = RenderPassOptions { label: Some("scene, pass B".to_string()), timestamps, ..RenderPassOptions::default() };
        pass = graphics_frame.begin_render_pass_with_options(Some(&hdr.view()), None, None, &options)?;
        water.draw(&mut pass, &camera, &water_lighting, time, None)?;
    }
    gpu.renderer.end_blended(&mut pass)?;
    particles.draw(&mut pass, &camera)?;
    gpu.glows.begin(&pass, &camera, time)?;
    gpu.glows.add_all(&glows);
    gpu.glows.end(&mut pass)?;
    drop(pass);
    {
        let timestamps = gpu.timer.as_ref().map(|t| t.pass(1)).transpose()?;
        let options = RenderPassOptions { label: Some("tone map".to_string()), timestamps, ..RenderPassOptions::default() };
        let mut pass = graphics_frame.begin_render_pass_with_options(to.target, None, None, &options)?;
        gpu.tone.apply_in_pass(&mut pass, hdr.color())?;
    }
```

Notice that the skybox goes between `end_opaque` and `end_blended`. Drawn after all the models, it would cover every translucent part that has only sky behind it. With water, the blended half must be drawn in the second pass, after the water, or the water covers it. A GPU timer times each pass only where the browser grants `TIMESTAMP_QUERY`; ask for it as an optional feature and leave GPU timing out where it is missing.

Lights, shadows, glows, particles and water each have their recipes in [Graphics3D](add-ins/Graphics3D.md) and the WebGpu repository's [BLUEPRINTS-LightingAndEffects.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-LightingAndEffects.md).

### Cameras and clocks

Each scene gets its own orbit limits, pan box and auto-orbit from its description. The pattern builds the Graphics crate's `OrbitController` from them and drives it every frame:

```rust
use codebrix_webgpu_graphics::{Camera, OrbitCamera, OrbitController, OrbitLimits};

let c = &description.camera;
let mut orbit = OrbitCamera::new();
orbit.set_min_distance(c.min_distance.min(0.25));
orbit.target = vec3(&c.target);
orbit.set_distance(start.distance.unwrap_or(c.distance));
orbit.set_pitch(start.pitch.unwrap_or(c.pitch_degrees).to_radians());
orbit.yaw = start.yaw.unwrap_or(c.yaw_degrees).to_radians();
// The scene's own limits; the controller brings the starting pitch and distance within them.
let limits = OrbitLimits { min_pitch: c.min_pitch_degrees.to_radians(), max_pitch: c.max_pitch_degrees.to_radians(), min_distance: c.min_distance, max_distance: c.max_distance };
let mut controller = OrbitController::with_limits(orbit, limits);
if let (Some(min), Some(max)) = (c.pan_min.as_ref(), c.pan_max.as_ref()) {
    controller.pan_bounds = Some((vec3(min), vec3(max)));
}
controller.auto_orbit_start_yaw = orbit.yaw;
controller.auto_orbit_speed = c.auto_orbit_degrees_per_second.to_radians();
let fixed = start.yaw.is_some() || start.pitch.is_some() || start.distance.is_some() || start.still;
if fixed || c.auto_orbit_degrees_per_second == 0.0 {
    controller.set_auto_orbit(false);
}
let mut camera = Camera::new();
camera.field_of_view = c.field_of_view_degrees.to_radians();
camera.near_plane = c.near_plane;
camera.far_plane = c.far_plane;

// Every frame, orbiting:
controller.set_viewport(&camera, info.height as f32 / info.pixel_ratio.max(0.01) as f32);
controller.update(info.time);
controller.apply(&mut camera);
```

Notice `set_viewport` with the canvas's CSS height every frame, so a pan moves the content exactly with the pointer on every screen. A fixed camera from the address (`yaw=`, `pitch=`, `distance=`, `still`) switches auto-orbit off for repeatable pictures.

Not everything in a scene should run on the same clock. A speed control should speed up the ride - vehicles, the machine's clips, sparks - but not the trees and the water around it. The pattern keeps a second clock that advances by the canvas clock's delta times a rate, and snaps to the canvas time on the first frame and after a seek:

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq)]
pub struct MotionClock {
    time: Option<f64>,
}

impl MotionClock {
    /// The ride's time and its step for a canvas frame at `time`, `delta` after the frame before
    /// (`previous`: that frame's time; None for the first), at `rate`.
    pub fn advance(&mut self, time: f64, delta: f64, previous: Option<f64>, rate: f64) -> (f64, f64) {
        // The canvas clock reports a delta of 0 with a moved time after a seek.
        let seek = previous.is_some_and(|p| delta == 0.0 && (time - p).abs() > 1e-9);
        let (now, step) = match self.time {
            Some(last) if !seek => {
                let step = delta.max(0.0) * rate.max(0.0);
                (last + step, step)
            }
            _ => (time, 0.0),
        };
        self.time = Some(now);
        (now, step)
    }
}
```

Notice that the clock is plain Rust with no browser code, so a native test proves that a change of speed carries on from where the ride is. Anything integrated over the ride's delta - particle systems, eased cameras - must accept larger steps at higher speeds. Animated model instances are posed with `AnimationPlayer::update_all_to_since_zero`, and only for the placements that are shown: the first call poses the clips as if they had played since time zero, so a page opened at a later time, or a seek, shows the pose of that time.

The blueprint file goes further: a minimum horizontal field of view on tall phone canvases, a glide between an orbit and a ride-along view, a ride camera that looks into the curves, looking around relative to a moving vehicle, and a flight to a chosen landmark.

### Teardown: GPU objects end with the component, bytes stay

When a visitor leaves a scene page, everything on the GPU for that scene should go and every task it started should stop, while the fetched bytes stay so coming back is quick. Make every GPU object inside the layer, in `prepare`, and hold the layer only through `use_hook` in the scene window component. The pattern:

```rust
#[component]
fn SceneWindow(scene: LoadedScene, label: String, labels: SceneLabels, link: Option<PageLink>) -> Element {
    let context = use_gpu();
    let graphics = use_hook(|| GraphicsContext::wrap_gpu_context(&context));
    let clock = use_hook(CanvasClock::new);
    let stats = use_signal(SceneStats::default);
    let errors = use_signal(Vec::<String>::new);
    let timer_slot: Rc<RefCell<Option<GpuTimer>>> = use_hook(|| Rc::new(RefCell::new(None)));
    let controls = use_control_signals(&scene);
    // The layer (and every GPU object it makes in prepare) lives exactly as long as this component.
    let layers = {
        let graphics = graphics.clone();
        let scene = scene.clone();
        let timer_slot = timer_slot.clone();
        use_hook(move || CanvasLayers::single(RendererHandle::new(SceneLayer::new(graphics, scene, controls, stats, errors, timer_slot))))
    };
    rsx! { WebGpuCanvas { context: context.clone(), layers, clock: clock.clone(), class: "block w-full" } }
}
```

Notice what does the work: when the route changes the component is dropped, the canvas host stops its frame loop and lets go of the layers, and every GPU resource is released with the layer. Do not keep `Model`s or environment maps in a `thread_local!` "to be quick next time": the GPU memory of every scene visited would stay. Keep bytes; rebuild GPU objects per visit. (The opposite choice - keeping GPU objects for the page's life - suits one small model that comes and goes with scrolling, covered in [Small GPU pieces inside content pages](#small-gpu-pieces-inside-content-pages).)

### Keeping a large scene fast

Most of the savings come from not doing work and not waking Dioxus:

- Publish statistics every N frames, averaged, never every frame: a `set` re-renders the page.
- Write a signal only when its value changes.
- Animate only what is shown; skip hidden groups and variants entirely.
- Rebuild derived GPU data only when its inputs change.
- Halve big textures in the browser per model with `GltfLoadOptions { max_texture_size, .. }`.
- Keep frustum culling on and read `frame_stats().culled_instances`.
- Put label positions on their own component and publish them only when they move by half a pixel.
- Time the passes with a GPU timer where the browser grants timestamps. A headless browser is vsync-paced, so the frame interval alone does not show headroom; the layer's own CPU milliseconds and the GPU pass times do.

## Animation players and long animations in code

When animation is the application's content - a catalog of animated films, a page per film and a player - the Animation package draws it and the structure matches the 3D application: one engine piece behind a lazy loader, a page per item, a player that keeps its GPU context and fonts for the page's life. The recipes are in [BLUEPRINTS-AnimationPlayersAndFilms.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-AnimationPlayersAndFilms.md), and they are patterns. The Animation crate's own features - sessions, layers, shapes, text, wipes, SVG and Lottie - are on the [Animation](add-ins/Animation.md) page.

First, the smallest animation. The WebGpu README draws a circle whose color eases through a ramp, with the session's time set from the frame's time every frame:

```rust
use std::cell::RefCell;
use std::rc::Rc;
use codebrix_webgpu::{CanvasLayers, RendererHandle};
use codebrix_webgpu_animation::animation::{ColorRamp, Easing};
use codebrix_webgpu_animation::rendering::AnimationLayer;
use codebrix_webgpu_animation::shapes::{CircleShape, ShapeOptions};
use codebrix_webgpu_animation::{Color, DrawingSession, DrawingSessionOptions};

let mut session = DrawingSession::new(DrawingSessionOptions { calibration_size: (1280, 720), layer_opacity: 255, ..Default::default() });
session.add_layer("Dots", Color::from_rgb(255, 176, 72))
    .add_shape(CircleShape::new(640.0, 360.0, 40.0, ShapeOptions { is_filled: true, ..Default::default() })?);
let ramp = ColorRamp::from_colors(&[Color::from_rgb(214, 96, 120), Color::from_rgb(120, 90, 210)])?;
let session = Rc::new(RefCell::new(session));
let layer = AnimationLayer::new(move |frame, scene| {
    let mut s = session.borrow_mut();
    if let Some(dots) = s.get_layer_mut("Dots") {
        dots.set_color(ramp.at(Easing::sine_in_out((frame.info.time / 4.0).fract())));
    }
    s.set_time(frame.info.time);   // the frame's time from the host's one clock
    s.render(scene, frame.info.width, frame.info.height);
});
let layers = CanvasLayers::new(vec![RendererHandle::new(layer)]);
```

Notice the comment on `set_time`: the animation is driven by the frame's time from the host's one clock, never by a clock of its own, so pausing the canvas clock stops it with everything else.

### A film as a type that builds its sessions once

For a film of half a minute or more, building layers, shapes and bindings every frame would be wasteful. The pattern puts each film behind a three-method trait of the application's own:

```rust
use codebrix_webgpu_animation::rendering::VectorScene;
use codebrix_webgpu_animation::text::FontRegistry;
use codebrix_webgpu_animation::{DrawingSession, RectangleF, SessionRenderOptions};

/// The film's calibrated frame: every builder draws in these units (16:9).
pub const FRAME: (u32, u32) = (1280, 720);

/// What every film's builder is handed.
#[derive(Clone)]
pub struct FilmSet {
    /// The fonts, fetched and registered once by the engine.
    pub fonts: FontRegistry,
    /// The words the film draws, from its content (the title first).
    pub captions: Vec<String>,
}

/// One film. Implement it in a module of its own under `films`.
pub trait Film {
    /// The film's length in seconds; it loops.
    fn duration(&self) -> f64;
    /// A still worth stopping on: what reduced motion shows, paused.
    fn poster(&self) -> f64;
    /// One version of the film, built whole. The calibrated frame is FRAME.
    fn build(&self, version: Version, film_set: &FilmSet) -> Result<DrawingSession, String>;
}
```

`build` returns a whole `DrawingSession`, made once when the player mounts. A wrapper keeps the built sessions, wraps the clock to the film's length, and each frame sets the time on the session it draws:

```rust
let t = film.local(clock_seconds);
film.draw(version, t, scene, width, height, None);
```

Notice what follows from this: everything in a session is a function of the time it is given. The poster still, a seek and a paused frame are all `draw` at another `t`, with no extra code. Never read a clock inside a film, build every version once (never in the frame loop), and give every session drawn in one frame the same `t` - also the outgoing one during a wipe - or the two drift apart. Take the crate's reports (`take_reports()`) after the first frames and log them: a binding to a layer name that does not exist is reported, not panicked.

A film that outgrows one file becomes a folder of modules by concern, with the same file names in every film: `mod.rs` for the type and its versions, `choreography.rs` (or `story.rs` for a film cut in shots) for the timing, `geometry.rs` for shapes made once, `pen.rs` for how each version draws, `assets.rs` for its own files, `title.rs` for the title card.

### Timing as a choreography module

Timing scattered through the drawing code cannot be read, retimed or tested. Timing in one module reads like an exposure sheet and is shared by every version of the film. The pattern opens with the film's time table and makes every moving thing one public function of `t`:

```rust
//! WHEN EVERYTHING HAPPENS - the one choreography every version is bound to, so the versions stay
//! in step. Units are the film's calibrated frame (1280 x 720).
//!
//!    0.0 -  2.0  SCENE 1  the floor draws itself on
//!    1.5 -  7.0  SCENE 2  the ball drops in and bounces, each bounce lower
//!    8.5 - 12.0  SCENE 3  the title card arrives under the resting ball
//!   12.0 - 14.0  SCENE 4  everything draws back; the film loops

use crate::engine::films::film_set::{gentle, lerp, span};

/// The film's length (it loops).
pub const DURATION: f64 = 14.0;
/// A still that shows it whole: the ball at rest over the title.
pub const POSTER: f64 = 10.6;
/// The floor's height, and the ball's radius.
pub const FLOOR: f64 = 560.0;
pub const RADIUS: f64 = 40.0;
/// Where the ball travels across the frame.
pub const ACROSS: (f64, f64) = (240.0, 1040.0);
/// The bounces: (when it lands, the height of the arc that follows).
pub const BOUNCES: [(f64, f64); 4] = [(2.6, 300.0), (4.2, 180.0), (5.4, 90.0), (6.2, 0.0)];

/// The ball's centre at `t`: falling into the first landing, then an arc between landings.
pub fn ball_centre(t: f64) -> (f64, f64) {
    let x = lerp(ACROSS.0, ACROSS.1, gentle(span(t, 1.5, 7.0)));
    let rest = FLOOR - RADIUS;
    let first = BOUNCES[0].0;
    if t < first {
        let u = span(t, 1.5, first);
        return (x, lerp(-RADIUS, rest, u * u));
    }
    for pair in BOUNCES.windows(2) {
        let ((land, height), (next, _)) = (pair[0], pair[1]);
        if t < next {
            let u = span(t, land, next);
            return (x, rest - 4.0 * height * u * (1.0 - u));
        }
    }
    (x, rest)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn the_ball_touches_the_floor_at_every_landing() {
        for (land, _) in BOUNCES {
            assert!((ball_centre(land).1 - (FLOOR - RADIUS)).abs() < 1e-9);
        }
    }
}
```

Notice that the module imports only the film set's time helpers, never the Animation crate, so it compiles and tests natively. The drawing modules then bind element properties to these functions; the film set's `bind_float` and `bind_point` helpers wrap `BoundTrack::float_fn` and `point_fn` so a film binds any property to a closure of time in one line. The blueprint file adds characters paced by the distance they travel, a shot table with dissolves and camera moves, fades through black with one veil, and a seamless loop proved by native tests.

### The player

The player needs three independent things before it can draw - a device, the fonts and the film's own piece - so it starts all three at once and waits only for the longest. Two thread-locals in the engine piece keep the `GpuContext` and the filled `FontRegistry` for the page's life, so moving from one film's page to another asks the browser for nothing new. The fonts are the application's own choice: font files it serves from its backend, registered under explicit family names. The Animation crate draws only with fonts registered in the `FontRegistry` - it never reads a system font and has no fallback font - so text made before its font is registered fails with an error instead of falling back.

A visitor who asked the system for reduced motion should not be met by a moving picture. The pattern reads the media query once and, when the canvas's layers are built, opens the player paused on the film's poster frame:

```rust
// When the layers are built (before the first frame):
if start.reduced {
    clock.seek(scene.poster());
    clock.pause();
} else {
    clock.seek(start.t);
}
if start.paused {
    clock.pause();
}
```

Notice that the poster frame is part of the film's own definition, the `poster()` of the trait. The same start-up step reads developer options from the address - a start time, a paused start, a version - through `codebrix_webplatform::browser::opened_query_value`. Under reduced motion, version buttons switch at once instead of wiping.

A browser without WebGPU sees a few still pictures in the player's frame with one quiet line saying the moving version plays where WebGPU is available, and a browser with WebGPU never fetches that list of pictures.

### Staying inside the frame budget

A long film accumulates elements, and most of them are off screen or covered most of the time. The habits the blueprint records:

- Give elements that are visible only part of the film time windows, including everything under an opaque title card.
- Return `None` from an element factory when its subject is off camera: nothing is built and nothing is drawn.
- Split a still shape that needs a binding for one short moment into three copies - still before, still after, and a bound copy whose window covers only that moment.
- Prefer a gradient fill to an effect: gradients cost no offscreen level.
- Keep effects to one offscreen level inside a plain layer, because a wipe or a faded group around the film adds one more. Check every version and every wipe with the renderer's statistics (`RenderStats` and its `unsupported` count) and ship nothing that drops an effect.

## A game in a page

The GameEngine add-in runs a game on a canvas of its own. The game is a type that implements the engine's `Game` callbacks; the page makes a `GameHost` once and shows it in a `GameCanvas`. The smallest form, from the [GameEngine repository's README](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine):

```rust
use codebrix_gameengine::browser::{GameCanvas, GameHost};
use codebrix_gameengine::{Engine, EngineConfiguration, FixedUpdateStep, Game};
use dioxus::prelude::*;

struct MyGame;

impl Game for MyGame {
    fn on_fixed_update(&mut self, _engine: &mut Engine, _step: FixedUpdateStep) {
        // the game's rules, 60 times a second
    }
}

#[component]
fn Play() -> Element {
    let host = use_hook(|| GameHost::new(EngineConfiguration::default(), MyGame));
    rsx! { GameCanvas { host, canvas_class: "game-canvas" } }
}
```

Notice `use_hook`: the canvas holds the host weakly, so a host dropped while its canvas shows it draws nothing and its sounds stop. The canvas also follows its displayed size, so `canvas_class` must give it a CSS size.

A real game page wraps the game area in a `WebGpuBoundary` and makes its host with a factory, because the game registers sounds and lays out touch controls as it is made. From BrixInvaders' [`frontend/src/game_page.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/src/game_page.rs):

```rust
/// The class of the element around the canvas (the element taken full screen).
const GAME_BOX: &str = "h-full w-full";

/// The class of the canvas: the whole window (the engine letterboxes the playfield into it).
const GAME_CANVAS: &str = "block h-full w-full bg-black outline-none";

/// Makes the page's game host with the game in it, over the browser's local storage: the game is made OVER the
/// host's own engine (it registers its sounds with the engine's sound facade, makes its particle surface and lays out
/// the on-screen touch controls as it is made).
fn make_host() -> GameHost {
    let seed = crate::web::time_seed();
    GameHost::with_game_factory(BrixInvadersGame::engine_configuration(), GameHostOptions::default(), move |engine| BrixInvadersGame::new(engine, Box::new(LocalStorage), seed))
}

/// The page.
#[component]
pub fn GamePage() -> Element {
    let fallback = move |reason| {
        rsx! {
            WebGpuUnavailable {
                reason,
                class: "mx-auto mt-24 max-w-xl rounded-lg border border-amber-400/60 bg-slate-900 p-6 text-amber-100",
                heading_class: "text-xl font-semibold",
                text_class: "mt-2 text-sm leading-relaxed",
            }
        }
    };
    rsx! {
        div { class: "relative h-dvh w-screen overflow-hidden bg-black",
            WebGpuBoundary { fallback, GameArea {} }
        }
    }
}
```

Notice three things. `GameHostOptions::default()` makes the page's one audio engine and ticks it once per animation frame, so a game page needs no audio set-up of its own. The engine configuration comes from the game crate, not the page: the playfield size, the letterbox and the start gate belong to the game. And the seed comes from the clock, so every visit plays a different game while the game crate itself takes the seed as a number and stays deterministic in tests.

The game itself implements four callbacks. From BrixInvaders' [`game.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/game.rs):

```rust
impl Game for BrixInvadersGame {
    fn on_started(&mut self, engine: &mut Engine, action: StartAction) {
        self.started = true;
        self.session.write_log(format!("started by {action:?}: sound and gamepads on"));
        self.apply_levels(engine);
        self.music.start(&mut engine.managers.music);
        self.carry_out(engine);
    }

    fn on_waiting_frame(&mut self, _engine: &mut Engine, frame: &FrameTime) {
        self.waiting_time += frame.delta;
    }

    fn on_fixed_update(&mut self, engine: &mut Engine, step: FixedUpdateStep) {
        if engine.is_waiting_for_start() {
            return;
        }
        self.step(engine, step.delta_seconds);
    }
```

Notice the start action. `on_started` runs once, at the first frame after the first click, tap or key - the action that also starts the sound and the game controllers, as browsers require. Frames before it go to `on_waiting_frame`, so a splash can animate, and the fixed step returns early while the engine waits. `on_render` (not shown) clears the game's draw lists, paints the current screen and submits each list to the engine at its z-order.

Input, drawing, sound and music, saves and assets, and testing games each have a blueprint file in the GameEngine repository, starting with [BLUEPRINTS-GameHostingAndLoop.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameHostingAndLoop.md); the [GameEngine](add-ins/GameEngine.md) page walks through them. A game canvas can also sit under ordinary Dioxus panes in one page, sharing the host with every pane.

### Cards and dice

The CardsAndDice package adds cards, decks, piles and dice decided by seeded generators, an animated tabletop with deals, flips, rolls and drag and drop, and a card composer that writes wrapped text onto cards in a font the game supplies. Its build program call registers the engine's crates first:

```csharp
using CodeBrix.WebPlatform.GameEngine.CardsAndDice;

CardsAndDiceCrates.Register();              // registers the engine's crates first
```

The card, tarot, dice and symbol artwork is served by the application's backend, with one line on the backend assembly:

```csharp
using CodeBrix.WebPlatform.Core.Mapping;
using CodeBrix.WebPlatform.GameEngine.CardsAndDice.Assets;

[assembly: WireFileSource(typeof(CardsAndDiceFileSource), FileSourceAccess.AllowAnonymous)]
```

Notice that this package is referenced by the backend as well as the build program: the build program for its crates, the backend for its artwork. [CardsAndDice](add-ins/CardsAndDice.md) has the tabletop, and [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) explains file sources.

## Sound

The Audio add-in plays pre-recorded sound through the browser's Web Audio engine: effects at exact times, streamed and seekable long tracks, loops, groups, fades, panning and positional sound, the browser's built-in effects, and analysis for visualizers. Every time is a timeline time in seconds. Its build program call is `AudioCrates.Register()`, and the frontend names `codebrix-audio`. [Audio](add-ins/Audio.md) covers the engine in full; the recipes start at the Audio repository's [BLUEPRINTS-Audio-GettingStarted.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-GettingStarted.md).

### One engine, made at start-up

Make **one** `AudioEngine` per page, at start-up. No user action is needed to make it. Making it registers the engine as the platform's clock and sound providers and attaches listeners that start the audio at the first click, tap or key anywhere on the page. From SoundAndPicture's [`frontend/src/site.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/site.rs):

```rust
impl Site {
    /// Makes the page's state: the engine unless `with_audio` is false, and the clock (made the timeline's
    /// controller when there is an engine).
    pub fn new(with_audio: bool) -> (Site, Option<String>) {
        let clock = CanvasClock::new();
        let (engine, problem) = if with_audio {
            // Making the engine registers it as the platform's clock and sound providers; audio starts at the first
            // click, tap or key on the page.
            match AudioEngine::new(codebrix_audio::browser::EngineOptions::default()) {
                Ok(engine) => (Some(engine), None),
                Err(error) => (None, Some(error.to_string())),
            }
        } else {
            (None, None)
        };
        if engine.is_some() {
            // The application's choice: the page's clock is the one that CONTROLS the timeline, so the transport moves
            // picture and sound together. Every other clock the application makes follows.
            clock.set_controls_timeline(true);
        }
```

Notice that `AudioEngine::new` can fail - a browser with no audio - and the page keeps its pictures running on frame time and says so. The `set_controls_timeline(true)` line belongs to the next section.

### The first user action

Browsers let a page make sound only after a user action. Until then the engine's `status()` is `NotStarted`, the timeline runs on frame time and nothing sounds; the first click, tap or key - or `engine.start()` inside your own button's handler - starts it, and the audio clock takes over the timeline from the same value, with no jump. The page should say why there is no sound and offer an obvious way to start it. From SoundAndPicture's [`frontend/src/layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/layout.rs):

```rust
    let not_started = site.engine.as_ref().is_some_and(|e| !e.audio_started());
```

```rust
                    if not_started {
                        button {
                            id: "start-audio",
                            class: BUTTON,
                            onclick: move |_| {
                                if let Some(engine) = start.as_ref() {
                                    engine.start();
                                }
                            },
                            "Start the sound"
                        }
                    }
```

Notice what happens to sound asked for before the first action. A one-off sound whose time has passed by then is dropped (a `SoundDropped` event); loops, and streams that begin when ready, begin when audio starts; a stream placed at a timeline time keeps its place and joins in position. That is why music placed at time zero stays in step with a picture that ran before the click.

### The engine in the frame loop

Making the engine starts no loop. It is driven once per animation frame from **one** loop - the application's own, or the engine's `run_frame_loop()` for an application that has none - early in the frame, before the pictures ask for the frame's time. From the same `site.rs`:

```rust
    /// The frame loop: every animation frame, the engine's tick, its events, then the pages. Runs for as long as
    /// the application does.
    pub async fn run_frames(self) {
        let mut site = self;
        loop {
            let timestamp = web::next_frame().await;
            selftest::note_frame(timestamp);
            if let Some(engine) = site.engine.as_ref() {
                engine.tick(timestamp);
                let events = engine.take_events();
                if !events.is_empty() {
                    let now = engine.now();
                    let mut list = site.events.write();
                    for event in events {
                        list.push(format!("{now:.3} {event:?}"));
                        site.log.borrow_mut().push((now, event));
                    }
                    let excess = list.len().saturating_sub(8);
                    list.drain(..excess);
                }
            }
            *site.frame.write() += 1;
        }
    }
```

Notice `engine.tick(timestamp)`. It is the engine's update, skipped when the engine is busy (a call from inside one of its own callbacks) or closed, so the loop never has to know which. Never call it beside `run_frame_loop()`: two loops update the engine twice a frame. A game host made with `GameHostOptions::default()` ticks its engine for you.

### Short sounds, loaded once

Pages start short sounds by name, so each file is fetched and decoded once and registered with its playback options. From SoundAndPicture's [`frontend/src/sounds.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/sounds.rs):

```rust
/// Fetches the short sounds from the backend (the generated `effect_bytes`) and registers each with the engine under
/// its name. Ok with how many were loaded; Err with what failed.
pub async fn load_effects(engine: &AudioEngine) -> Result<usize, String> {
    let sounds: [(&str, &str, SoundOptions); 4] = [
        (HIT, "hit.flac", SoundOptions::in_group(EFFECTS_GROUP)),
        (CHIME, "chime.flac", SoundOptions { volume: 0.6, ..SoundOptions::in_group(EFFECTS_GROUP) }),
        (TICK, "tick.flac", SoundOptions::in_group(EFFECTS_GROUP)),
        (HUM, "hum.flac", SoundOptions { looping: SoundLoop::Whole, spatial: Some(SpatialOptions::default()), ..SoundOptions::in_group(EFFECTS_GROUP) }),
    ];
    let mut loaded = 0;
    for (name, file, options) in sounds {
        if engine.sound_info(name).is_some() {
            loaded += 1;
            continue;
        }
        let bytes = effects::effect_bytes(file).await.map_err(|e| format!("{file}: {}", e.message()))?;
        engine.load_sound(name, &bytes, options).await.map_err(|e| format!("{file}: {e}"))?;
        loaded += 1;
    }
    Ok(loaded)
}
```

Notice the file formats. Use FLAC for effects (exact length, decoded by every current browser) and Ogg/Vorbis for long tracks; MP3 effects can start late and loop with a gap. A positioned sound should be a **mono** file, because the panner places one point. The bytes come from the backend through the generated `effect_bytes` function of a `[WireFile]` action - the engine never fetches anything itself.

## Sound and picture in step on the shared timeline

The WebGpu and Audio families meet in one place: the shared timeline in the platform's crate, `codebrix_webplatform::timeline`. The audio engine registers itself there as the clock provider and the sound provider, and every `CanvasClock` looks the providers up each frame. The application makes one choice: which clock **controls** the timeline. The recipes are in [BLUEPRINTS-SoundAndPictureInStep.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SoundAndPictureInStep.md), all drawn from the SoundAndPicture sample.

```mermaid
flowchart LR
  Engine[AudioEngine] -->|registers| Timeline[Shared timeline]
  Controller[Controlling CanvasClock] -->|pause, seek, speed| Timeline
  Timeline --> Follower[Every other CanvasClock]
  Timeline --> Music[Music stream on the timeline]
  Follower --> Layers[Canvas layers]
  Follower -->|named points| Cues[Sound cues]
```

### One controlling clock and a transport

In `Site::new` above, the page's one canvas clock was made the controller with `clock.set_controls_timeline(true)`. Its pause, resume, seek and speed are then forwarded to the engine's timeline, and every other clock the application makes follows. A transport is ordinary buttons on that clock. From SoundAndPicture's `layout.rs`:

```rust
                div { class: "mx-auto flex max-w-5xl flex-wrap items-center gap-2 px-4 pb-2",
                    button { id: "transport-toggle", class: BUTTON, onclick: move |_| { c1.toggle(); }, if paused { "Resume" } else { "Pause" } }
                    button { id: "transport-back", class: BUTTON_QUIET, onclick: move |_| c2.seek((c2.elapsed() - 10.0).max(0.0)), "-10 s" }
                    button { id: "transport-forward", class: BUTTON_QUIET, onclick: move |_| c3.seek(c3.elapsed() + 10.0), "+10 s" }
                    button { id: "transport-start", class: BUTTON_QUIET, onclick: move |_| c4.seek(0.0), "To 0:00" }
```

Notice the clones `c1` to `c4`: each `move` closure owns its own handle to the clock. The controlling clock's speed is the timeline's rate and is not applied a second time; the music's pitch follows the speed. One engine per page and one controlling clock: the newest clock made the controller wins, and the previous one follows from its next frame without a jump.

### Music placed on the timeline

A long track that should play in step with the pictures is opened as a stream placed at timeline time zero, so its track time **is** the timeline's time - before the first click, after the audio starts, and through every seek. From `sounds.rs`:

```rust
/// Opens the music track as a stream named `name` at `volume`, placed on the timeline (its track time is the
/// timeline's time) and following the timeline's seeks, and starts its request loop.
pub fn open_on_timeline(engine: &AudioEngine, name: &str, volume: f32) -> Result<OggStream, String> {
    let options = StreamOptions { start: TrackStart::At(0.0), volume, ..StreamOptions::in_group(MUSIC) };
    let stream = engine.open_stream(name, StreamFile::Seekable { size: None }, options).map_err(|e| e.to_string())?;
    spawn_local(serve(stream.clone(), "music.ogg".to_string()));
    Ok(stream)
}
```

Notice `spawn_local(serve(..))`. A stream only plays what the application hands it: its request loop answers every byte-range request from the backend with the generated `<name>_range` and `<name>_stream_from` functions, which exist only for an action declared `[WireFile(CanSeek = true)]`. The backend side is one action, from the Audio README:

```csharp
[HttpGet("{file}")]
[WireFile(CanSeek = true)]
public IActionResult Track(string file) =>
    PhysicalFile(PathOf(file), "audio/ogg", null, new EntityTagHeaderValue(ETagOf(file)));
```

Notice the content type and the entity tag: a track served as a byte array built per request, without an ETag, or as `application/octet-stream`, is the wrong shape. Keep the request loop running until `next_requests()` gives `None` - a stream that played to its end keeps waiting, because a seek back asks for more - and `close()` it when it is not wanted. The full loop is in the recipe "Answer an audio stream's byte requests with the generated ranged functions".

### Sounds at named points of a clock

Events in the picture - a ball hitting the floor, a shape appearing - must be heard exactly when they are seen. A clock defines a named point for each event and cues a sound at it; the clock asks the registered sound provider to start the sound at the point's exact timeline time, a little ahead. From SoundAndPicture's [`frontend/src/pages/hits.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/pages/hits.rs):

```rust
/// Defines the page's points on `clock`, each with its sound cue.
pub fn add_hit_points(clock: &CanvasClock) {
    for n in 1..=BOUNCES {
        let point = bounce_point(n);
        clock.define_point(&point, n as f64);
        clock.play_sound_at_point(&point, HIT);
    }
    for k in 0..SHAPES {
        let point = shape_point(k);
        clock.define_point(&point, 2.0 * k as f64 + 0.5);
        clock.play_sound_at_point(&point, CHIME);
    }
}
```

Notice the seek behavior. A seek back plays the events again as the picture runs over them; a seek forward plays none of the points it jumps over; and sounds already playing are never stopped by a seek. Each sound starts once per reaching of its point, however many canvases share the clock. With no sound provider registered the cues do nothing, and nothing breaks. A layer that wants to react in the same frame reads `frame.point_crossed(name)`, which is true in the one frame whose step reaches the point, in every layer alike.

### A visualizer from the sound's analysis

A layer can draw the music - spectrum bars, a waveform, a pulse on every beat - without knowing anything about the audio crate. It asks the frame for the registered provider's analysis at this frame's timeline time. From SoundAndPicture's [`frontend/src/pages/visualizer.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/pages/visualizer.rs):

```rust
impl Scene for VisualizerScene {
    fn read(&mut self, frame: &CanvasFrame<'_>) {
        self.time = frame.info.time;
        self.analysis = frame.audio_analysis(&self.request);
        let mut stats = self.stats.borrow_mut();
        match self.analysis.as_ref() {
            Some(a) => {
                stats.with_analysis += 1;
                stats.loudness = a.loudness;
                stats.times = (frame.timeline.map_or(f64::NAN, |t| t.time), a.time);
                if a.beat {
                    stats.beats += 1;
                    self.last_beat = Some(self.time);
                }
            }
            None => stats.without_analysis += 1,
        }
        // A seek back puts the last beat in the future: forget it.
        if self.last_beat.is_some_and(|b| b > self.time) {
            self.last_beat = None;
        }
    }
```

Notice that the analysis is asked for in the `read` step, before the batch is opened, and that it is `None` when no provider is registered or there is nothing for that time - the layer draws flat bars then. Build the `AnalysisRequest` with `..AnalysisRequest::default()` so a later field does not break the code.

### Positional sound from the scene's camera

A sound that should come from an object in a 3D scene, heard from where the camera is, is the one place where the application must know both libraries. The SoundAndPicture page keeps the scene's state in an `Rc<RefCell<World>>` shared by the layer and by a component that knows the engine; every frame that component hands the camera to the engine as the listener (`set_listener(Listener::looking_at(..))`) and the moving source's position to the playing sound (`set_sound_position`). The audio crate's axes are meters, right-handed, +X right, +Y up and -Z forward, so a 3D camera's position, forward and up fit unchanged. The recipe "Hand the scene's camera and a moving source to the audio engine every frame" has the whole component, including `use_drop` stopping the sound with a short fade when the view goes.

### Pictures with no audio engine

The graphics code must work in an application with no sound library at all. With nothing registered, the canvas clock runs on frame time exactly as in an application without sound, `frame.timeline` is `None`, `frame.audio_analysis(..)` is `None`, and sound cues do nothing. SoundAndPicture proves it with a page that starts the application with no engine; the application decides at start-up, from the address, whether the page gets one (the recipe is in [BLUEPRINTS-AppStructureAndStartup.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-AppStructureAndStartup.md)).

## Charts and live data

The Plotter add-in draws charts through WebGPU, with interaction built in: hover to see values, drag to pan, the wheel to zoom over the plot only, Shift and drag to zoom to a box, double-click to reset, touch to pan and pinch. It is frontend-only: the backend sends its data in its own types, and the frontend puts that data into a plot model. Its build program call is `PlotterCrates.Register()`, and the frontend names `codebrix-plotter` and `codebrix-webgpu-animation`, whose font registry the plots' text is drawn with.

A plot in a few lines, from the [Plotter repository's README](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter):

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

Notice three things. The model is built in `use_hook`, so a render does not replace it and reset the view. The `class` gives the plot a height: `PlotCanvas` fills the element its class sizes, and a parent of no height shows nothing. And the fonts are passed in: the plot draws text only in fonts the application registered from bytes, never a system font.

### The backend's data, then a live stream

PlotterDemo's station page shows the pattern for data the backend owns: fetch the history once over REST when the page opens, then follow live readings over a SignalR stream into a rolling window. Each reading goes in through one function. From [`frontend/src/pages/station.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/frontend/src/pages/station.rs):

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
```

Notice the window arithmetic: a `DateTimeAxis` plots day numbers, not Unix seconds, so the window's seconds are divided by the seconds in a day. The Start button opens the stream and spawns a task that appends every item:

```rust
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
```

Notice `invalidate_plot(true)` after the change. A plot model has no change notification: after every change call `invalidate_plot` - `true` for data, `false` for the look - and the plot redraws itself. Stop takes the task handle and calls `cancel()`; dropping the stream with the task tells the backend to stop. Pausing a canvas clock would not stop the stream; Stop does. [06 - Live updates with SignalR](06-live-updates-with-signalr.md) covers hub streams on both sides.

For high rates - many samples a frame - PlotterDemo's live page appends at the frame's time from a canvas layer, with an in-place rolling window, explicit axis limits and a decimator; the recipes are in [BLUEPRINTS-Plotter-LiveData.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-LiveData.md), and the backend half is in [BLUEPRINTS-Plotter-BackendDataEndToEnd.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-BackendDataEndToEnd.md). Axes, series, legends, export and plots of your own are on the [Plotter](add-ins/Plotter.md) page. A chart that is a handful of bars on an ordinary page does not need the GPU at all: the recipes "Draw a column chart in inline SVG without inline styles" and "Draw charts with Tailwind classes instead of inline styles" in [BLUEPRINTS-ComponentsAndForms.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ComponentsAndForms.md) draw one with no add-in.

## Small GPU pieces inside content pages

A page that is mostly text can gain a canvas without becoming a GPU application. The rules for a decoration are strict: it must never slow the page's text, never run where motion is unwelcome, and never download GPU code a browser cannot use. The recipes are in [BLUEPRINTS-GpuInContentPages.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-GpuInContentPages.md); the decorations are patterns.

### A 3D centerpiece after the text, only while in view

A home page opens with a drawn picture and, where the browser can, a turning 3D model in front of it. The pattern keeps three signals: `rendered` (true only after the first render reached the screen), `in_view` (a sentinel's `onvisible`) and `shown` (set by the GPU layer after its first drawn frame). The canvas is asked for only when all three conditions allow it:

```rust
#[component]
pub fn Home() -> Element {
    let Ok(page) = use_page(String::new())? else {
        return rsx! { Missing {} };
    };
    let mut rendered = use_signal(|| false);
    use_effect(move || rendered.set(true));
    let mut in_view = use_signal(|| true);
    let shown = use_signal(|| false);
    let still = use_hook(reduced_motion);
    rsx! {
        section { class: "relative isolate overflow-hidden",
            div { class: "relative h-[min(40rem,80svh)]",
                div { class: if shown() { "absolute inset-0 opacity-0 transition-opacity duration-1000" } else { "absolute inset-0 transition-opacity duration-1000" },
                    StillPicture { class: "absolute inset-0 size-full", label: page.title.clone() }
                }
                div { class: "pointer-events-none absolute inset-x-0 bottom-0 h-3/4",
                    if rendered() && in_view() && !still {
                        GpuPiece { view: GpuView::Centrepiece { shown } }
                    }
                }
                span {
                    class: "pointer-events-none absolute bottom-12 left-1/2 size-px",
                    "aria-hidden": "true",
                    onvisible: move |event: VisibleEvent| {
                        let visible = event.is_intersecting().unwrap_or(true);
                        if *in_view.peek() != visible {
                            in_view.set(visible);
                        }
                    },
                }
                h1 { id: "page-title", class: "relative text-5xl", "{page.title}" }
            }
        }
    }
}
```

Notice the graceful failure built into the shape. The drawn picture is the page's own and stays until `shown` is true, so a GPU piece that never arrives - no WebGPU, or a download that fails - leaves the picture in place. Under reduced motion nothing is asked for. The heading is drawn after the canvas in the markup, so it stays on top.

Removing the canvas when it scrolls out of view ends its frame loop. To make coming back cheap, the pattern keeps one engine struct - the `GpuContext`, the `CanvasLayers`, the `CanvasClock` - in a `thread_local!` for the page's life and hands the same kept handles to each new canvas. That is the opposite of the scene pages above, and the right choice for one small model; for whole scenes a visitor moves between, keep only the bytes.

### Animated drawings and ornaments

Two more decorations complete the set, both patterns in the same blueprint file:

- **An animated drawing that hands back to a still one.** The still picture (inline SVG) is always rendered; over it, a transparent `WebGpuCanvas` with one `AnimationLayer` draws the same picture building itself, from one shared geometry and timing module of pure functions, and when the drawing passes its finished second it sets a signal and the canvas goes. The two must be drawn from the same geometry in the same frame, or the hand-back jumps.
- **Ornaments on one page-wide canvas that exists only while something plays.** Page elements cue short ornaments through a page-wide registry of signals; one transparent canvas fixed over the window, in an `inert`, `aria-hidden`, `pointer-events-none` wrapper, plays them and removes itself when nothing has played for two frames. Every ornament must end faded out within a fixed length, or the canvas never goes.

For a canvas that is pure decoration, `WebGpuCanvas` also offers `interactive: false` (no focus, no input listeners, `pointer-events: none`), and `transparent: true` lets the page show through where nothing is drawn.

## Keeping heavy engines out of the first download

The WebGPU crates, a 3D engine, an animation engine or a game are the largest code in an application. A visitor reading the home page should not download them, and a browser that cannot use them should never fetch them at all. Two techniques together do it, both covered in full in [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md):

1. **Put every WebGPU crate behind one lazy loader.** As in the scene loader above, the loader's function is the only place that names the engine, so all of it lands in one piece that only the pages that show it download.
2. **Ask whether the browser has WebGPU before downloading the piece.** The platform's `codebrix_webplatform::browser::has_webgpu_adapter()` answers through reflection, so the question itself pulls in no WebGPU bindings.

The pattern from [BLUEPRINTS-LazyLoadingStatesAndPreloading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md) combines them in one component that every decoration uses:

```rust
use std::cell::Cell;

thread_local! {
    static HAS_WEBGPU: Cell<Option<bool>> = const { Cell::new(None) };
}

/// Asked once per page life.
pub async fn has_webgpu() -> bool {
    if let Some(known) = HAS_WEBGPU.with(Cell::get) {
        return known;
    }
    let answer = codebrix_webplatform::browser::has_webgpu_adapter().await;
    HAS_WEBGPU.with(|known| known.set(Some(answer)));
    answer
}

static GPU: wasm_split::LazyLoader<GpuView, Element> =
    wasm_split::lazy_loader!(extern "site_gpu" fn gpu_view(view: GpuView) -> Element);

/// `view`, once the piece has arrived; nothing until then, and nothing at all
/// (the piece is never downloaded) where the browser has no WebGPU.
#[component]
pub fn GpuPiece(view: GpuView) -> Element {
    let arrived = use_resource(|| async { has_webgpu().await && GPU.load().await });
    match arrived() {
        Some(true) => GPU.call(view).unwrap_or_else(|_| rsx! {}),
        _ => rsx! {},
    }
}
```

Notice that the answer is kept for the page's life, so the browser is asked once. An adapter is not a device: even with an adapter the device request can fail, so inside the piece the engine still uses `WebGpuBoundary` (or `GpuContext::request`) and reports "no GPU" back through a signal, letting the page switch to its stills. Render the frame's final shape while the answer is unknown, so nothing moves when it arrives. And keep the catalog of a film or scene application as still pictures, so its first page downloads no GPU code at all.

> [!TIP]
> Bundle splitting is never visible under `serve`: the split points are ordinary code that is already loaded. Build with the build program's `build` command to see the pieces, their sizes and their loading states.

## Checklist

- [ ] Every add-in package is referenced from the build program, and its `Register()` call runs before `MaterializeAsync`
- [ ] Every add-in package pins the same platform version as the FrontendBuilder
- [ ] The frontend names each crate it uses at the version its bundle carries, and reaches `wgpu` and `glam` through `codebrix_webgpu`
- [ ] Each add-in's crate notices are served beside the platform's
- [ ] Every component that calls `use_gpu()` sits inside a `WebGpuBoundary`, and every page has a chosen path for a browser without WebGPU
- [ ] Layers and clocks are made in `use_hook`; a canvas that must follow the page's transport is handed the page's clock
- [ ] Layers load what the host cleared and never clear; they draw in CSS pixels and read time from `frame.info.time`
- [ ] Layers check for a lost device and drain `take_errors()` every frame
- [ ] A 3D application keeps its drawing core free of browser code, and its GPU objects end with the scene component while the bytes stay
- [ ] The skybox is drawn between `end_opaque` and `end_blended`
- [ ] A long animation is a type whose sessions are built once and drawn at any time; its timing lives in a natively tested choreography module
- [ ] Reduced motion opens players on their poster frame and leaves decorations out
- [ ] A game's host is made once with `use_hook`, and its canvas has a CSS size
- [ ] There is one audio engine per page, driven from one frame loop, and the page says when audio has not started yet
- [ ] Effects are FLAC, long tracks are Ogg/Vorbis from a `[WireFile(CanSeek = true)]` action with an ETag, and positioned sounds are mono
- [ ] Exactly one clock controls the shared timeline
- [ ] Plot models are built in `use_hook` and invalidated after every change; plots have a height and registered fonts
- [ ] Every WebGPU crate sits behind one lazy loader, and the page asks whether the browser has WebGPU before downloading it

---

**Where to go next**

- [16 - Troubleshooting](16-troubleshooting.md) - the next chapter: the failures with a known cause, by symptom
- [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) - lazy loading and the pieces the engines live in
- [WebGpu](add-ins/WebGpu.md) - the canvas host, layers, shaders, text and sprites in depth
- [CodeBrix.WebPlatform on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - the SoundAndPicture sample and the blueprint files
