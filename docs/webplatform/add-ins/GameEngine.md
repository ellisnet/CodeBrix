<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › GameEngine</sub>

# GameEngine

**A 2D and 2.5D game engine, with built-in game controller support, for the Rust-to-WebAssembly frontend of a CodeBrix.WebPlatform application.** It gives a page a fixed-step game loop, pause and the start action browsers require, input from the keyboard, mouse, touch, on-screen controls and up to four game controllers, drawing through WebGPU, scenes and tiles in seven coordinate systems, sprites, collisions, cameras, particles, lighting, display effects, sound effects and a music director over music streamed from the backend. This page is the full working guide: how to add it, how to put a game on a page beside ordinary page content, how to organize a game so most of it is tested natively, and every capability with real code from the repository's sample games.

| | |
| --- | --- |
| **Package** | [`CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever), referenced by the build program only |
| **Adds** | The Rust crate `codebrix-gameengine` as a crate bundle (`Engine`, `EngineConfiguration`, the `Game` callbacks, and the browser module's `GameHost` and `GameCanvas`); the .NET class `GameEngineCrates` with the one registration call and the crates' notices |
| **Requires** | .NET 10 or later; the CodeBrix.WebPlatform build prerequisites - the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for; a browser with WebGPU to play. The package brings [`CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever), [`CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever) and [`CodeBrix.WebPlatform.Audio.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Audio.ApacheLicenseForever) with it |
| **Companion** | [CardsAndDice](CardsAndDice.md) - cards, decks, piles, dice and an animated tabletop on this engine |

Like every part of CodeBrix.WebPlatform, the game runs as Rust compiled to WebAssembly in the browser with no JavaScript to write - the crate reaches the browser through its Rust bindings only - and the backend is C# on ASP.NET Core. No Node.js is involved anywhere.

Two rules shape everything below. **The engine never fetches and stores nothing**: every picture, font, sound and map is bytes the game hands over, downloaded with the platform's generated client, and settings, scores and saved games are the game's own. **The crate has two parts**: every module except `browser` is browser-free plain Rust that builds and is tested on the development machine with `cargo test` - the loop, input, draw lists, scenes, sprites, collisions, particles, lighting, effects, timers, the sound facade and the music director - and only the `browser` module, compiled for WebAssembly, puts the engine in a page.

```mermaid
flowchart LR
  Build[Build program] -->|GameEngineCrates.Register| Frontend
  Backend[Backend file source] -->|generated client: bytes, ranges| Page
  subgraph Frontend[Frontend]
    Page[Page: GameHost + GameCanvas] --> Engine
    Engine --> Game[Your Game type]
    Game --> Rules[Rules crate]
  end
```

## Add it to your application

A game touches all three parts of a CodeBrix.WebPlatform application: the build program registers the engine's crates, the frontend names the crate and hosts the game, and the backend serves the game's files.

### The build program

Add the package to the application's build program - the program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend. Never add it to the backend or the frontend: its build targets copy the folder `gameengine-crates/` (the crate archive and its notices) beside the program that references it.

```bash
dotnet add package CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever
```

The build program's project file, from the AGENT-README's minimum viable project template, names the FrontendBuilder and the engine (plus the platform's host-tools package for the build machine, as [03 - Project architecture and the build program](../03-project-architecture-and-the-build-program.md) explains):

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever" />
    <PackageReference Include="CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever" />
  </ItemGroup>

</Project>
```

The package pins the WebGpu, Graphics, Audio and Core packages it depends on at exactly the versions it was built against. Use it with the platform packages of that same Core version - the FrontendBuilder in particular - or NuGet reports a version conflict at restore.

Then make one call, `GameEngineCrates.Register()`, before anything is materialized. This complete build program is the AGENT-README's:

```csharp
using System;
using System.Threading.Tasks;
using CodeBrix.WebPlatform.FrontendBuilder;
using CodeBrix.WebPlatform.GameEngine;

public static class Program
{
    public static async Task<int> Main()
    {
        GameEngineCrates.Register();   // before anything is materialized
        var frontend = new PlatformFrontend(new PlatformFrontendOptions
        {
            FrontendDirectory = "frontend",
            BackendAssemblyPath = "backend/MyGame.Api/bin/Release/net10.0/MyGame.Api.dll",
            Output = Console.Out,
        });
        await frontend.MaterializeAsync();
        await frontend.BuildAsync(FrontendConfiguration.Release, "backend/MyGame.Api");
        // ... and the notices, as NOTICES FOR A BUILT SITE shows
        return 0;
    }
}
```

Notice where the call sits. `Register()` registers the Graphics bundle (which registers the WebGpu bundle first), the Audio bundle, then the engine's own, so the frontend gets every crate under the engine with one call. Nothing registers itself: a package that is only referenced adds no crate, and a frontend whose `Cargo.toml` names `codebrix-gameengine` without the registration fails with "no matching package". Calling it twice changes nothing. After materializing, `MaterializeResult.CrateBundles` has one outcome per bundle; for `"gameengine"`, `AddedCrates` is `codebrix-gameengine` and `SharedCrates` the crates the platform already carries.

The sample GameEngineDemo makes the same call at the top of `Main` and materializes in `CrateMode.PlatformCratesOnly`, so every crate comes from the vendored folder and the frontend builds offline. From [`samples/GameEngineDemo/build/GameEngineDemo.BuildFrontend/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/build/GameEngineDemo.BuildFrontend/Program.cs):

```csharp
        // The crate bundles: registered BEFORE anything is materialized, or the frontend's dependency on
        // codebrix-gameengine is "no matching package". The engine's Register() registers the WebGpu, Graphics and
        // Audio bundles first.
        GameEngineCrates.Register();

        var root = FindSampleRoot();
        var frontend = new PlatformFrontend(CreateOptions(root, Console.Out));
        var configuration = args.Contains("--debug") ? FrontendConfiguration.Debug : FrontendConfiguration.Release;
```

The crates are compiled into the site's WebAssembly file, so their third-party notices belong with the site. The AGENT-README writes one notices file beside the built site from every bundle compiled in:

```csharp
    frontend.WriteBuiltFile("backend/MyGame.Api", "THIRD-PARTY-NOTICES.txt",
        string.Join("\n\n\n",
            File.ReadAllText("THIRD-PARTY-NOTICES.txt"),   // the application's own
            PlatformCrates.ReadNotices(),
            WebGpuCrates.ReadNotices(),
            GraphicsCrates.ReadNotices(),
            AudioCrates.ReadNotices(),
            GameEngineCrates.ReadNotices()),
        FrontendConfiguration.Release);
```

The engine ships no font and no art. The fonts and pictures a game ships are the game's own to credit: carry each font file with its license file beside it and name it in the application's notices.

### The frontend's Cargo.toml

The frontend names the crate at the version the package's archive carries (the `codebrix-gameengine` folder in `gameengine-crates.zip` names it, and `MaterializeResult.CrateBundles` lists it). From the AGENT-README's template:

```toml
[dependencies]
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "<the platform's>", default-features = false, features = ["minimal", "web", "mounted"] }
codebrix-gameengine = "<the version in the package's archive>"
```

Do not name the WebGpu, Graphics or Audio crates. The engine re-exports them as `codebrix_gameengine::browser::{codebrix_webgpu, codebrix_webgpu_graphics, codebrix_audio}`, so the frontend keeps the one copy the bundles provide. GameEngineDemo reaches the audio engine and the log sink that way; from [`samples/GameEngineDemo/frontend/src/demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/demo.rs):

```rust
use codebrix_gameengine::browser::codebrix_audio::browser::{AudioEngine, EngineOptions};
use codebrix_gameengine::browser::{ConsoleLogSink, GameHost, GameHostOptions, HostAudio};
use codebrix_gameengine::logging::{LogLevel, LogSink};
use codebrix_gameengine::draw::ImageRegion;
use codebrix_gameengine::music::MusicTransitionQuantize;
use codebrix_gameengine::tilesheet::atlas::TextureAtlas;
use codebrix_gameengine::{EngineConfiguration, Game};
```

A game crate of the application's own, named by path from the frontend, may name `codebrix-gameengine` too, at the same version; the build program's bundle provides it to both. The browser bindings (`web-sys` and friends) are named only for the browser calls the application makes itself, at the versions the platform's crate set carries - the engine's own browser use needs nothing in your `Cargo.toml`.

### The backend: serving the game's files

The engine has nothing for the backend. The backend serves the game's files, usually through one **file source** - a type of the application's own that implements the platform's file-source interface over its files, declared with one assembly-level line beside the request marker. From BrixInvaders' [`backend/BrixInvaders.Api/WireDeclarations.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/backend/BrixInvaders.Api/WireDeclarations.cs):

```csharp
using BrixInvaders.Assets;
using CodeBrix.WebPlatform.Core.Mapping;

//What this backend declares about itself for the generated frontend code. The platform's backend
//library reads both lines back from here at start-up, and BackendMapper reads them when the
//frontend is built.

//The value every state-changing request must carry in X-Requested-With (the Backend package's
//check is on; this backend has no such request of its own, but the generated client sends it).
[assembly: WireRequestMarker("BrixInvaders")]

//THE GAME'S FILES: every file of the game's asset manifest, served to anyone below the address
//api/file-sources/brix-invaders (the game asks for its pictures, fonts and sounds before anyone
//could sign in, and nothing in them is private). The generated Rust module is brix_invaders.
[assembly: WireFileSource(typeof(BrixInvadersFileSource), FileSourceAccess.AllowAnonymous)]
```

The Backend package serves the source below `/api/file-sources/<name>` - whole files, ranges, conditional requests and an ETag per file - and the frontend's generated `src/generated/file_sources.rs` gets one module per source with `url`, `list`, `bytes`, `stream`, `range` and `stream_from` by file name: exactly what the asset loader and the music stream helper need. [File sources for game assets](#file-sources-for-game-assets) below shows the source class itself.

A game needs no script of its own, so its site can send the strict Content-Security-Policy. WebGPU, Web Audio and the Gamepad API need nothing more than `'wasm-unsafe-eval'`, because the frontend reaches them from its own WebAssembly. From GameEngineDemo's [`backend/GameEngineDemo.Api/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/backend/GameEngineDemo.Api/Program.cs):

```csharp
    /// <summary>
    /// The Content-Security-Policy every answer carries. Scripts, styles and connections come from this site only;
    /// <c>'wasm-unsafe-eval'</c> is what lets a browser compile WebAssembly. WebGPU, Web Audio and the Gamepad API
    /// need nothing more: the frontend reaches them from its own WebAssembly, with no script of its own.
    /// </summary>
    public const string ContentSecurityPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; "
        + "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'";
```

Notice `style-src 'self'`: it forbids inline style attributes, so the pages around the game style everything with Tailwind classes.

The recipes for this setup - the solution layout, the build program's commands, file sources on disk or embedded, large asset folders, fonts kept byte for byte, a small release build and the built site's notices - are in [BLUEPRINTS-ApplicationAndBuild-BackendAssetsAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-BackendAssetsAndBuild.md).

## Using it

### The smallest game on a page

A game is a type that implements the engine's `Game` trait; every callback has an empty default, so you implement only the ones you need. The page makes one `GameHost` - the engine, the game and the page services of one canvas - and shows it in a `GameCanvas`. From the repository's [README](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine):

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

Notice two things. `use_hook` makes the host once and keeps it for the life of the component - the engine's layer holds the host weakly, so a host you drop stops drawing and stops its sounds. And `canvas_class` gives the canvas a CSS size: the drawing surface follows the canvas's displayed size, and the engine letterboxes the playfield into it.

### A complete small game

The AGENT-README carries a complete small game, "Coin Run": run and jump along a floor, collect coins, pause with Escape or Start, music and a sound, and a save of its own. It shows the shape every game on the engine takes - a browser-free game type, a page that loads its files and shows it, and a host test that drives it with no browser - and the sections after this one explain each part. The game:

```rust
use codebrix_gameengine::collision::{ColliderOwner, ContactKind, TileCollisionType};
use codebrix_gameengine::draw::{DrawList, RectangleOptions, TextOptions};
use codebrix_gameengine::engine::{PageRequest, StartAction};
use codebrix_gameengine::ids::{FontKey, LayerId, SpriteId, TextureId};
use codebrix_gameengine::input::actions::{InputActionMap, InputBinding, InputBindingProfile};
use codebrix_gameengine::input::gamepad::{GamepadButton, GamepadStick, StickDirection};
use codebrix_gameengine::input::keyboard::KeyCode;
use codebrix_gameengine::json::{self, JsonValue};
use codebrix_gameengine::math::{Color, Size, Vector2};
use codebrix_gameengine::music::{DuckHandle, MusicTrack, MusicTransitionQuantize};
use codebrix_gameengine::presentation::{RenderResolution, RenderScalingFilter};
use codebrix_gameengine::scene::CoordinateSystemType;
use codebrix_gameengine::view::FollowTarget;
use codebrix_gameengine::{Engine, EngineConfiguration, EngineError, FixedUpdateStep, FrameTime, Game};

pub fn configuration() -> EngineConfiguration {
    let mut config = EngineConfiguration::default();     // 60 Hz fixed step, waits for the start action
    config.render_resolution = RenderResolution::Fixed { width: 320, height: 180 };
    config.scaling_filter = RenderScalingFilter::NearestNeighbor;
    config.start_gate.hit_region = Some("continue".to_string());   // our button (keys count too)
    config
}

fn controls() -> InputBindingProfile {
    InputBindingProfile::new("Classic")
        .bind("Left", [InputBinding::key(KeyCode::ArrowLeft), InputBinding::key(KeyCode::KeyA), InputBinding::dpad(StickDirection::LEFT)])
        .bind("Right", [InputBinding::key(KeyCode::ArrowRight), InputBinding::key(KeyCode::KeyD), InputBinding::dpad(StickDirection::RIGHT)])
        .bind("Jump", [InputBinding::key(KeyCode::Space), InputBinding::gamepad_button(GamepadButton::A), InputBinding::tap()])
        .bind("Pause", [InputBinding::key(KeyCode::Escape), InputBinding::gamepad_button(GamepadButton::Start)])
        .bind("Fullscreen", [InputBinding::key(KeyCode::KeyF)])
}

pub struct CoinRun {
    map: InputActionMap,
    hud: DrawList,
    font: FontKey,
    layer: Option<LayerId>,
    player: Option<SpriteId>,
    score: u32,
    message: Option<String>,
    pause_duck: Option<DuckHandle>,
}

impl CoinRun {
    pub fn new() -> CoinRun {
        CoinRun { map: InputActionMap::new(controls()), hud: DrawList::new(), font: FontKey::new("ui"),
                  layer: None, player: None, score: 0, message: None, pause_duck: None }
    }

    /// The world, over a sheet of 16 px tiles: (0, 0) ground, (1, 0) coin, (2, 0) hero.
    pub fn build(&mut self, engine: &mut Engine, texture: TextureId) -> Result<(), EngineError> {
        let m = &mut engine.managers;
        let size = m.textures.size(texture).ok_or_else(|| EngineError::not_found("the tile texture"))?;
        let sheet = m.tilesheets.add("tiles", texture, size);
        let s = m.tilesheets.get_mut(sheet).ok_or_else(|| EngineError::not_found("the sheet"))?;
        s.default_region_mut().tile_size = Size::new(16, 16);
        let (ground, coin, hero) = (s.frame(0, 0), s.frame(1, 0), s.frame(2, 0));

        let scene = m.scenes.create_scene();           // the first scene is the active one
        let layer = m.scenes.scene_mut(scene).ok_or_else(|| EngineError::not_found("the scene"))?
            .add_layer(60, 12, 16.0, 16.0, 0, 1.0, CoordinateSystemType::Orthogonal);
        let l = m.scenes.layer_mut(layer).ok_or_else(|| EngineError::not_found("the layer"))?;
        for c in 0..60 {
            let t = l.tile_mut(c, 11).ok_or_else(|| EngineError::not_found("a tile"))?;
            t.frame = Some(ground);
            t.collision_type = TileCollisionType::Blocking;   // solid
        }
        for c in (8..60).step_by(6) {
            let t = l.tile_mut(c, 10).ok_or_else(|| EngineError::not_found("a tile"))?;
            t.frame = Some(coin);
            t.collision_type = TileCollisionType::Trigger;    // reported, never pushes
        }

        let player = m.sprites.create_sprite(layer, hero, Some("player"), None)?;   // "Actor" profile
        let p = m.sprites.get_mut(player).ok_or_else(|| EngineError::not_found("the player"))?;
        p.set_position(Vector2::new(2.0, 8.0))?;                 // grid cells
        p.set_collision_type(TileCollisionType::Blocking);       // a sprite collides once it has a type
        p.movement.set_acceleration(Vector2::new(0.0, 40.0));    // gravity, cells per second squared

        let view = m.views.first_view().ok_or_else(|| EngineError::not_found("the view"))?;
        m.views.view_mut(view).ok_or_else(|| EngineError::not_found("the view"))?
            .camera_mut().follow_centered(FollowTarget::Sprite(player), None, false);
        m.audio.register_sound("coin", "coin");                  // the name the page loaded
        self.layer = Some(layer);
        self.player = Some(player);
        Ok(())
    }

    /// The game's OWN save: plain data read through the public API.
    pub fn save(&self, engine: &Engine) -> Option<String> {
        let p = engine.managers.sprites.get(self.player?)?;
        let layer = engine.managers.scenes.layer(self.layer?)?;
        let coins: Vec<JsonValue> = layer.tiles()
            .filter(|(_, t)| t.collision_type == TileCollisionType::Trigger)
            .map(|(cell, _)| JsonValue::Array(vec![(cell.x as f64).into(), (cell.y as f64).into()]))
            .collect();
        Some(JsonValue::Object(vec![
            ("score".to_string(), (self.score as f64).into()),
            ("x".to_string(), (p.position().x as f64).into()),
            ("y".to_string(), (p.position().y as f64).into()),
            ("coins".to_string(), JsonValue::Array(coins)),
            ("music".to_string(), engine.managers.music.position().unwrap_or(0.0).into()),
        ]).to_json_string())
    }

    /// Puts a save back into a world made by `build`, through the setters.
    pub fn restore(&mut self, engine: &mut Engine, text: &str) -> Result<(), EngineError> {
        let save = json::parse(text)?;
        let number = |k: &str| save.get(k).and_then(JsonValue::as_f64).unwrap_or(0.0);
        self.score = number("score") as u32;
        let player = self.player.ok_or_else(|| EngineError::not_found("the player"))?;
        let p = engine.managers.sprites.get_mut(player).ok_or_else(|| EngineError::not_found("the player"))?;
        p.set_position(Vector2::new(number("x") as f32, number("y") as f32))?;
        engine.managers.collisions.forget_motion(ColliderOwner::Sprite(player));   // placed, not moved
        let keep: Vec<(i32, i32)> = save.get("coins").and_then(JsonValue::as_array).unwrap_or(&[]).iter()
            .filter_map(|c| Some((c.as_array()?.first()?.as_i64()? as i32, c.as_array()?.get(1)?.as_i64()? as i32)))
            .collect();
        let layer = engine.managers.scenes.layer_mut(self.layer.ok_or_else(|| EngineError::not_found("the layer"))?)
            .ok_or_else(|| EngineError::not_found("the layer"))?;
        for (cell, tile) in layer.tiles_mut() {
            if tile.collision_type == TileCollisionType::Trigger && !keep.contains(&(cell.x, cell.y)) {
                tile.frame = None;
                tile.collision_type = TileCollisionType::None;
            }
        }
        engine.managers.music.seek(number("music"));
        Ok(())
    }
}

impl Game for CoinRun {
    fn on_started(&mut self, engine: &mut Engine, _action: StartAction) {
        // The sound engine was started by this very click, tap or key.
        let _ = engine.managers.music.play(MusicTrack::stream("theme", "theme").with_looping(true), 1.0,
                                           MusicTransitionQuantize::Immediate);
    }

    fn on_fixed_update(&mut self, engine: &mut Engine, step: FixedUpdateStep) {
        self.map.update(&mut engine.input, step.delta_seconds);   // FIRST in every step
        if self.map.was_pressed("Pause") {
            engine.pause();
            self.pause_duck = Some(engine.managers.music.push_duck(0.3, 0.2, 0.3));
            return;
        }
        if self.map.was_pressed("Fullscreen") {
            engine.request_fullscreen(true);                     // in the step of the key press
        }
        let Some(player) = self.player else { return };
        let run = self.map.get_axis("Left", "Right", Some(GamepadStick::Left), false);
        let jump = self.map.was_pressed("Jump");
        if let Some(p) = engine.managers.sprites.get_mut(player) {
            let v = p.movement.velocity();
            p.movement.set_velocity(Vector2::new(run * 6.0, if jump { -12.0 } else { v.y }));
        }
        // What this step's collisions found: a queue, drained every step.
        for contact in engine.managers.collisions.take_contacts() {
            if let (ContactKind::Trigger, ColliderOwner::Tile(tile)) = (contact.kind, contact.second) {
                if let Some(t) = engine.managers.scenes.layer_mut(tile.layer).and_then(|l| l.tile_mut(tile.column, tile.row)) {
                    t.frame = None;
                    t.collision_type = TileCollisionType::None;
                    self.score += 1;
                    engine.managers.audio.try_play_sfx("coin", 0.8, 0.0, 0);
                    let _ = engine.rumble(0, 0.3, 0.6, 0.15);   // best effort
                }
            }
        }
    }

    fn on_paused_frame(&mut self, engine: &mut Engine, frame: &FrameTime) {
        // The pause menu runs on engine input; the music director keeps running (the duck is heard).
        self.map.update(&mut engine.input, frame.delta);
        if self.map.was_pressed("Pause") {
            if let Some(duck) = self.pause_duck.take() {
                engine.managers.music.release_duck(duck);
            }
            engine.resume();
        }
    }

    fn on_page_request_refused(&mut self, _engine: &mut Engine, request: PageRequest) {
        if request == PageRequest::Fullscreen {
            self.message = Some("Press F or click for full screen".to_string());
        }
    }

    fn on_render(&mut self, engine: &mut Engine, _frame: &FrameTime) {
        let hud = &mut self.hud;
        hud.clear();
        if engine.is_waiting_for_start() {
            hud.text("Coin Run", 160.0, 60.0, &self.font, 20.0, Color::WHITE, TextOptions::default());
            hud.rectangle(160.0, 110.0, 100.0, 28.0, Color::rgb(40, 80, 200),
                          RectangleOptions { corner_radius: 6.0, ..RectangleOptions::default() });
            hud.text("Continue", 160.0, 110.0, &self.font, 12.0, Color::WHITE, TextOptions::default());
            hud.hit_region(160.0, 110.0, 100.0, 28.0, "continue");   // the start gate's button
        } else {
            hud.text(&format!("COINS {}", self.score), 40.0, 10.0, &self.font, 10.0, Color::WHITE, TextOptions::default());
            if engine.is_paused() {
                hud.text("PAUSED", 160.0, 90.0, &self.font, 16.0, Color::YELLOW, TextOptions::default());
            }
            if let Some(m) = &self.message {
                hud.text(m, 160.0, 170.0, &self.font, 8.0, Color::WHITE, TextOptions::default());
            }
        }
        let snapshot = hud.publish();
        engine.submit(10, snapshot);                              // the world is drawn at z 0
    }
}
```

