<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › Animation</sub>

# Animation

**The Animation add-in brings real-time 2D animation to a CodeBrix.WebPlatform frontend: the Rust crate `codebrix-webgpu-animation`, drawn through WebGPU as a layer of the WebGpu add-in's canvas host.** You build drawing sessions of layers - shapes, paths, text, pictures, SVG documents, Lottie animations, painterly brushstrokes and water - bind their properties to tracks, and set each session's time from the frame's time, so pausing, seeking and replaying the canvas clock show exactly what playing shows. This page is a working guide to every capability, each with its essential code and a pointer to the blueprint recipe that holds the rest.

| | |
| --- | --- |
| **Package** | [`CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever), referenced by the build program |
| **Adds** | The frontend crate `codebrix-webgpu-animation` as a crate bundle (with `kurbo` for curves and `peniko` for brushes re-exported); `AnimationCrates` and `AnimationRustCrate` for the build program; `PicturePixelsWriter` for a backend that sends decoded pictures |
| **Requires** | .NET 10 or later; the [WebGpu](WebGpu.md) add-in, which arrives as a dependency and whose crates `AnimationCrates.Register()` registers first; the CodeBrix.WebPlatform packages of the platform version the package pins; a browser with WebGPU |
| **Takes from the application** | Fonts, pictures, caption text, SVG documents and Lottie JSON, as bytes - the crate reads no files, fetches nothing and never uses a system font |
| **Sample** | The "animation" frontend of [GraphicsDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo/frontends/animation) |

The Animation and [Graphics3D](Graphics3D.md) add-ins both build on the WebGpu add-in and never depend on each other. An application may use either or both; only the application puts their renderers together, on one canvas with one clock, and the animation layer draws over whatever the layers below it drew without clearing the canvas.

## Add it to your application

### Reference the package from the build program

The crates are needed where the frontend is materialized, so the package goes into the build program - the program that references `CodeBrix.WebPlatform.FrontendBuilder` - and not into the backend or the frontend.

```bash
dotnet add package CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever
```

The package copies its `webgpu-animation-crates/` folder - the crate archive and its notices - into the build program's output folder, and brings the WebGpu package with it as a dependency. Its assembly and primary namespace is `CodeBrix.WebPlatform.WebGpu.Animation`; there is no package named plain `CodeBrix.WebPlatform.WebGpu.Animation`. The build program's usings, from the package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/AGENT-README.txt):

```csharp
using CodeBrix.WebPlatform.WebGpu;            // WebGpuCrates
using CodeBrix.WebPlatform.WebGpu.Animation;  // AnimationCrates,
                                              // AnimationRustCrate
```

### Register the crate bundle before materializing

Nothing registers itself: a package that is only referenced adds no crate. The GraphicsDemo build program registers both drawing add-ins at the top of [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/build/GraphicsDemo.BuildFrontend/Program.cs), before anything is materialized:

```csharp
        // The crate bundles: registered BEFORE anything is materialized, or a frontend's
        // dependency on them is "no matching package". The Graphics and Animation packages each
        // register the WebGpu package's bundle first (wgpu, glam, codebrix-webgpu; once), then
        // their own (codebrix-webgpu-graphics; codebrix-webgpu-animation with kurbo and peniko).
        GraphicsCrates.Register();
        AnimationCrates.Register();
```

Notice that `AnimationCrates.Register()` on its own is enough for an application that draws no 3D: it registers the WebGpu bundle `webgpu` first and then its own bundle, `webgpu-animation`. Calling it twice changes nothing, and calling `GraphicsCrates.Register()` as well registers the WebGpu bundle only once. In the default crate mode the crates are unpacked into the frontend's vendor folder beside the platform's, and the frontend builds offline.

### Name the crate in the frontend's Cargo.toml

The frontend names `codebrix-webgpu` and `codebrix-webgpu-animation` with no path and no git source; the build program has put them in the vendor folder. This block is adapted from the sample's [animation frontend Cargo.toml](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ApplicationAndBuild.md#name-the-webgpu-and-animation-crates-in-an-animation-frontends-cargotoml):

```toml
[dependencies]
# The platform's shared crate (the one set-up call, REST transport, SignalR client), written
# into `platform/` by the build program; the generated client code (src/generated) uses it.
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "...", default-features = false, features = ["minimal", "web", "document", "mounted", "asset"] }
serde = { version = "...", features = ["derive"] }
serde_json = "..."
# The WebGPU context, the canvas host with its layers and clock, and the maths, from the
# CodeBrix.WebPlatform.WebGpu package's crate bundle. It re-exports wgpu and glam.
codebrix-webgpu = "..."
# The animation library - the drawing session, shapes, text, gradient fills, fades, pictures, sprites,
# masks, effects, easing, colour ramps, timelines and the 2D renderer - from the CodeBrix.WebPlatform.WebGpu.Animation package's
# crate bundle.
codebrix-webgpu-animation = "..."
```

The `"..."` stands for the version the package carries; the `codebrix-webgpu-animation` folder in the package's archive names it. The crate re-exports `kurbo` (curves, shapes, transforms) and `peniko` (brushes, gradients, images, blend modes, fill rules) exactly as it was built with them: write `codebrix_webgpu_animation::kurbo` and `codebrix_webgpu_animation::peniko`, and never name those crates, or any other crate the package carries, in the frontend's own `Cargo.toml`.

### Serve the notices with the site

The crates are compiled into the application's WebAssembly, so their notices belong with the site, and the platform's notices do not cover them. GraphicsDemo writes one notices file after every build, in [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/build/GraphicsDemo.BuildFrontend/Program.cs):

```csharp
        // After EVERY build (a full build removes the files it did not write itself; a one-application
        // build leaves them): the platform's crates, the wgpu crates, the graphics crate and the
        // animation crates are compiled into the applications' WebAssembly - one notices file for the
        // whole site.
        frontend.WriteBuiltFile(backendDirectory, "THIRD-PARTY-NOTICES.txt",
            PlatformCrates.ReadNotices() + "\n\n\n" + WebGpuCrates.ReadNotices() + "\n\n\n" + GraphicsCrates.ReadNotices() + "\n\n\n" + AnimationCrates.ReadNotices(),
            configuration, cancellationToken);
```

The file is build output: it goes into the backend's `frontend-built/` folder through `WriteBuiltFile`, never into `wwwroot/`. [14 - Building, shrinking and deploying](../14-building-shrinking-and-deploying.md) covers the notices file of a built site.

### Register fonts before anything draws text

Text is drawn in fonts held by a `FontRegistry`, registered from the bytes of a TrueType or OpenType file. There is no system font and no fallback font: until a font is registered, making text fails with the error "No font is registered: ...". Which fonts the application draws with, and where their bytes come from, is the application's own choice - an application may supply and use its own fonts. GraphicsDemo fetches its fonts from its backend through the generated `font_file_bytes` call, in the animation frontend's [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/main.rs):

```rust
const FONT_FILES: [(&str, &str); 2] = [("roboto-regular.ttf", "Roboto"), ("opensans-regular.ttf", "Open Sans")];

