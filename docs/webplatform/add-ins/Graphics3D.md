<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › Graphics3D</sub>

# Graphics3D

**The Graphics3D add-in brings 3D scenes to a CodeBrix.WebPlatform frontend through the crate `codebrix-webgpu-graphics`: lit meshes, glTF models with physically based shading, cameras with orbit controls, image-based light with a skybox and tone mapping, point lights, spotlights and shadows, picking, culling, levels of detail, particles, water, glow and anti-aliasing - all drawn as a layer of the [WebGpu](WebGpu.md) canvas host.** The crate takes the bytes of model files, panoramas and pictures from anywhere and never fetches anything itself, so your backend serves every model the page draws and your frontend hands the bytes over. Everything is Rust compiled into your WebAssembly, with no JavaScript of its own, and low-level `wgpu` stays available beside it.

| | |
| --- | --- |
| **Package** | [`CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever), referenced by the build program (and, for its .NET model writer, by a backend library) |
| **Adds** | The crate `codebrix-webgpu-graphics`: `GraphicsContext` and its resources and pipelines, `SpriteBatch`, `MeshRenderer`, `ModelRenderer`, `GltfDocument` and `GltfModelSet`, `Camera` and `OrbitController`, `SceneLighting` with `PointLight`, `SpotLight` and shadow settings, `SkyboxRenderer`, `ToneMapper`, `LodInstance`, `CullVolume`, `Ray`, `GlowLayer`, `BloomRenderer`, `ParticleSystem`, `WaveField`, `WaterRenderer`, `FrameTimer`. In .NET: `GraphicsCrates.Register()` and the model data writer (`CodeBrix.WebPlatform.WebGpu.Graphics.Models`) |
| **Requires** | [`CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever), which arrives as its dependency at exactly the same version, and everything the [WebGpu](WebGpu.md) add-in requires: .NET 10 or later, the platform packages of the version these packages pin, and a browser with WebGPU |

The graphics crate draws into the frame the canvas host hands it, over what the layers below drew, so a 3D scene and a 2D [Animation](Animation.md) layer can share one canvas and one clock without knowing of each other. Read the [WebGpu](WebGpu.md) page first for the device, the canvas host, layers, the clock, input and the color convention; this page builds on them.

## Add it to your application

The package belongs to the build program, like the WebGpu package it brings with it:

```bash
dotnet add package CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever
```

It copies its `webgpu-graphics-crates/` folder beside the build program, and its one call registers the WebGpu package's bundle first and then its own (the graphics crate and the glTF crates only it needs). GraphicsDemo's build program registers the Graphics and Animation bundles, from [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/build/GraphicsDemo.BuildFrontend/Program.cs):

```csharp
        // The crate bundles: registered BEFORE anything is materialized, or a frontend's
        // dependency on them is "no matching package". The Graphics and Animation packages each
        // register the WebGpu package's bundle first (wgpu, glam, codebrix-webgpu; once), then
        // their own (codebrix-webgpu-graphics; codebrix-webgpu-animation with kurbo and peniko).
        GraphicsCrates.Register();
        AnimationCrates.Register();
```

Call it before `MaterializeAsync`; calling it again, or calling `WebGpuCrates.Register()` as well, changes nothing. `GraphicsRustCrate.CrateName` (`"codebrix-webgpu-graphics"`) and `GraphicsRustCrate.RustName` (`"codebrix_webgpu_graphics"`) name the crate in code. After every build, serve `GraphicsCrates.ReadNotices()` with the platform's and the WebGpu package's notices, in the site's THIRD-PARTY-NOTICES.txt; GraphicsDemo's [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/build/GraphicsDemo.BuildFrontend/Program.cs) does it this way:

```csharp
        frontend.WriteBuiltFile(backendDirectory, "THIRD-PARTY-NOTICES.txt",
            PlatformCrates.ReadNotices() + "\n\n\n" + WebGpuCrates.ReadNotices() + "\n\n\n" + GraphicsCrates.ReadNotices() + "\n\n\n" + AnimationCrates.ReadNotices(),
            configuration, cancellationToken);
```

The frontend names both crates in its Cargo.toml by version only. Adapted from GraphicsDemo's graphics frontend, as the [ApplicationAndBuild blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ApplicationAndBuild.md) gives it:

```toml
[dependencies]
# The platform's shared crate (the one set-up call, REST transport, SignalR client), written
# into `platform/` by the build program; the generated client code (src/generated) uses it.
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "...", default-features = false, features = ["minimal", "web", "document", "mounted", "asset"] }
serde = { version = "...", features = ["derive"] }
serde_json = "..."
codebrix-webgpu = "..."
codebrix-webgpu-graphics = "..."
web-sys = { version = "...", features = ["Document", "DomRect", "Element", "Location", "Performance", "Window"] }
```

The versions are the ones the packages carry; the frontend's own Cargo.toml is the source of truth for them. The frontend never names `wgpu`, `glam`, `bytemuck` or `gltf` itself: `codebrix-webgpu` re-exports `wgpu` and `glam`, and the graphics crate re-exports `bytemuck` and carries the glTF crates. The usings for this page:

```rust
use codebrix_webgpu_graphics::{GraphicsContext, Color4, BindingEntry,
    BindingLayoutEntry, BlendPreset, ColorTargetOptions, DrawOptions,
    RgbaTextureOptions, SamplerDescription};  // the graphics crate
use codebrix_webgpu_graphics::{GltfDocument, GltfLoadOptions,
    GltfModelSet, ModelRenderer, SceneLighting};
                                              // glTF files, models
use codebrix_webgpu_graphics::shaders::BuiltInShaders;
```

A backend library that builds models in .NET references the same package for its model data writer only. Its package reference carries `ExcludeAssets="build;buildTransitive"`: without it, the package's build targets would copy the crate archives into the output folder of every project that references it, and a backend never builds a frontend. GraphicsDemo's assets library explains it in [GraphicsDemo.Assets.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Assets/GraphicsDemo.Assets.csproj):

```xml
    <!--
      The model data types and the writer of the model data format (CodeBrix.WebPlatform.WebGpu.Graphics.Models), for
      the two models built in code (the ground and the morph shape), which are served as model data blobs.
      The package also carries the graphics crates for a frontend build program, and its
      buildTransitive targets would copy them (and, through its dependency, the wgpu crates) into the
      output folder of every project that references it. A backend never builds a frontend, so that
      copy is left out here: only the library is used.
    -->
```

The build program references the package without the exclusion: there the crate folders are exactly what it needs.

## Using it

Code from the GraphicsDemo sample links to the file it comes from; the rest comes from the AGENT-README. Two conventions hold everywhere in the crate. Options and settings structs gain fields as the crate grows, so write every literal with `..Default::default()` (`SceneLighting { light_intensity: 3.0, ..SceneLighting::default() }`) and match enum variants with `..`. And a resource is released when it is dropped: there is no dispose call.

### Share the canvas host's device

`GraphicsContext::wrap_gpu_context(&gpu)` wraps the page's `GpuContext`, so the graphics crate draws with the same device, in the same frame, as everything else on the page. Keep the context in `use_hook` and clone it into the layers. From [quad_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/quad_scene.rs):

```rust
#[component]
pub fn QuadScene(context: GpuContext) -> Element {
    let graphics = use_hook(|| GraphicsContext::wrap_gpu_context(&context));
```

```rust
    let layers = use_hook(|| CanvasLayers::single(RendererHandle::new(QuadRenderer::new(graphics.clone(), view, errors))));
```

In a layer's `render`, `graphics.begin_canvas_frame(frame, depth)` turns the host's frame into a `GraphicsFrame`, and `begin_render_pass(clear_color, clear_depth)` begins a pass on it. A clear color of `None` loads what is there - a layer never clears. `GraphicsContext::create(options).await` makes a device of its own instead, and `device()`, `queue()` and `gpu_context()` hand out the `wgpu` objects.

A browser answers only asynchronously, so a factory returns its object at once, and a validation error WebGPU finds later is queued: `take_errors()` hands out the queued errors. Read it once per frame, or after loading, and show what comes out. Where the verdict is needed at once, await `build_checked()`, `try_create_shader(..)` or `validate(|c| ...)`. Checks the crate makes itself - a size of 0, a sample count other than 1 or 4 - return an `Err` at once, with a message that says what to do.

### Lit meshes and materials

For a simple scene - cubes, boxes, spheres, a ground - lit by one key light and an ambient term, with no shaders to write, use the `MeshRenderer`. `MeshShapes::cube`, `box_shape`, `plane` and `sphere` make mesh data (every argument written out; a `None` color is white), `create_mesh` uploads it, and `renderer.create_material(color, MaterialOptions)` makes a `LitMaterial`, a shared handle whose setters take `&self`. From [lit_shapes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/lit_shapes.rs):

```rust
/// Makes the renderer, the meshes, the texture and the materials.
fn create_gpu(graphics: &GraphicsContext) -> Result<Gpu, GraphicsException> {
    let renderer = MeshRenderer::new(graphics)?;
    let ground = graphics.create_mesh(&MeshShapes::plane(24.0, 24.0, None, 1.0), Some("ground"))?;
    let cube = graphics.create_mesh(&MeshShapes::cube(1.4, None), Some("cube"))?;
    let tall_box = graphics.create_mesh(&MeshShapes::box_shape(Vec3::new(0.8, 2.4, 0.8), None), Some("tall box"))?;
    let sphere = graphics.create_mesh(&MeshShapes::sphere(0.8, 40, 20, None), Some("sphere"))?;
    let small_cube = graphics.create_mesh(&MeshShapes::cube(0.35, None), Some("small cube"))?;
    let checker = graphics.create_texture_from_rgba(64, 64, &checker_pixels(64), RgbaTextureOptions { mipmaps: true, srgb: true, label: Some("ground checker".to_string()) })?;
    let repeat = graphics.create_sampler(&SamplerDescription::linear_repeat());
    let ground_material = renderer.create_material(Color4::WHITE, MaterialOptions { base_color_texture: Some(&checker), sampler: Some(&repeat), label: Some("ground"), ..MaterialOptions::default() })?;
    ground_material.set_specular_strength(0.05);
    // The checker repeats 12 times across the ground through the material's texture transform.
    ground_material.set_texture_transform(Affine2::from_scale(Vec2::splat(12.0)));
    let cube_material = renderer.create_material(Color4::new(0.85, 0.3, 0.2, 1.0), MaterialOptions { label: Some("cube"), ..MaterialOptions::default() })?;
    let box_material = renderer.create_material(Color4::new(0.95, 0.75, 0.25, 1.0), MaterialOptions { label: Some("tall box"), ..MaterialOptions::default() })?;
    box_material.set_shininess(8.0);
    let sphere_material = renderer.create_material(Color4::new(0.25, 0.45, 0.9, 1.0), MaterialOptions { label: Some("sphere"), ..MaterialOptions::default() })?;
    sphere_material.set_shininess(64.0);
    sphere_material.set_specular_strength(0.6);
    let glass_material = renderer.create_material(Color4::new(0.7, 0.95, 1.0, 0.45), MaterialOptions { label: Some("translucent sphere"), ..MaterialOptions::default() })?;
    let ring_material = renderer.create_material(Color4::new(0.9, 0.9, 0.95, 1.0), MaterialOptions { label: Some("ring"), ..MaterialOptions::default() })?;
    Ok(Gpu { renderer, ground, cube, tall_box, sphere, small_cube, ground_material, cube_material, box_material, sphere_material, glass_material, ring_material, _checker: checker, _repeat: repeat })
}
```

Each frame the renderer's `begin`, a `draw` per object and `end` record the scene:

```rust
    /// Draws the scene with the renderer's begin/draw/end.
    fn draw(gpu: &mut Gpu, pass: &mut codebrix_webgpu_graphics::RenderPass<'_>, camera: &Camera, lighting: &SceneLighting, time: f32) -> Result<(), GraphicsException> {
        let renderer = &mut gpu.renderer;
        renderer.begin(pass, camera, Some(lighting))?;
        renderer.draw(&gpu.ground, &gpu.ground_material, Mat4::IDENTITY)?;
        renderer.draw(&gpu.cube, &gpu.cube_material, Mat4::from_rotation_translation(Quat::from_rotation_y(time * 0.6) * Quat::from_rotation_x(0.3), Vec3::new(-1.8, 1.1, 0.4)))?;
        renderer.draw(&gpu.tall_box, &gpu.box_material, Mat4::from_translation(Vec3::new(1.9, 1.2, -1.2)))?;
        renderer.draw(&gpu.sphere, &gpu.sphere_material, Mat4::from_translation(Vec3::new(0.9, 0.8 + 0.25 * (time * 1.3).sin().abs(), 1.6)))?;
        renderer.draw(&gpu.sphere, &gpu.glass_material, Mat4::from_scale_rotation_translation(Vec3::splat(0.9), Quat::IDENTITY, Vec3::new(-0.6, 0.75, -2.2)))?;
        renderer.draw_instanced(&gpu.small_cube, &gpu.ring_material, &ring_worlds(time))?;
        renderer.end(pass)
    }
```

What to notice:

- Keep the texture and sampler a material samples alive as long as the material (the `_checker` and `_repeat` fields).
- A material whose color has alpha below 1 is translucent: the opaque draws go first, then the translucent ones (alpha-blended, depth read only).
- Consecutive draws of one mesh and material are one instanced draw, and `draw_instanced(&mesh, &material, &worlds)` draws a ring, a crowd or a forest from a slice of world matrices. A mirrored copy (a negative scale) still shades correctly.
- The `MeshRenderer` shades with the key light and the ambient color only (Blinn-Phong); local lights, shadows and image-based light are the model renderer's.
- `begin` takes the pass and `end` takes it again; `last_draw_call_count()` and `last_instance_count()` after `end` make a read-out.

