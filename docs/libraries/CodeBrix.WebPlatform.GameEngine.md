<sub>[CodeBrix](../../README.md) › [Libraries](README.md) › CodeBrix.WebPlatform.GameEngine</sub>

# CodeBrix.WebPlatform.GameEngine

**CodeBrix.WebPlatform.GameEngine is a 2D and 2.5D game engine, with built-in game controller support, for the Rust-to-WebAssembly browser frontend of a CodeBrix.WebPlatform application.** A second package, CardsAndDice, adds cards, decks, piles, dice and an animated tabletop on that engine, with card and dice artwork the backend serves in one line. Each package brings its Rust crate to the frontend as a crate bundle that the application's build program registers, so the frontend still builds offline with nothing to download. This page is the catalog entry for the WebAssembly frontend add-in for CodeBrix.WebPlatform; for .NET and CodeBrix.Platform applications, the engine to use is [CodeBrix.Platform.GameEngine](CodeBrix.Platform.GameEngine.md).

| | |
| --- | --- |
| **Repository** | [ellisnet/CodeBrix.WebPlatform.GameEngine](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine) |
| **Packages** | [`CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever)<br>[`CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever) |
| **License** | Apache License 2.0; see [License](#license) |
| **Requires** | .NET 10 or later, and what every CodeBrix.WebPlatform application requires: the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for. A browser with WebGPU to play. The engine package pins `CodeBrix.WebPlatform.Core`, `CodeBrix.WebPlatform.WebGpu`, `CodeBrix.WebPlatform.WebGpu.Graphics` and `CodeBrix.WebPlatform.Audio` at exact versions; CardsAndDice pins Core, the engine package and `CodeBrix.WebPlatform.WebGpu.Animation` |
| **Use it from** | CodeBrix.WebPlatform web applications, through the [GameEngine add-in](../webplatform/add-ins/GameEngine.md) and the [CardsAndDice add-in](../webplatform/add-ins/CardsAndDice.md) |

## What it does

- Runs a game with a fixed-step game loop, pause, and a start action: the first click, tap or key starts the sound and the game controllers, as browsers require.
- Reads the keyboard by physical key, the mouse, touch with tap, swipe and pinch gestures, on-screen touch controls, and up to four game controllers with named buttons and best-effort rumble, through input actions with binding profiles.
- Draws through WebGPU with draw lists of images, texture atlases, shapes, text from font files (single lines, and paragraphs wrapped in a box with left, center or right alignment, a line limit and shrink to fit), transforms, clips, blend modes, render targets and hit regions, at a fixed render resolution, letterboxed.
- Lays out scenes, layers and tiles in seven coordinate systems - orthogonal, isometric, hexagonal and oblique - with wrapping and parallax, and views, cameras, zoom and split screens.
- Animates tilesheets (with the `.gts` definition format), sprites and frame animation, with scripted and physical movement and automatic collisions.
- Adds particles, lights and darkness, display effects (fades, slides, wipes, zooms, an earthquake), a splash overlay, health bars and timers.
- Plays sound effects through a voice pool and mixer buses, and music through a music director with cross-fades, beat- and bar-quantized transitions, ducks, stingers, stems and playlists over music streamed from the backend.
- Loads assets with progress, imports Tiled maps (with zlib, gzip and zstd compressed layer data), and offers a pixel-frame mode for games that render their own frames.
- Makes every piece of engine state readable and settable, so a game builds its own saves; the engine itself stores nothing and never fetches.
- In the CardsAndDice package: cards, decks, piles and dice decided by seeded generators; an animated tabletop with deals, flips, rolls and drag and drop; card, tarot, dice and symbol artwork served by the backend with one line; and a card composer that writes wrapped, aligned text onto cards as letter outlines in a font the game supplies.
- Hands the generated third-party notices of each package's crates to the build program, to serve with the site.

## When to use it

Reach for the engine when a CodeBrix.WebPlatform frontend is a game: an arcade game, a puzzle, a platformer on a Tiled map, a board game. Add CardsAndDice when the game is played with cards or dice. The engine builds on three other members of the family, which its package depends on and registers first: [CodeBrix.WebPlatform.WebGpu](CodeBrix.WebPlatform.WebGpu.md) for the canvas host, its frame loop and layers, text and image decoding; the Graphics package of that repository for the sprite batch every picture is drawn with; and [CodeBrix.WebPlatform.Audio](CodeBrix.WebPlatform.Audio.md) for the page's audio engine. A game names only `codebrix-gameengine`, which re-exports those crates.

What the engine does not do:

- No storage of any kind - no settings, scores or saved games - and no fetching: assets are bytes the game hands over. Browser local storage and a backend API are the usual homes for a game's saves.
- No MIDI, no synthesis and no generated music: music is recorded files, Ogg/Vorbis streamed or FLAC, WAV, MP3 and Ogg/Vorbis loaded.
- No WebGL fallback and no software render tier: WebGPU only, and a browser without it gets the "WebGPU is not available" message.
- No multi-threading: one main thread.
- No user-interface widgets beyond its on-screen touch controls, the splash overlay, health bars and debug drawing. Buttons, menus and panes are the game's own - draw lists with hit regions, or Dioxus components over the canvas.
- No 3D rendering of its own; a game adds a Graphics layer under or over the engine's.
- No font of its own and no system or fallback font: fonts come as bytes.
- No ASP.NET, nothing for the backend, and no JavaScript.

## Getting started

```bash
dotnet add package CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever
dotnet add package CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever
```

Add the packages to the application's build program - the program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend. The CardsAndDice package is also referenced by the application's backend, which serves the card and dice artwork. The package IDs carry the license suffix and the namespaces do not: `using CodeBrix.WebPlatform.GameEngine;` and `using CodeBrix.WebPlatform.GameEngine.CardsAndDice;`.

Register the crates before anything is materialized:

```csharp
using CodeBrix.WebPlatform.GameEngine;
using CodeBrix.WebPlatform.FrontendBuilder;

GameEngineCrates.Register();                // before the frontend is materialized
var frontend = new PlatformFrontend(options);
var result = await frontend.MaterializeAsync();
```

A game with cards and dice registers that package instead, and it registers the engine's crates first:

```csharp
using CodeBrix.WebPlatform.GameEngine.CardsAndDice;

CardsAndDiceCrates.Register();              // registers the engine's crates first
```

The frontend names the crate in its `Cargo.toml`, beside Dioxus at the version and with the features the platform's frontend uses:

```toml
[dependencies]
codebrix-gameengine = "<the version in the archive>"
dioxus = { version = "<the platform's>", default-features = false, features = ["minimal", "web", "mounted"] }
```

A game is a type that implements `Game`, hosted by a `GameHost` and shown by a `GameCanvas`:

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

Give the canvas a size through `canvas_class`: the surface follows the canvas's displayed size and the engine letterboxes the playfield into it.

## Key concepts

### Crate bundles the build program registers

`GameEngineCrates.Register()` registers the Graphics package's bundle (which registers the WebGpu package's first), the Audio package's, and then the engine's own. `CardsAndDiceCrates.Register()` registers the engine's bundles and the Animation package's, then its own. Calling either again changes nothing, and nothing registers itself: a package that is only referenced adds no crate. Every crate the packages carry is the platform's own copy, or the copy of the family package it comes from, so registering never stops a build on its own. [Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) explains crate bundles in full.

