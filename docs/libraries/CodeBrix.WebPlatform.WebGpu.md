<sub>[CodeBrix](../../README.md) › [Libraries](README.md) › CodeBrix.WebPlatform.WebGpu</sub>

# CodeBrix.WebPlatform.WebGpu

**CodeBrix.WebPlatform.WebGpu brings WebGPU to the Rust-to-WebAssembly browser frontend of a CodeBrix.WebPlatform application, for showing 3D graphics, scenes and animations in the browser window.** Three packages, built and published together, carry three Rust crates: `codebrix-webgpu`, the GPU canvas with its layers, clock, input and text; `codebrix-webgpu-graphics`, 2D and 3D graphics with glTF models, lights, shadows and water; and `codebrix-webgpu-animation`, real-time 2D animation with SVG documents, Lottie animations and painterly strokes. Each package brings its crate to the frontend as a crate bundle that the application's build program registers, so the frontend still builds offline with nothing to download. These are the WebAssembly frontend add-ins for CodeBrix.WebPlatform, and the low-level `wgpu` API always stays available beside everything built on it.

| | |
| --- | --- |
| **Repository** | [ellisnet/CodeBrix.WebPlatform.WebGpu](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu) |
| **Packages** | [`CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever) |
| **License** | Apache License 2.0; see [License](#license) |
| **Requires** | .NET 10 or later, and what every CodeBrix.WebPlatform application requires: the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for. Nothing more is installed for WebGPU. Running the frontend needs a browser with WebGPU and a GPU adapter it will hand out. Every package pins `CodeBrix.WebPlatform.Core` at an exact version; Graphics and Animation also pin the WebGpu package of the same build |
| **Use it from** | CodeBrix.WebPlatform web applications, through the [WebGpu](../webplatform/add-ins/WebGpu.md), [Graphics3D](../webplatform/add-ins/Graphics3D.md) and [Animation](../webplatform/add-ins/Animation.md) add-ins |

## What it does

The WebGpu package and its crate `codebrix-webgpu`:

- Requests the WebGPU context that owns or shares the device, and shows a "WebGPU is not available" message - or leaves optional GPU content out entirely - where the browser gives no adapter.
- Hosts one canvas component with its frame loop and input: pointer buttons, pointer kind and modifier keys, tap counts for double-clicks and double taps, and key events with the key's name, its physical position and whether the press is an auto-repeat.
- Stacks layers of independent renderers on one canvas with one clock - pause, resume, speed, named points in time - and a time scale per layer. The clock follows the platform's shared timeline when another package, such as the audio engine, registers one.
- Draws on a transparent canvas "on the page", where the page shows through wherever nothing is drawn, or on a decorative canvas that takes no input and lets the pointer through.
- Decodes PNG and JPEG files into pixels, each format by its own function, so an application carries only the decoder it calls.
- Handles text from the font bytes the application supplies - never a system font, no fallback font - with shaping, kerning and ligatures, measuring, glyph outlines, an incremental glyph atlas, and paragraphs wrapped, aligned, limited and shrunk to fit a box.
- Installs one uncaptured-error handler per device with any number of readers, so several libraries can share one device.

The Graphics package and its crate `codebrix-webgpu-graphics`:

- Wraps the graphics context, buffers, textures, samplers, shaders, bind groups, the render pipeline builder, frames and render passes, drawing as a layer of the canvas host, with built-in WGSL shaders compiled by the browser.
- Draws 2D sprites and shapes with the `SpriteBatch` - atlases, tint, rotation, scale, a transform stack, one draw call per texture run - which also draws text from the glyph atlas.
- Draws lit 3D meshes with the `MeshRenderer`, perspective and orthographic cameras, an orbit controller driven by the canvas's input, world-to-canvas projection for labels, and rays from a canvas point for picking.
- Reads glTF models in the browser - `.gltf` and `.glb` files served as they are - and draws them with physically based shading through the `ModelRenderer`, with skinning, morph targets and animation playback on the GPU. A binary model-data format, with a .NET writer, carries models an application makes in .NET.
- Lights scenes with point lights, spotlights and shadows of the sun and of spotlights, image-based light from a procedural sky or an HDR panorama, a skybox, an HDR render path and tone mapping.
- Culls to the view frustum and chooses levels of detail that dissolve into one another, with 4-sample anti-aliasing switchable between frames.
- Adds bloom, a glow layer, GPU particle systems, water (a simulated wave field, open-water waves and a water surface with refraction, caustics and reflections), animated textures, render bundles, compute and indirect draws, GPU timings and texture readback.

The Animation package and its crate `codebrix-webgpu-animation`:

- Animates a drawing session of calibrated units with layers of shapes, paths, gradient fills, strokes and dashes, text in fonts given as bytes, pictures and sprite sheets, masks and blur, glow and drop-shadow effects.
- Drives every property through the animation model: keyframe tracks with per-segment easing bound to elements, layers and a camera with parallax, timelines with cues and markers, and a playback controller.
- Moves paths - drawn on by their trims, followed, morphed, combined and queried - and sets text as revealed, staggered, along a path, or as SRT and WebVTT captions placed against the frame or a safe-area guide.
- Draws SVG documents as elements whose parts are animated by id and which play their own SMIL and CSS animations, and plays Lottie animations at the session's time.
- Applies render-time looks and soft wipes between renders, fixed-width and sketched strokes, painterly stroke sets of tens of thousands of brushstrokes in one GPU draw, and water seen through ripple fields, reflections and caustics.
- Renders all of it with the crate's own GPU renderer for 2D vector content, as a layer of the canvas host over whatever the layers below drew - a 3D scene of the Graphics package, for example.

Every package hands the generated third-party notices of its crates to the build program, to serve with the site.

## When to use it

Use the WebGpu package whenever a CodeBrix.WebPlatform frontend draws on the GPU: a canvas with layers of your own `wgpu` code, an animated hero on a content page, GPU text and sprites. Add the Graphics package for 3D scenes and models, and the Animation package for real-time 2D animation, motion graphics and painterly pictures. An application may use Graphics or Animation, or both; neither depends on the other, and only the application puts their renderers together, on one canvas with one clock.

Other members of the family build on these crates: [CodeBrix.WebPlatform.Plotter](CodeBrix.WebPlatform.Plotter.md) draws its charts with the Animation crate, and [CodeBrix.WebPlatform.GameEngine](CodeBrix.WebPlatform.GameEngine.md) draws its games with the canvas host and the Graphics crate's sprite batch.

What these packages do not do:

- No WebGL and no native backends: the crate set carries WebGPU for the browser only. A browser without WebGPU gets no adapter, and the frontend shows its message.
- No JavaScript of their own and no pre-compiled WebAssembly: the crates are compiled into the application's own WebAssembly file.
- `codebrix-webgpu` does not hide `wgpu`: a renderer draws with the `wgpu` API itself.
- No code that talks to the application's backend, and no fetching: models, pictures, fonts, captions, SVG documents and Lottie JSON are bytes the application hands over.
- No sound: the clock plays sounds at its named points, and a layer reads their analysis, only through a sound provider registered by another package or the application.
- The animation crate writes no image files and no frame sequences, and ships no artwork and no brush styles.
- Nothing registers itself.

## Getting started

```bash
dotnet add package CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever
```

Add the package to the application's build program - the program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend. A build program that uses the graphics crate references `CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever` instead, and one that uses the animation crate references `CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever`; each brings the WebGpu package with it as a dependency, and a program may reference both. The package IDs carry the license suffix and the namespaces do not:

| Package ID | Assembly and namespace | Registration call |
| --- | --- | --- |
| `CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever` | `CodeBrix.WebPlatform.WebGpu` | `WebGpuCrates.Register()` |
| `CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever` | `CodeBrix.WebPlatform.WebGpu.Graphics` | `GraphicsCrates.Register()` |
| `CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever` | `CodeBrix.WebPlatform.WebGpu.Animation` | `AnimationCrates.Register()` |

Register the crates in the build program before anything is materialized. `GraphicsCrates.Register()` and `AnimationCrates.Register()` each register the WebGpu crates first:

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

The frontend then names the crates it draws with in its own `Cargo.toml`, at the versions the packages carry:

```toml
[dependencies]
codebrix-webgpu = "..."
codebrix-webgpu-graphics = "..."
```

A page asks for the context, then shows the canvas with its layers and clock - or the standard message where WebGPU is not available:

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

`Scene` and `Titles` are the application's renderers: each implements `CanvasRenderer` and draws with the `wgpu` device directly.

## Key concepts

### Three packages, one family

The three packages are built and published together with one version. Each depends on `CodeBrix.WebPlatform.Core` at exactly the platform version its crates were chosen against, and Graphics and Animation each depend on exactly the same version of the WebGpu package. Neither carries a copy of the `wgpu` crates: both build on `codebrix-webgpu`. Use them with the CodeBrix.WebPlatform packages of the version they pin.

### Crate bundles and the build program

Each package carries its crates as one archive and copies it beside the build program. The registration call hands the archive to the platform's frontend build as a named bundle - `"webgpu"`, `"webgpu-graphics"`, `"webgpu-animation"` - which writes the crates into the frontend's vendor folder beside the platform's own, so the frontend builds offline. Crates shared with the platform are kept at the platform's exact versions and content, which meets the platform's strict rule for crate bundles. [Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) explains crate bundles in full.

### WebGPU only, and the boundary

There is no WebGL fallback. `GpuContext::request` either gives a context or a reason, and `WebGpuUnavailable` shows the standard message. For optional GPU content, `WebGpuBoundary` makes its children only where WebGPU works and shows its `fallback`, or nothing, elsewhere; the children read the context with `use_gpu()`, and every boundary of a page shares one request to the browser.

### Layers and one clock

A `WebGpuCanvas` draws a `CanvasLayers` stack of renderers, each a `RendererHandle` around a `CanvasRenderer` of the application's own. The host clears; layers load and draw over what the layers below drew, in premultiplied linear color through the sRGB view. One `CanvasClock` drives every layer: pausing, resuming, speed and named points apply to all of them, so a layer draws from the frame's time (`frame.info`), never a clock of its own.

### Low-level wgpu always stays available

`codebrix-webgpu` hands out the device, the queue, the surface and every frame's texture, and re-exports `wgpu` and `glam`, so a frontend need not name them. A frontend that names `wgpu` itself uses the version the package carries with `default-features = false` and the features `std`, `webgpu` and `wgsl`; shaders are WGSL, compiled by the browser.

### Text from bytes

`codebrix_webgpu::text` reads fonts from bytes the application supplies, shapes and measures text, rasterizes glyphs into an incremental atlas that lays strings out as textured quads, and lays out paragraphs. An application may supply and use fonts of its own. A paragraph's origin is its first baseline, and characters the font lacks are drawn as its own `.notdef` glyph and reported.

### Models from the backend

The graphics crate reads `.gltf` and `.glb` files itself, in the browser, with `GltfDocument::parse` and one `GltfModelSet` per scene, so textures are shared and uploaded once. For models a backend or a .NET tool makes in code, the Graphics package's .NET assembly holds the model-data types and `ModelDataWriter` in `CodeBrix.WebPlatform.WebGpu.Graphics.Models`; the backend serves the blob from a `[WireFile]` action and the crate's reader loads it.

### Animation on the host's clock

The animation crate's `DrawingSession` holds layers of shapes, text, pictures, SVG documents and Lottie animations. An `AnimationLayer` sets the session's time from the frame's time and renders it into the crate's `VectorScene`, so pausing the host's clock stops the animation with everything else on the canvas.

### Notices for a built site

The crates are compiled into the application's WebAssembly file, so their notices belong with the site, and the platform's notices do not cover them. `WebGpuCrates.ReadNotices()`, `GraphicsCrates.ReadNotices()` and `AnimationCrates.ReadNotices()` return them for the build program to write beside the built site after every build.

## Examples

Optional WebGPU content that is left out where the browser has no WebGPU - or replaced by a picture - from the repository's README:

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

2D shapes animated on the canvas with the Animation crate, after the build program calls `AnimationCrates.Register();` and the frontend names `codebrix-webgpu-animation`, from the repository's README:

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

A complete build program that registers the WebGpu crates, checks the machine, materializes, builds and writes the notices, from the repository's AGENT-README:

```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using CodeBrix.WebPlatform.FrontendBuilder;
using CodeBrix.WebPlatform.FrontendBuilder.Crates;
using CodeBrix.WebPlatform.WebGpu;

public static class Program
{
    public static async Task<int> Main()
    {
        WebGpuCrates.Register();

        var frontend = new PlatformFrontend(new PlatformFrontendOptions
        {
            FrontendDirectory = "frontend",
            BackendProjectPath = "backend/MyApp.Api/MyApp.Api.csproj",
        });

        var report = await frontend.CheckPrerequisitesAsync();
        if (!report.IsReady)
        {
            return 1;
        }

        var materialized = await frontend.MaterializeAsync();
        foreach (var bundle in materialized.CrateBundles)
        {
            Console.WriteLine(bundle.Origin + ": " + bundle.AddedCrates.Count + " crates added");
        }

        // the site, into the backend project's frontend-built/ folder
        await frontend.BuildAsync(FrontendConfiguration.Release, "backend/MyApp.Api");
        frontend.WriteBuiltFile("backend/MyApp.Api", "THIRD-PARTY-NOTICES.txt",
            File.ReadAllText("THIRD-PARTY-NOTICES.txt") + "\n\n\n"
                + PlatformCrates.ReadNotices() + "\n\n\n"
                + WebGpuCrates.ReadNotices(),
            FrontendConfiguration.Release);
        return 0;
    }
}
```

Two independent layers on one clock, with a named point in time and a pause button, trimmed from the AGENT-README's second complete example (`Scene` and `Overlay` are the application's renderers):

```rust
#[component]
fn Stage(context: GpuContext) -> Element {
    let clock = use_hook(|| {
        let clock = CanvasClock::new();
        clock.define_point("title in", 4.0);
        clock
    });
    let layers = use_hook(|| CanvasLayers::new(vec![
        RendererHandle::new(Scene::new()),               // bottom
        RendererHandle::new(Overlay { pipeline: None }), // over it
    ]));
    let pause = {
        let clock = clock.clone();
        move |_| { clock.toggle(); }
    };
    rsx! {
        WebGpuCanvas { context, layers, clock: clock.clone(),
                       class: "w-full aspect-video touch-none",
                       label: "The scene, with titles over it" }
        button { onclick: pause, "Pause or resume" }
    }
}
```

The overlay draws only once `frame.point_reached("title in")` is true, so pausing the clock before the fourth second holds it back as well.

## Using it in a CodeBrix.WebPlatform application

Three add-in pages hold the depth: [WebGpu](../webplatform/add-ins/WebGpu.md) for the GPU canvas - the device and surface, the no-WebGPU path, the frame loop, layers, shaders, text and sprites; [Graphics3D](../webplatform/add-ins/Graphics3D.md) for scenes, models, lights, shadows, picking, culling, particles, water and glow, and delivering models from the backend; and [Animation](../webplatform/add-ins/Animation.md) for sessions, layers and time, shapes and paths, text and captions, cameras and masks, pictures, painting and strokes, water, SVG and Lottie, wipes and looks. Around them, the track covers the rest of a graphics application:

| Chapter | What it adds for GPU graphics |
| --- | --- |
| [03 - Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) | Where the build program registers crate bundles, and how the frontend's `Cargo.toml` names a bundle's crate |
| [07 - Files, downloads and generated documents](../webplatform/07-files-downloads-and-generated-documents.md) | File answers, file sources and entity tags - how models, pictures, fonts and documents reach the page |
| [11 - Security and sign-in](../webplatform/11-security-and-sign-in.md) | The Content-Security-Policy every canvas draws under |
| [13 - Splitting for size and speed](../webplatform/13-splitting-for-size-and-speed.md) | Keeping heavy GPU engines behind lazy loading, or in a frontend application of their own |
| [15 - Graphics, animation, games, sound and charts](../webplatform/15-graphics-animation-games-sound-and-charts.md) | The structure of a real-time 3D application, an animation player application, GPU pieces inside content pages, and combining the add-ins |

## Pitfalls

- Referencing a package only from the backend or another project. The archive is copied beside the program that references it; the symptom is a `FileNotFoundException` naming `webgpu-crates/webgpu-crates.zip` when the frontend is materialized.
- Calling `Register()` after `MaterializeAsync`. The bundle is then not part of that build, and the frontend's dependencies are "no matching package".
- Taking the packages with CodeBrix.WebPlatform packages of another version. The Core pin is exact; NuGet reports a conflict, or the strict rule stops the build.
- Leaving out `default-features = false` on a `wgpu` line of the frontend's own. The default features need native-backend crates the bundle does not carry.
- Naming a crate a package carries at another version in the frontend's own `Cargo.toml`. The vendor folder holds only that version; use the crates' re-exports instead.
- Calling `use_gpu()` in a component that is not inside a `WebGpuBoundary`. It panics; only the boundary's children can read it.
- Calling `set_page_gpu_options()` below the first `WebGpuBoundary`, or after it has appeared. Call it at the top of the root component.
- A layer that clears with `LoadOp::Clear`, or begins its pass with a clear color. That wipes the layers below; the host clears and layers load.
- sRGB-encoding color in a shader, or writing color that is not premultiplied. The view encodes; the convention is premultiplied.
- Reading each layer's own time, or a clock of its own in an animation layer. Draw from `frame.info` and the clock's named points, so pausing and speed apply to every layer.
- A canvas that stands still once a clock provider is registered. Its clock follows the shared timeline, which may wait for the sound's first user action; start the sound from a user action, or `set_follows_timeline(false)` on a clock that must run on frame time.
- Treating every `PointerUp` as a release. A canceled pointer arrives as a `PointerUp` with `cancelled: true`: end the drag, but count no click.
- Installing an uncaptured-error handler or a device-lost callback yourself. WebGPU keeps one of each per device; subscribe with `gpu.subscribe_errors()` or a `GraphicsContext`'s `take_errors()` instead.
- Handing `load_model` or `load_models` a `.glb` or `.gltf` file. They read model data only; read a glTF file with `GltfDocument::parse` and a `GltfModelSet`.
- One `GltfModelSet` per model of a scene. Textures are shared only within one set; keep one set for the scene.
- Drawing the skybox after all the models. It covers every blended part with only sky behind it: `end_opaque`, then the skybox, then `end_blended`.
- Drawing 3D into a canvas frame without a depth texture of the layer's own. The host has none; keep a `CanvasFrameTarget` and begin with `begin_canvas_frame_on`.
- Asking for the same file again every time a scene is opened. Keep the bytes for the life of the page.
- Leaving the crates' notices out of the site. Serve `WebGpuCrates.ReadNotices()` with the platform's, and the Graphics and Animation notices when those crates are used.

## Samples and tools in the repository

| Name | What it demonstrates | Where |
| --- | --- | --- |
| GraphicsDemo | A complete CodeBrix.WebPlatform application that uses all three packages the way any application does: one backend, one build program that registers the bundles, an assets project the backend serves, and two named frontend applications | [`samples/GraphicsDemo`](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo) |
| GraphicsDemo "graphics" | A scene for every area of the graphics crate: a model-viewer scene with animated actors under image-based light and tone mapping, two layers on one clock, every built-in shader compiled, sprites, GPU text, lit shapes, skinned and morph-target models, compute and indirect draws, models over the page, and feature demos of lights, shadows, culling, translucency, bloom, particles, picking, anti-aliasing, level of detail and water, with a frame-timings panel | [`samples/GraphicsDemo/frontends/graphics`](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo/frontends/graphics) |
| GraphicsDemo "animation" | A catalog of animation scenes on the page's clock with its keys - SVG documents that animate themselves and Lottie included - and feature scenes with controls for looks and wipes, strokes, stroke sets and their planning, live color pickup, checkpoints and water | [`samples/GraphicsDemo/frontends/animation`](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo/frontends/animation) |
| Package tests | Registration and the archives of each package, and frontends that use each crate - and both the graphics and animation crates together - compiled by the tests | [`tests`](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/tests) |
| glTF reference converter | The test-side converter that the graphics crate's glTF loader is checked against, value by value, on real model files | [`tests/CodeBrix.WebPlatform.WebGpu.Graphics.Tests.GltfReference`](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/tests/CodeBrix.WebPlatform.WebGpu.Graphics.Tests.GltfReference) |
| Library checker | The repository's license and vendoring gate, with its tests; maintainer material, not a package | [`libs/CodeBrix.WebPlatform.WebGpu.LibraryChecker`](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/libs/CodeBrix.WebPlatform.WebGpu.LibraryChecker) |

GraphicsDemo has its own solution, outside the root solution, and its own MAINTAINER-README.txt, which lists every scene; it runs with `dotnet run --project build/GraphicsDemo.BuildFrontend -- run` from its folder. It consumes the repository's packages and the platform's as published NuGet packages. Without WebGPU each application shows "WebGPU is not available in this browser".

The repository's blueprints are how-to recipes drawn from GraphicsDemo, one file per topic, each recipe with its code and the sample file it came from. Start at [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Index.md):

| Blueprint file | What it covers |
| --- | --- |
| [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ApplicationAndBuild.md) | The application around the GPU code: the solution, each frontend's files, the build program and its bundles, the page shell, security headers, two frontend applications behind one backend, and the tests |
| [BLUEPRINTS-GpuSetupAndSurfaces.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-GpuSetupAndSurfaces.md) | Getting a device and the canvas host on the page, the no-WebGPU message, layers on one clock, scenes, seeking and speed, named points and GPU errors |
| [BLUEPRINTS-DrawingAndShaders.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-DrawingAndShaders.md) | Drawing with the device yourself: raw `wgpu` and WGSL layers, input, textures, sprite batches, GPU text and paragraphs, render bundles, compute and timestamps |
| [BLUEPRINTS-ScenesAndModels.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ScenesAndModels.md) | Lit shapes and meshes, cameras, glTF models, levels of detail, culling, animation clips, skinning and morphs, picking and labels |
| [BLUEPRINTS-LightingAndEffects.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-LightingAndEffects.md) | Image-based light and skybox, the HDR path and tone mapping, lights and shadows, bloom, translucency, multisampling, particles and water |
| [BLUEPRINTS-ModelAndAssetDelivery.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ModelAndAssetDelivery.md) | How a scene's files get from the backend to the page, and keeping them for the life of the page |
| [BLUEPRINTS-Animation-SessionsLayersAndTime.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SessionsLayersAndTime.md) | Where to start with the Animation crate: fonts, scenes on one clock, easing, timelines, the playback controller and keyframe tracks |
| [BLUEPRINTS-Animation-FillsPathsAndEffects.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FillsPathsAndEffects.md) | Color ramps and gradients, paths drawn on and combined, shadows, glows, blurs, GPU passes, noise and particles |
| [BLUEPRINTS-Animation-TextAndCaptions.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-TextAndCaptions.md) | Lines and paragraphs of text, outlines, reveals and staggers, and captions from an SRT file |
| [BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-CamerasMasksAndSafeAreas.md) | Cameras with parallax, zoom and roll, clipping and masks, and safe-area guides |
| [BLUEPRINTS-Animation-PicturesAndSprites.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PicturesAndSprites.md) | Pictures as pixels or PNG and JPEG files, pixel art, pictures on tracks and sprite sheets |
| [BLUEPRINTS-Animation-FormationsAndCombinedMotion.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-FormationsAndCombinedMotion.md) | Text along paths, trains, rolling, formations, combined bindings and path queries |
| [BLUEPRINTS-Animation-WipesBlendsAndLooks.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WipesBlendsAndLooks.md) | Sessions on a transparent canvas, fixed-width and boiling strokes, looks, blends and wipes |
| [BLUEPRINTS-Animation-VectorSceneAndCoverageText.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-VectorSceneAndCoverageText.md) | Drawing straight on the `VectorScene`, and crisp coverage text for small labels |
| [BLUEPRINTS-Animation-SvgAndLottie.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-SvgAndLottie.md) | SVG documents and Lottie animations as session elements |
| [BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-BrushStrokesAndOwnershipMaps.md) | Brushstrokes painted on, hard-edged masks and ownership maps colored on the GPU |
| [BLUEPRINTS-Animation-PaintingWithStrokeSets.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-PaintingWithStrokeSets.md) | Painting with thousands of strokes in one GPU draw, planned, colored and drawn from checkpoints |
| [BLUEPRINTS-Animation-WaterRipplesAndReflections.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Animation-WaterRipplesAndReflections.md) | Ripples that stay exact under seeking, reflections and refraction through a simulated wave field |
| [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-NotYetCovered.md) | The topics GraphicsDemo does not demonstrate, so a gap is known rather than hidden |

## Documentation and source

| Document | Where |
| --- | --- |
| Overview (README) | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/README.md) |
| Complete API guide for all three packages (ships inside the packages too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/AGENT-README.txt) |
| How-to recipes from the sample | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Index.md) |
| Non-package content in the repository | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/EXTRAS-README.txt) |
| Map of every document in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/README-INDEX.txt) |
| Tests (worked examples of every package) | [tests](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/tests) |
| Samples | [samples/GraphicsDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo) |

XML documentation ships alongside each .NET assembly.

## License

CodeBrix.WebPlatform.WebGpu is licensed under the Apache License 2.0, and the license is also named in each package ID (`CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`, `CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever` and `CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever`). For the provenance and licensing of open source code included in this library, see [THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/THIRD-PARTY-NOTICES.txt) in the repository.

---

**Where to go next**

- [WebGpu add-in](../webplatform/add-ins/WebGpu.md) - the full guide to the GPU canvas in a CodeBrix.WebPlatform frontend
- [Graphics, animation, games, sound and charts](../webplatform/15-graphics-animation-games-sound-and-charts.md) - choosing among the graphics add-ins and combining them
- [Library catalog](README.md) - every CodeBrix library by topic
- [ellisnet/CodeBrix.WebPlatform.WebGpu on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu) - source, tests and the GraphicsDemo sample