Geometry the built-in shapes do not cover - a sloping floor, a terrain grid - comes from your own `MeshVertex` values and indices through `graphics.create_mesh_from(&vertices, &indices, label)`, and `material.set_unlit(true)` shows a texture's colors exactly, unaffected by light. A terrain with vertex colors by height, from [water_lake.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/water_lake.rs):

```rust
/// The terrain mesh: a grid over the lake, vertex colours by height (silt, sand, grass).
fn terrain(graphics: &GraphicsContext) -> Result<Mesh, GraphicsException> {
    let (n, extent) = (161u32, 260.0f32);
    let cell = extent / (n - 1) as f32;
    let mut vertices = Vec::with_capacity((n * n) as usize);
    for j in 0..n {
        for i in 0..n {
            let (x, z) = (-extent * 0.5 + i as f32 * cell, -extent * 0.5 + j as f32 * cell);
            let y = bed(x, z);
            let (dx, dz) = (bed(x + 0.5, z) - bed(x - 0.5, z), bed(x, z + 0.5) - bed(x, z - 0.5));
            let normal = Vec3::new(-dx, 1.0, -dz).normalize();
            let silt = Vec3::new(0.34, 0.32, 0.26);
            let sand = Vec3::new(0.72, 0.66, 0.48);
            let grass = Vec3::new(0.17, 0.30, 0.11);
            let c = if y < -2.5 { silt.lerp(sand, ((y + 4.5) / 2.0).clamp(0.0, 1.0)) } else { sand.lerp(grass, ((y - 0.3) / 0.6).clamp(0.0, 1.0)) };
            vertices.push(MeshVertex::new(Vec3::new(x, y, z), normal, Vec2::new(i as f32, j as f32), Color4::new(c.x, c.y, c.z, 1.0)));
        }
    }
    let mut indices = Vec::with_capacity(((n - 1) * (n - 1) * 6) as usize);
    for j in 0..n - 1 {
        for i in 0..n - 1 {
            let a = j * n + i;
            indices.extend_from_slice(&[a, a + n, a + 1, a + 1, a + n, a + n + 1]);
        }
    }
    graphics.create_mesh_from(&vertices, &indices, Some("lake bed"))
}
```

The `MeshRenderer` and the `ModelRenderer` can share one pass: the meshes first, then the models.

### Depth on a canvas

The canvas host has no depth buffer. A 3D layer keeps its own depth and begins its pass with `begin_render_pass(None, Some(1.0))`: it loads the color the host and the layers below drew, and clears only its own depth. The simplest way is a depth texture made in `resize`, from [lit_shapes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/lit_shapes.rs):

```rust
    fn resize(&mut self, _context: &GpuContext, width: u32, height: u32) {
        match self.graphics.create_depth_texture(width, height, DepthTextureOptions { label: Some("lit shapes depth".to_string()), ..DepthTextureOptions::default() }) {
            Ok(depth) => self.depth = Some(depth),
            Err(error) => self.report(error.to_string()),
        }
    }
```

```rust
        if let (Some(gpu), Some(depth)) = (self.gpu.as_mut(), self.depth.as_ref()) {
            let mut graphics_frame = graphics.begin_canvas_frame(frame, Some(depth));
            // None: LOAD the colour the host and the layers below drew; Some(1.0): clear OUR depth.
            match graphics_frame.begin_render_pass(None, Some(1.0)) {
                Ok(mut pass) => {
                    if let Err(error) = LitShapesRenderer::draw(gpu, &mut pass, &self.camera, &self.lighting, time as f32) {
                        failure = Some(error.to_string());
                    }
                    counts = (gpu.renderer.last_draw_call_count(), gpu.renderer.last_instance_count());
                }
                Err(error) => failure = Some(error.to_string()),
            };
        }
```

The other way is a `CanvasFrameTarget` the layer keeps (`graphics.create_canvas_frame_target(CanvasFrameTargetOptions::default())` in `prepare`, then `graphics.begin_canvas_frame_on(frame, &mut target)` each frame): it keeps a depth buffer at the canvas's size by itself, with no resize code, and draws with 1 or 4 samples (see "Anti-aliasing" below).

### Cameras and the orbit controls

A `Camera` has `position`, `target`, `up`, `projection` (`ProjectionKind::Perspective` or `Orthographic`), `field_of_view`, `orthographic_height`, `near_plane` and `far_plane` - right-handed, y up, depth 0 to 1 as WebGPU has it. A fixed camera needs no controller; set it once, as [page_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/page_scene.rs) does:

```rust
        let mut camera = Camera::new();
        camera.position = Vec3::new(0.0, 1.6, 7.5);
        camera.target = Vec3::new(0.0, 0.0, 0.0);
        camera.field_of_view = 40f32.to_radians();
        camera.near_plane = 0.1;
        camera.far_plane = 100.0;
```

An `OrbitController` wraps an `OrbitCamera` (target, yaw, pitch, distance) and gives the visitor the viewer's controls in one type: a drag with the left button, a pen's tip or one finger orbits, with the content following the pointer; a drag with the right or middle button, or with Shift held, pans; the wheel zooms; two fingers pan and pinch. Until the first drag the camera turns by itself. The layer forwards every input and, once per frame in this order, calls `update`, `set_viewport` and `apply`. From [lit_shapes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/lit_shapes.rs):

```rust
        let mut orbit = OrbitCamera::new();
        orbit.target = Vec3::new(0.0, 0.6, 0.0);
        orbit.set_distance(9.0);
        orbit.set_pitch(0.45);
```

```rust
        let resumes = *self.resume_requests.peek();
        if resumes != self.resumes_seen {
            self.resumes_seen = resumes;
            self.controller.set_auto_orbit(true);
        }
        self.controller.update(time);
```

```rust
        // The canvas's CSS height: a pan moves the scene exactly with the pointer.
        self.controller.set_viewport(&self.camera, frame.info.height as f32 / frame.info.surface_ratio() as f32);
        self.controller.apply(&mut self.camera);
```

```rust
    /// Drag (or one finger): orbit, the scene following the pointer. Right-button, middle-button or
    /// Shift drag: pan. Wheel: zoom. Two fingers: pan and pinch-zoom.
    fn input(&mut self, input: &CanvasInput) {
        self.controller.input(input);
    }
```

`update(time)` runs the auto-orbit on the clock's time, so it stops with the clock. `set_viewport(&camera, css_height)` lets a pan move the content at the target's depth exactly with the pointer at any zoom. `OrbitLimits` hold the pitch and distance ranges (`OrbitController::with_limits` for your own), and `pan_bounds` a box the target stays in. The right button reaches the controller because the canvas host suppresses the browser's context menu by default.

An orthographic camera zooms too: switch `camera.projection` at run time and set the orthographic height once, on the frame of the switch; from then on the controller scales it with the distance. From the same file:

```rust
        let orthographic = *self.orthographic.peek();
        self.camera.projection = if orthographic { ProjectionKind::Orthographic } else { ProjectionKind::Perspective };
        if orthographic && !self.was_orthographic {
            // Switched to orthographic: a view height of 0.9 x the distance, set ONCE before the
            // next apply. The controller takes that ratio from the camera and from then on zooms
            // the orthographic view itself (the wheel and a pinch scale the height with the
            // distance, within the distance limits).
            self.camera.orthographic_height = self.controller.orbit.distance() * 0.9;
        }
        self.was_orthographic = orthographic;
```

To aim at a model of unknown size, `controller.frame_box(min, max, &camera, aspect)` puts the target at the box's center, picks a distance at which the box's bounding sphere fits in view from every direction, and scales the distance limits and pan bounds to it. It leaves the camera's planes alone, so set them from the model's radius. From [model_layer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/model_layer.rs):

```rust
        // Frame the model (OrbitController::frame_box: the target at the box's centre, a distance
        // that fits it in view, distance limits and pan bounds scaled to it); it turns slowly by
        // itself until the first drag.
        let radius = ((model.bounds_max() - model.bounds_min()).length() * 0.5).max(0.01);
        let mut orbit = OrbitCamera::new();
        orbit.set_pitch(0.25);
        let mut controller = OrbitController::new(orbit);
        controller.frame_box(model.bounds_min(), model.bounds_max(), &self.camera, 16.0 / 9.0);
        controller.auto_orbit_start_yaw = 0.6;
        controller.auto_orbit_speed = 0.25;
        self.controller = controller;
        self.camera.near_plane = radius * 0.05;
        self.camera.far_plane = radius * 60.0;
```

Pass a world-space box for a model under a world matrix, and `model.culling_bounds()` for an animated model, whose clips reach beyond its rest pose. A fly-through or a fixed vantage point for a test is a camera placed from a pure function of the clock's time after the controller applied, so pausing and seeking move it exactly ([lod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/lod.rs) does this).

### Models: two routes to the same `Model`

A browser has no file system and cannot wait for a fetch inside a call, so the crate takes bytes your application fetched, by one of two routes that end in the same `Model`:

| Route | For | The crate's side |
| --- | --- | --- |
| glTF files | Models authored in a 3D tool: `.gltf` with external files, `.gltf` with data URIs, `.glb` | Read in the browser: `GltfDocument::parse`, then `GltfModelSet::add` and `create_models`. Nothing is converted on the backend |
| Model data | Models your application makes in .NET: a ground, a shape built in code, data from another format | The crate's own binary format (`.cbmd`), written by the .NET `ModelDataWriter` and read by `graphics.load_model` or `load_models` |

The two loaders are separate entry points on purpose: an application that only loads model data carries no glTF code in its WebAssembly file. A `Model` is a cheap handle (clones share it) with `bounds_min()`, `bounds_max()`, `bounds_center()`, `culling_bounds()`, `triangle_count()`, `animations()`, `nodes()`, `materials()`, `find_node(name)`, `find_animation(name)`, `warnings()`, and `create_instance()` / `create_instance_at(world)`.

### Loading glTF models

Loading is two steps, with your application doing the fetching. First parse the model file and ask which other files it names; then build the models, handing the loader a function that answers each address from what you fetched. The AGENT-README's outline:

```rust
// 1. parse the model file and ask which other files it names
let document = GltfDocument::parse(&model_bytes)?;   // .gltf or .glb
let wanted = document.external_files(Some("models/forest"), true);
let mut files = HashMap::new();
for file in &wanted {
    files.insert(file.address.clone(), fetch(&file.address).await?);
}
// 2. build the model data, the files handed over by address; upload
let mut set = GltfModelSet::new();
set.add(&document, "tree", Some("models/forest"),
    &|address| files.get(address).map(Vec::as_slice),
    &GltfLoadOptions::default())?;
let models: Vec<Model> = set.create_models(&graphics,
    &ModelLoadOptions::default())?;
```

`external_files(base_address, images)` lists every buffer and image whose URI is not a data URI, each with an `address` joined to the base address (`/` separators, percent escapes undone, `.` and `..` resolved). The build asks its file function for exactly these addresses, so pass the same base address to both calls; `images: false` leaves the images out for models loaded without textures.

**Sharing.** Within one `GltfModelSet`, an external image is fetched, decoded and stored once however many models name it - by address, so two models in sibling folders that name `../Textures/bark.jpg` share it - and with `create_models` it is uploaded once across calls. Keep one set for the models of a scene, even when they load at different times. GraphicsDemo's viewer builds in two loads and proves the sharing by comparing two models' first textures, from [viewer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer.rs):

```rust
        let mut set = GltfModelSet::new();
        let mut made: Vec<(usize, Model)> = Vec::new();
        for batch in [&first, &second] {
            model_files::add_models(&mut set, &self.loaded.files, batch, &GltfLoadOptions::default())?;
            let gpu = set.create_models(&self.graphics, &ModelLoadOptions::default()).map_err(|e| e.to_string())?;
            for (k, model) in batch.iter().zip(gpu) {
                made.push((with_file[*k], model));
            }
        }
```

```rust
            Some((a, ma, b, mb)) => match (ma.textures().first(), mb.textures().first()) {
                (Some(ta), Some(tb)) if Rc::ptr_eq(ta, tb) => format!("ok: '{}' (first load) and '{}' (second load) hold the same texture of {}", self.scene.models[a].name, self.scene.models[b].name, pack_of(a)),
```