### Browser-free modules and the browser module

Every module of `codebrix-gameengine` except `browser` is plain Rust built and tested on the host: the loop, input, draw lists, scenes and tiles, sprites, collisions, particles, the sound facade and the music director, assets and Tiled import. A game's own rules crate that uses only these modules is tested with `cargo test`. The wasm32-only `browser` module puts the engine in a page: `GameCanvas`, the renderer, gamepad polling and rumble, the bridge to the audio engine, fullscreen, pointer lock, the cursor, the wake lock and links.

### The host, the canvas and the start action

`GameHost` owns the engine, the game and the page services of one canvas; keep it alive with `use_hook` or in application state, because the engine's layer holds it weakly. The engine starts waiting for one click, tap or key: that action starts the page's audio engine inside the same event handler, begins reading gamepads, and calls `Game::on_started`. A gamepad press cannot be the start action, because a browser shows gamepads only after the page had a user action.

### The Game callbacks

The rules run in `on_fixed_update`, the fixed step; drawing happens in `on_render`, which clears a draw list, fills it and submits it; `on_paused_frame` runs the pause menu while input still flows. Update the input action map first in every fixed step, and drain the engine's event queues - contacts, timer ticks, sprite, effect and music events - every step or frame, because they are bounded and an undrained queue loses events silently.

### Files come from the backend