/// Fetches the demo's fonts from the backend once (the generated `font_file_bytes` call),
/// registers them in FONT_FILES' order - and its decoded picture, then shows the demo.
async fn load_fonts() -> Result<FontRegistry, String> {
    let registry = FontRegistry::new();
    for (file, family) in FONT_FILES {
        let bytes = fonts::font_file_bytes(file).await.map_err(|e| format!("The font {family} ({file}) could not be read from the backend: {}", e.message()))?;
        set_svg_font(bytes.clone());
        registry.register_font(bytes, None)?;
    }
    // The VARIABLE Roboto (axes wght, wdth), registered once per weight the "text" scene shows,
    // each instance under its own family name (one instance per registration).
    let variable = fonts::font_file_bytes("roboto.ttf").await.map_err(|e| format!("The variable font Roboto (roboto.ttf) could not be read from the backend: {}", e.message()))?;
    for (weight, family) in demo::text::VARIABLE_WEIGHTS {
        registry.register_font_with_variations(variable.clone(), Some(family), &[FontVariation::weight(weight)])?;
    }
```

Notice three things. The first font registered is the registry's default family. A `FontRegistry` is a shared handle - `clone()` is the same registry - so every session given a clone through `DrawingSessionOptions::fonts` sees fonts registered later. And SVG documents do not use the registry: their text uses the font bytes given in the SVG options, which is why `set_svg_font` keeps a copy. A font packed into the frontend works too: `fonts.register_font(include_bytes!("../assets/MyFont.ttf").to_vec(), Some("Body"))?`. The recipe is [Register fonts from backend bytes in one FontRegistry](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#register-fonts-from-backend-bytes-in-one-fontregistry).

### The smallest animation

The repository's README.md draws one circle whose layer color eases through a color ramp. The session is made once; the `AnimationLayer` closure sets its time from the frame and records it into the frame's scene:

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

The layers then go into a `WebGpuCanvas { context, layers, clock, class: "..." }`, inside a `WebGpuBoundary` so that a browser without WebGPU leaves the animation out; [WebGpu](WebGpu.md) covers the canvas host, the boundary and the clock. `AnimationLayer` has three constructors:

| Constructor | What it draws |
| --- | --- |
| `AnimationLayer::new(closure)` | Whatever the closure records each frame into a `VectorScene` emptied for it |
| `AnimationLayer::for_session(session)` | A shared session, as it is |
| `AnimationLayer::to_picture(target, closure)` | Into a `PictureTarget` that other layers read, instead of onto the canvas (see [Live color pickup and picture targets](#live-color-pickup-and-picture-targets)) |

Without a canvas, `rendering::OffscreenRenderer` draws a scene into a texture of the application's own.

> [!IMPORTANT]
> Write every options struct literal with `..Default::default()` - `SessionRenderOptions { include_background: true, ..Default::default() }`. Public structs of the crate gain fields as it grows, and only literals written this way keep compiling. `SessionRenderOptions` is also not `Copy`: clone it to use it twice.

## Using it

The capabilities, grouped the way the blueprint files group them. Every group links to the blueprint file that holds its full recipes; each recipe names the sample file it came from.

| Group | What it covers | Blueprint file |
| --- | --- | --- |
| [Sessions, layers and time](#sessions-layers-and-time) | Calibrated sessions, layers, easing, keyframe tracks and bindings, transforms, groups, time windows, timelines, playback on the canvas clock, keys, named points, the debug overlay | [Animation-SessionsLayersAndTime](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md) |
| [Shapes, paths and fills](#shapes-paths-and-fills) | Shapes, ramps and gradients, paths drawn on, trims and dashes, fixed-width and sketched strokes, boolean operations, queries, morphs, effects, GPU frame operations and transitions, noise, particles | [Animation-FillsPathsAndEffects](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md) |
| [Text and captions](#text-and-captions) | Lines, variable fonts, missing characters, paragraphs, outlines, reveals, staggers, captions | [Animation-TextAndCaptions](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md) |
| [Cameras, masks, visibility and safe areas](#cameras-masks-visibility-and-safe-areas) | A camera with parallax, clips, masks and mattes, layer visibility, safe-area guides | [Animation-CamerasMasksAndSafeAreas](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md) |
| [Pictures and sprite sheets](#pictures-and-sprite-sheets) | Pictures from the backend, PNG and JPEG files, pixels made in code, sprite sheets played by time | [Animation-PicturesAndSprites](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md) |
| [Motion along paths and formations](#motion-along-paths-and-formations) | Travel along a path, rolling, trains, combined bindings, formations | [Animation-FormationsAndCombinedMotion](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md) |
| [Brush strokes, stroke sets and painting](#brush-strokes-stroke-sets-and-painting) | Single brushstrokes, ownership maps, stroke sets in one GPU draw, planning a painting, color rules, live pickup, anchors, boil, transitions, surface finish, checkpoints | [Animation-BrushStrokesAndOwnershipMaps](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md), [Animation-PaintingWithStrokeSets](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md) |
| [Water, ripples and reflections](#water-ripples-and-reflections) | Ripple fields, refraction, clicks that drop stones, reflections, simulated water | [Animation-WaterRipplesAndReflections](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md) |
| [Vector scenes and coverage text](#vector-scenes-and-coverage-text) | Drawing on the `VectorScene` directly, mix and compose groups, crisp small text | [Animation-VectorSceneAndCoverageText](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md) |
| [SVG and Lottie](#svg-and-lottie) | SVG documents with parts and their own animations, Lottie playback, markers and image layers | [Animation-SvgAndLottie](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md) |
| [Wipes, blends and looks](#wipes-blends-and-looks) | An animation floating on the page, line and flat looks, session blend modes, wipes | [Animation-WipesBlendsAndLooks](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md) |
| [Render statistics and performance](#render-statistics-and-performance) | `RenderStats`, GPU timing, what each feature costs | [Animation-VectorSceneAndCoverageText](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md), [Animation-SessionsLayersAndTime](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md) |

Unless a section says otherwise, the code below is from the sample's animation frontend, under [samples/GraphicsDemo/frontends/animation/src/demo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo/frontends/animation/src/demo). The sample's scenes use a small kit of its own - `fill_rect`, `outline_rect`, `disc`, `ring`, `line`, `polygon`, `floats`, `points`, `label` and the constant `L` for linear easing - shown in [Shapes and the scene kit](#shapes-and-the-scene-kit).

## Sessions, layers and time

### The rule: nothing drawn reads a clock

Time comes from the frame. The canvas host's one clock (`CanvasClock`) hands every layer the same `frame.info.time` and `frame.info.delta`, pauses, seeks and carries named points in time. You set a session's time from it, or seek a `PlaybackController` to it; pausing the host's clock stops everything. Everything the crate draws is a function of the time and the values passed in - seeds included - so a seek shows exactly what playing to that time shows, and frames can be drawn in any order. The one clock reading inside the crate is a measurement, the CPU milliseconds in `RenderStats`, which nothing drawn ever reads.

### Drawing sessions, calibrated units and layers

A `DrawingSession` is drawn in calibrated units: you give it a `calibration_size` and draw in that coordinate space, and the renderer maps it onto the canvas's real pixel size, keeping the aspect. The sample writes every scene for one 1280 by 720 frame, whatever the canvas size. Its session helpers, adapted from [demo/mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#give-each-scene-a-header-with-a-shared-frame-session):

```rust
pub fn create_session(width: u32, height: u32, background: Color, fonts: &FontRegistry) -> DrawingSession {
    DrawingSession::new(DrawingSessionOptions { calibration_size: (width, height), layer_opacity: 255, background_fill_color: background, fonts: Some(fonts.clone()), ..DrawingSessionOptions::default() })
}

pub fn create_frame_session(fonts: &FontRegistry, title: &str, description: &str) -> DrawingSession {
    let mut session = create_session(FRAME_WIDTH, FRAME_HEIGHT, BACKDROP, fonts);
    add_header(&mut session, title, description, false);
    session
}

pub fn add_header(session: &mut DrawingSession, title: &str, description: &str, opaque_band: bool) {
    let fonts = session.fonts().clone();
    let header = session.add_layer("Header", INK);
    if opaque_band {
        header.add_shape(RectangleShape::new(0.0, 0.0, FRAME_WIDTH as f32, CONTENT_TOP, RectangleShapeOptions { stroke_thickness: 1.0, color: Some(BACKDROP), is_filled: true, ..Default::default() }).unwrap());
    }
    header.add_shape(TextShape::new(title, 32.0, 46.0, 30.0, &fonts, TextShapeOptions { color: Some(INK), ..TextShapeOptions::default() }).unwrap());
    header.add_shape(TextShape::new(description, 33.0, 74.0, 15.0, &fonts, TextShapeOptions { color: Some(DIM), ..TextShapeOptions::default() }).unwrap());
    header.add_shape(LineShape::new(32.0, 86.0, FRAME_WIDTH as f32 - 32.0, 86.0, LineShapeOptions { stroke_thickness: 1.0, color: Some(Color::from_rgba(132, 138, 164, 90)) }).unwrap());
}
```

Notice how layers work. `session.add_layer(name, color)` returns `&mut DrawingLayer` and makes that layer the ACTIVE layer, which the session's `draw_*` calls add to; `session.set_active_layer(name)` chooses another. Layers draw in the order they were added. A shape with no color of its own (`None`) takes its layer's color. Take `session.fonts().clone()` first when you need the registry while a layer is borrowed, as `add_header` does.

### Still parts once, moving parts each frame

Most of a frame does not change. Build the still layers once in the scene's constructor, add an empty layer at the depth where the moving shapes belong, and each frame clear and refill only that layer - the renderer then keeps reusing the geometry of the still layers. From [easing.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/easing.rs):

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        let t = ((seconds % (RUN_SECONDS + PAUSE_SECONDS)) / RUN_SECONDS).min(1.0);
        let moving = self.session.get_layer_mut("Dots").unwrap();
        moving.clear();
        for (i, (_, curve)) in self.curves.iter().enumerate() {
            let (x, y) = panel_origin(i);
            let value = curve(t);
            moving.add_shape(CircleShape::new(graph_x(x, t), graph_y(y, value), 3.5, ShapeOptions { stroke_thickness: 1.0, color: Some(ACCENT), is_filled: true }).unwrap());
            let track_y = y + PANEL_HEIGHT - 9.0;
            moving.add_shape(LineShape::new(x + 8.0, track_y, x + PANEL_WIDTH - 8.0, track_y, LineShapeOptions { stroke_thickness: 1.0, color: Some(Color::from_rgba(132, 138, 164, 60)) }).unwrap());
            moving.add_shape(CircleShape::new(Easing::lerp_f32(x + 10.0, x + PANEL_WIDTH - 10.0, value), track_y, 4.0, ShapeOptions { stroke_thickness: 1.0, color: Some(INK), is_filled: true }).unwrap());
        }
        self.session.set_time(seconds);
        self.session.render_with_background(scene, width, height);
    }
```

Notice `render_with_background`. A session drawn as a layer leaves its background fill OUT by default, so that whatever is below shows - lower canvas layers, or the page itself behind a transparent canvas. Call `render_with_background`, or `render_with` with `include_background: true`, when a scene should paint its own backdrop. The recipe is [Build the still parts of a scene once and rebuild only the moving layer each frame](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#build-the-still-parts-of-a-scene-once-and-rebuild-only-the-moving-layer-each-frame).

### A second session in part of the frame

Part of the frame can be a picture of its own with its own calibration size - a "video" below a header, a panel with its own coordinates. A second session renders into a target rectangle of the canvas, in canvas pixels. From [captions.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/captions.rs):

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        self.header.set_time(seconds);
        self.header.render_with_background(scene, width, height);
        self.session.set_time(seconds);
        let target = crate::demo::kit::part(&self.header, 0.0, CONTENT_TOP, FRAME_WIDTH as f32, FRAME_HEIGHT as f32 - CONTENT_TOP, width, height);
        self.session.render_with(scene, width, height, &SessionRenderOptions { include_background: true, target: Some(target), ..Default::default() });
    }
```

The sample's `part` helper turns a box of the frame session's units into that canvas rectangle through `calibration_transform`, adapted from [kit.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#share-short-shape-and-track-constructors-across-scenes):

```rust
pub fn part(frame: &codebrix_webgpu_animation::DrawingSession, x: f32, y: f32, w: f32, h: f32, width: u32, height: u32) -> codebrix_webgpu_animation::RectangleF {
    let to_canvas = frame.calibration_transform(width, height);
    let a = to_canvas * codebrix_webgpu_animation::kurbo::Point::new(x as f64, y as f64);
    let b = to_canvas * codebrix_webgpu_animation::kurbo::Point::new((x + w) as f64, (y + h) as f64);
    codebrix_webgpu_animation::RectangleF::new(a.x as f32, a.y as f32, (b.x - a.x) as f32, (b.y - a.y) as f32)
}
```

The same session can be rendered more than once into one frame with different options - no copy and no read-back of pixels.

### Fades, with and without the background

`session.set_opacity` fades every layer as ONE group over the background fill, which is not faded: over an opaque background that is a fade to and from that color, and drawn without the background the fade becomes transparency. `layer.set_opacity` fades one layer as its own group, and an element's opacity multiplies its paint. From [fade.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/fade.rs), a composition faded in, held and faded out, with a two-step blink of its caption layer alone:

```rust
        let opacity = if seconds < 2.0 {
            Easing::cubic_out(seconds / 2.0)
        } else if seconds < 5.0 {
            1.0
        } else {
            Easing::cubic_in(1.0 - ((seconds - 5.0) / 2.0))
        };
        self.composition.set_opacity(opacity as f32);
        // A two-step blink of the caption layer alone.
        let blink = 1.0 - (0.75 * Easing::steps((seconds % 1.2) / 1.2, 2, StepPosition::End).unwrap_or(0.0) as f32);
        self.composition.get_layer_mut("Caption").unwrap().set_opacity(blink);
```

The composition is then drawn twice into the frame, once with its background and once without:

```rust
        self.composition.set_time(seconds);
        self.composition.render_with(scene, width, height, &SessionRenderOptions { include_background: true, target: Some(part(LEFT_X)), ..Default::default() });
        self.composition.render_with(scene, width, height, &SessionRenderOptions { include_background: false, target: Some(part(RIGHT_X)), ..Default::default() });
```

Groups composite in linear light, so a half-faded color over another looks a little lighter than plain sRGB arithmetic gives, and a gradient whose alpha falls linearly to 0 can end in a visible edge: ease the alpha towards 0 with more stops for a clean fade. A fade of the whole session with its background, and a blend mode for it, are render options - see [Wipes, blends and looks](#wipes-blends-and-looks). The recipe is [Fade a whole composition, or one layer, and draw it with or without its background](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#fade-a-whole-composition-or-one-layer-and-draw-it-with-or-without-its-background).

### Easing curves

Every curve the tracks and cues use can also be called by hand. `EasingKind::ALL` lists the named curves, `Easing::get_function` turns a kind into a plain `fn(f64) -> f64`, `Easing::steps` makes a staircase (it returns an `Option`, refusing a bad count), and the CSS keyword curves are constants on `CubicBezierEasing`. From [easing.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/easing.rs):

```rust
        let mut curves: Vec<(String, Curve)> = Vec::new();
        for kind in EasingKind::ALL {
            curves.push((kind.name().to_string(), Box::new(Easing::get_function(kind))));
        }
        curves.push(("Steps(4, End)".to_string(), Box::new(|t| Easing::steps(t, 4, StepPosition::End).unwrap())));
        curves.push(("Steps(4, Start)".to_string(), Box::new(|t| Easing::steps(t, 4, StepPosition::Start).unwrap())));
        curves.push(("Steps(3, Both)".to_string(), Box::new(|t| Easing::steps(t, 3, StepPosition::Both).unwrap())));
        curves.push(("CSS ease".to_string(), Box::new(|t| CubicBezierEasing::EASE.evaluate(t))));
        curves.push(("CSS ease-in".to_string(), Box::new(|t| CubicBezierEasing::EASE_IN.evaluate(t))));
        curves.push(("CSS ease-out".to_string(), Box::new(|t| CubicBezierEasing::EASE_OUT.evaluate(t))));
        curves.push(("CSS ease-in-out".to_string(), Box::new(|t| CubicBezierEasing::EASE_IN_OUT.evaluate(t))));
```

Some curves - `BackOut`, `ElasticOut` - pass 1 on the way, so clamp the result where a value above 1 would be wrong, such as an opacity. `Easing::lerp_f32(a, b, t)` maps a fraction onto a range. A curve of your own is `CubicBezierEasing::new(x1, y1, x2, y2)`, a `const fn`: in a constant, a curve outside its rule is a build error. From the AGENT-README:

```rust
const SNAP: CubicBezierEasing = CubicBezierEasing::new(0.2, 0.0, 0.0, 1.0).unwrap();
```

The recipe is [Evaluate named easing curves, step functions and CSS cubic-bezier curves](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#evaluate-named-easing-curves-step-functions-and-css-cubic-bezier-curves).

### Keyframe tracks and bindings

Motion you can describe as keys should not be hand-computed in a render loop. A keyframe track - `FloatTrack`, `PointTrack`, `ColorTrack` or `BoolTrack` - holds keys in time order, each with the easing of the segment ARRIVING at it, plus hold keys and a loop mode (`Hold`, `Loop`, `PingPong`). You bind a track to a property once; each frame is then only `session.set_time(t)`. Elements are reached by their `ElementId`: `session.draw_*` and `draw_shape` return it, as do `layer.add_element` and `group.add`. From [keyframes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/keyframes.rs), hold keys and tracks that loop or ping-pong:

```rust
        let mut hold = PointTrack::new();
        hold.add(0.0, PointF::new(LANE_LEFT, lane_y(5)), L).unwrap();
        for i in 1..=4 {
            hold.add_hold(i as f64 * 1.6, PointF::new(Easing::lerp_f32(LANE_LEFT, LANE_RIGHT, i as f64 / 4.0), lane_y(5))).unwrap();
        }
        lanes.push(("hold keys", hold));
        lanes.push(("loop", points(&[(0.0, LANE_LEFT, lane_y(6), L), (1.5, LANE_RIGHT, lane_y(6), EasingKind::QuadInOut)]).with_loop_mode(TrackLoopMode::Loop)));
        lanes.push(("ping-pong", points(&[(0.0, LANE_LEFT, lane_y(7), L), (1.5, LANE_RIGHT, lane_y(7), EasingKind::SineInOut)]).with_loop_mode(TrackLoopMode::PingPong)));
```

Each ball is drawn around (0, 0), added to get its id, and bound:

```rust
            let ball = session.get_layer_mut("Moving").unwrap().add_element(disc(0.0, 0.0, 11.0, Some(color)));
            session.animations_mut().bind(ball, AnimatedProperty::Position, track).unwrap();
```

A group whose anchor, rotation, scale and opacity are tracks, and a group whose children take their color from a color track:

```rust
        let mut badge = DrawingGroup::new(Some(Color::from_rgb(255, 210, 120)));
        badge.add(polygon(&star(1040.0, 300.0, 70.0, 32.0), None));
        badge.add(disc(1040.0, 300.0, 18.0, Some(BACKDROP)));
        let badge = session.get_layer_mut("Moving").unwrap().add_element(badge);
        let mut a = session.animations_mut();
        a.bind(badge, AnimatedProperty::Anchor, points(&[(0.0, 1040.0, 300.0, L)])).unwrap();
        a.bind(badge, AnimatedProperty::Rotation, floats(&[(0.0, 0.0, L), (4.0, 360.0, EasingKind::CubicInOut), (8.0, 0.0, EasingKind::CubicInOut)])).unwrap();
        a.bind(badge, AnimatedProperty::Scale, floats(&[(0.0, 0.4, L), (2.0, 1.2, EasingKind::ElasticOut), (6.0, 1.2, L), (8.0, 0.4, EasingKind::BackIn)])).unwrap();
        a.bind(badge, AnimatedProperty::Opacity, floats(&[(0.0, 0.0, L), (0.8, 1.0, L), (7.2, 1.0, L), (8.0, 0.0, L)])).unwrap();
        // A group whose children take the colour track's colour.
        let mut swatches = DrawingGroup::new(None);
        for i in 0..4 {
            swatches.add(fill_rect(960.0 + (i as f32 * 42.0), 520.0, 34.0, 80.0, None, 5.0));
        }
        let swatches = session.get_layer_mut("Moving").unwrap().add_element(swatches);
        let colors = ColorTrack::from_keys(&[(0.0, Color::from_rgb(255, 90, 120), L), (2.5, Color::from_rgb(255, 200, 80), EasingKind::SineInOut), (5.0, Color::from_rgb(90, 200, 255), EasingKind::SineInOut), (8.0, Color::from_rgb(255, 90, 120), EasingKind::SineInOut)]).unwrap();
        session.animations_mut().bind(swatches, AnimatedProperty::Color, colors).unwrap();
```

The frame is then two lines:

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        self.session.set_time(seconds);
        self.session.render_with_background(scene, width, height);
    }
```

What to know about bindings:

- Rotation and scale turn about the element's ANCHOR: bind `Anchor` to the shape's center with a one-key track, or it turns about (0, 0). Rotation is in degrees, clockwise.
- A color track bound to a group sets its content color: only children without a color of their own take it.
- A binding target is an `ElementId`, `BindingTarget::layer("Name")` or `BindingTarget::Camera`. A property the target does not have - `RevealFraction` on a circle, `FrameIndex` on a picture - is refused when the binding is made, with a message saying what the target takes.
- Bindings apply in the order bound; a later binding of the same property wins.
- A track can be a function of the time: `BoundTrack::float_fn`, `point_fn`, `color_fn` and `bool_fn`. `bind_callback(|t| ..)` runs code at each `set_time`.
- A clone of a shape keeps its id - it is the same element - and `session.find_element(id)` / `find_element_mut(id)` reach an element on any layer or inside a group.

The recipe is [Bind keyframe tracks to element properties and let set_time do the rest](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#bind-keyframe-tracks-to-element-properties-and-let-set_time-do-the-rest).

### Transforms, groups and bounds

A `DrawingTransform` scales and rotates about its anchor, then moves; it goes on an element (`set_transform`, `with_transform`) or a layer. A `DrawingGroup` holds children in the group's own coordinates, with one transform, one opacity and a content color. Element tracks bind with the id and layer tracks with `BindingTarget::layer`. After `set_time`, `get_transformed_bounds()` gives an element's box at this time. From [transforms.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/transforms.rs):

```rust
        frame.add_layer("Shapes", ACCENT);
        let bar = frame.draw_rectangle(200.0, 281.0, 110.0, 18.0, None, Some(Color::from_rgb(120, 170, 255)), true, 0.0).unwrap();
        let square = frame.draw_rectangle(170.0, 430.0, 80.0, 80.0, None, Some(Color::from_rgb(140, 230, 160)), true, 10.0).unwrap();
        let arrow = frame.draw_arrow(80.0, 660.0, 330.0, 620.0, Some(16.0), Some(Color::from_rgba(255, 120, 150, 255)), Some(60.0)).unwrap();
        let mut a = frame.animations_mut();
        a.bind(bar, AnimatedProperty::Anchor, points(&[(0.0, 200.0, 290.0, L)])).unwrap();
        a.bind(bar, AnimatedProperty::Rotation, floats(&[(0.0, 0.0, L), (4.0, 360.0, L)]).with_loop_mode(TrackLoopMode::Loop)).unwrap();
        a.bind(square, AnimatedProperty::Anchor, points(&[(0.0, 210.0, 470.0, L)])).unwrap();
        a.bind(square, AnimatedProperty::Scale, floats(&[(0.0, 0.5, L), (2.0, 1.4, EasingKind::SineInOut)]).with_loop_mode(TrackLoopMode::PingPong)).unwrap();
        a.bind(square, AnimatedProperty::Rotation, floats(&[(0.0, -20.0, L), (2.0, 20.0, EasingKind::SineInOut)]).with_loop_mode(TrackLoopMode::PingPong)).unwrap();
        a.bind(arrow, AnimatedProperty::Opacity, floats(&[(0.0, 1.0, L), (2.0, 0.25, EasingKind::SineInOut)]).with_loop_mode(TrackLoopMode::PingPong)).unwrap();
        frame.add_layer("Orbit", Color::from_rgb(255, 210, 120));
        frame.draw_circle(1050.0, 410.0, 26.0, None, None, true).unwrap();
        for i in 0..6 {
            let angle = i as f64 * std::f64::consts::PI / 3.0;
            frame.draw_circle(1050.0 + (130.0 * angle.cos() as f32), 410.0 + (130.0 * angle.sin() as f32), 14.0, None, Some(Color::from_rgb(120 + (i * 20) as u8, 170, 255)), true).unwrap();
        }
        frame.draw_text("layer", 1050.0, 560.0, 18.0, TextShapeOptions { color: Some(INK), align: TextAlign::Center, ..TextShapeOptions::default() }).unwrap();
        let mut a = frame.animations_mut();
        a.bind(BindingTarget::layer("Orbit"), AnimatedProperty::Anchor, points(&[(0.0, 1050.0, 410.0, L)])).unwrap();
        a.bind(BindingTarget::layer("Orbit"), AnimatedProperty::Rotation, floats(&[(0.0, 0.0, L), (8.0, 360.0, L)]).with_loop_mode(TrackLoopMode::Loop)).unwrap();
        a.bind(BindingTarget::layer("Orbit"), AnimatedProperty::Scale, floats(&[(0.0, 0.8, L), (2.0, 1.1, EasingKind::SineInOut)]).with_loop_mode(TrackLoopMode::PingPong)).unwrap();
        frame.add_layer("Bounds", Color::from_rgba(236, 236, 244, 120));
```

Each frame, the bounds at this time are read AFTER `set_time`, where the bindings are applied:

```rust
        self.frame.set_time(seconds);
        let boxes: Vec<_> = self.outlined.iter().filter_map(|id| self.frame.find_element(*id).and_then(|e| e.get_transformed_bounds())).collect();
        let bounds = self.frame.get_layer_mut("Bounds").unwrap();
        bounds.clear();
        for b in boxes {
            bounds.add_shape(outline_rect(b.x, b.y, b.width, b.height, 1.5, None, 0.0));
        }
        self.frame.render_with_background(scene, width, height);
```

To move an element along its OWN rotated axes, nest it in a group that carries the rotation and move the element inside the group. A group's opacity below 1 draws the group whole and then fades it, so its children never show through each other - [Fade elements one by one or as one group](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#fade-elements-one-by-one-or-as-one-group) shows the difference side by side.

### Time windows and shapes made for each moment

A drawing that builds up over time should not add and remove shapes as the time moves. Add everything once with the time it exists - `DrawingShape::from(shape).with_time_window(Some(start), end)` - and `set_time` decides what exists, so a seek back needs no rebuilding. For the few things that change continuously, `AnimatedShape::new(|t| Option<DrawingShape>, 0.0)` makes an element for each moment from a function of the time (`None` draws nothing). From [time_keys.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/time_keys.rs):

```rust
        let threads = session.add_layer("Threads", INK);
        let ramp = ColorRamp::from_colors(&[Color::from_rgb(246, 112, 168), Color::from_rgb(232, 146, 92), Color::from_rgb(156, 122, 248)]).unwrap();
        let mut windows = Vec::with_capacity(THREAD_COUNT);
        for k in 0..THREAD_COUNT {
            let appear = k as f64 * DRAW_SECONDS / THREAD_COUNT as f64;
            let (a, b) = ends(appear);
            let flash = k % 7 == 3;
            let end = if flash { Some(appear + 1.2) } else { None };
            let color = ramp.at_with_alpha(k as f64 / THREAD_COUNT as f64, if flash { 255 } else { 90 });
            threads.add_shape(DrawingShape::from(line(a.x, a.y, b.x, b.y, if flash { 3.0 } else { 1.2 }, Some(color))).with_time_window(Some(appear), end));
            windows.push((appear, end));
        }
        let now = session.add_layer("Now", ACCENT);
        now.add_shape(AnimatedShape::new(
            |t| {
                if t > DRAW_SECONDS {
                    return None;
                }
                let (a, b) = ends(t);
                let mut pen = DrawingGroup::new(Some(ACCENT));
                pen.add(line(a.x, a.y, b.x, b.y, 3.0, None));
                pen.add(disc(a.x, a.y, 7.0, None));
                pen.add(disc(b.x, b.y, 7.0, None));
                Some(pen.into())
            },
            0.0,
        ));
```

Notice that the pen and every line come from the same pure function of the time, `ends`, so the pen always sits on the line being drawn. An element exists from `t >= start` to `t < end`; an end of `None` means it stays. An `AnimatedShape` closure that makes text should not panic when the text fails - use `.ok()` and draw nothing. Layers take time windows too: `layer.set_time_window(Some(start), Some(end))`, and `layer.is_visible_at(t)` combines the window with the layer's visibility. The recipe is [Add elements once with time windows and let the time decide what exists](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#add-elements-once-with-time-windows-and-let-the-time-decide-what-exists).

### Timelines, cues and markers

An animation is easier to direct as named stretches of time, each with its own easing, plus markers for beats. `AnimationTimeline::new(duration, fps)` holds cues (`add_cue(name, start, end, easing)`) and markers (`add_marker(name, time)`); `timeline.progress(name, t)` gives a cue's eased progress as an `Option`. From [timeline.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/timeline.rs):

```rust
        let mut timeline = AnimationTimeline::new(8.0, 30.0).unwrap();
        let mut cues = Vec::new();
        for (name, start, end, easing) in [("intro", 0.0, 1.5, EasingKind::SmoothStep), ("travel", 1.0, 6.0, EasingKind::CubicInOut), ("spin", 2.0, 5.0, EasingKind::BackOut), ("outro", 6.5, 8.0, EasingKind::SineIn)] {
            cues.push(timeline.add_cue(name, start, end, easing).unwrap().clone());
        }
        let mut markers = Vec::new();
        for i in 1..=4 {
            markers.push(timeline.add_marker(&format!("beat {i}"), 1.5 + i as f64).unwrap().clone());
        }
```

Reading it each frame and driving a group with one transform and one opacity:

```rust
        let travel = self.timeline.progress("travel", seconds).unwrap_or(0.0);
        let spin = self.timeline.progress("spin", seconds).unwrap_or(0.0);
        let fade = self.timeline.progress("intro", seconds).unwrap_or(0.0) * (1.0 - self.timeline.progress("outro", seconds).unwrap_or(0.0));
        let readout = format!("{}   frame {} / {}   active: {}", self.timeline.format_timecode(seconds), self.timeline.frame_at(seconds), self.timeline.frame_count(), self.active_names(seconds));
        let markers: Vec<f64> = self.timeline.get_active_cues(seconds).iter().filter(|c| c.is_marker()).map(|c| c.start_time()).collect();
```

```rust
        // What the cues drive: a puck (a group) that travels, spins and fades in and out.
        let mut puck = DrawingGroup::new(Some(Color::from_rgb(255, 220, 140)));
        puck.add(fill_rect(-26.0, -26.0, 52.0, 52.0, None, 8.0));
        puck.add(disc(0.0, -14.0, 6.0, Some(BACKDROP)));
        let transform = DrawingTransform::new(PointF::new(Easing::lerp_f32(RULER_LEFT + 40.0, RULER_RIGHT - 40.0, travel), 600.0), DrawingTransformOptions { rotation: (spin * 360.0) as f32, ..DrawingTransformOptions::default() }).unwrap();
        now.add_shape(DrawingShape::from(puck).with_transform(transform).with_opacity(fade.clamp(0.0, 1.0) as f32));
```

Cues may overlap, and several can be active at once; markers are cues too, told apart by `is_marker`. The timeline's frame rate is what the timecode and the debug overlay count frames in - it does not limit how often the canvas draws. The recipe is [Lay out a timeline of eased cues and markers and drive a group from it](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#lay-out-a-timeline-of-eased-cues-and-markers-and-drive-a-group-from-it).

### A playback controller on the host's clock

`PlaybackController::new(timeline)` is a pure state machine over a timeline: `play`, `pause`, `set_speed` (negative plays backwards), `seek`, `seek_by`, `step(frames)` (which pauses), `set_is_looping`, `advance(elapsed)` - each advance capped at `max_step`, 0.1 s unless changed, so a stall does not jump the clip - and `time()`, what the clip's session is set to. In a live page, seek it to the frame's time. GraphicsDemo plays its whole catalog of scenes as one reel this way; the page makes the controller once, in [page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/page.rs):

```rust
    let state = use_hook(|| {
        let catalog = SceneCatalog::new(&fonts);
        let mut playback = PlaybackController::new(catalog.timeline.clone());
        playback.set_is_looping(true);
        playback.play();
        let settings = catalog.scenes.iter().map(|s| Settings::from_controls(s.controls())).collect();
        Rc::new(RefCell::new(DemoState { catalog, playback, index: 0, local: 0.0, settings, readouts: Vec::new(), hold: None, reseek: None }))
    });
```

and seeks it in the `AnimationLayer` closure, every frame:

```rust
        let inner = AnimationLayer::new(move |frame, scene| {
            let mut s = scenes.borrow_mut();
            let total = s.catalog.total_seconds;
            // THE CATALOGUE IS ON THE HOST'S CLOCK: the playback follows the frame's time.
            s.playback.seek(frame.info.time % total);
            let now = s.playback.time();
            let (mut index, mut local) = s.catalog.at(now);
```

```rust
            s.index = index;
            s.local = local;
            s.catalog.scenes[index].render(local, scene, frame.info.width, frame.info.height);
            s.readouts = s.catalog.scenes[index].readouts();
            if show_overlay.get() {
                overlay_session.set_time(s.playback.time());
                overlay_session.render(scene, frame.info.width, frame.info.height);
            }
        });
```

> [!TIP]
> Seek the controller to `frame.info.time`; do not add up `frame.info.delta`. The first frame, the frame after a seek and the frame after a resume have a delta of 0, so a time built from deltas misses every seek.

The catalog itself is the sample's own convention: each scene is a type behind a small trait whose one required drawing method records the scene at a time into the frame's `VectorScene`, so any time can be drawn in any order. Adapted from [demo/mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#write-a-scene-as-a-demoscene-that-records-into-a-vectorscene-at-a-given-time), trimmed to its core:

```rust
pub trait DemoScene {
    /// The short name (the address's ?scene=).
    fn name(&self) -> &'static str;
    /// The title, shown in the header.
    fn title(&self) -> &'static str;
    /// The one-line description under the title.
    fn description(&self) -> &'static str;
    /// How long it plays, seconds.
    fn duration_seconds(&self) -> f64 {
        8.0
    }
    /// Records the scene at a time within it into the frame's scene, for a canvas of this size.
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32);
}
```

The catalog builds every scene, records where each starts, and makes one timeline with a cue per scene; `at(seconds)` turns a catalog time into a scene and a time within it. The full catalog, and a variant that scripts the controller and shows a clip's timecode, are in [Put a scene catalog on one timeline and drive it from the host's clock](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md) and [Script a PlaybackController and show a clip's timecode with a DebugOverlay](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#script-a-playbackcontroller-and-show-a-clips-timecode-with-a-debugoverlay). For long animations authored in code, [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) covers the structure of an animation player application.

### Keys, buttons and a scrubber

`AnimationLayer` is itself a `CanvasRenderer`, so an application wraps it in a renderer of its own to take keys, pointer input and page buttons - passing `prepare`, `resize` and `render` on, and adding what it needs around them. The canvas hands key input to each layer's `input` once the canvas has the focus. From [page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/page.rs), keys that act on the host's `CanvasClock`:

```rust
    fn input(&mut self, input: &CanvasInput) {
        let mut state = self.state.borrow_mut();
        let total = state.catalog.total_seconds;
        match input {
            CanvasInput::KeyDown { key, .. } => match key.as_str() {
                "Shift" => self.shift = true,
                " " => {
                    self.clock.toggle();
                }
                "ArrowLeft" if self.shift => scene_step(&self.clock, &mut state, false),
                "ArrowRight" if self.shift => scene_step(&self.clock, &mut state, true),
                "ArrowLeft" => seek(&self.clock, total, (self.clock.elapsed() % total) - 1.0),
                "ArrowRight" => seek(&self.clock, total, (self.clock.elapsed() % total) + 1.0),
                "Home" => {
                    seek(&self.clock, total, 0.0);
                    self.clock.resume();
                }
                "d" | "D" => self.overlay.set(!self.overlay.get()),
                _ => {}
            },
            CanvasInput::KeyUp { key, .. } if key == "Shift" => self.shift = false,
            _ => {}
        }
```

The page's buttons and a range input do the same on the same clock - a scrubber seeks to the scene's start plus its value:

```rust
    let scrub = {
        let clock = clock.clone();
        move |event: Event<FormData>| {
            if let Ok(value) = event.value().parse::<f64>() {
                seek(&clock, total, scene_start + value.clamp(0.0, duration));
            }
        }
    };
```

Notice three things. Every `CanvasInput` variant is matched with `..`, because the variants carry more fields and may gain more. `clock.elapsed()` keeps growing past the catalog's end while it loops, so it is taken modulo the length. And the page passes its clock to the canvas - a canvas without one has a clock of its own that the page's seeks never reach. While the clock is paused, frames are still drawn with a delta of 0, so a seek on a paused clock shows the new time at once. Give every key a button as well, and name the keys in the canvas's `label`, so nothing is keyboard-only. The recipes are [Map keys on the canvas to pausing, seeking and stepping between scenes](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#map-keys-on-the-canvas-to-pausing-seeking-and-stepping-between-scenes), [Drive playback from buttons and a scrubber on the same clock](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#drive-playback-from-buttons-and-a-scrubber-on-the-same-clock) and [Stay on one scene by seeking the clock back after the frame](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#stay-on-one-scene-by-seeking-the-clock-back-after-the-frame).

### Named points in time

Buttons, layers and overlays should refer to the same moments by name, with the time written down once. `clock.define_point(name, seconds)` defines a named point on the host clock, and `timeline.add_marker_at_point(label, &points, name)` puts a marker on an `AnimationTimeline` at it. From [page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/page.rs):

```rust
        // NAMED POINTS ON THE HOST'S CLOCK: each scene's start, defined once; the scene buttons
        // seek to them by name and the catalogue's timeline carries them as markers.
        {
            let mut s = state.borrow_mut();
            for i in 0..s.catalog.scenes.len() {
                let name = s.catalog.scenes[i].name();
                clock.define_point(name, s.catalog.start_of(i));
                let points = clock.points();
                let _ = s.catalog.timeline.add_marker_at_point(&format!("{name} starts"), &points, name);
            }
```

Inside a layer, read points from the frame: `frame.point_time(name)`, `since_point`, `point_reached`, and `point_crossed`, which is true in the one frame whose clock step reaches the point - a seek back crosses nothing. A name that is not defined gives `None` and `false`; check `frame.points.contains(name)` where a misspelled name must not pass silently. The recipe is [Define scene starts as named points on the clock and as timeline markers](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#define-scene-starts-as-named-points-on-the-clock-and-as-timeline-markers).

### Pointer input in the frame's units

Pointer positions arrive in the canvas's CSS pixels, while a scene is drawn in calibrated units. `CanvasCalibration::get_drawing_rect` says where the calibrated frame lies inside the canvas, letterboxed, and gives the map. From [page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/page.rs):

```rust
        if matches!(input, CanvasInput::PointerDown { .. } | CanvasInput::PointerMove { .. } | CanvasInput::PointerUp { .. }) {
            let (width, height) = canvas_css_size();
            let rect = CanvasCalibration::get_drawing_rect(width, height, (FRAME_WIDTH, FRAME_HEIGHT));
            if rect.width > 0.0 && rect.height > 0.0 {
                let to_frame = |x: f64, y: f64| ((x as f32 - rect.x) * FRAME_WIDTH as f32 / rect.width, (y as f32 - rect.y) * FRAME_HEIGHT as f32 / rect.height);
                let index = state.index;
                let scene = &mut state.catalog.scenes[index];
                scene.pointer_input(input, &to_frame);
                if let CanvasInput::PointerDown { x, y, button: PointerButton::Primary, .. } = input {
                    let (fx, fy) = to_frame(*x, *y);
                    scene.pointer_down(fx, fy);
                }
            }
        }
```

Use the canvas element's client size, in CSS pixels, not the surface's pixel size. `PointerButton::Primary` covers the left mouse button, a finger and a pen's tip alike. The recipe is [Hand pointer input to a scene in the frame's own units](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#hand-pointer-input-to-a-scene-in-the-frames-own-units).

### The debug overlay

A `DebugOverlay` draws the timecode, "frame N / COUNT" and, if asked, the active cues on a translucent plate in a corner, in output pixels, LAST over its session. To show it over a whole canvas of layers, keep an otherwise empty session that holds only the overlay and render it last in the frame. Adapted from [page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#show-the-debug-overlay-over-every-layer-from-an-empty-session):

```rust
        let mut overlay_session = DrawingSession::default();
        let mut overlay = DebugOverlay::new(Some(fonts.clone()), Some(state.borrow().catalog.timeline.clone()));
        overlay.show_cues = true;
        overlay.corner = DebugOverlayCorner::BottomRight;
        overlay_session.set_debug_overlay(Some(overlay));
        let show_overlay = overlay_on.clone();
    // ...
            if show_overlay.get() {
                overlay_session.set_time(s.playback.time());
                overlay_session.render(scene, frame.info.width, frame.info.height);
            }
```

With no usable font the overlay draws nothing rather than failing, and each of its lines is shaped only when its text changes, so leaving it on costs little. `overlay.set_text_size(14.0)?` sizes it.

## Shapes, paths and fills

### Shapes and the scene kit

The basic shapes are `RectangleShape` (with rounded corners), `CircleShape`, `EllipseShape`, `LineShape`, `ArrowShape`, `PolylineShape` (open or closed polygons) and `PathShape`; each takes an options struct and returns a `Result`. The session's own `draw_circle`, `draw_rectangle`, `draw_arrow`, `draw_text` and `draw_shape` add to the active layer and return the element's id. The sample's kit fills in the option structs in one line each - adapted from [kit.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#share-short-shape-and-track-constructors-across-scenes):

```rust
use codebrix_webgpu_animation::animation::{EasingKind, FloatTrack, PointTrack};
use codebrix_webgpu_animation::shapes::{CircleShape, LineShape, LineShapeOptions, PolylineShape, PolylineShapeOptions, RectangleShape, RectangleShapeOptions, ShapeOptions};
use codebrix_webgpu_animation::{Color, PointF};

pub fn fill_rect(x: f32, y: f32, w: f32, h: f32, color: Option<Color>, corner_radius: f32) -> RectangleShape {
    RectangleShape::new(x, y, w, h, RectangleShapeOptions { stroke_thickness: 1.0, color, is_filled: true, corner_radius }).unwrap()
}

/// A filled circle.
pub fn disc(x: f32, y: f32, r: f32, color: Option<Color>) -> CircleShape {
    CircleShape::new(x, y, r, ShapeOptions { stroke_thickness: 1.0, color, is_filled: true }).unwrap()
}

/// An outlined circle.
pub fn ring(x: f32, y: f32, r: f32, thickness: f32, color: Option<Color>) -> CircleShape {
    CircleShape::new(x, y, r, ShapeOptions { stroke_thickness: thickness, color, is_filled: false }).unwrap()
}

/// A line.
pub fn line(x1: f32, y1: f32, x2: f32, y2: f32, thickness: f32, color: Option<Color>) -> LineShape {
    LineShape::new(x1, y1, x2, y2, LineShapeOptions { stroke_thickness: thickness, color }).unwrap()
}

/// A filled closed polygon.
pub fn polygon(points: &[PointF], color: Option<Color>) -> PolylineShape {
    PolylineShape::new(points, PolylineShapeOptions { stroke_thickness: 1.0, color, is_closed: true, is_filled: true }).unwrap()
}

/// A float track from (time, value, easing) keys.
pub fn floats(keys: &[(f64, f32, EasingKind)]) -> FloatTrack {
    FloatTrack::from_keys(keys).unwrap()
}

/// A point track from (time, x, y, easing) keys.
pub fn points(keys: &[(f64, f32, f32, EasingKind)]) -> PointTrack {
    let keys: Vec<(f64, PointF, EasingKind)> = keys.iter().map(|(t, x, y, e)| (*t, PointF::new(*x, *y), *e)).collect();
    PointTrack::from_keys(&keys).unwrap()
}

/// Linear easing, for short key lists.
pub const L: EasingKind = EasingKind::Linear;
```

The helpers `unwrap()` because the sample's values are known to be valid; code with values from outside should handle the `Result`. Colors are straight-alpha sRGB bytes everywhere at the API (`Color::from_rgb`, `Color::from_rgba`); the renderer works in linear, premultiplied color inside, as the canvas host requires.

### Color ramps and gradient fills

A `ColorRamp` gives the color at any fraction; its own stops make a `LinearGradientFill` that interpolates the same way, so a palette colors both single things and continuous areas consistently. Two stops at one position make a hard edge. From [ramps.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/ramps.rs):

```rust
        let stop = |p: f32, c: Color| ColorStop::new(p, c).unwrap();
        let ramps = vec![
            ("Sunset: five evenly spaced stops", ColorRamp::from_colors(&[Color::from_rgb(20, 24, 82), Color::from_rgb(120, 40, 140), Color::from_rgb(232, 72, 96), Color::from_rgb(255, 160, 64), Color::from_rgb(255, 236, 160)]).unwrap()),
            ("Alpha: opaque teal to transparent", ColorRamp::from_colors(&[Color::from_rgba(40, 200, 190, 255), Color::from_rgba(40, 200, 190, 0)]).unwrap()),
            ("Hard edges: stops sharing a position", ColorRamp::new(&[
                stop(0.0, Color::from_rgb(230, 60, 60)), stop(0.33, Color::from_rgb(230, 60, 60)),
                stop(0.33, Color::from_rgb(240, 200, 40)), stop(0.66, Color::from_rgb(240, 200, 40)),
                stop(0.66, Color::from_rgb(60, 120, 230)), stop(1.0, Color::from_rgb(60, 120, 230)),
            ]).unwrap()),
        ];
```

The ramp sampled into thin bars, and the same ramp as one gradient fill:

```rust
            let cell = STRIP_WIDTH / SAMPLES as f32;
            for i in 0..SAMPLES {
                let t = (i as f64 + 0.5) / SAMPLES as f64;
                strips.add_shape(filled(STRIP_LEFT + (i as f32 * cell), top + 24.0, cell + 0.5, STRIP_HEIGHT, ramp.at(t)));
            }
            let fill = LinearGradientFill::new(PointF::new(STRIP_LEFT, 0.0), PointF::new(STRIP_LEFT + STRIP_WIDTH, 0.0), &ramp.get_stops(), GradientSpread::Pad).unwrap();
            strips.add_shape(RectangleShape::with_fill(STRIP_LEFT, top + 30.0 + STRIP_HEIGHT, STRIP_WIDTH, STRIP_HEIGHT, fill.into(), 0.0).unwrap());
```

Gradient fills paint any filled shape - rectangles, circles, ellipses, polygons, paths and text - through each shape's `with_fill` constructor. `LinearGradientFill::new(start, end, &stops, spread)` and `RadialGradientFill::new(center, radius, &stops, spread)` (or `from_colors` with two colors) are made in calibrated units, and `GradientSpread` is `Pad`, `Repeat` or `Reflect`. Fills are immutable, so a moving gradient is a new fill on a new shape each frame. From [gradients.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/gradients.rs):

```rust
        // A glowing orb: a radial gradient whose highlight circles the centre, inside a pulsing halo.
        let pulse = Easing::sine_in_out(0.5 + (0.5 * (seconds * 2.2).sin())) as f32;
        let orb = PointF::new(645.0, 320.0);
        let halo = 150.0 + (40.0 * pulse);
        let halo_fill = RadialGradientFill::new(orb, halo, &[stop(0.55, Color::from_rgba(255, 200, 120, 150)), stop(1.0, Color::from_rgba(255, 200, 120, 0))], GradientSpread::Pad).unwrap();
        moving.add_shape(CircleShape::with_fill(orb.x, orb.y, halo, halo_fill.into()).unwrap());
        let highlight = PointF::new(orb.x + ((seconds * 1.4).cos() as f32 * 45.0), orb.y + ((seconds * 1.4).sin() as f32 * 45.0));
        let orb_fill = RadialGradientFill::new(highlight, 150.0, &[stop(0.0, Color::from_rgb(255, 250, 230)), stop(0.35, Color::from_rgb(255, 170, 70)), stop(1.0, Color::from_rgb(150, 40, 30))], GradientSpread::Pad).unwrap();
        moving.add_shape(CircleShape::with_fill(orb.x, orb.y, 90.0, orb_fill.into()).unwrap());
```

A line of text painted by a gradient that slides across it:

```rust
        let sweep = ((seconds % 3.0) / 3.0 * 600.0) as f32 - 100.0;
        let text_fill = LinearGradientFill::new(
            PointF::new(860.0 + sweep, 0.0),
            PointF::new(1010.0 + sweep, 0.0),
            &[stop(0.0, Color::from_rgb(120, 170, 255)), stop(0.5, Color::from_rgb(255, 255, 255)), stop(1.0, Color::from_rgb(120, 170, 255))],
            GradientSpread::Pad,
        )
        .unwrap();
        moving.add_shape(TextShape::with_fill("GRADIENT", 1060.0, 600.0, 78.0, &fonts, text_fill.into(), TextShapeOptions { align: TextAlign::Center, tracking: 0.02, ..TextShapeOptions::default() }).unwrap());
```

Ramps and gradients interpolate straight sRGB color and straight alpha by default. A first stop past 0, or a last stop before 1, holds its color out to the end - the halo above starts at 0.55 for that reason. The recipes are [Sample a color ramp and build a gradient fill that matches it](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md) and [Paint shapes and text with linear and radial gradient fills](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#paint-shapes-and-text-with-linear-and-radial-gradient-fills).

### Perceptual mixing and color as a function of time

Mixing in sRGB, blue to yellow half way is gray. As an opt-in, `ColorInterpolation` offers `Srgb` (the default), `LinearRgb`, `Oklab` and `Oklch`: `ColorMix::mix(a, b, t, space)` mixes two colors, and `ColorRamp::with_interpolation(space)` and the gradient fills' `with_interpolation(space)` opt a ramp or a fill in. A ramp and a fill made from its stops agree when both choose the same space. A color can also be a function of the time, bound with `BoundTrack::color_fn` - here from [colour_rules.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/colour_rules.rs), a layer per color space:

```rust
        // The bars: a layer each, its colour bound to a function of the time.
        for (k, (space, name)) in SPACES.iter().enumerate() {
            let layer_name = format!("Bar {name}");
            let bar = session.add_layer(&layer_name, Color::WHITE);
            bar.add_shape(fill_rect(110.0, 372.0 + k as f32 * 64.0, 500.0, 40.0, None, 6.0));
            let space = *space;
            session
                .animations_mut()
                .bind(BindingTarget::layer(&layer_name), AnimatedProperty::Color, BoundTrack::color_fn(move |t| {
                    let phase = (t / 6.0).rem_euclid(1.0) as f32;
                    let wave = 1.0 - (2.0 * phase - 1.0).abs();
                    ColorMix::mix(BLUE, YELLOW, wave, space)
                }))
                .unwrap();
        }
```

The recipe is [Mix colors in Oklab or Oklch and bind a color that is a function of time](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md).

### Paths: parse, build and measure

`PathGeometry::parse` reads SVG path data; `PathGeometryBuilder` builds a path from `move_to`, `line_to`, `cubic_to` and `close`; and `rectangle`, `rounded_rectangle`, `ellipse`, `circle`, `regular_polygon` and `star` build the common shapes, each starting and running the way a draw-on expects. `get_length()` measures a path, and `get_point_at(fraction)` returns a `PathPoint` with its position, unit tangent, distance and `angle()` in degrees. From [motion_path.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/motion_path.rs):

```rust
        // A figure eight from two loops of cubic curves.
        let eight = PathGeometryBuilder::new()
            .move_to(360.0, 410.0)
            .cubic_to(p(460.0, 280.0), p(640.0, 300.0), p(640.0, 410.0))
            .cubic_to(p(640.0, 520.0), p(460.0, 540.0), p(360.0, 410.0))
            .cubic_to(p(260.0, 280.0), p(80.0, 300.0), p(80.0, 410.0))
            .cubic_to(p(80.0, 520.0), p(260.0, 540.0), p(360.0, 410.0))
            .close()
            .build();
        let track = PathGeometry::rounded_rectangle(RectangleF::new(780.0, 200.0, 420.0, 380.0), 120.0);
```

A `PathShape` draws a path: `PathShape::with_style(geometry, stroke_style, stroke_color, fill_color, fill)`, `PathShape::with_fill` and `PathShape::with_fill_color`, and `session.draw_path(shape)` returns its id. Arc lengths on curves are measured to about 1e-4 units; straight segments are exact.

### Drawing on with trims

`TrimStart`, `TrimEnd` and `TrimOffset` are fractions (0..1) of a path's LENGTH, and all three are bindable, so an eased track writes a line at an eased pace along it. From [draw_on.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/draw_on.rs), an underline written on:

```rust
        let mut underline = PathShape::with_style(PathGeometry::parse("M 170 400 C 450 380, 800 390, 1110 370").unwrap(), style(4.0), Some(ACCENT), None, None);
        underline.set_trim_end(0.0).unwrap();
        let underline = session.draw_path(underline);
        session.animations_mut().bind(underline, AnimatedProperty::TrimEnd, floats(&[(5.0, 0.0, L), (6.0, 1.0, EasingKind::CubicOut)])).unwrap();
```

Handing the SAME track to `bind_along_path` with the same geometry puts a marker's anchor exactly where the line ends, so a glowing nib never leaves the tip. Two looping tracks on the start and end make the ends of a loading ring chase each other, and a linear track on the offset turns the piece; a dashed style rebuilt each moment with a moving dash offset makes marching ants:

```rust
        // The loading ring: the ends chase each other while the whole piece turns.
        session.draw_circle(180.0, 590.0, 60.0, Some(10.0), Some(Color::from_rgba(255, 176, 72, 40)), false).unwrap();
        let ring = session.draw_path(PathShape::with_style(PathGeometry::circle(PointF::new(180.0, 590.0), 60.0), style(10.0), Some(ACCENT), None, None));
        let head = floats(&[(0.0, 0.05, L), (0.9, 0.75, EasingKind::CubicInOut), (1.8, 0.8, L)]).with_loop_mode(TrackLoopMode::Loop);
        let tail = floats(&[(0.0, 0.0, L), (0.9, 0.05, L), (1.8, 0.75, EasingKind::CubicInOut)]).with_loop_mode(TrackLoopMode::Loop);
        let mut a = session.animations_mut();
        a.bind(ring, AnimatedProperty::TrimEnd, head).unwrap();
        a.bind(ring, AnimatedProperty::TrimStart, tail).unwrap();
        a.bind(ring, AnimatedProperty::TrimOffset, floats(&[(0.0, 0.0, L), (8.0, 3.0, L)])).unwrap();
        // A fixed piece running round a star: start 0, end 0.3, the offset turning.
        let star = PathGeometry::star(PointF::new(640.0, 600.0), 95.0, 42.0, 5, 0.0).unwrap();
        session.draw_path(PathShape::with_style(star.clone(), style(2.0), Some(Color::from_rgba(132, 138, 164, 90)), None, None));
        let mut runner = PathShape::with_style(star, PathStrokeStyle::new(8.0, PathStrokeStyleOptions { cap: PathStrokeCap::Round, join: PathStrokeJoin::Round, ..PathStrokeStyleOptions::default() }).unwrap(), Some(Color::from_rgb(140, 230, 160)), None, None);
        runner.set_trim_end(0.3).unwrap();
        let runner = session.draw_path(runner);
        session.animations_mut().bind(runner, AnimatedProperty::TrimOffset, floats(&[(0.0, 0.0, L), (8.0, 2.0, L)])).unwrap();
        // Marching ants: a dashed rounded rectangle rebuilt for each moment with a moving dash offset.
        let rounded = PathGeometry::rounded_rectangle(RectangleF::new(1010.0, 520.0, 200.0, 140.0), 18.0);
        let dashes = PathStrokeStyle::new(4.0, PathStrokeStyleOptions { cap: PathStrokeCap::Butt, join: PathStrokeJoin::Round, miter_limit: 4.0, dash_pattern: Some(vec![14.0, 9.0]), dash_offset: 0.0, ..Default::default() }).unwrap();
        session.draw_shape(AnimatedShape::new(move |t| Some(PathShape::with_style(rounded.clone(), dashes.with_dash_offset(((-t * 46.0) % 23.0) as f32), Some(INK), None, None).into()), 0.0));
```

Notice that the ants' offset is taken modulo the dash period (14 + 9 = 23), so the value stays small however long the scene plays, and that a trimmed piece across the start of a single closed contour is drawn as one piece. A `PathStrokeStyle` carries the width, cap, join, miter limit, dash pattern and dash offset; it dashes a stroke as it is drawn. To dash a path as geometry instead - each dash its own open contour - use `geometry.dash(&[20.0, 10.0], 5.0)?`, and `PathGeometry::rounded_polygon(&points, 12.0)?` rounds a polygon's corners. The recipes are [Draw a path on with TrimEnd and send a marker along it on the same track](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#draw-a-path-on-with-trimend-and-send-a-marker-along-it-on-the-same-track) and [Make a loading ring, a running piece and marching ants from trims and dash offsets](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#make-a-loading-ring-a-running-piece-and-marching-ants-from-trims-and-dash-offsets).

### Fixed-width and CSS-pixel strokes

By default a stroke's width scales with its element (`StrokeWidthMode::ScalesWithElement`). `StrokeWidthMode::Fixed` keeps it fixed in the drawing's own units: the element's transform, an animated scale, its groups' and its layer's transforms are all ignored, and an uneven scale gives an even line - while the view still scales it, through the calibration and the camera zoom. `StrokeWidthMode::CssPixels` gives a width in CSS pixels of the page whatever the calibration, the camera and the scaling, with the ratio passed each frame through `SessionRenderOptions { pixel_ratio: frame.info.surface_ratio(), ..Default::default() }`. From the AGENT-README:

```rust
let fixed = PathStrokeStyle::new(3.0, PathStrokeStyleOptions { width_mode: StrokeWidthMode::Fixed,
    dash_pattern: Some(vec![12.0, 8.0]), ..Default::default() })?;
session.draw_shape(DrawingShape::from(PathShape::with_style(geometry, fixed.clone(), Some(ink), None, None))
    .with_transform(t));
```

The mode applies to `PathShape` strokes, text blocks' outlines and SVG strokes marked `vector-effect="non-scaling-stroke"`; it does not apply to the basic shapes' `stroke_thickness` (use a `PathShape` for a fixed-width outline) or to Lottie strokes. Dashes follow the width, not the element. A still element reuses its fixed-width outline every frame; one whose own transform changes is stroked again every frame. The recipe, with the two modes side by side, is [Keep a stroke's width fixed while its shape scales](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md#keep-a-strokes-width-fixed-while-its-shape-scales).

### Sketched lines that boil

`geometry.sketch(&SketchOptions)?` returns a roughened copy of a path - an ordinary `PathGeometry` you can stroke, fill, trim, dash, morph or mask with. `SketchOptions` has `roughness`, `wobble_length`, `passes` (the line drawn over itself, each pass roughened differently), `seed` and `corner_angle_degrees` (sharper turns stay sharp points); the defaults are roughness 2, wobble length 30, 2 passes, seed 1 and a corner angle of 30. `options.boiled(time, rate)` moves the seed on `rate` times a second of the time passed in - the look of a drawn film. From the AGENT-README:

```rust
let o = SketchOptions { roughness: 2.5, wobble_length: 24.0, passes: 2, seed: 7, corner_angle_degrees: 30.0 }
    .boiled(frame.info.time, 10.0);
layer.add_shape(PathShape::with_style(house.sketch(&o)?, PathStrokeStyle::new(2.0, Default::default())?, Some(ink), None, None));
```

Pass the FRAME's time, so pausing freezes the line and a seek always shows the same line. Each new seed is new geometry for the renderer's cache, so sketch once per boil step: GraphicsDemo's [sketch.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/sketch.rs) rebuilds its drawings only when the settings or `strokes::boil_epoch(seconds, rate)` change. Sketching roughens the path, not the pen: the stroke keeps an even width and one color. The recipe is [Roughen a path into a hand-drawn line, and let it boil](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md#roughen-a-path-into-a-hand-drawn-line-and-let-it-boil).

### Boolean operations, stroke outlines and inflating

Path combining works on the AREAS two or more geometries fill, each by its own fill rule: `union`, `intersect`, `subtract`, `exclusive_or`, `combine_with(&b, PathBooleanOperation, tol)`, `PathGeometry::combine_all(&[..], operation, tol)` and `simplify` (one clean outline with the overlaps removed). `to_stroke_outline(&style, tol)` gives the area a stroke covers as a fillable outline, and `inflate` and `deflate` grow and shrink a shape. A tolerance of `None` is 0.25 units. From [path_combine.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/path_combine.rs), one combination of a star and a circle that slides across it, made for each moment:

```rust
/// One boolean combination of a star and a circle that slides across it.
fn combined(operation: usize, cx: f32, t: f64) -> Option<DrawingShape> {
    let star = PathGeometry::star(PointF::new(cx, 226.0), 92.0, 40.0, 5, 0.0).ok()?;
    let offset = -72.0 + 144.0 * ping_pong(t, 4.0) as f32;
    let circle = PathGeometry::circle(PointF::new(cx + offset, 226.0), 56.0);
    let result = match operation {
        0 => star.union(&circle, None),
        1 => star.intersect(&circle, None),
        2 => star.subtract(&circle, None),
        _ => star.exclusive_or(&circle, None),
    }
    .ok()?;
    let mut group = DrawingGroup::new(None);
    if !result.is_empty() {
        group.add(filled(result, RESULT));
    }
    group.add(outlined(star, 1.5, INPUT));
    group.add(outlined(circle, 1.5, INPUT));
    Some(group.into())
}
```

A stroke turned into a filled outline while it draws on:

```rust
        // Stroke to outline while it draws on.
        let signature = PathGeometry::parse(SIGNATURE).unwrap();
        session.draw_path(outlined(signature.clone(), 1.2, Color::from_rgba(132, 138, 164, 120)));
        let gradient = LinearGradientFill::from_colors(PointF::new(60.0, 400.0), PointF::new(610.0, 560.0), Color::from_rgb(120, 200, 255), Color::from_rgb(236, 90, 160)).unwrap();
        let style = PathStrokeStyle::new(26.0, PathStrokeStyleOptions { cap: PathStrokeCap::Round, join: PathStrokeJoin::Miter, ..PathStrokeStyleOptions::default() }).unwrap();
        session.draw_shape(AnimatedShape::new(
            move |t| {
                let end = ((t % 4.0) / 3.0).clamp(0.02, 1.0) as f32;
                let outline = signature.trim(0.0, end, 0.0).ok()?.to_stroke_outline(&style, None).ok()?;
                let mut group = DrawingGroup::new(None);
                group.add(PathShape::with_fill(outline.clone(), gradient.clone().into()));
                group.add(outlined(outline, 1.2, Color::from_rgba(255, 255, 255, 220)));
                Some(group.into())
            },
```

Results are closed polygons of lines on a grid of 1/1024 unit, with the non-zero rule, and `PathGeometry::empty()` when nothing is left; coordinates must stay within a million units. They are dense, so `reduce_points(tolerance)` gives the same path with fewer points when it will be drawn small. A draw-on or morph of a combined path starts where the combined contour starts, not where either input did. The recipes are [Combine paths as areas: union, intersect, subtract, exclusive or](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#combine-paths-as-areas-union-intersect-subtract-exclusive-or), [Turn a stroke into a fillable outline while it draws on](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#turn-a-stroke-into-a-fillable-outline-while-it-draws-on) and [Inflate and deflate a shape](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#inflate-and-deflate-a-shape).

### Path queries

A path answers questions about points: `contains(point, tol)`, `distance_to_edge`, `get_signed_distance` (negative inside), `get_nearest_point`, and between two areas `distance(&other, tol)` and `distance_with_offset(&other, offset, tol)` - 0 when they touch or overlap. From [path_queries.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/path_queries.rs), a field of dots colored by their signed distance to a star:

```rust
        let mut y = 120.0;
        while y <= 690.0 {
            let mut x = 30.0;
            while x <= 610.0 {
                let d = star.get_signed_distance(PointF::new(x, y), None).unwrap();
                let band = (d.abs() / 20.0).floor() as i32;
                let fade = (1.0 - band as f32 * 0.16).max(0.15);
                let color = if d < 0.0 { Color::from_rgba(90, 150, 255, (200.0 * fade) as u8) } else { Color::from_rgba(255, 150, 80, (150.0 * fade) as u8) };
                field.add_shape(disc(x, y, if band % 2 == 0 { 2.4 } else { 1.4 }, Some(color)));
                x += 15.0;
            }
            y += 15.0;
        }
```

Each query flattens the geometry again; for many questions of one area, a `FormationArea` flattens once. The recipes are [Ask a path about points: inside, edge distance, nearest point](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#ask-a-path-about-points-inside-edge-distance-nearest-point) and [Measure the gap between two areas, one of them moved by an offset](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#measure-the-gap-between-two-areas-one-of-them-moved-by-an-offset).

### Morphing one shape into another

`PathMorph::new(from, to, 0)?` pairs the two paths' contours in order, resamples them by length and turns the second to run the same way; `PathShape::with_morph(morph, fraction, style, stroke, fill_color, fill)` draws it, and `MorphFraction` is bindable. From [morph.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/morph.rs), a chain of shapes, each step in its own time window:

```rust
        let center = PointF::new(330.0, 390.0);
        let circle = PathGeometry::circle(center, 170.0);
        let star = PathGeometry::star(center, 200.0, 85.0, 5, 0.0).unwrap();
        let heart = PathGeometry::parse("M 330 560 C 120 430, 130 230, 260 230 C 300 230, 320 260, 330 285 C 340 260, 360 230, 400 230 C 530 230, 540 430, 330 560 Z").unwrap();
        let square = PathGeometry::rounded_rectangle(RectangleF::new(170.0, 230.0, 320.0, 320.0), 40.0);
        let fill = RadialGradientFill::from_colors(PointF::new(290.0, 330.0), 280.0, Color::from_rgb(255, 214, 120), Color::from_rgb(214, 70, 110)).unwrap();
        let outline = PathStrokeStyle::new(4.0, PathStrokeStyleOptions::default()).unwrap();
        session.add_layer("Shapes", INK);
        let chain = [circle.clone(), star, heart, square, circle];
        for i in 0..chain.len() - 1 {
            let morph = PathMorph::new(chain[i].clone(), chain[i + 1].clone(), 0).unwrap();
            let shape = PathShape::with_morph(morph, 0.0, outline.clone(), Some(Color::from_rgb(255, 240, 220)), None, Some(fill.clone().into())).unwrap();
            let (start, end) = window(i, chain.len() - 2);
            let id = session.draw_shape(DrawingShape::from(shape).with_time_window(start, end));
            session.animations_mut().bind(id, AnimatedProperty::MorphFraction, floats(&[((i as f64 * STEP) + 0.4, 0.0, L), (((i + 1) as f64 * STEP) - 0.2, 1.0, EasingKind::CubicInOut)])).unwrap();
        }
```

A text shape's `get_outline()` gives its glyph outlines, so letters and digits morph the same way. A morphing shape is re-flattened every frame. The recipe is [Morph between shapes and between glyph outlines](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#morph-between-shapes-and-between-glyph-outlines).

### Effects: shadows, glows and blurs

`DrawingEffects::drop_shadow(offset, blur_radius, color)`, `glow(radius, color, strength)` and `blur(radius)`, combined with `with_shadow`, `with_glow` and `with_blur_radius`, go on any element or group (`set_effects`, `with_effects`) or a whole layer (`layer.set_effects`). Every parameter is bindable: `BlurRadius`, `ShadowBlurRadius`, `GlowRadius`, `ShadowOffset`, `ShadowColor` and `GlowColor`. From [effects.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/effects.rs), a glowing star and a focus pull:

```rust
        // The glowing star.
        let star = PathShape::with_fill(PathGeometry::star(PointF::new(640.0, 265.0), 95.0, 42.0, 5, 0.0).unwrap(), RadialGradientFill::from_colors(PointF::new(640.0, 255.0), 100.0, Color::from_rgb(255, 250, 220), Color::from_rgb(255, 190, 60)).unwrap().into());
        let star = session.draw_shape(DrawingShape::from(star).with_effects(DrawingEffects::glow(16.0, Color::from_rgb(255, 140, 40), 1.5).unwrap()));
        let mut a = session.animations_mut();
        a.bind(star, AnimatedProperty::GlowRadius, floats(&[(0.0, 10.0, L), (1.0, 44.0, EasingKind::SineInOut), (2.0, 10.0, EasingKind::SineInOut)]).with_loop_mode(TrackLoopMode::Loop)).unwrap();
        a.bind(star, AnimatedProperty::GlowColor, ColorTrack::from_keys(&[(0.0, Color::from_rgb(255, 140, 40), L), (4.0, Color::from_rgb(255, 60, 160), EasingKind::SineInOut), (8.0, Color::from_rgb(255, 140, 40), EasingKind::SineInOut)]).unwrap()).unwrap();

        // The focus pull.
        let back = session.draw_circle(1000.0, 250.0, 80.0, None, Some(Color::from_rgb(90, 150, 230)), true).unwrap();
        let front = session.draw_rectangle(1030.0, 230.0, 150.0, 120.0, None, Some(Color::from_rgb(240, 110, 90)), true, 12.0).unwrap();
        let mut a = session.animations_mut();
        a.bind(back, AnimatedProperty::BlurRadius, floats(&[(0.0, 0.0, L), (1.5, 0.0, L), (3.0, 22.0, EasingKind::SineInOut), (5.5, 22.0, L), (7.0, 0.0, EasingKind::SineInOut)])).unwrap();
        a.bind(front, AnimatedProperty::BlurRadius, floats(&[(0.0, 22.0, L), (1.5, 22.0, L), (3.0, 0.0, EasingKind::SineInOut), (5.5, 0.0, L), (7.0, 22.0, EasingKind::SineInOut)])).unwrap();
```

Content is drawn over glow over shadow, and a radius is twice the Gaussian's standard deviation. Effect sizes are in the element's own units and follow its scale, its groups', its layer's, the camera's zoom and the canvas size. An element with no effects starts from none, so binding `BlurRadius` on a plain circle is enough for a focus pull. A shadow made with `drop_shadow_with_direction(.., ShadowDirection::FixedInScene)` keeps its direction however the element turns; `RotatesWithElement` turns with it. Every effect costs offscreen GPU passes - see [Render statistics and performance](#render-statistics-and-performance). The recipes are [Give an element a shadow, a glow or a blur and animate it](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#give-an-element-a-shadow-a-glow-or-a-blur-and-animate-it), [Put one shadow under a whole layer and bind it by layer name](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#put-one-shadow-under-a-whole-layer-and-bind-it-by-layer-name) and [Keep a shadow's direction fixed while the element turns](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#keep-a-shadows-direction-fixed-while-the-element-turns).

### Whole-layer operations and layer transitions on the GPU

A layer can be graded as a whole frame: `layer.set_frame_operations(Some(DrawingFrameOperations::NONE.with_tone_curve(k, gain).with_gamma(e)?.with_vignette(..)?.with_bloom(sigma, gain)?))` applies a tone curve, gamma and vignette to the layer's straight sRGB color and adds a bloom, on the GPU. A layer can also turn into another: `session.set_layer_transition("A", "B", transition, fraction)?`, set every frame, draws the incoming layer over the outgoing one with a `DrawingTransition` - `dissolve`, `wipe`, `slide`, `push` or `fade_through_color`. From [transitions.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/transitions.rs):

```rust
fn transitions() -> [(&'static str, DrawingTransition); 6] {
    [
        ("dissolve()", DrawingTransition::dissolve()),
        ("wipe(Right, softness 60)", DrawingTransition::wipe(DrawingTransitionDirection::Right, Some(60.0)).unwrap()),
        ("slide(Left)", DrawingTransition::slide(DrawingTransitionDirection::Left)),
        ("push(Up)", DrawingTransition::push(DrawingTransitionDirection::Up)),
        ("fade_through_color(Black)", DrawingTransition::fade_through_color(Color::BLACK)),
        ("wipe(Down) - hard edge", DrawingTransition::wipe(DrawingTransitionDirection::Down, None).unwrap()),
    ]
}
```

```rust
        for (i, (_, transition)) in transitions().into_iter().enumerate() {
            let panel = &mut self.panels[i];
            panel.set_time(seconds);
            panel.set_layer_transition("A", "B", transition, fraction).unwrap();
            let target = part(&self.frame, PANEL_X[i % 3], PANEL_Y[i / 3], PANEL_WIDTH as f32, PANEL_HEIGHT as f32, width, height);
            panel.render_with(scene, width, height, &SessionRenderOptions { include_background: true, target: Some(target), ..Default::default() });
        }
```

A transition is exact for opaque layers; a translucent incoming layer is composited over the outgoing one rather than mixed with it. A session holds one transition at a time, so the sample gives each panel a session of its own, and `clear_layer_transition` ends one. The fraction is the application's to compute from the frame's time. On a layer that also has a glow, the bloom is not drawn. The recipes are [Put bloom, vignette and tone curve on a layer as GPU passes, and animate a blur](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#put-bloom-vignette-and-tone-curve-on-a-layer-as-gpu-passes-and-animate-a-blur) and [Transition between two layers on the GPU: dissolve, wipe, slide, push, fade through a color](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md).

### Noise, randomness and particles

`NoiseShape::new(x, y, width, height, kind, seed, frequency, NoiseShapeOptions { fill, stops })?` computes noise per pixel on the GPU - grain, clouds, dissolve patterns, textured fills - mapped through color stops; `DrawingNoiseKind` is `Value`, `Gradient` or `Caustics`, the light net of a pool floor, and more octaves make a fractal. For noise that evolves, pass the time times a speed as `z`. From [noise.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/noise.rs):

```rust
        let noise = self.session.get_layer_mut("Noise").unwrap();
        noise.clear();
        noise.add_shape(NoiseShape::new(PANEL_X[0], PANEL_Y, PANEL, PANEL_HEIGHT, DrawingNoiseKind::Value, 11, 0.025, warm).unwrap());
        noise.add_shape(NoiseShape::new(PANEL_X[1], PANEL_Y, PANEL, PANEL_HEIGHT, DrawingNoiseKind::Gradient, 11, 0.025, cool).unwrap());
        noise.add_shape(NoiseShape::new(PANEL_X[2], PANEL_Y, PANEL, PANEL_HEIGHT, DrawingNoiseKind::Caustics, 7, s.get("frequency"), water).unwrap());
        noise.add_shape(NoiseShape::new(PANEL_X[3], PANEL_Y, PANEL, PANEL_HEIGHT, DrawingNoiseKind::Gradient, 5, 0.006, land).unwrap());
```

`DrawingRandom` (seeded) and `DrawingNoise` are pure functions of their seed and coordinates on the CPU, for placing things and for exact noise values; `DrawingNoise::fill` fills a CPU plane exactly but slowly, so draw noise with a `NoiseShape`. The GPU's value and gradient noise share the CPU's parameters and character but not its exact pattern for a seed; the `Caustics` kind is the same pattern on both.

A `DrawingParticleSystem` is data - a seed and emitters - and `get_particles(t)` is a pure function of the time, so frames can be drawn in any order. `session.draw_particles(&system, t, softness)` draws the particles of that time as soft discs, all in one instanced GPU draw. From [particles.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/particles.rs), a fountain:

```rust
        let mut fountain = DrawingParticleSystem::new(1);
        {
            let e = fountain.add_emitter(DrawingParticleEmitter::new());
            e.set_x(250.0);
            e.set_y(640.0);
            e.set_rate(90.0).unwrap();
            e.set_lifetime(2.2).unwrap();
            e.set_lifetime_variation(0.6).unwrap();
            e.set_direction(-90.0);
            e.set_spread(26.0);
            e.set_speed(330.0);
            e.set_speed_variation(60.0).unwrap();
            e.set_gravity_y(260.0);
            e.set_start_size(12.0);
            e.set_end_size(4.0);
            e.set_size_variation(0.3).unwrap();
            e.set_start_opacity(1.0);
            e.set_end_opacity(0.0);
            e.set_start_color(Color::from_rgb(140, 220, 255));
            e.set_end_color(Color::from_rgb(40, 90, 255));
        }
```

and each frame:

```rust
        self.session.set_time(seconds);
        self.session.get_layer_mut("Particles").unwrap().clear();
        self.session.set_active_layer("Particles");
        self.session.draw_particles(&self.fountain, seconds, None).unwrap();
        self.session.draw_particles(&self.fireworks, seconds, Some(0.6)).unwrap();
        self.session.draw_particles(&self.snow, seconds, Some(0.0)).unwrap();
        let count = |s: &DrawingParticleSystem| s.get_particles(seconds).map(|p| p.len()).unwrap_or(0);
```

`draw_particles` adds a new shape to the ACTIVE layer at every call, so set the layer first and clear it each frame. An emitter with a burst and a start time makes fireworks; one started before time 0 is already running when the scene starts. Motion blur by accumulation is drawn with the renderer's compositing - each of `DrawingMotionBlur`'s sub-frame times recorded in a group pushed with `Compose::Plus` at alpha 1/N. The recipes are [Draw evolving noise on the GPU with NoiseShape](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#draw-evolving-noise-on-the-gpu-with-noiseshape), [Place things with a seeded DrawingRandom and fill exact noise on the CPU](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#place-things-with-a-seeded-drawingrandom-and-fill-exact-noise-on-the-cpu), [Draw particle systems as pure functions of the time](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#draw-particle-systems-as-pure-functions-of-the-time) and [Average sub-frames for motion blur on the GPU through the VectorScene](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#average-sub-frames-for-motion-blur-on-the-gpu-through-the-vectorscene).

The crate also keeps CPU pixel planes - `DrawingPlane` and `DrawingPlaneImage`, with filters, blends, transitions and noise computed exactly on the one thread a browser gives a frontend. Use them for masks, data and small images that reach the screen through `ImageSource::from_plane_image`; for whole frames in real time use the GPU versions above.

## Text and captions

### A line of text: align, track and measure

`TextShape::new(text, x, y, size, &fonts, TextShapeOptions { .. })` draws one line: `(x, y)` is the anchor ON THE BASELINE and the size is the em size, both in calibrated units. The options carry `color`, `align` (`Left`, `Center`, `Right`), `tracking`, `family_name`, `kerning`, `missing_characters` and `rendering`. `session.draw_text` does the same on the active layer. From [text.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/text.rs):

```rust
        let tracking = (Easing::sine_in_out(0.5 - (0.5 * (2.0 * std::f64::consts::PI * seconds / 4.0).cos())) * 0.45) as f32;
        for (i, align) in [TextAlign::Left, TextAlign::Center, TextAlign::Right].into_iter().enumerate() {
            let baseline = 190.0 + (i as f32 * 110.0);
            let text = TextShape::new(SAMPLE, ANCHOR, baseline, 60.0, &fonts, TextShapeOptions { color: Some(INK), align, tracking, ..TextShapeOptions::default() }).unwrap();
            moving.add_shape(text.clone());

            // The measured advance width as a bracket, and the outline bounds as a box.
            let under = baseline + 16.0;
            let (left, w) = (text.left(), text.width());
            moving.add_shape(line(left, under, left + w, under, 2.0, ACCENT));
            moving.add_shape(line(left, under - 6.0, left, under, 2.0, ACCENT));
            moving.add_shape(line(left + w, under - 6.0, left + w, under, 2.0, ACCENT));
            let b = text.get_bounds();
            moving.add_shape(RectangleShape::new(b.x, b.y, b.width, b.height, RectangleShapeOptions { stroke_thickness: 1.0, color: Some(Color::from_rgba(120, 170, 255, 150)), ..Default::default() }).unwrap());
            label(moving, &fonts, &format!("width {w:.1}"), 1240.0, baseline, 13.0, DIM, TextAlign::Right);
        }
```

Without making a shape, the registry measures a string:

```rust
        // A row of sizes laid end to end: each placed with the width the registry measured for the one before.
        let mut x = 40.0;
        for size in [14.0f32, 22.0, 34.0, 52.0, 80.0] {
            let word = format!("{size:.0} px");
            label(moving, &fonts, &word, x, 640.0, size, INK, TextAlign::Left);
            x += fonts.measure_text(&word, size, &MeasureTextOptions::default()).unwrap() + 28.0;
        }
```

The advance width (`width()`) and the outline bounds (`get_bounds()`) are different boxes: the bounds hug the ink, while the width includes side bearings and tracking. Use the width to place the next word and the bounds to frame the ink. Shaping applies kerning, ligatures, contextual forms and marks; `TextAlign::Justify` is refused for a single line. The recipes are [Align, track and measure a line of text](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#align-track-and-measure-a-line-of-text) and [Show kerning on and off, and track text without losing kerning](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#show-kerning-on-and-off-and-track-text-without-losing-kerning).

### Variable fonts

A variable font's axis values are chosen when it is registered, and one registration is one instance. To use several weights, register the same bytes once per weight, each under its own family name - the loop in [Register fonts before anything draws text](#register-fonts-before-anything-draws-text) does it from this list in [text.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/text.rs):

```rust
/// The weights of the variable Roboto the page registers (main.rs), with their family names.
pub const VARIABLE_WEIGHTS: [(f32, &str); 5] = [(100.0, "Roboto wght 100"), (300.0, "Roboto wght 300"), (500.0, "Roboto wght 500"), (700.0, "Roboto wght 700"), (900.0, "Roboto wght 900")];
```

Text then picks an instance with `TextShapeOptions::family_name`. `fonts.get_variation_axes(Some(name))?` lists a font's axes (an empty list for a font that is not variable). An axis the font does not have, a value outside its range, or the same axis twice is refused with a message naming the font's real axes, and nothing is registered. Without a family-name override, every instance answers to the font's own family name and the first one registered wins. The recipe is [Show several weights of one variable font](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#show-several-weights-of-one-variable-font).

### Characters the font lacks

`TextShapeOptions::missing_characters` takes a `MissingCharacterMode`: `ShowTofu`, the default, always shows a visible box; `FontDefault` draws whatever the font's own `.notdef` glyph is; `Blank` leaves an empty advance. Whatever the mode, the text REPORTS what was missing - `missing_characters()` with each character and its UTF-8 byte offset, `has_missing_characters()`, and each cluster's `is_missing` - and `fonts.get_missing_characters(text, family)?` checks a string before any shape is made. From [missing.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/missing.rs):

```rust
                let shape = TextShape::new(text, x, y, SIZE, &fonts, TextShapeOptions { color: Some(INK), family_name: Some(family.to_string()), missing_characters: *mode, ..TextShapeOptions::default() }).unwrap();
```

```rust
                let report: Vec<String> = shape.missing_characters().iter().map(|m| format!("'{}' U+{:04X} at byte {}", m.character, m.character as u32, m.text_index)).collect();
                let report = if report.is_empty() { "nothing missing".to_string() } else { format!("missing: {}", report.join(", ")) };
```

Text positions everywhere in the crate are UTF-8 BYTE offsets into the Rust string. A line is shaped as one run in the direction of its first strong character: text written entirely right to left comes out in the right order, but a line that MIXES directions is not reordered. The recipe is [Choose what text shows for characters its font lacks, and read what was missing](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#choose-what-text-shows-for-characters-its-font-lacks-and-read-what-was-missing).

### Paragraphs: wrap, align and trim

A block of text is laid out once by `TextLayoutEngine::layout` (or `session.layout_text`) into a `TextLayoutResult` - lines, clusters, words and boxes - shared as an `Rc` by everything drawn from it, and a `TextBlockShape` places it at its top-left corner. `TextLayoutOptions` carries `max_width`, `align` (with `Justify` for blocks), `line_spacing` or `line_height`, `max_lines`, `max_height`, `vertical_align` and `trimming` with an ellipsis after the last character or word. From [paragraph.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/paragraph.rs), a box whose width animates, with two lines at most:

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        let box_width = (360.0 + ping_pong(seconds, 8.0) * 820.0) as f32;
        let box_height = 120.0;
        let options = TextLayoutOptions { max_width: Some(box_width), max_height: Some(box_height), max_lines: 2, trimming: TextTrimming::WordEllipsis, vertical_align: TextVerticalAlign::Center, align: TextAlign::Center, ..TextLayoutOptions::default() };
        let layout = self.session.layout_text(TRIMMED, 26.0, None, Some(&options)).unwrap();
        let fonts = self.fonts.clone();
        let moving = self.session.get_layer_mut("Box").unwrap();
        moving.clear();
        moving.add_shape(RectangleShape::new(40.0, 500.0, box_width, box_height, RectangleShapeOptions { stroke_thickness: 1.0, color: Some(Color::from_rgba(255, 255, 255, 14)), is_filled: true, corner_radius: 10.0 }).unwrap());
        moving.add_shape(RectangleShape::new(40.0, 500.0, box_width, box_height, RectangleShapeOptions { stroke_thickness: 1.5, color: Some(ACCENT), is_filled: false, corner_radius: 10.0 }).unwrap());
        let (lines, truncated) = (layout.line_count(), layout.is_truncated());
        moving.add_shape(TextBlockShape::new(layout, 40.0, 500.0, Some(INK)).unwrap());
        label(moving, &fonts, &format!("MaxWidth {box_width:.0}   lines {lines}   truncated {}", if truncated { "yes" } else { "no" }), 40.0, 650.0, 14.0, ACCENT, TextAlign::Left);
        self.session.set_time(seconds);
        self.session.render_with_background(scene, width, height);
    }
```

The layout is made fresh here because the box width changes every frame; text that does not change belongs in a layout made once. Line breaking is the crate's own rule set: the text breaks at its line breaks and, within a width, after spaces, after a hyphen inside a word, after a zero-width space and around CJK ideographs, and a word wider than the line breaks between characters. Each line answers `baseline()`, `left()`, `width()` and `top()`, so guides can be drawn from the metrics. Styled runs (`TextRunDescriptor`) give parts of a block their own family, size, tracking, color or fill. The recipes are [Lay out a paragraph: wrap, align and draw guides from line metrics](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#lay-out-a-paragraph-wrap-align-and-draw-guides-from-line-metrics) and [Limit text to a box with an ellipsis and vertical centering](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md).

### Outlined and gradient-filled text

`TextBlockShape::with_stroke(layout, x, y, stroke_style, TextBlockStrokeOptions { stroke_color, fill_color, fill })` outlines a block, with or without a fill, and `set_stroke_placement(TextStrokePlacement::Outside)` puts the stroke outside the glyphs. From [outlined_text.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/outlined_text.rs):

```rust
        let outline = session.layout_text("OUTLINE", 100.0, None, None).unwrap();
        let mut stroked = TextBlockShape::with_stroke(outline, 40.0, 136.0, Some(style(5.0)), TextBlockStrokeOptions { stroke_color: Some(INK), ..TextBlockStrokeOptions::default() }).unwrap();
        stroked.set_stroke_placement(TextStrokePlacement::Outside);
        session.draw_shape(stroked);
        let gradient = session.layout_text("Gradient", 100.0, None, None).unwrap();
        let fill = LinearGradientFill::from_colors(PointF::new(680.0, 150.0), PointF::new(1120.0, 250.0), Color::from_rgb(255, 176, 72), Color::from_rgb(236, 90, 160)).unwrap();
        let round = PathStrokeStyle::new(8.0, PathStrokeStyleOptions { cap: PathStrokeCap::Round, join: PathStrokeJoin::Round, ..PathStrokeStyleOptions::default() }).unwrap();
        let mut filled = TextBlockShape::with_stroke(gradient, 680.0, 136.0, Some(round), TextBlockStrokeOptions { stroke_color: Some(Color::from_rgb(250, 240, 255)), fill_color: None, fill: Some(fill.into()) }).unwrap();
        filled.set_stroke_placement(TextStrokePlacement::Outside);
        session.draw_shape(filled);
```

`block.set_merge_overlaps(true)` merges each glyph's overlapping contours before it is filled and outlined, for clean outlines; switch it on when the page loads, not in a frame. The recipes are [Outline text with clean contours by merging glyph overlaps](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#outline-text-with-clean-contours-by-merging-glyph-overlaps) and [Outline text outside the glyphs, and fill it with a gradient](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#outline-text-outside-the-glyphs-and-fill-it-with-a-gradient).

### Reveals: typewriter and soft fades

A block's REVEAL shows its first units - characters, words or lines - by a count or a fraction, with an optional soft edge. Bind `RevealCount` or `RevealFraction` to a float track and the reveal follows the time. From [typewriter.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/typewriter.rs), one more character every 1/24 s, with a caret made for each moment from the same track:

```rust
        let column = |spacing: f32| TextLayoutOptions { max_width: Some(560.0), line_spacing: spacing, ..TextLayoutOptions::default() };
        // The typewriter: one more character every 1/24 s, and a caret after the last one shown.
        let typed_layout = session.layout_text(TYPED, 30.0, None, Some(&column(1.2))).unwrap();
        let typed = session.draw_text_block(typed_layout.clone(), 40.0, 150.0, Some(INK)).unwrap();
        let n = typed_layout.cluster_count();
        let typing = floats(&[(0.3, 0.0, L), (0.3 + n as f64 / 24.0, n as f32, L)]);
        session.animations_mut().bind(typed, AnimatedProperty::RevealCount, typing.clone()).unwrap();
        let caret_layout: Rc<TextLayoutResult> = typed_layout;
        session.draw_shape(AnimatedShape::new(move |t| caret(&caret_layout, typing.evaluate(t).unwrap_or(0.0), t), 0.0));
```

Words fading in, each over the ones before it:

```rust
        // Words fading in.
        let faded_layout = session.layout_text(FADED, 30.0, None, Some(&column(1.2))).unwrap();
        let mut faded = TextBlockShape::new(faded_layout, 680.0, 150.0, Some(Color::from_rgb(140, 200, 255))).unwrap();
        faded.set_reveal_unit(TextUnit::Word);
        faded.set_reveal_softness(2.0).unwrap();
        let faded = session.draw_shape(faded);
        session.animations_mut().bind(faded, AnimatedProperty::RevealFraction, floats(&[(0.5, 0.0, L), (4.5, 1.0, EasingKind::SineInOut)])).unwrap();
```

Spaces are clusters too and take their turn in the count. A partly shown cluster is drawn with its paint's alpha multiplied, with no offscreen layer per glyph. The recipes are [Type text out one character at a time with a caret](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#type-text-out-one-character-at-a-time-with-a-caret) and [Fade words in with a soft reveal](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#fade-words-in-with-a-soft-reveal).

### Staggers

A block splits into PIECES - characters, words or lines, each a block of its own over the same layout - with `create_piece_group`. Take the children's ids before drawing the group, then `bind_stagger` binds each piece's opacity, position, scale and rotation, each starting a little after the one before. From [typewriter.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/typewriter.rs):

```rust
        // Words as pieces, each rising and growing into place.
        let staggered_layout = session.layout_text(STAGGERED, 40.0, None, Some(&column(1.15))).unwrap();
        let words = TextBlockShape::new(staggered_layout, 40.0, 440.0, Some(ACCENT)).unwrap().create_piece_group(TextUnit::Word);
        let word_ids: Vec<_> = words.get_children().iter().map(|c| c.id()).collect();
        session.draw_shape(words);
        let rise = StaggerOptions { start_time: 1.0, interval: 0.18, duration: 0.7, easing: EasingKind::BackOut, from_offset: PointF::new(0.0, 40.0), from_scale: 0.4, ..StaggerOptions::default() };
        session.animations_mut().bind_stagger(&word_ids, Some(&rise)).unwrap();
```

`StaggerOrder` (`Forward`, `Reverse`, `CenterOut`) chooses the order, and the options are checked before anything is bound. `StaggerTracks::create` and `state_at(t)` give the same values without a session. Pieces can also travel a path - see [Rolling and trains](#rolling-and-trains). The recipe is [Stagger words or lines into place](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#stagger-words-or-lines-into-place).

### Captions from SRT and WebVTT

`CaptionTrack::parse` reads SRT or WebVTT text: tags are removed, character references decoded, WebVTT's NOTE, STYLE and REGION blocks skipped, and `align:`, `line:N%` and `position:N%` applied. The crate reads no files, so fetch the caption text from the backend - or carry it in the frontend - and parse it. `session.draw_captions(track, layout, style)?` then shows the cues active at the session's time - wrapped, on a rounded box, stacked when they overlap - as one animated shape on the active layer. From the AGENT-README:

```rust
let track = CaptionTrack::parse_srt(&srt)?;   // text fetched from the backend
session.draw_captions(track, None, Some(CaptionStyle { size: 32.0,
    ..Default::default() }))?;               // AGAINST THE FRAME (default)
```

Captions sit against the frame by default, kept `CaptionStyle::margin` (in text sizes) from its edges. To place them inside a safe-area guide instead - a preview of a video meant for a platform with unsafe areas - opt in with a `CaptionPlacement`. From [captions.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/captions.rs):

```rust
        session.add_layer("Captions", INK);
        let track = CaptionTrack::parse_srt(&backend_captions()).unwrap_or_else(|_| CaptionTrack::parse_srt("").unwrap());
        let style = CaptionStyle { size: 32.0, ..CaptionStyle::default() };
        let placement = CaptionPlacement::from_guide(frame, &guide, DrawingLayoutGuideOptions::default()).unwrap();
        let presenter = CaptionPresenter::new(track, fonts, DrawingLayout::new(frame).unwrap(), Some(style)).unwrap().with_placement(placement);
        let shown = session.draw_captions_with(presenter);
        if let Some(e) = session.find_element_mut(shown) {
            e.set_is_safe_area_checked(true);
        }
```

Notice that a parse failure falls back to an empty track, so a bad file shows no captions rather than failing the page. A `CaptionPresenter` also answers which captions are placed at any time (`get_placed_captions_at`). The recipe is [Burn captions from an SRT file into the frame](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md#burn-captions-from-an-srt-file-into-the-frame).

## Cameras, masks, visibility and safe areas

### A camera with parallax

`session.set_camera(Some(DrawingCamera::new()))` gives a session a camera, and tracks bind to it with `BindingTarget::Camera`: `Position` pans, `Scale` zooms and `Rotation` rolls. Each layer follows the camera by its parallax, `layer.set_parallax(p)`: 1 moves with the scene, 0 is fixed to the frame - a title, a HUD - and in between moves less, pan and roll times `p` and zoom to the power `p`. From [camera.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/camera.rs):

```rust
        add_header(&mut session, TITLE, DESCRIPTION, true);
        session.get_layer_mut("Header").unwrap().set_parallax(0.0).unwrap();
        let hud = session.add_layer("Hud", ACCENT);
        hud.set_parallax(0.0).unwrap();
        hud.add_shape(fill_rect(0.0, 664.0, FRAME_WIDTH as f32, 56.0, Some(Color::from_rgba(12, 14, 34, 200)), 0.0));
        hud.add_shape(line(630.0, 360.0, 650.0, 360.0, 1.5, Some(Color::from_rgba(255, 176, 72, 160))));
        hud.add_shape(line(640.0, 350.0, 640.0, 370.0, 1.5, Some(Color::from_rgba(255, 176, 72, 160))));
        session.add_layer("Readout", INK).set_parallax(0.0).unwrap();
        session.set_camera(Some(DrawingCamera::new()));
        let mut a = session.animations_mut();
        a.bind(BindingTarget::Camera, AnimatedProperty::Position, points(&[(0.0, -300.0, 0.0, L), (4.5, 500.0, 0.0, EasingKind::SineInOut), (8.0, -100.0, 0.0, EasingKind::SineInOut)])).unwrap();
        a.bind(BindingTarget::Camera, AnimatedProperty::Scale, floats(&[(0.0, 1.0, L), (3.0, 1.0, L), (5.0, 1.7, EasingKind::CubicInOut), (7.5, 1.0, EasingKind::CubicInOut)])).unwrap();
        a.bind(BindingTarget::Camera, AnimatedProperty::Rotation, floats(&[(0.0, 0.0, L), (4.0, 6.0, EasingKind::SineInOut), (8.0, -2.0, EasingKind::SineInOut)])).unwrap();
```

After `set_time`, `session.camera()` reads the current pan, zoom and roll. Every layer the camera must not move needs parallax 0, the header included, and layers that move with the scene should be drawn wider than the frame, or a pan shows their edges. Effects follow the camera's zoom, and a combined binding can add a shake on top of a camera move. The recipes are [Move a camera over layers with parallax, keeping a HUD fixed to the frame](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md#move-a-camera-over-layers-with-parallax-keeping-a-hud-fixed-to-the-frame) and [Zoom and roll a camera while header layers stay still](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md#zoom-and-roll-a-camera-while-header-layers-stay-still).

### Clips, masks and mattes

`DrawingMask::inside(path)`, `DrawingMask::outside(path)` and `DrawingMask::from_layer(name, invert)` go on a layer (`layer.set_mask`) or a group (`group.set_mask`); to mask one element, put it in a group. A mask is in the SAME coordinates as what it masks, so a group's mask turns with the group, while a still outer group keeps its mask still around content that turns inside it. The content is drawn whole first and the mask multiplies its coverage once, so overlapping elements show no seam. From [clip_mask.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/clip_mask.rs), a card with a keyhole cut through it, and stripes shown only through a hidden matte layer's text:

```rust
        let keyhole = PathGeometryBuilder::new().add_circle(PointF::new(640.0, 210.0), 48.0).add_polygon(&[PointF::new(615.0, 230.0), PointF::new(665.0, 230.0), PointF::new(690.0, 330.0), PointF::new(590.0, 330.0)], true).build();
        card.set_mask(Some(DrawingMask::outside(keyhole)));
        card.set_effects(Some(DrawingEffects::drop_shadow(PointF::new(0.0, 0.0), 10.0, Color::from_rgba(0, 0, 0, 200)).unwrap()));
```

```rust
        // A layer matte: moving stripes shown only where the hidden matte layer's text is.
        let matte = session.add_layer("Matte", Color::WHITE);
        matte.set_is_visible(false);
        matte.add_shape(codebrix_webgpu_animation::shapes::TextShape::new("MATTE", 340.0, 625.0, 165.0, fonts, TextShapeOptions { align: TextAlign::Center, ..TextShapeOptions::default() }).unwrap());
        session.add_layer("Stripes", INK);
        session.draw_shape(RectangleShape::with_fill(40.0, 440.0, 600.0, 230.0, LinearGradientFill::from_colors(PointF::new(40.0, 0.0), PointF::new(640.0, 0.0), Color::from_rgb(255, 120, 80), Color::from_rgb(120, 120, 255)).unwrap().into(), 0.0).unwrap());
        let mut moving = DrawingGroup::new(Some(Color::from_rgba(255, 255, 255, 110)));
        for i in 0..30 {
            moving.add(LineShape::new(-200.0 + i as f32 * 40.0, 680.0, -60.0 + i as f32 * 40.0, 430.0, LineShapeOptions { stroke_thickness: 12.0, color: None }).unwrap());
        }
        let moving = session.draw_shape(moving);
        session.animations_mut().bind(moving, AnimatedProperty::Position, points(&[(0.0, 0.0, 0.0, L), (8.0, 160.0, 0.0, L)])).unwrap();
        session.get_layer_mut("Stripes").unwrap().set_mask(Some(DrawingMask::from_layer("Matte", false)));
```

A matte names a layer OF THE SAME SESSION, and a hidden matte layer still masks. A name the session does not have covers nothing and is reported once: read `session.take_reports()` after drawing and show or log the messages beside the device's errors. `DrawingMask::from_plane(&plane, destination, invert)?` masks by a CPU plane's values instead. A mask "inside a path" is a stencil clip and nearly free; an outside mask, a matte or a plane mask costs two offscreen levels. The recipes are [Clip a turning group to a still panel and fade an element in with a time window](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md#clip-a-turning-group-to-a-still-panel-and-fade-an-element-in-with-a-time-window) and [Mask a group, a layer, and a layer through another layer's matte](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md#mask-a-group-a-layer-and-a-layer-through-another-layers-matte).

### Masks that move every frame

Replace a layer's mask each frame to move it - a spotlight - or redraw a matte layer each frame for a dissolve. From [clip_mask.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/clip_mask.rs):

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        self.session.set_time(seconds);
        let angle = seconds * std::f64::consts::PI * 2.0 / 4.0;
        let light = PointF::new(1050.0 + (120.0 * angle.cos()) as f32, 260.0 + (70.0 * (angle * 2.0).sin()) as f32);
        self.session.get_layer_mut("Spotlight").unwrap().set_mask(Some(DrawingMask::inside(PathGeometry::circle(light, 85.0))));
        let sweep = ping_pong(seconds, 8.0);
        let threshold = sweep * sweep * 1.25 - 0.15;
        let matte = self.session.get_layer_mut("Dissolve matte").unwrap();
        matte.clear();
        matte.add_shape(ImageShape::new(self.noise.mask(threshold), DISSOLVE_AREA, ImageShapeOptions { sampling: ImageSampling::Linear, ..ImageShapeOptions::default() }).unwrap());
        self.session.render_with_background(scene, width, height);
    }
```

Each `mask(threshold)` call is a new picture and so a new upload; keep such a matte small and let linear sampling stretch it over the area. The recipe is [Move a mask every frame: a spotlight and a dissolve](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md#move-a-mask-every-frame-a-spotlight-and-a-dissolve).

### Layer visibility

A bool track bound to a layer's `IsVisible` shows the layer while true and skips it while false, switching exactly at its keys. A hidden layer is not drawn and not checked for safe areas, but its bindings still apply. From [layer_visibility.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/layer_visibility.rs):

```rust
fn bools(keys: &[(f64, bool)]) -> BoolTrack {
    let keys: Vec<(f64, bool, EasingKind)> = keys.iter().map(|(t, v)| (*t, *v, L)).collect();
    BoolTrack::from_keys(&keys).unwrap()
}
```

```rust
            session.animations_mut().bind(BindingTarget::layer(&name), AnimatedProperty::IsVisible, bools(&[(0.0, false), (0.5 + i as f64 * 0.6, true), (5.6 + (4 - i) as f64 * 0.3, false)])).unwrap();
```

`BoundTrack::bool_fn(|t| t < 2.0)` binds visibility as a function of the time without keys, and `get_layer(name).is_visible()` reads the state back. The recipes are [Switch layers on and off with bool tracks](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#switch-layers-on-and-off-with-bool-tracks) and [Mask with a matte layer that stays hidden](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#mask-with-a-matte-layer-that-stays-hidden).

### Safe areas for frames that become video

When an animation will be rendered to video for a platform whose interface covers parts of the frame, safe-area guides preview the unsafe zones and list the elements that stray into them. `SafeAreaGuides` holds presets for short-video ads and posts, broadcast title-safe and action-safe areas and end screens; `SafeAreaGuide::new` makes your own and `SafeAreaGuide::combine` joins several. Layers whose elements must stay safe are marked with `set_is_safe_area_checked(true)`. From [safe_areas.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/safe_areas.rs):

```rust
        let portrait_guides = vec![
            SafeAreaGuides::instagram_reels_ad(),
            SafeAreaGuides::facebook_stories_ad(),
            SafeAreaGuides::youtube_shorts_ad(),
            SafeAreaGuides::tiktok(),
            SafeAreaGuides::ordinary_portrait_post(),
            SafeAreaGuides::instagram_profile_grid(),
            SafeAreaGuides::instagram_feed_preview(),
            SafeAreaGuide::combine("All portrait ad zones", &[SafeAreaGuides::instagram_reels_ad(), SafeAreaGuides::youtube_shorts_ad(), SafeAreaGuides::tiktok()]).unwrap(),
        ];
        let landscape_guides = vec![SafeAreaGuides::broadcast_title_safe(), SafeAreaGuides::broadcast_action_safe(), SafeAreaGuides::youtube_end_screen()];
```

Each frame, an overlay draws the guide and a check lists the findings:

```rust
        let mut phone_overlay = SafeAreaOverlay::new(portrait_guide.clone());
        phone_overlay.set_opacity(tint).unwrap();
        self.portrait.set_safe_area_overlay(Some(phone_overlay));
        self.frame.get_layer_mut("Notes").unwrap().clear();
        let portrait_findings = self.portrait.check_safe_area(&portrait_guide, Some((1080, 1920)), SafeAreaCheckOptions::default());
```

A `SafeAreaFinding` names the element by id, the zone and, for a combined guide, the part guide; `find_element` turns the id back into the shape to describe it. A guide with a time rule - an end screen - applies only near the end of a video of a given duration, set with `overlay.duration` and `SafeAreaCheckOptions::duration`. The overlay is a preview aid drawn live, after the layers and before the debug overlay, and is never faded with the session. `DrawingLayout::from_guide(size, Some(&guide), options)?` places elements against a guide's safe rectangle (`place_at(LayoutAnchor::CENTER, LayoutReference::SafeArea, 0.0, 0.0)`), so one scene description lays out for several frame shapes. The recipes are [Preview safe-area guides over a frame and list what reaches into the unsafe zones](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md#preview-safe-area-guides-over-a-frame-and-list-what-reaches-into-the-unsafe-zones) and [Lay out one scene description for several frame shapes against a safe area](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md#lay-out-one-scene-description-for-several-frame-shapes-against-a-safe-area).

## Pictures and sprite sheets

### Three ways to supply a picture

An `ImageSource` is a copy of straight-alpha RGBA pixels, sRGB-encoded, rows top to bottom. The crate decodes only PNG and JPEG files itself, so a picture reaches it one of three ways:

| Way | Call | When |
| --- | --- | --- |
| Decoded on the backend | Backend: `PicturePixelsWriter.Write(rgba, width, height)`; frontend: `ImageSource::from_picture_pixels(&bytes)?` | Any format the backend can read, or to spare the browser the decoding |
| A PNG or JPEG file decoded in the browser | `ImageSource::from_png(&bytes)?`, `ImageSource::from_jpeg(&bytes)?` | The file as it is, served by the backend or carried in the frontend |
| Made in the frontend | `ImageSource::from_rgba(&rgba, w, h)?`, `ImageSource::from_plane_image(&image)?` | Pixels the application computes |

On the backend, the Animation package's .NET writer - namespace `CodeBrix.WebPlatform.WebGpu.Animation.Pictures` - writes the picture-pixels form: "CBPX", a major and a minor version, the width, the height, then the RGBA bytes. The package's .NET side has no imaging dependency; the backend decodes with a library of its own, which in GraphicsDemo is [CodeBrix.Imaging](../../libraries/CodeBrix.Imaging.md). From [PicturePixels.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Assets/PicturePixels.cs):

```csharp
    public PicturePixels(string name, byte[] rgba, int width, int height)
    {
        ArgumentNullException.ThrowIfNull(name);
        ArgumentNullException.ThrowIfNull(rgba);
        if (width < 1 || height < 1 || rgba.Length != checked(width * height * 4))
        {
            throw new ArgumentException("The pixels must be width x height x 4 bytes of RGBA for a picture of at least 1 x 1.", nameof(rgba));
        }
        Name = name;
        Width = width;
        Height = height;
        byte[] bytes = PicturePixelsWriter.Write(rgba, width, height);
        Bytes = bytes;
        ETag = "\"" + Convert.ToHexStringLower(SHA256.HashData(bytes)) + "\"";
    }
```

A `[WireFile]` action sends it, from [PicturesController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Api/Controllers/PicturesController.cs):

```csharp
    /// <returns>The pixels (application/octet-stream), or 304 when the caller's copy is current.</returns>
    [HttpGet("cube-pets-colormap.rgba")]
    [WireFile]
    public IActionResult CubePetsColormap() => Send(library.CubePetsColormap);
```

```csharp
    private IActionResult Send(PicturePixels picture)
    {
        Response.Headers.CacheControl = ModelsController.BlobCacheControl;
        return File(picture.Bytes, PictureLibrary.PixelContentType, null, new EntityTagHeaderValue(picture.ETag));
    }
```

and the frontend fetches it through the generated call, in [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/main.rs):

```rust
    // The picture the backend decoded (pixels: width, height, RGBA) - for the "images" scene.
    let pixels = pictures::cube_pets_colormap_bytes().await.map_err(|e| format!("The picture could not be read from the backend: {}", e.message()))?;
    set_backend_picture(from_pixel_form(&pixels)?);
```

where `from_pixel_form` wraps `ImageSource::from_picture_pixels(bytes)`. Answer picture requests with an entity tag and `Cache-Control: public, no-cache`, so a reload revalidates instead of downloading again, and keep the bytes for the life of the page. JPEG decoding does not apply the EXIF orientation - a phone photo that relies on the tag to stand upright is drawn on its side - and neither decoder applies an ICC profile. Both refuse pictures larger than 8192 x 8192. [07 - Files, downloads and generated documents](../07-files-downloads-and-generated-documents.md) covers file answers and entity tags; the recipes are [Turn the backend's picture-pixels form into an ImageSource](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md#turn-the-backends-picture-pixels-form-into-an-imagesource) and [Draw one picture three ways: backend pixels, a PNG file and a JPEG file](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md#draw-one-picture-three-ways-backend-pixels-a-png-file-and-a-jpeg-file).

### Drawing and animating pictures

`session.draw_image(&src, destination, sampling)?` and `ImageShape::new(src, destination, ImageShapeOptions { source_rectangle, sampling, tint })?` STRETCH the picture - or a source rectangle of it, in its own pixels - into the destination; there are no fit or alignment modes, so give a destination of the picture's aspect to keep it. `ImageSampling::Linear` is the default; `ImageSampling::Nearest` keeps pixel art sharp. A picture takes every element property - transform, opacity, time window, groups, effects - and `Tint`, a color track that multiplies its channels. From [images.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/images.rs):

```rust
        session.add_layer("Pictures", INK);
        let turning = session.draw_image(&landscape, RectangleF::new(60.0, 140.0, PICTURE_WIDTH, PICTURE_HEIGHT), ImageSampling::Linear).unwrap();
        let mut a = session.animations_mut();
        a.bind(turning, AnimatedProperty::Anchor, points(&[(0.0, 220.0, 240.0, L)])).unwrap();
        a.bind(turning, AnimatedProperty::Rotation, floats(&[(0.0, -12.0, L), (4.0, 12.0, EasingKind::SineInOut), (8.0, -12.0, EasingKind::SineInOut)])).unwrap();
        a.bind(turning, AnimatedProperty::Scale, floats(&[(0.0, 0.8, L), (4.0, 0.95, EasingKind::SineInOut), (8.0, 0.8, EasingKind::SineInOut)])).unwrap();
        a.bind(turning, AnimatedProperty::Opacity, floats(&[(0.0, 1.0, L), (2.0, 0.35, EasingKind::SineInOut), (4.0, 1.0, EasingKind::SineInOut)]).with_loop_mode(TrackLoopMode::Loop)).unwrap();
```

```rust
        let tinted = session.draw_image(&landscape, RectangleF::new(900.0, 140.0, PICTURE_WIDTH, PICTURE_HEIGHT), ImageSampling::Linear).unwrap();
        let tints = ColorTrack::from_keys(&[(0.0, Color::WHITE, L), (2.5, Color::from_rgb(255, 170, 110), EasingKind::SineInOut), (5.0, Color::from_rgb(70, 90, 170), EasingKind::SineInOut), (8.0, Color::WHITE, EasingKind::SineInOut)]).unwrap();
        session.animations_mut().bind(tinted, AnimatedProperty::Tint, tints).unwrap();
```

A clone of an `ImageSource` is the SAME picture: its pixels are kept once and uploaded to the GPU once. The GPU's textures are swept every frame by one rule with a byte budget - a picture not drawn for a while goes - so a scene that makes a new picture every frame holds only a few dead textures, but each new picture is still a whole upload: reuse the `ImageSource` while its pixels stay the same. For pixels that change in place, `LivePicture::new(w, h)?` takes `write` and `write_region`, and its `image_source()` stand-in draws from one texture into which only the written regions are sent. The recipes are [Animate a picture's transform, opacity and tint with tracks](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md#animate-a-pictures-transform-opacity-and-tint-with-tracks), [Draw pixel art sharp with nearest sampling](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md#draw-pixel-art-sharp-with-nearest-sampling), [Paint a picture in code and make it an ImageSource](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md#paint-a-picture-in-code-and-make-it-an-imagesource) and [Fill a picture per pixel on the CPU and let the GPU stretch it](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md#fill-a-picture-per-pixel-on-the-cpu-and-let-the-gpu-stretch-it).

### Sprite sheets played by time

`SpriteSheet::from_grid(&image, columns, rows, frame_count)?` cuts a picture into cells, COPYING each so cells never bleed into each other. `session.draw_sprite(&sheet, destination, SpriteShapeOptions { frames_per_second, playback, sampling })?` plays it, and the frame shown is a function of the session time, so seeking and pausing need no extra state. From [sprites.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/sprites.rs):

```rust
        let timed = |fps: f64, playback: SpritePlayback| SpriteShapeOptions { frames_per_second: fps, playback, sampling: ImageSampling::Linear };
        session.draw_sprite(&balls, RectangleF::new(30.0, 320.0, 200.0, 200.0), timed(12.0, SpritePlayback::Loop)).unwrap();
        session.draw_sprite(&balls, RectangleF::new(245.0, 320.0, 200.0, 200.0), timed(12.0, SpritePlayback::PingPong)).unwrap();
        let mut hold = SpriteShape::new(balls.clone(), RectangleF::new(460.0, 320.0, 200.0, 200.0), timed(6.0, SpritePlayback::Hold)).unwrap();
        hold.set_playback_start_time(2.0).unwrap();
        session.draw_shape(hold);
        let stepped = session.draw_sprite(&balls, RectangleF::new(675.0, 320.0, 200.0, 200.0), SpriteShapeOptions::default()).unwrap();
        session.animations_mut().bind(stepped, AnimatedProperty::FrameIndex, floats(&[(0.0, 0.0, L), (4.0, 7.99, EasingKind::SineInOut), (8.0, 0.0, EasingKind::SineInOut)])).unwrap();
```

`SpritePlayback::Hold` waits until the playback start time, plays once and stays on the last frame. Binding `FrameIndex` steps a sprite by hand; the value is rounded down, so a track that should reach the eighth cell without wrapping ends at 7.99. `with_frame_index(n)` offsets the cell the timing starts from, and `with_tint` tints the sprite. The recipes are [Cut a sprite sheet and play it by time](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md#cut-a-sprite-sheet-and-play-it-by-time) and [Mark a sprite's current frame with an animated shape](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md#mark-a-sprites-current-frame-with-an-animated-shape).

## Motion along paths and formations

### Following a path

`session.animations_mut().bind_along_path(id, &path, progress_track, PathTravelOptions { .. })?` places an element's ANCHOR on the path at the progress fraction - draw the element around (0, 0) - turned to face along the path when `orient_to_path` is true. From [motion_path.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/motion_path.rs), a ball whose track jumps from 1 back to 0 to keep going round, and a dart turned along the figure eight built in [Paths: parse, build and measure](#paths-parse-build-and-measure):

```rust
        let dart_progress = floats(&[(0.0, 0.0, L), (4.0, 1.0, L)]).with_loop_mode(TrackLoopMode::Loop);
        let ball = session.draw_circle(0.0, 0.0, 11.0, None, Some(Color::from_rgb(120, 180, 255)), true).unwrap();
        let mut ball_track = FloatTrack::new();
        ball_track.add(0.0, 0.5, L).unwrap();
        ball_track.add(2.0, 1.0, L).unwrap();
        ball_track.add(2.0, 0.0, L).unwrap();
        ball_track.add(4.0, 0.5, L).unwrap();
        session.animations_mut().bind_along_path(ball, &eight, ball_track.with_loop_mode(TrackLoopMode::Loop), PathTravelOptions::default()).unwrap();
        let dart = session.draw_shape(polygon(&[p(24.0, 0.0), p(-14.0, -13.0), p(-6.0, 0.0), p(-14.0, 13.0)], Some(ACCENT)));
        session.find_element_mut(dart).unwrap().set_effects(Some(DrawingEffects::drop_shadow(PointF::new(6.0, 8.0), 6.0, Color::from_rgba(0, 0, 0, 150)).unwrap()));
        session.animations_mut().bind_along_path(dart, &eight, dart_progress.clone(), PathTravelOptions { orient_to_path: true, ..PathTravelOptions::default() }).unwrap();
```

Reading the same path with the same track gives the direction of travel and the distance covered, for a read-out or another effect:

```rust
        self.session.set_time(seconds);
        // The tangent at the dart, read from the same path and progress the binding uses.
        let point = self.eight.get_point_at(self.dart_progress.evaluate(seconds).unwrap_or(0.0));
        let length = self.eight.get_length();
```

Two keys at the same time make a jump with no visible backwards sweep. The dart points along +x, which `orient_to_path` turns along the tangent; `PathTravelOptions` also has `rotation_offset`. The recipe is [Move elements along a path and read the tangent back](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md#move-elements-along-a-path-and-read-the-tangent-back).

### Rolling and trains

`PathTravelOptions` also carries `roll_radius` (the element ROLLS like a wheel; negative rolls the other way), `extend_beyond_ends` (a progress outside 0..1 carries it straight past the ends - an overshoot that settles) and `upright_at_progress`. Build it with `..PathTravelOptions::default()`, because the upright default is 1, not 0. From [rolling_text.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/rolling_text.rs), a wheel drawn round its hub at (0, 0):

```rust
        let wheel = session.add_layer("Riders", INK).add_element(wheel);
        let wheel_progress = floats(&[(0.4, 0.0, L), (7.4, 1.0, EasingKind::SineInOut)]);
        session.animations_mut().bind_along_path(wheel, &hills, wheel_progress.clone(), PathTravelOptions { orient_to_path: true, roll_radius: WHEEL_RADIUS, upright_at_progress: UPRIGHT, ..PathTravelOptions::default() }).unwrap();
```

`bind_train_along_path(&ids, &path, progress, PathTrainOptions)?` sends several elements along ONE path as a train, with order, stagger, spacing, rolling, scale and opacity along the path, and settling in place; the elements must be on a layer before binding. Text pieces travel the same way with `bind_text_along_path`, which adds the pieces to the layer it names - here letters that arrive from off the left edge and settle into a word:

```rust
        let options = PathTrainOptions {
            order: StaggerOrder::Reverse,
            stagger: 0.07,
            spacing: 80.0,
            spacing_scale: Some(floats(&[(0.0, 1.0, L), (2.6, 1.0, L), (4.8, 0.0, EasingKind::SineInOut)])),
            roll_on_baseline: true,
            extend_beyond_ends: true,
            ..PathTrainOptions::default()
        };
        session.animations_mut().bind_text_along_path(&block, TextUnit::Character, "Letters", &route, progress, options).unwrap();
```

White-space pieces are left out of the train, and the named layer must exist before the call. A still line of text set along a path is `layout.get_outline_along_path(&path, start_distance, ..)?`. The recipes are [Set a line of text along a path and slide it](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#set-a-line-of-text-along-a-path-and-slide-it), [Send text along a path as a train of letters that settles in place](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#send-text-along-a-path-as-a-train-of-letters-that-settles-in-place), [Roll a wheel over hills along a path](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#roll-a-wheel-over-hills-along-a-path) and [Draw text on by tracing its outlines, then fill it](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#draw-text-on-by-tracing-its-outlines-then-fill-it).

### Combined bindings

`bind_with_mode(target, property, track, mode)?` combines motions: `BindingMode::Add` adds to whatever the other bindings set - a sway on top of a turn, a shake on top of a path - `Multiply` multiplies by it - a pulse on top of a scale - and `Replace` is the plain bind. Rotation, Scale, ScaleX, ScaleY, Opacity and Position combine on elements and layers, and Rotation, Scale and Position on the camera. From [additive.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/additive.rs), the functions of time:

```rust
/// A quick flutter that swells and fades twice over the scene.
fn flutter(t: f64) -> f32 {
    (7.0 * (2.0 * PI * 3.2 * t).sin() * (PI * t / 4.0).sin().powi(2)) as f32
}

/// A heartbeat-like pulse about 1.
fn pulse(t: f64) -> f32 {
    (1.0 + 0.16 * (2.0 * PI * 1.5 * t).sin()) as f32
}
```

and a pendulum whose swing track is replaced and whose flutter is added on top:

```rust
        let swinging = session.get_layer_mut("Things").unwrap().add_element(pendulum(INK, ACCENT));
        session.animations_mut().bind_with_mode(swinging, AnimatedProperty::Rotation, BoundTrack::float_fn(flutter), BindingMode::Add).unwrap();
        session.animations_mut().bind(swinging, AnimatedProperty::Rotation, swing.clone()).unwrap();
```

The order does not depend on the order the bindings were made in: once a combining binding exists, the property is put back to its resting value, then the `Replace` bindings apply, then every `Multiply`, then every `Add`. A camera zoom the combination makes 0 or negative is refused by the camera, which keeps its last zoom. The recipes are [Add and multiply motions with combining bindings](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#add-and-multiply-motions-with-combining-bindings) and [Scale or rotate about a chosen point with a transform anchor](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#scale-or-rotate-about-a-chosen-point-with-a-transform-anchor).

### Formations

Many objects filling a shape and arriving over time are a FORMATION, all functions of the time. `FormationTargets::fill_geometry(&shape, options)?` places targets on a jittered hexagonal grid ranked by an arrival order (`RandomArrivalOrder`, `CenterOutArrivalOrder`, `DirectionalArrivalOrder`, `HeapArrivalOrder`, `CustomArrivalOrder`, or a type of your own); an `ArrivalSchedule` says when each arrives; an arrival path (`StraightArrival`, `CurvedArrival`, `SpiralArrival`, `SwayingFallArrival`) says how. `bind_formation` then puts resting elements on one layer, shown from their arrival, and travelers on another, posed by one binding. Adapted from [formation_spiral.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#fill-a-shape-with-dots-that-spiral-in-on-a-schedule), dots that spiral into the outline of a word:

```rust
        let layout = session.layout_text(WORD, 300.0, None, None).unwrap();
        let left = (FRAME_WIDTH as f32 - layout.width()) / 2.0;
        let outline = layout.get_outline_at(left, 150.0);
        session.draw_shape(PathShape::new(outline.clone(), ShapeOptions { stroke_thickness: 1.0, color: Some(Color::from_rgba(132, 138, 164, 60)), is_filled: false }).unwrap());
        let targets = FormationTargets::fill_geometry(&outline, FormationTargetOptions { spacing: 7.5, jitter: 0.25, edge_clearance: 2.5, seed: SEED, order: Some(Box::new(CenterOutArrivalOrder::new(false))) }).unwrap();
        let profile = ArrivalRateProfile::default();
        let times = ArrivalSchedule::new(FIRST_ARRIVAL, LAST_ARRIVAL, Some(profile.clone())).unwrap().get_times(targets.len());
        let members = FormationMember::from_targets(&targets, &times, |target, arrival, k| {
            let mut random = DrawingRandom::for_key(SEED, k as i64);
            let travel = random.uniform(1.2, 1.7);
            // ...
            let start_radius = random.uniform(240.0, 460.0) as f32;
            let options = SpiralArrivalOptions { start_angle: random.uniform(0.0, 360.0) as f32, turns: 1.25, start_scale: 1.8, ..SpiralArrivalOptions::default() };
            let path: Rc<dyn IArrivalPath> = Rc::new(SpiralArrival::new(FormationPose::at(target.position.x, target.position.y), arrival - travel, arrival, start_radius, options).unwrap());
            path
        })
        .unwrap();
        session.add_layer("Resting", ACCENT);
        session.add_layer("Travelling", ACCENT);
        let spots: Vec<PointF> = targets.iter().map(|t| t.position).collect();
        let mut travelling = |k: usize| vec![DrawingShape::from(disc(0.0, 0.0, RADIUS, Some(color_of(k))))];
        let formation = session.animations_mut().bind_formation(&members, "Resting", "Travelling", |k| DrawingShape::from(disc(spots[k].x, spots[k].y, RADIUS, Some(color_of(k)))), Some(&mut travelling)).unwrap();
```

Notice `DrawingRandom::for_key(seed, k)`: each member's randomness depends only on its key, so every run is the same and a seek shows the same frame. `FormationArea::from_mask` fills a CPU plane's shape instead of a path. The recipes are [Fill a shape with dots that spiral in on a schedule](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#fill-a-shape-with-dots-that-spiral-in-on-a-schedule) and [Heap leaves up from the ground with a swaying fall in a breeze](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md#heap-leaves-up-from-the-ground-with-a-swaying-fall-in-a-breeze).

## Brush strokes, stroke sets and painting

The crate PLAYS painterly animation - it is not a drawing tool, and there is no pointer-driven stroke capture. It ships no artwork and no brush styles: the pictures a painting is planned from, the brush tips, the palettes and every setting are the application's own, made in code or supplied as pixels.

### Single brushstrokes painted on

A `BrushStrokeShape` is a tapered, bendable stroke with a center, length, width, angle, bend, profile and color, and `stroke.with_progress(p)` paints it on from its first tip (1 is the whole stroke). From [brush_strokes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/brush_strokes.rs), strokes built once and added each frame at their eased progress:

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        self.session.set_time(seconds);
        let layer = self.session.get_layer_mut("Strokes").unwrap();
        layer.clear();
        // The strokes start one after another over six seconds, each painting on over 0.6 s.
        let step = 6.0 / self.strokes.len().max(1) as f64;
        for (i, stroke) in self.strokes.iter().enumerate() {
            let p = Easing::cubic_out(((seconds - 0.3 - i as f64 * step) / 0.6).clamp(0.0, 1.0));
            if p <= 0.0 {
                continue;
            }
            layer.add_shape(stroke.clone().with_progress(p as f32));
        }
        self.session.render_with_background(scene, width, height);
    }
```

`session.draw_brush_stroke(cx, cy, length, width, angle, BrushStrokeShapeOptions { .. })?` adds one to the active layer. A `BrushStrokeShape` per stroke costs CPU work and a draw call per stroke every frame; for many strokes use a stroke set, below. The recipes are [Draw a brushstroke](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md#draw-a-brushstroke), [Lay out seeded brushstrokes and give each a distinct color](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md) and [Paint brushstrokes on one after another](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md#paint-brushstrokes-on-one-after-another).

### Hard-edged masks and ownership maps

`session.export_mask((w, h), MaskMeaning::HardEdged)?` exports a mask by a hard-edged rule - a pixel belongs to an area when its CENTER is inside it, so neighbors never share a pixel - and `export_layer_ownership_map("Name", (w, h))?` says which element owns each pixel (the LAST element in painting order). Coloring a whole map on the CPU every frame does not fit a frame at video sizes, so draw it with `OwnershipShape`: the map goes up as a picture of owner numbers with the colors beside it, and the GPU colors every pixel and blends the seams. When only the colors change, make the shape once and re-color it with `with_colors` - only the color table travels to the GPU. From [ownership_colours.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/ownership_colours.rs):

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        if self.map.is_none() {
            let map = make_map(&self.fonts);
            let base = OwnershipShape::new(&map, &colours_at(map.element_count(), 0.0, 0.0), DESTINATION, OwnershipShapeOptions { unowned: Color::from_rgb(26, 28, 40), ..OwnershipShapeOptions::default() }).unwrap();
            self.map = Some((map, base));
        }
        let (map, base) = self.map.as_ref().unwrap();
        let colours = colours_at(map.element_count(), seconds, self.settings.get("speed"));
        let shape = if self.settings.on("old-way") {
            OwnershipShape::new(map, &colours, DESTINATION, OwnershipShapeOptions { unowned: Color::from_rgb(26, 28, 40), ..OwnershipShapeOptions::default() }).unwrap()
        } else {
            base.with_colors(&colours).unwrap()
        };
        let layer = self.frame.get_layer_mut("Map").unwrap();
        layer.clear();
        layer.add_shape(shape);
        self.frame.set_time(seconds);
        self.frame.render_with_background(scene, width, height);
    }
```

The page's statistics line shows the difference: with `with_colors`, `image_uploads` stays 0 and `color_table_uploads` is 1 a frame. `with_destination(rect)` moves the shape without a new picture. For paintings that cost more than a frame to make, a `KeyframePlayer` paints a keyframe every interval, caches a few, and the frames between are dissolved on the GPU; `prefetch(t)` paints at most one keyframe ahead. The recipes are [Export a hard-edged mask and use it as a plane mask](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md#export-a-hard-edged-mask-and-use-it-as-a-plane-mask), [Find which element owns each pixel and color the map on the GPU](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md), [Re-color an ownership map every frame by uploading only its color table](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md), [Turn a picture into a brushstroke mosaic with color pickup](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md) and [Paint a costly picture every second and dissolve between keyframes](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md#paint-a-costly-picture-every-second-and-dissolve-between-keyframes).

### Stroke sets: thousands of strokes in one GPU draw

A painting of tens of thousands of brushstrokes that paints itself on is ONE element drawn by one instanced GPU draw. A `BrushStrokeRecord` is plain data - center, length, width, angle, bend, profile, color, load, tip, anchors, start and end in session seconds, and a seed - and a `BrushStrokeSet::new(records)?` checks every record and is IMMUTABLE: it is uploaded to the GPU once, and changing strokes means a new set. From [stroke_sets.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/stroke_sets.rs), the records, sorted by start:

```rust
pub fn records(count: usize) -> Vec<BrushStrokeRecord> {
    let image = picture();
    let spacing = (AREA.width * AREA.height / count as f32).sqrt();
    let horizon = AREA.y + AREA.height * 0.42;
    let mut list = jittered_strokes(&image, AREA, count, 7, spacing * 3.6, spacing * 1.6, &|x, y| if y < horizon { 8.0 * ((x - AREA.x) / 160.0).sin() } else { -80.0 + 20.0 * ((x - AREA.x) / 50.0).sin() });
    let mut random = DrawingRandom::new(99);
    for r in list.iter_mut() {
        r.start = (r.center.x - AREA.x) / AREA.width * 18.0 + random.uniform(-0.4, 0.4) as f32;
        r.end = r.start + random.uniform(0.6, 1.5) as f32;
    }
    // Sorted by start: the GPU draws only the records up to the last one started.
    list.sort_by(|a, b| a.start.partial_cmp(&b.start).unwrap());
    list
}
```

Each frame the set is drawn as one shape - from the AGENT-README, with tips, boil and anchors:

```rust
let set = BrushStrokeSet::new(records)?;
let tips = BrushTips::new((32, 16), &[BrushTip::new(DrawingPlane::from_data(32, 16, coverage)?, None)])?;
let shape = BrushStrokesShape::new(set, BrushStrokesOptions { head_softness: 0.15,
        boil: Some(StrokeBoil { rate: 10.0, ..StrokeBoil::default() }), ..Default::default() })?
    .with_tips(tips)
    .with_anchors(vec![StrokeAnchor::Fixed(transform), StrokeAnchor::FollowElement(arm)])?;
session.draw_brush_strokes(shape);
// each frame, as for any session: session.set_time(frame.info.time); session.render(scene, w, h);
```

What each part does:

| Part | What it is |
| --- | --- |
| `BrushStrokesOptions` | `time_offset`, `head_softness` (a soft head while painting on), `tip_mirroring`, `boil` and `flow` |
| `BrushTips` | The application's own tip pictures - each side a power of two up to `BrushTips::MAX_SIZE` - from `BrushTip::new(coverage, height)` or `BrushTip::from_image`; a record's `tip` is 1-based, 0 a solid stroke |
| Anchors | `StrokeAnchor::Fixed(transform)` or `StrokeAnchor::FollowElement(id)`: strokes travel with the part they depict, and `anchor_blend` mixes two anchors |
| Boil | `StrokeBoil { rate, offset, turn, size, seed }`: each stroke jitters `rate` times a second, timed by `strokes::boil_epoch`, so pausing freezes it |
| Flow | `StrokeFlow { seed, frequency, speed, turn }`: neighboring strokes swirl together under a slowly moving noise |

Records are drawn in record order and only up to the last one that has started, so sort a set by start. Per frame the CPU sends one small block per set, so its work does not grow with the number of strokes. A `FollowElement` anchor follows the element's OWN transform at the session's time - give the element opacity 0 to show only the strokes - so put the stroke shape at the same level as the element it follows. The recipes are [Paint a picture with thousands of brushstrokes in one GPU draw](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#paint-a-picture-with-thousands-of-brushstrokes-in-one-gpu-draw), [Make brush tips in code](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#make-brush-tips-in-code), [Anchor strokes to animated parts so they travel with what they depict](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#anchor-strokes-to-animated-parts-so-they-travel-with-what-they-depict) and [Make strokes boil or flow on the GPU](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#make-strokes-boil-or-flow-on-the-gpu).

### Planning a painting

The painting module plans strokes once, when a painting is made, seeded so the same inputs give the same strokes. A `DirectionField` - from a picture's structure, from noise, or from guides along a path, around or out from a point - poses the strokes; a `DetailMap` crowds small strokes where the picture has edges; `StrokeLayout::fill` lays one list of records per size band; and a `PaintingTimeline` of stages schedules them on the clock. From [painting_timeline.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/painting_timeline.rs):

```rust
    // BLOCK-IN: medium strokes along the picture's structure.
    let structure = DirectionField::from_picture(image, AREA, PictureFieldOptions { field_size: Some((120, 68)), smoothing: 3.0 }).unwrap();
    let block_in = StrokeLayout::fill(&area, &structure, None, &colour, &StrokeLayoutOptions { sizes: vec![StrokeSize::new(26.0, 9.0, 11.0)], seed: 2, ..Default::default() }).unwrap().remove(0);
    // DETAIL: small strokes where the detail map is high.
    let detail_map = DetailMap::from_picture_edges(image, 1.5).unwrap();
    let detail = StrokeLayout::fill(&area, &structure, Some((&detail_map, AREA)), &colour, &StrokeLayoutOptions { sizes: vec![StrokeSize { min_detail: 0.25, variation: 0.2, ..StrokeSize::new(10.0, 3.2, 4.5) }], seed: 3, ..Default::default() }).unwrap().remove(0);
```

```rust
    let mut painting = PaintingTimeline::new();
    for (name, first, last, seconds) in STAGES {
        let stage = PaintingStage::new(name, first, last, seconds);
        let stage = match name {
            "block-in" => stage.with_order(StrokeOrder::Positional(Box::new(CenterOutArrivalOrder::new(false)))),
            "detail" => stage.with_order(StrokeOrder::DarkToLight),
            "highlights" => stage.with_order(StrokeOrder::LightToDark),
            _ => stage,
        };
        painting.add_stage(stage).unwrap();
    }
```

```rust
    let set = painting.schedule(vec![tipped(wash), tipped(block_in), tipped(detail), tipped(highlights)], 11).unwrap();
    let mut cues = AnimationTimeline::new(62.0, 60.0).unwrap();
    painting.add_cues(&mut cues).unwrap();
    (set, cues)
```

`schedule` returns a set sorted by start, and `add_cues` puts one cue per stage on an `AnimationTimeline` - a scrub bar's marks. The painting is then a function of the time: a seek back shows exactly the earlier state. The recipes are [Lay strokes along a direction field from a picture, from noise or from guides](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#lay-strokes-along-a-direction-field-from-a-picture-from-noise-or-from-guides), [Draw a direction field as ticks and a detail map as a wash to check a plan](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#draw-a-direction-field-as-ticks-and-a-detail-map-as-a-wash-to-check-a-plan), [Plan a painting in stages that paints itself on as the clock runs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#plan-a-painting-in-stages-that-paints-itself-on-as-the-clock-runs) and [Show a painting's stages as named points and live read-outs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#show-a-paintings-stages-as-named-points-and-live-read-outs).

### Color rules

`ColorRules { palette, broken }` pull stroke colors through a limited palette and break them stroke by stroke. A `PaintPalette { pigments, snap, mode }` pulls a color, in Oklab, towards the nearest pigment (`PaletteMode::Nearest` posterizes) or the nearest mix of two (`MixOfTwo` keeps gradations); `BrokenColor { hue, chroma, lightness, seed }` varies each stroke's color from its seed without changing the overall value. From [colour_rules.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/colour_rules.rs):

```rust
fn rules(settings: &Settings, which: usize) -> ColorRules {
    let palette = PaintPalette { pigments: PIGMENTS.to_vec(), snap: settings.get("snap"), mode: if settings.get("mode") >= 0.5 { PaletteMode::MixOfTwo } else { PaletteMode::Nearest } };
    let broken = BrokenColor { hue: settings.get("hue"), chroma: settings.get("chroma"), lightness: settings.get("lightness"), seed: 1 };
    match which {
        1 => ColorRules { palette: Some(palette), broken: None },
        2 => ColorRules { palette: None, broken: Some(broken) },
        3 => ColorRules { palette: Some(palette), broken: Some(broken) },
        _ => ColorRules::default(),
    }
}
```

`rules.apply(color, stroke_seed)` applies them on the CPU, and the same rules run on the GPU for picked colors. There, the cost of `MixOfTwo` grows with the number of pigment pairs, so keep those palettes small. The recipe is [Pull stroke colors through a limited palette and break them stroke by stroke](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md).

### Live color pickup and picture targets

A stroke set's colors can be PICKED every frame on the GPU from a picture that changes - a painted version of a moving scene - instead of each record's own color. The source is a still `ImageSource`, a `PictureTarget` another session draws into this frame, or an application's own texture - a 3D scene the Graphics add-in rendered on the same device, as an `ExternalPicture`. From the AGENT-README:

```rust
let pickup = StrokePickup { taps: 5, own_weight: 0.1, rules: Some(rules),
    ..StrokePickup::new(StrokeColorSource::Target(target.clone()), RectangleF::new(0.0, 0.0, 1280.0, 720.0)) };
let shape = BrushStrokesShape::new(set, BrushStrokesOptions::default())?.with_tips(tips)
    .with_color(StrokeColor::Picked(pickup))?;
```

A picture target is drawn by a layer of its own that draws nothing on the canvas:

```rust
let target = PictureTarget::new(640, 360)?;                 // 1..=8192 each side
let picture_layer = AnimationLayer::to_picture(target.clone(), move |frame, scene| {
    scene_session.set_time(frame.info.time);
    scene_session.render_with_background(scene, frame.info.width, frame.info.height);   // the PICTURE's size
});
CanvasLayers::new(vec![RendererHandle::new(picture_layer), RendererHandle::new(reader_layer)])   // picture FIRST
```

> [!WARNING]
> List a picture target's layer BELOW the layers that read it in `CanvasLayers`. They then read THIS frame's picture, exact under pause and seek; listed above them, they read the previous frame's - a transparent picture on the first frame.

A to-picture layer is a whole second drawing with its own renderer, so half the canvas size or less is plenty for a color source. `ImageShape::from_picture_target(&target, destination, ImageSampling::Linear)?` shows the picture like any other, and a picture target is also a water source. An application texture must be on the canvas host's device and in an 8-bit or 0..1 float format: tone-map an HDR source first. A texture the page also shows as a picture should be handed over as an `Rgba8UnormSrgb` texture with `PictureEncoding::Linear`. The recipes are [Pick stroke colors every frame from a live source](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md) and [Draw another session into a picture target as a color or water source](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md); how a 3D scene reaches the animation crate is in [Graphics3D](Graphics3D.md).

### Stroke-level transitions

One painting can turn into another stroke by stroke - strokes sliding, turning and changing color into their place in the second painting - instead of a dissolve. From the AGENT-README:

```rust
let morph = BrushStrokeMorph::pair(&noon, &dusk, StrokePairingOptions { search_radius: 40.0, color_weight: 0.5, seed: 3 })?;
let spread = Box::new(DirectionalArrivalOrder::new(0.0, 0.0)?);   // a left-to-right wave
let shape = BrushStrokesShape::morph(morph, BrushStrokesOptions::default(), Some((spread, 0.4)))?.with_tips(tips);
let id = session.draw_brush_strokes(shape);
session.animations_mut().bind(id, AnimatedProperty::MorphFraction, track)?;   // 0..1, scrubbable
```

Pairing is greedy and deterministic for a seed: each stroke of the first set takes the cheapest free stroke of the second within the search radius, and a stroke left without a partner paints itself off, or on. At fraction 0 the shape is exactly the first painting and at 1 exactly the second; between, colors mix in Oklab. Whether a transition reads as painting is for the eye to judge: two very different paintings look like a shuffle. The recipe is [Turn one painting into another stroke by stroke](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#turn-one-painting-into-another-stroke-by-stroke).

### A lit surface finish

A layer can be drawn as a painted surface - the canvas's weave and the thickness of the paint, lit from a direction. From the AGENT-README:

```rust
layer.set_surface_finish(Some(SurfaceFinish { light_angle: 225.0, light_elevation: 35.0, relief: 0.6,
    impasto: 1.0, gloss: 0.15, weave: Some(CanvasWeave { spacing: 4.0, ..CanvasWeave::default() }) }))?;
```

Only the layer's stroke sets have thickness - each stroke's tip height times its coverage, load and opacity, piling up where strokes overlap - while shapes and pictures on a finished layer show only the weave. Give tips that will be lit smooth height domes, because the finish lights every fine feature of a tip's height. The weave is in the layer's coordinates, so it stays put on the painting and scales with the zoom. The line and flat looks and `effects: false` draw no finish. The recipe is [Light a painted layer with a canvas weave and paint thickness](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#light-a-painted-layer-with-a-canvas-weave-and-paint-thickness).

### A large still painting from its checkpoints

A large painting drawn whole every frame costs the GPU every stroke every frame. Its CHECKPOINTS are copies of the drawn picture taken at whole numbers of finished strokes, and a frame starts from the nearest one; every frame drawn with the cache is identical, pixel for pixel on the same GPU, to the frame drawn with every stroke. The cache is off by default because each checkpoint costs memory in proportion to the canvas (`StrokeCheckpoints::bytes_at(width, height)` tells how much). From [checkpoints.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/checkpoints.rs), the shape built once per change of its settings:

```rust
        let checkpoints = self.settings.on("cache").then(|| StrokeCheckpoints { spacing: self.settings.get("spacing") as usize, capacity: self.settings.get("capacity") as usize });
        let shape = BrushStrokesShape::new(set, BrushStrokesOptions { head_softness: 0.1, ..Default::default() }).unwrap().with_tips(self.tips.clone()).with_checkpoints(checkpoints).unwrap();
        self.refusal = shape.checkpoint_refusal();
        let paint = self.painting.get_layer_mut("Paint").unwrap();
        paint.clear();
        self.painting.draw_brush_strokes(shape);
        self.built = Some(key);
```

The cache is used only when nothing in the set moves with the time - no boil, no flow, no anchor that follows an element, colors its own or picked from a still picture - and when the frame's key is unchanged: the set, its settings, the canvas size and EVERYTHING DRAWN BELOW THE SET. So the sample draws three sessions - the still frame first, the painting second, and the text that changes every frame in a session ABOVE the painting. `checkpoint_refusal()` says why a shape can never use the cache. The recipes are [Rebuild a drawn shape only when the settings that shape it change](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#rebuild-a-drawn-shape-only-when-the-settings-that-shape-it-change) and [Draw a large still painting from its checkpoints](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md#draw-a-large-still-painting-from-its-checkpoints).

## Water, ripples and reflections

### The ripple field

A `RippleField` is water as a FUNCTION OF THE TIME: rings from drops and seeded rain spreading and fading over a swell, inside a rectangle whose edges can reflect them. Nothing is remembered between frames, so a time shows the same water whether it is played to, sought to or drawn after other times. From the AGENT-README:

```rust
let field = RippleField::new(RectangleF::new(0.0, 0.0, 1280.0, 720.0), RippleOptions { walls: true, ..RippleOptions::default() })?
    .with_rain(RippleRain::new(2.0, 1))?                    // 2 drops a second, seed 1
    .with_swell(RippleSwell::gentle(4, 160.0, 0.6))?;       // four seeded waves
// a click: a new field value with one more drop at the session's current time
field = field.clone().with_drop(RippleDrop::new(PointF::new(x, y), session_time))?;
```

`RippleOptions` carries speed, wavelength, rings, decay, height and walls; `with_drops` and `with_drop` add drops, while `with_rain` and `with_swell` replace. A new drop is a new field value - clones share the drop list, so it is cheap - and scrubbing back before a click's time removes its ring, forward brings it back exactly. Walls make every drop sound from its mirror images across the edges - the first bounce of a rectangular pool. At most `RippleField::MAX_LIVE_DROPS` (256) drops count at a time; beyond it the weakest are left out, counted in `RenderStats::ripples_skipped` and reported once.

### Seeing a layer through water

A `WaterRefraction` over `WaterSource::Ripples(field)`, set on a layer, bends the layer's picture under the water, shades it towards the light, and can add sun glints (`WaterGlints`) and a caustic net (`CausticLight`). From [water_ripples.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/water_ripples.rs):

```rust
    /// The refraction the controls give, over `field`.
    fn refraction(&self, field: &RippleField) -> WaterRefraction {
        let s = &self.settings;
        WaterRefraction {
            strength: s.get("strength"),
            shading: s.get("shading"),
            light_angle: s.get("light"),
            glints: s.on("glints").then(|| WaterGlints { amount: s.get("glint-amount"), sharpness: s.get("sharpness"), ..WaterGlints::default() }),
            caustics: s.on("caustics").then(|| CausticLight { strength: s.get("caustic-strength"), frequency: s.get("caustic-frequency"), focus: s.get("focus"), ..CausticLight::default() }),
            ..WaterRefraction::new(WaterSource::Ripples(field.clone()))
        }
    }
```

The layer holds the field by value, so the scene sets the refraction again whenever the field changes - a click, a control - not every frame:

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        self.now = seconds;
        if self.dirty {
            self.dirty = false;
            self.error = None;
            match self.build_field() {
                Ok(field) => {
                    let refraction = self.settings.on("water").then(|| self.refraction(&field));
                    if let Err(error) = self.pool.get_layer_mut("Floor").expect("made in new").set_refraction(refraction) {
                        self.error = Some(error);
                    }
                    self.field = Some(field);
                }
                Err(error) => self.error = Some(error),
            }
        }
```

The water's coordinates are the layer's drawing space - calibrated units under the camera - so one field can serve one layer's refraction and another layer's reflection and both line up, and a click's calibrated position is where its drop lands. Build `WaterRefraction` and `WaterReflection` with `..WaterRefraction::new(source)` and `..WaterReflection::new(line)`, as above. `SessionRenderOptions::refraction` sees a whole session through water. The recipe is [See a layer through rippling water that is exact under seeking](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md#see-a-layer-through-rippling-water-that-is-exact-under-seeking).

### Stones where the visitor clicks, and things that float

A press on the canvas arrives at the scene as a point of the frame (see [Pointer input in the frame's units](#pointer-input-in-the-frames-units)); the scene keeps its stones as drops stamped with the scene time and marks the field dirty. From [water_ripples.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/water_ripples.rs):

```rust
    fn drop_stone(&mut self, x: f32, y: f32) {
        self.stones.push(RippleDrop { center: PointF::new(x, y), time: self.now, strength: 1.2, size: 1.2 });
        self.dirty = true;
    }
```

A stone dropped while paused rings when the clock runs, since its time is the paused scene time. The field's CPU twin - `height_at(x, y, t)`, `slope_at(x, y, t)` and `focus_at(x, y, t)`, the same arithmetic as the GPU's - floats a leaf or a boat on the water:

```rust
        // The leaf rides the water (the field's CPU twin, the same arithmetic as the GPU's).
        let (lift, (sx, sy)) = self.field.as_ref().map_or((0.0, (0.0, 0.0)), |f| (f.height_at(LEAF.x, LEAF.y, seconds), f.slope_at(LEAF.x, LEAF.y, seconds)));
        let (x, y) = (LEAF.x + sx * 40.0, LEAF.y + sy * 40.0 - lift * 3.0);
        let turn = (sx * 3.0).clamp(-0.6, 0.6);
```

Positions are single precision, so keep them within a few thousand units of 0. The recipes are [Drop a stone where the user clicks, at the scene time of the click](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md#drop-a-stone-where-the-user-clicks-at-the-scene-time-of-the-click) and [Float something on the water with the field's CPU twin](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md#float-something-on-the-water-with-the-fields-cpu-twin).

### Reflections below a waterline

`layer.set_reflection(Some(WaterReflection { .. }))` mirrors a layer's content below a waterline and puts it UNDER the content - darker and tinted, smeared down a little, fading with distance and broken up by the water. From the AGENT-README:

```rust
bank.set_reflection(Some(WaterReflection { streak: 3.0, water: Some(WaterSource::Ripples(field.clone())),
    ..WaterReflection::new(360.0) }))?;
```

`WaterReflection` carries the `line`, a `gap`, the `opacity` at the line, a `fade_distance`, a `tint`, a vertical `streak`, the `water` (None is a still mirror) and its `water_strength`. Reflection and refraction ride the layer's one effect group, and when the reflection's water equals the refraction's source it is evaluated once. The water can also be a still height picture (`WaterSource::Picture`, red 128 for still water), a picture target, or an application's texture - such as the Graphics add-in's simulated wave field, stirred by the pointer. Water from a simulation cannot be rewound: pausing stops it, but seeking does not undo what it went through. The recipes are [Mirror a layer below a waterline and refract the bed on the same layer](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md#mirror-a-layer-below-a-waterline-and-refract-the-bed-on-the-same-layer), [Paint water and its reflection with stroke sets over one ripple field](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md#paint-water-and-its-reflection-with-stroke-sets-over-one-ripple-field) and [Refract a layer through a simulated wave field stirred by the pointer](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md#refract-a-layer-through-a-simulated-wave-field-stirred-by-the-pointer).

## Vector scenes and coverage text

### Drawing on the VectorScene directly

The `VectorScene` every frame records into is also an API of its own, for content the session API does not cover: `fill` (non-zero or even-odd), `stroke` (width, joins, caps, miter limit, dashes), `push_layer` (a group with a mix or compose mode, an alpha and a clip shape), `push_clip_layer`, `pop_layer`, `draw_image` and `draw_text_layout`, with `peniko` brushes - solid colors, linear, radial, two-point radial and sweep gradients, and images - and `kurbo` shapes. A scene draws under the session's `calibration_transform` and lets the session render on top. From [shapes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/shapes.rs):

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        let to_canvas = self.session.calibration_transform(width, height);
        self.session.set_time(seconds);
        // Rows 1-3 and 6 with VectorScene calls; the session's basic shapes in row 1.
        self.draw(scene, seconds, to_canvas);
        self.session.render(scene, width, height);
    }
```

Strokes with caps, joins and moving dashes, placed by composing the calibration transform with a translation:

```rust
        // Row 2: strokes - caps, joins, the miter limit's bevel, dashes, thin lines.
        for (col, cap) in [(0, Cap::Butt), (1, Cap::Round), (2, Cap::Square)] {
            let (x, y) = cell(1, col);
            s.stroke(&Stroke::new(16.0).with_caps(cap), at(x, y), &rgb(240, 200, 90), None, &Line::new((30.0, 42.0), (110.0, 42.0)));
            s.stroke(&Stroke::new(1.0), at(x, y), &rgb(60, 60, 70), None, &Line::new((30.0, 42.0), (110.0, 42.0)));
        }
        for (col, join) in [(3, Join::Miter), (4, Join::Round), (5, Join::Bevel)] {
            let (x, y) = cell(1, col);
            let mut v = BezPath::new();
            v.move_to((20.0, 70.0));
            v.line_to((75.0, 20.0));
            v.line_to((130.0, 70.0));
            s.stroke(&Stroke::new(14.0).with_join(join).with_miter_limit(10.0), at(x, y), &rgb(150, 220, 120), None, &v);
        }
        let (x, y) = cell(1, 6);
        s.stroke(&Stroke::new(6.0).with_caps(Cap::Butt).with_dashes(0.0, [20.0, 20.0]), at(x, y), &rgb(240, 140, 200), None, &Line::new((20.0, 20.0), (130.0, 20.0)));
        s.stroke(&Stroke::new(4.0).with_caps(Cap::Round).with_dashes(t * 24.0, [10.0, 6.0]), at(x, y), &rgb(240, 140, 200), None, &Circle::new((75.0, 56.0), 22.0));
```

A mix mode blends a group with what is below it; a compose mode needs an isolated group around both the destination and the source, so the compose sees only those two:

```rust
        for (k, compose) in COMPOSES.iter().enumerate() {
            let (x, y) = (LEFT + k as f32 * COMPOSE_STEP, ROWS[4]);
            let place = at(x, y);
            let area = Rect::new(0.0, 0.0, 82.0, SMALL_H as f64);
            s.push_layer(BlendMode::default(), 1.0, place, &area);
            s.fill(Fill::NonZero, place, &rgb(60, 110, 230), None, &Circle::new((32.0, 26.0), 20.0));
            s.push_layer(*compose, 1.0, place, &area);
            s.fill(Fill::NonZero, place, &rgb(240, 150, 50), None, &Rect::new(36.0, 22.0, 74.0, 56.0));
            s.fill(Fill::NonZero, place, &rgb(240, 150, 50), None, &Rect::new(36.0, 22.0, 37.0, 23.0));
            s.pop_layer();
            s.pop_layer();
        }
```

A group with normal blending and full alpha costs nothing but its clip; a group with a MIX mode copies the target below it first, so use mix modes on a few groups, not hundreds. The recipes are [Draw with the low-level VectorScene beside a session's shapes in one scene](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#draw-with-the-low-level-vectorscene-beside-a-sessions-shapes-in-one-scene), [Stroke with caps, joins, dashes and marching dashes on the VectorScene](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#stroke-with-caps-joins-dashes-and-marching-dashes-on-the-vectorscene), [Fill with linear, radial, two-point radial and sweep gradients](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#fill-with-linear-radial-two-point-radial-and-sweep-gradients), [Group draws with a mix mode, a compose mode, an opacity or a clip](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#group-draws-with-a-mix-mode-a-compose-mode-an-opacity-or-a-clip) and [Paint with an image brush made in code, and draw a turning image](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#paint-with-an-image-brush-made-in-code-and-draw-a-turning-image).

### Coverage text: crisp small labels

By default text is drawn as filled glyph outlines - right for large, turned, scaling and gradient-filled text - but small text looks thinner and rougher than a browser's. COVERAGE TEXT draws each glyph as a mask from a glyph atlas, rasterized once at its size in device pixels, placed on whole device pixels, with a browser's edge weight. It is opt-in, at every level text is drawn. From [coverage_text.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/coverage_text.rs):

```rust
fn text(fonts: &FontRegistry, s: &str, x: f32, y: f32, size: f32, color: Color, coverage: bool) -> TextShape {
    let rendering = if coverage { TextRendering::COVERAGE } else { TextRendering::Outlines };
    TextShape::new(s, x, y, size, fonts, TextShapeOptions { color: Some(color), rendering, ..TextShapeOptions::default() }).unwrap()
}
```

| Level | How to ask for coverage text |
| --- | --- |
| A line | `TextShapeOptions { rendering: TextRendering::COVERAGE, .. }`, or `shape.set_rendering(..)` |
| A text block | `block.set_text_rendering(TextRendering::COVERAGE)` |
| Every text of a render | `SessionRenderOptions { text_rendering: Some(TextRendering::COVERAGE), .. }` |
| A laid-out text on the `VectorScene` | `scene.draw_text_layout(&layout, transform, color, TextRendering::COVERAGE)` |

Use it for upright text that does not change size from frame to frame - labels, axis and tick text, legends, read-outs, captions in a fixed size - and keep outlines for large titles and text that turns or scales over time. It falls back to outlines by itself, counted in `RenderStats::coverage_fallbacks`, under a transform other than a uniform scale with a quarter turn and a move, above `COVERAGE_TEXT_MAX_SIZE` device pixels, for a gradient or picture fill, under the line or flat look, inside a mask, and for an outlined or merged block. Quarter turns stay coverage text.

Where the text lies over a solid fill drawn in the same layer, the default `CoverageBackground::Auto` finds the fill that holds the whole text and corrects the edge weight for it; over the page behind a transparent canvas, plain coverage is already exact. Never pass the page's color as the background there. An `OffscreenRenderer` drawing into a texture cleared to a color is told with `renderer.set_text_backdrop(TextBackdrop::Color(clear))`. The recipes are [Draw small labels as crisp coverage text](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#draw-small-labels-as-crisp-coverage-text) and [Draw a laid-out text through the VectorScene, clipped or turned a quarter turn](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#draw-a-laid-out-text-through-the-vectorscene-clipped-or-turned-a-quarter-turn).

## SVG and Lottie

### An SVG document as an element

The crate takes an SVG document's text or bytes from anywhere - the backend through the generated client, a file packed into the frontend, a string the program writes - and never reads a file, fetches a URL or reads a clock. The document becomes a scene of PARTS, one per element id, and an SVG element of a session draws it at the session's time. From the AGENT-README:

```rust
let fonts = vec![Arc::new(roboto_bytes)];        // SVG <text> needs fonts: their BYTES
let svg = Arc::new(DrawingSvg::from_svg(&markup, &DrawingSvgOptions { fonts, ..Default::default() })?);
for line in svg.report() { /* what is not drawn or not played, one line each */ }
let mut clock = DrawingSvgShape::new(svg.clone(), RectangleF::new(840.0, 170.0, 380.0, 380.0), DrawingSvgAspect::Meet);
clock.get_part_mut("second")?.pivot = Some(PointF::new(150.0, 150.0));   // document coordinates
clock.bind_part("second", AnimatedProperty::Rotation, FloatTrack::from_keys(&[(0.0, 0.0, EasingKind::Linear), (60.0, 360.0, EasingKind::Linear)])?)?;
let id = session.draw_svg_shape(clock);          // or session.draw_svg(&svg, dest, aspect)
session.animations_mut().bind(id, AnimatedProperty::Opacity, fade_in)?;   // a whole element, as any
```

`DrawingSvg::load(&bytes, &options)?` reads UTF-8 bytes. `DrawingSvgAspect` fits the document into its destination: `Meet`, `Slice`, `Stretch` or `None`. A part takes `Rotation`, `Scale`, `ScaleX`, `ScaleY`, `Opacity`, `TrimStart` and `TrimEnd` float tracks through `bind_part`, and `Position`, `Anchor` and `Scale` point tracks through `bind_part_point`; its fields - translation, rotation, scales, pivot, opacity, visibility, trims - can also be set directly. From [svg_parts.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/svg_parts.rs), a gear train turning at its ratios:

```rust
fn bind_gear(train: &mut DrawingSvgShape, id: &str, centre: PointF, degrees_per_second: f32) {
    train.get_part_mut(id).unwrap().pivot = Some(centre);
    train.bind_part(id, AnimatedProperty::Rotation, floats(&[(0.0, 0.0, L), (8.0, degrees_per_second * 8.0, L)])).unwrap();
}
```

```rust
        let gears = load_svg("gear-train").expect("the gear train loads");
        let mut train = DrawingSvgShape::new(gears, RectangleF::new(40.0, 140.0, 720.0, 520.0), DrawingSvgAspect::Meet);
        bind_gear(&mut train, "gear1", PointF::new(180.0, 200.0), 45.0);
        bind_gear(&mut train, "gear2", PointF::new(340.0, 200.0), -45.0 * 100.0 / 60.0);
        bind_gear(&mut train, "gear3", PointF::new(410.71, 270.71), 45.0 * 100.0 / 40.0);
        train.bind_part("arrow", AnimatedProperty::Opacity, floats(&[(1.0, 0.0, L), (2.0, 1.0, L)])).unwrap();
        train.bind_part("arrow", AnimatedProperty::TrimEnd, floats(&[(1.0, 0.0, L), (2.5, 1.0, EasingKind::SineInOut)])).unwrap();
        let train = session.draw_svg_shape(train);
        session.animations_mut().bind(train, AnimatedProperty::Opacity, floats(&[(0.0, 0.0, L), (0.8, 1.0, EasingKind::CubicOut)])).unwrap();
```

Pivots and part overrides are in DOCUMENT coordinates (CSS pixels after the viewBox), and the default pivot is the center of each part's box. `TrimEnd` cuts strokes only, each path by the same fraction - a draw-on for line art. An id inside content that a `<use>` instances does not reach the scene, so it cannot be a part: give each `<use>` element its own id and animate that. SVG `<text>` is drawn in the fonts `DrawingSvgOptions::fonts` supplies, never a system font; a family the fonts lack is drawn in the first font's family and reported. An `<image>` is never decoded or fetched by the crate: `shape.image_requests()` lists what the document wants, and `set_image` or `set_image_href` hands over an `ImageSource`. The recipe is [Draw an SVG document as an element and animate its parts by id](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md#draw-an-svg-document-as-an-element-and-animate-its-parts-by-id).

### The document's own SMIL and CSS animation

A document that animates itself - with SMIL (`<animate>`, `<set>`, `<animateTransform>`, `<animateMotion>`) or CSS `@keyframes` - plays at the session's time with no code beyond drawing it. From [svg_smil.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/svg_smil.rs):

```rust
        session.add_layer("Art", INK);
        session.draw_svg(&svg, RectangleF::new(32.0, 120.0, 780.0, 520.0), DrawingSvgAspect::Meet);
```

```rust
    fn render(&mut self, seconds: f64, scene: &mut VectorScene, width: u32, height: u32) {
        self.session.set_time(seconds);
        self.session.render_with_background(scene, width, height);
    }
```

Only time-based timing plays: event begins such as `click` are ignored and reported, and scripts never run. An animated property on a group reaches the elements inside it that do not set that property themselves, as in a browser. A program-driven part override applies on top of the document's own animation, and a `DrawingSvgShape` can switch the document's animation off (`play_document_animations`) or offset it (`document_time_offset`). The AGENT-README lists exactly which SVG features, SMIL attributes and CSS properties are drawn, approximated, ignored or not drawn. The recipe is [Play an SVG document's own SMIL or CSS animation at the session's time](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md#play-an-svg-documents-own-smil-or-css-animation-at-the-sessions-time).

### What a document does not draw, and documents with no declared size

`svg.report()` returns one "Kind: message" line per thing not drawn, approximated or not played - pattern paints, most filters, event-driven animation, `@media` rules. Instead of reading every document's report yourself, `session.set_reports_document_warnings(true)` collects the warnings of every SVG and Lottie document the session draws into `session.take_reports()`, once each, the first time it is drawn.

A document with no `viewBox`, width or height takes its box from (0, 0) to the bottom-right of what it draws, so a symbol drawn around (0, 0) shows only its bottom-right quarter - as in a browser. `svg.declares_size()` tells the two kinds apart, and `svg.natural_source()` gives the rectangle to show such a document whole. From the AGENT-README, drawing a size-less symbol whole, clipped as a browser clips:

```rust
let b = svg.natural_bounds();                     // the texture's aspect: b.width / b.height
let mut shape = DrawingSvgShape::new(svg.clone(), RectangleF::new(0.0, 0.0, w, h), DrawingSvgAspect::Stretch);
shape.source = svg.natural_source();
shape.clip_to_document = true;
session.draw_svg_shape(shape);                    // then session.render(..) and OffscreenRenderer::render(..)
```

The recipes are [List what an SVG document does not draw or play](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md#list-what-an-svg-document-does-not-draw-or-play) and [Draw an element made afresh for each moment with AnimatedShape](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md#draw-an-element-made-afresh-for-each-moment-with-animatedshape).

### Lottie animations

A Lottie animation is read from its JSON text or bytes and played AT THE SESSION'S TIME as an element of a session, drawn by the crate's own renderer. The crate reads no file and fetches nothing; a dotLottie archive (`.lottie`) is not read - unpack it on the backend and pass the animation JSON inside it, with its images as decoded pixels. From the AGENT-README:

```rust
use std::sync::Arc;
use codebrix_webgpu_animation::lottie::{DrawingLottie, DrawingLottieAspect, DrawingLottieOptions,
    LottiePlayOptions, LottiePlayback, LottieRange};

let lottie = Arc::new(DrawingLottie::load(&json_bytes, &DrawingLottieOptions::default())?);
for line in lottie.report() { log(&line); }       // what this file uses that is not drawn as written
let id = session.draw_lottie(lottie.clone(), RectangleF::new(40.0, 120.0, 400.0, 300.0),
    DrawingLottieAspect::Meet, LottiePlayOptions::default())?;   // loops from session time 0
// every frame, as for any session: session.set_time(frame.info.time); session.render(scene, w, h);
```

`LottiePlayOptions` say how it plays:

| Option | Meaning |
| --- | --- |
| `playback` | `LottiePlayback::Loop` (the default), `PingPong` or `Hold` |
| `speed` | 1 by default; negative plays backwards; 0 holds `start_offset` |
| `range` | `LottieRange::Whole` (the default), `Frames { start, end }` or `Marker("name")` |
| `begin_time` | The session time at which playback begins |
| `start_offset` | Where in the range playback begins, in seconds of the animation |
| `whole_frames` | Round down to whole frames instead of drawing every in-between time |

From [lottie_files.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/lottie_files.rs), three documents placed with three ways of playing:

```rust
        let loop_ = LottiePlayOptions::default();
        let ping_pong = LottiePlayOptions { playback: LottiePlayback::PingPong, ..LottiePlayOptions::default() };
        let faster = LottiePlayOptions { speed: 1.5, ..LottiePlayOptions::default() };
        place(&mut session, fonts, "A_many_shapes.json", RectangleF::new(32.0, 130.0, 392.0, 392.0), loop_, "\"many shapes\" - loop");
        place(&mut session, fonts, "B_painterly.json", RectangleF::new(444.0, 130.0, 392.0, 392.0), ping_pong, "\"painterly\" - ping-pong");
        place(&mut session, fonts, "C_busy_scene.json", RectangleF::new(856.0, 130.0, 392.0, 392.0), faster, "\"busy scene\" - 1.5x speed");
```

`draw_lottie` draws on the ACTIVE layer and returns an element id; the element takes every element property - opacity, transform, time window, effects, bindings - like any other shape, and `shape.frame_at(t)` reads the frame it is on. Pause, speed and seek for the whole page are the host clock's. To restart or seek ONE animation, give it new options from the session time you are at: `shape.set_play_options(LottiePlayOptions { begin_time: now, start_offset: 1.5, ..options })`. A document is read once - do it when the page loads, not in a frame - and each frame evaluates it again. The recipe is [Play a Lottie animation as a session element: loop, ping-pong or a speed](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md#play-a-lottie-animation-as-a-session-element-loop-ping-pong-or-a-speed); fetching the files from the backend once and keeping them by name is [Read Lottie files served by the backend once and keep them by name](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ModelAndAssetDelivery.md#read-lottie-files-served-by-the-backend-once-and-keep-them-by-name).

### Lottie markers and image layers

A Lottie marker is a named point in time. `LottieRange::Marker("wave")` plays one marker's span, and `shape.marker_times()` gives the session time at which each marker is first reached, so the rest of the page can follow the animation's markers by name on the host's clock. From [lottie_features.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/lottie_features.rs):

```rust
        let wave = LottiePlayOptions { range: LottieRange::Marker("wave".to_string()), playback: LottiePlayback::PingPong, ..LottiePlayOptions::default() };
        place(&mut session, fonts, FILE, RectangleF::new(720.0, 120.0, 480.0, 360.0), wave, "LottieRange::Marker(\"wave\"), ping-pong");
```

The AGENT-README's one line puts the markers on the clock: `for (name, t) in shape.marker_times() { clock.define_point(&name, t); }`. After that, `frame.points.reached(..)`, `since(..)` and `crossed(..)` work for the marker names as for any named point. A marker without a duration plays to the end of the document.

Image layers take pictures from the application, per asset id: `lottie.images()` lists each asset, and the picture - decoded on the backend, or a PNG or JPEG file read with `ImageSource::from_png` / `from_jpeg` - is handed over on the element. From [lottie_files.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/lottie_files.rs):

```rust
    let id = session.draw_lottie(lottie.clone(), destination, DrawingLottieAspect::Meet, options).ok()?;
    for (asset_id, picture) in images {
        session.find_element_mut(id)?.as_lottie_mut()?.set_image(asset_id, picture.clone());
    }
```

Without pixels, an image layer draws nothing and is reported. The recipes are [Play one Lottie marker's span and put the markers on the host's clock](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md#play-one-lottie-markers-span-and-put-the-markers-on-the-hosts-clock) and [Feed a Lottie image layer the pictures it names](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md#feed-a-lottie-image-layer-the-pictures-it-names).

### What a Lottie file may use

`lottie.report()` names everything a file uses that is not drawn as written, and the crate's own pass over the JSON guards the reader against content it cannot handle. In brief:

| | What |
| --- | --- |
| **Drawn** | Shape, precomposition, null, image and solid-color layers; parenting; layer and group transforms, fixed or keyframed (linear, bezier and hold keys); groups, rectangles, ellipses, stars and polygons, paths with animated morphs; fills, strokes, linear and radial gradient fills and strokes; trim paths; repeaters; add and intersect masks; alpha and inverted alpha track mattes; top-level layer blend modes |
| **Approximated** | Luma mattes, other mask modes, even-odd fills, trim paths "individually", curved motion paths, per-dimension easing, 3D layers (drawn flat), repeaters beyond `max_repeater_copies`, precompositions that hold themselves |
| **Not drawn** | Text layers (kept as null layers so their children still move), audio, video, camera, light and other layer types, stroke dashes, a gradient's own opacity, pucker and bloat, merge paths and other shape modifiers, expressions, layer effects and styles, time remapping, auto-orient, motion blur |

The AGENT-README's LOTTIE ANIMATIONS section has the exact table, with the report kind of each line.

## Wipes, blends and looks

### An animation floating on the page

A session drawn as a layer leaves its background out by default, so a frameless, transparent canvas lets an animation float over an ordinary HTML page - shapes and text drifting over the page's own gradient and copy, translucent parts blending with the page with no fringes. From [on_page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/on_page.rs):

```rust
/// The frameless transparent canvas, on the boundary's context (`use_gpu`).
#[component]
fn PageCanvas(clock: CanvasClock, hidden: Signal<bool>, error_count: Signal<usize>, frames: Signal<u64>, fonts: FontRegistry) -> Element {
    let context = use_gpu();
    let layers = use_hook(|| {
        let session = Rc::new(RefCell::new(DrawingSession::new(DrawingSessionOptions { calibration_size: (WIDTH as u32, HEIGHT as u32), layer_opacity: 255, background_fill_color: Color::from_rgb(18, 20, 30), fonts: Some(fonts.clone()), ..DrawingSessionOptions::default() })));
        // The session HAS a background colour - and, drawn as a layer, leaves it out by default.
        let inner = AnimationLayer::new(move |frame, scene| {
            let mut s = session.borrow_mut();
            build(&mut s, frame.info.time);
            s.render(scene, frame.info.width, frame.info.height);
        });
        CanvasLayers::single(RendererHandle::new(PageLayer { inner, errors: None, error_count, frames }))
    });
    let canvas_class = if hidden() { "invisible absolute inset-0 block h-[720px] w-[1280px] touch-none select-none" } else { "absolute inset-0 block h-[720px] w-[1280px] touch-none select-none" };
    rsx! {
        WebGpuCanvas {
            context,
            layers,
            clock,
            transparent: true,
            id: "page-canvas",
            label: "Shapes and text drawn by the animation crate, floating over the page.",
            class: canvas_class,
        }
    }
}
```

`build` is a plain function of the session and the time that never reads a clock:

```rust
/// What the session shows at a time (seconds): it never reads a clock.
fn build(session: &mut DrawingSession, seconds: f64) {
    let fonts = session.fonts().clone();
    let t = seconds as f32;
    let layer = session.add_layer("Floating", Color::WHITE);
    layer.clear();
    // Three translucent discs drifting across the page.
    for (k, color) in [Color::from_rgba(255, 90, 120, 150), Color::from_rgba(90, 200, 255, 150), Color::from_rgba(255, 200, 60, 150)].into_iter().enumerate() {
        let phase = t * 0.6 + k as f32 * 2.1;
        let x = 640.0 + 420.0 * phase.sin();
        let y = 330.0 + 140.0 * (phase * 1.3).cos();
        layer.add_shape(CircleShape::new(x, y, 90.0, ShapeOptions { color: Some(color), is_filled: true, ..ShapeOptions::default() }).unwrap());
    }
```

Notice that the canvas's classes carry only position and size: any frame on the canvas or its container - a ring, a border, rounded corners, a background - shows as part of the drawing. The component sits inside a `WebGpuBoundary`, so the animation is optional: a browser without WebGPU shows the page alone, with no message. The recipes are [Rebuild a session from the frame's time and never read a clock](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md#rebuild-a-session-from-the-frames-time-and-never-read-a-clock) and [Float an animation on the web page through a frameless transparent canvas](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md#float-an-animation-on-the-web-page-through-a-frameless-transparent-canvas).

### Render-time looks: as authored, a line drawing, flat colors

A LOOK is chosen when a session is rendered, on the `SessionRenderOptions` given to `render_with`; the scene never changes, so the same session can be drawn with another look the next frame, or twice in one frame. `paint` is `SessionPaint::AsAuthored` (the default), `SessionPaint::Line(LinePaint)` - every fill becomes its outline in one line style, and `with_fill(paper)` fills shapes under their outlines so nearer shapes hide the lines behind them - or `SessionPaint::Flat`, every fill one solid color. `effects: false` draws everything without blur, glow and shadow, and `authored_layers` lists layers drawn exactly as authored whatever the look. From [paint_override.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/paint_override.rs):

```rust
/// The line look of the scene's settings.
pub fn ink(width: f32, fixed: bool, paper: bool) -> LinePaint {
    let mode = if fixed { StrokeWidthMode::Fixed } else { StrokeWidthMode::ScalesWithElement };
    let paint = LinePaint::new(PathStrokeStyle::new(width, PathStrokeStyleOptions { width_mode: mode, ..Default::default() }).unwrap(), Color::from_rgb(28, 28, 40));
    if paper {
        paint.with_fill(Color::from_rgb(250, 247, 238))
    } else {
        paint
    }
}
```

```rust
    fn options(&self, look: usize, target: RectangleF) -> SessionRenderOptions {
        let s = &self.settings;
        let paint = match look {
            1 => SessionPaint::Line(ink(s.get("line-width"), s.on("fixed"), false)),
            2 => SessionPaint::Line(ink(s.get("line-width"), s.on("fixed"), true)),
            3 => SessionPaint::Flat,
            _ => SessionPaint::AsAuthored,
        };
        let authored_layers = if s.on("keep-logo") { vec!["Logo".to_string()] } else { Vec::new() };
        SessionRenderOptions { target: Some(target), paint, effects: s.on("effects"), authored_layers, ..Default::default() }
    }
```

Shapes, text, SVG documents and Lottie animations all take the look. Masks are never repainted, so a masked element keeps its shape in every look, and the background and the two overlays are never repainted either. A line style with `StrokeWidthMode::Fixed` gives one line weight over the whole drawing. The recipes are [Build a rich test drawing with gradients, effects, a mask and a frame vignette](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md#build-a-rich-test-drawing-with-gradients-effects-a-mask-and-a-frame-vignette) and [Draw one session three ways: as authored, as a line drawing, flat](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md#draw-one-session-three-ways-as-authored-as-a-line-drawing-flat).

### Blend modes and opacity

`SessionRenderOptions` also carries `blend` - `SessionBlendMode::Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten` or `Add` - and `opacity`. The session's whole picture is combined as ONE group with what was drawn before it in the SAME scene. From [session_blend.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/session_blend.rs), a picture drawn first and an ink-on-paper texture multiplied over it:

```rust
        for (p, mode) in panels {
            let target = part(&self.frame, p.x, p.y, p.width, p.height, width, height);
            match mode {
                Some(blend) => {
                    self.picture.render_with(scene, width, height, &SessionRenderOptions { target: Some(target), ..Default::default() });
                    self.texture.render_with(scene, width, height, &SessionRenderOptions { include_background: top_background, target: Some(target), blend, opacity, ..Default::default() });
                }
                None => self.texture.render_with(scene, width, height, &SessionRenderOptions { include_background: top_background, target: Some(target), opacity, ..Default::default() }),
            }
        }
```

Other canvas layers are not the backdrop: a 3D scene on a lower canvas layer does not take part in a Multiply. The render opacity fades the background too, where `set_opacity` fades the layers over an unfaded background; the two multiply. Blend modes can also be set on a layer (`layer.set_blend_mode`) or an element (`with_blend_mode`) - a layer's costs nothing more, an element's costs a group and a backdrop copy each, so use it for a few elements, not thousands. The recipe is [Draw one session over another with a blend mode and an opacity](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md#draw-one-session-over-another-with-a-blend-mode-and-an-opacity).

### Wipes between two renders

`SessionWipe { progress, edge, softness }` joins ANY TWO RENDERS - two sessions, or one session rendered twice with different looks. At progress 0 only the first is drawn, at 1 only the second; in between the edge has traveled that fraction of the way, with a soft band where the two blend. `WipeEdge::Line { angle_degrees }` is a straight edge traveling in that direction (0 left to right, 90 top to bottom) and `WipeEdge::Circle { center }` an iris. From the AGENT-README:

```rust
let p = Easing::evaluate(EasingKind::CubicInOut, ((frame.info.time % 4.0) / 3.0).min(1.0)) as f32;
SessionWipe::new(p, WipeEdge::Line { angle_degrees: 30.0 }, 0.06 * w as f32).render_sessions(scene, w, h,
    (&session, &SessionRenderOptions::default()),
    (&session, &SessionRenderOptions { paint: SessionPaint::Line(ink.clone()), ..Default::default() }));
let iris = SessionWipe { progress: p, edge: WipeEdge::Circle { center: PointF::new(x, y) }, ..SessionWipe::default() };
iris.render(scene, RectangleF::new(0.0, 0.0, w as f32, h as f32),
    |scene| day.render_with(scene, w, h, &day_options), |scene| night.render_with(scene, w, h, &night_options));
```

`render_sessions` takes two sessions with their options; `render` takes two closures that record into the scene. The area, the iris center and the softness are CANVAS PIXELS, so scale the softness with the canvas for the same look at every size, and the progress is the application's to animate from the frame's time. For an iris that closes, swap the renders and run the progress from 1 to 0. A multiplied second session blends with what is UNDER the wipe: to multiply it over the first, draw the first session once underneath as well, then wipe - the sample's [wipe.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/wipe.rs) does exactly that. While 0 < progress < 1 both renders are drawn in full. To move between two layers of ONE session, layer transitions remain the tool. The recipe is [Wipe between two renders with a soft straight edge or an iris](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md#wipe-between-two-renders-with-a-soft-straight-edge-or-an-iris).

## Render statistics and performance

### What a frame drew and cost

`AnimationLayer::control().stats()` returns the last frame's `RenderStats`: the renderer's counters (draws, culled, cache hits and misses, offscreen and folded groups, draw calls, passes, vertices, unsupported), what was uploaded this frame (pictures, ownership color tables, stroke sets, tips), the stroke sets' and checkpoints' counters, the water's ripples evaluated and skipped, the coverage-text counters, and the CPU milliseconds of the frame - `record_ms`, `build_ms`, `encode_ms` and their sum, `cpu_ms()`. Take `control()` before the layer is moved into a wrapper. From [page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/page.rs), a smoothed frame cost and the counters as one line:

```rust
        view.cpu_ms_smoothed = if view.cpu_ms_smoothed == 0.0 { stats.cpu_ms() } else { 0.9 * view.cpu_ms_smoothed + 0.1 * stats.cpu_ms() };
```

```rust
            p { id: "demo-stats", class: "mt-1 font-mono text-xs text-slate-400 break-all",
                "draws={stats.draws} culled={stats.culled} cache_hits={stats.cache_hits} cache_misses={stats.cache_misses} cached={stats.cached} fill_batches={stats.fill_batches} draw_calls={stats.draw_calls} passes={stats.passes} offscreen={stats.offscreen} folded={stats.folded} backdrop_copies={stats.backdrop_copies} vertices={stats.vertices} unsupported={stats.unsupported}"
            }
```

Browsers coarsen `performance.now()`, so read an average over many frames, as the smoothing does. The timings are a measurement only - nothing drawn may read them - and they leave out the GPU's own time and the other layers of the canvas. `control.set_gpu_timing(true)` times the layer's work on the GPU (`stats().gpu_ms`, from a frame a few frames old) where the device has the `TIMESTAMP_QUERY` feature: ask for it as an optional feature through `set_page_gpu_options`, and where the browser does not grant it, `gpu_ms` stays `None` - never an error. The recipes are [Show the renderer's statistics and a smoothed frame cost](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md#show-the-renderers-statistics-and-a-smoothed-frame-cost) and [Show the renderer's statistics as a scene's read-outs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md#show-the-renderers-statistics-as-a-scenes-read-outs).

### What costs what

| Work | What it costs, and the lever |
| --- | --- |
| Geometry | Flattened outlines are cached in each shape's own space, so a shape that only moves, turns or scales costs no re-flattening; a morph, a trim, a boiling sketch or a moving fixed-width stroke is re-flattened each frame. The number of tessellated vertices (`RenderStats::vertices`) is the best predictor of frame time. `control.set_geometry_cache_budget(bytes)` sets the cache's memory budget |
| Effects | Each element, group or layer with effects is drawn offscreen with several passes; a wide blur is computed at a coarser resolution. The fixed part - target, resolve and composite at full resolution - is what a full-canvas effect costs most |
| Nesting | Effects nest at most three offscreen levels deep; deeper ones are drawn without their effects and counted in `unsupported`. A blended session, a soft wipe, a faded stroke set and an outside mask or matte each take levels |
| Mix modes | A group with a mix mode copies the target below it first: use them on a few groups, not hundreds |
| Canvas size | Offscreen work grows with the canvas's device pixels - at a device pixel ratio of 2, a 1280 x 720 canvas is 2560 x 1440 pixels. Keep offscreen groups few, each no larger than its content |
| Small drawings on a large canvas | `control.set_content_sized_targets(true)` makes the renderer's offscreen targets cover the drawing's box instead of the canvas, so memory and fill work follow the drawing (opt-in) |
| Pictures | Each new `ImageSource` is a whole upload; reuse one while its pixels stay the same, and re-color an ownership map with `with_colors` |
| Strokes | Many brushstrokes belong in ONE stroke set; make a set once and keep it. A large still painting at a high pixel ratio is cheaper from its checkpoints |
| Picture targets | A whole second drawing each frame: half the canvas size or less is plenty for a color or water source |

## Pitfalls

- **Referencing the package from the backend or the frontend.** The archive is copied beside the program that references it; reference it from the BUILD PROGRAM, or materializing fails with a `FileNotFoundException` naming the crate archive.
- **Calling `AnimationCrates.Register()` after `MaterializeAsync`.** The bundle is then not part of that build, and the frontend's dependency is "no matching package". Register first.
- **Naming `kurbo`, `peniko` or another crate the package carries in the frontend's own `Cargo.toml`.** The vendor folder holds only the version the package carries, and the platform's strict rule refuses another. Use `codebrix_webgpu_animation::kurbo` and `::peniko`.
- **Reading a clock in an animation layer** - a performance timer, a counter of frames. Set the session's time from `frame.info.time`, and seek a playback controller to it, so pausing the host's clock stops the animation with everything else.
- **Building the time from `frame.info.delta`.** The first frame, the frame after a seek and the frame after a resume have a delta of 0, so such a time misses every seek. Seek to `frame.info.time`.
- **Drawing text before a font is registered.** There is no system font and no fallback: making text fails with "No font is registered: ...". Register the bytes first, and give every session a clone of the one `FontRegistry`.
- **Several weights of a variable font under one family name.** One registration is one instance; without a family-name override every instance answers to the font's own name and the first one wins.
- **Expecting the background from `render`.** A session drawn as a layer leaves its background out by default; call `render_with_background`, or `render_with` with `include_background: true`.
- **Writing an options struct literal without `..Default::default()`.** The structs gain fields and such code stops compiling. `SessionRenderOptions` is not `Copy`: clone it to use it twice.
- **Binding `Rotation` or `Scale` without an anchor.** The element turns about (0, 0); bind `Anchor` to its center with a one-key track.
- **Reading bounds before `set_time`.** The bindings are applied there.
- **Counting characters in UTF-16 units.** Text positions are UTF-8 byte offsets into the Rust string.
- **Expecting mixed-direction text to be reordered.** A line is shaped in the direction of its first strong character; there is no bidirectional reordering.
- **A matte layer name the session does not have.** It covers nothing and is reported once: read `session.take_reports()` after drawing and log the messages.
- **Forgetting the active layer.** `draw_*`, `draw_particles`, `draw_lottie` and `draw_captions` add to the ACTIVE layer, which is the layer added last; call `set_active_layer` first.
- **Making a new picture every frame.** Each new `ImageSource` or `OwnershipShape::new` is a whole upload; reuse the picture, and re-color a map with `with_colors`.
- **Handing a JPEG that relies on its EXIF orientation.** The orientation is not applied; rotate the picture before saving, or turn the `ImageShape`.
- **Listing a picture target's layer above the layers that read it.** They then see the previous frame's picture, a transparent one on the first frame.
- **Expecting a multiplied second session of a wipe to multiply with the first render.** It blends with what is under the wipe; draw the first session underneath as well, then wipe.
- **Drawing something that changes every frame BELOW a checkpointed stroke set**, or moving the painting on screen. The cache then never holds; draw changing things above the painting.
- **A stroke set whose `FollowElement` anchors name elements on another layer or in another group.** The strokes take the element's own transform only, not its parents'.
- **Handing an HDR texture to a stroke pickup**, or an `Rgba8Unorm` texture with `SrgbEncoded` that the page also draws as a picture. Tone-map HDR first; for a texture also shown, use `Rgba8UnormSrgb` with `PictureEncoding::Linear`.
- **Using a mix blend mode on many groups.** Each copies the target below it; use them on a few groups.
- **Drawing an SVG symbol that declares no size around (0, 0).** Only the part below and right of the origin shows; set `shape.source = svg.natural_source()`.
- **Handing the crate a `.lottie` archive.** dotLottie is not read; unpack it on the backend and pass the animation JSON inside it.
- **Expecting simulated water to rewind.** Only the ripple field and pictures drawn from the time are exact under seeking.
- **Leaving the Animation crates' notices out of the site.** Serve `AnimationCrates.ReadNotices()` with the platform's and the WebGpu package's notices.

## Related

- [WebGpu](WebGpu.md) - the canvas host the animation layer draws in: the device, `WebGpuBoundary` for the no-WebGPU path, the one clock with its named points, input, and layers
- [Graphics3D](Graphics3D.md) - 3D scenes on the same canvas and clock; a 3D scene reaches the animation crate as a plain texture, for live stroke colors or water
- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - choosing and combining the add-ins, building an animation player application, and authoring long animations as code with natively tested timing
- [13 - Splitting for size and speed](../13-splitting-for-size-and-speed.md) - keeping the animation crate out of the download of the pages that do not use it, behind its own application or a lazily loaded piece
- [CodeBrix.WebPlatform.WebGpu](../../libraries/CodeBrix.WebPlatform.WebGpu.md) - the library page for the repository's three packages
- [Plotter](Plotter.md) - charts whose text is drawn with the animation crate's font registry
- [CodeBrix.Imaging](../../libraries/CodeBrix.Imaging.md) - what GraphicsDemo's backend decodes pictures with before sending them in the picture-pixels form

## The sample

The "animation" frontend of [GraphicsDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo), in [samples/GraphicsDemo/frontends/animation](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo/frontends/animation), is a catalog of scenes drawn by the Animation crate on the page's clock: a scene for each area of the crate, scenes of SVG documents that animate themselves and of Lottie files, feature scenes with controls for render-time looks and wipes, fixed-width strokes, the sketch settings, ownership colors, stroke sets and their planning, live color pickup from a 3D scene, the surface finish, checkpoints and stroke-level transitions, and water scenes - ripples on a pool floor where a click drops a stone and scrubbing back removes its ring, a reflection below a waterline, a painted pond and a simulated pond that cannot be rewound. Keys pause, seek and move between scenes, buttons and a scrubber do the same, and a debug overlay shows the timecode and the active cues. Every font, picture, caption file, SVG document and Lottie file is a resource of the backend that reaches the frontend through API calls.

| | |
| --- | --- |
| Scenes | [frontends/animation/src/demo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo/frontends/animation/src/demo) - one file per scene, plus `page.rs` (the page and the canvas layer), `mod.rs` (the catalog) and `kit.rs` (the shared constructors) |
| Start-up | [frontends/animation/src/main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/main.rs) - fonts, pictures, captions, SVG and Lottie files fetched from the backend once |
| Backend | [samples/GraphicsDemo/backend](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo/backend) - the files the scenes read, and pictures decoded into the picture-pixels form |
| Build program | [samples/GraphicsDemo/build/GraphicsDemo.BuildFrontend](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo/build/GraphicsDemo.BuildFrontend) - the registration and the notices |

From `samples/GraphicsDemo`, `dotnet run --project build/GraphicsDemo.BuildFrontend -- run` starts the backend at `http://localhost:5220/`, with the animation frontend at `/animation`; `build animation` and `serve animation` work on that application alone. [17 - Reference applications](../17-reference-applications.md) describes the whole sample.

## Documentation and source

| Document | Where |
| --- | --- |
| Complete API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/AGENT-README.txt) - "THE codebrix-webgpu-animation CRATE" |
| The repository's overview | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/README.md) |
| Map of every README in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/README-INDEX.txt) |
| Every blueprint recipe, by file | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Index.md) |
| A frontend that uses the whole crate, compiled by the tests | [frontend-main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/tests/CodeBrix.WebPlatform.WebGpu.Animation.Tests/Materialize/frontend-main.rs) |
| A frontend with a Graphics layer under an Animation layer | [frontend-both-main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/tests/CodeBrix.WebPlatform.WebGpu.Animation.Tests/Materialize/frontend-both-main.rs) |
| The registration's tests | [AnimationCratesTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/tests/CodeBrix.WebPlatform.WebGpu.Animation.Tests/AnimationCratesTests.cs) |
| Package | [`CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever) |

The twelve Animation blueprint files:

| File | Holds |
| --- | --- |
| [Animation-SessionsLayersAndTime](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md) | Where to start: fonts, scenes, layers, second sessions, a catalog on one clock, keys, named points, the overlay and statistics, easing, timelines, playback, tracks and time windows |
| [Animation-FillsPathsAndEffects](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md) | Ramps and gradients, paths drawn on, trimmed, dashed, traveled, morphed, combined and inflated, effects, GPU frame operations and transitions, noise, particles, motion blur |
| [Animation-TextAndCaptions](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md) | Lines, variable fonts, kerning, paragraphs, ellipsis, outlines, typewriter, reveals, staggers, captions |
| [Animation-CamerasMasksAndSafeAreas](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md) | Cameras with parallax, zoom and roll, clips and masks, moving masks, safe areas and layouts for several frame shapes |
| [Animation-PicturesAndSprites](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md) | The picture-pixels form, PNG and JPEG files, pictures painted in code, pixel art, animated pictures, sprite sheets |
| [Animation-FormationsAndCombinedMotion](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md) | Text on and along paths, trains, rolling, formations, combined bindings, anchors, path queries, bool tracks, hidden mattes |
| [Animation-WipesBlendsAndLooks](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md) | Sessions rebuilt from the time, floating on the page, fixed-width strokes, sketched lines, looks, blends, wipes |
| [Animation-VectorSceneAndCoverageText](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md) | The `VectorScene` door, coverage text, missing characters, statistics as read-outs |
| [Animation-SvgAndLottie](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md) | SVG parts and the document's own animation, reports, Lottie playback, markers and image layers |
| [Animation-BrushStrokesAndOwnershipMaps](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md) | Single brushstrokes, hard-edged masks, ownership maps, mosaics, keyframe players |
| [Animation-PaintingWithStrokeSets](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md) | Stroke sets, tips, planning, palettes and Oklab, live pickup, anchors, boil and flow, transitions, surface finish, checkpoints |
| [Animation-WaterRipplesAndReflections](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md) | Ripple fields, clicks that drop stones, floating things, reflections, painted water, simulated water |

The package is Apache-2.0, and the third-party crates it carries keep their own permissive licenses, listed with their license texts in the notices file the package hands to the build program. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [Graphics3D](Graphics3D.md) - 3D scenes on the same canvas and clock
- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - combining the add-ins and building an animation player application
- [WebGpu](WebGpu.md) - the canvas host, the boundary and the clock every animation layer runs in
- [CodeBrix.WebPlatform.WebGpu on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu) - source, tests, the GraphicsDemo sample and the blueprints