`GltfLoadOptions` holds `load_textures`, `mipmaps`, `color_textures_srgb`, `generate_tangents`, `max_texture_size` (0 keeps every image's size; otherwise an image is halved until both sides fit) and `share_vertex_data`. Decoded textures are uncompressed RGBA8 on the GPU, so `max_texture_size` is the main lever on a scene's memory. A shared image is decoded at the size of the first add that brings it.

To look at a model's shape before deciding to load it, add it to a throwaway set with `load_textures: false` and read its bounds from `probe.data_set()`; nothing is decoded or uploaded. From [page_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/page_scene.rs):

```rust
        let shape_only = GltfLoadOptions { load_textures: false, ..GltfLoadOptions::default() };
        let mut standing = Vec::new();
        for index in 0..self.files.models.len() {
            if standing.len() >= MODEL_COUNT {
                break;
            }
            let mut probe = GltfModelSet::new();
            let added = model_files::add_models(&mut probe, &self.files, &[index], &shape_only)?;
            let (min, max) = probe.data_set().models[added[0]].bounds();
            let size = max - min;
            let wide = size.x.max(size.z);
            if size.y > 0.4 * wide && wide > 0.0 {
                standing.push(index);
            }
        }
```

**What the loader reads.** The AGENT-README holds the full support table; the main lines:

| In the file | What the loader does |
| --- | --- |
| Triangles, triangle strips and fans; every accessor type, interleaved and sparse accessors, `KHR_mesh_quantization` | Read (strips and fans become lists) |
| Points and lines | Left out, with a warning |
| Missing normals, or missing tangents with a normal map | Generated |
| `TEXCOORD_0`, `TEXCOORD_1`, `COLOR_0`, `JOINTS_0` / `WEIGHTS_0`, morph targets, animations (step, linear, cubic spline) | Read; four joint influences per vertex |
| Metallic-roughness, normal, occlusion and emissive maps, alpha modes, double-sided, `KHR_texture_transform`, `KHR_materials_emissive_strength`, `KHR_materials_unlit` | Read and drawn |
| Other material extensions (clear coat, transmission, sheen, specular and more) | Captured and approximated, with a warning naming them |
| PNG and JPEG textures | Read; any other image format is left out with a warning (a PNG or JPEG fallback source is used when the file has one) |
| Cameras, `KHR_lights_punctual`, material variants | Ignored |
| Required Draco or meshopt compression, glTF 1.0 | Refused with an error |

A buffer that is not supplied is an error; everything else the builder cannot use is a warning, left out (`set.warnings(i)`, and `model.warnings()` after the upload). A damaged file is refused with a message that names the place, never with a panic. The errors appear in the browser, so check your application's model files in its own tests. `document.node_extras(node)` hands out a node's extras - an exporter's custom properties - as compact JSON text.

### Placing and drawing models

A `ModelInstance` is a model placed in the scene: `model.create_instance_at(world)` gives one with a world matrix, and you keep the instances in a `Vec`. The `ModelRenderer` (`graphics.create_model_renderer()`) draws any number of instances of any models; instances of one model become one instanced draw per primitive. GraphicsDemo places its instances from the backend's scene description, from [viewer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer.rs):

```rust
        for placement in &self.scene.placements {
            let Some(model) = models.get(placement.model_index as usize) else {
                return Err(format!("The placement of '{}' names model {} of the scene, which has {}.", placement.model, placement.model_index, models.len()));
            };
            // The order: scale, then the turn about Y, then the translation.
            let world = Mat4::from_scale_rotation_translation(Vec3::splat(placement.scale), Quat::from_rotation_y(placement.rotation_y), vec3(&placement.translation));
            triangles += model.triangle_count() as u64;
            instances.push(model.create_instance_at(world));
        }
```

The renderer finishes in two halves: `end_opaque` draws the opaque and alpha-tested parts of everything queued, and `end_blended` draws the blended parts back to front. A scene with a sky draws the skybox between them, because a blended part with only sky behind it would otherwise be covered by the sky. GraphicsDemo's demos share this helper, from [mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/mod.rs):

```rust
/// The usual drawing of a set of instances: begin, every instance, the opaque parts, the sky
/// behind them, then the blended parts.
pub fn draw_models(renderer: &mut ModelRenderer, instances: &[ModelInstance], pass: &mut RenderPass<'_>, context: &mut DrawContext<'_>, lighting: &SceneLighting) -> Result<(), GraphicsException> {
    renderer.begin(pass, context.camera, Some(lighting))?;
    for instance in instances {
        renderer.draw(instance)?;
    }
    renderer.end_opaque(pass)?;
    context.skybox.draw(pass, context.camera, Some(lighting))?;
    renderer.end_blended(pass)
}
```

`end(&mut pass)` does both halves, for a scene without a sky. The model renderer shades with physically based materials: base color, metallic-roughness, normal, occlusion and emissive maps, vertex colors, texture transforms, unlit materials, the alpha modes, double-sided parts, mirroring, GPU skinning and morph targets, up to eight directional lights, local lights, shadows, and image-based or hemispheric ambient light.

Models of different sizes can be normalized for a row of previews: keep, per instance, the inverse of its radius, its bounds center and a place, and build the world matrix each frame from [page_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/page_scene.rs):

```rust
            // Each model turns about its own upright axis, at its place in the row (time from the
            // frame: pausing the clock stops them).
            for (k, (instance, scale, center, place)) in gpu.instances.iter_mut().enumerate() {
                let turn = Quat::from_rotation_y(time * 0.8 + k as f32 * 0.9);
                instance.world = Mat4::from_translation(Vec3::new(*place, 0.0, 0.0)) * Mat4::from_quat(turn) * Mat4::from_scale(Vec3::splat(*scale)) * Mat4::from_translation(-*center);
            }
```

Read the matrix product right to left: the model's center moves to the origin first, then it is scaled, turned and moved to its place (glam's column-vector order).

### Animation clips, skinning and morph targets

The clips are part of the model (`model.animations()`), and each instance has its own `AnimationPlayer`: `instance.animation()`. The player writes the instance's pose - local transforms and morph weights - and the model renderer skins a skinned primitive and morphs a primitive with morph targets on the GPU. Nothing else is needed: load the model, play a clip, draw the instance.

| Call | What it does |
| --- | --- |
| `play(clip, PlayOptions::default())`, `play_named("walk", ..)` | Replaces every clip on its layer, weight 1 |
| `cross_fade_named("run", 0.4, ..)` | Fades the layer's clips out while the new one fades in |
| `blend_named("wave", 0.5, PlayOptions { layer: 1, .. })` | Adds a clip with a weight; a higher layer overrides what it animates by its weight |
| `PlayOptions { loop_mode, speed, start_time, layer }` | `AnimationLoopMode::Loop` (default), `PingPong` or `Once` (holds the last frame) |
| `update_to(time)`, `update_to_since_zero(time)`, `update(delta)` | Advance the clips; see below |
| `finished_clips()` | The once-clips that ended in the last update - start the next clip from there |

Time comes from the frame; the player never reads a clock. `update_to(frame.info.time)` advances by the difference to its previous call, so pausing the host's clock holds the pose, the clock's speed scales it, and a seek moves the clips to the matching place. Its first call only records the time: for a page opened at `?t=12`, use `update_to_since_zero`, which poses the clips as if they had been playing since time zero. A skinned or morphing model playing a clip the visitor picks, from [model_layer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/model_layer.rs):

```rust
    /// Makes the GPU model.
    fn create_model(&self, graphics: &GraphicsContext) -> Result<Model, String> {
        match self {
            ModelSource::Blob(bytes) => graphics.load_model(bytes, &ModelLoadOptions::default()).map_err(|e| e.to_string()),
            ModelSource::Files(files) => {
                let mut set = GltfModelSet::new();
                model_files::add_models(&mut set, files, &[0], &GltfLoadOptions::default())?;
                set.create_models(graphics, &ModelLoadOptions::default()).map_err(|e| e.to_string())?.into_iter().next().ok_or_else(|| "The model file gave no model.".to_string())
            }
        }
    }
```

```rust
        let model = self.source.create_model(&self.graphics)?;
        let mut instance = model.create_instance();
        let clip = self.clip.peek().clone();
        instance.animation().play_named(&clip, PlayOptions::default()).map_err(|e| e.to_string())?;
        self.playing = clip;
```

```rust
            {
                let mut player = gpu.instance.animation();
                if wanted != self.playing {
                    // A new clip from the page: cross-fade to it over a third of a second.
                    match player.cross_fade_named(&wanted, 0.3, PlayOptions::default()) {
                        Ok(_) => self.playing = wanted.clone(),
                        Err(error) => failures.push(error.to_string()),
                    }
                }
                // The pose at the frame's time.
                player.update_to(time);
                if let Some(state) = player.get_state(player.state_count().saturating_sub(1)) {
                    view.clip = state.name().unwrap_or("").to_string();
                    view.clip_time = (state.time() * 1000.0).round() / 1000.0;
                }
                view.states = player.state_count();
            }
```

Choose `update_to` unless you need per-actor schedules; GraphicsDemo's viewer, in [viewer_actors.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer_actors.rs), advances its actors by `delta` and, on a jump of the clock, re-poses every actor from its schedule - starting clips with a `start_time` and rebuilding a cross-fade with `blend_named`, `set_weight` and `fade_to`. Actors that walk a ring or circle overhead get their world matrix from a pure function of the scene time, so their place is exact after a pause or a seek.

After posing, `instance.get_node_world_matrix(node)` is a node's current world matrix (its `w_axis` is the position) and `get_node_world_matrix_named(name)` finds the first node of that name - the way to attach a light, a glow or an emitter to a moving part. `instance.begin_pose_edit()` poses nodes and morph weights by hand; the edit ends when it is dropped.

### Changing a loaded model's materials

`model.material_mut(Some(i))` hands out a material's factors, alpha mode and emissive settings, and `set_material_texture(material, ModelTextureKind::BaseColor, texture)` swaps a texture. Both need the model's only handle: call them right after loading, before any `create_instance`, clone or draw, or they return an error that says so. A glass copy of a model, from [translucency.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/translucency.rs), where `kit.changed` builds a separate copy and runs the edit while it is the only handle:

```rust
        let glass = |name: &str, kit: &mut Kit<'_>| {
            kit.changed(name, |model| {
                let material = model.material_mut(Some(0))?;
                material.alpha_mode = MaterialAlphaMode::Blend;
                material.base_color_factor.w = 0.4;
                material.double_sided = true;
                Ok(())
            })
        };
```

Animated textures on a model live on the renderer, so the model may be shared: `renderer.set_material_texture_transform(&model, material, kind, Affine2)` scrolls or turns a slot's texture coordinates (a river), and `renderer.set_material_texture_override(&model, material, kind, Some(&texture))` makes a slot sample another texture (a flipbook). Every instance of that model in that renderer changes; set one value per material per frame, before the frame's first `begin`.

### Image-based light, the sky and environments

An environment is three cube maps baked on the GPU - the radiance, the diffuse irradiance and the prefiltered specular radiance - that light the models and draw the sky. `SceneLighting::default()` is lit by the context's default environment, a procedural sky with its sun. A quick model preview needs nothing more, from [model_layer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/model_layer.rs):

```rust
            let lighting = SceneLighting::default();
            let graphics = self.graphics.clone();
            let result: Result<(), codebrix_webgpu_graphics::GraphicsException> = (|| {
                let mut graphics_frame = graphics.begin_canvas_frame(frame, Some(depth));
                let mut pass = graphics_frame.begin_render_pass(None, Some(1.0))?;
                gpu.renderer.begin(&pass, &self.camera, Some(&lighting))?;
                gpu.renderer.draw(&gpu.instance)?;
                // Opaque parts, the sky behind them, then any blended parts over both.
                gpu.renderer.end_opaque(&mut pass)?;
                gpu.skybox.draw(&mut pass, &self.camera, Some(&lighting))?;
                gpu.renderer.end_blended(&mut pass)?;
                Ok(())
            })();
```

The closure returning a `Result` lets every fallible call use `?` inside `render`, which itself returns nothing; the one error is reported afterwards. The ways to make an environment:

| Call | From |
| --- | --- |
| `graphics.default_environment()` | The procedural sky with the defaults, baked on first use and kept by the context |
| `graphics.create_procedural_sky(Some(&ProceduralSkyOptions { .. }), options)` | A procedural sky: sun direction, color and size, zenith, horizon and ground colors, turbidity |
| `graphics.create_environment_from_bytes(&hdr_bytes, options)` | The bytes of a Radiance `.hdr` panorama, decoded in the browser |
| `graphics.create_environment(&float_image, options)` | A linear equirectangular panorama in memory, as a `FloatImage` - one you make in code, or one your backend decoded from another format |

A procedural sky baked once, whose bright side matches the sun light, from [viewer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer.rs):

```rust
        // The late-morning sky, baked once into an environment: its bright side
        // matches the sun light, its ground half is a dark meadow green.
        let light = &self.scene.lighting;
        let sky_options = ProceduralSkyOptions {
            sun_direction: vec3(&light.sun_direction),
            zenith_color: color(&light.sky_zenith_color),
            horizon_color: color(&light.sky_horizon_color),
            ground_color: color(&light.sky_ground_color),
            turbidity: light.sky_turbidity,
            ..ProceduralSkyOptions::default()
        };
        let started = now_ms();
        let sky = self.graphics.create_procedural_sky(Some(&sky_options), Some(&EnvironmentOptions { label: Some("viewer sky".to_string()), ..EnvironmentOptions::default() })).map_err(|e| e.to_string())?;
        self.environment_build_ms = now_ms() - started;
```

```rust
            (EnvironmentChoice::ProceduralSky, _) => {
                let lighting = SceneLighting {
                    light_direction: vec3(&light.sun_direction),
                    light_color: color(&light.light_color),
                    light_intensity: light.light_intensity,
                    environment: Some(gpu.sky.clone()),
                    environment_intensity: 1.0,
                    exposure: 1.0,
                    ..SceneLighting::default()
                };
                Some((lighting, "procedural sky".to_string(), gpu.sky.size()))
            }
```

A large `.hdr` panorama is worth fetching only when the visitor asks for it. The page starts the fetch the first time the switch is pressed, and the layer builds the environment on the first frame the bytes are there, with the sun light off because the panorama carries its own light. From [viewer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer.rs):

```rust
        if choice == EnvironmentChoice::Cathedral && gpu.cathedral.is_none() && !self.cathedral_failed {
            let PanoramaBytes::Loaded(bytes) = self.controls.panorama.peek().clone() else {
                return None;
            };
            let started = now_ms();
            match self.graphics.create_environment_from_bytes(&bytes, Some(&EnvironmentOptions { label: Some("small cathedral".to_string()), ..EnvironmentOptions::default() })) {
                Ok(environment) => {
                    gpu.cathedral = Some(environment);
                    self.environment_build_ms = now_ms() - started;
                }
                Err(error) => {
                    self.cathedral_failed = true;
                    self.report(format!("The panorama could not be made into an environment: {error}"));
                    return None;
                }
            }
        }
```

A failed build is remembered, so the layer does not try again every frame. `SceneLighting`'s `environment` (`None` for the context's default), `environment_intensity`, `environment_rotation` and `ambient` (`AmbientLighting::Environment`, the default, or `Hemisphere` with `ambient_color`, `ambient_ground_color` and `ambient_up`) choose how the scene is lit. `EnvironmentOptions::cube_size` sets the size of the cube the skybox shows (default 512): raise it for a panorama with fine detail - its memory grows with the square - while the lighting does not change with it.