The engine has nothing for the backend and never fetches. The backend serves the game's files - usually through one file source, a single assembly-level line - and the frontend downloads them with the platform's generated client and hands the bytes to the engine. Music is streamed in bounded ranged reads as it plays; pictures, fonts, maps and sound effects are fetched whole.

```csharp
[assembly: WireFileSource(typeof(MyGameFileSource), FileSourceAccess.AllowAnonymous)]
```

### CardsAndDice: the catalog, the table and the composer

The CardsAndDice package serves two roles. For the build program it carries the crate `codebrix-gameengine-cardsanddice`; for the backend, its assets assembly carries the card and dice artwork (SVG), the table sounds (Ogg/Vorbis) and their catalog, served by `CardsAndDiceFileSource` below `/api/file-sources/cards-and-dice`. Every file is known by its catalog key - its path inside the artwork, such as `playing/traditional/AS.svg` - and names are case-sensitive. A `CardsAndDiceTable` decides every shuffle, deal and roll at once from a seeded generator and animates it afterwards, so a seeded game replays identically. The card composer writes wrapped, aligned text onto a card as letter outlines in the game's own font.

### Saves and fonts are the game's

Every piece of engine state is readable and settable through the public API, so a game saves by reading state into its own data and restores with setters. Fonts are the game's own choice too: a game may supply and use any font whose license lets it ship it, carrying each font file with its license file and naming it in its own notices.

## Examples

A build program that registers the engine's crates, materializes and builds the frontend, from the engine's AGENT-README:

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

The notices the site serves after every build: the application's own, then the platform's and those of every crate set the engine brings, from the engine's AGENT-README:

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

The one backend line that serves every card, die, symbol, sound and the catalog of the CardsAndDice package, from the package's AGENT-README. It goes on the backend assembly, beside its `[assembly: WireRequestMarker]` line:

```csharp
using CodeBrix.WebPlatform.Core.Mapping;
using CodeBrix.WebPlatform.GameEngine.CardsAndDice.Assets;

[assembly: WireFileSource(typeof(CardsAndDiceFileSource), FileSourceAccess.AllowAnonymous)]
```

The backend references the CardsAndDice package for its assets assembly only and may leave the package's build files out, from the package's AGENT-README:

```xml
<PackageReference Include="CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever"
                  ExcludeAssets="build;buildTransitive" />
```

## Using it in a CodeBrix.WebPlatform application

The [GameEngine add-in page](../webplatform/add-ins/GameEngine.md) is the full guide to hosting a game, the loop, scenes, input, drawing, sound and music, saves and assets, and testing games; the [CardsAndDice add-in page](../webplatform/add-ins/CardsAndDice.md) covers the tabletop end to end. Around them, the track covers the rest of a game application:

| Chapter | What it adds for games |
| --- | --- |
| [03 - Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) | Where the build program registers crate bundles, and how the frontend's `Cargo.toml` names a bundle's crate |
| [07 - Files, downloads and generated documents](../webplatform/07-files-downloads-and-generated-documents.md) | File sources, file answers and ranges - how a game's files reach the page - and a PDF the backend builds and the page downloads |
| [12 - Testing your web application](../webplatform/12-testing-your-web-application.md) | Native Rust tests of a rules crate, backend tests, and in-page self-tests |
| [14 - Building, shrinking and deploying](../webplatform/14-building-shrinking-and-deploying.md) | Release builds for play and the built site's notices file |
| [15 - Graphics, animation, games, sound and charts](../webplatform/15-graphics-animation-games-sound-and-charts.md) | Combining the engine with 3D layers, animation and sound, and keeping heavy engines behind lazy loading |

The pins are exact: use the CodeBrix.WebPlatform packages of the Core version the engine package pins, or NuGet refuses the restore.

## Pitfalls

