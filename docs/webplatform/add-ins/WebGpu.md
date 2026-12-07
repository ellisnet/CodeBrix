<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › WebGpu</sub>

# WebGpu

**The WebGpu add-in puts a WebGPU canvas into a CodeBrix.WebPlatform frontend: the page's one GPU device, a canvas host that runs the frame loop, layers of independent renderers on one clock, pointer, wheel and key input, the "WebGPU is not available" path, image decoding and GPU text.** It is a set of Rust crates - the crate `codebrix-webgpu` with `wgpu` and the crates it needs - that a NuGet package brings to your build program as a crate bundle, so the frontend compiles them into its own WebAssembly and still builds offline, with no JavaScript of its own. Low-level `wgpu` always stays in your hands: the canvas host gives every layer the device, the queue, the surface and each frame's texture, and re-exports `wgpu` itself.

| | |
| --- | --- |
| **Package** | [`CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever), referenced by the build program only |
| **Adds** | The crate `codebrix-webgpu`: `GpuContext`, `WebGpuCanvas`, `WebGpuBoundary`, `WebGpuUnavailable`, `CanvasLayers`, `CanvasClock`, the `CanvasRenderer` trait, `CanvasInput`, `KeyClaims`, the PNG and JPEG decoders, the text facility (`Font`, `GlyphAtlas`, paragraphs) and the maths types; re-exports of `wgpu` and `glam`. In .NET: `WebGpuCrates.Register()` |
| **Requires** | .NET 10 or later and a CodeBrix.WebPlatform build program with the platform packages of the version this package pins; Rust (rustup) with the `wasm32-unknown-unknown` target and the system linker Rust asks for, as every frontend needs. Nothing more is installed for WebGPU. Running the frontend needs a browser with WebGPU and a GPU adapter it will hand out |

The add-in is WebGPU only: there is no WebGL fallback and no native backend in the crates. A browser without WebGPU gets no adapter, and your page decides what the visitor sees instead - the standard message, a panel of your own, or nothing at all.

The three packages of the [CodeBrix.WebPlatform.WebGpu](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu) repository build on this one. [Graphics3D](Graphics3D.md) (`codebrix-webgpu-graphics`) adds buffers, textures, pipelines, the sprite batch, meshes, glTF models, lights, shadows and effects, drawn as a layer of this canvas host. [Animation](Animation.md) (`codebrix-webgpu-animation`) adds real-time 2D animation, drawn as a layer too. The three are built and published together with one version; the Graphics and Animation packages depend on this one and never on each other, and only your application puts their layers together on one canvas.

## Add it to your application

The package belongs to the **build program** - the .NET program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend - and nowhere else. It copies its `webgpu-crates/` folder (the archive and its notices) beside the build program, and the registration call opens the archive from there. The backend and the frontend do not reference it.

```bash
dotnet add package CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever
```

The build program's project file from the AGENT-README's minimum template, shown for a Linux x64 machine (each build machine references its own host-tools package; the [first-application chapter](../02-your-first-web-application.md) lists them):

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
    <PackageReference Include="CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever" />
  </ItemGroup>
</Project>
```

The package depends on `CodeBrix.WebPlatform.Core` at exactly the platform version its crates were chosen against. Take the FrontendBuilder packages of that same version, or NuGet reports a version conflict at restore.

### Register the crate bundle before materializing

Nothing registers itself: a package that is only referenced adds no crate. The build program calls `WebGpuCrates.Register()` before `MaterializeAsync`, as in the repository's README:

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

In the default crate mode the crates are unpacked into the frontend's vendor folder beside the platform's own, and the frontend builds offline. Calling `Register()` again changes nothing. A build program that also uses the graphics or animation crate calls `GraphicsCrates.Register()` or `AnimationCrates.Register()` instead or as well; each registers this package's bundle first, once. GraphicsDemo's build program, from [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/build/GraphicsDemo.BuildFrontend/Program.cs), registers both:

```csharp
        // The crate bundles: registered BEFORE anything is materialized, or a frontend's
        // dependency on them is "no matching package". The Graphics and Animation packages each
        // register the WebGpu package's bundle first (wgpu, glam, codebrix-webgpu; once), then
        // their own (codebrix-webgpu-graphics; codebrix-webgpu-animation with kurbo and peniko).
        GraphicsCrates.Register();
        AnimationCrates.Register();
```

`MaterializeAsync` returns one outcome per bundle in `CrateBundles`. The same program prints them, so every build says which crates each bundle added to the vendor folder and which ones the platform already carried identically (one copy is kept):

```csharp
    private static async Task MaterializeAsync(PlatformFrontend frontend, CancellationToken cancellationToken)
    {
        var materialized = await frontend.MaterializeAsync(cancellationToken);
        // What the crate bundles brought: the crates each one added to the vendor folder, and the
        // ones the platform (or an earlier bundle) already carried identically, of which one
        // copy is kept.
        foreach (var bundle in materialized.CrateBundles)
        {
            Console.WriteLine($"  crate bundle \"{bundle.Name}\" from {bundle.Origin}: {bundle.AddedCrates.Count} crates added, {bundle.SharedCrates.Count} shared");
            Console.WriteLine("    added:  " + string.Join(", ", bundle.AddedCrates));
            Console.WriteLine("    shared: " + string.Join(", ", bundle.SharedCrates));
        }
    }
```

### Serve the crates' notices with the site

The crates are compiled into your WebAssembly file, so their notices belong with the site, and the platform's own notices do not cover them. Write one THIRD-PARTY-NOTICES.txt into the backend's `frontend-built/` folder after every build, with the build's configuration - never into `wwwroot/`. The AGENT-README's form, after your application's own notices and the platform's:

```csharp
frontend.WriteBuiltFile("backend/MyApp.Api", "THIRD-PARTY-NOTICES.txt",
    File.ReadAllText("THIRD-PARTY-NOTICES.txt") + "\n\n\n"
        + PlatformCrates.ReadNotices() + "\n\n\n"
        + WebGpuCrates.ReadNotices() + "\n\n\n"
        + GraphicsCrates.ReadNotices() + "\n\n\n"     // with Graphics
        + AnimationCrates.ReadNotices(),                // with Animation
    FrontendConfiguration.Release);
```

### Name the crate in the frontend's Cargo.toml

The frontend names `codebrix-webgpu` by version only, with no path and no git source; the version is the one the package carries (the `codebrix-webgpu` folder in `webgpu-crates.zip` names it). The AGENT-README's complete example:

```toml
[dependencies]
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "...", default-features = false,
           features = ["minimal", "web", "mounted"] }
codebrix-webgpu = "..."
```

`codebrix-webgpu` re-exports `wgpu` and `glam` (as `codebrix_webgpu::wgpu`, `codebrix_webgpu::glam` and the maths types in `codebrix_webgpu::math`), so the frontend names neither. A frontend that names `wgpu` itself takes the version the package carries and exactly these features:

```toml
wgpu = { version = "=...", default-features = false,
         features = ["std", "webgpu", "wgsl"] }
```

`default-features = false` is required: the default features switch on native backends whose crates the bundle does not carry, so an offline build stops with "no matching package". Browser bindings your frontend uses directly come from `web-sys` at the version the platform's crate set carries, naming only the features you touch. The frontend's usings:

```rust
use codebrix_webgpu::{set_page_gpu_options, use_gpu, CanvasClock,
                      CanvasFrame, CanvasLayers, CanvasRenderer,
                      CanvasTarget, GpuContext, PageGpuOptions,
                      RendererHandle, WebGpuBoundary, WebGpuCanvas,
                      WebGpuUnavailable};
use codebrix_webgpu::{CanvasInput, KeyClaims, ModifierKeys,
                      PointerButton, PointerButtons, PointerKind};
use codebrix_webgpu::wgpu;                    // the whole wgpu API
use codebrix_webgpu::math::{Mat4, Quat, Vec3};// glam's types
use codebrix_webgpu::{decode_png, decode_jpeg, decode_image,
                      DecodedImage};          // image files to pixels
use codebrix_webgpu::text::{Font, GlyphAtlas, GlyphAtlasOptions,
    ShapingOptions, TextQuads, measure_text, shape_text};
```

WebGPU asks nothing more of the site's Content-Security-Policy than WebAssembly does. GraphicsDemo's backend, in [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Api/Program.cs), sends a strict policy whose only allowance is `'wasm-unsafe-eval'`, which lets the browser compile WebAssembly:

```csharp
    public const string ContentSecurityPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; "
        + "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'";
```

`style-src 'self'` refuses inline style attributes, which is why every canvas on this page is sized and hidden with classes, never with `style`.

## Using it

Every example below is Rust in the frontend. Code taken from the GraphicsDemo sample links to the file it comes from; the rest comes from the AGENT-README.

### Getting a device

`GpuContext::request().await` asks the browser for a WebGPU adapter once and opens a device on it. It returns `Result<GpuContext, GpuUnavailable>`, and the one request covers every case: no `navigator.gpu`, WebGPU switched off, or no adapter handed out all give `GpuUnavailable::NoAdapter`. Clone a `GpuContext` to share it; the clones are the same device. This page component from the animation frontend's [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/main.rs) asks once and shows a pending line, the standard message or the page:

```rust
/// Asks for the GPU once, then shows the page or the "not available" message.
#[component]
fn GpuPage() -> Element {
    let gpu = use_resource(GpuContext::request);
    let state = gpu.read();
    match &*state {
        None => rsx! { p { id: "webgpu-pending", class: "text-sm text-slate-400", "Asking the browser for a WebGPU adapter..." } },
        Some(Err(reason)) => rsx! {
            WebGpuUnavailable {
                reason: reason.clone(),
                class: "rounded-lg border border-amber-400/40 bg-amber-400/10 p-5 text-amber-100",
                heading_class: "text-lg font-semibold text-amber-200",
                text_class: "mt-2 text-sm",
            }
        },
        Some(Ok(context)) => rsx! { FontsPage { context: context.clone() } },
    }
}
```

`WebGpuUnavailable` renders the title "WebGPU is not available in this browser" and one sentence of advice (`reason.advice()`), with the id `webgpu-unavailable` and the role `alert`; it carries no styling of its own, so you pass your classes. Do not probe first with `wgpu::util::is_browser_webgpu_supported()`: the probe asks for an adapter itself, so the browser is asked twice.

The other ways to make a context: `GpuContext::request_with(&adapter_options, &device_descriptor)` with your own `wgpu::RequestAdapterOptions` and `wgpu::DeviceDescriptor` (a device the adapter will not open gives `GpuUnavailable::NoDevice` with the browser's reason), and `GpuContext::from_parts(instance, adapter, device, queue)` to share a device you already have. `context.device()`, `queue()`, `instance()`, `adapter()` and `adapter_info()` hand out the `wgpu` objects. In a browser `adapter_info()` says little - a browser may give no description on purpose, and `device_type` "Other" means "not a fallback adapter" - so a diagnostics panel handles an empty name, as [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/main.rs) of the graphics frontend does:

```rust
    let info = context.adapter_info();
    let name = if info.name.is_empty() { "(the browser gives no description)".to_string() } else { info.name.clone() };
```

### Asking for an optional feature, once per page

Every WebGPU part of a page shares one adapter request and one device. When the page wants a feature not every adapter has - `timestamp-query` for GPU timers - set how that one request asks with `set_page_gpu_options`, once, at the top of the root component, before the first boundary appears. From the graphics frontend's [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/main.rs):

```rust
#[component]
fn App() -> Element {
    // The platform's REST and SignalR clients, set up for this backend, on the first render.
    use_hook(generated::configure_platform);
    // How the page's one WebGPU request asks: as the default does, plus the optional feature
    // `timestamp-query` WHERE THE ADAPTER HAS IT - the GPU timer of the "More" scene measures with
    // it, and goes without where it is missing. Set before the boundary below first asks.
    use_hook(|| set_page_gpu_options(PageGpuOptions { optional_features: wgpu::Features::TIMESTAMP_QUERY, ..PageGpuOptions::default() }));
```

`PageGpuOptions` has `power_preference`, `required_features` (missing on the adapter gives "no device", so the fallbacks show), `optional_features` (asked for only where the adapter has them; read `use_gpu().device().features()` to see which the device got) and `required_limits` (`None` for WebGPU's defaults). Options set after the page has asked are used only if it has to ask again, after a lost device.

### When WebGPU is unavailable

`WebGpuBoundary` makes its children only where WebGPU works. Where it does not, the children never run - they load nothing and show no message - and the boundary shows its `fallback`, or nothing at all when it has none. Inside a boundary a component reads the page's context with `use_gpu()`, and every boundary of a page shares the one request. The repository's README shows both forms:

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

The fallback closure is handed the reason (`GpuUnavailable`). While the browser is still answering, the boundary shows nothing, never the fallback first; give the space around it a fixed size if the page must not move.

GraphicsDemo shows all three answers. The animation frontend shows the standard message (above). The graphics frontend shows a panel of its own that says what the scenes would show, from [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/main.rs):

```rust
            // The scenes where WebGPU works; this page's own panel where it does not.
            WebGpuBoundary {
                fallback: |_| rsx! { NoWebGpu {} },
                Scenes {}
            }
```

And its "on the page" animation is optional: where the browser has no WebGPU the visitor sees the page, with no message, no empty box and no buttons that do nothing - and the fonts the animation needs are never fetched. From [on_page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/on_page.rs):

```rust
            // The animation: only where WebGPU works. Elsewhere the page is simply the page.
            WebGpuBoundary {
                PageAnimation { clock: clock.clone(), hidden, error_count, frames }
            }
        }
        // The animation's controls and counters: a second boundary, sharing the first one's request.
        WebGpuBoundary {
            div { class: "flex flex-wrap items-center gap-3",
                button { id: "page-clock-toggle", class: "{button}", onclick: toggle_clock, if paused() { "Resume the clock" } else { "Pause the clock" } }
                button { id: "page-canvas-toggle", class: "{button}", onclick: move |_| hidden.set(!hidden()), if hidden() { "Show the canvas" } else { "Hide the canvas" } }
            }
```

Put everything that needs WebGPU inside a boundary, not beside it: only the children are left out. And keep the crates themselves out of the first download of pages that do not draw: [Splitting for size and speed](../13-splitting-for-size-and-speed.md) shows how a page puts every WebGPU crate behind one lazy loader and asks the browser for WebGPU before downloading it.

### The canvas host

`WebGpuCanvas` is a Dioxus `canvas` that becomes a `wgpu` surface when it is mounted, draws its layers every animation frame and hands them its pointer, wheel and key input. Its properties are `context`, `layers`, `clock`, `clear_color`, `transparent`, `class`, `style`, `id`, `label`, `suppress_context_menu`, `interactive`, `idle_when_paused` and `tap_options`. It carries no styling and no CSS class of its own, so the page sizes it with classes. This canvas from the animation frontend's [page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/page.rs) has a fixed size, an id for tests, an accessible name that lists its keys, and a visible focus ring:

```rust
    rsx! {
        div { class: "relative h-[720px] w-[1280px] ring-1 ring-white/10",
            WebGpuCanvas {
                context: context.clone(),
                layers,
                clock: clock.clone(),
                clear_color: wgpu::Color { r: 0.0065, g: 0.0070, b: 0.0123, a: 1.0 },
                id: "animation-canvas",
                label: "The animation demo's scenes. Space pauses and plays, Left and Right seek one second, Shift with Left or Right goes to the previous or next scene, Home starts again, D shows or hides the debug overlay.",
                class: "block h-[720px] w-[1280px] touch-none select-none focus-visible:outline-2 focus-visible:outline-sky-400",
            }
        }
```

Notice `touch-none select-none`: drags reach the canvas instead of scrolling or selecting the page. The host also sets `touch-action: none` through the element's style object, which a strict policy allows. `label` becomes the canvas's `aria-label`, so say what it shows and how to use it.

What the host does for you on its own:

| Behavior | Detail |
| --- | --- |
| Focus | The canvas takes the focus when pressed. While it has it, the arrow keys and the space bar do not scroll the page (with Alt, Ctrl or Meta held they keep the browser's meaning) |
| Wheel | Every turn over the canvas is kept from the page by default; a layer can leave turns to the page |
| Context menu | `suppress_context_menu` (default true) opens no browser menu over the canvas, and the middle button starts no autoscroll, so right and middle drags reach the layers |
| Size | The surface follows the displayed size times `devicePixelRatio`, so the canvas needs a size from its CSS |
| Errors | One uncaptured-error handler and one device-lost callback per device, installed by the crate; everything else subscribes |

The host reads `context`, `layers`, `transparent` and `clear_color` when the canvas element mounts, and `clock` at the component's first render; passing others later changes nothing. Keep each in the page with `use_hook` and change the layers through their handle. Changing `interactive` replaces the canvas element and starts the host again on the new one. Every other property follows a change on a live canvas.

### Writing a layer: the frame loop

A layer implements the `CanvasRenderer` trait. Only `render` is required:

```rust
fn prepare(&mut self, context: &GpuContext, target: &CanvasTarget) {}
    // once before its first frame: pipelines for target.format
fn resize(&mut self, context: &GpuContext, width: u32, height: u32) {}
fn render(&mut self, frame: &mut CanvasFrame<'_>);   // required
fn input(&mut self, input: &CanvasInput) {}
fn claims_key(&mut self, code: &str, modifiers: ModifierKeys) -> bool { false }
fn claims_wheel(&mut self, x: f64, y: f64, modifiers: ModifierKeys) -> bool { true }
fn surface_failed(&mut self, failure: &SurfaceFailure) {}
```

`RendererHandle::new(renderer)` wraps one; two handles are equal when they are the same renderer. The frame loop is the host's: every animation frame it clears the target to `clear_color`, calls each layer's `render` in order with the same frame, submits the frame's one encoder once after the last layer, and presents. A layer never submits or presents.

The `CanvasFrame` every layer gets is made by the host only (it is `#[non_exhaustive]`; read its fields, never build one):

| Field | What it holds |
| --- | --- |
| `frame.context` | The device and queue |
| `frame.surface`, `frame.config`, `frame.texture` | The surface as the host configured it, and the texture the layers draw into |
| `frame.target` | `CanvasTarget { format, surface_format, alpha_mode }` |
| `frame.view` | This frame's view, in `target.format` |
| `frame.encoder` | The one command encoder for the frame: record render passes into it |
| `frame.info` | `FrameInfo { number, time, delta, previous_time, width, height, pixel_ratio, css_width, css_height, surface_scale, timestamp_ms }` |
| `frame.points`, `frame.timeline`, `frame.clear_color` | The clock's named points, the shared timeline when one is registered, and the color the host cleared to |

This layer from GraphicsDemo's [triangle.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/triangle.rs) is the whole pattern with raw `wgpu`: `prepare` builds the pipeline, a uniform buffer and a bind group once; `resize` keeps the aspect ratio; the GPU objects live in an `Option` that `prepare` fills, so `render` returns early until they exist.

```rust
impl CanvasRenderer for TriangleRenderer {
    fn prepare(&mut self, context: &GpuContext, target: &CanvasTarget) {
        let device = context.device();
        let shader = device.create_shader_module(wgpu::ShaderModuleDescriptor {
            label: Some("triangle shader"),
            source: wgpu::ShaderSource::Wgsl(include_str!("triangle.wgsl").into()),
        });
        let pipeline = device.create_render_pipeline(&wgpu::RenderPipelineDescriptor {
            label: Some("triangle pipeline"),
            // The layout comes from the shader (one uniform block in group 0).
            layout: None,
            vertex: wgpu::VertexState {
                module: &shader,
                entry_point: Some("vs_main"),
                compilation_options: wgpu::PipelineCompilationOptions::default(),
                buffers: &[],
            },
            primitive: wgpu::PrimitiveState::default(),
            depth_stencil: None,
            multisample: wgpu::MultisampleState::default(),
            fragment: Some(wgpu::FragmentState {
                module: &shader,
                entry_point: Some("fs_main"),
                compilation_options: wgpu::PipelineCompilationOptions::default(),
                targets: &[Some(wgpu::ColorTargetState {
                    format: target.format,
                    // Opaque: it replaces what is under it (the host's clear).
                    blend: Some(wgpu::BlendState::REPLACE),
                    write_mask: wgpu::ColorWrites::ALL,
                })],
            }),
            multiview_mask: None,
            cache: None,
        });
        let uniforms = device.create_buffer(&wgpu::BufferDescriptor {
            label: Some("triangle uniforms"),
            size: 32,
            usage: wgpu::BufferUsages::UNIFORM | wgpu::BufferUsages::COPY_DST,
            mapped_at_creation: false,
        });
        let bind_group = device.create_bind_group(&wgpu::BindGroupDescriptor {
            label: Some("triangle bind group"),
            layout: &pipeline.get_bind_group_layout(0),
            entries: &[wgpu::BindGroupEntry { binding: 0, resource: uniforms.as_entire_binding() }],
        });
        self.gpu = Some(Gpu { pipeline, uniforms, bind_group });
    }

    fn resize(&mut self, _context: &GpuContext, width: u32, height: u32) {
        self.aspect = width.max(1) as f32 / height.max(1) as f32;
    }
```

Each frame the layer writes its uniforms through the frame's queue and records one render pass into the frame's encoder. The pass LOADS the target, because the host has already cleared it:

```rust
        let values = [self.angle, self.scale, self.aspect, frame.info.time as f32, if lit { 1.0 } else { 0.0 }, 0.0, 0.0, 0.0];
        let mut bytes = [0u8; 32];
        for (chunk, value) in bytes.chunks_exact_mut(4).zip(values) {
            chunk.copy_from_slice(&value.to_le_bytes());
        }
        frame.context.queue().write_buffer(&gpu.uniforms, 0, &bytes);

        {
            let mut pass = frame.encoder.begin_render_pass(&wgpu::RenderPassDescriptor {
                label: Some("triangle pass"),
                color_attachments: &[Some(wgpu::RenderPassColorAttachment {
                    view: frame.view,
                    depth_slice: None,
                    resolve_target: None,
                    // A layer loads the target: the host has cleared it.
                    ops: wgpu::Operations { load: wgpu::LoadOp::Load, store: wgpu::StoreOp::Store },
                })],
                depth_stencil_attachment: None,
                timestamp_writes: None,
                occlusion_query_set: None,
                multiview_mask: None,
            });
            pass.set_pipeline(&gpu.pipeline);
            pass.set_bind_group(0, &gpu.bind_group, &[]);
            pass.draw(0..3, 0..1);
        }

        self.frames.set(frame.info.number);
        self.publish_view();
    }
```

Notice the inner block: read what you need from `frame` (its `info`, `context` and `view`) before the render pass borrows `frame.encoder`, and end the pass before you touch the frame again. `layout: None` lets `wgpu` derive the bind group layout from the shader, and `pipeline.get_bind_group_layout(0)` hands it back for the bind group.

### The layer contract: clearing, color and blending

The host alone decides the surface and the blending convention, so two crates on one canvas can never disagree:

- **The host clears; layers load.** Each frame the host clears the target to `clear_color` (default opaque black; transparent black on a `transparent` canvas). A layer's render passes use `LoadOp::Load`, so a later layer draws over an earlier one. A layer that clears wipes every layer below it.
- **Shaders write linear color.** `target.format` is the sRGB form of the browser's preferred canvas format (`Bgra8UnormSrgb` or `Rgba8UnormSrgb`); the view encodes linear color to sRGB on write and decodes it for blending. Never sRGB-encode in a shader. `clear_color` is linear too, so a color written as sRGB bytes must be converted first.
- **Color is premultiplied by alpha.** An opaque layer blends with `wgpu::BlendState::REPLACE`; a translucent one with `wgpu::BlendState::PREMULTIPLIED_ALPHA_BLENDING` and a shader that returns premultiplied color.

The translucent overlay of [overlay.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/overlay.rs) follows the convention in its pipeline:

```rust
                targets: &[Some(wgpu::ColorTargetState {
                    format: target.format,
                    // The host's convention: premultiplied colour, premultiplied blending.
                    blend: Some(wgpu::BlendState::PREMULTIPLIED_ALPHA_BLENDING),
                    write_mask: wgpu::ColorWrites::ALL,
                })],
```

and multiplies its color by its alpha on the Rust side before upload, reading the page's signal with `peek()` because `render` runs on the host's frame loop, outside any component:

```rust
        let x = GLIDE_REACH * (frame.info.time * GLIDE_SPEED).sin() as f32;
        let half = [HALF_SIZE * (1.0 / self.aspect).min(1.0), HALF_SIZE * self.aspect.min(1.0)];
        let alpha = if *self.solid.peek() { SOLID_ALPHA } else { ALPHA };
        let values = [x, 0.0, half[0], half[1], COLOR[0] * alpha, COLOR[1] * alpha, COLOR[2] * alpha, alpha];
```

### Shaders and WGSL

Shaders are WGSL (the `wgsl` feature), and the browser compiles them. A small shape needs no vertex buffer at all: the corners come from `@builtin(vertex_index)`, and a few numbers arrive in one uniform block padded to a multiple of 16 bytes. This is [triangle.wgsl](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/triangle.wgsl), which the layer above compiles in with `include_str!`, so it ships inside the WebAssembly file:

```rust
struct Scene {
    // Rotation in radians.
    angle: f32,
    // Size factor (1 = the triangle's natural size).
    scale: f32,
    // The surface's width divided by its height.
    aspect: f32,
    // The canvas clock's time, in seconds.
    time: f32,
    // 0 before the clock's "title in" point, 1 from it on.
    lit: f32,
    // Padding to the uniform block's 16-byte size steps.
    unused_1: f32,
    unused_2: f32,
    unused_3: f32,
};

@group(0) @binding(0) var<uniform> scene: Scene;

struct VertexOut {
    @builtin(position) position: vec4<f32>,
    @location(0) color: vec3<f32>,
};

@vertex
fn vs_main(@builtin(vertex_index) index: u32) -> VertexOut {
    var corners = array<vec2<f32>, 3>(
        vec2<f32>(0.0, 0.8),
        vec2<f32>(-0.7, -0.45),
        vec2<f32>(0.7, -0.45),
    );
    var colors = array<vec3<f32>, 3>(
        vec3<f32>(1.0, 0.25, 0.3),
        vec3<f32>(0.2, 0.85, 0.4),
        vec3<f32>(0.25, 0.45, 1.0),
    );
    let c = cos(scene.angle);
    let s = sin(scene.angle);
    let p = corners[index] * scene.scale;
    let turned = vec2<f32>(p.x * c - p.y * s, p.x * s + p.y * c);
    // Keep the triangle's shape: shrink the longer side of the surface to the shorter one.
    let fitted = vec2<f32>(turned.x * min(1.0, 1.0 / scene.aspect), turned.y * min(1.0, scene.aspect));
    var out: VertexOut;
    out.position = vec4<f32>(fitted, 0.0, 1.0);
    let pulse = 0.7 + 0.3 * sin(scene.time * 2.0 + f32(index) * 2.094);
    out.color = mix(colors[index] * pulse, vec3<f32>(1.0, 1.0, 1.0), 0.35 * scene.lit);
    return out;
}
```

The Rust side writes the same eight `f32` values as little-endian bytes (the `render` code above). When several shaders of your own need the same per-frame values, mirror one WGSL struct in a `#[repr(C)]` Rust struct marked `bytemuck::Pod`, with every field a multiple of 16 bytes, and bind one uniform buffer at group 0 binding 0 in every pipeline. From [more_layer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/more_layer.rs):

```rust
/// The uniform block of the three shaders (`Globals` in the .wgsl files).
#[repr(C)]
#[derive(Clone, Copy, Debug)]
struct Globals {
    view_proj: [f32; 16],
    camera_right: [f32; 4],
    camera_up: [f32; 4],
    time: [f32; 4],
}

// SAFETY: 28 f32 fields, #[repr(C)], no padding: every bit pattern is a valid value.
unsafe impl bytemuck::Zeroable for Globals {}
// SAFETY: as above; the type is Copy and 'static.
unsafe impl bytemuck::Pod for Globals {}
```

and its WGSL twin in [more_particles.wgsl](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/more_particles.wgsl):

```rust
struct Globals {
    view_proj: mat4x4<f32>,
    camera_right: vec4<f32>,
    camera_up: vec4<f32>,
    time: vec4<f32>,
};
```

A `vec3` in a uniform block is padded to 16 bytes; `vec4`s with an unused component are the simplest way to keep Rust and WGSL in step.

Each browser compiles WGSL itself, and a browser's compiler can refuse WGSL that other compilers accept - a texture sample or a derivative inside a branch, a float literal at `f32`'s limit - so prove a shader of your own in every browser you support. With the graphics crate, `try_create_shader(wgsl, label).await` returns the shader and any warnings, or the errors with line and column; `create_shader` returns at once and a compile error arrives later through `take_errors()`. GraphicsDemo's "Shaders" scene, in [shader_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/shader_scene.rs), compiles every built-in shader of the graphics crate - every feature combination of the PBR shader included - in the visitor's browser and lists what the compiler said:

```rust
#[component]
pub fn ShaderScene(context: GpuContext) -> Element {
    let mut results = use_signal(Vec::<Compiled>::new);
    let mut done = use_signal(|| false);
    let mut uncaptured = use_signal(Vec::<String>::new);
    let total = use_hook(|| BuiltInShaderSource::all(PbrFeatures::every_shader_variant()).len());
    use_hook(move || {
        let graphics = GraphicsContext::wrap_gpu_context(&context);
        spawn(async move {
            let mut batch = Vec::new();
            for source in BuiltInShaderSource::all(PbrFeatures::every_shader_variant()) {
                let lines = source.source.lines().count();
                let row = match graphics.try_create_shader(&source.source, Some(&source.name)).await {
                    Ok((_shader, diagnostics)) => Compiled {
                        name: source.name.clone(),
                        lines,
                        ok: true,
                        warnings: diagnostics.count(ShaderMessageKind::Warning),
                        messages: diagnostics.to_string(),
                    },
                    Err(error) => Compiled { name: source.name.clone(), lines, ok: false, warnings: 0, messages: error.diagnostics().to_string() },
                };
                batch.push(row);
                if batch.len() >= BATCH {
                    results.write().append(&mut batch);
                }
            }
            results.write().append(&mut batch);
            uncaptured.set(graphics.take_errors().iter().map(ToString::to_string).collect());
            done.set(true);
        });
    });
```

Batching the signal writes keeps the table from rendering again for every result. A page that compiles every shader also compiles `EffectShaders::all()` and `WaterShaders::all()`, the effects' and water's shaders, which are listed apart.

### Several layers on one canvas, on one clock

Two pieces of drawing that know nothing of each other - a 3D scene and titles over it, a picture and an overlay - share one canvas and stay in step: pausing stops both, and resuming continues both from the same time. The page keeps a `CanvasClock` and a `CanvasLayers` list in `use_hook`, bottom layer first. From the graphics frontend's [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/main.rs):

```rust
    let clock = use_hook(|| {
        let clock = CanvasClock::new();
        clock.define_point(TITLE_IN, TITLE_IN_SECONDS);
        clock
    });
    let overlay = use_hook(|| RendererHandle::new(OverlayRenderer::new(shown_at, solid)));
    let layers = use_hook(|| {
        // Bottom first: the triangle, then the overlay over it, then the read-out (it draws
        // nothing; it only reports the input and the frames' timestamps).
        let triangle = RendererHandle::new(TriangleRenderer::new(frames, view, lit_at));
        let readout = RendererHandle::new(InputReadout::new(seen, stamp));
        CanvasLayers::new(vec![triangle, overlay.clone(), readout])
    });
```

```rust
        WebGpuCanvas {
            context: context.clone(),
            layers,
            clock: clock.clone(),
            clear_color: codebrix_webgpu::wgpu::Color { r: 0.003, g: 0.004, b: 0.01, a: 1.0 },
            id: "webgpu-canvas",
            label: "A triangle drawn with WebGPU, with a translucent or solid square over it. Drag to turn the triangle, use the wheel to scale it.",
            class: "aspect-video w-full touch-none select-none rounded-lg ring-1 ring-white/10 focus-visible:outline-2 focus-visible:outline-sky-400",
        }
```

Pass the page's clock to the canvas (`clock: clock.clone()`): a canvas without one has a clock of its own, which the page's pause and seeks never reach.

The layers of a running canvas change through the handle you passed: `push(h)`, `insert(index, h)`, `remove(&h)` (returns whether it was there), `contains(&h)`, `position(&h)`, `len()`. A layer added is prepared and sized before its first frame; adding one that is there moves it. The overlay button of the same page:

```rust
    let toggle_overlay = {
        let layers = layers.clone();
        move |_| {
            if !layers.remove(&overlay) {
                layers.push(overlay.clone());
            }
            overlay_on.set(layers.contains(&overlay));
        }
    };
```

`layers.set_time_scale(&h, 2.0)` gives one layer a pace of its own against the clock: its frame's time, delta and named points run at that rate, while the other layers keep the clock's time. A layer may draw nothing at all and only watch frames and input - a diagnostics read-out, or a per-frame duty such as an audio engine's update. [input_readout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/input_readout.rs) is such a layer: its `render` records no pass and publishes the frame's numbers.

```rust
impl CanvasRenderer for InputReadout {
    fn render(&mut self, frame: &mut CanvasFrame<'_>) {
        let previous = self.stamp.peek().timestamp_ms;
        let interval_ms = if previous > 0.0 { frame.info.timestamp_ms - previous } else { 0.0 };
        let info = frame.info;
        self.stamp.set(FrameStamp { timestamp_ms: info.timestamp_ms, interval_ms, surface: (info.width, info.height), css: (info.css_width, info.css_height), surface_scale: info.surface_scale });
    }
```

### The clock: pause, speed, seek and named points

`CanvasClock` is one clock per canvas, or shared by several canvases (it advances once per animation frame). The frame time every layer reads comes from it, so pausing it or changing its speed keeps every layer in step.

| Call | What it does |
| --- | --- |
| `clock.pause()`, `resume()`, `toggle()`, `is_paused()` | Paused: the time stands still and delta is 0; resumed: the time goes on from where it stood. `toggle()` returns the new paused state |
| `clock.set_speed(s)`, `speed()` | 1 is real time, 0.5 half, 2 double |
| `clock.seek(seconds)` | Moves the clock, at any time - also before the first frame, for a page opened at `?t=12` |
| `clock.elapsed()`, `frames()` | The time and number of the last frame |
| `clock.define_point(name, seconds)`, `remove_point(name)` | Named points in time every layer can refer to |

The seek and speed buttons of [viewer_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer_scene.rs) only touch the clock; every layer, auto-orbit and animation player follows:

```rust
    // The clock's own seek and speed: every layer (the actors, the auto-orbit) follows them.
    let seek_back = {
        let clock = clock.clone();
        move |_| clock.seek((clock.elapsed() - 5.0).max(0.0))
    };
    let seek_forward = {
        let clock = clock.clone();
        move |_| clock.seek(clock.elapsed() + 5.0)
    };
    let mut speed = use_signal(|| 1.0f64);
    let toggle_speed = {
        let clock = clock.clone();
        move |_| {
            let next = if speed() == 1.0 { 0.5 } else { 1.0 };
            clock.set_speed(next);
            speed.set(next);
        }
    };
```

The first frame, the frame after a seek and the frame after a resume have delta 0, so a layer that adds up deltas into a time of its own never sees the jump. Draw from `frame.info.time`, and use `delta` only for what is meant to ignore seeks - smoothing, a simulation step, frame statistics.

A named point is defined once on the clock and read by name in any layer: `frame.point_time(name)`, `frame.since_point(name)` (negative before it), `frame.point_reached(name)` (this frame's time is at or past it) and `frame.point_crossed(name)` (true in the one frame whose step reaches it - in every layer the same frame; a pause crosses nothing, a seek forward over a point crosses it, a seek back crosses nothing). The overlay of [overlay.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/overlay.rs) appears at the point:

```rust
        if !frame.point_reached(TITLE_IN) {
            return;
        }
        if self.shown_at.peek().is_none() {
            self.shown_at.set(Some(frame.info.number));
        }
```

A name that is not defined gives `None` and `false` silently; check `frame.points.contains(name)` where a misspelled name must not pass.

The clock can also follow, or control, the platform's shared timeline that pictures and sound share, start sounds at named points and hand a layer the sound's analysis - all through providers another package registers; with nothing registered, nothing changes. [Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) puts sound and picture in step that way.

### Idle canvases, decorative canvases and drawing on the page

Three switches change how a canvas takes part in the page:

| Property | Effect |
| --- | --- |
| `idle_when_paused: true` | A paused canvas draws only when a frame would show something new (the first frame, a new size, a layer change, a seek, input, `layers.request_redraw()`), and otherwise records, submits and presents nothing. Call `layers.request_redraw()` after changing what a layer draws in any other way while paused |
| `interactive: false` | A decorative canvas: no focus, no input listeners (the layers get no input) and `pointer-events: none`, so clicks, scrolling and touches reach the page beneath |
| `transparent: true` | The page shows through wherever the alpha is below 1, with correct blending at translucent parts and anti-aliased edges |

For a drawing that floats over the page's own background and text, use `transparent: true`, leave `clear_color` unset (or give it alpha 0), and give the canvas and its container no frame - no border, ring, shadow, rounded corners or background. Lay the canvas over the content with classes such as `absolute inset-0`. The layers change nothing: on a transparent canvas the host has them draw into a texture of its own and writes it onto the surface in the form the browser composites, at the cost of one full-canvas pass per frame. GraphicsDemo's "On the page" scene, in [page_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/page_scene.rs), hides such a canvas with a class, never an inline style:

```rust
    let canvas_class = if hidden() { "invisible absolute inset-0 block h-full w-full touch-none select-none" } else { "absolute inset-0 block h-full w-full touch-none select-none" };
```

`invisible` keeps the canvas's place and size. [Graphics3D](Graphics3D.md) shows the same page with 3D models on it.

### HTML overlays over the canvas

Instructions, labels and read-outs read best as HTML over the drawing - crisp, accessible and styled with the page's Tailwind classes - while the drag and wheel still reach the canvas. Wrap the canvas in a `relative` container and put the overlay in an `absolute` element with `pointer-events-none`. From [lit_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/lit_scene.rs):

```rust
        div { class: "relative",
            WebGpuCanvas {
                context: context.clone(),
                layers,
                clock: clock.clone(),
                clear_color: wgpu::Color { r: 0.05, g: 0.07, b: 0.12, a: 1.0 },
                id: "lit-canvas",
                label: "Lit shapes on a ground plane. Drag to orbit, drag with the right or middle button or with Shift to pan, use the wheel to zoom; on a touch screen, one finger orbits and two fingers pan and pinch to zoom.",
                class: "aspect-video w-full touch-none select-none rounded-lg ring-1 ring-white/10 focus-visible:outline-2 focus-visible:outline-sky-400",
            }
            div { id: "lit-legend", class: "pointer-events-none absolute left-3 top-3 rounded-md bg-slate-950/70 px-3 py-2 text-xs text-slate-200 ring-1 ring-white/10",
                p { class: "font-semibold text-white", "Controls" }
                p { "Drag: orbit (the scene follows the pointer)" }
                p { "Right or middle drag, or Shift + drag: pan" }
                p { "Wheel: zoom (also orthographic)" }
                p { "Touch: one finger orbits, two fingers pan and pinch to zoom" }
                p { "It turns by itself until you drag." }
            }
        }
```

The canvas's `label` says the same controls for screen-reader users; the visual legend is for sighted ones. Labels that follow 3D objects use the same overlay with positions the layer works out each frame - [Graphics3D](Graphics3D.md) shows them.

To get numbers from the render loop into the page, hand the layer Dioxus `Signal`s when you make it and `set` them in `render` or `input`, comparing with `peek()` first so a signal changes only when the value does. Give each read-out a small component of its own, so only it renders again every frame. From [triangle.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/triangle.rs) and [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/main.rs):

```rust
    fn publish_view(&mut self) {
        let degrees = self.angle.to_degrees().rem_euclid(360.0);
        let view = View { degrees, scale: self.scale, spinning: self.spinning };
        if *self.view.peek() != view {
            self.view.set(view);
        }
    }
```

```rust
/// The frame counter (its own component, so that only it renders again every frame).
#[component]
fn FrameCounter(frames: Signal<u64>) -> Element {
    rsx! {
        p { class: "text-slate-300", "Frames drawn: " span { id: "frame-count", class: "font-mono text-white", "{frames}" } }
    }
}
```

### Input: pointer, wheel and keys

`CanvasRenderer::input` is handed every `CanvasInput` of the canvas; every layer gets every event, in order. Coordinates are the canvas's CSS pixels. The variants:

| Variant | Fields |
| --- | --- |
| `PointerDown` | `x`, `y`, `pointer_id`, `button`, `buttons`, `kind`, `modifiers`, `tap_count` |
| `PointerMove` | `x`, `y`, `dx`, `dy`, `pressed`, `pointer_id`, `buttons`, `kind`, `modifiers`, `movement_x`, `movement_y`, `pointer_locked` |
| `PointerUp` | `x`, `y`, `pointer_id`, `button`, `buttons`, `kind`, `modifiers`, `cancelled` |
| `Wheel` | `delta_x`, `delta_y` (positive toward the visitor), `x`, `y`, `modifiers` |
| `KeyDown` | `key`, `code`, `repeat`, `modifiers` |
| `KeyUp` | `key`, `code`, `modifiers` |

Every pointer - a mouse button, a pen, each finger - has its own `pointer_id` and its own `dx` and `dy`, so a layer can follow two fingers at once. `key` is what the key means on the visitor's layout (for showing a key and for typed text); `code` is the physical key position, the same on every layout (for bindings, so W-A-S-D sits under the same fingers on any keyboard). Match every variant with `..`, so that fields added later do not break the match. The input of [triangle.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/triangle.rs):

```rust
    /// Drag: turn (left and right). Wheel: scale. Keys: arrow left and right turn (five times as
    /// far with Shift held), arrow up and down, + and -, or Page Up and Page Down scale, the
    /// space bar starts and stops the spin, r resets.
    fn input(&mut self, input: &CanvasInput) {
        match input {
            // The content follows the pointer: a drag to the right turns the triangle
            // counter-clockwise (the angle grows), so its wide lower part moves with the pointer.
            CanvasInput::PointerMove { dx, pressed: true, .. } => self.angle += *dx as f32 * 0.01,
            CanvasInput::Wheel { delta_y, .. } => self.rescale((-*delta_y as f32 * 0.0015).exp()),
            CanvasInput::KeyDown { key, modifiers, .. } => match key.as_str() {
                "ArrowLeft" => self.angle += turn_step(*modifiers),
                "ArrowRight" => self.angle -= turn_step(*modifiers),
                "ArrowUp" | "+" | "=" | "PageUp" => self.rescale(1.1),
                "ArrowDown" | "-" | "PageDown" => self.rescale(1.0 / 1.1),
                " " => self.spinning = !self.spinning,
                "r" | "R" => {
                    self.angle = 0.0;
                    self.scale = 1.0;
                    self.spinning = true;
                }
                _ => return,
            },
            _ => return,
        }
        self.publish_view();
    }
```

An exponential of the wheel delta gives a zoom that feels the same in both directions. A second mouse button pressed while another is down arrives as a `PointerMove` whose `buttons` changed: the browser sends no second `PointerDown` for the same pointer.

**Claiming keys.** A layer that uses keys the page would otherwise act on - Page Up and Page Down scroll, Tab moves the focus - claims them by physical code, and the canvas then prevents the browser's default action of those presses. The host asks every layer, bottom first, before the press reaches any `input`; every layer still gets the `KeyDown`. The triangle claims Page Up and Page Down:

```rust
/// The keys the triangle claims, by physical code: they scale it instead of scrolling the page.
pub const CLAIMED_KEYS: [&str; 2] = ["PageUp", "PageDown"];
```

```rust
    /// Page Up and Page Down are this layer's: the canvas keeps them from the page.
    fn claims_key(&mut self, code: &str, modifiers: ModifierKeys) -> bool {
        self.claims.claims(code, modifiers)
    }
```

`KeyClaims::of([...])` builds the set; `claim`, `release`, `set_codes`, `clear` and `contains` change and read it. It keeps the browser's shortcuts by default - with Ctrl or Meta held, and for F5, F11 and F12, no claim applies - so copy, paste, find, reload, fullscreen and the developer tools keep working. Key releases are never kept from the page, and claims work only while the canvas has the focus. Never stop key presses with a keydown handler on an element around the canvas; claim them from a layer.

**Claiming the wheel.** By default the canvas keeps every turn of the wheel over it from the page. A layer that uses the wheel only in part of the canvas - a plot inside a long scrolling page - answers `claims_wheel` itself, and the page scrolls when every layer declines:

```rust
fn claims_wheel(&mut self, x: f64, y: f64, modifiers: ModifierKeys) -> bool {
    self.plot_area.contains(x, y)       // elsewhere the page scrolls
}
```

Every layer still gets the `Wheel` event: decide in `input` from the same rule, or a declined turn would scroll the page and move the drawing.

**Double clicks and taps.** `PointerDown` carries `tap_count`: 1 for a single press, 2 for the second press of a double-click or a double tap. A press continues the series when it follows within `tap_options.interval_ms` (default 500), within `mouse_distance` CSS pixels for a mouse (default 5) or `touch_distance` for a finger or pen (default 24), with the same kind of pointer and button and no other pointer down.

**Pointer lock.** For mouse look, lock the pointer to the canvas element itself from a user action; Esc lets go. While locked, `dx` and `dy` stay 0 (the position stands still) and `movement_x` and `movement_y` carry the browser's own movement. From [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/main.rs) and [input_readout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/input_readout.rs):

```rust
/// Asks the browser to lock the pointer to the Layers scene's canvas (from the button's click, a
/// user action; Esc lets go). The canvas's moves then carry the browser's movement values while
/// the position stands still.
fn lock_pointer_to_canvas() {
    if let Some(canvas) = web_sys::window().and_then(|w| w.document()).and_then(|d| d.get_element_by_id("webgpu-canvas")) {
        canvas.request_pointer_lock();
    }
}
```

```rust
            CanvasInput::PointerMove { movement_x, movement_y, pointer_locked, .. } => {
                seen.movement = (*movement_x, *movement_y);
                seen.locked = *pointer_locked;
                if *pointer_locked {
                    seen.locked_total = (seen.locked_total.0 + movement_x, seen.locked_total.1 + movement_y);
                    seen.locked_moves += 1;
                }
            }
```

The units are the browser's - CSS pixels in most, device pixels in some - so give mouse look a sensitivity setting.

**A canceled pointer.** When the browser takes a pointer away (a touch taken over by a browser gesture, a pen leaving its range), the layers get a `PointerUp` with `cancelled: true`. End the drag on every `PointerUp`, but count a click, tap or drop only when the release was not canceled. The picking demo of [picking.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/picking.rs) acts only on a release that was not canceled and barely moved:

```rust
            CanvasInput::PointerUp { x, y, cancelled, .. } => {
                // A click (not a drag, and not a pointer the browser cancelled) picks.
                if let Some((x0, y0)) = self.pressed_at.take() {
                    if !*cancelled && (x - x0).abs() < 4.0 && (y - y0).abs() < 4.0 {
```

### Images: PNG and JPEG files to pixels

`decode_png(&bytes)`, `decode_jpeg(&bytes)` and `decode_image(&bytes)` turn the bytes of a file into a `DecodedImage { width, height, rgba }` in the browser. `decode_image` looks at the file's first bytes, never at a name or a content type, and calls one of the other two. The functions are separate on purpose: unused code is dropped when the application is built, so an application that only calls `decode_png` carries no JPEG decoder. Call the one for the format that can occur.

Every crate of these packages takes decoded pixels in one form - the pixel contract: tightly packed 8-bit RGBA, four bytes a pixel, red first, no padding between rows, straight (not premultiplied) alpha, rows from top to bottom. The decoders return the values as the file stores them; the caller says whether they are sRGB-encoded color (a picture, a base-color map) or linear data (a normal, occlusion, metallic or roughness map).

| Format | Read | Not applied, or refused |
| --- | --- | --- |
| PNG | Every color type and bit depth, palettes and transparency, Adam7 interlacing; 16-bit samples keep their high byte | Gamma, chromaticity and ICC chunks are not applied; of an animated PNG only the default image is read |
| JPEG | Baseline and progressive, any chroma subsampling; grayscale becomes equal red, green and blue | The ICC profile and the EXIF orientation are not applied. CMYK and YCCK, 12-bit and 16-bit samples, lossless, arithmetic-coded and hierarchical files are refused with a message |
| Both | Up to `MAX_IMAGE_DIMENSION` (8192) on a side | Larger files, damaged or cut-short files, and every other format (named where it is recognized) are refused |

A JPEG is a poor choice for a normal, metallic-roughness or occlusion map: its compression changes the data values, not only the look. Use PNG for those. The graphics crate's `create_texture_from_png`, `_jpeg` and `_image` decode through these functions and upload in one call.

### Textures and a textured quad

With the graphics crate, buffers, a mipmapped texture, a sampler, bind groups and a pipeline come from a `GraphicsContext`'s factories instead of hand-written `wgpu` descriptors. Share the canvas host's device with `GraphicsContext::wrap_gpu_context(&gpu)` and begin a graphics frame over the host's frame with `begin_canvas_frame`. GraphicsDemo's textured quad uses the crate's built-in sprite shader; a `#[repr(C)]` vertex type implements `bytemuck::Pod` and the crate's `VertexType`. From [quad.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/quad.rs):

```rust
/// One corner of the quad, as the built-in sprite shader reads it.
#[repr(C)]
#[derive(Clone, Copy, Debug)]
pub struct QuadVertex {
    position: [f32; 2],
    uv: [f32; 2],
    color: [f32; 4],
    textured: f32,
}

// SAFETY: nine f32 fields with #[repr(C)] and no padding: every bit pattern is a valid value.
unsafe impl bytemuck::Zeroable for QuadVertex {}
// SAFETY: as above; the type is Copy and 'static.
unsafe impl bytemuck::Pod for QuadVertex {}

impl VertexType for QuadVertex {
    fn vertex_layout(options: VertexLayoutOptions) -> VertexLayout {
        VertexLayout::describe(options)
            .add(wgpu::VertexFormat::Float32x2)
            .add(wgpu::VertexFormat::Float32x2)
            .add(wgpu::VertexFormat::Float32x4)
            .add(wgpu::VertexFormat::Float32)
            .build(std::mem::size_of::<QuadVertex>() as u64)
    }
}
```

```rust
/// Makes everything the quad draws with, for colour target `format`.
fn create_gpu(graphics: &GraphicsContext, format: wgpu::TextureFormat) -> Result<Gpu, GraphicsException> {
    let shader = graphics.create_shader(BuiltInShaders::SPRITE, Some("sprite (built-in)"));
    let globals_layout = graphics.create_bind_group_layout(Some("quad globals"), &[BindingLayoutEntry::uniform(0, wgpu::ShaderStages::VERTEX)]);
    let material_layout = graphics.create_bind_group_layout(Some("quad material"), &[BindingLayoutEntry::texture(0, wgpu::ShaderStages::FRAGMENT), BindingLayoutEntry::sampler(1, wgpu::ShaderStages::FRAGMENT)]);
    let pipeline = pipeline_builder(graphics, &shader, format, &globals_layout, &material_layout).build()?;
    let vertices = graphics.create_vertex_buffer(&corners(), Some("quad vertices"))?;
    let indices = graphics.create_index_buffer_u16(&[0, 1, 2, 0, 2, 3], Some("quad indices"))?;
    let uniforms = graphics.create_uniform_buffer_from(&glam::Mat4::IDENTITY, Some("quad globals"))?;
    let texture = graphics.create_texture_from_rgba(TEXTURE_SIZE, TEXTURE_SIZE, &texture_pixels(TEXTURE_SIZE), RgbaTextureOptions { mipmaps: true, srgb: true, label: Some("quad texture".to_string()) })?;
    let sampler = graphics.create_sampler(&SamplerDescription::linear_clamp());
    let globals = graphics.create_bind_group(&globals_layout, Some("quad globals"), &[BindingEntry::for_buffer(0, &uniforms)]);
    let material = graphics.create_bind_group(&material_layout, Some("quad material"), &[BindingEntry::for_texture(0, &texture), BindingEntry::for_sampler(1, &sampler)]);
    Ok(Gpu { pipeline, vertices, indices, uniforms, globals, material })
}

/// The quad's pipeline: the sprite shader, one vertex buffer of [`QuadVertex`], premultiplied
/// blending into `format` (the canvas host's convention), the two bind-group layouts.
pub fn pipeline_builder(graphics: &GraphicsContext, shader: &codebrix_webgpu_graphics::GpuShader, format: wgpu::TextureFormat, globals: &codebrix_webgpu_graphics::GpuBindGroupLayout, material: &codebrix_webgpu_graphics::GpuBindGroupLayout) -> codebrix_webgpu_graphics::RenderPipelineBuilder {
    graphics
        .create_render_pipeline(shader)
        .with_vertex_buffer_of::<QuadVertex>(VertexLayoutOptions::default())
        .with_color_target(format, ColorTargetOptions::blended(BlendPreset::PremultipliedAlpha))
        .with_bind_group_layouts(&[globals, material])
        .with_label("textured quad")
}
```

Each frame the layer begins a graphics frame over the host's frame and a pass that loads, from the same file:

```rust
            let mut graphics_frame = graphics.begin_canvas_frame(frame, None);
            // None: LOAD what the host and the layers below drew; a layer never clears.
            match graphics_frame.begin_render_pass(None, None) {
                Ok(mut pass) => {
                    pass.set_pipeline(&gpu.pipeline);
                    pass.set_bind_group(0, &gpu.globals);
                    pass.set_bind_group(1, &gpu.material);
                    pass.set_vertex_buffer(0, &gpu.vertices, BufferRange::default());
                    pass.set_index_buffer(&gpu.indices, wgpu::IndexFormat::Uint16, BufferRange::default());
                    pass.draw_indexed(6, DrawIndexedOptions::default());
                }
                Err(error) => failure = Some(error.to_string()),
            };
```

`srgb: true` is for color images; data textures use `false`. `mipmaps: true` builds the whole chain on the CPU. `bytemuck` is re-exported by the graphics crate (`codebrix_webgpu_graphics::bytemuck`) and `glam` by `codebrix-webgpu`, so the frontend's Cargo.toml names neither. A texture that a shader draws once and never changes - a mosaic, a noise pattern - is drawn on the GPU into a texture with `RENDER_ATTACHMENT` usage through `graphics.begin_frame()` (a frame of its own, not a canvas frame) and mipmapped with `graphics.generate_mipmaps(&texture)`; see [water_pond.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/water_pond.rs).

### Sprites and 2D shapes

The graphics crate's `SpriteBatch` draws images from an atlas - tinted, rotated, scaled and layered - plus rectangles, lines, triangles and circles, with one indexed draw per run of one texture; shapes never break a run, and items are drawn in the order they were added. Its coordinates are pixels of the pass's target, origin top left, y down; on a canvas that is surface pixels, so begin with a transform of `frame.info.surface_ratio()` to place items in CSS pixels. From [sprites.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/sprites.rs), where `ratio` is `frame.info.surface_ratio()`:

```rust
        if let Some((batch, atlas)) = self.gpu.as_mut() {
            atlas_size = (atlas.width(), atlas.height(), atlas.mip_level_count());
            batch.set_use_nearest_filtering(nearest);
            let mut graphics_frame = graphics.begin_canvas_frame(frame, None);
            // None: LOAD what the host and the layers below drew; a layer never clears.
            match graphics_frame.begin_render_pass(None, None) {
                Ok(mut pass) => {
                    let options = SpriteBatchBeginOptions { transform: Affine2::from_scale(Vec2::splat(ratio)), blend: BlendPreset::AlphaBlend };
                    if let Err(error) = batch.begin(&pass, options) {
                        failures.push(error.to_string());
                    }
                    arrow = SpritesRenderer::collect(batch, atlas, time as f32, width, height);
                    if let Err(error) = batch.end(&mut pass) {
                        failures.push(error.to_string());
                    }
                    counts = (batch.last_draw_call_count(), batch.last_quad_count());
                }
                Err(error) => failures.push(error.to_string()),
            };
        }
```

The items: atlas cells by source rectangle with a tint, a sprite rotated about an origin and scaled, a group turned through the transform stack, and shapes:

```rust
        // TINT and SOURCE RECTANGLES: the four cells of the atlas in a row, each tinted with a
        // colour that cycles round the hue circle.
        let size = (height * 0.16).clamp(32.0, 96.0);
        for index in 0..4 {
            let destination = RectangleF::new(36.0 + index as f32 * (size + 12.0), 36.0, size, size);
            batch.draw_region(atlas, destination, cell(index), hue(time * 0.1 + index as f32 * 0.25));
        }

        // ROTATION, SCALE AND ORIGIN: the arrow turns about its centre and breathes; the star
        // turns the other way about its top-left corner.
        let arrow_angle = time * 0.9;
        let breathe = 1.0 + 0.35 * (time * 1.7).sin();
        let centre = Vec2::new(width * 0.5, height * 0.55);
        batch.draw_rotated(atlas, centre, cell(2), Color4::new(1.0, 0.85, 0.3, 1.0), arrow_angle, Vec2::splat(CELL as f32 / 2.0), Vec2::splat(breathe * size / CELL as f32 * 1.4));
        batch.draw_rotated(atlas, Vec2::new(width * 0.5, height * 0.25), cell(1), Color4::new(0.6, 0.9, 1.0, 1.0), -time * 0.6, Vec2::ZERO, Vec2::splat(STAR_SIDE / CELL as f32));
```

```rust
        // THE TRANSFORM STACK: a ring of small squares, turned as one group about its centre.
        let ring_centre = Vec2::new(width * 0.2, height * 0.68);
        batch.push_transform(Affine2::from_translation(ring_centre) * Affine2::from_angle(time * 0.5));
        for index in 0..8 {
            let angle = index as f32 * std::f32::consts::TAU / 8.0;
            let p = Vec2::new(angle.cos(), angle.sin()) * size * 0.6;
            batch.fill_rectangle(RectangleF::new(p.x - 6.0, p.y - 6.0, 12.0, 12.0), hue(index as f32 / 8.0));
        }
        let _ = batch.pop_transform();
```

What to notice:

- `begin` takes the pass to read its target, and `end` takes the same pass again to record into it. A drawing call outside `begin`/`end` is ignored and reported by the next `end()` as an error.
- `BlendPreset::AlphaBlend` is for straight alpha, which is what an image atlas holds; it writes the premultiplied result the canvas convention asks for. A premultiplied source (a render target's texels) takes `PremultipliedAlpha`, `PremultipliedAdditive` or `PremultipliedMultiply`. A `match` over `BlendPreset` needs a wildcard arm.
- `draw_rotated` turns clockwise (y points down) about `origin`, given in texels from the region's top-left corner.
- `set_use_nearest_filtering(true)` gives crisp texels for pixel art.
- Size an atlas cell so it is never magnified at its largest drawing on a high-density screen, and give its transparent texels the shape's color, so the CPU mip chain blends no black into the edges.

Animated textures - frames with durations, looping, ping-pong or once - are drawn by the same batch: `graphics.create_animated_texture(w, h, &frames, &AnimatedTextureOptions { .. })` takes RGBA8 frames, and `batch.draw_animated(&texture, time, destination, tint)` draws the frame for a time. Pass the frame's time, so pausing the host's clock holds the frame. From [more_layer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/more_layer.rs):

```rust
    // The animated textures: the same frames, stored two ways.
    let frames = animation_frames();
    let frame_slices: Vec<&[u8]> = frames.iter().map(Vec::as_slice).collect();
    let animated = graphics.create_animated_texture(FRAME_SIZE, FRAME_SIZE, &frame_slices, &AnimatedTextureOptions { mipmaps: true, frame_durations: vec![0.1], label: Some("more wedge".to_string()), ..AnimatedTextureOptions::default() })?;
    let streaming = graphics.create_animated_texture(
        FRAME_SIZE,
        FRAME_SIZE,
        &frame_slices,
        &AnimatedTextureOptions { loop_mode: AnimationLoopMode::PingPong, storage: Some(AnimatedTextureStorage::Streaming), frame_durations: vec![0.08], label: Some("more wedge (streaming)".to_string()), ..AnimatedTextureOptions::default() },
    )?;
    let sprites = graphics.create_sprite_batch()?;
```

The default storage is a texture array, every frame a layer; `AnimatedTextureStorage::Streaming` uploads the current frame through a ring of layers instead.

### Text on the GPU

`codebrix_webgpu::text` is the text facility every crate of these packages shares. Fonts are bytes the application hands over - fetched from its backend with a generated `<name>_bytes` call, or packed into the frontend with `include_bytes!` - never a path and never a system font, and there is no fallback font: a character the font lacks is drawn as that font's own `.notdef` glyph and reported, never looked up in another font. Your application may supply and use fonts of its own, carrying each font file with its license file and naming it in its own notices; the packages bring no font. The functions are separate on purpose, so unused code is dropped from the build.

| Piece | What it does |
| --- | --- |
| `Font::from_bytes(bytes)`, `Font::from_collection(bytes, index)` | Reads a .ttf or .otf file (a .ttc face); a `Font` is a shared handle, and `font.id()` keys caches |
| `font.metrics(size)`, `font.missing_characters(text)` | Ascent, descent, line gap and line height in pixels; the characters the font lacks |
| `shape_text(&font, text, size, &options)` | One line with kerning, ligatures and marks, in the direction of the first strong character |
| `measure_text(&font, text, size, &options)` | Line widths and heights; lines break at `\n` only |
| `glyph_outline`, `rasterize_glyph` | One glyph's outline in font units, or its coverage bitmap |
| `GlyphAtlas::layout_text(&font, text, size, &options)` | A string laid out as textured quads, its glyphs rasterized and packed the first time they are needed |
| `layout_paragraph`, `atlas.paragraph_quads`, `fit_paragraph` | Text wrapped in a box, aligned left, right or centered, limited to lines or a height, shrunk to fit |

Sizes are the em size in pixels - the pixels you draw in, so on a canvas CSS pixels times `frame.info.pixel_ratio` for crisp text. Positions are pixels from the text's origin: the start of the first line, on its baseline, y down. GraphicsDemo's text scene fetches its two fonts from the backend and reads them, in [text_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/text_scene.rs):

```rust
/// Fetches the scene's two fonts from the backend (kept by the page cache) and reads them.
async fn load_fonts() -> Result<TextFonts, String> {
    let mut read = Vec::new();
    for (file, family) in [("roboto-regular.ttf", "Roboto"), ("opensans-regular.ttf", "Open Sans")] {
        let bytes = page_cache::bytes(&format!("font:{file}"), async move { fonts::font_file_bytes(file).await.map_err(|e| e.message().to_string()) })
            .await
            .map_err(|e| format!("The font {family} ({file}) could not be read from the backend: {e}"))?;
        read.push(Font::from_bytes(bytes.as_ref().clone()).map_err(|e| format!("The font {family} ({file}): {e}"))?);
    }
    let open_sans = read.pop().ok_or("no font")?;
    let roboto = read.pop().ok_or("no font")?;
    Ok(TextFonts { roboto, open_sans })
}
```

Its text layer, in [text_layer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/text_layer.rs), lays text out once per pixel ratio and font, at the size in device pixels:

```rust
        let ratio = frame.info.pixel_ratio;
        let time = frame.info.time as f32;
        let (width, height) = (frame.info.width as f32, frame.info.height as f32);
        let key = (ratio, fonts.roboto.id());
        if self.laid_out_for != Some(key) {
            match self.lay_out(&fonts, ratio as f32) {
                Ok(()) => self.laid_out_for = Some(key),
                Err(error) => {
                    self.report(error);
                    return;
                }
            }
        }
```

```rust
        let mut add = |atlas: &mut GlyphAtlas, font: &Font, text: &str, size: f32, options: &ShapingOptions, at: (f32, f32, f32), look: Look, subpixel: bool| -> Result<(), String> {
            let quads = atlas.layout_text(font, text, size * ratio, options).map_err(|e| e.to_string())?;
            placed.push(Placed { quads, font: font.id(), subpixel, x_share: at.0, x: at.1, y: at.2, look, frame: None });
            Ok(())
        };
```

The atlas never needs a GPU: you upload its pixels. Keep one texture of the atlas's size, make it again when the atlas has grown, and otherwise write only the changed region:

```rust
    /// Brings an atlas's texture in step with the atlas: made (again) when there is none or the
    /// atlas has grown, otherwise only the changed region written.
    fn upload(graphics: &GraphicsContext, batch: &mut SpriteBatch, atlas: &mut GlyphAtlas, texture: &mut Option<GpuTexture>, made: &mut u32, uploads: &mut u32) -> Result<(), String> {
        let stale = texture.as_ref().is_none_or(|t| (t.width(), t.height()) != atlas.size());
        if stale {
            if let Some(old) = texture.take() {
                batch.forget(&old);
            }
            atlas.take_dirty();
            let made_now = graphics
                .create_texture_from_rgba(atlas.width(), atlas.height(), atlas.pixels(), RgbaTextureOptions { mipmaps: false, srgb: false, label: Some("glyph atlas".to_string()) })
                .map_err(|e| e.to_string())?;
            *texture = Some(made_now);
            *made += 1;
        } else if let Some(texture) = texture.as_ref() {
            if atlas.upload_to(graphics.queue(), texture.handle())? {
                *uploads += 1;
            }
        }
        Ok(())
    }
```

Then a sprite batch draws the quads 1:1 in device pixels (an identity transform), each text's origin rounded to a whole pixel, each quad from its atlas rectangle. The caller decides where text goes, its color (the tint), its alignment (shift a line by half its measured width to center it), its rotation and its scale:

```rust
                        if let Look::Centred(_) = item.look {
                            origin.x = (origin.x - item.quads.metrics.width / 2.0).round();
                        }
                        if let Some(frame) = item.frame {
                            batch.draw_rectangle(RectangleF::new(origin.x + frame.x - 4.0 * r, origin.y + frame.y - 4.0 * r, frame.width + 8.0 * r, frame.height + 8.0 * r), Color4::new(0.3, 0.35, 0.5, 1.0), 1.0);
                        }
                        for q in &item.quads.quads {
                            match item.look {
                                Look::Turning(_) => {
                                    // Each quad turned about the TEXT's origin (clockwise, y down).
                                    let angle = (time * 0.6).sin() * 0.5;
                                    let (s, c) = angle.sin_cos();
                                    let offset = Vec2::new(q.x * c - q.y * s, q.x * s + q.y * c);
                                    batch.draw_rotated(texture, origin + offset, source(q), tint, angle, Vec2::ZERO, Vec2::ONE);
                                }
                                Look::Doubled(_) => batch.draw_region(texture, RectangleF::new(origin.x + q.x * 2.0, origin.y + q.y * 2.0, q.width * 2.0, q.height * 2.0), source(q), tint),
                                _ => batch.draw_region(texture, RectangleF::new(origin.x + q.x, origin.y + q.y, q.width, q.height), source(q), tint),
                            }
                        }
```

A paragraph wraps at spaces so that no line is wider than its box, measured with the font's real shaping, and `paragraph_quads` turns it into the same quads as a single line. The paragraph's origin is its first baseline; the box's top is `ascent` above it:

```rust
        // THE PARAGRAPHS: one text wrapped in a box three times, left, right and centred, below the
        // ladder. The paragraph's origin is its first baseline: the box's top is `ascent` above it.
        let top = baseline + 8.0;
        for (index, align) in [TextAlign::Left, TextAlign::Right, TextAlign::Center].into_iter().enumerate() {
            let options = ParagraphOptions { width: PARAGRAPH_WIDTH * ratio, align, ..ParagraphOptions::default() };
            let paragraph = layout_paragraph(&fonts.roboto, PARAGRAPH_TEXT, 14.0 * ratio, &options);
            let quads = whole.paragraph_quads(&fonts.roboto, &paragraph).map_err(|e| e.to_string())?;
            let frame = RectangleF::new(0.0, -paragraph.ascent, paragraph.box_width, paragraph.height);
            let x = 24.0 + index as f32 * (PARAGRAPH_WIDTH + 14.0);
            placed.push(Placed { quads, font: fonts.roboto.id(), subpixel: false, x_share: 0.0, x, y: top + paragraph.ascent / ratio, look: Look::Plain(ink), frame: Some(frame) });
        }
```

What to notice:

- The atlas texture has mipmaps off and `srgb: false` (only level 0 is written, and the texels are coverage, not color); draw it with `AlphaBlend` and the `Rgba8` atlas form.
- Text is crisp when its origin is on a whole pixel and it is drawn at the size it was laid out at, unscaled and unrotated. The atlas keeps each glyph once per font, glyph, size and subpixel step, so text that grows over time is laid out at one size and its quads scaled - never laid out at every size.
- Lay out once while the string and size stay the same, and keep the `TextQuads`.
- `TextAlign` and `LineEnd` are `#[non_exhaustive]`: a `match` needs a `_` arm.
- What is not there: hyphenation, justified text, the Unicode bidirectional algorithm (a line is one run in the direction of its first strong character), vertical text, hinting, color and bitmap glyphs, and font variations (the default instance). For text drawn as vector paths, put an [Animation](Animation.md) layer over the drawing.

### Compute, indirect draws and render bundles

A canvas layer may begin a compute pass on its frame before its render pass: what the compute pass writes - a storage buffer, the arguments of an indirect draw - the render pass reads in the same frame, with no readback. GraphicsDemo's "More" scene moves particles in a compute shader that also decides how many are drawn. From [more_compute.wgsl](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/more_compute.wgsl):

```rust
@group(0) @binding(0) var<uniform> globals: Globals;
@group(0) @binding(1) var<storage, read_write> particles: array<Particle>;
@group(0) @binding(2) var<storage, read_write> draw_args: array<u32, 4>;

fn hue(t: f32) -> vec3<f32> {
    return clamp(abs(fract(vec3<f32>(t, t + 0.6667, t + 0.3333)) * 6.0 - 3.0) - 1.0, vec3<f32>(0.0), vec3<f32>(1.0));
}

@compute @workgroup_size(64)
fn main(@builtin(global_invocation_id) id: vec3<u32>) {
    let count = arrayLength(&particles);
    let time = globals.time.x;
    if (id.x == 0u) {
        let visible = u32(f32(count) * (0.55 + 0.45 * sin(time * 0.7)));
        draw_args[0] = 6u;
        draw_args[1] = max(visible, 1u);
        draw_args[2] = 0u;
        draw_args[3] = 0u;
    }
    if (id.x >= count) {
        return;
    }
```

The frame records the compute pass first, then the render pass that replays a recorded bundle and draws indirectly, from [more_layer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/more_layer.rs):

```rust
                let mut graphics_frame = graphics.begin_canvas_frame(frame, Some(depth));
                {
                    // The compute pass first: what it writes, the render pass reads.
                    let timestamps = gpu.timer.as_ref().map(|timer| timer.pass(1)).transpose()?;
                    let mut pass = graphics_frame.begin_compute_pass(&ComputePassOptions { label: Some("more particles".to_string()), timestamps });
                    pass.set_pipeline(&gpu.compute);
                    pass.set_bind_group(0, &gpu.compute_group);
                    pass.dispatch(PARTICLES.div_ceil(64), 1, 1);
                }
                {
                    let timestamps = gpu.timer.as_ref().map(|timer| timer.pass(0)).transpose()?;
                    let options = RenderPassOptions { label: Some("more scene".to_string()), timestamps, ..RenderPassOptions::default() };
                    let mut pass = graphics_frame.begin_render_pass_with_options(None, None, Some(1.0), &options)?;
                    pass.execute_bundle(&gpu.bundle);
                    pass.set_pipeline(&gpu.particles_pipeline);
                    pass.set_bind_group(0, &gpu.particles_group);
                    pass.draw_indirect(&gpu.indirect, 0)?;
```

The indirect buffer comes from `create_indirect_buffer_from(&[DrawIndirectArgs::new(6)], label)`, made with `INDIRECT | STORAGE` usage so a compute shader may write it. Dispatch `count.div_ceil(workgroup_size)` groups and return early in the shader for ids past the end. `BindingLayoutEntry::storage(binding, stages, read_only)` binds the particles read-write on the compute side and read-only on the render side. The simulation is a function of the clock's time, so pausing freezes it and a seek lands exactly.

Static draws whose commands never change - only the uniforms they read - are recorded once into a render bundle and replayed every frame. The ring of cubes in the same file:

```rust
    let mut recorder = graphics.create_render_bundle_for_pipeline(&cubes_pipeline, Some("cube ring"));
    recorder.set_pipeline(&cubes_pipeline)?;
    recorder.set_bind_group(0, &cubes_group);
    recorder.set_vertex_buffer(0, &cube_vertices, BufferRange::default());
    recorder.set_index_buffer(&cube_indices, wgpu::IndexFormat::Uint32, BufferRange::default());
    recorder.draw_indexed(cube.indices.len() as u32, DrawIndexedOptions { instance_count: 12, ..DrawIndexedOptions::default() });
    let bundle = recorder.finish(None);
```

A bundle is tied to the target formats, depth format and sample count of the pipeline it was made for; a target of another kind needs another bundle.

### Reading results back and catching errors

A browser cannot block, so everything that needs WebGPU's answer at once is awaited: `buffer.read::<T>(count, offset).await`, `texture.read_pixels(mip).await`, `read_rgba().await`, `buffer.map_async(..).await`, a pipeline builder's `build_checked().await`, and `graphics.validate(|g| ...).await`, which runs calls inside an error scope and returns WebGPU's error instead of letting it reach the subscriptions. From [quad_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/quad_scene.rs):

```rust
/// Writes a storage buffer, reads it back, and says whether the values came back unchanged.
async fn read_back(graphics: &GraphicsContext) -> String {
    let buffer = match graphics.create_storage_buffer_from(&READBACK, Some("readback check")) {
        Ok(buffer) => buffer,
        Err(error) => return format!("FAILED: {error}"),
    };
    match buffer.read::<u32>(None, 0).await {
        Ok(values) if values == READBACK => format!("ok ({})", values.iter().map(|v| format!("{v:#x}")).collect::<Vec<_>>().join(", ")),
        Ok(values) => format!("FAILED: read {values:?}"),
        Err(error) => format!("FAILED: {error}"),
    }
}
```

A layer that wants values read back a few times a second hands clones of its cheap handles (an `Rc` of the buffer, the timer) to a task the page spawns, which sleeps, reads and sets a signal while the layer goes on drawing. Clone the handle out of its `RefCell` before awaiting, so no borrow is held across an `.await` ([more_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/more_scene.rs) shows the loop).

WebGPU allows one uncaptured-error handler and one device-lost callback per device, so the crate installs both itself, once per device, and everything else subscribes: `gpu.subscribe_errors()` gives a `GpuErrorSubscription` whose `take()` hands out the errors that arrived, and the graphics crate's `take_errors()` is a subscription of the same kind. Every subscription sees every error that arrives while it exists - WebGPU does not say which library caused one. Read them once a frame. This layer from [on_page.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/on_page.rs) wraps another layer, subscribes on its first `prepare` and counts the errors into a signal the page shows:

```rust
impl CanvasRenderer for PageLayer {
    fn prepare(&mut self, context: &GpuContext, target: &CanvasTarget) {
        if self.errors.is_none() {
            self.errors = Some(context.subscribe_errors());
        }
        self.inner.prepare(context, target);
    }

    fn resize(&mut self, context: &GpuContext, width: u32, height: u32) {
        self.inner.resize(context, width, height);
    }

    fn render(&mut self, frame: &mut CanvasFrame<'_>) {
        self.inner.render(frame);
        let new = self.errors.as_ref().map(|e| e.take().len()).unwrap_or(0);
        if new > 0 {
            let count = *self.error_count.peek();
            self.error_count.set(count + new);
        }
        self.frames.set(frame.info.number);
    }
}
```

The browser hands an uncaptured error over when the device next does work, so it arrives a frame or so after the call that caused it; code that must have the verdict at once awaits `validate(..)`. `gpu.is_lost()` and `gpu.lost_reason()` report a lost device. Never call `device.on_uncaptured_error` or `set_device_lost_callback` yourself: that takes the errors away from every subscription.

### Frame timing

Three clocks are in play, and each has one job:

| Value | Use it for |
| --- | --- |
| `frame.info.time`, `delta`, `previous_time` | Everything that is drawn: the canvas clock's time, paused, scaled and sought with it |
| `frame.info.timestamp_ms` | A per-frame call that wants the browser's `requestAnimationFrame` timestamp - such as an audio engine's `update` - so the page runs one animation-frame loop; never to draw from |
| GPU timestamps | Measuring how long a pass takes on the GPU, where the browser grants `timestamp-query` |

`timestamp_ms` reaches a layer only in a frame the host draws: a canvas that idles while paused, has no displayed size, or whose surface gave no texture calls no layer's `render` in that animation frame.

GPU timing is detected, never required. Ask for the feature as optional (`set_page_gpu_options` above), then make a timer only where the device got it, from [more_layer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/more_layer.rs):

```rust
    // The GPU timer where the browser granted timestamps.
    let timer = if graphics.has_feature(wgpu::Features::TIMESTAMP_QUERY) { Some(graphics.create_timer(2, Some("more timer"))?) } else { None };
```

Hand `timer.pass(slot)` to each pass's options (the compute and render passes above do), call `timer.resolve(&mut graphics_frame)` after the passes, and read `timer.read_milliseconds().await` on the page's own schedule. The page says plainly when there is nothing to measure, from [more_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/more_scene.rs):

```rust
    let gpu_time = match (q.timestamps, q.gpu_ms) {
        (false, _) => "not measured: this browser did not grant timestamp-query".to_string(),
        (true, Some([render, compute])) => format!("render pass {render:.3} ms, compute pass {compute:.3} ms"),
        (true, None) => "waiting".to_string(),
    };
```

For a whole-frame read-out - CPU time per frame, GPU time per named pass, smoothed values and the renderer's counts, with "gpu n/a" where timestamps are missing - the graphics crate's `FrameTimer` does all of this in one type; [Graphics3D](Graphics3D.md) shows it. Occlusion queries are refused, with a message that says why.

### Resize

The surface is the canvas's displayed size (`frame.info.css_width` by `css_height`, CSS pixels) times `frame.info.pixel_ratio`, rounded. The host follows it and calls each layer's `resize(context, width, height)` with the surface size; a layer added to a running canvas is prepared and sized before its first frame. Make anything that must match the surface - a depth texture, an offscreen target - in `resize`, as the 3D layers of [Graphics3D](Graphics3D.md) do.

A device has a largest texture (its `max_texture_dimension_2d`). A canvas whose surface would be larger gets one made smaller by one factor on both sides, keeping its aspect, and the browser stretches it over the canvas. `frame.info.surface_scale` is that factor (1 normally), and `frame.info.surface_ratio()` is surface pixels per CSS pixel on both axes - `pixel_ratio` times `surface_scale`. Map CSS pixels (a pointer position, a sprite placed in CSS pixels) onto the surface with `surface_ratio()`, not `pixel_ratio`: the two are equal on every canvas within the limit, and only a canvas beyond it - a full-window canvas on a very large screen - tells them apart.

### Teardown

There is no dispose call: a resource is released when it is dropped. Each scene component owns its canvas, clock and layers, so switching scenes unmounts the old canvas and it stops drawing, and the layers - with every GPU object they hold - drop with it. GraphicsDemo switches scenes with one signal, from [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/main.rs):

```rust
        match scene() {
            SceneKind::Viewer => rsx! { ViewerScene { context: context.clone() } },
            SceneKind::Layers => rsx! { Scene { context: context.clone() } },
            SceneKind::Shaders => rsx! { ShaderScene { context: context.clone() } },
            SceneKind::Quad => rsx! { QuadScene { context: context.clone() } },
            SceneKind::Sprites => rsx! { SpriteScene { context: context.clone() } },
            SceneKind::Text => rsx! { TextScene { context: context.clone() } },
            SceneKind::LitShapes => rsx! { LitScene { context: context.clone() } },
            SceneKind::Skinned => rsx! { ModelScene { key: "{scene():?}", context: context.clone(), kind: ModelSceneKind::Skinned } },
            SceneKind::Morph => rsx! { ModelScene { key: "{scene():?}", context: context.clone(), kind: ModelSceneKind::Morph } },
            SceneKind::More => rsx! { MoreScene { context: context.clone() } },
            SceneKind::OnThePage => rsx! { PageScene { context: context.clone() } },
            SceneKind::Demo(kind) => rsx! { DemoScene { key: "{kind.slug()}", context: context.clone(), kind } },
        }
```

The `key` forces a fresh component when two scenes share one component type: a canvas reads its layers once, when it mounts, so a scene that must start again with new layers needs a new component, not new properties on a live canvas. The page's `GpuContext` - the device - lives on, and every new scene wraps it again. The bytes a scene fetched are worth keeping for the life of the page, so coming back asks the backend for nothing; [Graphics3D](Graphics3D.md) shows the page cache GraphicsDemo uses.

### The maths

`codebrix_webgpu::math` is `glam` under its own names: `Vec2`, `Vec3`, `Vec4`, `Mat4`, `Quat`, `Affine2`. glam uses column vectors - in `a * b` the matrix `b` is applied first - so a model-view-projection matrix is `projection * view * model`, and a world matrix that scales, then turns, then moves is `translation * rotation * scale`. glam's matrices are column-major, and with the `bytemuck` feature (on) they upload to a WGSL uniform unchanged. `Mat4::from_scale_rotation_translation(scale, rotation, translation)` builds the common case in one call.

### Drawing without a canvas

A drawing kept in a texture of its own - or a test that reads its pixels back - needs no canvas. `CanvasTarget::offscreen(format)` is the target of a texture that is not a canvas surface; the convention does not change (linear, premultiplied color, passes that load), so you clear the texture first in a pass of your own, as the host clears a canvas. With the graphics crate, `graphics.begin_frame_on(&target.view())` gives a frame whose own target is that texture, so code written for a canvas layer's `begin_render_pass(..)` draws into it unchanged. To reuse a canvas layer's code there, keep the drawing in a core that takes an encoder and a view, the time and the size, with a thin `CanvasRenderer` over it that only hands the core the frame's parts.

## Pitfalls

- **Referencing the package from the backend or another project instead of the build program.** The archive is copied beside the program that references it. Symptom: a `FileNotFoundException` naming `webgpu-crates/webgpu-crates.zip` when the frontend is materialized; the message says to reference the package from the build program, then restore and build it again.
- **Calling `Register()` after `MaterializeAsync`.** The bundle is then not part of that build, and the frontend's dependencies are "no matching package". Register first.
- **Taking the package with CodeBrix.WebPlatform packages of another version.** The Core pin is exact: NuGet reports a conflict, or the platform's strict rule for crate bundles stops the build with one `FrontendBuildException` listing every crate in another version.
- **Leaving out `default-features = false`** on a `wgpu` line of the frontend's own. The default features need native-backend crates the bundle does not carry.
- **Naming a crate the package carries at another version** in the frontend's Cargo.toml (`png`, `zune-jpeg`, `harfrust`, `ab_glyph_rasterizer`). The vendor folder holds only the carried version; use the crates' own API (`codebrix_webgpu::decode_png`) and re-exports.
- **Probing with `wgpu::util::is_browser_webgpu_supported()`** before `GpuContext::request()`. The browser is then asked twice; the one request's error is the answer.
- **Calling `use_gpu()` outside a `WebGpuBoundary`.** It panics. The boundary's own component cannot read it; only its children can.
- **Putting the content that needs WebGPU beside a boundary instead of inside it.** Only the children are left out where WebGPU is missing.
- **Calling `set_page_gpu_options()` below the first boundary, or after it has appeared.** The page has asked by then; call it at the top of the root component.
- **Asking for a WebGL fallback.** There is none; show the "WebGPU is not available in this browser" message, a panel of your own, or nothing.
- **A layer that clears** (`LoadOp::Clear`, or a graphics pass begun with `Some(clear color)`). It wipes the layers below; the host clears, layers load.
- **sRGB-encoding color in a shader, or writing color that is not premultiplied.** The view encodes; the convention is premultiplied.
- **Reading a clock of your own in a layer.** Use `frame.info` and the clock's named points, so that pausing and speed apply to every layer. `frame.info.timestamp_ms` is never paused or scaled: hand it to a per-frame call that wants it, never draw from it.
- **Passing new properties to a mounted canvas.** `context`, `layers`, `transparent` and `clear_color` are read at mount; change the layers through their handle, or give the scene a new component with a `key`.
- **Stopping key presses with a keydown handler around the canvas.** Claim them from a layer (`claims_key`, `KeyClaims`); the canvas prevents the browser's default itself, and only while it has the focus.
- **Treating every `PointerUp` as a release.** A canceled pointer arrives as a `PointerUp` with `cancelled: true`: end the drag, but count no click or tap.
- **Reading `dx` and `dy` for mouse look under pointer lock.** They come from the positions, which stand still under a lock; read `movement_x` and `movement_y`, and lock the canvas itself, or its moves never arrive.
- **Scaling by `pixel_ratio` on a canvas that can be larger than the device's largest texture.** Its surface was made smaller; use `frame.info.surface_ratio()`.
- **Building `CanvasInput` or `FrameInfo` values with struct literals, or naming every field of an event without `..`.** They gain fields as the crate grows, and such code stops compiling.
- **Installing an uncaptured-error handler or a device-lost callback yourself.** WebGPU keeps one of each per device; subscribe instead.
- **Reading an error at once after the call that caused it.** It arrives when the device next does work; await `validate(..)` where the verdict is needed at once.
- **Ending a block with `if let` or `match` on a render pass as its last expression.** The pass borrows its frame and a block's tail temporaries outlive the block, so the compiler reports that the frame "does not live long enough". End it with a semicolon, or bind the pass with `let`.
- **Requiring `timestamp-query`.** Not every browser or adapter grants it: ask for it as an optional feature, check `has_feature`, and leave GPU timing out where it is missing.
- **Sprites at the wrong size on a high-density screen.** The batch works in the target's device pixels; begin it with `Affine2::from_scale(Vec2::splat(frame.info.surface_ratio()))` to draw in CSS pixels.
- **Wrapping text with `layout_text` or `measure_text`.** They break only at `\n`; use `layout_paragraph` for text in a box.
- **Treating a paragraph's origin as the box's top-left corner.** It is the first baseline; the box's top is `ascent` above it.
- **Leaving the crates' notices out of the site.** Serve `WebGpuCrates.ReadNotices()` with the platform's, after every build.
- **Expecting an old `Cargo.lock` to follow a package update by itself.** A lock the platform started carries a marker comment as its third line, and while it is there `MaterializeAsync` brings moved entries in step; a lock without the marker is yours, and the build refuses with the exact `cargo update --offline -p <crate>` command to run.

## Related

- [Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - choosing among the add-ins, combining them on one clock, and the structure of a real-time 3D application
- [Graphics3D](Graphics3D.md) - the graphics crate on this canvas host: meshes, glTF models, cameras, lights, shadows, picking, particles, water and glow
- [Animation](Animation.md) - real-time 2D animation drawn as a layer of this canvas host
- [Splitting for size and speed](../13-splitting-for-size-and-speed.md) - keeping the WebGPU crates out of the first download, behind one lazy loader
- [CodeBrix.WebPlatform.WebGpu](../../libraries/CodeBrix.WebPlatform.WebGpu.md) - the library page for the repository and its three packages

## The sample

[GraphicsDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo) in the CodeBrix.WebPlatform.WebGpu repository uses the WebGpu, Graphics and Animation packages the way any application does: a backend that serves every model, panorama, font and document the frontends draw, a build program that registers the crate bundles, and two frontend applications. Its graphics application has a layers scene - a raw-`wgpu` triangle, a translucent overlay that appears at a named point, a read-out layer that only watches, pointer lock and claimed keys - and has scenes for compiling every built-in shader, a textured quad, the sprite batch, GPU text from the glyph atlas, render bundles, compute-driven particles, animated textures and GPU timers. From `samples/GraphicsDemo`, `dotnet run --project build/GraphicsDemo.BuildFrontend -- run` starts it; [the reference applications](../17-reference-applications.md) say how to run each sample.

## Documentation and source

| Document | Where |
| --- | --- |
| Complete API guide for all three packages (ships inside each package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/AGENT-README.txt) |
| Overview | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/README.md) |
| Where the blueprints start: every recipe by title | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Index.md) |
| The device, the canvas host, layers, the clock and GPU errors | [BLUEPRINTS-GpuSetupAndSurfaces.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-GpuSetupAndSurfaces.md) |
| Raw `wgpu` layers, WGSL, input, sprites, GPU text, bundles, compute and timing | [BLUEPRINTS-DrawingAndShaders.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-DrawingAndShaders.md) |
| The application around the GPU code: Cargo.toml, the build program, the page shell, security headers, tests | [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ApplicationAndBuild.md) |
| What no sample demonstrates yet | [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-NotYetCovered.md) |
| Samples and tools | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/EXTRAS-README.txt) |
| Tests, among them frontends the tests compile | [tests](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/tests) |
| Package | [`CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever) |

The packages are Apache-2.0, and the third-party crates they carry keep their own permissive licenses, listed with their license texts in the notices each package hands the build program. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [Graphics3D](Graphics3D.md) - the next add-in: 3D scenes and models drawn as a layer of this canvas
- [Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - the chapter that puts the GPU add-ins to work together
- [CodeBrix.WebPlatform.WebGpu on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu) - source, tests, blueprints and the GraphicsDemo sample