The `SkyboxRenderer` (`graphics.create_skybox_renderer()`) draws the lighting's environment with `skybox.draw(&mut pass, &camera, Some(&lighting))`. It tests depth at the far plane and writes none, so it fills only the pixels nothing opaque covered: draw it after `end_opaque` and before `end_blended`, in a pass whose depth was cleared to 1. `set_blur(0..1)` softens it.

### The HDR path and tone mapping

Physically based lighting produces values above 1. Drawing the scene into an `Rgba16Float` target and tone mapping it into the canvas keeps highlights and colors believable, with a choice of curve and an exposure. The target is a `HeadlessRenderTarget` ("headless" means "not the canvas") made in `resize`, from [viewer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer.rs):

```rust
    fn resize(&mut self, _context: &GpuContext, width: u32, height: u32) {
        if self.options.hdr {
            let options = HeadlessTargetOptions { format: wgpu::TextureFormat::Rgba16Float, with_depth: true, depth_format: DEPTH_FORMAT };
            match self.graphics.create_headless_target(width, height, options) {
                Ok(hdr) => self.hdr = Some(hdr),
                Err(error) => self.report(error.to_string()),
            }
        } else {
            match self.graphics.create_depth_texture(width, height, DepthTextureOptions { format: DEPTH_FORMAT, label: Some("viewer depth".to_string()) }) {
                Ok(depth) => self.depth = Some(depth),
                Err(error) => self.report(error.to_string()),
            }
        }
    }
```

Each frame is two passes: the scene into the HDR target, cleared, with its own depth; then a pass on the canvas frame that loads and tone maps the whole target onto it:

```rust
                    (Some(hdr), _) if options.hdr => {
                        let mut graphics_frame = graphics.begin_canvas_frame(frame, None);
                        {
                            // The scene into the HDR target: cleared (black under the skybox, the
                            // flat sky without it), its own depth cleared to 1.
                            let clear = if options.skybox { Color4::BLACK } else { flat_sky };
                            let mut pass = graphics_frame.begin_render_pass_to(&hdr.view(), Some(clear), Some(1.0))?;
```

```rust
                            gpu.renderer.begin(&pass, &self.camera, Some(lighting))?;
                            for instance in &gpu.instances {
                                gpu.renderer.draw(instance)?;
                            }
                            // Opaque parts, then the sky (it fills only the pixels nothing opaque
                            // covered), then the blended parts over both.
                            gpu.renderer.end_opaque(&mut pass)?;
                            if options.skybox {
                                gpu.skybox.draw(&mut pass, &self.camera, Some(lighting))?;
                            }
                            gpu.renderer.end_blended(&mut pass)?;
```

```rust
                        // Then the tone map into the canvas frame (LOAD: a layer never clears).
                        let mut pass = graphics_frame.begin_render_pass(None, None)?;
                        gpu.tone_mapper.apply_in_pass(&mut pass, hdr.color())?;
                        drawn_operator = Some(operator);
                        Ok(())
```

The `ToneMapper` (`graphics.create_tone_mapper()`) has public fields `operator` - `ToneMapOperator::AcesFitted` (default), `KhronosPbrNeutral`, `Reinhard`, `AcesNarkowicz` or `Clamp`, listed in `ToneMapOperator::ALL` by `name()` - and `exposure`, set every frame from page signals in the sample. Three settings scale brightness, and each has one job:

| Setting | What it scales |
| --- | --- |
| `ToneMapper::exposure` | On the HDR path, the one control for the picture's brightness: everything in the HDR target, before the curve. It changes nothing about what blooms |
| `SceneLighting::exposure` (default 1) | What the model renderer, the skybox and the water output - not the `MeshRenderer`, glows or particles. Leave it at 1 on the HDR path; without a tone mapper it is the scene's brightness |
| `SkyboxDrawOptions::exposure` | Only a skybox drawn with `draw_environment`, without a lighting |

The tone-mapped scene is opaque, so it covers every layer below it: put 2D layers above it. Without the HDR target, draw the models and the skybox straight into the canvas frame with a depth of the layer's own; the canvas's sRGB view encodes them, and `clear_color` - linear, so convert a color written as sRGB bytes - is the flat sky. For an inset (a small second view), set the inset's rectangle on the canvas pass with `pass.set_viewport(..)` and tone map the inset's HDR target into it; [culling.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/culling.rs) draws an overview inset from a second camera another way, through an 8-bit target and a sprite batch.

### Models on the page

Models can float over a page's own background and text - a product turning beside its description - with the page showing everywhere the models are not and no fringes at their edges. The canvas is `transparent: true` with no frame in its styling, there is no skybox, the HDR target is cleared to transparent, and the tone mapper's `preserve_alpha` keeps the scene's alpha. From [page_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/page_scene.rs):

```rust
        let mut tone_mapper = self.graphics.create_tone_mapper().map_err(|e| e.to_string())?;
        tone_mapper.operator = ToneMapOperator::KhronosPbrNeutral;
        // DRAWING ON THE PAGE WITH HDR: keep the scene's alpha through the tone map.
        tone_mapper.preserve_alpha = true;
```

```rust
                let mut graphics_frame = graphics.begin_canvas_frame(frame, None);
                {
                    // The scene into the HDR target, cleared to TRANSPARENT: no sky, no backdrop.
                    let mut pass = graphics_frame.begin_render_pass_to(&hdr.view(), Some(Color4::TRANSPARENT), Some(1.0))?;
                    gpu.renderer.begin(&pass, camera, Some(&lighting))?;
                    for (instance, _, _, _) in &gpu.instances {
                        gpu.renderer.draw(instance)?;
                    }
                    gpu.renderer.end(&mut pass)?;
                }
                // The tone map over the canvas frame (LOAD), keeping the scene's alpha.
                let mut pass = graphics_frame.begin_render_pass(None, None)?;
                gpu.tone_mapper.apply_in_pass(&mut pass, hdr.color())?;
                Ok(())
```

The canvas sits `absolute inset-0` inside a `relative` element that carries the page's background and HTML, as the [WebGpu](WebGpu.md) page shows. Without `preserve_alpha`, the tone map replaces the target and gives bright or dark rims at partial alpha. Without HDR, draw the models straight into the frame (the host's clear is transparent) and leave the skybox out.

### Point lights and spotlights

Local lights go into `SceneLighting::local_lights`: `PointLight::new(position, color, intensity, range)` and `SpotLight::new(position, direction, color, intensity, range, inner_angle, outer_angle)`, each `.into()` a `LocalLight`. The falloff is the inverse square, eased to exactly 0 at `range`; a spot is full within `inner_angle`, dark from `outer_angle` (radians from its axis), smooth between. At 1 m a local light of intensity i lights like a directional light of intensity i. Lights are read at every `begin`, so they can move every frame. From [lights.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/lights.rs):

```rust
        let mut lighting = dim_lighting(frame.environment, 0.12, 0.05, Vec3::new(-0.3, -1.0, -0.2));
        let count = (settings.get("lamps").round() as usize).min(self.posts.len());
        let intensity = settings.get("lamp-intensity");
        let range = settings.get("lamp-range");
        for (i, post) in self.posts.iter().take(count).enumerate() {
            let wobble = if settings.on("moving") && i % 4 == 0 { Vec3::new((t * 0.7 + i as f32).sin(), 0.0, (t * 0.7 + i as f32).cos()) } else { Vec3::ZERO };
            let (r, g, b) = LAMP_COLORS[i % LAMP_COLORS.len()];
            lighting.local_lights.push(PointLight::new(*post + Vec3::new(0.0, 1.6, 0.0) + wobble, Color4::new(r, g, b, 1.0), intensity, range).into());
        }
        if settings.on("spot") {
            let outer = settings.get("spot-outer").to_radians();
            let inner = settings.get("spot-inner").to_radians().min(outer);
            lighting.local_lights.push(SpotLight::new(Vec3::new(0.0, 7.0, 0.0), Vec3::NEG_Y, Color4::new(1.0, 0.95, 0.85, 1.0), 120.0, 12.0, inner, outer).into());
        }
```

The model renderer shades at most `SceneLighting::MAX_LOCAL_LIGHTS` local lights in a pair. When more are given, every `begin` picks, among the lights whose reach gets into the camera's view, those that matter most - brightest for their distance from the camera - so far lamps go dark, never one next to the camera. `frame_stats().local_lights` says how many it shaded. A pair without local lights uses shader variants without them and costs nothing more.

A light that follows a moving bone reads the node's matrix after the instance is posed for the frame, from the same file:

```rust
        // The archer walks a circle round the chest, its clip on the frame's time.
        let (at, yaw) = on_circle(Vec3::ZERO, 3.0, 0.35 * t);
        let archer = &mut self.instances[self.archer];
        archer.world = world(2.0, yaw, at);
        archer.animation().update_to(frame.time);
        self.hand = archer.get_node_world_matrix_named("arm-right").map(|m| m.transform_point3(Vec3::ZERO) + Vec3::new(0.0, 0.25, 0.0));
```

Set the world matrix and pose the animation before reading the node matrix, or the light lags a frame behind. Local lights have no light cookies or area lights, and point lights cast no shadows.

### Shadows

Switch shadows on in the `SceneLighting` and draw as always: the renderer's first finishing call draws the shadow passes on an encoder of its own and submits them before the frame, so the maps are finished before anything samples them.

- **The sun's shadow.** "The sun" is the key light (`light_direction`, `light_color`, `light_intensity`). `SceneLighting::sun_shadows` takes `SunShadowSettings`, made with `SunShadowSettings::covering(min, max)` - the one box the shadow map covers - with `map_size` (`ShadowMapSize::Size1024`, `Size2048`, `Size4096`), `softness` (samples averaged per pixel: 1, 4, 9, 16 or 25) and `strength` (0 to 1). Outside the box nothing is in the sun's shadow, and a texel is the box's width over the map size, so keep the box as small as the scene allows.
- **Cascades.** `SunShadowSettings::covering(min, max).with_cascades(4, 400.0)` cuts the camera's view in depth and gives each slice a map of its own: sharp near the camera, coarser far off. The maps move in whole texels, so edges do not crawl; each cascade is one more shadow pass.
- **Spotlight shadows.** A `SpotLight` opts in with `.with_shadows(true)`, and `SceneLighting::spot_shadows` takes `SpotShadowSettings { map_size, softness, strength }`. At most `SceneLighting::MAX_SHADOWED_SPOTLIGHTS` cast in a pair; the others still light, without shadows.
- **Per instance.** `casts_shadows` and `receives_shadows` (both true by default). Opaque and alpha-tested parts cast, in their current pose; blended parts, hidden nodes and instances whose alpha is below 1 never cast.

From [shadows.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/shadows.rs):

```rust
        // The sun from the azimuth and elevation: light_direction is the way the light travels.
        let (azimuth, elevation) = (settings.get("sun-azimuth").to_radians(), settings.get("sun-elevation").to_radians());
        let towards_sun = Vec3::new(azimuth.sin() * elevation.cos(), elevation.sin(), azimuth.cos() * elevation.cos());
        let mut lighting = dim_lighting(frame.environment, 0.45, 2.2, -towards_sun);
        self.region = if settings.get("region") >= 0.5 { (MIDDLE_MIN, MIDDLE_MAX) } else { (SCENE_MIN, SCENE_MAX) };
        let size = map_size(settings.get("map-size"));
        let softness = settings.get("softness") as u32;
        let strength = settings.get("strength");
        lighting.sun_shadows = SunShadowSettings { enabled: settings.on("sun-shadows"), map_size: size, softness, strength, ..SunShadowSettings::covering(self.region.0, self.region.1) };
        self.spots = settings.get("spots").round() as usize;
        let spot_size = map_size(settings.get("spot-map-size"));
        lighting.spot_shadows = SpotShadowSettings { map_size: spot_size, softness, strength };
        for i in 0..self.spots {
            let angle = i as f32 / 6.0 * std::f32::consts::TAU + 0.3 * t;
            let rig = Vec3::new(1.0, 0.0, 2.0) + Vec3::new(angle.cos() * 4.0, 6.0, angle.sin() * 4.0);
            let aim = Vec3::new(1.0, 0.0, 2.0) + 0.6 * Vec3::new((t * 0.5 + i as f32).sin(), 0.0, (t * 0.5 + i as f32).cos());
            let (r, g, b) = SPOT_COLORS[i];
            let spot = SpotLight::new(rig, aim - rig, Color4::new(r, g, b, 1.0), 30.0, 15.0, 12f32.to_radians(), 22f32.to_radians()).with_shadows(true);
            lighting.local_lights.push(spot.into());
        }
```

```rust
        let ground = kit.ground()?;
        let mut instances = vec![ground.create_instance()];
        // The ground receives, but casts nothing (it is under everything).
        instances[0].casts_shadows = false;
```

`light_direction` is the way the light travels: the negative of the direction toward the sun. Each shadow pass culls against its own light's volume, so an object behind the camera still casts into view. Ambient and image-based light are never shadowed, and the bias against shadow acne is fixed. `frame_stats()` reports `shadow_passes` and `shadow_draw_calls`.

### Per-instance tint, fade, glow and visible parts

Many instances of one model can each look a little different, with fields whose defaults change nothing: `tint` (a linear color multiplier on the base color), `alpha` (below 1, every part is drawn among the blended parts, so an opaque model can fade; 0 or less skips the instance), `emissive_strength`, `visible`, and `set_node_visible_named(name, shown)`, which hides a node's parts and their descendants and returns whether the node exists. From [translucency.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/translucency.rs):

```rust
        let (second, fourth, fifth) = (self.foxes[1], self.foxes[3], self.foxes[4]);
        self.instances[second].tint = tint;
        self.instances[fourth].alpha = self.fade;
        self.instances[fifth].emissive_strength = settings.get("emissive");
        self.lid_found = self.instances[self.chest].set_node_visible_named("lid", settings.on("lid"));
        let tails = settings.on("tails");
        self.tails_found = 0;
        for &index in &self.foxes {
            if self.instances[index].set_node_visible_named("tail", tails) {
                self.tails_found += 1;
            }
        }
```