- Referencing a package from a project other than the build program. The crate folders are copied beside the program that references the package. The CardsAndDice package is referenced from the build program and the backend both.
- Calling `Register()` after `MaterializeAsync`, or not at all. The frontend's `codebrix-gameengine` dependency is then "no matching package".
- Mixing family versions. The pins are exact, so NuGet refuses a WebGpu, Graphics, Audio or Core version other than the pinned one.
- Not calling `map.update(&mut engine.input, step.delta_seconds)` first in every fixed step, or calling it twice. The actions then read stale input or lose edges.
- Not draining the queues - `collisions.take_contacts()`, `timers.take_ticks()`, `sprites.take_events()`, `effects.take_events()`, `music.take_events()`, `engine.take_events()`. They are bounded, so an undrained queue loses events silently.
- Placing a sprite somewhere new on purpose without `collisions.forget_motion(ColliderOwner::Sprite(id))`. The sweep treats it as a fast move and stops it at the first wall on the way.
- Expecting sound or a gamepad before the start action, or asking for fullscreen, pointer lock or a link from a gamepad press. The browser needs a click, tap or key.
- Drawing text before its font is added. Nothing is drawn and one warning is logged; add fonts first.
- Placing a `text_box` by the middle of its first line. A box's point is its top-left corner, and only `text_box` wraps.
- Dropping the `GameHost` while its canvas shows it, or calling `host.with_engine` from inside a `Game` callback, where it answers `None` because the host is busy.
- A canvas with no size. Give `canvas_class` a CSS size.
- Layers of the game's own under the engine's while `clear_color` is opaque. The engine's clear covers them; set `clear_color = Color::TRANSPARENT`.
- An unseeded random number generator for gameplay that must replay. Use a seeded generator of the game's own and keep its state in the save.
- CardsAndDice: not draining `table.take_events()` every update. The table's queue of steps holds after each dealt card until the events are taken, so a deal stops after its first card.
- CardsAndDice: asking for a file by a name of another case or with a leading `/`. Names are the catalog keys exactly, and a wrong name answers 404.
- CardsAndDice: forgetting the artwork store's GPU layer. Without `artwork.gpu_layer()` under the engine's layer, every card shows the placeholder.
- Treating `PackageVersion` as SemVer. It is a date stamp.

## Samples and tools in the repository

Each sample is a whole CodeBrix.WebPlatform application - backend, build program, frontend and tests - with its own solution outside the root solution, and its own README.md, MAINTAINER-README.txt and THIRD-PARTY-NOTICES.txt. The samples take the repository's packages as packages.