The page loads the font first, then the tile picture, the sound and the music stream, and only then shows the canvas. In it, `files` stands for the generated client of the backend's file source:

```rust
use codebrix_gameengine::audio::stream::{StreamByteRange, StreamFile};
use codebrix_gameengine::browser::{GameCanvas, GameHost, GameHostOptions, StreamSource};
use dioxus::prelude::*;

async fn load(host: &GameHost) -> Result<(), String> {
    host.fonts().add_font("ui", files::bytes("ui.ttf").await?).map_err(|e| e.to_string())?;   // fonts FIRST
    let texture = host.load_image("tiles", &files::bytes("tiles.png").await?, None).map_err(|e| e.to_string())?;
    let audio = host.audio().ok_or("no sound")?;
    audio.engine().load_sound("coin", &files::bytes("coin.ogg").await?, Default::default()).await
        .map_err(|e| e.to_string())?;
    let size = theme_size;   // the music file's size, from the file source's list
    audio.register_stream("theme", StreamSource::new(
        StreamFile::Seekable { size },
        move |range| async move { /* files::range("theme.ogg", ..) -> RangeReply; FromTo is inclusive */ },
        |offset| async move { /* files::stream_from("theme.ogg", offset) -> StreamDownload */ }));
    host.with_game(|g: &mut CoinRun, e| g.build(e, texture)).ok_or("the host is busy")?.map_err(|e| e.to_string())
}

#[component]
pub fn Play() -> Element {
    let host = use_hook(|| GameHost::with_game_factory(configuration(), GameHostOptions::default(), |_engine| CoinRun::new()));
    let loading = host.clone();
    let state = use_resource(move || { let host = loading.clone(); async move { load(&host).await } });
    let ready = matches!(*state.read(), Some(Ok(())));
    rsx! {
        if ready {
            GameCanvas { host: host.clone(), class: "game-box", canvas_class: "game-canvas", label: "Coin Run" }
        } else {
            p { "Loading..." }
        }
    }
}
```

And a host test drives the same game the way the browser does - a canvas size, a frame at a time, a click on the Continue button, a key held:

```rust
let mut engine = Engine::new(configuration());
engine.set_canvas_size(640.0, 360.0, 1.0);                     // the browser, on every resize
let texture = engine.managers.textures.register_rgba("tiles", 48, 16, vec![255; 48 * 16 * 4]).unwrap();
let mut game = CoinRun::new();
game.build(&mut engine, texture).unwrap();
engine.run_frame(&mut game, FrameTime::new(1, 0.0, 0.0));      // waiting for the start action
let outcome = engine.handle_input(InputEvent::pointer_down(1, PointerKind::Mouse, 320.0, 220.0));
assert!(outcome.started.is_some());                            // the click on "continue"
let _ = engine.take_platform_requests();                       // StartAudio, StartGamepads
for n in 2..400 {
    if n == 10 {
        engine.handle_input(InputEvent::key_down(KeyCode::ArrowRight));   // held from here on
    }
    engine.run_frame(&mut game, FrameTime::new(n, n as f64 / 60.0, 1.0 / 60.0));
}
// then read engine.frame_output() (the draw lists), the game's score, its save ...
```

Notice what the game never does: it never fetches, never touches a canvas, and never stores anything. The page hands it bytes, the engine hands it input and a `&mut Engine` in each callback, and its save is a string the page decides where to keep. That separation is what lets the host test exist.

### Hosting a game in a page

`GameCanvas` takes these properties: `host`, `class` (the element around the canvas, which is the element taken fullscreen), `canvas_class` (the canvas's CSS size), `label` (its accessible name), `under` and `over` (layers of the game's own drawn under or over the engine's), `clock` and `unavailable_class` (the style of the "WebGPU is not available" message). The canvas sits inside a WebGPU boundary that shows that message, and nothing else, where the browser has no WebGPU - there is no fallback renderer.

`GameHost` has three constructors:

| Constructor | When to use it |
| --- | --- |
| `GameHost::new(config, game)` | A game that needs nothing from the engine while it is made |
| `GameHost::with_options(config, game, GameHostOptions { .. })` | The same, with options: a shared audio engine, the console log off |
| `GameHost::with_game_factory(config, options, \|engine: &mut Engine\| game)` | A game that registers sounds, makes particle surfaces or lays out on-screen controls as it is made - the factory runs over the host's engine, with the gamepad source and the sound output already in place |

`GameHostOptions` (all with defaults) chooses the audio - `HostAudio::Create(..)` makes the page's one audio engine, `HostAudio::Use(audio_engine)` shares one the application made (several pages, one audio engine), `HostAudio::Off` - and sets `console_log` (the engine's log on the browser console), `glyph_atlas` and `tick_audio` (the host's canvas layer ticks the audio engine once per animation frame; turn it off only when the application drives that audio engine itself).

BrixInvaders puts the whole game in a full-window page, with the WebGPU boundary's message styled by the page. From [`samples/BrixInvaders/frontend/src/game_page.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/src/game_page.rs):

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

Once loading is done, the area shows the canvas with its label, and a hint line over it that lets every click through:

```rust
    let current = stage();
    match current {
        LoadStage::Ready => rsx! {
            GameCanvas { host, class: GAME_BOX, canvas_class: GAME_CANVAS, label: "BrixInvaders: click Continue to begin" }
            p { class: "pointer-events-none absolute bottom-1 right-2 select-none text-xs text-slate-500", "F11: full screen" }
        },
```

Notice that the engine configuration comes from the game crate (`BrixInvadersGame::engine_configuration()`), not the page - the playfield size, the letterbox and the start gate belong to the game - and that the seed comes from the page's clock, so the game crate stays deterministic in tests.

An application with several game pages gives each page its own host, made once and over a shared audio engine, and stops that page's music and effects when the page is left. From GameEngineDemo's [`frontend/src/demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/demo.rs):

```rust
/// A page's game host, made once, over the shared audio engine; when the page is left its music and sounds stop.
pub fn use_page_host<G: Game + 'static>(config: impl FnOnce() -> EngineConfiguration, game: impl FnOnce() -> G) -> GameHost {
    let demo = use_demo();
    let host = use_hook(|| GameHost::with_options(config(), game(), demo.host_options()));
    let leaving = host.clone();
    use_drop(move || {
        leaving.with_engine(|e| {
            e.managers.music.stop(0.2, MusicTransitionQuantize::Immediate);
            e.managers.audio.stop_all_sfx();
        });
    });
    host
}
```

The host is taken at the canvas's first render. To show a different host in the same place - a restored save, a new level in a fresh engine - give the canvas a new key: GameEngineDemo's Save page renders it inside `for n in [generation()] { div { key: "{n}", .. } }` and bumps `generation` whenever the host is replaced. The same host may be shown again by a new `GameCanvas` (a route away and back with the host kept at application level): its textures, render targets and glyph atlas belong to the host and survive.

An application that has a WebGPU canvas of its own can put the engine in it instead: add `host.engine_layer()` among the canvas's layers and call `host.mount(canvas_id, Some(element_around_it))` once the canvas is in the page. Without `mount` there are no page services - no pause when the page is hidden, no key release when the focus leaves, and fullscreen, pointer lock and the cursor do nothing (warned once).

### A game beside ordinary page content

The engine draws only its on-screen touch controls, its splash overlay and health bar components and its debug drawing; it has no widgets. Menus, setup forms, journals, settings, galleries and inspectors are often better as ordinary Dioxus components styled with Tailwind - forms, selects, scrolling text - laid over and around the canvas. GoddessTempleDiscovery does exactly that: one root `div` fills the window, the `GameCanvas` fills the root, and every pane after it is absolutely positioned over it. From [`samples/GoddessTempleDiscovery/frontend/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/frontend/src/main.rs):

```rust
    let pane = *ui.pane.read();
    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        document::Link { rel: "icon", r#type: "image/x-icon", href: FAVICON }
        div { id: "goddess-root", class: "fixed inset-0 overflow-hidden bg-[#16213A] text-[#EDE6D6] font-serif", onkeydown,
            div { id: "goddess-table", class: "absolute inset-0",
                GameCanvas {
                    host: page.host.clone(),
                    under: vec![page.gpu_layer.clone()],
                    class: "h-full w-full",
                    canvas_class: "block h-full w-full outline-none",
                    label: "The table of Goddess Temple Discovery",
                    unavailable_class: "m-8 rounded border border-amber-300 bg-amber-50 p-4 text-amber-900",
                }
            }
            match pane {
                Pane::Loading => rsx! { panes::LoadingPane {} },
                Pane::Title => rsx! { panes::TitlePane {} },
                Pane::Setup => rsx! { panes::SetupPane {} },
                Pane::Prologue => rsx! { panes::ProloguePane {} },
                Pane::Play => rsx! { panes::PlayPane {} },
                Pane::Epilogue => rsx! { panes::EpiloguePane {} },
                Pane::Scores => rsx! { panes::ScoresPane {} },
                Pane::HowToPlay => rsx! { panes::HowToPlayPane {} },
                Pane::History => rsx! { panes::HistoryPane {} },
                Pane::Credits => rsx! { panes::CreditsPane {} },
            }
            if *ui.journal_open.read() { panes::JournalPane {} }
            if *ui.settings_open.read() { panes::SettingsPane {} }
            if *ui.gallery_open.read() { panes::GalleryPane {} }
            if ui.inspector.read().is_some() { panes::InspectorPane {} }
            if selftest { selftest::Walkthrough {} }
        }
    }
```

The play pane is a small button bar that lets every click through to the canvas except its own button:

```rust
#[component]
pub fn PlayPane() -> Element {
    let ui = use_context::<Ui>();
    rsx! {
        div { id: "pane-play", class: "pointer-events-none absolute left-0 top-0",
            button { id: "btn-menu", class: "pointer-events-auto m-1 {BUTTON} px-3 py-1 text-[10px]",
                onclick: move |_| { let (mut j, mut s) = (ui.journal_open, ui.settings_open); j.set(false); s.set(false); ui.show(Pane::Title); },
                "MENU"
            }
        }
    }
}
```

The other common shape is a page of ordinary content with the game in a box among it. GameEngineDemo's pages each have a heading, paragraphs, buttons and read-outs, and a 16:9 canvas as wide as the page allows. From [`samples/GameEngineDemo/frontend/src/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/ui.rs):

```rust
/// The class of the element around a game canvas (the element taken fullscreen).
pub const GAME_BOX: &str = "mt-4 w-full max-w-4xl";

/// The class of a game canvas: a 16:9 box as wide as the page allows (the engine letterboxes its playfield into it).
pub const GAME_CANVAS: &str = "block aspect-video w-full rounded bg-black outline-none";

/// The class of the "WebGPU is not available" message.
pub const UNAVAILABLE: &str = "mt-4 rounded border border-amber-300 bg-amber-50 p-4 text-amber-900";
```

Three rules make the page and the game work together.

**Make the host once and share it.** When panes, the self-test and async loading all need the same host, keep it in a small struct of cheap handles made once in the root's `use_hook` and provided as context. GoddessTempleDiscovery's `Page` holds the host, the CardsAndDice artwork store, its GPU layer and the game's outbox:

```rust
/// What the page shares: the game's host, the artwork store and the canvas layer that hands it the GPU.
#[derive(Clone)]
pub struct Page {
    /// The game's host.
    pub host: GameHost,
    /// The artwork store.
    pub artwork: CardsArtwork,
    /// The store's GPU layer (under the engine's).
    pub gpu_layer: RendererHandle,
    /// What the game reports to the panes.
    pub outbox: Rc<RefCell<Vec<UiEvent>>>,
}

impl Page {
    /// Runs `f` on the game (from a handler: never inside a game callback).
    pub fn game<R>(&self, f: impl FnOnce(&mut TableGame, &mut codebrix_gameengine::Engine) -> R) -> Option<R> {
        self.host.with_game::<TableGame, _>(f)
    }
}
```

**Call into the game from handlers, never from callbacks.** `host.with_game::<G, _>(|game, engine| ..)` and `host.with_engine(|engine| ..)` lend the game and the engine to a closure, and answer `None` while the host is busy inside a frame. Call them from event handlers and async tasks; inside a `Game` callback you already have `&mut Engine`. Where a call must not be lost, retry on the next animation frame, as GoddessTempleDiscovery does when it hands its loaded assets over:

```rust
/// Loads everything, then shows the title.
async fn start_page(page: Page, ui: Ui) {
    let mut progress = ui.loading;
    match assets::load(page.host.clone(), page.artwork.clone(), progress).await {
        Ok(assets) => {
            loop {
                let given = page.game(|g, _| g.set_assets(assets.clone()));
                if given.is_some() {
                    break;
                }
                web::next_frame().await;
            }
            let settings = ui.settings.peek().clone();
            page.game(|g, _| g.apply_settings(&settings));
            let mut a = ui.assets;
            a.set(Some(assets));
            ui.show(Pane::Title);
        }
        Err(e) => {
            let mut p = progress.peek().clone();
            p.error = Some(e);
            progress.set(p);
        }
    }
}
```

**Carry what the game reports back once per frame.** The panes are Dioxus components that must not be written from inside the engine's frame. The game pushes events into an outbox (`Rc<RefCell<Vec<UiEvent>>>`) during its frame, and a `use_future` at the root runs a loop that, once per animation frame, takes the outbox with `std::mem::take` (keeping the borrow short), writes the matching signals, and tells the game through `with_game` whether panes cover the table - so the game takes no click on the table while a pane is open. The whole `pump` loop is in [BLUEPRINTS-GameHostingAndLoop.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameHostingAndLoop.md#carry-what-the-game-reports-into-the-panes-every-animation-frame).