For a skinned mesh, hide the node that carries the mesh, not a joint.

### Translucency

The blended parts are sorted by where each part is now - its center moved by the current morph weights and, for a skinned part, by its joints. It is a key per part and instance, not a per-triangle sort, so interpenetrating translucent parts can still sort wrongly. A part that is both blended and double-sided is drawn twice at its one place in that order - back faces, then front faces - so its far side blends under its near side, which is exact for convex shapes such as a glass ball or a bottle. `set_two_pass_double_sided(false)` draws it once. Two renderers can share one pass, as long as both finish their opaque halves before the sky and their blended halves after it, from [translucency.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/translucency.rs):

```rust
        // Two renderers in one pass: both queue, both draw their opaque parts, the sky, then both
        // draw their blended parts (the two glass barrels do not overlap on screen).
        left.begin(pass, context.camera, Some(&self.lighting))?;
        for instance in &self.instances {
            left.draw(instance)?;
        }
        right.begin(pass, context.camera, Some(&self.lighting))?;
        for instance in &self.right_instances {
            right.draw(instance)?;
        }
        left.end_opaque(pass)?;
        right.end_opaque(pass)?;
        context.skybox.draw(pass, context.camera, Some(&self.lighting))?;
        left.end_blended(pass)?;
        right.end_blended(pass)
```

Two renderers' blended parts are not sorted against each other; keep their translucent models apart on screen.

### Picking and labels

`camera.canvas_to_ray(x, y, css_width, css_height)` gives the ray through a canvas point (x and y as `CanvasInput` gives them), and `ray.nearest_box_hit(boxes)` returns the index and distance of the nearest of a list of `(min, max, world)` boxes it enters. It tests boxes, not triangles. A click - a release that was not canceled and landed within a few pixels of its press - picks, from [picking.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/picking.rs):

```rust
                if let Some((x0, y0)) = self.pressed_at.take() {
                    if !*cancelled && (x - x0).abs() < 4.0 && (y - y0).abs() < 4.0 {
                        let ray = camera.canvas_to_ray(*x as f32, *y as f32, css.0, css.1);
                        // Every instance but the ground (index 0), by its pose-covering box.
                        let hit = ray.nearest_box_hit(self.instances.iter().skip(1).map(|i| {
                            let (min, max) = self.pick_box(i);
                            (min, max, i.world)
                        }));
                        self.last_click = Some((*x as f32, *y as f32));
                        match hit {
                            Some((k, distance)) => {
                                self.picked = Some((k + 1, distance));
                                self.picks += 1;
                            }
                            None => {
                                self.picked = None;
                                self.misses += 1;
                            }
                        }
```

```rust
    /// The box an instance is picked by (model space): the one covering every pose of its clips,
    /// or its rest pose's.
    fn pick_box(&self, instance: &ModelInstance) -> (Vec3, Vec3) {
        let model = instance.model();
        if self.rest_boxes { (model.bounds_min(), model.bounds_max()) } else { model.culling_bounds() }
    }
```

The pose-covering box holds every pose of every clip, so it can be much larger than what is on screen; the rest box is tighter but misses limbs that move. A ray meets the ground plane with plain arithmetic, from [mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/mod.rs):

```rust
/// A point on the ground plane (y = 0) under the canvas point (x, y), if the ray reaches it.
pub fn ground_point(camera: &Camera, x: f32, y: f32, css: (f32, f32)) -> Option<Vec3> {
    let ray = camera.canvas_to_ray(x, y, css.0, css.1);
    if ray.direction.y.abs() < 1e-5 {
        return None;
    }
    let distance = -ray.origin.y / ray.direction.y;
    (distance > 0.0).then(|| ray.at(distance))
}
```

Labels over 3D objects read best as page HTML - crisp and accessible. Each frame the layer projects a point above each object with `camera.world_to_canvas(point, css_width, css_height)`, which gives CSS pixels from the canvas's top-left corner and an `in_view` flag, and publishes the labels in a signal. From [picking.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/picking.rs) and [mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/mod.rs):

```rust
    fn labels(&self, camera: &Camera, css: (f32, f32)) -> Vec<PageLabel> {
        if !self.labels_on {
            return Vec::new();
        }
        self.instances.iter().enumerate().skip(1).map(|(index, instance)| {
            let (min, max) = self.pick_box(instance);
            let top = instance.world.transform_point3(Vec3::new((min.x + max.x) * 0.5, max.y, (min.z + max.z) * 0.5));
            let at = camera.world_to_canvas(top, css.0, css.1);
            PageLabel { key: format!("{index}"), text: self.names[index].clone(), x: at.x, y: at.y, shown: at.in_view, highlighted: self.picked.is_some_and(|(p, _)| p == index) }
        }).collect()
    }
```

```rust
            div { id: "{slug}-label-layer", class: "pointer-events-none absolute inset-0 overflow-hidden",
                for label in shown.labels.iter() {
                    span {
                        key: "{label.key}",
                        id: "{slug}-label-{label.key}",
                        class: if !label.shown { "hidden" } else if label.highlighted { "absolute -translate-x-1/2 -translate-y-full whitespace-nowrap rounded bg-amber-300 px-1.5 py-0.5 text-xs font-semibold text-slate-950" } else { "absolute -translate-x-1/2 -translate-y-full whitespace-nowrap rounded bg-slate-950/75 px-1.5 py-0.5 text-xs text-slate-100 ring-1 ring-white/20" },
                        left: "{label.x:.1}px",
                        top: "{label.y:.1}px",
                        "{label.text}"
                    }
                }
            }
```

There is no occlusion test: a label of a thing behind a wall still shows. `view_distance` (negative behind the camera) sorts or scales labels.

### Frustum culling

Frustum culling is on by default: `draw(&instance)` leaves out an instance whose culling bounds, placed by its world matrix, lie entirely outside the camera's view, and nothing of it is uploaded or drawn. It was not visible anyway, so the picture is the same; only the counts change. `Model::culling_bounds()` is grown at load to hold every pose the model's clips reach. Not covered: a pose set by hand beyond the clips, a vertex an application shader moves - give such an instance `never_cull = true`. The page can make the renderer's test itself with `CullVolume`, from [culling.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/culling.rs):

```rust
        archer.never_cull = settings.on("never-cull");
        archer.animation().update_to(frame.time);
        if let Some(renderer) = self.renderer.as_mut() {
            renderer.set_frustum_culling(settings.on("culling"));
        }
        // The page's own test of each instance against the camera's view (the renderer's rule).
        let view = CullVolume::from_camera(frame.camera, aspect(frame.css));
        self.outside = self.instances.iter().map(|i| {
            let (min, max) = i.model().culling_bounds();
            !view.intersects_transformed_box(min, max, i.world)
        }).collect();
```

`frame_stats()` reports `culled_instances` beside `instances` and `draw_calls`. Turning culling off is the check: the picture must not change, only the counts.

### Level of detail

Large fields of detailed objects use several models of one object, chosen by the camera's distance - and nothing pops: inside a fade band both levels are drawn, each through a complementary pixel pattern, so one dissolves into the other. A `LodInstance` is one object: its levels go most detailed first, each a set of instances (`LodLevel::new`) or one (`LodLevel::single`) shown out to its distance. From [lod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/lod.rs):

```rust
                let levels = vec![
                    LodLevel::new(set, LEVEL_DISTANCES[0]),
                    LodLevel::single(canopy.create_instance_at(stretched(&canopy, Vec3::new(7.5, 6.5, 7.5), Vec3::ZERO)), LEVEL_DISTANCES[1]),
                    LodLevel::single(far.create_instance_at(stretched(&far, Vec3::new(7.0, 3.5, 7.0), Vec3::ZERO)), LEVEL_DISTANCES[2]),
                ];
                self.groves.push(LodInstance::new(place, levels).map_err(|e| e.to_string())?);
```

Between `begin` and `end_opaque`, choose first, animate only the levels shown, then draw:

```rust
        if self.shown {
            for (index, lod) in lods.iter_mut().enumerate() {
                if self.isolate && index != marked {
                    continue;
                }
                // Choose first, animate only what is shown, then draw (draw_lod chooses the same).
                if renderer.select_lod(lod)? != LodState::Culled {
                    for level in lod.shown_levels_mut() {
                        AnimationPlayer::update_all_to(&mut level.instances, context.time);
                    }
                }
                renderer.draw_lod(lod)?;
            }
        }
```

The stand-in shapes are stretched to a footprint and height with their base on the ground, from the same file:

```rust
/// The world matrix that stretches `model` to `size` (x, y, z) with its base on the ground at `at`.
fn stretched(model: &Model, size: Vec3, at: Vec3) -> Mat4 {
    let (min, max) = (model.bounds_min(), model.bounds_max());
    let extent = (max - min).max(Vec3::splat(1e-3));
    let scale = size / extent;
    let center = (min + max) * 0.5;
    Mat4::from_translation(at) * Mat4::from_scale(scale) * Mat4::from_translation(Vec3::new(-center.x, -min.y, -center.z))
}
```