| Name | What it demonstrates | Where |
| --- | --- | --- |
| GameEngineDemo | The engine one feature group per page, each page a small game with live read-outs: the loop, drawing, input, a real gamepad, sound and music, scenes, effects, a Tiled map played as a platformer level, the pixel-frame mode, page services, saving and restoring, sample games in all seven coordinate systems, and a self-test of every check in the browser | [`samples/GameEngineDemo`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GameEngineDemo) |
| BrixInvaders | A whole arcade game: waves, bosses, power-ups, keyboard, gamepad profiles with rumble, on-screen touch controls, music streamed while it plays, and settings and high scores in local storage; its rules live in a Rust crate of their own, tested on the host | [`samples/BrixInvaders`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/BrixInvaders) |
| CardsAndDiceDemo | The Fortune Table: seven tables of the CardsAndDice package - traditional and minimal playing cards, the tarot, cards the game composes with wrapped text, dice, a gallery of every artwork, and a dealer table - with the artwork served by the one backend line and an unattended walkthrough | [`samples/CardsAndDiceDemo`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/CardsAndDiceDemo) |
| GoddessTempleDiscovery | Goddess Temple Discovery!, an educational cards-and-dice board game for two to four archaeological expeditions at the Eanna precinct of Holy Inanna at Uruk, with Dioxus panes over the canvas, computer players, a rules crate tested on the host, and a Field Journal the backend prints as a PDF with [CodeBrix.PdfDocuments](CodeBrix.PdfDocuments.md); its README opens with a note on cultural heritage and history | [`samples/GoddessTempleDiscovery`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GoddessTempleDiscovery) |
| End-to-end engine test | A game driven through the public API: input, tiles, animation, collisions, a following camera, particles, light, effects, timers, music, the start gate, pause, split views, the seven coordinate systems, and a save restored into a fresh engine | [`end_to_end_tests.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/src/CodeBrix.WebPlatform.GameEngine/Rust/codebrix-gameengine/src/end_to_end_tests.rs) |
| Package tests | Registration, the archives, the CardsAndDice file source and catalog, and real frontends materialized and compiled for wasm32 offline | [`tests`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/tests) |
| Library checker | The repository's license and vendoring gate, with its tests; maintainer material, not a package | [`libs/CodeBrix.WebPlatform.GameEngine.LibraryChecker`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/libs/CodeBrix.WebPlatform.GameEngine.LibraryChecker) |

Each sample runs from its own folder with `dotnet run --project build/<Sample>.BuildFrontend -- run`, in a browser with WebGPU; without WebGPU the page shows a "WebGPU is not available" message instead of the game.

The repository's blueprints are how-to recipes drawn from the sample games, one file per topic, each recipe with its code and the sample file it came from. Start at [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-Index.md):

| Blueprint file | What it covers |
| --- | --- |
| [BLUEPRINTS-ApplicationAndBuild-BackendAssetsAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-BackendAssetsAndBuild.md) | The solution, the build program and its bundles, the frontend's `Cargo.toml`, a backend behind a strict Content-Security-Policy, file sources, a small release build and the notices |
| [BLUEPRINTS-ApplicationAndBuild-PagesAndPanes.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-ApplicationAndBuild-PagesAndPanes.md) | The game as a web page: `index.html`, routes, Dioxus panes over the canvas, and page services asked for from a key or a click |
| [BLUEPRINTS-GameHostingAndLoop.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameHostingAndLoop.md) | `GameHost` and `GameCanvas`, the configuration and letterboxing, the start action, the callbacks and the fixed step, pausing |
| [BLUEPRINTS-GameRulesCratesAndState.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameRulesCratesAndState.md) | Rules crates tested natively, screen state machines, turn-based rules engines and seeded random sources |
| [BLUEPRINTS-InputAndControls.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-InputAndControls.md) | Action maps, keys, mouse, touch, gamepads and rumble, on-screen controls and prompts for the device used last |
| [BLUEPRINTS-GameGraphicsAndText.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameGraphicsAndText.md) | Draw lists, atlases, fonts and text, tile scenes, cameras, Tiled maps, particles, lighting, effects and pixel frames |
| [BLUEPRINTS-GameSoundAndMusic.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameSoundAndMusic.md) | Effects through the sound facade, bus volumes, streamed music and the music director |
| [BLUEPRINTS-SavesSettingsAndAssets.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-SavesSettingsAndAssets.md) | Fetching files, loading screens, settings and high scores in local storage, and a running game saved and restored |
| [BLUEPRINTS-CardsAndDice.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-CardsAndDice.md) | The CardsAndDice add-in end to end, from the backend line to composed card faces |
| [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md) | A PDF the backend builds from a finished game and the page downloads |
| [BLUEPRINTS-TestingGames-RulesAndBackendTests.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-RulesAndBackendTests.md) | Tests that need no browser: rules crates, determinism, whole games on the host, and the backend's xUnit tests with SilverAssertions |
| [BLUEPRINTS-TestingGames-InPageSelfTests.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-InPageSelfTests.md) | Self-tests in the page on the real engine: walkthroughs, pixels read off the canvas, a simulated gamepad, sound and music checks |
| [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-NotYetCovered.md) | The topics no game in the repository demonstrates, so a gap is known rather than hidden |

## Documentation and source

| Document | Where |
| --- | --- |
| Overview (README) | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/README.md) |
| The engine's API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/AGENT-README.txt) |
| The CardsAndDice API guide (ships inside its package too) | [CardsAndDice AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/src/CodeBrix.WebPlatform.GameEngine.CardsAndDice/AGENT-README.txt) |
| How-to recipes from the samples | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-Index.md) |
| Non-package content in the repository | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/EXTRAS-README.txt) |
| Map of every document in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/README-INDEX.txt) |
| Tests (worked examples of the packages) | [tests](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/tests) |
| Samples | [samples](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples) |

XML documentation ships alongside both .NET assemblies.

## License

CodeBrix.WebPlatform.GameEngine is licensed under the Apache License 2.0, and the license is also named in both package IDs (`CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever` and `CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever`). The card and dice artwork the CardsAndDice package carries keeps the license of each set, which the package's catalog names per file. For the provenance and licensing of open source code included in this library, see [THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/THIRD-PARTY-NOTICES.txt) in the repository.

---

**Where to go next**

- [GameEngine add-in](../webplatform/add-ins/GameEngine.md) - the full guide to a game in a CodeBrix.WebPlatform frontend
- [CardsAndDice add-in](../webplatform/add-ins/CardsAndDice.md) - cards, decks, piles and dice on an animated tabletop
- [Library catalog](README.md) - every CodeBrix library by topic
- [ellisnet/CodeBrix.WebPlatform.GameEngine on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine) - source, tests and the sample games