Live read-outs on the page work the same way: a ticker re-renders the component a few times a second, and the component reads the game through `with_game`. Page buttons act on the engine through `with_engine`, as in [Pausing and the page's lifecycle](#pausing-and-the-pages-lifecycle) below.

### The engine configuration

`EngineConfiguration` is a plain struct with `Default` - there is no configuration file. Build it with `..EngineConfiguration::default()` so every field you do not name keeps its default. `engine.set_config(config)` applies a new one at once.

| Field | Default | What it does |
| --- | --- | --- |
| `fixed_update_rate` | 60 | Fixed steps per second; 0 turns fixed steps off (`on_frame` then gets the frame's delta, capped) |
| `max_fixed_update_steps` | 5 | The most steps one frame runs; the rest of a stall is discarded, never replayed |
| `max_frame_delta_seconds` | 0.25 | The cap on a frame's delta when fixed steps are off |
| `render_resolution` | `FromFirstSize { scale: 1 }` | The playfield size: fixed from the first canvas size, `Fixed { width, height }`, or `TrackCanvas { scale }` |
| `scaling_filter` | `Linear` | `RenderScalingFilter::Linear` or `NearestNeighbor` (pixel art) |
| `integer_scaling` | false | Whole-number scales only, for pixel art |
| `clear_color` | `Color::BLACK` | The letterbox bars' color; `TRANSPARENT` when the game has layers under the engine's |
| `wait_for_start_action` | true | Wait for the first click, tap or key before running the game |
| `start_gate` | any click, tap or key | Which action counts as the start (`StartGateOptions`) |
| `run_world_while_waiting` | true | The world animates on the opening screen |
| `pause_when_hidden` | true | Pause while the page is hidden |
| `pause_when_focus_lost` | false | Pause when the window loses the focus |
| `emulate_mouse_as_touch` | false | The mouse counts as touch, for trying touch on a computer |
| `log_level` | `LogLevel::Warning` | The engine's log level |

The playfield is aspect-fitted - letterboxed - into the canvas, with its corner on a whole device pixel, and nothing is drawn into a pixel a letterbox bar shares. Painters then draw in playfield coordinates whatever the window's size. Keep the configuration in the game crate, in one function, so the page and the tests build the same engine. From BrixInvaders' [`frontend/crates/brixinvaders-game/src/game.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/game.rs):

```rust
    /// The engine configuration the game is made for: the 1280 x 720 playfield letterboxed, 60
    /// fixed steps a second (at most 5 a frame), the space clear colour, the start gate on the
    /// start splash's Continue button, the engine paused while the page is hidden.
    pub fn engine_configuration() -> EngineConfiguration {
        EngineConfiguration {
            render_resolution: RenderResolution::Fixed { width: RENDER_WIDTH, height: RENDER_HEIGHT },
            fixed_update_rate: (1.0 / brixinvaders_rules::playfield::FIXED_STEP).round(),
            max_fixed_update_steps: 5,
            clear_color: palette::color(palette::SPACE),
            wait_for_start_action: true,
            start_gate: StartGateOptions { hit_region: Some(start_splash::CONTINUE_ID.to_string()), ..StartGateOptions::default() },
            pause_when_hidden: true,
            ..EngineConfiguration::default()
        }
    }
```

Notice that the fixed-step rate comes from the rules crate's own step (`FIXED_STEP`), so the simulation and the engine cannot disagree. A page for a game with no sound skips the start gate with `wait_for_start_action: false` - GameEngineDemo's Drawing page does, with its scaling filter chosen by the page:

```rust
/// The engine's configuration: 320 x 256 letterboxed into the canvas; starts at once (no sound on this page).
pub fn configuration(filter: RenderScalingFilter) -> EngineConfiguration {
    EngineConfiguration { render_resolution: RenderResolution::Fixed { width: WIDTH, height: HEIGHT }, scaling_filter: filter, wait_for_start_action: false, clear_color: Color::rgb(40, 20, 50), ..EngineConfiguration::default() }
}
```

### The loop: fixed steps and frames

There is one main thread and no engine thread: the host drives the engine from the canvas host's animation frames. `FrameTime { number, time, delta }` describes a frame; `time` is the canvas clock, which follows the audio timeline once sound runs. One frame, in order:

1. **Notices.** Waiting notices reach the game (`on_started`, `on_paused`, `on_page_hidden`, ...); after the start action the gamepads are polled.
2. **Simulation.** Running and not paused: each **fixed step** runs the world's step (plugins' pre-cycle hook, pre-cycle timers, animators, movement, collisions, cameras) and then `on_fixed_update(engine, step)`; after the steps, `on_after_fixed_updates(engine, n)`; then the per-frame upkeep (particles, display effects, lighting, components, the music director, the sound facade, post-cycle timers, plugins' post-cycle hook) and `on_frame`. Paused or stopped: only the music director and the sound facade go on, then `on_paused_frame`. Waiting for the start: see [The first user action](#the-first-user-action).
3. **Drawing, every frame** - also paused and waiting: the world is drawn and submitted at z 0, then `on_render` (the game submits its own draw lists), then the on-screen controls when visible.

The `Game` trait's callbacks, every one with an empty default:

| Callback | When it runs |
| --- | --- |
| `on_started(engine, StartAction)` | Once, at the start of the first frame after the start action |
| `on_fixed_update(engine, FixedUpdateStep)` | Each fixed step while running: the rules |
| `on_after_fixed_updates(engine, u32)` | After the frame's steps, with how many ran |
| `on_frame(engine, &FrameTime)` | Each running frame, after the upkeep |
| `on_paused_frame` / `on_waiting_frame` | Each frame while paused / while waiting for the start |
| `on_render(engine, &FrameTime)` | Every frame: the game submits its draw lists |
| `on_render_resized(engine, Size)` | The render size changed |
| `on_paused(engine, PauseReasons)` / `on_resumed` / `on_stopped` | Lifecycle |
| `on_page_hidden` / `on_page_shown`, `on_focus_lost` / `on_focus_gained` | The page and the focus |
| `on_link_refused(engine, &str)`, `on_page_request_refused(engine, PageRequest)` | A browser refusal (see below) |

`FixedUpdateStep` carries `step_number` (from 1), `delta_seconds`, `tick` (the frame number), `index_in_cycle` and `steps_in_cycle`, with `is_last_in_cycle()`. `engine.time()` is simulated seconds (pauses excluded); `engine.input.now()` is the input clock (real frame time); `engine.frames_per_second()` is the measured rate. `step_clock().interpolation_alpha()` gives the fraction between steps, for drawing smooth motion between them.

GameEngineDemo's Loop page counts the steps per frame and draws two clock hands - one on the simulation's time, which stops when paused, and one on the frame clock, which never stops. From [`samples/GameEngineDemo/frontend/src/games/loop_time.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/loop_time.rs):

```rust
impl Game for LoopGame {
    fn on_started(&mut self, _engine: &mut Engine, action: StartAction) {
        self.started = Some(action);
        self.events.push(EngineEvent::Started(action));
    }

    fn on_fixed_update(&mut self, _engine: &mut Engine, step: FixedUpdateStep) {
        self.steps += 1;
        self.sim_time += step.delta_seconds;
        if step.index_in_cycle == 0 {
            self.last_frame_steps = step.steps_in_cycle;
            self.most_steps_in_a_frame = self.most_steps_in_a_frame.max(step.steps_in_cycle);
        }
    }
```

```rust
    fn on_render(&mut self, engine: &mut Engine, frame: &FrameTime) {
        let list = &mut self.hud;
        list.clear();
        let centre = Vector2::new(230.0, 100.0);
        list.circle(centre.x, centre.y, 52.0, Color::rgb(30, 40, 80), Default::default());
        // The simulation's hand (stops while paused) and the frame clock's hand (never stops).
        for (angle, length, colour) in [((self.sim_time * 90.0) as f32, 48.0, Color::YELLOW), ((frame.time * 30.0) as f32, 36.0, Color::rgb(120, 200, 255))] {
            list.push_transform(Transform2D::rotation_degrees_about(angle, centre));
            list.rectangle(centre.x, centre.y - length / 2.0, 4.0, length, colour, RectangleOptions::default());
            list.pop_transform();
        }
```

The rule that keeps a game deterministic at any display rate: **all simulation runs in `on_fixed_update`, and `on_render` only draws.** BrixInvaders' callbacks follow it exactly - the fixed step returns early while the engine waits, and `on_render` clears its lists, paints the splash or the current screen, and submits each list at its z order. From [`game.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/game.rs):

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

Engine events are also a queue: `engine.take_events()` returns `EngineEvent` values (`Started`, `Stopped`, `Paused`, `Resumed`, `PageHidden`, `PageShown`, `FocusLost`, `FocusGained`, `RenderResized`). Every queue in the engine - events, contacts, timer ticks, sprite events, effect events, music events - is drained by the game, every step or frame; each is bounded and drops its oldest entries when full.

### The first user action

A browser lets a page start sound only inside the handler of a user action, and shows gamepads only after the page had one. So the engine starts **waiting** (`EngineState::WaitingForStart`) for one click, tap or key - the **start action**. That action starts the page's audio engine inside the same DOM event handler and begins reading gamepads, and the game hears `on_started(engine, StartAction::Click | Tap | Key | Programmatic)`.

What counts is the HTML activation events: a mouse button going down, a touch or pen contact lifting (a tap counts at its end), or a key going down other than Escape and the bare modifier keys - never a repeat, never a canceled pointer. **A gamepad press cannot start it**: before the start action gamepads are not read, and `engine.rumble(..)` answers `RumbleOutcome::NotStarted`. Should the browser refuse the sound even then, it starts at the next click, tap or key.

`StartGateOptions` narrows what counts: `hit_region: Option<String>` (a click or tap counts only inside that hit region of the last frame's draw lists - the game's own Continue button), `keys_start` (true) and `allowed_keys`. The game draws its opening screen while `engine.is_waiting_for_start()`. With `run_world_while_waiting` (the default) the world runs while waiting - its fixed steps and upkeep, so an opening screen can animate - while the game's own `on_fixed_update` and `on_frame` wait and `on_waiting_frame` runs instead; the game's step numbers count from 1 after the start. Music asked for before the start waits and plays at the start.

GameEngineDemo's first-run game draws its Continue button only once the page has loaded its font, so no text is drawn before its font is in. From [`samples/GameEngineDemo/frontend/src/games/first_run.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/first_run.rs):

```rust
/// The engine's configuration for the first run.
pub fn configuration() -> EngineConfiguration {
    let mut config = EngineConfiguration { render_resolution: RenderResolution::Fixed { width: WIDTH as u32, height: HEIGHT as u32 }, clear_color: Color::rgb(8, 10, 30), ..EngineConfiguration::default() };
    config.start_gate.hit_region = Some(CONTINUE.to_string());
    config
}
```

```rust
    fn on_render(&mut self, engine: &mut Engine, _frame: &FrameTime) {
        let ui = FontKey::new("ui");
        let hud = &mut self.hud;
        hud.clear();
        // A field of stars that does not need any picture.
        for i in 0..40 {
            let x = (i as f32 * 73.0) % WIDTH;
            let y = (i as f32 * 37.0 + engine.time() as f32 * (8.0 + (i % 5) as f32 * 6.0)) % HEIGHT;
            hud.rectangle(x, y, 1.5, 1.5, Color::rgb(200, 210, 255), RectangleOptions::default());
        }
        if engine.is_waiting_for_start() {
            // No text before the font is in (the engine would warn that the font is missing).
            if self.ready {
                hud.text("Game loaded... please click Continue to begin...", WIDTH / 2.0, 60.0, &ui, 12.0, Color::WHITE, TextOptions::default());
                let (x, y) = CONTINUE_AT;
                let (w, h) = CONTINUE_SIZE;
                hud.rectangle(x, y, w, h, Color::rgb(60, 90, 200), RectangleOptions { stroke: Color::WHITE, stroke_width: 1.0, corner_radius: 6.0, ..RectangleOptions::default() });
                hud.text("Continue", x, y, &ui, 14.0, Color::WHITE, TextOptions::default());
                hud.hit_region(x, y, w, h, CONTINUE);
            }
```

Draw the region every waiting frame, with exactly the configured id: a start gate whose region is never drawn can then be started only by a key. A game that also handles its own clicks ignores the Continue region, which belongs to the engine. A host made after the page already had its start action (a restored save) starts with `host.start_now()`.

The same rule covers more than sound. **Going fullscreen** (`engine.request_fullscreen(true)`), **locking the pointer** (`engine.request_pointer_lock(true)`, which locks the canvas) and **opening a link in a new tab** (`engine.open_link(url)`) need a click, tap or key; leaving fullscreen, releasing the pointer, hiding the cursor (`engine.set_cursor_hidden`) and the screen wake lock (`engine.set_wake_lock(on)`) need none. Ask in the step of the press - `on_fixed_update` after the key, as Coin Run does with its F key. Without an activation the engine does not ask the browser; it tells the game at the next frame through `on_page_request_refused(engine, PageRequest::Fullscreen | PointerLock)` or `on_link_refused(engine, url)`, and the game shows "press a key or click" and asks again from that key or click. `open_link` refuses anything but an absolute http, https or mailto address; the page opens http and https in a new tab with no opener.

`host.stats()` reports what happened, for checks: `started_by`, `audio_start_asked_in_event` and `audio_started_in_event` (the outcome: asked inside the event and the audio runs), `links_opened`, `links_refused`, `page_requests_refused` and render counts. The recipes - a start splash whose Continue button is the gate, a table game whose own opening screen asks for the click, a page that skips the gate - are under "The start action" in [BLUEPRINTS-GameHostingAndLoop.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameHostingAndLoop.md).

### Pausing and the page's lifecycle

`EngineState` is `WaitingForStart`, `Running` or `Stopped` (`engine.stop()` / `start()`; frames are still drawn while stopped). Pause is separate - a paused engine is still `Running` - and `PauseReasons` is a set of three: `GAME` (`engine.pause()` / `resume()`), `PAGE_HIDDEN` (with `pause_when_hidden`) and `FOCUS_LOST` (with `pause_when_focus_lost`). `resume()` lifts only the game's own reason: a hidden page's pause lasts until the page is shown.

While paused nothing simulates - no steps, timers, movement, animation, particles or effects - but **input keeps flowing**, so a pause menu runs on engine input in `on_paused_frame`, and the music director and the sound facade keep updating, so a pause-menu duck is heard. After a pause or a hidden tab the step accumulator starts again; nothing is replayed. When the canvas loses the keyboard focus to another element of the page, the window loses the focus or the page is hidden, every held key, button and touch is released (leaving the canvas for a pane does not pause).

BrixInvaders makes a hidden page open its own pause menu, by simulating a press of its pause action so the pause goes through the same code path as a real Escape or Start, and holds the music where it is. From [`game.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/game.rs):

```rust
    fn on_paused(&mut self, _engine: &mut Engine, reasons: PauseReasons) {
        self.session.write_log(format!("engine paused ({reasons:?})"));
    }

    fn on_page_hidden(&mut self, engine: &mut Engine) {
        // The game's own pause menu is up when the player comes back (the engine pauses itself
        // meanwhile); the music pauses where it is.
        if self.session.current_screen() == GameScreen::Playing {
            self.map.simulate_press(controls::PAUSE);
        }
        self.music.page_hidden(&mut engine.managers.music);
        self.session.write_log("page hidden - engine paused");
        self.carry_out(engine);
    }

    fn on_page_shown(&mut self, engine: &mut Engine) {
        self.music.page_shown(&mut engine.managers.music);
        self.session.write_log("page shown");
        self.carry_out(engine);
    }
```

Page controls act on the engine through `with_engine`. GameEngineDemo's Loop page pauses and resumes, stops and starts again, and changes the step rate from ordinary buttons. From [`samples/GameEngineDemo/frontend/src/pages/loop_time.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/pages/loop_time.rs):

```rust
        Row {
            button { class: BUTTON, onclick: move |_| { pause.with_engine(|e| if e.is_paused() { e.resume() } else { e.pause() }); }, if paused { "Resume" } else { "Pause" } }
            button { class: BUTTON_QUIET, onclick: move |_| { stop.with_engine(|e| if e.state() == EngineState::Stopped { e.start() } else { e.stop() }); }, if state == EngineState::Stopped { "Start again" } else { "Stop" } }
            span { class: READOUT, "steps per second:" }
            button { class: BUTTON_QUIET, onclick: move |_| { r30.with_engine(|e| e.set_fixed_update_rate(30.0)); }, "30" }
            button { class: BUTTON_QUIET, onclick: move |_| { r60.with_engine(|e| e.set_fixed_update_rate(60.0)); }, "60" }
            button { class: BUTTON_QUIET, onclick: move |_| { r120.with_engine(|e| e.set_fixed_update_rate(120.0)); }, "120" }
        }
```

### Scenes and states

Two different things go by these names, and a game uses both.

**The engine's scenes** are its world: `engine.managers.scenes` holds scenes, each a stack of tile layers, and the first scene created is the active one - the one drawn through the views. `set_active_scene(Some(id))` switches; layer ids are unique in the program, so `layer(id)` / `layer_mut(id)` find a layer in any scene. [Tiles, layers and coordinate systems](#tiles-layers-and-coordinate-systems) below builds one.

**The game's own states** - splash, title, menus, play, pause, game over, name entry, high scores, settings, credits - are the game's to model, and the samples keep them in the rules crate as a plain state machine so every transition is testable without drawing a frame. BrixInvaders' `ScreenStateMachine` holds the current screen, the cursors and two timers; each frame the game calls `update(dt, menu_input)`, and the machine moves between screens and appends commands for the game to act on. From [`frontend/crates/brixinvaders-rules/src/screens.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/src/screens.rs):

```rust
/// The screen flow: Splash -> Title (attract mode after 15 s idle) -> ShipSelect ->
/// DifficultySelect -> SectorBriefing -> Playing (Paused overlay) -> SectorClear ->
/// SectorBriefing ... -> GameOver -> HighScoreEntry -> HighScores -> Title; Settings, HighScores
/// and Credits are reachable from the title menu.
///
/// Per frame the game calls [`Self::update`] first, then any `notify_*` method the simulation's
/// events call for, then acts on [`Self::commands`] (cleared at the start of the next update).
```

```rust
    fn go(&mut self, screen: GameScreen) {
        self.previous_screen = self.current_screen;
        self.current_screen = screen;
        self.screen_time = 0.0;
        self.idle_time = 0.0;
        self.commands.push(ScreenCommand::with_value(ScreenCommandKind::ScreenChanged, screen.index()));
    }
```

The game crate follows the machine: in each fixed step it drains the session's screen changes, hands the new screen to a screen director that opens that screen's painter, and switches the on-screen touch layout. From BrixInvaders' `game.rs`:

```rust
        for (from, to) in self.session.take_screen_changes() {
            self.director.follow(to);
            if from == GameScreen::SectorBriefing && to == GameScreen::Playing {
                self.playfield.clear_flashes();
            }
            let layout = touch::layout_for(to);
            if touch::current_layout(&engine.input.virtual_controls) != Some(layout) {
                touch::apply_layout(&mut engine.input.virtual_controls, layout);
            }
        }
```

A game with Dioxus panes keeps the page-level state - which pane covers the table - as a plain enum the root matches on, as GoddessTempleDiscovery's `Pane` does above. A browser page has no Quit: BrixInvaders leaves it out of its title menu. The recipes for screen state machines, attract modes, turn-based rules engines with legal actions and paced computer turns are in [BLUEPRINTS-GameRulesCratesAndState.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameRulesCratesAndState.md).

### A rules crate with no web or engine dependency

The complete samples split a game into three layers, each depending only on the one below:

| Layer | Depends on | Holds | Tested with |
| --- | --- | --- | --- |
| The rules crate | Nothing but the standard library | The rules, scoring, the screen flow, high-score tables, settings rows, as deterministic data and functions | `cargo test` on the host |
| The game crate | The rules crate and `codebrix-gameengine` (its browser-free modules only) | The session, the painters that turn state into draw lists, input bindings, the sound table, music moments, persistence as plain text, the asset manifest, and the `Game` that ties them together | `cargo test` on the host, through the real engine |
| The frontend | Both, by path, plus Dioxus and the browser bindings | The page, fetching, local storage, the self-test | In the browser |

The rules crate's manifest says why its dependency table is empty. From BrixInvaders' [`frontend/crates/brixinvaders-rules/Cargo.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/Cargo.toml):

```toml
# NO DEPENDENCIES: the standard library only. It builds for the host (where its tests run) and for
# wasm32-unknown-unknown (where the game runs): no threads, no clock, no files.
[package]
name = "brixinvaders-rules"
version = "0.1.0"
edition = "2021"
publish = false
description = "The rules of the BrixInvaders sample game: playfield, formations, enemies, bosses, bolts, power-ups, scoring, high-score tables, the screen flow and the settings rows, as deterministic browser-free Rust."
license = "Apache-2.0"

[dependencies]
```

Its documentation opens with the contract between the rules and the game: one call per fixed step, state read for drawing, events turned into sprites, sounds and particles, and the game never changing simulation state itself. From [`frontend/crates/brixinvaders-rules/src/lib.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/src/lib.rs):

```rust
//! # brixinvaders-rules
//!
//! The rules of BrixInvaders, the sample game: a pure, deterministic rules engine with no engine,
//! browser, drawing, sound or storage types in it. The game crate calls
//! [`GameSimulation::step`] once per fixed step with a [`GameInput`], reads the public state to
//! draw, and turns [`GameSimulation::events`] into sprites, sounds and particles; it never changes
//! simulation state itself. The screens around the play ([`ScreenStateMachine`]), the high-score
//! tables ([`HighScoreTable`]) and the settings rows ([`SettingsMenu`], [`GameSettings`]) are here
//! too, as data and functions.
```

The game crate takes the rules crate by path and names the engine at the same exact version the frontend does. From [`frontend/crates/brixinvaders-game/Cargo.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/Cargo.toml):

```toml
[dependencies]
# The rules of the game (in this sample, beside this crate).
brixinvaders-rules = { path = "../brixinvaders-rules" }
# The game engine, from the CodeBrix.WebPlatform.GameEngine package's crate bundle (the build program registers it).
codebrix-gameengine = "..."
```

The game crate has no `web-sys` dependency and never names the engine's `browser` module; that is what lets `cargo test` run it on the host. The crates under `frontend/crates/` each have their own `Cargo.lock`; they are path dependencies of the frontend, not a cargo workspace.

**The seams.** Everything the game crate needs from the page arrives through a trait it declares, and its tests supply stand-ins. GoddessTempleDiscovery's game crate lists them in its crate documentation. From [`frontend/crates/goddesstemplediscovery-game/src/lib.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/frontend/crates/goddesstemplediscovery-game/src/lib.rs):

```rust
//! # goddesstemplediscovery-game
//!
//! The GoddessTempleDiscovery game on the table, browser-free (host-tested), over the CodeBrix.WebPlatform game engine's draw lists
//! and the CardsAndDice crate's browser-free table model. It knows nothing of a browser: the frontend gives it the
//! fonts (as a [`text::GlyphSource`] and a [`hud::TextMeasure`]), the art (SVG text), the Deco pieces' drawing
//! ([`hud::DecoDrawer`]) and the storage ([`settings::KeyValueStore`]).
```

**Input as a device-free value.** The rules should not know whether the player used a keyboard, a gamepad or a touch screen. BrixInvaders' rules crate takes one small `Copy` value per step; the game crate merges every device into it, dead zone applied. From [`frontend/crates/brixinvaders-rules/src/player.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/src/player.rs):

```rust
/// The in-play input for one simulation step. The game merges keyboard, gamepad and touch into
/// it (dead zone already applied to the stick). Fire is HELD (auto-fire at the fire rate);
/// Bomb is edge-detected by the simulation (holding it uses one bomb).
#[derive(Clone, Copy, Debug, PartialEq, Default)]
pub struct GameInput {
    move_axis: f64,
    fire: bool,
    bomb: bool,
}

impl GameInput {
    /// No input.
    pub const NONE: GameInput = GameInput { move_axis: 0.0, fire: false, bomb: false };

    /// Creates the input of one step. `move_axis` is -1 (left) .. 1 (right), clamped; NaN reads as 0.
    pub fn new(move_axis: f64, fire: bool, bomb: bool) -> Self {
        let move_axis = if move_axis.is_nan() { 0.0 } else { move_axis.clamp(-1.0, 1.0) };
        Self { move_axis, fire, bomb }
    }
```

The same value is what a test, a replay or an attract-mode pilot hands the rules instead of a player.

**Events out.** The rules report what happened in a step as a list of small `Copy` events - an enemy died, the player was hit, a wave started - that the game crate maps through its own tables into sounds, particle bursts, rumble and HUD flashes. The rules never know about any of them.

**Seeded randomness.** Every random draw goes through one seeded source the simulation owns, so the same seed and the same inputs give the same game, step for step, in a test and in a replay - and the rules crate needs no random-number crate. From [`frontend/crates/brixinvaders-rules/src/random.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/src/random.rs):

```rust
/// A source of pseudo-random 64-bit values, with the derived draws the rules use.
pub trait RandomSource {
    /// Returns the next raw 64-bit value.
    fn next_u64(&mut self) -> u64;

    /// Returns a value in `[0, 1)` (the top 53 bits of the next raw value).
    fn next_double(&mut self) -> f64 {
        (self.next_u64() >> 11) as f64 * (1.0 / 9_007_199_254_740_992.0)
    }
```

```rust
/// Seed 0 would leave the generator stuck at zero; it is replaced by this constant.
const ZERO_SEED_REPLACEMENT: u64 = 0x9E37_79B9_7F4A_7C15;

/// A small, seedable xorshift64* generator, seeded through SplitMix64. It depends on nothing
/// outside this crate, so a seed gives the same sequence on every build target.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct GameRandom {
    seed: i32,
    state: u64,
}

impl GameRandom {
    /// Creates a generator from a seed. Any seed works, 0 included.
    pub fn new(seed: i32) -> Self {
        let mixed = split_mix(u64::from(seed as u32));
        Self { seed, state: if mixed == 0 { ZERO_SEED_REPLACEMENT } else { mixed } }
    }

    /// The seed this generator was created with.
    pub fn seed(&self) -> i32 {
        self.seed
    }
}

impl RandomSource for GameRandom {
    fn next_u64(&mut self) -> u64 {
        self.state ^= self.state >> 12;
        self.state ^= self.state << 25;
        self.state ^= self.state >> 27;
        self.state.wrapping_mul(0x2545_F491_4F6C_DD1D)
    }
}
```

The seed comes from the page, never from inside the rules - the rules crate has no clock. From BrixInvaders' [`frontend/src/web.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/src/web.rs):

```rust
/// A seed for the games: the time in milliseconds, folded into a positive 32-bit number.
pub fn time_seed() -> i32 {
    (js_sys::Date::now() as i64).rem_euclid(i32::MAX as i64) as i32
}
```

Logging the seed with each new game makes a reported game reproducible on the host with the rules' own tests. The engine's particle surfaces have seeded generators of their own (`particles::SeededRandom`, with settable state), so a seeded surface replays exactly. The recipes - tuning tables per difficulty, levels as data, content tables built once, stable enum names - are in [BLUEPRINTS-GameRulesCratesAndState.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameRulesCratesAndState.md).

### Input: the action map

`engine.input` holds every device, and positions reach the game in **playfield pixels** - the canvas's CSS pixels mapped through the letterbox. Most games read input through an `InputActionMap`: named actions bound once to keys, mouse buttons, taps and swipes, gamepad buttons, D-pad and stick directions, and on-screen buttons, then read the same way whatever the device. The pattern, from the AGENT-README:

```rust
        let profile = InputBindingProfile::new("Classic")
            .bind("Jump", [InputBinding::key(KeyCode::Space), InputBinding::gamepad_button(GamepadButton::A)])
            .bind("Left", [InputBinding::key(KeyCode::ArrowLeft), InputBinding::dpad(StickDirection::LEFT),
                           InputBinding::stick_push(GamepadStick::Left, StickDirection::LEFT)]);
        let mut map = InputActionMap::new(profile);
        map.set_repeat("MenuDown", InputRepeat::new(0.35, 0.1));   // delay, interval
        // FIRST in every fixed step:
        map.update(&mut engine.input, step.delta_seconds);
        map.was_pressed("Jump"); map.is_held("Left"); map.was_released("Jump");
        map.is_triggered("MenuDown");        // pressed, or repeated while held
        map.get_axis("Left", "Right", Some(GamepadStick::Left), false);  // -1..1
```

Call `map.update(&mut engine.input, step.delta_seconds)` **first in every fixed step, once**. The map then guarantees: edges are latched until the next update (a tap shorter than a step is never lost, and a quick release and press between two updates reports both); one press per action whatever the bindings; what is held when the game starts does not count until released; hold-to-repeat at a constant rate (a stall gives one repeat, never a burst); stick pushes with hysteresis and a settle time; buttons on any pad, each stick from the pad pushed furthest; an unplugged pad releases what it held. `get_axis(.., vertical: true)` reads the stick's y with down positive, the screen's direction. The map also claims its profile's keys, so their browser defaults (scrolling, Space paging) are prevented.

The bindings are `InputBinding::key(code)`, `key_named(code, display)`, `gamepad_button(b)`, `dpad(direction)`, `stick_push(stick, direction)`, `mouse_button(b)`, `virtual_button(id)`, `tap()` and `swipe(direction)`. A profile is built with `bind`, `rebind` and `unbind`, and `copy(name)` starts a second profile from the first. BrixInvaders binds every action of the game to keyboard, gamepad and touch, and offers a second gamepad layout that differs only in the fire and bomb buttons. From [`frontend/crates/brixinvaders-game/src/input/controls.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/input/controls.rs), with the link and catch-all actions trimmed:

```rust
fn key(code: KeyCode) -> InputBinding {
    InputBinding::key(code)
}

fn button(b: GamepadButton) -> InputBinding {
    InputBinding::gamepad_button(b)
}

fn stick(direction: StickDirection) -> InputBinding {
    InputBinding::stick_push(GamepadStick::Left, direction)
}

fn touch_button(id: &str) -> InputBinding {
    InputBinding::virtual_button(id)
}

/// The Classic profile: A fires, B drops a bomb.
pub fn classic() -> InputBindingProfile {
    InputBindingProfile::new(GamepadProfile::Classic.name())
        .bind(MOVE_LEFT, [key(KeyCode::ArrowLeft), key(KeyCode::KeyA), InputBinding::dpad(StickDirection::LEFT)])
        .bind(MOVE_RIGHT, [key(KeyCode::ArrowRight), key(KeyCode::KeyD), InputBinding::dpad(StickDirection::RIGHT)])
        .bind(FIRE, [key(KeyCode::Space), button(GamepadButton::A), touch_button(touch::FIRE)])
        .bind(BOMB, [key(KeyCode::ShiftLeft), key(KeyCode::ShiftRight), button(GamepadButton::B), touch_button(touch::BOMB)])
        .bind(MENU_UP, [key(KeyCode::ArrowUp), InputBinding::dpad(StickDirection::UP), stick(StickDirection::UP), touch_button(touch::UP)])
        .bind(MENU_DOWN, [key(KeyCode::ArrowDown), InputBinding::dpad(StickDirection::DOWN), stick(StickDirection::DOWN), touch_button(touch::DOWN)])
        .bind(MENU_LEFT, [key(KeyCode::ArrowLeft), InputBinding::dpad(StickDirection::LEFT), stick(StickDirection::LEFT), touch_button(touch::LEFT)])
        .bind(MENU_RIGHT, [key(KeyCode::ArrowRight), InputBinding::dpad(StickDirection::RIGHT), stick(StickDirection::RIGHT), touch_button(touch::RIGHT)])
        .bind(CONFIRM, [key(KeyCode::Enter), key(KeyCode::NumpadEnter), button(GamepadButton::A), touch_button(touch::OK)])
        .bind(BACK, [key(KeyCode::Escape), button(GamepadButton::B), touch_button(touch::BACK)])
        .bind(PAUSE, [key(KeyCode::Escape), touch_button(touch::PAUSE)])
        .bind(START, [button(GamepadButton::Start)])
}

/// The Shoulder profile: the right shoulder fires and the left shoulder drops a bomb; A and B
/// stay confirm and back.
pub fn shoulder() -> InputBindingProfile {
    classic()
        .copy(GamepadProfile::Shoulder.name())
        .rebind(FIRE, [key(KeyCode::Space), button(GamepadButton::RightShoulder), touch_button(touch::FIRE)])
        .rebind(BOMB, [key(KeyCode::ShiftLeft), key(KeyCode::ShiftRight), button(GamepadButton::LeftShoulder), touch_button(touch::BOMB)])
}
```

Notice that one key may serve two actions (Escape is both Back and Pause; the screen decides which matters), and that the game logic sees only "fire", "bomb" and "menu up". Switching profiles at run time is `map.set_profile(..)`. The map also remembers the device used last (`last_device()`, `InputDeviceKind::KeyboardMouse | Gamepad | Touch`), which the game uses for its on-screen prompts: BrixInvaders writes "[ENTER]", "[A]" or "[OK]" for the same confirm action depending on the device, and "[RB]" for fire in the Shoulder profile.

Profiles can also be read and written as JSON (`input::profile_format`: `profile_to_json`, `profiles_to_json`, `profile_from_json`, `profiles_from_json`), with keys by name (Left, A, Space, LeftShift, Number1) or by their W3C code name:

```json
{ "format": "codebrix-input-profile", "version": 1, "name": "Classic",
  "actions": {
    "MoveLeft": [ { "key": "Left" }, { "key": "A" }, { "dpad": "Left" } ],
    "Fire":     [ { "key": "Space", "display": "Space" }, { "button": "A" } ],
    "MenuUp":   [ { "key": "Up" }, { "stick": "Left", "direction": "Up" } ],
    "Click":    [ { "mouse": "Left" } ],
    "Bomb":     [ { "touch": "bomb" } ],
    "Dash":     [ { "stick": "Left", "direction": "Up|Right" }, { "gesture": "Swipe", "direction": "Right" } ],
    "Jump":     [ { "gesture": "Tap" } ] } }
```

**The input latch.** State and counts (held keys and buttons, positions, monotonic press counts) are always current. The per-frame lists - key events, mouse events, the wheel, touches begun and ended, gestures, gamepad connections - follow the latch: inside a fixed step they hold what arrived since the previous step, so each event is seen by exactly one step at any display rate; outside a step, what arrived since the previous frame. Read input where the rule runs - the fixed step - or through the action map; reading the per-frame lists in both `on_fixed_update` and `on_frame` counts an event twice.

### Keyboard, pointer and touch

**The keyboard** is read by physical key position: `KeyCode` is the W3C `code` (`KeyCode::KeyW` is W on a QWERTY layout and Z on AZERTY), with `is_down(code)`, `held_keys()`, monotonic `press_count` / `release_count` / `repeat_count`, `was_pressed_this_frame(code)`, `key_events()` (each with its code, the key's name, the action and the modifiers), `modifiers()` and `display_name(code)` (the browser's own label for that position on the player's layout). A claimed key's browser default is prevented, unless Ctrl, Meta or Alt is held or it is F5, F11 or F12 - so Alt+Left on the focused canvas stays the browser's Back.

**The mouse** gives `position()` (playfield pixels), `position_css()`, `is_inside()`, `is_down(MouseButton::Left | Right | Middle | Back | Forward | Other)`, press and release counts, `events()`, `wheel_this_frame()` and `relative_delta()` (the browser's own movement under pointer lock). `MouseEventKind::ButtonCancelled` means the button was let go without a release - the browser canceled the pointer or the focus left - so cancel a drag on it rather than dropping. The wheel carries the browser's sign (positive y scrolls towards the player); negate it where your game wants the other direction.

**Touch** gives `active_touches()` (each with an id, position, phase, start position and start time), `touch(id)`, `began_this_frame()` and `ended_this_frame()`; a pen counts as touch. **Gestures** arrive as `GestureEvent::Tap`, `Swipe` (with a direction and a speed) and `Pinch` (with its phase and total scale), with monotonic counts; a second contact cancels a tap or a swipe, and touches captured by on-screen controls are not gestures. GameEngineDemo's Input page reads them all. From [`samples/GameEngineDemo/frontend/src/games/input.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/input.rs):

```rust
        self.wheel += engine.input.mouse.wheel_this_frame();
        self.touches_began += engine.input.touch.began_this_frame().len() as u32;
        self.touches_ended += engine.input.touch.ended_this_frame().len() as u32;
        for g in engine.input.gestures.events() {
            self.last_gesture = match g {
                GestureEvent::Tap(t) => format!("tap at {:.0},{:.0}", t.position.x, t.position.y),
                GestureEvent::Swipe(s) => format!("swipe {} at {:.0} px/s", s.direction.name(), s.speed_pixels_per_second),
                GestureEvent::Pinch(p) => {
                    self.pinch_scale = self.pinch_scale.max(p.total_scale);
                    format!("pinch {:?} x{:.2}", p.phase, p.total_scale)
                }
            };
        }
```

**Buttons on the canvas** are drawn shapes plus an invisible hit region with an id. The game gathers left-button presses and new touches each frame, hit-tests the published list - last frame's, which is what the player saw - and acts on the id. From CardsAndDiceDemo's [`frontend/src/game.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/CardsAndDiceDemo/frontend/src/game.rs):

```rust
    fn button(hud: &mut DrawList, id: &str, label: &str, x: f32, y: f32, w: f32, active: bool) {
        let font = FontKey::new(FONT);
        hud.rectangle(x + w / 2.0, y + 21.0, w, 42.0, if active { Color::rgb(0xb6, 0x97, 0x57) } else { Color::rgb(0x18, 0x3a, 0x40) }, RectangleOptions { stroke: GOLD, stroke_width: 1.0, corner_radius: 8.0, ..RectangleOptions::default() });
        hud.text(label, x + w / 2.0, y + 21.0, &font, 15.0, if active { BAR } else { CREAM }, TextOptions::default());
        hud.hit_region(x + w / 2.0, y + 21.0, w, 42.0, id);
    }
```

```rust
        // The game's own clicks and taps on its buttons.
        let mut presses: Vec<Vector2> = engine.input.mouse.events().iter().filter(|e| e.kind == MouseEventKind::ButtonPressed(MouseButton::Left)).map(|e| e.position).collect();
        presses.extend(engine.input.touch.began_this_frame().iter().map(|t| t.position));
        for p in presses {
            self.click(p);
        }
```

The last hit region added that holds the point wins. A region is cut to the clips pushed at the time; regions inside a render target are left out. `engine.frame_output().hit_test(x, y)` tests the whole frame over every list.

### On-screen controls

For touch screens the engine draws on-screen sticks and buttons itself, over everything, and feeds them into the action map as a virtual pad. `VirtualStick::new(GamepadStick::Left, center, radius)` acts as that pad stick (a `floating` stick re-centers where touched); `VirtualButton::new(id, center, radius, VirtualOutput::Button(GamepadButton::A) | VirtualOutput::Action)` acts as a pad button for every binding of it, or as an action read by `InputBinding::virtual_button(id)`. Visibility is `VirtualControlsVisibility::Auto` by default - shown while the last device used was touch - or `AlwaysShown` / `AlwaysHidden`.

BrixInvaders lays out a stick and fire, bomb and pause buttons in play, and a direction pad with OK and BACK in the menus, and switches the layout as the screen changes. From [`frontend/crates/brixinvaders-game/src/input/touch.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/input/touch.rs):

```rust
fn button(id: &str, x: f32, y: f32, radius: f32, label: &str) -> VirtualButton {
    let mut b = VirtualButton::new(id, Vector2::new(x, y), radius, VirtualOutput::Action);
    b.label = Some(label.to_string());
    b
}

/// Replaces the controls with a layout (the visibility setting is kept).
pub fn apply_layout(controls: &mut VirtualControls, layout: TouchLayout) {
    controls.clear();
    controls.style.font = Some(FontKey::new(keys::fonts::FUTURE_THIN));
    controls.style.outline = Color::from_rgba(180, 230, 255, 190);
    match layout {
        TouchLayout::Play => {
            let mut stick = VirtualStick::new(GamepadStick::Left, Vector2::new(150.0, 590.0), 90.0);
            stick.floating = true;
            stick.capture_radius = 260.0;
            controls.add_stick(stick);
            controls.add_button(button(FIRE, 1160.0, 590.0, 72.0, "FIRE"));
            controls.add_button(button(BOMB, 1010.0, 640.0, 50.0, "BOMB"));
            controls.add_button(button(PAUSE, 1225.0, 96.0, 34.0, "II"));
        }
        TouchLayout::Menus => {
            controls.add_button(button(UP, 150.0, 500.0, 44.0, "^"));
            controls.add_button(button(DOWN, 150.0, 650.0, 44.0, "v"));
            controls.add_button(button(LEFT, 75.0, 575.0, 44.0, "<"));
            controls.add_button(button(RIGHT, 225.0, 575.0, 44.0, ">"));
            controls.add_button(button(OK, 1160.0, 590.0, 64.0, "OK"));
            controls.add_button(button(BACK, 1020.0, 645.0, 46.0, "BACK"));
        }
    }
}
```

Notice that the controls' labels use one of the game's own fonts (`style.font`), that the button ids are the ones the profiles bind with `touch_button(..)`, and that the virtual stick reports as the left gamepad stick - so the code that reads a real pad's stick reads the on-screen one too.

### Gamepads and rumble

Gamepads are built into the engine. They are polled once per animation frame **after the start action**, up to `MAX_GAMEPADS` (four), in slots by connection order. A pad in the browser's standard layout gets named buttons - `GamepadButton::{A, B, X, Y, Back, Guide, Start, LeftStick, RightStick, LeftShoulder, RightShoulder, DPadUp, DPadDown, DPadLeft, DPadRight}` - and its two analog levers are the fields `left_trigger` and `right_trigger` (0 to 1), not buttons. `input.gamepads.pad(slot)` gives a `GamepadState` with `is_down(button)`, `pressed_buttons()`, press and release counts and `stick(GamepadStick::Left | Right)`; a stick state has `x`, `y` (+1 is up), `magnitude()`, `angle()`, `direction(threshold)` and `with_deadzone(threshold)`. `events()` reports connections and disconnections. A pad without the standard layout is exposed raw and flagged (`mapped == false`) unless `Gamepads::set_remap_hook(..)` or `set_layout_for(id, layout)` gives it a layout; there is no database of pads.

A browser shows a pad only in a secure context (HTTPS or localhost), and only after a button on it was pressed - so a game shows a status line such as "press a button on it" until one appears. State is read at frame rate: a press shorter than one frame can be missed.

**Rumble is best effort.** `engine.rumble(slot, low, high, seconds)` answers `RumbleOutcome::Accepted`, `NotSupported`, `NoSuchPad` or `NotStarted`: `low` is the strong motor, `high` the weak one, each 0 to 1, for at most `MAX_RUMBLE_SECONDS` (five). It goes to the pad's dual-rumble vibration actuator where the browser offers one to an ordinary user. `Accepted` means asked; a later refusal is written to the console once. GameEngineDemo's Gamepad page shows the answer. From [`samples/GameEngineDemo/frontend/src/pages/gamepad.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/pages/gamepad.rs):

```rust
        Row {
            button {
                class: BUTTON,
                disabled: first.is_none(),
                onclick: move |_| {
                    let outcome = h.with_engine(|e| e.rumble(0, 1.0, 1.0, 0.6));
                    engine_answer.set(match outcome {
                        Some(RumbleOutcome::Accepted) => "Accepted: the browser took the call".to_string(),
                        Some(other) => format!("{other:?}"),
                        None => "the host was busy".to_string(),
                    });
                },
                "Rumble (engine)"
            }
```

BrixInvaders rumbles on the events that deserve it - the ship hit, a ship lost, a bomb, a boss defeated - behind a settings row that turns it off. Whether a pad shakes is for a person to feel; nothing on the page can tell. Tests put a `SimulatedGamepadSource` at the same seam (`engine.set_gamepad_source`), as [Testing games](#testing-games-native-tests-of-the-rules-crate) shows.

The input recipes - name entry from any device, a HUD button that acts on the release over the button the press held, a drag canceled by a pause - are in [BLUEPRINTS-InputAndControls.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-InputAndControls.md).

### Drawing with draw lists

Drawing is **plain data**. The game builds a `DrawList` every frame from its state, `publish()`es it and submits the snapshot with a z order; the renderer paints it. That is why painters are tested by reading their draw lists back, with no GPU.

Coordinates are playfield pixels, y down. **x, y is the center** of an image, a rectangle and a hit region, the center of a circle, and the alignment point of a text line whose y is the middle of the line. Rotation is in degrees clockwise; alpha is 0 to 1; commands are drawn back to front in the order added. The commands, from the AGENT-README:

```rust
      let mut list = DrawList::new();
      list.clear();
      list.image(&engine.managers.images, "ui", Some("buttonBlue"), x, y, w, h, ImageOptions::default());
      list.image_region(region, x, y, w, h, ImageOptions::default());
      list.image_frame(frame_ref, x, y, w, h, ImageOptions::default());
      list.image_target(render_target, x, y, w, h, ImageOptions::default());
      list.rectangle(x, y, w, h, fill, RectangleOptions { stroke, stroke_width, corner_radius, alpha, rotation });
      list.rectangle_rect(rect, fill, RectangleOptions::default());
      list.circle(x, y, radius, fill, CircleOptions::default());
      list.line(from, to, color, thickness, alpha);
      list.polygon(&points, fill, PolygonOptions::default());     // simple, convex or concave
      list.text("SCORE 10", x, y, &FontKey::new("ui"), size, color, TextOptions { align, alpha, rotation });
      list.text_box(paragraph, left, top, width, &ui, size, color, TextBoxOptions { align: TextAlign::Right, ..TextBoxOptions::default() });
      list.hit_region(x, y, w, h, "continue");                    // never drawn
      list.hit_region_rect(rect, "story");                        // by its top-left corner
      list.push_transform(t); list.pop_transform(); list.push_clip(r); list.pop_clip();
      list.set_blend(BlendMode::Alpha | Additive | Multiply);
      list.begin_target(target, Some(Color::TRANSPARENT)); ... list.end_target();
      let snapshot = list.publish();
      engine.submit(10, snapshot);                                // z order; the world is at 0
```

The renderer's contract, in brief: each frame the canvas is cleared to `clear_color` and the submitted lists are drawn in z order (equal z in submission order). **Every list starts fresh** - identity transform, no clip, Alpha blend. Colors are sRGB with straight alpha; Additive is `dst + src * a`; Multiply is `dst * src` and its alpha does not fade it. Between `begin_target` and `end_target` coordinates are the target's pixels; a render target holds premultiplied color and persists across frames. Rectangle outlines lie inside the edge; circle outlines are centered on the radius. An image whose key or frame the library does not know draws nothing, is listed in `images.missing()` and is warned once.

Reuse the list - `clear()` and rebuild each frame, since `publish()` hands out a cheap snapshot. Plain drawing is one render pass and one sprite batch; a new batch starts only when the blend or the clip changes, and every render target is a pass of its own, so group drawing by blend. BrixInvaders draws each frame into three lists - the world, the particles and the overlay - and submits each at its own z order (`engine.submit(WORLD_Z, world)` and so on); GameEngineDemo keeps a tiny helper for read-out lines. From [`samples/GameEngineDemo/frontend/src/games/hud.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/hud.rs):

```rust
use codebrix_gameengine::draw::{DrawList, TextAlign, TextOptions};
use codebrix_gameengine::ids::FontKey;
use codebrix_gameengine::math::Color;

/// The key every demo host's font is added under.
pub const UI: &str = "ui";

/// The demo's font key.
pub fn ui() -> FontKey {
    FontKey::new(UI)
}

/// A line of text, left-aligned, its middle at `y`.
pub fn line(list: &mut DrawList, text: &str, x: f32, y: f32, size: f32, color: Color) {
    list.text(text, x, y, &ui(), size, color, TextOptions { align: TextAlign::Left, ..TextOptions::default() });
}

/// Read-out lines from the top left, 11 px apart, 9 px high.
pub fn lines(list: &mut DrawList, lines: &[String]) {
    for (i, l) in lines.iter().enumerate() {
        line(list, l, 6.0, 8.0 + i as f32 * 11.0, 9.0, Color::rgb(220, 230, 255));
    }
}
```

### Pictures, atlases and textures

Pictures live in two registries. `engine.managers.textures` holds textures: `register_rgba(name, width, height, rgba)` (straight-alpha sRGB RGBA8; the same name replaces), `size(id)`, `remove(id)`, and render targets (`create_render_target(w, h)`); `MAX_TEXTURE_DIMENSION` is 8192. `host.load_image(name, &bytes, mask)` decodes a PNG or JPEG into it, with an optional mask color made transparent. `engine.managers.images` names pictures by asset key and frame name, which is what `list.image(..)` draws.

An XML texture atlas (`<TextureAtlas><SubTexture name x y width height/>`) gives one texture with every frame drawn by name. From GameEngineDemo's [`frontend/src/demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/demo.rs):

```rust
    pub async fn add_sheet(&self, host: &GameHost, key: &str) -> Result<usize, String> {
        let png = self.file(names::SHEET_PNG).await?;
        let xml = self.file(names::SHEET_XML).await?;
        let texture = host.load_image(key, &png, None).map_err(|e| e.to_string())?;
        let atlas = TextureAtlas::from_bytes(&xml).map_err(|e| e.to_string())?;
        let regions: Vec<(String, ImageRegion)> = atlas.image_regions(texture);
        let count = regions.len();
        host.with_engine(|e| e.managers.images.add_atlas(key, regions.iter().map(|(n, r)| (n.as_str(), *r)))).ok_or("the game host is busy")?;
        Ok(count)
    }
```

A draw list then names a frame: `hud.image(&engine.managers.images, "space", Some("playerShip1_blue.png"), ..)`. The atlas can also go to `atlas.add_to_library(..)`, or, for tile frames, `atlas.add_to_registry(&mut engine.managers.tilesheets, ..)`. Prefer atlases - one texture, many frames - over one texture per picture. Pictures can also be made in code and registered with `register_rgba`, as GameEngineDemo's coordinate-system test makes its shape sheet.

A game draws nothing on the GPU itself unless it adds a layer of its own (`under` / `over` on `GameCanvas`) or adopts a texture it drew (`browser::adopt_render_target(engine, gpu_texture)`, then draw it with `image_target` only). There is no 3D rendering in the engine: a game that wants a 3D scene behind its 2D play adds a Graphics layer under the engine's, with a transparent `clear_color`.

### Tiles, layers and coordinate systems

The world is a scene of tile layers: `scene.add_layer(columns, rows, tile_width, tile_height, z_order, parallax, coordinate_system)` returns a `LayerId`, and each `SceneLayerTile` has a `frame`, `visible`, `collision_type`, `tint`, `alpha`, `rotation`, an optional animator and more. Frames come from tilesheets: `engine.managers.tilesheets.add(name, texture, image_size)` and `sheet.frame(x, y)` on its default region. Layers wrap horizontally or vertically and scroll with their own parallax; every frame is drawn whole.

GameEngineDemo's Scenes page builds a far background that wraps and moves at half the camera's speed, and a ground layer with blocking tiles and a coin that only reports a touch. From [`samples/GameEngineDemo/frontend/src/games/scenes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/scenes.rs):

```rust
/// Builds the world: the two layers, the runner with its animation and gravity, the camera following it.
pub fn build_world(engine: &mut Engine, f: Frames) -> Option<World> {
    let m = &mut engine.managers;
    let scene = m.scenes.create_scene();
    let s = m.scenes.scene_mut(scene)?;
    let back = s.add_layer(20, ROWS as u32, 16.0, 16.0, -1, 0.5, CoordinateSystemType::Orthogonal);
    let ground = s.add_layer(COLUMNS as u32, ROWS as u32, 16.0, 16.0, 0, 1.0, CoordinateSystemType::Orthogonal);
    {
        let layer = m.scenes.layer_mut(back)?;
        layer.set_wrap_horizontally(true);
        for c in 0..20 {
            for r in 6..ROWS {
                layer.tile_mut(c, r)?.frame = Some(f.brick);
            }
            if c % 5 == 1 {
                layer.tile_mut(c, 2)?.frame = Some(f.cloud);
            }
        }
    }
    {
        let layer = m.scenes.layer_mut(ground)?;
        for c in 0..COLUMNS {
            for r in 10..ROWS {
                let t = layer.tile_mut(c, r)?;
                t.frame = Some(f.ground);
                t.collision_type = TileCollisionType::Blocking;
            }
        }
        for (c, r) in [(BLOCK_COLUMN, 9), (BLOCK_COLUMN, 8), (22, 9), (30, 7), (31, 7), (32, 7)] {
            let t = layer.tile_mut(c, r)?;
            t.frame = Some(f.block);
            t.collision_type = TileCollisionType::Blocking;
        }
        let coin = layer.tile_mut(9, 9)?;
        coin.frame = Some(f.coin);
        coin.collision_type = TileCollisionType::Trigger;
    }
```

`tile_mut` is bounds-checked and never wraps, so `?` on it ends the build cleanly. `try_add_layer` refuses layers above `MAX_LAYER_CELLS` (2048 x 2048); split large maps. Tiles and sprites are culled to each view.

**The seven coordinate systems** (`CoordinateSystemType`): `Orthogonal`, `IsometricRhombic` (a diamond map), `IsometricAxial`, `HexAxialFlatTop`, `HexAxialPointedTop`, `ObliqueRight` and `ObliqueLeft`. Every conversion is exact, and `grid_to_world_px` and `world_px_to_grid` are exact inverses; layers also offer `world_px_to_cell`, `cell_bounds_world_px`, `cell_center_world_px`, `adjacent_tile` and `visible_cells`. To pick the cell under the pointer, find the view with `views.view_at_screen_px(at)` and ask it `view.screen_px_to_tile_cell(layer, at)`. GameEngineDemo's coordinate-system test builds one layer per system and shows one at a time - the recipe "Use the seven coordinate systems and pick the cell under the pointer" in [BLUEPRINTS-GameGraphicsAndText.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameGraphicsAndText.md#use-the-seven-coordinate-systems-and-pick-the-cell-under-the-pointer) has it in full.

**Tiled maps** import through `TiledMap::from_bytes(&tmx, &mut |source| Ok(tsx_bytes))` (external tile sets are asked for through the closure) and `map.import_into_managers(..)`, which returns the layers, tilesheets, object groups, image layers, map size and warnings. Object groups are data - nothing is spawned; the game reads its spawn points. Every orientation, finite and infinite maps, and CSV, base64 and XML layer data are read, with base64 data uncompressed or compressed with zlib, gzip or zstd; compressed data must come to exactly four bytes a cell, or it is refused as a format error. A layer's `collision` property gives the cells' collision types. GameEngineDemo's Maps page loads a Tiled map behind a loading screen and plays it as a platformer level. Tilesheet definitions can also be read, validated and written in the `.gts` JSON form (`tilesheet::gts`).

### Sprites, animation, movement and collisions

`engine.managers.sprites.create_sprite(layer, frame, Some("name"), collision_profile)` makes a sprite on a layer, sized to the layer's tile size, with the "Actor" collision profile by default. **A sprite's position is in grid cells of its layer** (`set_position(grid)`), standing on the bottom center of its cell by default; render size, nudges and collision boxes are pixels. Animation is a `FrameSequence` in a `Cycle` (with a throttle in seconds per frame) on an `Animator`. Movement is `sprite.movement`, in the mover's grid cells and seconds: velocity, acceleration, damping, a maximum speed, scripted moves with easing (`move_to`, `move_by`), and following a point or another sprite.

GameEngineDemo's runner gets an animated walk cycle, a collision type and gravity. From [`samples/GameEngineDemo/frontend/src/games/scenes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/scenes.rs):

```rust
    let runner = m.sprites.create_sprite(ground, f.run[0], Some("runner"), None).ok()?;
    {
        let p = m.sprites.get_mut(runner)?;
        p.set_position(Vector2::new(START.0, START.1)).ok()?;
        p.set_collision_type(TileCollisionType::Blocking);
        p.movement.set_acceleration(Vector2::new(0.0, 30.0));
        let sequence = FrameSequence::from_frames(f.run, CycleType::Repeating);
        let mut animator = Animator::with_cycle(Cycle::new(sequence, 0.12, "run"));
        animator.start_animation();
        p.animator = Some(animator);
    }
```

**Collisions run automatically** once per fixed step, per layer, after movement. A movable solid collider overlapping another solid one is pushed back out of the side it came in by, and its velocity on that axis is canceled, so it slides; a mover faster than half its size per step is swept in sub-steps; a non-solid overlap (`TileCollisionType::Trigger`) is reported and nothing moves. **A sprite collides only once it has a collision type** - the default is `None`. The contacts are a queue: drain `collisions.take_contacts()` every step. GameEngineDemo's platformer takes a coin off the map when the runner touches it. From [`samples/GameEngineDemo/frontend/src/games/platformer.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/platformer.rs):

```rust
        // Coins: a trigger contact with a coin tile takes it off the map (water is a trigger too: it does nothing).
        for contact in engine.managers.collisions.take_contacts() {
            if contact.kind != ContactKind::Trigger {
                continue;
            }
            if let ColliderOwner::Tile(tile) = contact.second {
                let coin = engine.managers.scenes.layer(tile.layer).and_then(|l| l.tile(tile.column, tile.row)).is_some_and(|t| t.frame.is_some_and(|f| (f.x, f.y) == (2, 1)));
                if !coin {
                    continue;
                }
                if let Some(t) = engine.managers.scenes.layer_mut(tile.layer).and_then(|l| l.tile_mut(tile.column, tile.row)) {
                    if t.frame.is_some() {
                        t.frame = None;
                        t.collision_type = TileCollisionType::None;
                        self.coins += 1;
                    }
                }
            }
        }
```

Clearing `collision_type` matters: a tile with no frame that is still a trigger keeps reporting. A move longer than `teleport_distance_px` (512) is a teleport, resolved where it lands; a sprite placed somewhere new **on purpose** closer than that - a respawn, a door, a restored save - needs `collisions.forget_motion(ColliderOwner::Sprite(id))` after placing it, or the sweep stops it at the first wall on the way. `layer.set_show_collision_boxes(true)` draws the boxes while debugging.

### Cameras and split views

`engine.managers.views` starts with one full view laid out on the render size (`first_view()`). A view pairs a viewport - a screen rectangle in playfield pixels and a zoom, limited to 0.1 to 8 by default - with a camera, the world point at the view's top-left. The camera can follow a sprite or a point (`follow_centered`, with an optional smoothing rate and a dead zone), pan, snap, and stay inside world bounds. GameEngineDemo's camera follows the runner inside the world. From [`scenes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/scenes.rs):

```rust
    let view = m.views.first_view()?;
    let camera = m.views.view_mut(view)?.camera_mut();
    camera.set_world_bounds_px(Some(RectangleF::new(0.0, 0.0, COLUMNS as f32 * 16.0, ROWS as f32 * 16.0)));
    camera.follow_centered(FollowTarget::Sprite(runner), None, true);
    Some(World { back, ground, runner, view })
}
```

Zoom is the viewport's: `viewport().zoom()`, `snap_zoom(z)`, or `zoom_to` for a smooth change. **Split views**: `views.configure_vertical_split(left_zoom, right_zoom)` returns two view ids whose cameras follow or snap on their own, and `configure_single_full_view(zoom, z)` joins them again (with a new view id - keep the game's copy up to date). From the same file:

```rust
    /// Splits the view in two (the left follows the runner, the right looks at the world's start zoomed 2x), or
    /// joins it again.
    pub fn toggle_split(&mut self, engine: &mut Engine) {
        let Some(world) = self.world else { return };
        let views = &mut engine.managers.views;
        if self.split.take().is_some() {
            let view = views.configure_single_full_view(1.0, 0);
            if let Some(v) = views.view_mut(view) {
                v.camera_mut().follow_centered(FollowTarget::Sprite(world.runner), None, true);
            }
            self.world = Some(World { view, ..world });
        } else {
            let (left, right) = views.configure_vertical_split(1.0, 2.0);
            if let Some(v) = views.view_mut(left) {
                v.camera_mut().follow_centered(FollowTarget::Sprite(world.runner), None, true);
            }
            if let Some(v) = views.view_mut(right) {
                v.camera_mut().snap_to(Vector2::ZERO);
            }
            self.split = Some((left, right));
            self.world = Some(World { view: left, ..world });
        }
    }
```

The engine lays the full and split views out again when the render size changes. `add_view(rect, zoom, z, bounds)` adds a view kept where it is placed, such as a minimap. Views convert between screen and world: `screen_px_to_world_px(layer, p)`, `world_px_to_screen_px`, `screen_px_to_grid`, `screen_rect_to_world_rect`, and `zoom_around_screen_point`.

### Text

Text comes **from font bytes only**: `host.fonts().add_font("ui", ttf_bytes)` adds a font under a key, and text commands name the key (`FontKey::new("ui")`). There is no system font and no fallback font, and the engine ships none. An application may supply and use its own fonts - that is intended and supported - while the libraries themselves use only fonts that ship in a CodeBrix.* NuGet package. A missing glyph draws the font's `.notdef` and is warned once per font and character; text drawn before its font is added draws nothing and is warned once, so **add fonts before drawing text** and show the canvas after the font is in.

GoddessTempleDiscovery adds three faces of a font from a CodeBrix font package, and reads the same bytes as glyph outlines for the text it sets as vector paths on its cards. From [`samples/GoddessTempleDiscovery/frontend/src/assets.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/frontend/src/assets.rs):

```rust
    let (regular_bytes, regular) = font(files::MERRIWEATHER_REGULAR).await?;
    let (bold_bytes, bold) = font(files::MERRIWEATHER_BOLD).await?;
    let (italic_bytes, italic) = font(files::MERRIWEATHER_ITALIC).await?;
    let fonts_api = host.fonts();
    for (face, bytes) in [(Face::Regular, regular_bytes), (Face::Bold, bold_bytes), (Face::Italic, italic_bytes)] {
        fonts_api.add_font(face.key(), bytes).map_err(|e| e.to_string())?;
    }
```

`list.text(..)` draws one line, placed by the middle of the line. `list.text_box(text, left, top, width, &font, size, color, TextBoxOptions { .. })` draws a **paragraph** whose box has its **top-left corner** at `(left, top)`: lines break at `\n` and wrap after spaces, measured in the real font, and each line is set left (the default for a box), center or right; `max_lines` and `max_height` cut the rest; `shrink_to_fit: Some(min_size)` makes the text as large as it can be, up to `size`, so all of it fits. GameEngineDemo's Drawing page sets one paragraph in each alignment and a label that shrinks to fit. From [`samples/GameEngineDemo/frontend/src/games/drawing.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/drawing.rs):

```rust
/// The options of the paragraph box of one alignment.
pub fn box_options(align: TextAlign) -> TextBoxOptions {
    TextBoxOptions { align, ..TextBoxOptions::default() }
}

/// The options of the shrink-to-fit label.
pub fn label_options() -> TextBoxOptions {
    TextBoxOptions { align: TextAlign::Center, max_lines: Some(1), shrink_to_fit: Some(LABEL_MIN_SIZE), ..TextBoxOptions::default() }
}
```

```rust
        // Text boxes: the same paragraph in each alignment (the box outlined), and a label shrunk to fit.
        for (align, x) in BOXES {
            l.rectangle(x + BOX_WIDTH / 2.0, BOX_TOP + 18.0, BOX_WIDTH + 2.0, 38.0, Color::rgb(28, 40, 72), RectangleOptions { stroke: Color::rgb(90, 110, 160), stroke_width: 1.0, ..RectangleOptions::default() });
            l.text_box(PARAGRAPH, x, BOX_TOP, BOX_WIDTH, &ui, PARAGRAPH_SIZE, Color::WHITE, box_options(align));
        }
        let (lx, ly, lw) = LABEL_BOX;
        l.rectangle(lx + lw / 2.0, ly + 9.0, lw + 2.0, 20.0, Color::rgb(28, 40, 72), RectangleOptions { stroke: Color::rgb(90, 110, 160), stroke_width: 1.0, ..RectangleOptions::default() });
        l.text_box(LABEL, lx, ly, lw, &ui, LABEL_SIZE, Color::rgb(255, 220, 120), label_options());
```

To know the result before drawing - the lines, the height, bounds for a hit region - lay the same box out with `host.fonts().layout_box(&font, size, text, width, &options)`; it is the function the renderer calls, cached, and reports `lines`, `size` (after shrinking), `height`, `fits`, `truncated`, `missing` (characters the font lacks) and `bounds(left, top)`. The limits: breaks at spaces only (set `break_anywhere: true` for Chinese, Japanese, Thai and other scripts written without spaces), no hyphenation, no full justification, mixed-direction text on one line is not reordered, and a word wider than the box is broken inside itself. Text is cached per font, size and string, so many different strings each frame - a running timer with decimals - fill the glyph atlas faster than a few fixed labels.

### Particles

The engine's particles are CPU particles drawn through draw lists, on a surface attached to a layer, a view, or free (drawn by the game). Each surface has its own seeded generator, so a seeded surface replays exactly, and particles freeze with a pause. A particle's size is its **diameter**; set `max_particles`, because CPU particles cost per particle. GameEngineDemo's Effects page makes a fountain on the ground layer, then bursts sparks where the player clicks. From [`samples/GameEngineDemo/frontend/src/games/effects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/effects.rs):

```rust
        let surface = m.particles.create_surface(ParticleSurfaceMode::Layer(world.ground), RectangleF::new(0.0, 0.0, 960.0, 192.0), Some("fountain"), 600);
        if let Some(s) = m.particles.surface_mut(surface) {
            s.random = SeededRandom::new(11);
            s.add_emitter(ParticleEmitter {
                position: Vector2::new(200.0, 158.0),
                emit_rate: 60.0,
                life_range: (0.6, 1.2),
                velocity_range_x: (-25.0, 25.0),
                velocity_range_y: (-110.0, -70.0),
                size_range: (1.5, 3.0),
                gravity_y: 120.0,
                color: Color::rgb(120, 200, 255),
                end_color: Some(Color::rgb(255, 255, 255)),
                alpha_end: 0.0,
                ..ParticleEmitter::default()
            });
        }
```

```rust
            for event in engine.input.mouse.events().to_vec() {
                if event.kind == MouseEventKind::ButtonPressed(MouseButton::Left) {
                    if let (Some(s), Some(at)) = (self.surface, at) {
                        let mut burst = ParticleEmitter { position: at, life_range: (0.4, 0.9), speed_range: Some((40.0, 120.0)), angle_range_degrees: (0.0, 360.0), size_range: (1.5, 3.5), color: Color::rgb(255, 210, 80), end_color: Some(Color::rgb(255, 60, 30)), alpha_end: 0.0, ..ParticleEmitter::default() };
                        self.burst += engine.managers.particles.burst(s, &mut burst, 80);
                    }
                }
            }
```

Notice that `at` is the mouse position turned into world pixels through the view (`screen_px_to_world_px`). Set the emitter and surface fields you need rather than relying on their default values. For very many particles, the Graphics package's GPU particle system is there as a layer of the game's own.

### Lighting

Lights add glow; darkness overlays take light away and are punched through by reveal sources. `lighting.add_radial_light(color, layer, center, radius, name)` adds a light (`light_mut(id)` sets intensity, falloff and `flicker_enabled`, and `move_to` moves it); `add_view_darkness(view, layer, name)` darkens a view - fog of war, player vision - and `add_layer_darkness(layer, bounds, name)` darkens a room; `track_light(darkness, light, TrackOptions::default())` makes the hole move with the glow. GameEngineDemo's torch follows the mouse through a night over the view. From [`effects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/effects.rs):

```rust
        g.torch = Some(m.lighting.add_radial_light(Color::rgb(255, 200, 130), world.ground, Vector2::new(120.0, 120.0), 50.0, Some("torch")));
        if let Some(t) = g.torch.and_then(|t| m.lighting.light_mut(t)) {
            t.flicker_enabled = true;
        }
```

```rust
    /// Switches the darkness over the view (revealed around the torch).
    pub fn toggle_darkness(&mut self, engine: &mut Engine) {
        let Some(world) = self.world else { return };
        let m = &mut engine.managers;
        if let Some(d) = self.darkness.take() {
            m.lighting.remove_darkness(d);
        } else {
            let d = m.lighting.add_view_darkness(world.view, world.ground, Some("night"));
            if let Some(t) = self.torch {
                let _ = m.lighting.track_light(d, t, TrackOptions::default());
            }
            self.darkness = Some(d);
        }
    }
```

Overlays are composited through render targets with the Multiply blend.

### Display effects, splash overlays, health bars and timers

**Display effects** change presentation only, never the world, and freeze with a pause: `effects.run(EffectTarget::View(view) | Layer(layer), DisplayEffect::..)` returns an `EffectId`. There are fades, slides, fills and erases in a direction, and zooms and an earthquake (views only), most with an easing form. From [`effects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/effects.rs):

```rust
/// A display effect by its name (1 second each; the zoom to 2x).
pub fn effect_named(name: &str) -> Option<DisplayEffect> {
    Some(match name {
        "fade out" => DisplayEffect::fade_out(1.0),
        "fade in" => DisplayEffect::fade_in(1.0),
        "slide in" => DisplayEffect::slide_in(EffectDirection::FromLeftToRight, 1.0),
        "slide out" => DisplayEffect::slide_out(EffectDirection::FromLeftToRight, 1.0),
        "fill" => DisplayEffect::fill(EffectDirection::FromLeftToRight, 1.0),
        "erase" => DisplayEffect::erase(EffectDirection::FromLeftToRight, 1.0),
        "zoom in" => DisplayEffect::zoom_in(2.0, 1.0),
        "zoom out" => DisplayEffect::zoom_out(2.0, 1.0),
        "earthquake" => DisplayEffect::earthquake(1.0),
        _ => return None,
    })
}
```

One effect runs per target per channel: a second replaces the first, carrying on from its value, and what a finished effect leaves stays - a faded-out view stays transparent until faded in or reset (`cancel`, `cancel_all`, `reset_target`).

**Components**: a `SplashOverlay` on a view shows a picture with a fade in, a hold and a fade out (its `SplashHolding` event is the moment to load content behind it), and a `HealthBar` follows a sprite, a point or a provider of the game's own (`health_bar_mut(id).set_value(v)`).

**Timers** run in simulated time and stop with a pause: `timers.add(Some(name), TimerType::PreCycle | PostCycle, TimerCycles::Once | Repeating, seconds)`, then drain `take_ticks()` each step. From [`effects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/effects.rs):

```rust
        g.repeating = m.timers.add(Some("drain"), TimerType::PreCycle, TimerCycles::Repeating, 0.25).ok();
        let _ = m.timers.add(Some("once"), TimerType::PostCycle, TimerCycles::Once, 1.0);
```

```rust
        for tick in engine.managers.timers.take_ticks() {
            match tick.name.as_deref() {
                Some("drain") => {
                    self.ticks += 1;
                    if let Some(bar) = self.bar.and_then(|b| engine.managers.components.health_bar_mut(b)) {
                        let v = bar.value();
                        bar.set_value(if v <= 5.0 { 100.0 } else { v - 5.0 });
                    }
                }
                Some("once") => self.once_ticks += 1,
                _ => {}
            }
        }
```

Repeats keep their schedule; after a stall a timer ticks once and counts the missed ones (`tick.missed`). With `run_world_while_waiting`, timers already run on the opening screen, so start time-limited things in `on_started`.

### Drawing every pixel yourself

A game that renders whole frames into a byte buffer at its own tic rate - a retro game, an emulator - uses the pixel-frame presenter. The render resolution is the frame size and the fixed step runs at the tic rate; each step builds a frame (RGBA8888, BGRA8888, or Indexed8 with a palette; top-down or bottom-up) and calls `present_frame(&bytes)`; in `on_render` a `PixelFrameHost` uploads the newest frame into a texture and draws it. From GameEngineDemo's [`frontend/src/games/pixel_frames.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/pixel_frames.rs):

```rust
/// The engine's configuration: the render resolution IS the frame's size; the fixed step at the tic rate.
pub fn configuration() -> EngineConfiguration {
    EngineConfiguration { render_resolution: RenderResolution::Fixed { width: FRAME_W, height: FRAME_H }, scaling_filter: RenderScalingFilter::NearestNeighbor, fixed_update_rate: TIC_RATE, wait_for_start_action: false, clear_color: Color::BLACK, ..EngineConfiguration::default() }
}
```

```rust
impl PixelGame {
    fn configure(&mut self) {
        let format = if self.rgba { PixelFrameFormat::Rgba8888 } else { PixelFrameFormat::Indexed8 };
        let _ = self.presenter.configure(FRAME_W, FRAME_H, format, FrameOrientation::Identity, PixelFrameScaleMode::Fit, RenderScalingFilter::NearestNeighbor);
        self.palette();
    }
```

```rust
        // One frame per tic (the fixed step runs at the tic rate).
        self.tic += 1;
        let mut frame = Vec::with_capacity((FRAME_W * FRAME_H * if self.rgba { 4 } else { 1 }) as usize);
        for y in 0..FRAME_H {
            for x in 0..FRAME_W {
                let i = self.plasma(x, y).wrapping_add((self.tic * 2) as u8);
                if self.rgba {
                    let c = self.presenter.palette()[i as usize];
                    frame.extend_from_slice(&[c.r, c.g, c.b, 255]);
                } else {
                    frame.push(i);
                }
            }
        }
        if self.presenter.present_frame(&frame).is_ok() {
            self.frames_presented += 1;
        }
```

The latest presented frame wins. `FixedRateGameLoop::new(tics_per_second)` is there for a game that counts its tics itself.

### Sound effects

The host makes - or takes - the page's **one** audio engine, and hands one sound output to both the engine's sound facade and its music director. The engine never loads or fetches a sound: the page loads the bytes into the audio engine under a name, the game registers that name with the facade under a key, and then plays by key.

An application with several game pages makes the audio engine once, without starting it, and gives every host `HostAudio::Use(..)`; the first game's start action starts it inside the click, and every later game plays at once. From GameEngineDemo's [`frontend/src/demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/demo.rs):

```rust
    /// The application's shared state (the audio engine made here; it starts at a game's start action).
    pub fn new() -> Demo {
        let options = EngineOptions { start_on_first_action: false, ..EngineOptions::default() };
        let audio = match AudioEngine::new(options) {
            Ok(a) => Some(a),
            Err(e) => {
                crate::web::console_log(&format!("no audio: {e}"));
                None
            }
        };
        Demo { audio, cache: Rc::default(), loaded_sounds: Rc::default(), sizes: Rc::default() }
    }

    /// The options of a page's game host: the shared audio engine (or none).
    pub fn host_options(&self) -> GameHostOptions {
        // The engine's log goes to the console through the application's own sink (`install_log`), which also keeps
        // the lines for the self-test: the host must not replace it with its plain console sink.
        GameHostOptions { audio: self.audio.clone().map(HostAudio::Use).unwrap_or(HostAudio::Off), console_log: false, ..GameHostOptions::default() }
    }
```

Loading a sound does not need the audio engine to be started: the pages load while the game waits for its start action, and the sound plays from the first click on. The same file decodes into the audio engine once and registers with each host's facade:

```rust
    /// Loads a sound file into the audio engine under `key` (once) and registers it with the host's sound facade.
    pub async fn add_sound(&self, host: &GameHost, key: &str, file: &str) -> Result<(), String> {
        let Some(audio) = self.audio.clone() else { return Err("no audio".to_string()) };
        if !self.loaded_sounds.borrow().contains(key) {
            let bytes = self.file(file).await?;
            audio.load_sound(key, &bytes, Default::default()).await.map_err(|e| format!("{file}: {e}"))?;
            self.loaded_sounds.borrow_mut().insert(key.to_string());
        }
        host.with_engine(|e| e.managers.audio.register_sound(key, key)).ok_or("the game host is busy")?;
        Ok(())
    }
```

Per-effect settings come from `register_sound_with(key, SoundEffect::new(name).on_bus(..).with_volume(..).with_max_copies(..))`. Then play with `audio.try_play_sfx(key, volume, pan, priority) -> bool`, or `play_sfx(key, &SfxPlayOptions { .. }) -> Option<SoundInstanceId>` for looping and other options; `stop_sfx(id, fade)` and `stop_all_sfx()` stop them.

**The voice pool** plays at most `max_voices` effects at once (32 by default) and `max_copies` of one key; when it is full, `cull_policy` decides who gives way - `CullPolicy::CullOldest` (the default), `CullLowestPriority` or `RejectNew`. The priority is the engine's own; BrixInvaders sets `CullLowestPriority` so every cue in its sound table carries a priority.

**Buses** are the audio engine's groups: `Bus::Master | Music | Effects | Custom(name)`, with `set_bus_volume(&bus, v)` for the player's sliders, `set_bus_muted`, `fade_bus` and `mixer()` to read them back. What a listener hears is the product: an effect at 0.6 on the effects bus at 0.5 is heard at 0.3. An engine pause does not silence sound effects; duck or pause the music, or pause the audio engine.

### Music

Music is **streamed**: an Ogg/Vorbis track is read in bounded ranges as it plays, through two closures the application writes over its generated client - the engine never fetches. GameEngineDemo's stream source turns the engine's inclusive byte range into the client's range and wraps a download for the stream helper. From [`samples/GameEngineDemo/frontend/src/files.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/files.rs), with its counting lines trimmed:

```rust
/// The engine's inclusive byte range as the client's.
fn client_range(range: StreamByteRange) -> ByteRange {
    match range {
        StreamByteRange::From { start } => ByteRange::From { start },
        StreamByteRange::FromTo { start, end } => ByteRange::Span { start, length: end.saturating_sub(start) + 1 },
        StreamByteRange::Last { length } => ByteRange::Last { length },
    }
}

/// A download as the engine's stream helper reads it: its ETag and the next piece each time it is asked.
fn download(name: &'static str, stream: ByteStream) -> StreamDownload {
    let etag = stream.etag().map(str::to_string);
    let body = Rc::new(RefCell::new(Some(stream)));
    StreamDownload {
        etag,
        next_chunk: Box::new(move || {
            let body = body.clone();
            Box::pin(async move {
                let taken = body.borrow_mut().take();
                let mut stream = taken?;
                let piece = stream.next().await;
                *body.borrow_mut() = Some(stream);
                piece.map(|p| p.map_err(|e| e.message()))
            })
        }),
    }
}

/// The STREAM SOURCE of a music file of the file source: seekable (every file of a source answers ranges), of the
/// size the source's list gives, read with the generated `range` and `stream_from` functions.
pub fn music_source(name: &'static str, size: u64) -> StreamSource {
    StreamSource::new(
        StreamFile::Seekable { size },
        move |range| async move {
            let part = game_engine_demo::range(name, client_range(range)).await.map_err(|e| e.message())?;
            Ok(RangeReply { start: part.start, bytes: part.bytes, total_size: Some(part.total_size), etag: part.etag })
        },
        move |offset| async move {
            let stream = if offset == 0 { game_engine_demo::stream(name).await } else { game_engine_demo::stream_from(name, offset).await };
            stream.map(|s| download(name, s)).map_err(|e| e.message())
        },
    )
}
```

Notice the `+ 1`: the engine's `StreamByteRange::FromTo` is **inclusive**, and the file source's client takes a start and a length. The source is registered with the host's sound bridge under a stream name - `host.audio()?.register_stream("theme", source)` - and the music director plays tracks by that name. A stream whose server keeps failing is not opened again at once (one second, two, four, up to thirty).

**The music director** is `engine.managers.music`. A `MusicTrack::stream(key, stream_name)` plays a registered stream (or `MusicTrack::sound(..)` a loaded sound); `with_looping`, `with_volume` and `with_timeline(MusicTimeline::new(bpm, beats_per_bar)?.with_marker(..))` give it a beat grid. Transitions can be quantized to the next beat or bar of the playing track, landing on the boundary at its exact output time. From GameEngineDemo's [`frontend/src/games/audio_mix.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/audio_mix.rs):

```rust
/// Track A, with a beat grid (120 bpm, 4 beats a bar) and a marker, looping.
pub fn track_a() -> MusicTrack {
    let grid = MusicTimeline::new(120.0, 4.0).map(|t| t.with_marker("chorus", 20.0)).ok();
    let mut t = MusicTrack::stream("track-a", STREAM_A).with_looping(true);
    if let Some(grid) = grid {
        t = t.with_timeline(grid);
    }
    t
}
```

```rust
    /// Plays track A (fading in over 0.5 s).
    pub fn play_a(e: &mut Engine) -> bool {
        e.managers.music.play(track_a(), 0.5, MusicTransitionQuantize::Immediate).is_ok()
    }

    /// Cross-fades to track B over `seconds`, at once or on the next bar of A's grid.
    pub fn crossfade_b(e: &mut Engine, seconds: f64, quantize: MusicTransitionQuantize) -> bool {
        e.managers.music.crossfade_to(track_b(), seconds, quantize).is_ok()
    }
```

```rust
    /// A timed duck: down to 0.25 over 0.1 s, held 1 s, back over 0.3 s.
    pub fn duck(e: &mut Engine) {
        e.managers.music.duck(0.25, 0.1, 1.0, 0.3);
    }

    /// A stinger over the music, ducking it.
    pub fn stinger(e: &mut Engine) -> bool {
        e.managers.music.play_stinger(UP, 1.0, true)
    }
```

The rest of the director: `stop(fade, quantize)`, `pause()` and `resume()` (a music pause holds the stream where it is and resumes from the same sample), `seek(seconds)` and `position()`, `jump_to_marker(name)`, `push_duck(depth, attack, release)` (a duck you release yourself with `release_duck`; ducks are counted and the deepest wins), **stems** started on one timeline time (`MusicStemSet`, `fade_stem_to(stem, volume, seconds)`), **playlists** (`play_playlist(MusicPlaylist::with_tracks([..]).with_repeat(..), crossfade)`, `next`, `previous`), and `take_events()`. The director keeps running while the engine is paused - do not update it yourself. BrixInvaders keeps every game moment's music in one table and turns musical moments into cross-fades, stingers and ducks over the director; the recipes are in [BLUEPRINTS-GameSoundAndMusic.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameSoundAndMusic.md). The engine has no MIDI, no synthesis and no generated music: music is recorded files.

### Settings, high scores and local storage

**The engine stores nothing** - no settings, no scores, no saved games. The usual home for settings and high scores is the browser's local storage, and the samples reach it through a seam the browser-free game crate declares, so the game runs - and is tested - with any store, including none. From BrixInvaders' [`frontend/crates/brixinvaders-game/src/persistence.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/persistence.rs):

```rust
/// THE SEAM to a key / value store (the browser's local storage in the sample).
pub trait GameStorage {
    /// The stored text of a key, or `None` (nothing stored, or the store cannot be read).
    fn read(&self, key: &str) -> Option<String>;

    /// Stores the text of a key; `false` when the store refused (full, blocked, unavailable).
    fn write(&mut self, key: &str, value: &str) -> bool;
}

/// A store that is never there: reads give nothing, writes fail. The game must (and does) run
/// with it.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub struct NoStorage;

impl GameStorage for NoStorage {
    fn read(&self, _key: &str) -> Option<String> {
        None
    }

    fn write(&mut self, _key: &str, _value: &str) -> bool {
        false
    }
}
```

The game turns everything into `(key, text)` pairs and reads them back with defaults for anything missing or unreadable. The frontend implements the trait over `web-sys`'s `Storage` - with the `Storage` and `Window` features - reaching local storage afresh at every access, because a browser can refuse it (a private window, blocked site data, a full quota) and reaching it then throws. From BrixInvaders' [`frontend/src/storage.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/src/storage.rs):

```rust
use brixinvaders_game::persistence::GameStorage;

/// The prefix of every key the game stores.
pub const KEY_PREFIX: &str = "BrixInvaders.";

/// The browser's local storage, reached afresh at every access.
#[derive(Clone, Copy, Debug, Default)]
pub struct LocalStorage;

impl LocalStorage {
    /// The page's local storage, or None when the browser refuses it (the call throws or answers null).
    fn storage() -> Option<web_sys::Storage> {
        web_sys::window()?.local_storage().ok().flatten()
    }

    /// The stored text of a key, read straight from the browser (the self-test's check).
    pub fn raw(key: &str) -> Option<String> {
        LocalStorage::storage()?.get_item(key).ok().flatten()
    }
}

impl GameStorage for LocalStorage {
    fn read(&self, key: &str) -> Option<String> {
        LocalStorage::raw(key)
    }

    fn write(&mut self, key: &str, value: &str) -> bool {
        LocalStorage::storage().map(|s| s.set_item(key, value).is_ok()).unwrap_or(false)
    }
}
```

Notice that every access is guarded and nothing panics: a refused read is "nothing stored", a refused write is `false`, and the game starts from its defaults and says so once in its log. One key prefix for the whole game makes "clear everything of this game" a short loop - the self-test uses it to start from an empty store. The page hands a boxed `LocalStorage` to the game as it makes it (see `make_host` above). The engine's own `json` module reads and writes JSON, so ranked high-score tables and lists of records can be stored as JSON text with no JSON crate.

### Saving a running game

The engine has no save or load and no serialize-the-engine helper - and nothing stands in the way of a save of your own: **every piece of engine state is readable and settable through the public API**. A game saves the state it needs into plain data of its own and restores it into a world built again the same way. Assets are never part of a save; load them as at first. The pattern:

1. Build the world with the same calls in the same order, so the ids come out the same (or put saved ids back with the `insert_*_at` setters).
2. Read what you need: sprite positions, velocities and scripts, animator frames, layer tiles, camera positions and zooms, timers, value bags, the music's track, position and ducks.
3. Restore through the setters, call `collisions.forget_motion(..)` for every sprite you placed, and for music `play(..)` then `seek(..)`.

GameEngineDemo's Save page reads the Scenes world into a `SavedWorld` struct of plain values and restores it into a fresh engine. From [`samples/GameEngineDemo/frontend/src/games/save_restore.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/games/save_restore.rs):

```rust
/// Makes a FRESH game over a fresh engine and puts the saved state back (public setters only). The world is built
/// the same way as at first (the assets are not part of a save: the game loads them again), then every saved value
/// is set.
pub fn restore(engine: &mut Engine, saved: &SavedWorld) -> ScenesGame {
    let mut game = ScenesGame::default();
    let Some(frames) = scenes::load_sheet(engine) else { return game };
    let Some(world) = scenes::build_world(engine, frames) else { return game };
    add_extras(engine);
    apply(engine, world, saved);
    game.world = Some(world);
    game.jumps = saved.counters.0;
    game.coins = saved.counters.1;
    game
}
```

```rust
    if let Some(s) = m.sprites.get_mut(world.runner) {
        let _ = s.set_position(saved.position);
        s.movement.set_velocity(saved.velocity);
        s.movement.set_acceleration(saved.acceleration);
        s.set_frame(saved.frame);
        if let Some(a) = s.animator.as_mut() {
            a.set_frame_index(saved.animation.0);
            a.set_elapsed_in_frame(saved.animation.1);
        }
    }
    m.collisions.forget_motion(codebrix_gameengine::collision::ColliderOwner::Sprite(world.runner));
    if let Some(v) = m.views.view_mut(world.view) {
        v.camera_mut().set_position_px(saved.camera.0);
        v.viewport_mut().snap_zoom(saved.camera.1);
    }
    if let (Some((elapsed, ticks)), Some(id)) = (saved.timer, m.timers.find("drain")) {
        if let Some(t) = m.timers.timer_mut(id) {
            t.elapsed_seconds = elapsed;
            t.tick_count = ticks;
        }
    }
    m.values.set(&best_key(), saved.best);
    engine.set_time(saved.time);
}
```

The page then makes a fresh host over the restore with `GameHost::with_game_factory`, reads the restored game back and compares it with the save, calls `host.start_now()` (the player had started before), and shows the new host in a re-keyed canvas. A saved game lives in local storage, or with a backend API of the application's own - a generated client call that posts the text. A game whose play must replay keeps its seeded generators' state in the save too.

### Asset loading with progress

A game with dozens of files keeps **one asset manifest** in the browser-free game crate - `const` arrays of keys and paths for atlases, pictures, fonts, sounds and music - so the loader, the painters, the sound table and the backend can never disagree about a name; tests on both sides hold the backend's folder to it. The engine's `AssetLoader` downloads the files a few at a time (at most `max_in_flight`, six by default) with progress, through a fetch closure over the generated client. The shape, from the AGENT-README:

```rust
      let loader = Rc::new(RefCell::new(loader));
      let fetch = asset_fetch(|request| async move { generated_bytes(&request.key).await });
      let done = load_assets(loader.clone(), fetch, |p: LoadProgress| { /* loading screen */ }).await;
      let png = loader.borrow_mut().take_bytes("tiles.png");
```

BrixInvaders asks the file source's `list` for every file's size, enqueues each manifest download with its kind and size, and reports files and bytes to the loading screen. From [`frontend/src/loading.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/src/loading.rs):

```rust
/// Loads everything into `host`, telling `progress` where it stands.
pub async fn load_all(host: GameHost, mut progress: impl FnMut(LoadStage)) -> Result<LoadSummary, String> {
    progress(LoadStage::Listing);
    let sizes = files::sizes().await?;
    let mut summary = LoadSummary::default();

    // 2. Download (the engine's loader: a few at a time, progress after each).
    let wanted = downloads();
    let loader = Rc::new(RefCell::new(AssetLoader::new()));
    let mut expected = 0u64;
    for (path, kind) in &wanted {
        let size = sizes.get(*path).copied().ok_or_else(|| format!("{path} is not served by the backend's file source"))?;
        expected += size;
        loader.borrow_mut().enqueue_sized(path, *kind, Some(size)).map_err(|e| e.to_string())?;
    }
    let fetch = asset_fetch(|request| async move { files::bytes(&request.key).await });
    let total = wanted.len();
    let done = load_assets(loader.clone(), fetch, |p| progress(LoadStage::Downloading { done: p.done + p.failed, total, bytes: p.bytes_received, expected })).await;
```

Then each kind is handed over in manifest order - fonts to the host's text facility, atlases decoded and registered, loose pictures registered, sounds decoded into the audio engine - with a short `breathe()` between heavy steps so the loading screen repaints. The music is not downloaded here: it is streamed as it plays.

The page's one signal is a `LoadStage` - listing, downloading (files and bytes), preparing (handing files to the game), ready, or failed with a message that names the file. The game area renders the loading screen, the canvas, or an alert from it. From BrixInvaders' [`frontend/src/game_page.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/src/game_page.rs):

```rust
/// The loading screen: the game's name, what is loading and how far it is.
#[component]
fn LoadingScreen(stage: LoadStage) -> Element {
    let (line, value, max) = match &stage {
        LoadStage::Listing => ("Asking for the game's files...".to_string(), 0.0, 1.0),
        LoadStage::Downloading { done, total, bytes, expected } => (
            format!("Downloading the game's files: {done} of {total} ({:.1} of {:.1} MB)", *bytes as f64 / 1_000_000.0, *expected as f64 / 1_000_000.0),
            *bytes as f64,
            (*expected).max(1) as f64,
        ),
        LoadStage::Preparing { done, total, what } => (format!("Preparing {done} of {total}: {what}"), *done as f64, (*total).max(1) as f64),
        _ => (String::new(), 1.0, 1.0),
    };
    rsx! {
        div { id: "loading", class: "flex h-full w-full flex-col items-center justify-center gap-4",
            h1 { class: "text-4xl font-semibold tracking-widest text-sky-300", "BRIXINVADERS" }
            p { class: "text-sm text-slate-300", "{line}" }
            progress { class: "h-2 w-80 accent-sky-400", value: "{value}", max: "{max}" }
```

`LoadProgress` carries `done`, `failed`, `total`, `fraction`, `bytes_received` and `bytes_expected`; the loader also offers `retry(key)`, `has_failures()` and `take_events()`. A feature can be switched on only when the backend lists its file - GoddessTempleDiscovery sets its cards' cuneiform lines only when the backend lists that font. The recipes for parallel fetches, time-budgeted work per animation frame, and a level's files behind a loading screen are in [BLUEPRINTS-SavesSettingsAndAssets.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-SavesSettingsAndAssets.md).

### File sources for game assets

A file source is a class implementing the platform's `IFileSource`: a public constructor with no parameters, a list of files (name, content type, length, strong ETag), and a readable, seekable stream per file. It may live in a plain class library that references only the platform's Core - no ASP.NET. BrixInvaders serves its files from disk, working out each file's length and ETag once, at start-up, and refusing to start when a listed file is missing. From [`backend/BrixInvaders.Assets/BrixInvadersFileSource.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/backend/BrixInvaders.Assets/BrixInvadersFileSource.cs):

```csharp
    /// <summary>Every file, in ordinal order of name.</summary>
    /// <returns>The files.</returns>
    public IReadOnlyList<FileSourceFile> ListFiles() => _files;

    /// <summary>The file of a name (exact, ordinal), or null when there is none.</summary>
    /// <param name="name">The file's name, such as <c>Music/out-of-the-flood.ogg</c>.</param>
    /// <returns>The file, or null.</returns>
    public FileSourceFile FindFile(string name)
        => name != null && _fileByName.TryGetValue(name, out var file) ? file : null;

    /// <summary>
    /// Opens a file: a read-only, seekable stream at its start, of exactly the file's
    /// <see cref="FileSourceFile.Length"/>. The caller disposes it.
    /// </summary>
    /// <param name="name">The file's name, exactly as listed.</param>
    /// <param name="cancellationToken">Cancels the opening.</param>
    /// <returns>The stream, or null when there is no such file.</returns>
    /// <exception cref="OperationCanceledException"><paramref name="cancellationToken"/> was canceled.</exception>
    public ValueTask<Stream> OpenReadAsync(string name, CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();
        if (name == null || !_pathByName.TryGetValue(name, out var path))
        {
            return new ValueTask<Stream>((Stream)null);
        }

        Stream stream = new FileStream(path, new FileStreamOptions
        {
            Mode = FileMode.Open,
            Access = FileAccess.Read,
            Share = FileShare.Read,
            Options = FileOptions.Asynchronous,
            BufferSize = 0,
        });
        return new ValueTask<Stream>(stream);
    }
```

```csharp
    private static FileSourceFile Describe(string name, string path)
    {
        using var stream = new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.Read, 1 << 16, FileOptions.SequentialScan);
        Span<byte> hash = stackalloc byte[32];
        SHA256.HashData(stream, hash);
        var etag = "\"" + Convert.ToHexStringLower(hash.Slice(0, 16)) + "\"";
        var lastModified = new DateTimeOffset(File.GetLastWriteTimeUtc(path), TimeSpan.Zero);
        return new FileSourceFile(name, ContentTypeOf(name), stream.Length, etag, lastModified);
    }
```

Notice that `OpenReadAsync` returns a seekable stream of exactly the listed length - the file-source contract - and that a `FileStream` with `BufferSize = 0` makes a range of a music track one seek. Names are exact and ordinal. The source's name, its address and its generated module all come from the type's name when the line gives none: `BrixInvadersFileSource` is served at `/api/file-sources/brix-invaders` and generates the module `brix_invaders`. Game art is usually public, so `FileSourceAccess.AllowAnonymous`; `FileSourceAccess.Authorize` restricts a source to signed-in users.

The frontend wraps the few generated calls it makes in a small `files.rs` of its own that names the fixed files with constants and turns each client error into a message that names the file. From GoddessTempleDiscovery's [`frontend/src/files.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/frontend/src/files.rs):

```rust
use crate::generated::file_sources::{cards_and_dice, goddess_temple, FileSourceEntry};

/// A CardsAndDice file's bytes by its catalog key, or the error's message.
pub async fn cards_bytes(key: String) -> Result<Vec<u8>, String> {
    cards_and_dice::bytes(&key).await.map_err(|e| format!("{key}: {}", e.message()))
}

/// A file of the game's own source.
pub async fn game_bytes(name: &str) -> Result<Vec<u8>, String> {
    goddess_temple::bytes(name).await.map_err(|e| format!("{name}: {}", e.message()))
}

/// The game source's list of files.
pub async fn game_list() -> Result<Vec<FileSourceEntry>, String> {
    goddess_temple::list().await.map_err(|e| format!("the list of the game's files: {}", e.message()))
}

/// The address of a file of the game's own source (an art picture, for an `<img>`).
pub fn game_url(name: &str) -> String {
    goddess_temple::url(name)
}
```

Nothing else in the frontend fetches; the engine and the CardsAndDice crate are handed bytes. With `options.CompressResponses = ResponseCompression.FileAnswers` in the backend's `AddPlatformBackend`, whole-file answers of compressible types (atlas XML, fonts, SVG, JSON) are compressed as they are sent; Ogg and PNG are compressed already, and a range is never compressed, so `range` and `stream_from` always count the file's own bytes. Embedded files work the same way, with content ETags - the recipes "Serve embedded files as a file source with content ETags" and "Copy a large asset folder beside the output and embed only its file list" are in [BLUEPRINTS-ApplicationAndBuild-BackendAssetsAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-BackendAssetsAndBuild.md).

### Testing games: native tests of the rules crate

Because the rules crate depends on nothing, its tests run with `cargo test` on the development machine in seconds. Keep them inside the crate (`#[cfg(test)] mod tests;` at the end of `lib.rs`, one file per area under `src/tests/`), where they can set `pub(crate)` state directly - a bolt exactly over the ship, a player made safe. Helpers step a simulation until something holds, with a step limit so a broken rule fails instead of hanging. From BrixInvaders' [`frontend/crates/brixinvaders-rules/src/tests/support.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/src/tests/support.rs):

```rust
/// Steps with `input` until `condition` holds (checked before each step); returns the steps taken.
///
/// # Panics
///
/// When the condition is not reached within `max_steps`.
pub fn step_until_with<F>(simulation: &mut GameSimulation, mut condition: F, input: GameInput, max_steps: usize) -> usize
where
    F: FnMut(&mut GameSimulation) -> bool,
{
    for i in 0..max_steps {
        if condition(simulation) {
            return i;
        }
        simulation.step(DT, input);
    }
    panic!("condition not reached within {max_steps} steps");
}
```

A test sets up a situation through crate-visible fields and checks one rule. From [`attract_pilot_tests.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/src/tests/attract_pilot_tests.rs):

```rust
#[test]
fn decide_dodges_a_bolt_falling_onto_the_ship() {
    let mut simulation = default_simulation();
    let id = simulation.next_id();
    let (x, y) = (simulation.player().x(), simulation.player().y());
    simulation.projectiles.add_enemy_bolt(id, x + 10.0, y - 150.0, 0.0, 300.0);
    assert_eq!(AttractPilot::new().decide(&simulation).move_axis(), -1.0);
}
```

### Golden seeds and state hashes

To make any unintended change to the rules - a tuning value, an event order, an extra random draw - fail a test, BrixInvaders computes a 64-bit hash over the simulation's public state (positions rounded to whole world units) and plays **golden runs**: a fixed number of steps from a fixed seed with a scripted input, compared with pinned score and hash values. Further tests run two simulations side by side and compare hashes after every step. From [`frontend/crates/brixinvaders-rules/src/tests/golden_seed_runs.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/src/tests/golden_seed_runs.rs):

```rust
use crate::{playfield, AttractPilot, Difficulty, GameInput, GameSetup, GameSimulation, StagePhase};

const STEPS: i32 = 10_000;

fn play(difficulty: Difficulty, start_sector: i32, seed: i32) -> (i64, u64, i32, i32, StagePhase) {
    let mut simulation = GameSimulation::new(GameSetup::new(difficulty, start_sector, seed, 0, 0));
    let pilot = AttractPilot::new();
    for i in 0..STEPS {
        let decided = pilot.decide(&simulation);
        let input = GameInput::new(decided.move_axis(), decided.fire(), i % 1200 == 600);
        simulation.step(playfield::FIXED_STEP, input);
        if simulation.phase() == StagePhase::SectorComplete {
            simulation.begin_next_sector().expect("the sector is complete");
        }
    }
    (simulation.score(), simulation.compute_state_hash(), simulation.sector(), simulation.wave(), simulation.phase())
}
```

```rust
#[test]
fn a_golden_run_repeats_exactly() {
    let first = play(Difficulty::Legend, 1, 42);
    let second = play(Difficulty::Legend, 1, 42);
    assert_eq!(second, first);
}
```

Notice that the scripted input is the attract-mode pilot's - the same device-free `GameInput` a player produces - plus a bomb on a timer. A simulation that can be cloned, and a random source that can be swapped, let a test go back to a saved copy and replay from it. A turn-based game pins whole games the same way: GoddessTempleDiscovery compares a game played on the animated table with a pinned golden game in its in-page self-test.

### Host tests of the whole game through the real engine

The game crate is tested on the host too, through the real `Engine`: a test rig makes the engine with the game's configuration and a canvas size, gives the sound facade and the music director a `RecordingSoundOutput` (a test double that records what would play), puts a simulated pad in, and makes the game over it with real atlas XML and dummy pixels. It then drives the engine as the browser module does: `handle_input` for events, `run_frame` with a `FrameTime` per frame, and `take_platform_requests` to see what the engine asked the page for. From BrixInvaders' [`frontend/crates/brixinvaders-game/src/full_game_tests.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/full_game_tests.rs):

```rust
    fn drain_requests(&mut self) {
        for request in self.engine.take_platform_requests() {
            match request {
                PlatformRequest::StartAudio => self.recording.set_started(true),
                PlatformRequest::OpenLink(url) => self.links.push(url),
                _ => {}
            }
        }
    }

    fn input(&mut self, event: InputEvent) {
        self.engine.handle_input(event);
        self.drain_requests();
    }

    fn run(&mut self, frames: u64) {
        for _ in 0..frames {
            self.frame += 1;
            self.recording.advance(1.0 / 60.0);
            let time = FrameTime::new(self.frame, self.frame as f64 / 60.0, if self.frame == 1 { 0.0 } else { 1.0 / 60.0 });
            self.engine.run_frame(&mut self.game, time);
            self.drain_requests();
            let output = self.engine.frame_output();
            let commands: usize = output.lists.iter().map(|l| l.snapshot.commands().len()).sum();
            assert!(commands > 0, "frame {} drew nothing", self.frame);
            assert!(commands < MAX_COMMANDS_PER_FRAME, "frame {} drew {commands} commands", self.frame);
            self.max_commands = self.max_commands.max(commands);
        }
    }
```

Such a test plays thousands of frames - start action, menus, play, the page hidden and shown, game over, high-score entry - and checks that every frame draws something, nothing grows without bound, and the right sounds, music, links and rumble were asked for. Painters are tested by reading their draw lists back: BrixInvaders checks that its start splash has its lines and a Continue hit region where the button is (`snapshot.hit_test(..)`). Input bindings are tested with simulated keys and a simulated pad on the host. From [`frontend/crates/brixinvaders-game/src/input/controls.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/input/controls.rs):

```rust
    #[test]
    fn a_tap_shorter_than_a_step_still_fires_and_confirms() {
        let (mut devices, mut map) = started(GamepadProfile::Classic);
        devices.keys(&[KeyCode::Space, KeyCode::Enter]);
        devices.none();
        devices.update(&mut map);
        assert!(read_play(&map).fire());
        assert!(read_menu(&map, false).confirm);
    }
```

"A tap shorter than a step" is the case that matters most on the web: key down and key up can both arrive between two fixed steps. The asset manifest is held to the backend's asset folder from `cargo test`, and the backend's own .NET tests - written with xUnit v3 and [SilverAssertions](../../libraries/SilverAssertions.md) - test the file sources, a stateful service with a clock moved by hand, and a validator with hostile input; the recipes are in [BLUEPRINTS-TestingGames-RulesAndBackendTests.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-RulesAndBackendTests.md).

### In-page self-tests

The proof that the whole game works in a real browser - real engine, renderer, audio engine and local storage - comes from **self-tests that run in the page**. The page reads `?selftest` from its address once; when it is there, it empties the game's storage keys before the game is made, loads as usual, then runs its checks against the live host. Each check is a `Result<String, String>`, and a report writes one `PASS name: details` or `FAIL name: details` line to the console per check and finishes with `DONE n passed, m failed` in the page's title, where a headless browser reads it. From BrixInvaders' [`frontend/src/selftest/mod.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/src/selftest/mod.rs):

```rust
/// What a check reports: Ok(details) for PASS, Err(details) for FAIL.
pub type Outcome = Result<String, String>;

/// Ok when `condition`, with `detail`; else Err with it.
pub fn verdict(condition: bool, detail: String) -> Outcome {
    if condition {
        Ok(detail)
    } else {
        Err(detail)
    }
}

/// Waits until `condition` holds (checked every 20 ms), at most `seconds`; true when it held.
pub async fn wait_for(seconds: f64, mut condition: impl FnMut() -> bool) -> bool {
    let until = web::now_ms() + seconds * 1000.0;
    while web::now_ms() < until {
        if condition() {
            return true;
        }
        web::sleep_ms(20.0).await;
    }
    condition()
}
```

```rust
impl Report {
    /// A line in the console.
    pub fn line(&mut self, text: String) {
        web::console_log(&text);
    }

    /// One check's outcome.
    pub fn check(&mut self, name: &str, outcome: Outcome) {
        match outcome {
            Ok(detail) => {
                self.passed += 1;
                self.line(format!("PASS {name}: {detail}"));
            }
            Err(detail) => {
                self.failed += 1;
                self.line(format!("FAIL {name}: {detail}"));
            }
        }
    }

    /// The summary in the title and the console.
    pub fn finish(&mut self) {
        let summary = format!("DONE {} passed, {} failed", self.passed, self.failed);
        web::set_title(&summary);
        self.line(summary);
    }
}
```

Checks read the game and the engine through `host.with_game` and `host.with_engine`, and poll with `wait_for`. What the samples' self-tests cover, and where the recipes are in [BLUEPRINTS-TestingGames-InPageSelfTests.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-InPageSelfTests.md):

| Check | How |
| --- | --- |
| The start click really started the sound | `host.stats().audio_started_in_event`, waited for, because the browser resumes the audio a moment later |
| A whole game plays | An autopilot that plays through the player's own input path, so sounds, music, scores and storage are what a player would cause |
| Real input | The page writes `ACTION` lines asking an outside driver for real clicks, keys, drags and touches at measured positions, and `MARK` lines it waits on |
| Pixels | The WebGPU canvas copied into a 2D canvas after the next frame and one pixel read, compared with the blending arithmetic in linear light |
| Gamepads | A `SimulatedGamepadSource` at the engine's seam: mapping, sticks, triggers, dead zones and rumble outcomes, with no pad attached |
| Music | The pause duck, a hidden page holding the stream where it is, and a counted stream proving it reads in parts |
| Page requests | Fullscreen refused without a user activation, and reported to the game |
| Carrying state across a reload | The counts in the address or in session storage |

A gamepad check puts the simulated source in place of the browser's and moves its axes and buttons, exactly as the engine reads `navigator.getGamepads()`:

```rust
    // ---- the gamepad, through the simulated source at the state-reading seam ----
    let pads = Rc::new(RefCell::new(SimulatedGamepadSource { rumble_supported: true, ..SimulatedGamepadSource::default() }));
    host.with_engine(|e| e.set_gamepad_source(Box::new(pads.clone())));
```

That excerpt is from GameEngineDemo's [`frontend/src/selftest/checks_input.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GameEngineDemo/frontend/src/selftest/checks_input.rs). The self-tests check state, counts, pixels and times; how anything looks or sounds is for a person to judge. Browser tests written in C# drive pages from outside with [CodeBrix.WebPlatform.PlayTest](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest); the samples use in-page self-tests instead.

### Logging

The engine logs through its `logging` module - `LogLevel` (`Trace`, `Debug`, `Information`, `Warning`, `Error`, `None`), `log`, `warn` and `warn_once` - and the host sends it to the browser console when `console_log` is on. Look at the console while developing: missing images, fonts and glyphs are warned there once. BrixInvaders keeps a bounded, prefixed game log that the console and the tests both read - one line per meaningful event ("screen: Title -> ShipSelect", "game over: ..."), the most recent lines kept in a `VecDeque`. From [`frontend/crates/brixinvaders-game/src/log.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-game/src/log.rs):

```rust
    /// Writes a line (the prefix is added).
    pub fn write(&mut self, text: impl AsRef<str>) {
        let line = format!("{PREFIX}{}", text.as_ref());
        logging::log(LogLevel::Information, &line);
        if self.lines.len() >= Self::CAPACITY {
            self.lines.pop_front();
        }
        self.lines.push_back(line);
        self.total += 1;
    }
```

The self-test reads lines by their stable text, so treat those words as an interface. An application that installs its own log sink - to keep the engine's lines for its self-test as well as print them - sets `console_log: false` in `GameHostOptions`, or the host replaces the sink with its plain console sink.

### What the engine does not do

The engine has no storage of any kind, no fetching, no configuration file and no packed assets file. It has no software render tier and no WebGL fallback - WebGPU only - and no multi-threading. It has no user-interface widgets: buttons, menus and panes are the game's own, as draw lists with hit regions or as Dioxus components over the canvas. It has no 3D rendering of its own, no font code of its own and no system or fallback font. It has no MIDI, synthesis or generated music. It has nothing for the backend, no ASP.NET and no JavaScript. Features the AGENT-README documents that no sample demonstrates - layers under or over the engine's, interpolated drawing between steps, `TrackCanvas` render sizes, plugins, value bags, scripted sprite movement, `.gts` tilesheets, JSON input profiles and rebinding, remapped non-standard pads - are listed in [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-NotYetCovered.md).

## Pitfalls

- **Referencing the package from a project other than the build program.** The `gameengine-crates/` folder is copied beside the program that references it.
- **Calling `Register()` after `MaterializeAsync`, or not at all.** The frontend's `codebrix-gameengine = ...` is then "no matching package".
- **Mixing family versions.** The pins are exact; use the WebGpu, Graphics, Audio and Core versions the package pins.
- **A canvas with no size.** The surface follows the canvas's displayed size; give `canvas_class` a CSS size.
- **Dropping the `GameHost` while its canvas shows it.** The layer holds the host weakly: nothing is drawn and its sounds stop. Keep it with `use_hook` or in application state.
- **Calling `host.with_engine` or `with_game` from inside a `Game` callback.** They answer `None` while the host is busy; use the `&mut Engine` the callback has. From a handler, retry on the next frame where the call must not be lost.
- **Not calling `map.update(&mut engine.input, step.delta_seconds)` first in every fixed step, or calling it twice.** The actions read stale or lose edges.
- **Reading the per-frame input lists in both `on_fixed_update` and `on_frame`.** Each event is counted twice; read input where the rule runs.
- **Not draining the queues.** `collisions.take_contacts()`, `timers.take_ticks()`, `sprites.take_events()`, `effects.take_events()`, `music.take_events()` and `engine.take_events()` are bounded and drop their oldest entries, so an undrained queue loses events silently.
- **Placing a sprite somewhere new on purpose without `collisions.forget_motion(ColliderOwner::Sprite(id))`.** The sweep treats it as a fast move and stops it at the first wall.
- **Expecting a sprite to collide while its collision type is `None`** (the default).
- **Expecting sound or a gamepad before the start action**, or a gamepad press to be the start action.
- **Asking for fullscreen, pointer lock or a link from a gamepad press**, or long after the action. The browser needs a click, tap or key; `on_page_request_refused` and `on_link_refused` tell the game.
- **A start gate whose hit region the opening screen never draws.** Only a key then starts the game; draw the region, with that id, every waiting frame.
- **Expecting the world to stand still on the opening screen.** With `run_world_while_waiting` timers, effects and animations run while waiting; start time-limited things in `on_started`.
- **Drawing text before its font is added.** Nothing is drawn and one warning is logged; add fonts first and show the canvas after.
- **Placing a `text_box` by the middle of its first line.** A box's point is its top-left corner; and only `text_box` wraps.
- **A `text_box` in a language written without spaces with `break_anywhere` off.** Each line becomes one word broken inside itself.
- **Layers of the game's own under the engine's while `clear_color` is opaque.** The engine's clear covers them; use `Color::TRANSPARENT`.
- **Matching `MouseEventKind`, `DrawCommand`, `PageRequest` or the engine's other non-exhaustive enums without a `_` arm.** And treat `ButtonCancelled` as a cancel, not a release.
- **Updating the music director yourself in `on_paused_frame`.** The engine keeps it running while paused; it would advance twice.
- **Forgetting to release a `push_duck` handle.** The music stays down until `clear_ducks()`.
- **Handing the stream helper's `FromTo` range to a client that takes a length without the `+ 1`.** `FromTo`'s end is inclusive.
- **A compressed Tiled layer whose data does not come to exactly its cells.** It is refused as a format error, never padded; save the map again in Tiled.
- **An unseeded random number generator for gameplay that must replay.** Use a seeded generator of the game's own and keep its state in the save.
- **A debug build for play.** A debug build is far slower in the browser; build for release (the build program's `build` without `--debug`).
- **Treating `GameEngineCrates.PackageVersion` as SemVer.** It is a date stamp.

## Related

- [CardsAndDice](CardsAndDice.md) - cards, decks, piles, dice and an animated tabletop attached to this engine, with artwork the backend serves in one line
- [WebGpu](WebGpu.md) - the GPU canvas and device the engine draws through
- [Audio](Audio.md) - the audio engine the package brings, behind the game's sound effects and music
- [CodeBrix.WebPlatform.GameEngine](../../libraries/CodeBrix.WebPlatform.GameEngine.md) - the library page: packages, the API in brief, pitfalls and license
- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - choosing among the graphics, sound, game and chart add-ins and combining them, and keeping heavy engines behind lazy loading
- [03 - Project architecture and the build program](../03-project-architecture-and-the-build-program.md) - the build program, crate bundles and the frontend's Cargo.toml
- [13 - Splitting for size and speed](../13-splitting-for-size-and-speed.md) - keeping a game out of the download of the pages that do not play it
- [07 - Files, downloads and generated documents](../07-files-downloads-and-generated-documents.md) - file sources, and the PDF a backend builds and the page downloads
- [12 - Testing your web application](../12-testing-your-web-application.md) - backend tests, native Rust tests and in-page self-tests
- [14 - Building, shrinking and deploying](../14-building-shrinking-and-deploying.md) - release builds, shrinking and size budgets
- [PlayTest](../playtest/README.md) - browser tests of a web application, written in C#
- [SilverAssertions](../../libraries/SilverAssertions.md) - the fluent assertions the samples' backend tests use
- [CodeBrix.PdfDocuments](../../libraries/CodeBrix.PdfDocuments.md) - the PDF library GoddessTempleDiscovery's backend builds its Field Journal with

## The four samples

Each sample is a whole CodeBrix.WebPlatform application - backend, build program, frontend and tests - with its own solution, and each takes the repository's packages as packages, exactly as your application does. Every one runs from its folder with `dotnet run --project build/<Sample>.BuildFrontend -- run`, and opens on a Continue screen because sound and gamepads start with the first click, tap or key.

| Sample | What it is | Best for learning |
| --- | --- | --- |
| [GameEngineDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GameEngineDemo) | The engine one feature group per page, each page a small game with a short description and live read-outs: Start, Loop, Drawing, Input, Gamepad, Sound, Scenes, Effects, Maps, pixel frames, Page services and Save; sample games (a slider puzzle, a test of all seven coordinate systems, a particle test); and a self-test page that runs every check in the browser | Any single engine feature, in the smallest code that shows it; a game page among ordinary page content; save and restore with the public API; music streamed in parts |
| [BrixInvaders](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/BrixInvaders) | A whole arcade game: waves of enemy formations, bosses, power-ups, five sectors, four difficulties and a high-score table for each; keyboard, two gamepad profiles, on-screen touch controls and rumble; streamed music; settings and high scores in local storage | How a complete real-time game is organized: the rules crate with no dependencies, the browser-free game crate, the thin frontend, the asset manifest and loading screen, golden-seed tests and a host test that plays thousands of frames |
| [GoddessTempleDiscovery](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GoddessTempleDiscovery) | An educational cards-and-dice board game for two to four archaeological expeditions at Warka, the ancient city of Uruk, through the excavation campaigns of Eanna, the precinct of Holy Inanna; every find opens as a newspaper edition, and the backend builds the whole game into a Field Journal PDF | A turn-based rules engine with legal actions and paced computer turns; a game canvas under ordinary Dioxus panes; the CardsAndDice table driven by rules events; cards composed with text as vector outlines of the game's own fonts; a backend-generated document the page downloads |
| [CardsAndDiceDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/CardsAndDiceDemo) | "The Fortune Table": seven tables - traditional, minimal and tarot playing cards, composed element cards, dice, a gallery of every artwork, and a dealer table with three players and a free board - with an unattended walkthrough | The CardsAndDice add-in end to end: the one backend line, lazy decks, textures prepared before the action, dice, inspection, reduced motion |

GoddessTempleDiscovery's README opens with a note on the cultural heritage and history of the region its game is set in; the same note is printed in every Field Journal the game writes and shown on its Credits pane. Its art is original vector work, and its fonts are a font of a CodeBrix font package and a font the sample supplies itself - as any application may.

## Documentation and source

| Document | Where |
| --- | --- |
| Complete API guide for the engine (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/AGENT-README.txt) |
| The blueprints: every recipe by topic, with code and the sample file it came from | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-Index.md) |
| Hosting a game and its loop | [BLUEPRINTS-GameHostingAndLoop.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameHostingAndLoop.md) |
| Rules crates, sessions and state | [BLUEPRINTS-GameRulesCratesAndState.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameRulesCratesAndState.md) |
| Input and controls | [BLUEPRINTS-InputAndControls.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-InputAndControls.md) |
| Graphics and text | [BLUEPRINTS-GameGraphicsAndText.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameGraphicsAndText.md) |
| Sound and music | [BLUEPRINTS-GameSoundAndMusic.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameSoundAndMusic.md) |
| Saves, settings and assets | [BLUEPRINTS-SavesSettingsAndAssets.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-SavesSettingsAndAssets.md) |
| Pages and panes around a game | [BLUEPRINTS-ApplicationAndBuild-PagesAndPanes.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-PagesAndPanes.md) |
| Testing games | [BLUEPRINTS-TestingGames-RulesAndBackendTests.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-RulesAndBackendTests.md), [BLUEPRINTS-TestingGames-InPageSelfTests.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-InPageSelfTests.md) |
| A game driven end to end through the public API | [end_to_end_tests.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/src/CodeBrix.WebPlatform.GameEngine/Rust/codebrix-gameengine/src/end_to_end_tests.rs) |
| Map of every README in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/README-INDEX.txt) |
| Tests and samples | [tests](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/tests), [samples](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples) |
| Package | [`CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever) |

The crate's doc comments are the full reference: run `cargo doc` in a materialized frontend, with `--target wasm32-unknown-unknown` to include the browser module. The package is Apache-2.0; the third-party crates it carries keep their own permissive licenses. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [CardsAndDice](CardsAndDice.md) - the next add-in: cards, decks, dice and an animated tabletop on this engine
- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - the chapter that chooses among the add-ins and combines them
- [The repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine) - source, tests, samples and the blueprint files