`fade_band` (default 0.1, the last part of each level's range; 0 is a hard switch) and `hysteresis` (default 0.02, a slack against flicker at a boundary) are fields of the `LodInstance`. `renderer.set_lod_distance_scale(scale)` multiplies every level distance - a quality setting. A level instance's own world is its place within the object, and distances are measured to the object's place. The last level's distance is the cut-off (`f32::INFINITY` for none). One `LodInstance` follows one camera, and you supply the simpler models. The first fade of an object compiles its dithered shader variant, so a short stutter is possible then.

### Anti-aliasing

Multisampling is the target's setting: 1 sample per pixel (the default) or 4, changed between any two frames, with each count's buffers made once and kept. Any other count is refused with a message. On the HDR path, `hdr.set_sample_count(n)`; its `color()` is always the resolved single-sampled texture that bloom and the tone mapper read. On the direct path, a `CanvasFrameTarget` the layer keeps. From [mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/mod.rs):

```rust
            let samples = gpu.demo.sample_count(&settings);
            let direct = gpu.demo.direct_to_canvas(&settings);
            if direct {
                if self.canvas_target.is_none() {
                    match graphics.create_canvas_frame_target(CanvasFrameTargetOptions { sample_count: samples, depth_format: Some(self.kind.depth_format()) }) {
                        Ok(target) => self.canvas_target = Some(target),
                        Err(error) => failures.push(error.to_string()),
                    }
                }
                if let Some(target) = self.canvas_target.as_mut() {
                    if let Err(error) = target.set_sample_count(samples) {
                        failures.push(error.to_string());
                    }
                }
            } else {
                if let Err(error) = hdr.set_sample_count(samples) {
                    failures.push(error.to_string());
                }
```

```rust
                if let (true, Some(target)) = (direct, canvas_target) {
                    // THE DIRECT PATH: the scene straight into the canvas (loading what the layers
                    // below drew, clearing the target's own depth), 1 or 4 samples per pixel.
                    let mut graphics_frame = graphics.begin_canvas_frame_on(frame, target)?;
                    {
                        let options = RenderPassOptions { timestamps: gpu.timer.as_mut().and_then(|t| t.pass("scene")), ..RenderPassOptions::default() };
                        let mut pass = graphics_frame.begin_render_pass_with_options(None, None, Some(1.0), &options)?;
                        let mut context = DrawContext { camera, skybox: &mut gpu.skybox, time };
                        gpu.demo.draw(&mut pass, &mut context)?;
                    }
```

Every renderer of the crate keys its pipelines by the target's formats and sample count; a pipeline of your own must do the same - keep one per `pass.target().formats()`, built with `.with_sample_count(formats.sample_count)` - or `set_pipeline` panics with the mismatch when the setting is switched. With 4 samples on a canvas layer, the resolved picture is laid over the canvas with premultiplied blending when the graphics frame is dropped, so the layers below still show; a blend that reads what lies below (Multiply) sees the layer's own transparent start. On the HDR path, bloom comes after the target's last scene pass. Only geometric edges are smoothed; texture shimmer is the mipmaps' job.

### Glow and bloom

The `GlowLayer` draws soft, round, camera-facing light sprites in the scene - lamps, sparks, fireflies, a sun glint - as a look, not a light. All glows of a pair are one instanced draw; depth is tested, never written, and the blend is additive. A `Glow` has a position, a size (its width in scene units), a linear color and an intensity, and `with_pulse(GlowPulse { rate, depth, phase })` makes it pulse on the GPU from the time given to `begin`, so pausing the clock freezes it. From [glow.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/glow.rs):

```rust
        let pulse = |phase: f32| GlowPulse { rate: settings.get("pulse-rate"), depth: settings.get("pulse-depth"), phase };
        let mut glows = Vec::new();
        for i in 0..8 {
            glows.push(Glow::new(Vec3::new(i as f32 * 1.4 - 4.9, 0.35, -3.0), 0.5 * size, Vec3::new(0.3, 0.6, 1.0), intensity).with_pulse(pulse(i as f32 / 8.0)));
        }
        glows.push(Glow::new(Vec3::new(0.0, 0.9, 0.0), 2.2 * size, Vec3::new(1.0, 0.6, 0.25), intensity * 0.8).with_pulse(GlowPulse { rate: 0.7, depth: 0.35, phase: 0.0 }));
        // A glow on each wing tip of the Avian, from the nodes' current world matrices.
        let bird = &self.instances[self.avian];
        self.wing_tips = 0;
        for name in ["wing-tip-left", "wing-tip-right"] {
            if let Some(matrix) = bird.get_node_world_matrix_named(name) {
                glows.push(Glow::new(matrix.transform_point3(Vec3::ZERO), 0.45 * size, Vec3::new(1.0, 0.95, 0.6), intensity * 1.2));
                self.wing_tips += 1;
            }
        }
```

```rust
    fn draw(&mut self, pass: &mut RenderPass<'_>, context: &mut DrawContext<'_>) -> Result<(), GraphicsException> {
        if let Some(renderer) = self.renderer.as_mut() {
            draw_models(renderer, &self.instances, pass, context, &self.lighting)?;
        }
        if let Some(glows) = self.glows.as_mut() {
            glows.begin(pass, context.camera, context.time)?;
            glows.add_all(&self.frame_glows);
            glows.end(pass)?;
        }
        Ok(())
    }

    fn after_scene(&mut self, frame: &mut GraphicsFrame<'_>, scene: &GpuTexture, _settings: &Settings) -> Result<(), GraphicsException> {
        match self.bloom.as_mut() {
            Some(bloom) if self.bloom_on => bloom.apply(frame, scene),
            _ => Ok(()),
        }
    }
```

Glows go in the scene pass after `end_opaque` and the skybox. `glows.add_oriented(&glow, GlowFacing::Fixed { right, up })` lays a glow fixed in the scene - on the ground, upright on a wall - instead of facing the camera, and `set_near_fade` fades glows as the camera comes close, so a glow the camera is inside does not wash over the view.

Bloom gives bright things a soft, wide halo, on the HDR path only. `graphics.create_bloom_renderer()` makes one; after the target's last scene pass, outside any pass and before the tone mapper, `bloom.apply(&mut gf, hdr.color())` adds the halo into the scene texture itself. `BloomSettings { threshold, soft_knee, intensity, radius }` tune it; the default threshold is above a white surface under the default key light, so ordinary lit surfaces do not glow. Emissive models and glows brighter than the threshold bloom. Use `Rgba16Float` for the scene texture. Bloom makes bright things look bright; it lights no surface, and a scene that never calls it pays nothing.

### Particles

A `ParticleSystem` is simulated by a compute pass and drawn in one instanced draw, depth-tested against the scene. Its `emitter` (shape `Point`, `Sphere`, `Box` or `Cone`, rate, spread, speeds, lifetimes, position or `place(matrix)`) and `settings` (acceleration, drag, sizes, linear colors and opacities at birth and death, intensity, fade) are read at every update. From [particles.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/particles.rs):

```rust
        let mut sparks = graphics.create_particle_system(&ParticleSystemOptions { capacity: 4096, seed: 7, ..ParticleSystemOptions::default() }).map_err(|e| e.to_string())?;
        sparks.emitter.shape = EmitterShape::Cone { radius: 0.05, angle: 0.35 };
        sparks.emitter.speed_min = 2.0;
        sparks.emitter.speed_max = 4.0;
        sparks.settings = ParticleSettings { acceleration: Vec3::new(0.0, -9.81, 0.0), drag: 0.4, intensity: 4.0, size_at_birth: 0.08, size_at_death: 0.03, ..ParticleSettings::default() };
        let mut mist = graphics.create_particle_system(&ParticleSystemOptions { capacity: 2048, seed: 3, blend: GlowBlend::Transparent, ..ParticleSystemOptions::default() }).map_err(|e| e.to_string())?;
        mist.emitter.shape = EmitterShape::Box { half_extents: Vec3::new(4.0, 0.15, 4.0) };
        mist.emitter.position = Vec3::new(0.0, 0.3, 0.0);
        mist.emitter.rate = 60.0;
        mist.emitter.spread = 1.2;
        mist.emitter.speed_min = 0.05;
        mist.emitter.speed_max = 0.2;
        mist.emitter.lifetime_min = 4.0;
        mist.emitter.lifetime_max = 6.0;
        mist.settings = ParticleSettings { size_at_birth: 0.6, size_at_death: 2.2, color_at_birth: Vec3::new(0.55, 0.6, 0.7), color_at_death: Vec3::new(0.45, 0.5, 0.6), opacity_at_birth: 0.3, opacity_at_death: 0.0, fade_out: 0.5, ..ParticleSettings::default() };
```

Each frame, outside any pass and before the pass that draws, `system.update(&mut gf, frame.info.delta)` records its compute step; in the scene pass, after the models, `system.draw(&mut pass, &camera)` draws it. `draw_lit` draws particles in the scene's light, and `set_stretch` draws each one longer along its motion.

A burst goes where the emitter is: move the emitter in one step and burst in the next, because spawns are spread along the emitter's path since its last step. From the same file, after a click on the ground:

```rust
        // A burst goes where the emitter IS: move it first, burst at the next step (spawns are
        // spread along the emitter's path since its last step, so moving and bursting in one step
        // would draw a line of sparks from the old place to the new one).
        if let (Some(at), Some(bursts)) = (self.pending.take(), self.bursts.as_mut()) {
            bursts.system.emitter.position = at;
            self.burst_next = true;
        }
```

```rust
        if let Some(bursts) = self.bursts.as_mut() {
            bursts.system.update(frame, delta)?;
            if self.burst_next && delta > 0.0 {
                bursts.system.burst(BURST);
                self.burst_next = false;
            }
        }
```

The clock rules: a delta of 0 (paused, the first frame, the frame after a seek) simulates and spawns nothing; a delta above `max_step` (default 0.1 s) is simulated as `max_step`, so a tab brought back does not spawn a minute of particles - raise it if you drive a system with a sped-up clock. A seek does not rewind the particles. They are not sorted (transparent ones overlap in buffer order), have no collisions, and each frame draws the whole capacity, so choose it to fit about the rate times the longest life. `add_emitter` gives one system several emitters that share its settings, compute step and draw. The live count is not read back: `alive_at_most()`, `spawned_count()` and `simulated_time()` are worked out on the CPU.

### Water

Water comes in three parts, used together or alone: a simulated `WaveField` (rings that spread, bounce and fade - rain, a pointer, a wake), `OpenWaterWaves` (a swell that is an exact function of time), and a `WaterSurface` drawn by a `WaterRenderer` with refraction, depth tint, caustics, reflections and highlights. The surface reads the scene behind it, which only an offscreen target allows: draw the scene into an HDR `HeadlessRenderTarget` with `Depth32Float` depth, then in this order - the field's `update` before the scene; pass A with the solid scene, `end_opaque` and the sky; `capture_scene` outside any pass; pass B, which loads color and depth, with the water and then `end_blended`; bloom; tone mapping. A pool, from [water_pond.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/water_pond.rs):

```rust
        // THE WATER: a field over the whole pool, its picture on the surface.
        let options = WaveFieldOptions { columns: FIELD_GRID.0, rows: FIELD_GRID.1, size: POOL_SIZE, wave_speed: 1.9, damping: 0.66, edge: WaveEdge::Reflect, steps_per_second: STEPS_PER_SECOND, max_steps_per_frame: 8, label: Some("pond".to_string()) };
        let field = graphics.create_wave_field(&options).map_err(e)?;
        self.surface = WaterSurface { center: Vec3::ZERO, size: POOL_SIZE, grid: 192, field: Some(WaterField::of(&field)), ..WaterSurface::default() };
        self.field = Some(field);
        self.water = Some(graphics.create_water_renderer().map_err(e)?);
```

```rust
    fn before_scene(&mut self, frame: &mut GraphicsFrame<'_>, delta: f64, settings: &Settings) -> Result<(), GraphicsException> {
        let Some(field) = self.field.as_mut() else { return Ok(()) };
        let presses = settings.get("calm");
        if presses != self.calm_presses {
            self.calm_presses = presses;
            field.reset(frame)?;
            self.calms += 1;
        }
        field.update(frame, delta)
    }
```

```rust
    fn water_pass(&mut self, frame: &mut GraphicsFrame<'_>, hdr: &HeadlessRenderTarget, options: &RenderPassOptions, context: &mut DrawContext<'_>) -> Result<(), GraphicsException> {
        let (Some(water), Some(models)) = (self.water.as_mut(), self.models.as_mut()) else { return Ok(()) };
        let sun = models.sun_shadow_map();
        water.capture_scene(frame, hdr)?;
        // PASS B: loads colour and depth; the water, then the blended parts of the same pair.
        let mut pass = frame.begin_render_pass_with_options(Some(&hdr.view()), None, None, options)?;
        water.draw(&mut pass, &WaterFrame { camera: context.camera, lighting: Some(&self.lighting), time: context.time, sun_shadow: sun.as_ref() }, &self.surface)?;
        models.end_blended(&mut pass)
    }
```

Handing the model renderer's `sun_shadow_map()` to the water makes the sun's shadow and glints respect it. The field steps at a fixed rate in clock seconds - pause stops it, speed scales it - and cannot be rewound: a seek shows the water as it is now. One `update` per frame.

`WaterLook` sets how the water looks - absorption, turbidity, scattering color, refraction, reflectivity, roughness, sun glint, caustics, screen-space reflections, a soft shore and an optional sheen. The field takes `set_rain(Some(WaveRain { .. }))`, `set_damping`, `set_wave_speed` (a speed the step rate cannot hold is refused with a message naming the limits) and `set_mask(Some(&WaveMask))` - per cell 0 water, 1 solid wall, between them shallows. The mask only stops the waves: draw something solid there too.

To stir the water with the pointer while drags elsewhere still orbit, decide at the press: if the press's ray lands on the still water (`surface.field_point(&ray)`), this press and its moves and release go to `field.stir(..)`, and the layer keeps them from the orbit controller. From the same file:

```rust
    fn input(&mut self, input: &CanvasInput, camera: &Camera, css: (f32, f32)) -> bool {
        if self.settings.get("drag") >= 0.5 {
            return false;
        }
        let (Some(field), surface) = (self.field.as_mut(), &self.surface) else { return false };
        let to_field = |x: f64, y: f64| surface.field_point(&camera.canvas_to_ray(x as f32, y as f32, css.0, css.1));
        let used = match input {
            CanvasInput::PointerDown { x, y, button: PointerButton::Primary, .. } => {
                self.stirring = to_field(*x, *y).is_some();
                self.stirring
            }
            CanvasInput::PointerMove { .. } => self.stirring,
            CanvasInput::PointerUp { .. } => std::mem::take(&mut self.stirring),
            _ => false,
        };
        if used {
            field.stir(input, &STIR, &to_field);
        }
        used
    }
```

A lake or sea uses open-water waves: `OpenWaterWaves::from_wind(direction, wind_speed, waves, seed)` makes a seeded wind sea, given to a `WaterSurface` as `open_waves`; the same arguments give the same sea, so rebuild it only when its settings change. Pausing freezes it, and a seek shows the right waves at once. Something floating on it asks the surface for `height_at(x, z, t)` and `normal_at(x, z, t)` every frame. From [water_lake.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/water_lake.rs):

```rust
        // The sea: rebuilt when its settings change (the same arguments give the same sea).
        let key = (settings.get("wind"), settings.get("direction"), settings.get("waves"), settings.get("seed"));
        if key != self.sea_key {
            self.sea_key = key;
            let sea = OpenWaterWaves::from_wind(key.1.to_radians(), key.0, key.2 as u32, key.3 as u32);
            self.lake.open_waves = Some(sea.clone());
            self.wake.open_waves = Some(sea);
        }
```

```rust
        // The barrel: at the surface's height, tilted to its normal, every frame.
        let (bx, bz) = BARREL_AT;
        self.barrel_y = self.lake.height_at(bx, bz, t);
        let normal = self.lake.normal_at(bx, bz, t);
        self.barrel_tilt = normal.angle_between(Vec3::Y).to_degrees();
        // The barrel's water line at the surface: its origin sits `barrel_sink` below it (in the
        // barrel's own frame, so it tilts about the water line).
        self.instances[self.barrel].world = Mat4::from_scale_rotation_translation(Vec3::splat(BARREL_SCALE), Quat::from_rotation_arc(Vec3::Y, normal), Vec3::new(bx, self.barrel_y, bz)) * Mat4::from_translation(Vec3::new(0.0, -self.barrel_sink / BARREL_SCALE, 0.0));
```

A wake behind a swimmer on top of the swell is a second, small `WaterSurface` with a wave field of its own, drawn after the lake in pass B over the same capture, its grid on the lake's grid lines and `WaterField { displace: false, .. }`, a few millimeters higher, so the seam does not show. A `WaterSurface` can also be shaped by a mask (a round pool) and flow (a river). The limits the AGENT-README lists: not on the plain canvas path; translucent things under the water are hidden (make them opaque or alpha-tested); no planar reflection; a surface, not a fluid - no splashes, spray or breaking waves; level water only, with the camera above it.

### Frame timings and the renderer's statistics

`ModelRenderer::frame_stats()` returns `ModelRenderStats` over every pair of the current frame - draw calls and instances for the opaque and blended halves, culled instances, shadow passes and draw calls, culled and fading levels of detail, local lights and shadowed spotlights. Read it after the frame's last pair. The `FrameTimer` adds CPU time per frame and GPU time per named pass, smoothed, with counts of your own; a device without `timestamp-query` still gets a timer, whose passes go untimed. Make it once, then each frame mark the passes and end the frame, from [mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/demos/mod.rs):

```rust
        let timer = match self.graphics.create_frame_timer(FrameTimerOptions { label: Some(format!("{} timer", self.kind.slug())), ..FrameTimerOptions::default() }) {
            Ok(timer) => Some(timer),
            Err(error) => {
                self.report(format!("The frame timer could not be made: {error}"));
                None
            }
        };
```

```rust
                if let Some(timer) = gpu.timer.as_mut() {
                    let stats = gpu.demo.stats();
                    timer.set_count("draw calls", stats.draw_calls as u64);
                    timer.set_count("instances", stats.instances as u64);
                    timer.set_count("culled", stats.culled_instances as u64);
                    timer.set_count("shadow passes", stats.shadow_passes as u64);
                    timer.end_frame(&mut graphics_frame);
                }
```

`timer.begin_frame()` starts the frame, and `timer.pass("scene")` goes into a pass's `RenderPassOptions::timestamps` (the anti-aliasing code above marks its scene pass that way). `timer.timings()` returns `FrameTimings`, whose `Display` is a one-line summary. GPU values arrive a few frames late (`gpu_frame` says which frame they are from), and the renderer's shadow passes and bloom's own passes are not in the GPU total. Publish the read-out twice a second rather than every frame, which changes too fast to read. Nothing drawn depends on the timer: it is a measurement.

### A 3D scene inside a 2D animation

A layer of the graphics crate can draw a 3D scene into a texture that the [Animation](Animation.md) crate reads in the same frame - a painted forest whose brushstrokes take their colors from a 3D scene turning with the camera. The layer sits below the animation layer on the canvas, wraps the canvas host's device, draws the scene on the HDR path into an `Rgba16Float` target and tone maps it into an `Rgba8UnormSrgb` target, and never draws on the canvas. GraphicsDemo's animation frontend does this in [live_pickup.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/animation/src/demo/live_pickup.rs); the [ScenesAndModels blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ScenesAndModels.md) walks through it.

## Delivering models and assets from the backend

The crate fetches nothing, and a browser cannot wait for a fetch inside a call - so the backend serves every model file, blob, panorama and font the page draws, and the frontend fetches the bytes through the generated client before it builds the scene. In GraphicsDemo these files are resources of the backend that reach the frontends through API calls; none ships inside a frontend application.

### An assets library of embedded resources

GraphicsDemo keeps its assets in a .NET class library of their own, `GraphicsDemo.Assets`, embedded in its assembly with a `LogicalName` that is the path below the project, so a resource name is predictable. From [GraphicsDemo.Assets.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Assets/GraphicsDemo.Assets.csproj):

```xml
    <EmbeddedResource Include="Models\**\*" LogicalName="Models/%(RecursiveDir)%(Filename)%(Extension)" />
```

One library class per asset kind reads them, and the backend registers each as a singleton, from [Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Api/Program.cs):

```csharp
        var builder = WebApplication.CreateBuilder(args);
        builder.Services.AddControllers();
        // The models (GraphicsDemo.Assets): one library for the backend, which serves the model
        // files unchanged (the browser's glTF loader reads them) and writes the blobs of the two
        // models built in code on first use; each is read or written once and kept.
        builder.Services.AddSingleton<ModelLibrary>();
        // The environment panoramas (Radiance .hdr files, served unchanged).
        builder.Services.AddSingleton<EnvironmentLibrary>();
        // The fonts of the "animation" application (TrueType files, served unchanged).
        builder.Services.AddSingleton<FontLibrary>();
```

Each library reads a file once, on first use, safely from several requests: the value is wrapped in `Lazy<T>` with `LazyThreadSafetyMode.ExecutionAndPublication` - in a field for one known file, or in a `ConcurrentDictionary` filled by `GetOrAdd` for files by name - and the bytes are hashed once for a strong ETag. `GetOrAdd` with a value factory alone can run the factory more than once under contention; the `Lazy<T>` is what makes the read happen exactly once.

### Serve model files unchanged

Two `[WireFile]` GET actions cover the two depths a model's files live at - the model file in its pack's folder, and a shared texture one folder deeper - so a `.glb` and the files it names are served byte for byte through the generated client. Each path part must be a plain name; the parts are joined with `/` and looked up among the embedded resources, so no file system path is ever built from request input, and only the kinds a model is made of are served. From [ModelsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Api/Controllers/ModelsController.cs):

```csharp
    [HttpGet("files/{pack}/{file}")]
    [WireFile]
    public IActionResult ModelFile(string pack, string file) => Send(pack, null, file);

    [HttpGet("files/{pack}/{folder}/{file}")]
    [WireFile]
    public IActionResult ModelFolderFile(string pack, string folder, string file) => Send(pack, folder, file);

    /// <summary>
    /// Answers with a model file. Each part of the path must be a plain name (no separator, no "." or ".."): the parts
    /// are joined with '/' and looked up among the embedded files, so nothing outside the models can be named. The file
    /// result compares the request's If-None-Match with the file's ETag itself and answers 304 with no body when they
    /// match; the platform compresses the answer for the kinds it compresses (glTF and binary data, not PNG or JPEG).
    /// </summary>
    private IActionResult Send(string pack, string folder, string file)
    {
        Assets.ModelFile found = IsPlainName(pack) && (folder == null || IsPlainName(folder)) && IsPlainName(file)
            ? library.GetFile(folder == null ? pack + "/" + file : pack + "/" + folder + "/" + file)
            : null;
        if (found == null) return new ApiProblemResult(ApiProblems.NotFound("There is no model file '" + string.Join("/", new[] { pack, folder, file }.Where(part => part != null)) + "'. The Viewer scene's description (api/models/scene) names the model files."));
        Response.Headers.CacheControl = BlobCacheControl;
        return File(found.Bytes, found.ContentType, null, new EntityTagHeaderValue(found.ETag));
    }

    private static bool IsPlainName(string part)
        => !string.IsNullOrEmpty(part) && part != "." && part != ".." && part.IndexOfAny(new[] { '/', '\\', ':' }) < 0;
```

The library's allow list gives each answer its content type and refuses everything else, a pack's license file included, from [ModelLibrary.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Assets/ModelLibrary.cs):

```csharp
    /// <summary>The content types of the files a model is made of; a file of any other kind (a licence file) is not served.</summary>
    private static readonly Dictionary<string, string> ContentTypes = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase)
    {
        [".glb"] = "model/gltf-binary",
        [".gltf"] = "model/gltf+json",
        [".bin"] = "application/octet-stream",
        [".png"] = "image/png",
        [".jpg"] = "image/jpeg",
        [".jpeg"] = "image/jpeg",
    };
```

The generated client gets `models::model_file_bytes(pack, file)` and `models::model_folder_file_bytes(pack, folder, file)`. Nothing is converted on the backend: the graphics crate's loader reads the files in the browser. A `[WireFile]` action keeps the models resources of the backend with no copy step, lets the frontend fetch them through the generated client like every other resource, and lets the platform compress the answers by content type (`.glb`, `.gltf` and `.bin` compress well; PNG and JPEG are compressed already). Every answer carries a strong ETag, so a reload revalidates and gets a 304 with no body while the file is unchanged. The `.hdr` panorama and the fonts are served the same way, through actions of their own.

### Let the backend describe the scene

The layout of a 3D scene - which models, where they stand, how they move, the camera and the light - is data you can change on the backend without rebuilding the frontend. A JSON action maps it onto contract classes marked `[WireRequired]`, and each `SceneModel` says whether the frontend fetches a file or a blob, from [SceneModel.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Api/Contracts/SceneModel.cs):

```csharp
[WireRequired]
public sealed class SceneModel
{
    /// <summary>The model's name, such as "tree" or "ground".</summary>
    public string Name { get; set; }

    /// <summary>The model's index in the scene's list of models (what <see cref="ScenePlacement.ModelIndex" /> and <see cref="SceneActor.ModelIndex" /> name).</summary>
    public int Index { get; set; }

    /// <summary>The model file's path below the models folder, such as "survival-kit/tree.glb"; empty for a model built in code (served as a blob).</summary>
    public string File { get; set; }

    /// <summary>The folder of the model file below the models folder (its pack, such as "survival-kit"): the base address of the textures and buffers the file names; empty for a model built in code.</summary>
    public string Pack { get; set; }
}
```

`[WireRequired]` makes every property required in the generated Rust (plain `String`, no `Option`), and an empty string, not null, marks "no file". The generated client gets `models::scene()`, returning the generated struct. [The backend contract chapter](../04-the-backend-contract-and-the-generated-client.md) explains the attributes and the generated code.

### Build a model in code and serve it as model data

A model with no asset file - a ground plane, a shape from a formula, geometry computed from your own data - is built in .NET with the Graphics package's model data types (`ModelDataSet`, `ModelData`, `ModelVertex`, `ModelMeshData`, `ModelPrimitiveData`, `ModelMaterialData`, `ModelNodeData`, skins and animations) and written by `ModelDataWriter` into one binary blob the crate reads. This ground is adapted from GraphicsDemo's `GroundModel.cs`, as the [ModelAndAssetDelivery blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ModelAndAssetDelivery.md) gives it:

```csharp
    /// <summary>Builds the ground.</summary>
    /// <returns>The model data (no textures).</returns>
    public static ModelData Create()
    {
        Vector3[] corners =
        {
            new Vector3(-HalfSize, 0, HalfSize),
            new Vector3(HalfSize, 0, HalfSize),
            new Vector3(HalfSize, 0, -HalfSize),
            new Vector3(-HalfSize, 0, -HalfSize),
        };
        ModelVertex[] vertices = new ModelVertex[corners.Length];
        for (int index = 0; index < corners.Length; index++)
        {
            // No texture coordinates and no tangents (the material has no texture); white vertex colour.
            vertices[index] = new ModelVertex { Position = corners[index], Normal = Vector3.UnitY, Color = Vector4.One };
        }

        ModelPrimitiveData primitive = new ModelPrimitiveData
        {
            Material = 0,
            FirstIndex = 0,
            IndexCount = 6,
            BaseVertex = 0,
            VertexCount = vertices.Length,
            BoundsMin = new Vector3(-HalfSize, 0, -HalfSize),
            BoundsMax = new Vector3(HalfSize, 0, HalfSize),
        };
        ModelData model = new ModelData
        {
            Name = Name,
            Vertices = vertices,
            Indices = new uint[] { 0, 1, 2, 0, 2, 3 },
            IndexFormat = ModelIndexFormat.Uint16,
        };
        model.Meshes.Add(new ModelMeshData { Name = Name, Primitives = { primitive } });
        // glTF colour factors are linear: sRGB (110, 168, 84) ...
        model.Materials.Add(new ModelMaterialData { Index = 0, Name = "grass", BaseColorFactor = new Vector4(Linear(110), Linear(168), Linear(84), 1f), MetallicFactor = 0f, RoughnessFactor = 0.95f });
        model.Nodes.Add(new ModelNodeData { Name = Name, Mesh = 0, InScene = true });
        model.RootNodes.Add(0);
        return model;
    }
```

The library writes the blob once and a `[WireFile]` action serves it with `ModelDataFormat.ContentType`, from [ModelLibrary.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Assets/ModelLibrary.cs) and [ModelsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Api/Controllers/ModelsController.cs):

```csharp
    private static ModelBlob Write(ModelDataSet set)
    {
        byte[] bytes = ModelDataWriter.Write(set);
        List<ModelBlobEntry> entries = new List<ModelBlobEntry>(set.Models.Count);
        for (int index = 0; index < set.Models.Count; index++)
        {
            ModelData model = set.Models[index];
            long triangles = 0;
            foreach (ModelMeshData mesh in model.Meshes)
            {
                foreach (ModelPrimitiveData primitive in mesh.Primitives) triangles += primitive.IndexCount / 3;
            }

            entries.Add(new ModelBlobEntry(model.Name, index, model.Vertices.Length, (int)triangles, model.Warnings.ToArray()));
        }

        return new ModelBlob(bytes, entries, set.Textures.Count);
    }
```

```csharp
    [HttpGet("{name}.cbmd")]
    [WireFile]
    public IActionResult ModelData(string name)
    {
        ModelBlob blob = library.GetModelBlob(name);
        if (blob == null) return new ApiProblemResult(ApiProblems.NotFound("There is no model built in code named '" + name + "'. The models built in code are " + string.Join(" and ", ModelLibrary.BuiltModelNames) + "; every other model is a file below api/models/files/."));
        Response.Headers.CacheControl = BlobCacheControl;
        return File(blob.Bytes, ModelDataFormat.ContentType, null, new EntityTagHeaderValue(blob.ETag));
    }
```

What to notice:

- glTF color factors are linear: the ground converts its sRGB green with the standard sRGB-to-linear curve before putting it in `BaseColorFactor`.
- `ModelDataWriter.Write` checks every reference, range and size first and says which record is wrong; its output is deterministic, so a test can check that the blob is the same every time.
- The format holds everything a loaded model holds - nodes, meshes, full metallic-roughness materials, textures as decoded RGBA8 (stored once however many models of the blob use them), skins, morph targets and animation clips. A morph-target model with a weights clip is built the same way, its channel targeting `AnimationPath.Weights` ([MorphShapeModel.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/backend/GraphicsDemo.Assets/BuiltModels/MorphShapeModel.cs)).
- A blob with decoded textures is large but compresses very well; with the backend's `CompressResponses = FileAnswers` the platform compresses it.
- A glTF file needs none of this: the writer is for models you make or convert in .NET. Write and read with the same release of the package; the reader refuses another major format version.

### Fetch in the frontend, once

The frontend fetches a glTF model in two steps: fetch the model file and parse it, ask which files it names with the pack folder as the base address, and fetch each address once; then build the models into one `GltfModelSet` with a lookup that answers from what was fetched. Using the pack folder as the base address makes a pack's shared texture one address for every model of the pack, fetched once and uploaded once. From [model_files.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/model_files.rs):

```rust
/// Fetches an address below the backend's models folder through the generated client: its
/// `<pack>/<file>` and `<pack>/<folder>/<file>` actions. The bytes are kept for the life of the
/// page under the address (a second scene asks for nothing).
async fn fetch_address(address: &str) -> Result<Rc<Vec<u8>>, String> {
    let parts: Vec<&str> = address.split('/').collect();
    let key = format!("model-file:{address}");
    let message = |e: codebrix_webplatform::api::ApiError| format!("The model file '{address}' could not be read from the backend: {}", e.message());
    match parts.as_slice() {
        [pack, file] => page_cache::bytes(&key, async { models::model_file_bytes(pack, file).await.map_err(message) }).await,
        [pack, folder, file] => page_cache::bytes(&key, async { models::model_folder_file_bytes(pack, folder, file).await.map_err(message) }).await,
        _ => Err(format!("The model file '{address}' is not one the backend serves: a model's files are <pack>/<file> or <pack>/<folder>/<file>.")),
    }
}

/// Fetches and parses the model files, then fetches every file they name (each address once).
pub async fn fetch(requests: &[ModelFileRequest]) -> Result<ModelFiles, String> {
    let started = now_ms();
    let mut models = Vec::with_capacity(requests.len());
    let mut files: HashMap<String, Rc<Vec<u8>>> = HashMap::new();
    let mut bytes = 0usize;
    let mut file_count = 0usize;
    for request in requests {
        let model = fetch_address(&request.file).await?;
        bytes += model.len();
        file_count += 1;
        let document = GltfDocument::parse(&model).map_err(|e| format!("The model file '{}' could not be read: {e}", request.file))?;
        for external in document.external_files(Some(&request.pack), true) {
            if files.contains_key(&external.address) {
                continue;
            }
            let file = fetch_address(&external.address).await?;
            bytes += file.len();
            file_count += 1;
            files.insert(external.address, file);
        }
        models.push(ModelFileEntry { name: request.name.clone(), pack: request.pack.clone(), document });
    }
    Ok(ModelFiles { models: Rc::new(models), files: Rc::new(files), bytes, file_count, fetch_ms: ((now_ms() - started) * 10.0).round() / 10.0 })
}

/// Builds the models `which` names (indices into `files.models`) into `set`, in that order, each
/// with its pack folder as the base address, the file function answering from what [`fetch`]
/// brought, with `options`. Returns each model's index in the set.
pub fn add_models(set: &mut GltfModelSet, files: &ModelFiles, which: &[usize], options: &GltfLoadOptions) -> Result<Vec<usize>, String> {
    let lookup = |address: &str| files.files.get(address).map(|bytes| bytes.as_slice());
    let mut added = Vec::with_capacity(which.len());
    for &index in which {
        let Some(entry) = files.models.get(index) else {
            return Err(format!("There is no model {index} among the {} fetched.", files.models.len()));
        };
        let at = set.add(&entry.document, &entry.name, Some(&entry.pack), &lookup, options).map_err(|e| format!("The model '{}' could not be built: {e}", entry.name))?;
        added.push(at);
    }
    Ok(added)
}
```

A scene asks the backend's description which model is a file and which is a blob, fetches both kinds, and loads a blob with `graphics.load_model(&bytes, &ModelLoadOptions::default())`. From [viewer_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer_scene.rs):

```rust
/// The scene's models: the model files through the glTF loader's fetch step, the models built in
/// code (no file: the ground) as blobs. Shared with the "On the page" scene.
pub async fn load_scene_models(scene: &ViewerSceneData) -> Result<ViewerModels, String> {
    let requests: Vec<ModelFileRequest> = scene.models.iter().filter(|m| !m.file.is_empty()).map(|m| ModelFileRequest { name: m.name.clone(), file: m.file.clone(), pack: m.pack.clone() }).collect();
    let files: ModelFiles = model_files::fetch(&requests).await?;
    let mut blobs = Vec::new();
    for model in scene.models.iter().filter(|m| m.file.is_empty()) {
        let name = model.name.clone();
        let bytes = page_cache::bytes(&format!("model:{name}"), async { models::model_data_bytes(&name).await.map_err(|e| format!("The model '{name}' could not be read from the backend: {}", e.message())) }).await?;
        blobs.push((model.index as usize, bytes));
    }
    Ok(ViewerModels { files, blobs: Rc::new(blobs) })
}
```

The platform's client reads a file answer with the fetch cache mode "no-cache", so the browser keeps it and revalidates it with the backend on each request - every request is still a round trip. Keep the bytes for the life of the page instead. GraphicsDemo's page cache is a thread-local map from a key to `Rc<Vec<u8>>`: a scene selected again takes its bytes from there and asks the backend for nothing, and a failed request is not kept, so the next visit asks again. From [page_cache.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/page_cache.rs):

```rust
thread_local! {
    /// The bytes fetched so far, by the name of what they are ("model-file:survival-kit/tree.glb",
    /// "model:ground", ...).
    static BYTES: RefCell<HashMap<String, Rc<Vec<u8>>>> = RefCell::new(HashMap::new());
    /// The Viewer's scene description, once fetched.
    static VIEWER_SCENE: RefCell<Option<ViewerSceneData>> = const { RefCell::new(None) };
}

/// The bytes kept under `key`, or those `fetch` brings (kept under `key` when it succeeds).
pub async fn bytes<F>(key: &str, fetch: F) -> Result<Rc<Vec<u8>>, String>
where
    F: Future<Output = Result<Vec<u8>, String>>,
{
    if let Some(kept) = BYTES.with(|bytes| bytes.borrow().get(key).cloned()) {
        return Ok(kept);
    }
    let fetched = Rc::new(fetch.await?);
    BYTES.with(|bytes| bytes.borrow_mut().insert(key.to_string(), fetched.clone()));
    Ok(fetched)
}
```

WebAssembly in the page is single-threaded, so `thread_local!` with `RefCell` is the whole synchronization story. The GPU objects a scene builds from those bytes still die with its canvas, so each scene makes its own models from the page-wide bytes.

The canvas mounts only with everything it needs: `use_resource(load)` runs the loader, and the component shows a loading line, a failure message that says what failed and what to do, or the canvas. From [viewer_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/viewer_scene.rs):

```rust
/// The loading line, the failure message, or the canvas.
#[component]
pub fn ViewerScene(context: GpuContext) -> Element {
    let loaded = use_resource(load);
    let state = loaded.read();
    match &*state {
        None => rsx! { p { id: "viewer-loading", role: "status", class: "rounded-lg bg-slate-900 p-4 text-sm text-slate-300 ring-1 ring-white/10", "Loading the viewer's models from the backend..." } },
        Some(Err(message)) => rsx! {
            div { id: "viewer-failed", role: "alert", class: "rounded-lg border border-red-400/40 bg-red-400/10 p-5 text-red-100",
                p { class: "text-lg font-semibold text-red-200", "The viewer's models could not be loaded" }
                p { class: "mt-2 text-sm", "{message}" }
                p { class: "mt-2 text-sm", "Check that the backend is running, then switch to another scene and back to try again." }
            }
        },
        Some(Ok(loaded)) => rsx! { ViewerCanvas { context: context.clone(), scene: loaded.scene.clone(), models: loaded.models.clone() } },
    }
}
```

A panorama fetched only when the visitor asks for it goes through the same cache ("Image-based light, the sky and environments" above).

### The structure of a whole 3D application

This page teaches the crate's pieces. How a whole real-time 3D application is put together - an engine module with one job per file, a drawing core with no browser code wrapped in a thin layer, scenes the backend describes, one lazy loader shared by every scene page, loading stages, the order of a frame, cameras and clocks, teardown, and keeping a large scene fast - is the subject of [Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) and of the [Building3DApplications blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Building3DApplications.md) in the CodeBrix.WebPlatform repository. A 3D centerpiece inside an ordinary content page is in the [GpuInContentPages blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-GpuInContentPages.md). Keeping the graphics crate out of the first download is in [Splitting for size and speed](../13-splitting-for-size-and-speed.md).

## Pitfalls

- **Drawing 3D into a canvas frame without a depth of the layer's own.** The host has none: keep a `CanvasFrameTarget` and begin with `begin_canvas_frame_on`, or make a depth texture in `resize` and pass it to `begin_canvas_frame`; begin the pass with `clear_depth` `Some(1.0)`.
- **Beginning a layer's render pass with `Some(clear color)`.** That wipes the layers below; pass `None`.
- **Drawing the skybox after all the models.** It covers every blended part that has only sky behind it: `end_opaque`, then the skybox, then `end_blended`.
- **Handing `load_model` or `load_models` a `.glb` or `.gltf` file.** They read model data only; read a glTF file with `GltfDocument::parse` and a `GltfModelSet`.
- **One `GltfModelSet` per model of a scene.** Textures are shared only within one set: keep one set for the scene, and pass the same base address to `external_files` and `add`.
- **Changing a model's materials or textures after making an instance of it**, or cloning or drawing it. `material_mut` and `set_material_texture` need the model's only handle; change them right after loading.
- **Expecting a factory to fail when WebGPU refuses its object.** It returns the object, and the error is queued: read `take_errors()`, or await `validate`, `build_checked` or `try_create_shader`.
- **Calling `SpriteBatch::end` or `MeshRenderer::end` with another pass than `begin`'s, or drawing outside `begin`/`end`.** `end` returns an error that says so.
- **A pipeline of your own kept for one target format only, on a target whose multisampling a control switches.** `set_pipeline` panics with the mismatch; keep one pipeline per `pass.target().formats()`, built with `.with_sample_count(formats.sample_count)`.
- **Blooming before the target's last scene pass, at 4 samples.** The next pass's resolve overwrites the halo: bloom after the last scene pass, then tone map.
- **Drawing the water surface on the plain canvas path.** It reads the scene behind it, which only an offscreen target allows: draw the scene into a `HeadlessRenderTarget` with `Depth32Float` depth.
- **Expecting `update_to` to pose a page opened at `?t=12` at second 12 on its first call.** Its first call only records the time: use `update_to_since_zero`.
- **Expecting the skybox's cube to stay sharp for a detailed panorama at the default size.** Raise `EnvironmentOptions::cube_size` (memory grows with its square).
- **Driving an animated texture, a particle system or an animation player from a clock of its own.** Pass the frame's time or delta, so that pausing the host's clock holds them.
- **Writing model data with one release of the Graphics package and reading it with a crate of another major format version.** The reader refuses it; use the same release on both sides.
- **Reading the joint palette or node matrices in row-vector order.** The instance's matrices are glam's: parent times local, node times inverse bind.
- **Asking for occlusion queries.** They are refused with a message: the browser backend of the carried `wgpu` drops a pass's occlusion query set, and the whole frame would fail.
- **Requiring `timestamp-query`.** Ask for it as an optional feature, check `has_feature`, and leave GPU timing out where it is missing; the `FrameTimer` does this for you.
- **Copying into a buffer while it is being mapped.** WebGPU refuses the copy and the frame: check `map_state() == BufferMapState::Unmapped` before a frame copies into a read-back buffer.
- **Asking for the same file again every time a scene is opened.** Every request is a round trip, even when the browser revalidates; keep the bytes, or what was made from them, for the life of the page.
- **Forgetting the Graphics package's notices.** Serve `GraphicsCrates.ReadNotices()` with the platform's and the WebGpu package's, after every build.
- **Referencing the Graphics package from a backend library without `ExcludeAssets="build;buildTransitive"`.** Its build targets then copy the crate archives into every project that references it.

## Related

- [Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - choosing among the add-ins, and the structure of a whole real-time 3D application
- [WebGpu](WebGpu.md) - the canvas host this crate draws on: the device, layers, the clock, input, shaders, text and sprites
- [Animation](Animation.md) - real-time 2D animation, which can sit over a 3D scene on the same canvas or read a 3D scene's picture
- [Splitting for size and speed](../13-splitting-for-size-and-speed.md) - keeping the graphics crate out of the first download of pages that do not draw
- [CodeBrix.WebPlatform.WebGpu](../../libraries/CodeBrix.WebPlatform.WebGpu.md) - the library page for the repository and its three packages

## The sample

[GraphicsDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/tree/main/samples/GraphicsDemo) in the CodeBrix.WebPlatform.WebGpu repository has a scene for every area of the graphics crate. Its graphics application opens on "Viewer": a scene of glTF models with animated actors under an orbit camera, physically based shading, image-based light from a procedural sky or an HDR panorama fetched on demand, an HDR target with a choice of tone-mapping curve and exposure, and the opaque - skybox - blended drawing order. Beside it are lit shapes, a skinned model with a clip list, a morph-target shape the backend builds in code, and models drawn on a transparent canvas over the page; then a row of feature demos - lights, shadows, culling, translucency, glow and bloom, particles, picking and labels, anti-aliasing, level of detail, a water pond and a water lake - with a frame-timings panel. Its backend serves every model file unchanged from `[WireFile]` actions and builds two models in code as model data. From `samples/GraphicsDemo`, `dotnet run --project build/GraphicsDemo.BuildFrontend -- run` starts it; [the reference applications](../17-reference-applications.md) say how to run each sample.

## Documentation and source

| Document | Where |
| --- | --- |
| Complete API guide for all three packages (ships inside each package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/AGENT-README.txt) |
| Overview | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/README.md) |
| Where the blueprints start: every recipe by title | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-Index.md) |
| Meshes, depth, cameras, glTF models, sizing, levels of detail, culling, clips, picking, labels, frame timings | [BLUEPRINTS-ScenesAndModels.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ScenesAndModels.md) |
| Environments, the HDR path, lights, shadows, tint and glow, bloom, translucency, anti-aliasing, particles, water | [BLUEPRINTS-LightingAndEffects.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-LightingAndEffects.md) |
| The assets library, `[WireFile]` actions, models built in code, fetching once in the frontend | [BLUEPRINTS-ModelAndAssetDelivery.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ModelAndAssetDelivery.md) |
| Tests of the asset library, model files and blobs, and pixel checks run from the page | [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-ApplicationAndBuild.md) |
| The structure of a whole 3D application | [BLUEPRINTS-Building3DApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Building3DApplications.md) in CodeBrix.WebPlatform |
| What no sample demonstrates yet (cascaded sun shadows, shaped and flowing water, node extras, textures swapped while running, and more) | [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/BLUEPRINTS-NotYetCovered.md) |
| A frontend the tests compile that uses the glTF loader, culling, lights and shadows, multisampling, level of detail, the effects and water | [frontend-main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/tests/CodeBrix.WebPlatform.WebGpu.Graphics.Tests/Materialize/frontend-main.rs) |
| Package | [`CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever) |

The packages are Apache-2.0, and the third-party crates they carry keep their own permissive licenses, listed with their license texts in the notices each package hands the build program. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [Animation](Animation.md) - the next add-in: real-time 2D animation on the same canvas and clock
- [Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - the structure of a whole real-time 3D application
- [CodeBrix.WebPlatform.WebGpu on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu) - source, tests, blueprints and the GraphicsDemo sample
