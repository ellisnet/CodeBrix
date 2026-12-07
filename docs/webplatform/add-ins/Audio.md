<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › Audio</sub>

# Audio

**The audio add-in plays pre-recorded sound files (MP3, WAV, FLAC and Ogg/Vorbis) in the browser, tightly in step with your application's graphics.** It brings the Rust crate `codebrix-audio` to the Rust frontend of a CodeBrix.WebPlatform application as a crate bundle that the build program registers, so the frontend still builds offline with nothing to download. In the page, one audio engine plays short effects at exact times, streams long Ogg/Vorbis tracks from your ASP.NET Core backend in bounded parts, mixes them in groups with fades and the browser's built-in effects, places them around a listener, analyzes what is heard for visualizers, and runs everything on one timeline that pictures can follow. It reaches the browser through Rust only and carries no JavaScript; the backend knows nothing about sound and serves files.

| | |
| --- | --- |
| **Package** | [`CodeBrix.WebPlatform.Audio.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Audio.ApacheLicenseForever), referenced by the build program only |
| **Adds** | In the build program: `AudioCrates`, the one call that registers the crate bundle named `audio`, and the crates' third-party notices. In the frontend: the crate `codebrix-audio`, with its engine (`codebrix_audio::browser::AudioEngine`) and its browser-free modules (decoding, seeking, resampling, scheduling, the timeline arithmetic, analysis, mixing). |
| **Requires** | .NET 10 or later, and what every CodeBrix.WebPlatform application needs: the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for. Nothing more is installed for sound. The CodeBrix.WebPlatform packages must be the exact platform version the Audio package pins. |
| **Browsers** | Verified in Google Chrome on Linux, by the sample application's self-test, which records the engine's output and measures it. See [Browsers](#browsers). |

Four rules shape the package. It depends on `CodeBrix.WebPlatform.Core.ApacheLicenseForever` at **exactly** the platform version its crates were chosen against, and on nothing else. It names no other member of the CodeBrix.WebPlatform family, so an application may take it alone or beside any other add-in. It carries **no JavaScript**: the crate reaches the browser through the platform's browser binding crates only. And **the crate never fetches**: your application downloads the bytes - whole files, stream pieces, ranged parts - with the platform's generated client and hands them to the engine.

## Add it to your application

Three places change: the build program registers the crate bundle, the frontend names the crate, and the backend serves the sound files.

```mermaid
flowchart LR
    BP[Build program] -->|AudioCrates.Register| FB[Frontend build]
    FB -->|codebrix-audio in the vendor folder| FE[Rust frontend]
    BE[ASP.NET Core backend] -->|sound files, ranged reads| FE
    FE -->|Web Audio| SP[Speakers]
```

### The package, in the build program

Add the package to the application's **build program** - the console program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend. The backend and the frontend do not reference it.

```bash
dotnet add package CodeBrix.WebPlatform.Audio.ApacheLicenseForever
```

The package copies its `audio-crates/` folder (the crate archive and its notices) into the build program's output folder, and the registration call opens the archive from there. That is why it must be the build program that references it. The build program's project file, from the AGENT-README's minimum template:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.ApacheLicenseForever" />
    <PackageReference Include="CodeBrix.WebPlatform.Audio.ApacheLicenseForever" />
  </ItemGroup>

</Project>
```

The Audio package pins the platform version exactly. Take the FrontendBuilder package (and the backend's `CodeBrix.WebPlatform.Backend.ApacheLicenseForever`) at the version the Audio package pins, or NuGet reports a version conflict at restore. The AudioDemo sample keeps one MSBuild property for every CodeBrix.WebPlatform package version, shared by the build program and the backend, and a second for the Audio package; the recipe "Reference the Audio package from the build program at a version that pins the platform's" in [BLUEPRINTS-Audio-GettingStarted.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-GettingStarted.md) shows it, with the host-tools package of each build machine.

> [!IMPORTANT]
> The package ID is `CodeBrix.WebPlatform.Audio.ApacheLicenseForever`, but the assembly and namespace are `CodeBrix.WebPlatform.Audio`. `using CodeBrix.WebPlatform.Audio.ApacheLicenseForever;` does not compile.

### Register the crate bundle before anything is materialized

`AudioCrates.Register()` is the first thing the build program's `Main` does - before the `PlatformFrontend` is made and before any command that materializes (generate, build, run, serve). Nothing registers itself: a package that is only referenced adds no crate, and the frontend's `codebrix-audio` dependency is then "no matching package" for cargo. From AudioDemo's [`build/AudioDemo.BuildFrontend/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/build/AudioDemo.BuildFrontend/Program.cs), the usings and the call:

```csharp
using CodeBrix.WebPlatform.Audio;
using CodeBrix.WebPlatform.FrontendBuilder;
using CodeBrix.WebPlatform.FrontendBuilder.Crates;
using CodeBrix.WebPlatform.FrontendBuilder.Prerequisites;
```

```csharp
        // The crate bundle: registered BEFORE anything is materialized, or the frontend's dependency on
        // codebrix-audio is "no matching package".
        AudioCrates.Register();
```

Registering only records the bundle; the archive is read when the build needs it, and a second materialize of an unchanged set does not rewrite the vendor folder. Calling `Register()` twice changes nothing. Registering a second bundle named `audio` - another package, or another version of this one - throws `InvalidOperationException`. With other bundles (the WebGpu family's, say), register each of them too, in any order, before materializing; crates two bundles both carry are written once.

The whole build program, from the AGENT-README's complete example, registers the crates, materializes and builds the frontend, and writes the site's notices:

```csharp
using System;
using System.IO;
using System.Threading.Tasks;
using CodeBrix.WebPlatform.Audio;
using CodeBrix.WebPlatform.FrontendBuilder;
using CodeBrix.WebPlatform.FrontendBuilder.Crates;

public static class Program
{
    public static async Task<int> Main()
    {
        // Before anything is materialized, or the frontend's dependency on
        // codebrix-audio is "no matching package".
        AudioCrates.Register();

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

        frontend.WriteBuiltFile("backend/MyApp.Api", "THIRD-PARTY-NOTICES.txt",
            File.ReadAllText("THIRD-PARTY-NOTICES.txt") + "\n\n\n"
                + PlatformCrates.ReadNotices() + "\n\n\n"
                + AudioCrates.ReadNotices(),
            FrontendConfiguration.Release);
        return 0;
    }
}
```

The rest of the build program - `PlatformFrontendOptions`, the check, generate, build, run and serve commands - is the platform's, described in [03 - Project architecture and the build program](../03-project-architecture-and-the-build-program.md).

### See what the bundle added

`MaterializeAsync` returns one `CrateBundleOutcome` per registered bundle. For `audio`, `AddedCrates` lists the crates it wrote into the frontend's vendor folder (`codebrix-audio` and the Ogg/Vorbis decoder and container crates it builds on), and `SharedCrates` the ones the platform already carries identically (the browser binding crates), of which one copy is kept. AudioDemo prints both after every materialize. From [`Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/build/AudioDemo.BuildFrontend/Program.cs):

```csharp
    private static async Task MaterializeAsync(PlatformFrontend frontend, CancellationToken cancellationToken)
    {
        var materialized = await frontend.MaterializeAsync(cancellationToken);
        // What the crate bundle brought: the crates it added to the vendor folder, and the ones the platform already
        // carried identically, of which one copy is kept.
        foreach (var bundle in materialized.CrateBundles)
        {
            Console.WriteLine($"  crate bundle \"{bundle.Name}\" from {bundle.Origin}: {bundle.AddedCrates.Count} crates added, {bundle.SharedCrates.Count} shared");
            Console.WriteLine("    added:  " + string.Join(", ", bundle.AddedCrates));
            Console.WriteLine("    shared: " + string.Join(", ", bundle.SharedCrates));
        }
    }
```

Every crate the bundle carries that the platform also carries is at the platform's version with the same content, so registering the bundle never stops a build on its own. In the default crate mode (`CrateMode.PlatformCratesOnly`) the crates are unpacked beside the platform's and the frontend builds offline. In `CrateMode.ApplicationAddsCrates` the audio crates work the same way; a crate your frontend adds that asks for another version of a crate this package or the platform provides is refused with an explanation naming both versions.

### Serve the crates' notices with the site

The audio crates are compiled into your WebAssembly, so their third-party notices belong with the site, and the platform's notices (`PlatformCrates.ReadNotices()`) do not cover them. Write them after every build into the backend's `frontend-built/` folder with `WriteBuiltFile`, after your own notices and the platform's. AudioDemo has no notices of its own to put first - its sound files are its own work - so its build step joins the two. From [`Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/build/AudioDemo.BuildFrontend/Program.cs):

```csharp
    private static async Task BuildAsync(PlatformFrontend frontend, string root, FrontendConfiguration configuration, CancellationToken cancellationToken)
    {
        await MaterializeAsync(frontend, cancellationToken);
        var backendDirectory = Path.GetDirectoryName(BackendProject(root));
        var built = await frontend.BuildAsync(configuration, backendDirectory, cancellationToken);
        frontend.WriteBuiltFile(backendDirectory, "THIRD-PARTY-NOTICES.txt", PlatformCrates.ReadNotices() + "\n\n\n" + AudioCrates.ReadNotices(), configuration, cancellationToken);
        Console.WriteLine($"  built {built.BuiltFileCount} files into {built.BuiltApplicationDirectory}");
        foreach (var warning in built.CompilerWarnings)
        {
            Console.WriteLine("  COMPILER WARNING: " + warning);
        }
    }
```

`AudioCrates.ReadNotices()` throws `FileNotFoundException`, saying what to do, when the notices are not beside the build program - the usual sign that the package is referenced from the wrong project.

### Name the crate in the frontend

The frontend's `Cargo.toml` names `codebrix-audio` at the version the package's archive carries (the `codebrix-audio` folder in `audio-crates.zip` names it, and `MaterializeResult.CrateBundles` lists it). It names nothing else for sound: the decoder crates and the platform's types crate are resolved by the platform's build. It names `web-sys` only for browser features it calls itself. This is adapted from AudioDemo's [`frontend/Cargo.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/Cargo.toml), with the version values elided as the blueprint elides them:

```toml
[dependencies]
# The platform's shared crate (the one set-up call, REST transport), written into `platform/` by the build program;
# the generated client code (src/generated) uses it.
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "...", default-features = false, features = ["minimal", "web", "router", "document", "mounted", "asset"] }
serde = { version = "...", features = ["derive"] }
serde_json = "..."
# The audio engine, from the CodeBrix.WebPlatform.Audio package's crate bundle (the build program registers it).
codebrix-audio = "..."
# The browser bindings, at the versions the platform's crate set carries: the page's address (query switches), the
# timers and animation frames the pages wait on, and - for the self-test only - the audio context's own nodes that
# record what the engine plays (a script processor, fed the sound and a pilot through a channel splitter and merger)
# and the reference sounds it is compared with; the browser's local storage keeps the calibration offset across
# visits.
web-sys = { version = "...", features = ["AudioBuffer", "AudioBufferSourceNode", "AudioContext", "AudioDestinationNode", "AudioNode", "AudioParam", "AudioProcessingEvent", "AudioScheduledSourceNode", "BaseAudioContext", "ChannelCountMode", "ChannelMergerNode", "ChannelSplitterNode", "Document", "Element", "GainNode", "HtmlElement", "Location", "Performance", "ScriptProcessorNode", "Storage", "Window", "console"] }
js-sys = "..."
wasm-bindgen = "..."
wasm-bindgen-futures = "..."
```

A frontend that only plays sound names `codebrix-audio` and needs no `web-sys` features for it. The long feature list here is the sample's own browser calls and its self-test recorder. The platform's `web-sys` has its additive declarations released, so naming a feature is all it takes - never set `--cfg=web_sys_unstable_apis`. Do not name the platform's types crate by path or edit the patch in `.cargo/config.toml`; both are the platform's build output. Commit the frontend's `Cargo.lock`.

When a later package carries a new `codebrix-audio` version, the frontend's `Cargo.lock` still names the old one. A lock that carries the platform's marker comment is brought in step by the materialize step itself; a lock without it is yours, and the build refuses with the exact command to run:

```bash
cargo update --offline -p codebrix-audio
```

### Serve the sound files from the backend

The backend knows nothing about sound. It serves files **from disk** with their real content type and a strong ETag - never a byte array built per request. Short effects are served whole; long tracks are served so the frontend can read them in parts.

Short sounds come from a plain `[WireFile]` action. From AudioDemo's [`backend/AudioDemo.Api/Controllers/EffectsController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/backend/AudioDemo.Api/Controllers/EffectsController.cs):

```csharp
using AudioDemo.Assets;
using CodeBrix.WebPlatform.Backend.Problems;
using CodeBrix.WebPlatform.Core.Mapping;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Net.Http.Headers;

namespace AudioDemo.Api.Controllers;

/// <summary>
/// The short sounds (AudioDemo.Assets, Audio/effects/): FLAC files - the format the library recommends for effects -
/// and one sound each as WAV and MP3, served unchanged from disk by file name (api/effects/kick.flac). The frontend
/// reads a whole file with the generated <c>effect_bytes</c> function and hands the bytes to the audio engine, which
/// decodes it once and plays it any number of times.
/// </summary>
[ApiController]
[AllowAnonymous]
[Route("api/effects")]
public sealed class EffectsController : ControllerBase
{
    private readonly AudioLibrary library;

    /// <summary>Creates the controller.</summary>
    /// <param name="library">The sound files (one for the backend).</param>
    public EffectsController(AudioLibrary library)
    {
        this.library = library;
    }

    /// <summary>A short sound by its file name (such as "kick.flac", "beep.wav" or "beep.mp3").</summary>
    /// <param name="file">The file name.</param>
    /// <returns>The file from disk (audio/flac, audio/wav or audio/mpeg) with its entity tag, or 404 with the standard problem body.</returns>
    [HttpGet("{file}")]
    [WireFile]
    public IActionResult Effect(string file)
    {
        AudioFile sound = library.GetEffect(file);
        if (sound == null) return new ApiProblemResult(ApiProblems.NotFound("There is no sound named '" + file + "'. The sounds are: " + string.Join(", ", library.EffectNames) + "."));
        return PhysicalFile(sound.Path, sound.ContentType, null, new EntityTagHeaderValue(sound.ETag));
    }
}
```

A long track comes from a `[WireFile(CanSeek = true)]` action that returns the file as `audio/ogg` with an ETag. The platform answers the ranged reads itself, and the generated client gains ranged and from-an-offset functions for it. From [`TracksController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/backend/AudioDemo.Api/Controllers/TracksController.cs):

```csharp
    /// <summary>A track by its file name (such as "music.ogg"), readable in parts.</summary>
    /// <param name="file">The file name.</param>
    /// <returns>The file from disk (audio/ogg) with its entity tag (206 for a range request), or 404 with the standard problem body.</returns>
    [HttpGet("{file}")]
    [WireFile(CanSeek = true)]
    public IActionResult Track(string file)
    {
        AudioFile track = library.GetTrack(file);
        if (track == null) return NotFoundProblem(file);
        return PhysicalFile(track.Path, track.ContentType, null, new EntityTagHeaderValue(track.ETag));
    }
```

Three things about that action are load-bearing:

| Rule | Why |
| --- | --- |
| Content type `audio/ogg`, never `application/octet-stream` | The octet-stream type is compressed by the platform; a track must not be |
| An ETag on every answer | The platform's client sends no If-Range, so the ETag is the only way a file that changed between two reads is noticed; `PhysicalFile(path, type)` alone sends no ETag |
| A physical file, or a stream over the file | Ranged reads are then cheap; a byte array built per request is not |

A plain `[WireFile]` action works too, but the track is then streamed from its start only: no seeking beyond what has arrived, no length before the end, and every loop pass and seek downloads it again from its start.

AudioDemo keeps its sound files in a small class library whose project copies `Audio/**` beside every project that references it, finds each file by its lower-case file name, and computes each file's ETag once from its bytes. From [`backend/AudioDemo.Assets/AudioFile.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/backend/AudioDemo.Assets/AudioFile.cs), the strong ETag:

```csharp
    public AudioFile(string name, string path, string contentType)
    {
        ArgumentNullException.ThrowIfNull(name);
        ArgumentNullException.ThrowIfNull(path);
        ArgumentNullException.ThrowIfNull(contentType);
        Name = name;
        Path = path;
        ContentType = contentType;
        using FileStream stream = File.OpenRead(path);
        Length = stream.Length;
        ETag = "\"" + Convert.ToHexStringLower(SHA256.HashData(stream)) + "\"";
    }
```

The backend's start-up is the platform's two calls with the strict Content-Security-Policy; Web Audio needs nothing more, because the frontend plays sound through the browser's audio API from its own WebAssembly with no script of its own. From [`backend/AudioDemo.Api/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/backend/AudioDemo.Api/Program.cs), with the self-test's request log trimmed:

```csharp
    public const string ContentSecurityPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; "
        + "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'";

    /// <summary>Starts the backend.</summary>
    /// <param name="args">Command-line arguments.</param>
    public static void Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        builder.Services.AddControllers();
        // The sound files (AudioDemo.Assets): found once beside the backend, served from disk for every request.
        builder.Services.AddSingleton<AudioLibrary>();
        // The platform's backend library, first call. No response compression: sound files are compressed already,
        // and an answer to a ranged request is never compressed anyway.
        builder.Services.AddPlatformBackend(options =>
        {
            options.ContentSecurityPolicy = ContentSecurityPolicy;
        });
        var app = builder.Build();

        // Second call: the security headers, the request-marker check, and the frontend application (no name: it is
        // served at the site root, every path the backend's API does not answer going to its index.html).
        app.UsePlatformBackend();

        // The controllers: EffectsController (api/effects), TracksController (api/tracks), RequestsController
        // (api/requests).
        app.UseRouting();
        app.MapControllers();
        app.Run();
    }
```

`'wasm-unsafe-eval'` is what lets a browser compile WebAssembly; nothing in the policy is about audio. The file library, the generated functions of a seekable action, and a deliberately slow action for underrun testing are in [BLUEPRINTS-Audio-ServingAudioFiles.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-ServingAudioFiles.md); file answers in general are in [07 - Files, downloads and generated documents](../07-files-downloads-and-generated-documents.md).

## Using it

Everything in the page goes through one engine in the module `codebrix_audio::browser` (compiled for wasm32 only). It is plain functions and types, called from your event handlers and frame loop, whatever user-interface framework the frontend uses. **Every time is a timeline time in seconds.**

### One engine per page, made at start-up

Make **one** `AudioEngine` per page, once, at start-up. Making it needs no user action. It registers the engine as the platform's clock and sound providers (`codebrix_webplatform::timeline`) and attaches the listeners that start the audio at the first click, tap or key. Clones of `AudioEngine` are cheap handles to the same engine. The AGENT-README's quick reference:

```rust
use codebrix_audio::browser::{AudioEngine, EngineOptions};

// Once, at start-up (no user action is needed to MAKE it). Registers the
// engine as the platform's clock and sound providers
// (codebrix_webplatform::timeline) and attaches listeners that start the
// audio at the first click, tap or key on the page. ONE engine per page.
let engine = AudioEngine::new(EngineOptions::default())?;
// Every animation frame, from the application's own loop:
engine.tick(frame_timestamp_ms);
// ... or, with no frame loop of its own, let the engine run one (keep the handle):
let frames = engine.run_frame_loop();
```

`AudioEngine::new` returns an error when the browser offers no audio at all. Say so instead of drawing pages that would fail. AudioDemo's root component makes the engine once in `use_hook`, provides it to every page through one context value, starts the frame loop only when there is an engine, and draws one plain line when there is none. From [`frontend/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/main.rs):

```rust
#[component]
fn App() -> Element {
    // The platform's REST client, set up for this backend, on the first render.
    use_hook(generated::configure_platform);
    let made = use_hook(|| AudioEngine::new(engine_options()).map_err(|e| e.to_string()));
    let frame = use_signal(|| 0u64);
    let update_ms = use_signal(|| 0.0f64);
    let update_max_ms = use_signal(|| 0.0f64);
    let events = use_signal(Vec::<String>::new);
    let log = use_hook(|| std::rc::Rc::new(std::cell::RefCell::new(Vec::new())));
    let slow_updates = use_hook(|| std::rc::Rc::new(std::cell::RefCell::new(Vec::new())));
    let playing = use_hook(|| std::rc::Rc::new(std::cell::RefCell::new(demo::Playing::default())));
    let stopped_all = use_signal(|| 0u64);
    let offset_ms = use_signal(|| if web::query_flag("selftest") { 0 } else { demo::saved_offset_ms() });
    let output_delay = use_signal(codebrix_audio::browser::OutputDelay::default);
    let demo = made.as_ref().ok().map(|engine| Demo { engine: engine.clone(), frame, update_ms, update_max_ms, events, log: log.clone(), slow_updates: slow_updates.clone(), playing: playing.clone(), stopped_all, offset_ms, output_delay });
    use_context_provider(|| demo.clone());
    use_hook(|| {
        if let Some(demo) = demo.clone() {
            spawn(demo.run_frames());
        }
    });
    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        document::Link { rel: "icon", r#type: "image/x-icon", href: FAVICON }
        match made {
            Ok(_) => rsx! { Router::<Route> {} },
            Err(error) => rsx! {
                main { class: "mx-auto max-w-3xl p-6",
                    h1 { class: "text-2xl font-semibold", "AudioDemo" }
                    p { class: "mt-4 text-red-700", "This browser offers no audio: {error}" }
                }
            },
        }
    }
}
```

Notice that the platform's REST client is configured in the same component, on the first render, before any request, and that the context value is an `Option`: pages are drawn only when the engine was made, so they unwrap it without a second check.

### Engine options

`EngineOptions::default()` has every field set; change only what you need before `AudioEngine::new`. AudioDemo turns address switches into options. From [`main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/main.rs):

```rust
/// The engine's options from the address switches.
fn engine_options() -> EngineOptions {
    let mut options = EngineOptions::default();
    if let Some(rate) = web::query_value("rate").and_then(|v| v.parse::<f32>().ok()) {
        options.sample_rate = Some(rate);
    }
    if web::query_value("when-hidden").as_deref() == Some("keep-playing") {
        options.when_hidden = WhenHidden::KeepPlaying;
    }
    // The calibration offset kept from the last visit, in use from the start (no glide). The self-test starts
    // from none, whatever was kept.
    if !web::query_flag("selftest") {
        options.application_offset = demo::saved_offset_ms() as f64 / 1000.0;
    }
    // ?glide=0: positions and glided effect parameters change at once, for comparison.
    if let Some(glide) = web::query_value("glide").and_then(|v| v.parse::<f64>().ok()) {
        options.glide = glide.max(0.0);
    }
    options
}
```

The options the AGENT-README documents:

| Option | What it sets |
| --- | --- |
| `start_on_first_action` | Attach the listeners that start audio at the first click, tap or key |
| `when_hidden` | `PauseWithPicture` (default) or `KeepPlaying` while the page is hidden |
| `on_interruption` | `StopTimeline` (default) or `CarryOnWithFrameTime` when the browser stops the audio by itself |
| `output_delay` | `Reported`, `Fixed` or `Zero`: which output delay the time as heard takes off |
| `application_offset`, `offset_glide` | The calibration offset (in use from the start when set here), and how fast a later change is taken over (0.2 s of offset per second) |
| `decode_budget_ms` | Main-thread time per update for decoding (4 ms) |
| `load_slice_ms`, `schedule_lead`, `late_starts` | Loading slices, the schedule lead, and what happens to a sound whose start has passed when it is scheduled |
| `declick` | The de-click fade on every cut and return (5 ms) |
| `glide` | How long a glided position or effect parameter takes to reach its new value (one frame, 1/60 s) |
| `longest_wait` | How long one stream may hold the timeline in one stretch (10 s) |
| `sample_rate` | `None` (the device's own) is recommended |
| `latency`, `register_providers`, `analyzer`, `sound_analysis_limit`, `cleanup_margin` | The latency hint, the platform provider registration, analysis limits, and how long nodes are kept after a sound ends |

### Drive the engine from your frame loop

Making the engine starts no loop. It must be updated once per animation frame - that update moves the timeline on, decodes streams in thin slices within its budget, schedules what is due, lets go of what has played and builds analysis. Drive it from **one** loop: your application's own (a canvas host's frame, a game loop), calling `engine.tick(timestamp_ms)` once per frame, **early** in the frame, before the picture asks for the frame's time; or, for an application that has no loop, the engine's own `run_frame_loop()`, which runs until its handle is dropped. Never both: two loops would update the engine twice a frame.

`tick(timestamp_ms)` is exactly what the engine's own loop does each frame. The timestamp is the animation frame's (requestAnimationFrame's argument; `performance.now()` serves as well). It returns false and skips the update when the engine is busy - a call from inside one of its own callbacks, such as a stream's processing hook - or closed. From AudioDemo's [`frontend/src/demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/demo.rs), the frame loop that ticks the engine, times it, and collects its events:

```rust
impl Demo {
    /// The frame loop: every animation frame, the engine's tick (timed), then the pages. Runs for as long as the
    /// application does; while the page is hidden the browser draws no frames and the loop waits.
    pub async fn run_frames(self) {
        let mut demo = self;
        loop {
            let timestamp = web::next_frame().await;
            let started = web::now_ms();
            demo.engine.tick(timestamp);
            let took = web::now_ms() - started;
            demo.update_ms.set(took);
            if took > 8.0 {
                demo.slow_updates.borrow_mut().push((started, took));
            }
            if took > *demo.update_max_ms.peek() {
                demo.update_max_ms.set(took);
            }
            let events = demo.engine.take_events();
            if !events.is_empty() {
                let now = demo.engine.now();
                let mut list = demo.events.write();
                for event in events {
                    list.push(format!("{now:.3} {event:?}"));
                    demo.log.borrow_mut().push((now, event));
                }
                let excess = list.len().saturating_sub(12);
                list.drain(..excess);
            }
            *demo.frame.write() += 1;
        }
    }
}
```

The animation-frame future it awaits is Rust only, through the browser binding crates. From [`frontend/src/web.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/web.rs):

```rust
/// Waits for the next animation frame and gives its timestamp (milliseconds, the performance.now() scale). While the
/// page is hidden the browser draws no frames, so this waits until it is visible again.
pub async fn next_frame() -> f64 {
    let promise = js_sys::Promise::new(&mut |resolve, _reject| {
        let _ = window().request_animation_frame(&resolve);
    });
    JsFuture::from(promise).await.ok().and_then(|v| v.as_f64()).unwrap_or_else(now_ms)
}
```

`take_events()` empties the engine's event queue, so call it from one place - here the frame loop - and share the result. The events report audio started, interrupted or resumed, the page hidden and shown, sounds dropped, and streams that stopped waiting. While the page is hidden nothing ticks the engine; it does what the hidden page needs by itself.

### The first user action

Browsers let a page make sound only after a user action. Until then `status()` is `NotStarted`, the timeline runs on frame time and nothing sounds. The first click, tap or key anywhere on the page - or `engine.start()` called inside your own button's handler - starts the audio; the `AudioStarted` event follows, and the audio clock takes over the timeline **from the same value, with no jump**. A page opened with the browser's autoplay policy relaxed starts at once.

Make the step visible. AudioDemo's layout shows a "Start audio" button on every page until audio has started. From [`frontend/src/layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/layout.rs):

```rust
                    if !engine.audio_started() {
                        button {
                            id: "start-audio",
                            class: "rounded bg-indigo-600 px-3 py-1 font-sans text-white hover:bg-indigo-500",
                            onclick: move |_| start.start(),
                            "Start audio"
                        }
                    }
```

What you ask for before the first action is not lost, but each kind fares differently:

| Asked for before audio starts | What happens |
| --- | --- |
| A one-off sound whose time has passed by then | Dropped, with a `SoundDropped` event; replay it from `AudioStarted` if it matters |
| A loop, or a stream that begins when ready (the default) | Begins when audio starts |
| A stream placed at a timeline time (`TrackStart::At`) | Keeps its place: it joins in position, or waits for its time, so music placed at 0 stays in step with a picture that ran before the click |
| Loading and decoding | Works: the audio context is suspended, not closed |
| Volume and effect changes | Happen as soon as they can |

### Where audio is unavailable or interrupted

Three situations leave a page without sound, and each has its answer.

- **No audio at all.** `AudioEngine::new` returns an error. Draw a plain page that says why, as the root component above does.
- **The browser interrupts the audio** after it had started (a device lost, the system taking the sound away). `status()` becomes `Interrupted`, `AudioInterrupted` is reported, and the timeline stops (or, with `CarryOnWithFrameTime`, runs on silently on frame time). The engine asks the browser to run the audio again every `resume_retry_interval` and at the next user action, then reports `AudioResumed`. `Interrupted` may last only a frame or two, so sample it every frame if you show it.
- **The page is hidden** (another tab in front). By default the sound pauses with the picture and both go on when the page is shown again (`PageHidden` / `PageVisible` events). With `WhenHidden::KeepPlaying` the sound and the timeline go on, the engine feeding its streams from a timer of its own because no animation frames come.

> [!WARNING]
> Never suspend, resume or close `audio_context()` yourself. The engine reads a suspension it did not make as the browser interrupting the sound. Use `pause()` and `resume()`.

Pictures must work in an application with no audio engine at all: with nothing registered as the platform's clock provider, a canvas clock runs on frame time. See [Sound and picture in step](#sound-and-picture-in-step).

### Cleaning up when a page is left

Several pages share one engine, and the engine's state is lasting. **A stream does not stop when your code drops its handle** - background music is commonly started and left, and the stream's request loop holds a handle of its own - and a group left muted or faded by one page silences what another page plays in it. So every page stops what it started and undoes what it changed when it is left.

AudioDemo gives each page a `PageAudio`: everything a page **starts** goes through it and is tracked under the page's name, and every shared setting it **changes** gets an undo. `use_page_audio` stops and undoes both from `use_drop`, when the page unmounts. From [`demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/demo.rs), the tracked starts:

```rust
/// One page's way to the engine for what it STARTS (it is tracked) and what it CHANGES on the shared engine (an
/// undo is kept): when the page is left (unmounted) it stops the one and undoes the other, so that the next page
/// inherits neither sound nor settings. A cheap handle; clones share it.
#[derive(Clone)]
pub struct PageAudio {
    owner: &'static str,
    engine: AudioEngine,
    playing: Rc<RefCell<Playing>>,
    undo: Rc<RefCell<Vec<(&'static str, Box<dyn FnOnce(&AudioEngine)>)>>>,
}

impl PageAudio {
    /// The engine (for what is neither started nor changed: reading the time, analysis, loading).
    pub fn engine(&self) -> &AudioEngine {
        &self.engine
    }

    /// Plays a loaded sound (tracked: stopped when the page is left).
    pub fn play(&self, name: &str, at: f64) -> Result<SoundId, AudioError> {
        self.play_with(name, at, PlayOptions::default())
    }

    /// Plays a loaded sound with this copy's own settings (tracked).
    pub fn play_with(&self, name: &str, at: f64, options: PlayOptions) -> Result<SoundId, AudioError> {
        let id = self.engine.play_with(name, at, options)?;
        let mut playing = self.playing.borrow_mut();
        let engine = &self.engine;
        playing.sounds.retain(|(_, id)| engine.is_playing(*id));
        playing.sounds.push((self.owner, id));
        Ok(id)
    }

    /// Opens an Ogg/Vorbis stream on a backend track and starts its request loop (tracked: closed when the page is
    /// left).
    pub fn open_track(&self, name: &str, source: TrackSource, options: StreamOptions) -> Result<OggStream, String> {
        let stream = open_track(&self.engine, name, source, options)?;
        self.playing.borrow_mut().streams.push((self.owner, stream.clone()));
        Ok(stream)
    }

    /// Opens a raw stream of the page's own samples (tracked: stopped when the page is left).
    pub fn open_raw_stream(&self, name: &str, sample_rate: u32, channels: usize, options: StreamOptions) -> Result<RawStream, AudioError> {
        let stream = self.engine.open_raw_stream(name, sample_rate, channels, options)?;
        self.playing.borrow_mut().raw_streams.push((self.owner, stream.clone()));
        Ok(stream)
    }
```

The undo list keeps only the **first** undo given for each setting, so it restores the setting as it was before the page first changed it, and leaving the page runs every undo still kept:

```rust
    /// Keeps `undo` to run when the page is left, under `what`; only the FIRST undo given for `what` is kept (it
    /// restores the setting as it was before the page first changed it).
    pub fn on_leave(&self, what: &'static str, undo: impl FnOnce(&AudioEngine) + 'static) {
        let mut list = self.undo.borrow_mut();
        if !list.iter().any(|(w, _)| *w == what) {
            list.push((what, Box::new(undo)));
        }
    }

    /// Undoes `what` now (when kept) and forgets it.
    pub fn undo_now(&self, what: &str) {
        let taken = {
            let mut list = self.undo.borrow_mut();
            list.iter().position(|(w, _)| *w == what).map(|k| list.remove(k))
        };
        if let Some((_, undo)) = taken {
            undo(&self.engine);
        }
    }
```

```rust
    /// Stops what this page started (tracked), now.
    pub fn stop_mine(&self) {
        self.playing.borrow_mut().stop(&self.engine, Some(self.owner));
    }

    fn leave(&self) {
        self.stop_mine();
        let undo = std::mem::take(&mut *self.undo.borrow_mut());
        for (_, undo) in undo {
            undo(&self.engine);
        }
    }
}

/// The page's [`PageAudio`] (`owner`: the page's name): when the page is left, what it started stops and what it
/// changed is undone.
pub fn use_page_audio(owner: &'static str) -> PageAudio {
    let demo = use_demo();
    let page = use_hook(|| PageAudio { owner, engine: demo.engine.clone(), playing: demo.playing.clone(), undo: Rc::new(RefCell::new(Vec::new())) });
    let leaving = page.clone();
    use_drop(move || leaving.leave());
    page
}
```

A page that changes a group keeps the undo first, then changes it. From [`pages/mixing.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/mixing.rs):

```rust
/// Keeps, before the page first changes `group`, the undo that puts its volume and mute back as they were.
fn keep_group(page: &PageAudio, group: &'static str) {
    let before = page.engine().group(group);
    page.on_leave(group, move |engine: &AudioEngine| {
        let now = engine.now();
        let _ = engine.set_group_volume(group, ParamChange::Ramp { to: before.volume, duration: 0.02 }, now);
        let _ = engine.set_group_muted(group, before.muted, now);
    });
}
```

Reading the time, analysis and loading go straight to `page.engine()`: only what starts sound or changes shared settings is tracked. The sample's undo list covers group volumes and mutes, the master volume, group effect chains, the listener, the sound options of the page's own names, the rate, and the page's own pause.

### What is playing, and stopping it all

Two calls answer "why is this silent?" on any page. `playing()` lists every sound and stream the engine holds - also the ones your code lost the handle of - each a `PlayingSound` with its id, name, kind (`Sound`, `Stream`, `RawStream`), group, state, `started_at`, `heard_gain` (its volume times its group's and the master's, 0 while muted) and `holds_timeline`. `mix_overview()` gives the master's and every group's volume and mute. From [`layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/layout.rs), the summary every page shows under its state line:

```rust
    let playing = engine.playing();
    let holding = playing.iter().filter(|p| p.holds_timeline).count();
    let mix = engine.mix_overview();
    let groups: Vec<String> = mix.groups.iter().map(|(name, g)| format!("{name} {:.2}{}", g.volume, if g.muted { " MUTED" } else { "" })).collect();
    let lines: Vec<String> = playing
        .iter()
        .map(|p| {
            let kind = match p.kind {
                PlayingKind::Sound => "sound",
                PlayingKind::Stream => "stream",
                PlayingKind::RawStream => "raw stream",
            };
            let state = match &p.state {
                PlayingState::Stream(s) => format!("{s:?}"),
                other => format!("{other:?}"),
            };
            let silent = if p.heard_gain <= 0.0 && matches!(p.state, PlayingState::Sounding | PlayingState::Stream(_)) { " - SILENCED BY THE MIX (group or master at 0 or muted)" } else { "" };
            format!(
                "{} ({kind}, group {}) {state}, heard at {:.2}{}{silent}",
                p.name,
                p.group.as_deref().unwrap_or("-"),
                p.heard_gain,
                if p.holds_timeline { ", HOLDS THE TIMELINE" } else { "" }
            )
        })
        .collect();
```

`stop_playing(id, at)` stops one item by the id `playing()` gives. `stop_all()` stops everything sounding and asked for - every copy (also those started through the platform's sound provider), every play not yet started, every stream and raw stream with its downloads canceled - faded, releases any hold a stream had on the timeline, and leaves the rest of the engine as it is: sounds stay loaded, the timeline runs on, and groups, volumes, mutes and effects are untouched. It returns how many it stopped. From [`demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/demo.rs), the sample's "Stop everything":

```rust
impl Demo {
    /// Stops everything sounding and asked for - the engine's stop_all(): every sound (also those started through
    /// the platform's sound provider), every stream and raw stream, faded; a stream's hold on the timeline is let
    /// go. Settings stay as they are (each page undoes its own when it is left). Returns how many were stopped.
    pub fn stop_everything(&self) -> usize {
        let stopped = self.engine.stop_all();
        self.playing.borrow_mut().forget();
        let mut count = self.stopped_all;
        *count.write() += 1;
        stopped
    }
```

The counter it bumps lets each page reset its own controls; a streaming page, for example, registers `use_on_stop_everything(move || stream.set(None));`. The recipes "Show what is playing and the mix on every page" and "Find out why something is silent" in [BLUEPRINTS-Audio-GettingStarted.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-GettingStarted.md) have the rest.

### Cuts without a click

Sound cut off at a sample that is not 0 pops. Every way the engine cuts sound that is sounding fades it out over `declick` (5 ms) first, from the first moment that can be scheduled, and every way sound comes back fades in: `stop` and `stop_with_fade`, releasing a sound while it plays, the copy limit stopping the oldest copy, a timeline seek (the old position fades out, the new one fades in), a stream's `stop` and `close`, `stop_all()`, pause and resume, the hidden page and its return, a stream the timeline waits for, a rate of 0 and back, an interruption, and the engine dropped. The browser's suspension is a hard stop, so the output fades first and the suspension follows the fade.

**The timeline is not moved by a fade.** It stops where the audio clock stops and goes on from exactly there, so pause and resume keep their alignment however many times you do it. `status()` says `Paused` as soon as the pause is asked for, while the timeline still runs through the fade; to read the time the pause landed at, wait for `timeline_state()` to be `Stopped`. One cut is not de-clicked: a stream that runs dry (an underrun) stops where its samples end, and comes back faded in.

## Loading and playing sounds

Short sounds - clicks, hits, chimes - are loaded whole once and played any number of times as **copies**. Each copy has its own `SoundId`.

### Load a sound once, through the generated client

`load_sound(name, &bytes, SoundOptions).await` decodes a file once and registers it under a name. The engine never fetches, so the application downloads the bytes first with the generated client function of the backend's `[WireFile]` action. AudioDemo's helper returns the loaded sound's `SoundInfo` at once when a sound of that name is loaded already, so a second page that asks does not download again. From [`demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/demo.rs):

```rust
/// Fetches a short sound from the backend (the generated `effect_bytes`) and registers it under `name`, unless a
/// sound of that name is loaded already.
pub async fn ensure_effect(engine: &AudioEngine, name: &str, file: &str, options: SoundOptions) -> Result<SoundInfo, String> {
    if let Some(info) = engine.sound_info(name) {
        return Ok(info);
    }
    let bytes = effects::effect_bytes(file).await.map_err(|e| format!("{file}: {}", e.message()))?;
    engine.load_sound(name, &bytes, options).await.map_err(|e| format!("{file}: {e}"))
}
```

A page loads its sounds in the background as it opens, each into the group it plays in. From [`pages/timing.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/timing.rs):

```rust
    let load = engine.clone();
    use_future(move || {
        let engine = load.clone();
        async move {
            for (name, file) in [("tick", "tick.flac"), ("tock", "tock.flac"), ("kick", "kick.flac"), ("snare", "snare.flac")] {
                if let Err(error) = ensure_effect(&engine, name, file, SoundOptions::in_group("effects")).await {
                    note.set(format!("Error: {error}"));
                }
            }
        }
    });
```

A button pressed before the load has finished gets an error from `play`; no sound plays and nothing breaks. The options given at load apply to every copy: `group`, `volume`, `pan`, `looping` (`SoundLoop::Whole` or `Section`), `copy_limit`, `spatial`, `effects` and `analysis`. `set_sound_options(name, ..)` changes them for copies started from then on; a copy already playing keeps the options it started with.

### Formats and decoders

| Format | Decoded by | Use it for |
| --- | --- | --- |
| FLAC | The browser | **Effects.** Lossless, exactly as long as what was recorded, smaller than WAV, decoded by every current browser |
| WAV | The browser | Effects, when size does not matter: it works the same as FLAC but is larger |
| MP3 | The browser | Avoid for effects: the file carries its encoder's delay and padding, so a browser that does not trim it starts the sound late and loops it with a gap |
| Ogg/Vorbis | Always the crate's own decoder, in thin slices so the page keeps drawing | **Long tracks, streamed.** A short Ogg/Vorbis file can also be loaded whole |
| Ogg/Opus | - | Not supported |

`SoundInfo` reports what each decoded sound holds - sample rate, channels, frames, duration, memory, and which decoder made it. From [`pages/formats.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/formats.rs):

```rust
fn describe(name: &str, info: &SoundInfo) -> String {
    format!("{name}: {} Hz, {} channel(s), {} frames = {:.4} s, {} KB, decoded by {:?}", info.sample_rate, info.channels, info.frames, info.duration, info.memory_bytes / 1024, info.source)
}
```

Bytes that are no sound - an error page, a truncated file, an unknown format - give an `AudioError` that says what went wrong in plain words (`AudioError::BrowserCouldNotDecode` for what the browser's decoder refuses). Show it. From [`formats.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/formats.rs):

```rust
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        let engine = bad.clone();
                        spawn(async move {
                            match engine.load_sound("bad", b"these bytes are text, not a sound file", SoundOptions::default()).await {
                                Ok(info) => note.set(format!("loaded?! {info:?}")),
                                Err(error) => note.set(format!("Error (as it should be): {error}")),
                            }
                        });
                    },
                    "Try bytes that are no sound"
                }
```

A short Ogg/Vorbis loop or sting can be loaded whole: read it with the track action's generated `track_bytes` function and hand it to `load_sound`. A two-minute track loaded whole holds all its decoded samples in memory, so stream long tracks instead. `release_sound(name)` frees a sound you are done with (its copies stop with the de-click fade) and answers whether there was one; `sound_memory()` and `sound_names()` say what is held.

### Play a copy now, or at an exact timeline time

`play(name, at)` starts a copy at timeline time `at` and returns its `SoundId`. Sounds start on **the exact audio sample** the timeline maps their time to. A start "now", or at a time already past, is the first moment that can still be scheduled - the 20 ms schedule lead later. From [`formats.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/formats.rs), copies started now and three placed on a half-second grid:

```rust
            Row {
                button { class: BUTTON, onclick: move |_| { let _ = flac.play("beep-flac", flac.engine().now()); }, "FLAC" }
                button { class: BUTTON, onclick: move |_| { let _ = wav.play("beep-wav", wav.engine().now()); }, "WAV" }
                button { class: BUTTON, onclick: move |_| { let _ = mp3.play("beep-mp3", mp3.engine().now()); }, "MP3" }
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        // The three at exact times half a second apart: the MP3 is late by its padding.
                        let at = all.engine().now() + 0.2;
                        let _ = all.play("beep-flac", at);
                        let _ = all.play("beep-mp3", at + 0.5);
                        let _ = all.play("beep-wav", at + 1.0);
                    },
                    "FLAC, MP3, WAV on a half-second grid"
                }
            }
```

`play_with(name, at, PlayOptions { .. })` gives one copy its own settings: `volume`, `pan`, `position`, `group`, `looping`, `offset` (start partway in), `play_for` (play for a set time), `fade_in` and `effects`. A copy already playing is changed with `set_sound_volume`, `fade_sound`, `set_sound_pan`, `set_sound_position`, `set_sound_effect_param`, `glide_sound_effect_param` and `set_sound_distortion`; `stop(id, at)` stops it with the de-click fade, and `stop_with_fade(id, at, seconds)` with a fade of your length.

### Where a copy is

Never compute a copy's position from the time you asked it to start at: a start "now" is scheduled the schedule lead later, and a play asked for before the first click or while the timeline is paused starts later still. Ask the engine.

| Call | Gives |
| --- | --- |
| `sound_position(id)` | Seconds into the copy for the time being heard: its offset until it starts, round its loop, standing still while the timeline is paused, moving at the timeline's rate; `None` once the copy has ended (played out, stopped, released, cut by a seek or `stop_all()`, stopped by the copy limit, dropped as a late start) |
| `sound_timing(id)` | The copy's timing as scheduled (`playback::CopyTiming`): `start_time` - the **real** start -, `offset`, `duration`, `looping`, `play_for`; `CopyTiming::position_or_start_at(t)` gives the position at any timeline time |
| `is_playing(id)` | Whether the engine still holds the copy; it can stay true a moment after `sound_position` is `None`, while nodes are let go after `cleanup_margin` or an echo's tail |

### Pause one copy

`pause_sound(id, at)` fades one copy out over the de-click time from `at` and holds it there, the engine and everything else running on; `resume_sound(id, at)` goes on from that very position, heard at `at`, faded in. A paused copy stands **outside** the timeline: the engine's pause, a rate change and a timeline seek leave it as it is. `pause_sound` answers false for an id that plays nothing (also a play not started yet), for a copy paused already, or one that ends by `at`; `resume_sound` answers false for a copy that is not paused. The AGENT-README's quick reference:

```rust
engine.pause_sound(id, engine.now());  engine.resume_sound(id, engine.now() + 2.0);  // ONE copy
```

### Limit the copies of a sound

A sound fired every frame must not pile up into a roar. `SoundOptions::copy_limit: Some(CopyLimit { max_copies, when_full })` caps it: `WhenFull::StopOldest` (the default) stops the oldest copy, faded; `WhenFull::IgnoreNew` refuses the new one with `AudioError::CopyLimitReached`. The same file loaded under two names gives two sounds with two limits. From the sample's self-test check [`selftest/checks_mix.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/checks_mix.rs):

```rust
    ensure_effect(engine, "chime-two", "chime.flac", SoundOptions { copy_limit: Some(CopyLimit { max_copies: 2, when_full: WhenFull::StopOldest }), volume: 0.3, ..SoundOptions::default() }).await?;
    ensure_effect(engine, "chime-one", "chime.flac", SoundOptions { copy_limit: Some(CopyLimit { max_copies: 1, when_full: WhenFull::IgnoreNew }), volume: 0.3, ..SoundOptions::default() }).await?;
```

Through the platform's sound provider, a start the copy limit refuses still returns an id - of a copy that never plays.

### Sounds that loop whole

`SoundLoop::Whole` joins a sound's last sample to its first; `SoundLoop::Section { start, end }` loops part of it. A file with fades at its ends leaves a hole at every wrap. Make a looping file a whole number of cycles of every component, with no fades, so the sample after the last is the first again. AudioDemo's file notes explain its two buzzes, from [`backend/AudioDemo.Assets/Audio/AUDIO-FILES.txt`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/backend/AudioDemo.Assets/Audio/AUDIO-FILES.txt):

```text
  buzz.flac              eight harmonics of 110 Hz, 2 s, with a 20 ms fade at each end (for the
                         filter sweep and distortion: NOT for looping whole - the fades make a hole
                         of about 40 ms at every wrap)
  buzz-seamless.flac     the same eight harmonics of 110 Hz, exactly 2 s and NO fades, made for
                         looping whole: 2 s is a whole number of cycles of every harmonic (220 of
                         110 Hz), so the sample after the last is the first again and the loop
                         joins exactly (the circling sound of the positional page)
```

The same rule holds for sounds made in the page: the sample's tone helpers make blocks of a whole number of periods "so that the loop has no seam".

### Play by name from code that knows nothing of audio

The engine registers itself as the platform's clock and sound providers in `codebrix_webplatform::timeline`, so a graphics layer or a game library that knows nothing of the audio crate can play a sound the application loaded, by name, at a timeline time. `clock_provider()` and `audio_provider()` are `Option`s, `None` when nothing is registered. From [`pages/home.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/home.rs):

```rust
use codebrix_audio::browser::SoundOptions;
use codebrix_webplatform::timeline::{audio_provider, clock_provider};
```

```rust
                button {
                    class: BUTTON,
                    onclick: move |_| {
                        // The same sound through the platform's sound provider, by name, half a second from now
                        // (what a graphics layer that knows nothing of audio does).
                        if let Some(provider) = audio_provider() {
                            let _ = provider.play("chime", through_platform.now() + 0.5);
                        }
                    },
                    "Play it through the platform's sound provider in 0.5 s"
                }
```

Through the providers: `now()`, `state()`, `rate()`, `seek(t)`, `seek_count()`, `play(name, at)` and `analysis(at, &AnalysisRequest)`. `EngineOptions::register_providers` switches the registration off. Recipes in [BLUEPRINTS-Audio-LoadingAndPlayingSounds.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-LoadingAndPlayingSounds.md).

## Mixing and effects

### Groups, volumes, mutes and the master

A **group** carries a separate volume, mute, fades, effect chain and analysis for one kind of sound - music, effects, voices. It exists as soon as something names it: `SoundOptions::in_group(name)` when a sound is loaded (every copy plays in it), `StreamOptions::in_group(name)` when a stream is opened, or `PlayOptions.group` for one copy. Gains multiply: group 0.5 and master 0.5 give 0.25.

| Call | Does |
| --- | --- |
| `set_group_volume(name, ParamChange, at)` | `ParamChange::Set(v)` at once or `ParamChange::Ramp { to, duration }`, at timeline time `at` |
| `set_group_muted(name, muted, at)` | Mutes or unmutes, ramped over a few milliseconds so it does not click |
| `fade_group(name, Fade)` | A fade, such as `Fade::linear(start, duration, from, to)` |
| `set_master_volume(ParamChange, at)`, `set_master_muted` | The same for everything heard |
| `group(name)`, `mix_overview()` | Read a group's (or every group's and the master's) volume and mute back |

**Every change happens at its exact timeline time:** scheduled on the audio clock when it can be, otherwise (before audio starts, while paused) as soon as it can be, and placed again whenever the timeline moves or changes rate. A change during a fade goes on from the value the fade has reached.

A volume slider ramps instead of jumping, so the slider's movement does not zipper. From [`pages/mixing.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/mixing.rs):

```rust
            Slider {
                label: "music group".to_string(),
                value: music.volume as f64,
                min: 0.0,
                change: move |v: f64| {
                    keep_group(&e4, "music");
                    let engine = e4.engine();
                    let _ = engine.set_group_volume("music", ParamChange::Ramp { to: v as f32, duration: 0.05 }, engine.now());
                }
            }
```

A fade out for a cut-scene and back in, from the same page:

```rust
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        keep_group(&e2, "music");
                        let engine = e2.engine();
                        let _ = engine.fade_group("music", Fade::linear(engine.now() + 0.05, 2.0, engine.group("music").volume, 0.0));
                    },
                    "Fade the music group out (2 s)"
                }
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        keep_group(&e3, "music");
                        let engine = e3.engine();
                        let _ = engine.fade_group("music", Fade::linear(engine.now() + 0.05, 2.0, 0.0, 1.0));
                    },
                    "Fade it in"
                }
```

Notice `keep_group` before each change: groups are shared, lasting state, and the page puts them back when it is left.

### Cross-fades

`mixing::cross_fade(start, duration, out_volume, in_volume)` gives the two fades of an **equal-power** cross-fade - one track out from `out_volume` to 0, the other in from 0 to `in_volume` - so the change of music has no dip in loudness; half way, each is at 0.707 of full. Open the second stream at volume 0 so both play before the fade, and hand one fade to each stream's `fade()`. From [`mixing.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/mixing.rs):

```rust
use codebrix_audio::browser::{AudioEngine, OggStream, PlayOptions, SoundOptions, StreamOptions};
use codebrix_audio::effects::ParamChange;
use codebrix_audio::mixing::{cross_fade, Fade};
```

```rust
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        // Cross-fade over 3 s from the one heard to the other.
                        if let Some((a, b)) = tracks.peek().as_ref() {
                            let (out, into) = cross_fade(e1.now() + 0.05, 3.0, 1.0, 1.0);
                            let (from, to) = if which() == 0 { (a, b) } else { (b, a) };
                            let _ = from.fade(out);
                            let _ = to.fade(into);
                            which.set(1 - which());
                        }
                    },
                    "Cross-fade to the other track (3 s)"
                }
```

### Pan

Each copy has its own left-right pan, -1 to +1: `PlayOptions { pan: Some(..), .. }` when it starts, `set_sound_pan(id, ..)` while it plays, `SoundOptions.pan` for every copy. A stream takes `StreamOptions::pan` at opening and `set_pan(ParamChange::Ramp { to, duration }, at)` to move it. From [`mixing.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/mixing.rs):

```rust
        Panel { title: "Pan",
            Row {
                for (label, pan) in [("left", -1.0f32), ("centre", 0.0), ("right", 1.0)] {
                    button {
                        class: BUTTON_QUIET,
                        onclick: {
                            let page = e9.clone();
                            move |_| {
                                let at = page.engine().now() + 0.05;
                                for k in 0..4 {
                                    let _ = page.play_with("tick", at + k as f64 * 0.25, PlayOptions { pan: Some(pan), ..PlayOptions::default() });
                                }
                            }
                        },
                        "Four ticks, {label}"
                    }
                }
            }
```

### The browser's built-in effects

Effects are the browser's built-in nodes, described as data in `codebrix_audio::effects` and chained **in order** on a copy (`PlayOptions.effects` or `SoundOptions.effects`), a stream (`StreamOptions.effects`), a group (`set_group_effects`) or the master (`set_master_effects`).

| Effect | What it is | Quirk |
| --- | --- | --- |
| `Filter` | Eight filter types (`FilterType::LowPass`, `HighPass` and the rest), frequency and resonance | - |
| `Echo` | Delay with feedback, wet and dry | In Chrome each repeat after the first comes one render quantum (128 samples) later than its delay |
| `Reverb` | An impulse response as samples (made by the application if it likes) or a loaded sound | A copy is kept until its tail has rung out |
| `Compressor` | Threshold and ratio | The browser adds its own make-up gain, so levels may rise |
| `Distortion` | Amount, wet and dry | Its amount (`EffectParam::Amount`) is no browser parameter: set at once, or glided as a cross-fade between the old and the new curve |

A copy's volume is applied **after** its effects (post-fader). Parameters change at exact times with the `set_*_effect_param` calls - `set_sound_effect_param` for a copy, the group and master forms, and the streams' `set_effect_param` - each taking the effect's index in the chain, an `EffectParam` and a `ParamChange`, or **glide** to a new value from wherever they are with `glide_sound_effect_param`, `glide_group_effect_param`, `glide_master_effect_param` and the streams' `glide_effect_param` - a straight line over `EngineOptions::glide`, for a value changed every frame, which stepped values would zipper.

The imports and a filter sweep at exact times on a looping buzz, from [`pages/effects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/effects.rs):

```rust
use codebrix_audio::browser::{PlayOptions, SoundId, SoundOptions};
use codebrix_audio::effects::{Compressor, Distortion, Echo, Effect, EffectParam, Filter, FilterType, ImpulseResponse, ParamChange, Reverb};
use codebrix_audio::playback::SoundLoop;
```

```rust
                        let filter = Effect::Filter(Filter { q: 8.0, ..Filter::new(FilterType::LowPass, 200.0) });
                        match sweep_sound.play_with("buzz-loop", engine.now(), PlayOptions { effects: Some(vec![filter]), volume: Some(0.7), ..PlayOptions::default() }) {
                            Ok(id) => {
                                // Up to 5 kHz over 4 s from half a second on, then back down.
                                let at = engine.now() + 0.5;
                                let _ = engine.set_sound_effect_param(id, 0, EffectParam::Frequency, ParamChange::Ramp { to: 5000.0, duration: 4.0 }, at);
                                let _ = engine.set_sound_effect_param(id, 0, EffectParam::Frequency, ParamChange::Ramp { to: 200.0, duration: 4.0 }, at + 4.0);
                                sweeping.set(Some(id));
                            }
                            Err(error) => note.set(format!("Error: {error}")),
                        }
```

The `0` in both calls is the effect's index in the copy's chain. An echo and a compressor on a pattern of drums, each copy carrying its own chain:

```rust
                button { class: BUTTON_QUIET, onclick: move |_| { pattern(&echo, vec![Effect::Echo(Echo { delay: 0.375, feedback: 0.45, wet: 0.6, ..Echo::default() })]); }, "Drums with an echo" }
```

```rust
                button { class: BUTTON_QUIET, onclick: move |_| { pattern(&squeeze, vec![Effect::Compressor(Compressor { threshold_db: -40.0, ratio: 20.0, ..Compressor::default() })]); }, "Drums squeezed by a compressor" }
```

A reverb needs no impulse-response file: the page makes two seconds of decaying noise, a little different per side. From [`effects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/effects.rs):

```rust
/// A reverberation's impulse response made in the page: two seconds of decaying noise, a little different per side.
pub fn hall(rate: u32) -> ImpulseResponse {
    let mut seed = 0x1234_5678u32;
    let mut noise = move || {
        seed ^= seed << 13;
        seed ^= seed >> 17;
        seed ^= seed << 5;
        seed as f32 / u32::MAX as f32 * 2.0 - 1.0
    };
    let length = rate as usize * 2;
    let channels = (0..2).map(|_| (0..length).map(|i| noise() * (-(i as f32) / rate as f32 * 3.0).exp()).collect()).collect();
    ImpulseResponse::Samples { sample_rate: rate, channels }
}
```

```rust
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        let at = reverb.engine().now() + 0.05;
                        let effects = vec![Effect::Reverb(Reverb { wet: 0.8, dry: 0.6, ..Reverb::new(hall(reverb.engine().sample_rate() as u32)) })];
                        let _ = reverb.play_with("chime", at, PlayOptions { effects: Some(effects.clone()), ..PlayOptions::default() });
                        let _ = reverb.play_with("snare", at + 1.5, PlayOptions { effects: Some(effects), ..PlayOptions::default() });
                    },
                    "Chime and snare in a hall"
                }
```

An effect chain on a whole group processes every sound of that kind (a radio filter on all voices, an echo on all effects). `set_group_effects(group, &[])` takes it off - and because other pages' sounds play in that group, the page keeps the undo. From [`effects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/effects.rs):

```rust
                        let chain = vec![Effect::Filter(Filter::new(FilterType::HighPass, 1500.0)), Effect::Echo(Echo::default())];
                        match group.engine().set_group_effects("effects", &chain) {
                            Ok(()) => {
                                // Taken off again when the page is left: the other pages' effects are in this group.
                                group.on_leave("effects group chain", |engine| {
                                    let _ = engine.set_group_effects("effects", &[]);
                                });
                                grouped.set(true);
                            }
                            Err(error) => note.set(format!("Error: {error}")),
                        }
```

To change a distortion's amount on copies still to be heard - a drive control the user moves - keep their ids and glide (a cross-fade between the old and the new curve over a frame) or set each. From [`effects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/effects.rs):

```rust
                        for id in by_slider.borrow().iter() {
                            let _ = if glide { engine.glide_sound_effect_param(*id, 0, EffectParam::Amount, value) } else { engine.set_sound_effect_param(*id, 0, EffectParam::Amount, ParamChange::Set(value), engine.now()) };
                        }
```

The recipes "Sweep an effect parameter every frame without stepping" and "Move sources and sweep effect parameters every frame without steps" in [BLUEPRINTS-Audio-MixingAndEffects.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-MixingAndEffects.md) have the whole sweep loop and the measurement that compares the glided form with the stepped one.

## Streaming long tracks from the backend

Music and other long tracks are **streamed**, not loaded. A stream decodes as its bytes arrive, schedules its pieces back to back on exact sample boundaries (through the crate's own continuous resampler when the file's rate is not the audio context's), and discards what has played, so nothing like the whole file is held. Streams are Ogg/Vorbis.

### Open a stream and answer its requests

`open_stream(name, StreamFile::Seekable { size } | StartToEnd, StreamOptions)` gives an `OggStream`. **An `OggStream` never fetches.** It asks for byte ranges and downloads; your application loops over `next_requests()` and answers each request with its generated client functions:

| Request | Answer |
| --- | --- |
| `StreamRequest::FetchRange { id, range }` | The generated ranged function (`<name>_range`), then `provide_range(id, start, &bytes, total_size, etag)`, or `range_failed(id, message)` |
| `StreamRequest::StreamFrom { id, offset }` | In a task of its own: the generated `<name>_stream_from` function, the answer's ETag handed to `stream_answered(id, etag)` first, then `pump` feeding the body's pieces; a failed download is `end_of_bytes(id)` |
| `StreamRequest::Cancel { .. }` | Nothing: the pump sees the download is not wanted any more and stops by itself |

The seekable action's two extra generated functions, adapted from the sample's `frontend/src/generated/api.rs` - build output the build program writes, shown in full in [BLUEPRINTS-Audio-ServingAudioFiles.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-ServingAudioFiles.md) - beside `track_url`, `track_bytes` and `track_stream`:

```rust
    /// `GET /api/tracks/{file}` (open to everyone), a part of the file, with where it sits and the size of the whole file.
    pub async fn track_range(file: &str, range: client::ByteRange) -> ApiResult<client::FilePart> {
        client::send_range(Method::GET, &format!("/api/tracks/{}", encode(file)), None, Auth::Public, range).await
    }

    /// `GET /api/tracks/{file}` (open to everyone), the file's body in pieces from a byte offset to its end.
    pub async fn track_stream_from(file: &str, offset: u64) -> ApiResult<client::ByteStream> {
        client::send_stream_from(Method::GET, &format!("/api/tracks/{}", encode(file)), None, Auth::Public, offset).await
    }
```

The crate's `ByteRange` has the client's three shapes; a three-arm match converts it. AudioDemo opens a stream and spawns its request loop with the crate's `spawn_local`. From [`demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/demo.rs):

```rust
/// The crate's byte range as the platform client's (the same three shapes).
pub fn client_range(range: AudioRange) -> ByteRange {
    match range {
        AudioRange::From { start } => ByteRange::From { start },
        AudioRange::Span { start, length } => ByteRange::Span { start, length },
        AudioRange::Last { length } => ByteRange::Last { length },
    }
}

/// Opens an Ogg/Vorbis stream on a backend track (seekable unless the source is the plain action) and starts its
/// request loop.
pub fn open_track(engine: &AudioEngine, name: &str, source: TrackSource, options: codebrix_audio::browser::StreamOptions) -> Result<OggStream, String> {
    let file = match source {
        TrackSource::Plain(_) => codebrix_audio::browser::StreamFile::StartToEnd,
        _ => codebrix_audio::browser::StreamFile::Seekable { size: None },
    };
    let stream = engine.open_stream(name, file, options).map_err(|e| e.to_string())?;
    if matches!(source, TrackSource::Slow(..)) {
        // The slow action sends its DOWNLOADS slowly and its ranged reads at once (a server slow to stream): read it
        // with open-ended downloads, or it would not be slow (a seekable file is read in bounded ranged reads by
        // default).
        stream.set_sequential_reads(codebrix_audio::track::SequentialReads::OpenEnded);
    }
    serve(stream.clone(), source);
    Ok(stream)
}

/// Starts the request loop of a stream: every request it makes is answered from `source` until it ends, fails, or
/// is stopped or closed. Each download runs in its own task (a loop pass's download is asked for while the one
/// before is still running).
pub fn serve(stream: OggStream, source: TrackSource) {
    spawn_local(serve_loop(stream, source));
}
```

The request loop itself. The sample serves four kinds of backend action (seekable, plain, slow and changing) through one `TrackSource` enum; an application with one seekable action keeps only the `Seekable` arms:

```rust
async fn serve_loop(stream: OggStream, source: TrackSource) {
    while let Some(requests) = stream.next_requests().await {
        for request in requests {
            match request {
                StreamRequest::FetchRange { id, range } => {
                    let range = client_range(range);
                    let answer = match &source {
                        TrackSource::Seekable(file) => tracks::track_range(file, range).await,
                        // No ranged function is generated for a plain action; asking anyway shows what happens
                        // (the server answers the whole file, which the client refuses: range_not_supported).
                        TrackSource::Plain(file) => client::send_range(Method::GET, &tracks::plain_track_url(file), None, Auth::Public, range).await,
                        TrackSource::Slow(file, rate) => tracks::slow_track_range(file, *rate, range).await,
                        TrackSource::Changing(file) => tracks::changing_track_range(file, range).await,
                    };
                    match answer {
                        Ok(part) => stream.provide_range(id, part.start, &part.bytes, part.total_size, part.etag.as_deref()),
                        Err(error) => stream.range_failed(id, &error.message()),
                    }
                }
                StreamRequest::StreamFrom { id, offset } => {
                    let (stream, source) = (stream.clone(), source.clone());
                    spawn_local(async move {
                        let body = match &source {
                            TrackSource::Seekable(file) => tracks::track_stream_from(file, offset).await,
                            TrackSource::Plain(file) if offset == 0 => tracks::plain_track_stream(file).await,
                            TrackSource::Plain(file) => client::send_stream_from(Method::GET, &tracks::plain_track_url(file), None, Auth::Public, offset).await,
                            TrackSource::Slow(file, rate) => tracks::slow_track_stream_from(file, *rate, offset).await,
                            TrackSource::Changing(file) => tracks::changing_track_stream_from(file, offset).await,
                        };
                        match body {
                            // The answer's ETag first: a file replaced on the server since the stream's
                            // earlier answers is noticed (false: this download is not wanted).
                            Ok(mut body) if stream.stream_answered(id, body.etag()) => {
                                if let Err(error) = stream.pump(id, async || body.next().await).await {
                                    web::console_log(&format!("a download of {source:?} broke off: {}", error.message()));
                                }
                            }
                            Ok(_) => {}
                            Err(error) => {
                                web::console_log(&format!("a download of {source:?} failed: {}", error.message()));
                                stream.end_of_bytes(id);
                            }
                        }
                    });
                }
                // The pump sees that the download is no longer wanted and stops by itself.
                StreamRequest::Cancel { .. } => {}
            }
        }
    }
}
```

> [!IMPORTANT]
> Keep the request loop until `next_requests()` gives `None`. A track that played to its end, or failed, keeps waiting, because a later `seek()` - a replay, a scrub back - asks for more; breaking out when the track ends leaves that seek unanswered. The loop ends by itself when the stream is stopped or closed, or the engine dropped. `end_of_bytes(id)` means one download's bytes are all in; it is not a stop.

### Bounded ranged reads

A seekable file is read in **bounded parts**. After the seek planner's few ranged reads (the head of the file, its end, a few probes for a seek), a file of known size is read on from where it plays with ranged reads - 16 KiB first after each start, seek and loop pass, each next one twice the one before, up to 256 KiB - **one at a time**, the next asked for only while fewer than `StreamOptions::max_pending_bytes` (256 KiB) wait undecoded. The parts cover the file exactly; a seek or a finished loop pass takes back or cancels the one outstanding, and while the engine is paused nothing is asked for. So answering `FetchRange` inline, awaiting it as the loop above does, is enough.

Why bounded: a browser does **not** hold an open-ended download back while its reader is slow - the whole rest of the file arrives at once - so an open-ended `StreamFrom` would download the rest of the file at every start, seek and loop pass. `StreamFrom` is asked for only for a file served without `CanSeek`, and for a stream told to use open-ended reads with `set_sequential_reads(SequentialReads::OpenEnded)` right after opening it (AudioDemo does that only for its deliberately slow action). `SequentialReads::Spans { span, budget }` tunes the bounded reads instead; `sequential_reads()` says which mode a stream is in.

A part's answer that does not begin at the byte asked for, or brings nothing before the file's end, fails the stream; a new ETag in it is a file that changed.

### A file that cannot seek

A track from a plain `[WireFile]` action is opened with `StreamFile::StartToEnd`. It only ever asks for `StreamFrom { offset: 0 }`, answered with the action's generated `<name>_stream` function. It plays from its start; a seek downloads it again from its start and decodes up to the sample. Opened as seekable instead, its ranged reads fail clearly: the server answers the whole file, which the client refuses with `range_not_supported`. Serve long tracks with `CanSeek`.

### Start, show, seek, stop

| Want | Call |
| --- | --- |
| Start partway in | `StreamOptions::start_at` (track seconds) at opening |
| Jump | `stream.seek(s)`: lands on the exact sample asked for, with a few ranged reads; `seek_with(s, TrackStart)` places it anew |
| Show progress | `position()` (seconds, as heard), `duration()` (`None` until the length is known), `state()` |
| Show buffering | `queued_ahead()` (held decoded), `processed_ahead()`, `scheduled_buffers()`, `requests_made()` |
| Read the file's tags | `comments()` (the Vorbis comments) |
| React to what happens | `take_events()`: `Ready`, `LengthKnown`, `Underrun`, `Recovered { skipped }`, `TimelineMustWait`, `TimelineMayResume`, `LoopPassStarted { pass }`, `Ended`, `Failed` |
| Silence it | `stop(at)` (with the de-click fade; a stopped stream is let go once it has played out) |
| Silence and forget it | `close()` |
| Fade in from its first sound | `fade_in_at_start(seconds)`, right after opening |

A progress bar and status line, read from the stream every frame. From [`pages/streaming.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/streaming.rs):

```rust
    let position = current.as_ref().and_then(|s| s.position());
    let duration = current.as_ref().and_then(|s| s.duration());
    let progress = match (position, duration) {
        (Some(p), Some(d)) if d > 0.0 => p / d,
        _ => 0.0,
    };
    let state = current.as_ref().map(|s| format!("{:?}", s.state())).unwrap_or_else(|| "no stream".to_string());
    let held = current.as_ref().map(|s| (s.queued_ahead(), s.scheduled_buffers(), s.requests_made()));
    let comments = current.as_ref().map(|s| s.comments()).unwrap_or_default();
```

The stream's events, collected in the page's render (which runs every frame) with `peek()`, so the render does not subscribe to the signal it writes:

```rust
    if let Some(s) = stream.peek().as_ref() {
        let new = s.take_events();
        if !new.is_empty() {
            let mut list = events.write();
            for e in new {
                list.push(format!("{:.2} {e:?}", engine.now()));
            }
            let excess = list.len().saturating_sub(10);
            list.drain(..excess);
        }
    }
```

`fade_in_at_start(seconds)` fades the stream's first sound in from silence over that time **from the timeline time its first sample is heard**, whenever that turns out to be. A `fade()` or volume ramp from "now" cannot promise that for a stream that begins when ready: asked for before the first click or before the bytes arrive, it has run its course by the time the stream is heard. The AGENT-README's quick reference:

```rust
    let music = engine.open_stream("music", StreamFile::Seekable { size },
        StreamOptions::in_group("music"))?;        // answer next_requests()
    music.fade_in_at_start(2.0);                   // from its first sound, whenever that is
```

### Pause one stream

`OggStream::pause(at)` and `resume(at)` hold one stream while the rest of the engine runs on - a game's pause menu stops its music while the menu's own sounds keep playing. A paused stream keeps everything it holds (its decoded audio, its place in the file, its reads and its ETag), asks the backend for nothing, holds no timeline, and is not in the analysis; `resume(at)` goes on from the exact sample it was paused at, heard at `at`, faded in. Like a paused copy, it stands outside the timeline. Never pause music by stopping it and opening it again from its position: that means new reads, a new download and a gap.

```rust
    music.pause(engine.now());  music.resume(engine.now() + 2.0);  // ONE stream, from the same sample
```

### Loops

`options.track.looping` takes `TrackLoop::WholeTrack` or `TrackLoop::Section { start, end }` (track seconds). Loops are gapless; the loop start is asked for a few seconds early and nothing of the file is kept between passes; each pass gives `TrackEvent::LoopPassStarted`. With a section, the intro (0 to `start`) plays once, then the section repeats - game or menu music. `set_looping(TrackLoop::Off)` later lets the track end after the pass it is in. A loop section that lies past the file's end is fitted to it. From [`pages/loops.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/loops.rs):

```rust
    let mut play = {
        let page = page.clone();
        move |file: &str, looping: TrackLoop| {
            if let Some(old) = stream.peek().as_ref() {
                old.close();
            }
            passes.set(0);
            let mut options = StreamOptions::in_group("music");
            options.track.looping = looping;
            match page.open_track("loop", TrackSource::Seekable(file.to_string()), options) {
                Ok(s) => stream.set(Some(s)),
                Err(error) => note.set(format!("Error: {error}")),
            }
        }
    };
```

```rust
                button { class: BUTTON, onclick: move |_| play("music.ogg", TrackLoop::Section { start: 10.0, end: 40.0 }), "music.ogg: intro, then 00:10-00:40 repeating" }
```

### Underruns: when the network falls behind

When a download or the decoding falls behind, the stream's `underrun` policy decides what happens.

| Policy | Behavior | Events |
| --- | --- | --- |
| `UnderrunPolicy::RunOn` (default) | The timeline runs on; the stream goes silent and rejoins in position | `Underrun`, then `Recovered { skipped }` |
| `UnderrunPolicy::WaitForTrack` | The timeline - and every sound - waits for the stream (status `WaitingForStream`), also shortly before a stream's start time when too little of it has arrived, so that it begins on time | `TimelineMustWait`, `TimelineMayResume` |

From [`streaming.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/streaming.rs), the same track from the sample's deliberately slow action under each policy:

```rust
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| s3(TrackSource::Slow("music.ogg".to_string(), 3000), StreamOptions::in_group("music")),
                    "Slow server, the timeline runs on"
                }
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        let mut options = StreamOptions::in_group("music");
                        options.track.underrun = UnderrunPolicy::WaitForTrack;
                        s4(TrackSource::Slow("music.ogg".to_string(), 3000), options);
                    },
                    "Slow server, the timeline waits"
                }
```

A stream that holds the timeline gives up waiting for good after `longest_wait` (10 s) in one stretch (`EngineEvent::StreamStoppedWaiting`), so a stream nobody serves any more never stops everything forever. A stream's `track` options also set how much is **held** decoded ahead (`buffer_ahead`, 4 s: the network protection) and how much is **processed** ahead and handed to the browser (`schedule_ahead`, 0.3 s).

### A file that changes on the server

The stream compares the ETag of every answer - ranged reads, and downloads through `stream_answered`. A start or seek that has decoded nothing yet is planned again (twice at most); otherwise, and when the file keeps changing, the stream fails with "the file changed between two requests" (`TrackEvent::Failed`) instead of decoding a mixture of old and new bytes. AudioDemo proves it with an action whose ETag differs in every answer. From [`TracksController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/backend/AudioDemo.Api/Controllers/TracksController.cs):

```csharp
    [HttpGet("changing/{file}")]
    [WireFile(CanSeek = true)]
    public IActionResult ChangingTrack(string file)
    {
        AudioFile track = library.GetTrack(file);
        if (track == null) return NotFoundProblem(file);
        int change = Interlocked.Increment(ref changes);
        return PhysicalFile(track.Path, track.ContentType, null, new EntityTagHeaderValue("\"changing-" + change + "\""));
    }
```

A file whose sample positions do not begin at 0 - a recording cut out of a live stream, whose granule positions go on from the broadcast - needs nothing: it plays as a track of its own, position 0 is its first sample, `duration()` is its own length, and seeks, `start_at` and loop points count from its start.

The engine decodes streams on the page's main thread in slices of `EngineOptions::decode_budget_ms` per frame. The recipes on measuring decoding speed, streaming for minutes without drift, the slow action and every check of this section are in [BLUEPRINTS-Audio-StreamingLongTracks.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-StreamingLongTracks.md).

## The timeline, timing and sync

The engine runs **one continuous timeline**, shared through the platform's crate with anything that draws. Before audio starts it runs on frame time; afterwards the audio clock drives it. Everything you schedule is placed on it.

### Read the timeline

| Call | Gives |
| --- | --- |
| `now()` | The time **as heard**: the reported output delay taken off |
| `time_at_frame(ms)` | The time for an animation-frame timestamp - what a picture should use |
| `status()` | `NotStarted`, `Running`, `Paused`, `Interrupted`, `WaitingForStream` or `Closed` |
| `timeline_state()` | The platform's own `TimelineState` (`codebrix_audio::timeline::TimelineState` is the same type, re-exported) |
| `rate()`, `seek_count()` | The rate, and the timeline's moves so far (at least 1; it changes only when the timeline jumps) |
| `output_delay()`, `reported_output_delay()` | The delay taken off, and what the browser reports for the device |
| `audio_started()`, `sample_rate()` | Whether audio has started, and the audio context's sample rate |

From [`pages/timeline.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/timeline.rs), a read-out of all of it:

```rust
        Panel { title: "State",
            p { class: READOUT, "status {engine.status():?}   timeline {engine.timeline_state():?}   time as heard {clock(engine.now())}   rate {engine.rate():.2}   seek count {engine.seek_count()}" }
            p { class: READOUT, "output delay taken off {engine.output_delay() * 1000.0:.1} ms   context sample rate {engine.sample_rate()} Hz   track position {position.map(clock).unwrap_or_else(|| \"-\".to_string())}" }
```

The browser's audio clock reaches the page in uneven steps (the audio device's callback). The engine reads it through a fit against performance time that never runs backwards and corrects itself slowly, so the time runs smoothly frame to frame. **Draw from `time_at_frame(frame timestamp)`, never from the raw audio clock.**

### Pause, resume and seek the whole timeline

`pause()` and `resume()` stop and restart the timeline and every sound with it - faded, keeping their alignment however many times. `seek(s)` moves it. From [`timeline.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/timeline.rs):

```rust
                button { class: BUTTON_QUIET, onclick: move |_| back.seek(back.now() - 10.0), "Timeline -10 s" }
                button { class: BUTTON_QUIET, onclick: move |_| ahead.seek(ahead.now() + 10.0), "Timeline +10 s" }
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        let at = tick.engine().now() + 0.1;
                        for k in 0..8 {
                            let _ = tick.play("tock", at + k as f64 * 0.5);
                        }
                    },
                    "Eight tocks on the timeline"
                }
```

What a real seek does to each kind of sound:

| Kind | On a timeline seek |
| --- | --- |
| Loaded sounds already sounding | Stop |
| Plays waiting for a time at or after the new position | Kept and placed again, heard when the timeline reaches their time |
| Plays the jump passed over | Dropped |
| Ogg/Vorbis streams | Move with the timeline by their placement and rejoin in position when their bytes arrive; an ended stream plays again when the new position is inside it |
| Streams opened with `follow_timeline_seek` false | Carry on where they are, uncut |
| Raw streams | End (open a new one) |
| Scheduled volume and effect changes | Placed again at their timeline times |

A seek to within a millisecond of the time the timeline reads changes nothing at all. `seek_count()` grows by one for every real seek, so a follower compares it frame to frame and treats only a change as a jump. **Never call `seek()` every frame to keep something in step:** each real seek stops what sounds. Follow `now()` or `time_at_frame()` instead.

### Rate

`set_rate(r)` changes the speed of the timeline and every playing sound at the same sample, timed a few milliseconds ahead on the audio clock. Pitch follows. Rate 0 stands still like a pause: the sound fades out, the timeline stops and `status()` is `Paused`. The rate is shared engine state, so a page that changes it puts it back. From [`timeline.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/timeline.rs):

```rust
            Row {
                for rate in rates {
                    button {
                        class: BUTTON_QUIET,
                        onclick: {
                            let page = page.clone();
                            move |_| {
                                // The rate of the whole engine: put back to 1 when the page is left.
                                page.engine().set_rate(rate);
                                page.on_leave("rate", |engine| engine.set_rate(1.0));
                            }
                        },
                        "rate {rate}"
                    }
                }
            }
```

### Scheduling at exact times

A rhythm must be exact whatever the page's frames do. Schedule every beat **ahead** on the timeline: each lands on its sample, and the frames only decide when a beat is asked for, never when it sounds. For a fixed pattern, schedule it all at once. From [`pages/timing.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/timing.rs):

```rust
                button {
                    class: BUTTON_QUIET,
                    onclick: move |_| {
                        // Kick on every beat, snare on beats 2 and 4, ticks on the off-beats: two bars.
                        let start = drums.engine().now() + 0.3;
                        let beat = 60.0 / TEMPO;
                        let mut lines = Vec::new();
                        for k in 0..8 {
                            let at = start + k as f64 * beat;
                            let _ = drums.play("kick", at);
                            if k % 2 == 1 {
                                let _ = drums.play("snare", at);
                            }
                            let _ = drums.play("tick", at + beat / 2.0);
                            lines.push(format!("beat {} at {}", k + 1, clock(at)));
                        }
                        scheduled.set(lines);
                    },
                    "Play a two-bar drum pattern"
                }
```

For something that repeats as long as the user wants - a metronome - run a look-ahead scheduler: every frame, schedule each beat that falls in the next half second and is not yet scheduled. From the same page:

```rust
    // The running metronome: every frame, every beat that falls in the next half second and is not yet scheduled is
    // scheduled at its exact time (the usual look-ahead scheduler; the frames only decide WHEN a beat is asked for,
    // never when it sounds).
    let looper = page.clone();
    use_future(move || {
        let page = looper.clone();
        let engine = page.engine().clone();
        async move {
            let mut next_beat: Option<(u64, f64)> = None;
            loop {
                web::next_frame().await;
                if !running() {
                    next_beat = None;
                    continue;
                }
                let now = engine.now();
                let (mut index, mut at) = next_beat.unwrap_or((0, now + 0.1));
                while at < now + 0.5 {
                    let name = if index % 4 == 0 { "tock" } else { "tick" };
                    let _ = page.play(name, at);
                    index += 1;
                    at += 60.0 / TEMPO;
                }
                next_beat = Some((index, at));
            }
        }
    });
```

Each copy goes through `PageAudio`, so leaving the page stops the beats already scheduled. While the page is hidden no frames come and the loop schedules nothing.

### Place a stream at a timeline time

A stream opened with `start: TrackStart::At(t)` begins at timeline time `t` (from `start_at`), and the sample heard at timeline time T is its sample for T - before and after the first click, through every timeline seek, its end and failures. Music that must stay in step with pictures is placed this way. A stream opened `WhenReady` (the default) is placed when its first samples are heard. From [`pages/analysis.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/analysis.rs):

```rust
            // Placed on the timeline half a second from now, so that where each click falls is known.
            let start = page.engine().now() + 0.5;
            let mut options = StreamOptions { start: TrackStart::At(start), ..StreamOptions::in_group("music") };
            options.track.looping = looping;
```

### Beats

`analysis(..)` reports beats stamped at their **own** time: the start of the beat's attack in the decoded samples, found to within about a millisecond, and given only once it is final, so the answer for the time being heard never changes. `beat` is true from the beat's own time for one frame (1/60 s), never before it: a picture polling every frame sees each beat in the first frame at or after it. For exact timing use `Analysis::last_beat_at` (the latest beat at or before the time) and `Analysis::next_beat_at` (the first after it, once analyzed): flash or count down exactly on them. From [`analysis.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/analysis.rs), a flash lit for a tenth of a second from the stamp:

```rust
    // BEAT is timed from the detector's stamp: lit for a tenth of a second from last_beat_at.
    let beat_lit = last_beat.is_some_and(|b| at >= b && at - b < MARK);
```

Measure a picture's lateness as the time drawn minus the beat's stamp, not against when the flag was first seen. Where a compressed file's sound begins with the encoder's pre-echo - faint sound a few milliseconds before the attack, as before an Ogg/Vorbis click - the beat is stamped where the pre-echo begins.

### Calibration: picture against sound

What is left after the stamp is the device's: the output delay the browser reports may not be the real one (a wireless headset adds its own), and a picture reaches the screen a frame or more after it is drawn. Two settings correct it.

- **The application offset**, `set_application_offset(s)`. Pictures are told a time `s` **later** than the sound being heard, so what they draw happens `s` earlier against the sound. If your picture is late against the sound by 80 ms, set +0.080. It moves no sound, is **not** a seek (`seek_count()` does not change), and is taken over gradually (`offset_glide`, 0.2 s of offset per second), so the time reported never jumps or runs backwards. `application_offset()` is what was asked for; `application_offset_in_use()` is what is in use while it glides. Best set by the user with a slider against a click track.
- **The output delay**, `set_output_delay(OutputDelay::Reported | Fixed(s) | Zero)`, for a device whose reported figure is wrong.

Both are settings of the listener's equipment, not of a page. AudioDemo keeps the offset in the browser's local storage and puts it into `EngineOptions::application_offset` at the next start-up. From [`demo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/demo.rs):

```rust
    /// Sets the calibration offset (milliseconds): the engine takes it over gradually, and it is kept in the
    /// browser's local storage for the next visit.
    pub fn set_offset_ms(&self, ms: i32) {
        let ms = ms.clamp(-300, 300);
        self.engine.set_application_offset(ms as f64 / 1000.0);
        web::store(OFFSET_KEY, &ms.to_string());
        let mut offset = self.offset_ms;
        offset.set(ms);
    }
```

The recipes on hidden pages, metronomes, beat flashes, measuring a beat indicator's lateness against clicks at known times, and choosing the output delay are in [BLUEPRINTS-Audio-TimelineTimingAndSync.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TimelineTimingAndSync.md).

## Positional sound

Sounds can come from places around a listener: louder near, panned by direction.

- **The listener** is set with `set_listener(Listener::looking_at(position, target, up))`, or left at its default (at the origin, looking ahead). Axes are meters, right-handed, +X right, +Y up, -Z forward, so a 3D camera's position, forward and up fit unchanged.
- **A positioned sound** is loaded with `SoundOptions::spatial: Some(SpatialOptions::default())` and played with `PlayOptions::position`; a stream takes `StreamOptions` `position` and moves with `OggStream::set_position`.
- **Panning** is equal-power by default; `PanningQuality::HeadModelled` is best on headphones. **Distance models** are `Inverse` (default), `Linear` and `Exponential`.

> [!TIP]
> Use mono files for positioned sounds. The panner places one point, and a stereo file's own left-right image is mixed into it.

The listener is shared engine state: a page sets it and keeps the undo. Sounds are loaded as positioned; the circling sound is the seamless buzz made to loop whole. From [`pages/positional.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/positional.rs):

```rust
            let _ = engine.set_listener(Listener::default());
            page.on_leave("listener", |engine| {
                let _ = engine.set_listener(Listener::default());
            });
```

```rust
            for (name, file, looping) in [("orbit", "buzz-seamless.flac", SoundLoop::Whole), ("step", "step.flac", SoundLoop::Off)] {
                let options = SoundOptions { spatial: Some(SpatialOptions::default()), looping, ..SoundOptions::in_group("effects") };
                if let Err(error) = ensure_effect(&engine, name, file, options).await {
                    note.set(format!("Error: {error}"));
                }
            }
```

Footsteps at fixed points - left, right, near ahead, far ahead:

```rust
                        let at = steps.engine().now() + 0.1;
                        for (k, position) in [[-3.0, 0.0, 0.0], [3.0, 0.0, 0.0], [0.0, 0.0, -1.0], [0.0, 0.0, -8.0]].into_iter().enumerate() {
                            for s in 0..3 {
                                let _ = steps.play_with("step", at + k as f64 * 1.5 + s as f64 * 0.4, PlayOptions { position: Some(position), ..PlayOptions::default() });
                            }
                        }
```

A moving source is moved **every frame** with `set_sound_position(id, [x, y, z])`. The engine glides the source to each new position over `EngineOptions::glide` (one frame) where the browser has the panner's position parameters, so 60 moves a second do not step; the listener glides the same way. From [`positional.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/positional.rs):

```rust
    // Every frame the circling sound moves on: once round in 8 s, 3 m from the listener. The engine glides it to each
    // new position over a frame, so the 60 moves a second do not step (start the page with ?glide=0 to hear the steps).
    let mover = engine.clone();
    use_future(move || {
        let engine = mover.clone();
        async move {
            loop {
                web::next_frame().await;
                if let Some(id) = circling() {
                    let a = (engine.now() / 8.0 * std::f64::consts::TAU) % std::f64::consts::TAU;
                    angle.set(a);
                    let _ = engine.set_sound_position(id, [3.0 * a.sin(), 0.0, -3.0 * a.cos()]);
                }
            }
        }
    });
```

Switching between equal-power and head-modelled panning goes through `set_sound_options(name, ..)` and takes effect for copies started from then on. A listener that follows a moving 3D camera is the subject of the SoundAndPicture sample (see [Sound and picture in step](#sound-and-picture-in-step)). Recipes in [BLUEPRINTS-Audio-PositionalSoundAndAnalysis.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-PositionalSoundAndAnalysis.md).

## Analysis

`engine.analysis(at, source, waveform_samples, spectrum_bands)` gives the waveform, spectrum, loudness and beats of what is heard - no canvas needed. `source` is `None` for everything heard, or the name of a sound, a stream or a group. The analysis is computed from the decoded samples (after any processing hook: what is heard) and looked up by timeline time, so it is exactly in step with what is heard. Its window is **centered** on the time asked for, and it may look a little ahead.

| Field | Is |
| --- | --- |
| `waveform` | The requested number of samples, -1 to 1 |
| `spectrum` | The requested number of bands |
| `loudness`, `beat_strength` | Levels for meters |
| `beat` | True from a beat's own time for one frame |
| `last_beat_at`, `next_beat_at` | The exact times of the latest and the next beat (only in the crate's own `Analysis`) |
| `time` | The timeline time analyzed |

"Everything heard" means gains applied; fades in progress, panning and the built-in effects are not included. The platform's sound provider gives the same data through `AudioProvider::analysis` and an `AnalysisRequest`, without the two beat-time fields.

AudioDemo draws the waveform as a line of block characters and the levels and bands as HTML `meter` elements, because its Content-Security-Policy forbids inline styles. From [`analysis.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/analysis.rs):

```rust
/// A waveform of -1..1 values as one line of block characters.
fn wave_text(waveform: &[f32]) -> String {
    const LEVELS: [char; 8] = ['\u{2581}', '\u{2582}', '\u{2583}', '\u{2584}', '\u{2585}', '\u{2586}', '\u{2587}', '\u{2588}'];
    waveform.iter().map(|v| LEVELS[(((v.clamp(-1.0, 1.0) + 1.0) / 2.0) * 7.0).round() as usize]).collect()
}
```

```rust
    let at = engine.now();
    let analysis = engine.analysis(at, source().name(), 48, 16);
    let beat_now = analysis.as_ref().is_some_and(|a| a.beat);
```

```rust
        Panel { title: "Now",
            if let Some(a) = analysis {
                p { class: "font-mono text-lg leading-none text-indigo-700", "{wave_text(&a.waveform)}" }
                p { class: READOUT, id: "analysis-numbers", "loudness {a.loudness:.3}   beat strength {a.beat_strength:.3}   analysis at {a.time:.3}" }
                Bar { value: a.loudness as f64, label: "loudness".to_string() }
                Bar { value: a.beat_strength as f64, label: "beat strength".to_string() }
                for (k, band) in a.spectrum.iter().enumerate() {
                    Bar { value: *band as f64, label: format!("band {k}") }
                }
            } else {
                p { class: READOUT, id: "analysis-numbers", "nothing to analyse" }
            }
        }
```

The page's source choice maps to the `source` argument (`None`, `Some("music")`, `Some("effects")`). Count beats by their stamps (`last_beat_at`: every beat, exactly); a page polling the one-frame flag can miss one when a frame is late. Test sounds that need no analysis can turn it off with `SoundOptions { analysis: false, .. }`, which keeps the engine's work down. A canvas visualizer that reads the analysis through the platform's provider is in the [graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) chapter.

## Raw samples and processing hooks

The application can hand the engine sound it makes itself. The engine records nothing (no microphone), plays no MIDI and synthesizes nothing of its own, but your samples go through the same path as a decoded file: resampled, exactly scheduled, analyzed. Samples are planar `f32`, one `Vec` per channel.

### A finished block, as a sound

`add_samples(name, SampleBlock::new(rate, channels)?, options)` registers a block like a decoded file; play it by name. Compute it at the engine's `sample_rate()` so no resampling is needed. From [`pages/raw.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/raw.rs):

```rust
                        let rate = tone.engine().sample_rate();
                        // A second of a bell-like tone made here: 660 Hz and its octave, decaying.
                        let samples: Vec<f32> = (0..rate as usize).map(|i| {
                            let t = i as f32 / rate;
                            ((t * 660.0 * std::f32::consts::TAU).sin() + 0.5 * (t * 1320.0 * std::f32::consts::TAU).sin()) * 0.3 * (-t * 3.0).exp()
                        }).collect();
                        match SampleBlock::new(rate as u32, vec![samples]).map_err(|e| e.to_string()).and_then(|b| tone.engine().add_samples("made-tone", b, SoundOptions::in_group("effects")).map_err(|e| e.to_string())) {
                            Ok(_) => { let _ = tone.play("made-tone", tone.engine().now()); }
                            Err(error) => note.set(format!("Error: {error}")),
                        }
```

### Raw streams: pushed or pulled

`open_raw_stream(name, rate, channels, StreamOptions)` gives a `RawStream`, fed one of two ways:

- **Pushed:** `push` or `push_interleaved` while `wants_seconds()` is above 0, up to `wants_until()`, the buffer-ahead time ahead. Something pushed 4 s ahead is heard 4 s later.
- **Pulled:** `set_source(Some(Box<dyn SampleSource>))` installs a closure `(position, rate, &mut channels) -> frames written`. The engine asks it for the next samples only the schedule-ahead time before they are heard, so a change of what it makes is heard about 0.3 s later. Fewer samples than asked for end the stream after them.

For a generator that must answer changes, pull. From [`raw.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/raw.rs), a synthesized chord whose key the user changes while it plays:

```rust
/// The synthesised stream's sample rate.
const SYNTH_RATE: u32 = 44_100;

/// The chord's two keys: the label and the factor on its notes.
const KEYS: [(&str, f64); 2] = [("A minor", 1.0), ("D minor", 4.0 / 3.0)];

/// The gliding chord at sample `n` (of `SYNTH_RATE`), its notes times `key`.
pub fn chord_sample(n: u64, key: f64) -> f32 {
    let t = n as f64 / SYNTH_RATE as f64;
    let glide = 1.0 + 0.06 * (t * 0.25 * std::f64::consts::TAU).sin();
    let tone = |f: f64| (t * f * key * glide * std::f64::consts::TAU).sin();
    ((tone(220.0) + tone(261.63) + tone(329.63)) * 0.12) as f32
}
```

```rust
                        let running = synth.peek().clone();
                        if let Some(s) = running {
                            // Stop means stop: silenced now (with the engine's short fade), not finish_input() -
                            // "no more samples" - which would let what was made play out.
                            s.stop(start_synth.engine().now());
                            synth.set(None);
                            return;
                        }
                        match start_synth.open_raw_stream("synth", SYNTH_RATE, 1, StreamOptions::in_group("music")) {
                            Ok(s) => {
                                // A pulled source: the engine asks for the next samples shortly before they are
                                // heard; the key is read then, so a change of key is heard about 0.3 s later.
                                let key = source_key.clone();
                                s.set_source(Some(Box::new(move |position: u64, _rate: u32, channels: &mut [Vec<f32>]| {
                                    let factor = KEYS[key.get()].1;
                                    let frames = channels[0].len();
                                    for (i, v) in channels[0].iter_mut().enumerate() {
                                        *v = chord_sample(position + i as u64, factor);
                                    }
                                    frames
                                })));
                                synth.set(Some(s));
                            }
                            Err(error) => note.set(format!("Error: {error}")),
                        }
```

> [!WARNING]
> Ending a raw stream's input is not stopping it. `finish_input()` says no more samples will come and lets what was given **play out** - seconds of it. `stop(at)` silences the stream with the de-click fade; `close()` silences and forgets it.

### A processing hook on a streamed track

`set_processor(Some(Box::new(closure)))` on an `OggStream` (or a `RawStream`) runs your function on the stream's samples as they are processed: `(position, rate, &mut channels)` for each piece, the schedule-ahead time (0.3 s) before it is heard, after the loop cuts, with its track position - however much of the track is held decoded ahead. A bit crusher switched on and off through an `Rc<Cell<bool>>`, from [`raw.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/pages/raw.rs):

```rust
                        match start_hook.open_track("hooked", TrackSource::Seekable("music.ogg".to_string()), StreamOptions::in_group("music")) {
                            Ok(s) => {
                                let on = crush.clone();
                                // A bit crusher: the samples rounded to 16 levels while it is switched on.
                                s.set_processor(Some(Box::new(move |_position: u64, _rate: u32, channels: &mut [Vec<f32>]| {
                                    if on.get() {
                                        for channel in channels.iter_mut() {
                                            for v in channel.iter_mut() {
                                                *v = (*v * 8.0).round() / 8.0;
                                            }
                                        }
                                    }
                                })));
                                hooked.set(Some(s));
                            }
                            Err(error) => note.set(format!("Error: {error}")),
                        }
```

What a hook can and cannot do: the samples are made **ahead** of what is heard, on the page's main thread. That is right for synthesized or rendered sound - tones, rendered music, procedural ambience - and wrong for an instrument that must answer a key within milliseconds. A hook's change is heard about the schedule-ahead time (plus the output delay) later; set `track.schedule_ahead` to `buffer_ahead` for the most protection against a main-thread stall, at the cost of slower response. **Never call the engine from inside a hook or a pulled source** - the platform's providers then give their last values.

### Your own browser nodes

`audio_context()` gives the engine's audio context, so you can create nodes of your own in it; leave its state (suspend, resume, close) to the engine. `connect_output(&node)` and `disconnect_output(&node)` also send everything heard into a node of yours - a meter, a recorder. `context_time_for(t)` gives the audio-context time at which sound for timeline time `t` starts, so a node of your own can start in step with the engine's sounds. Name the `web-sys` features for the nodes you create in the frontend's `Cargo.toml`. The recorder in [Testing audio in the page](#testing-audio-in-the-page) uses all three. Recipes in [BLUEPRINTS-Audio-RawSamplesAndProcessing.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-RawSamplesAndProcessing.md).

## Sound and picture in step

The Audio add-in and the WebGpu family know nothing of each other; they meet in one place, the shared timeline of the platform's crate, `codebrix_webplatform::timeline`. The audio engine registers itself there as the clock provider and the sound provider, and graphics code looks the providers up each frame. That gives three things without either library depending on the other:

- a picture drawn at the timeline's time for its frame, so it follows the sound, through pauses, seeks and rate changes (`seek_count()` tells a follower when the timeline jumped);
- sounds started from the picture's own events, by name, at exact timeline times, through `audio_provider().play(name, at)`;
- visualizers that read `analysis(..)` at the frame's timeline time.

Graphics code must also work in an application with no audio engine at all: with nothing registered, the canvas clock runs on frame time, the frame's analysis is `None`, and sound cues do nothing. The application chooses which clock **controls** the timeline - the canvas clock, with its transport, or the audio engine. The [graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) chapter walks through it with the SoundAndPicture sample of the platform repository: one controlling clock and a transport, music placed on the timeline, sounds at named points of a clock, a visualizer from the analysis, and positional sound from the scene's camera. The recipes are in the platform repository's [BLUEPRINTS-SoundAndPictureInStep.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SoundAndPictureInStep.md).

## Testing audio in the page

Sound is one of the things only a real browser can show. AudioDemo checks it with an **in-page self-test**: an ordinary page of the application that, when the address carries `?selftest`, runs every check of the engine without a person, records what the engine actually played, measures it, writes one PASS or FAIL line per check (with what was measured) to the page and the browser console, and ends with the page's title "DONE n passed, m failed" - which a headless browser's debugging endpoint can read. What the self-test cannot judge is how it **sounds** - the realism of positions, the quality of effects, the feel of sync with a picture; those are for a person, by ear, on the sample's pages.

### The self-test page and its switches

From [`frontend/src/selftest/mod.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/mod.rs), the switches it reads after `?selftest`:

```rust
//! Address switches (with `?selftest`, read at start-up):
//!   &quick            the long checks shortened (the long stream 30 s instead of 130 s)
//!   &only=a,b         only the checks whose names start with one of these
//!   &hide             also the page-hidden check: the page asks its driver (over the debugging protocol) to put it in
//!                     the background and back ("ACTION hide" / "ACTION show" in the console)
//!   &click            audio is not allowed to start by itself: the page asks its driver for a click ("ACTION click")
//!                     after checking what happens before audio starts
```

Every check is an `async fn(&Ctx) -> Outcome`, where `Outcome` is `Result<String, String>` (details either way), so `?` turns any error into a FAIL. Waits are `await`s on timers with a time limit, never blocking, so the engine's frame loop keeps running while a check waits:

```rust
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

The run ends with the summary in the title, from the same file:

```rust
    let recorded = ctx.recorder.as_ref().map_or_else(|| "no recorder".to_string(), Recorder::summary);
    report.line(format!("recorder during the run: {recorded}"));
    let summary = format!("DONE {} passed, {} failed", report.passed, report.failed);
    web::set_title(&summary);
    report.line(summary);
}
```

A `running` flag guards the page's own run button, because two runs on one engine would hear each other. The self-test starts from known settings: the application does not apply the calibration offset kept in local storage when the address carries `?selftest`.

### Recording what the engine played

The engine's `connect_output(&node)` sends everything heard into a node of the application's, in the engine's own context. The recorder builds a small graph there: a two-channel intake gain node split into the first two inputs of a three-input merger, a **pilot** into the third, all into a script processor node of 4096-sample blocks, which feeds the destination through a gain of 0 because it only runs while its output is pulled. From [`selftest/capture.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/capture.rs):

```rust
    pub async fn start(engine: &AudioEngine) -> Result<Recorder, String> {
        let context = engine.audio_context();
        let rate = context.sample_rate() as f64;
        let e = |e: wasm_bindgen::JsValue| format!("{e:?}");
        // The sound (two channels; a mono sound such as the reference click is spread to both) and the pilot, into one
        // three-channel input: intake -> splitter -> merger inputs 0 and 1; pilot -> merger input 2.
        let node = context.create_script_processor_with_buffer_size_and_number_of_input_channels_and_number_of_output_channels(BLOCK, 3, 1).map_err(e)?;
        let intake = context.create_gain().map_err(e)?;
        intake.set_channel_count(2);
        intake.set_channel_count_mode(ChannelCountMode::Explicit);
        let splitter = context.create_channel_splitter_with_number_of_outputs(2).map_err(e)?;
        let merger = context.create_channel_merger_with_number_of_inputs(3).map_err(e)?;
        intake.connect_with_audio_node(&splitter).map_err(e)?;
        splitter.connect_with_audio_node_and_output_and_input(&merger, 0, 0).map_err(e)?;
        splitter.connect_with_audio_node_and_output_and_input(&merger, 1, 1).map_err(e)?;
        merger.connect_with_audio_node(&node).map_err(e)?;
        // The processor runs only while its output is pulled: into the destination through a gain of 0.
        let silent = context.create_gain().map_err(e)?;
        silent.gain().set_value(0.0);
        node.connect_with_audio_node(&silent).map_err(e)?;
        silent.connect_with_audio_node(&context.destination()).map_err(e)?;
        // The pilot: one period of the sawtooth, looped, from an exact sample a moment ahead.
        let saw: Vec<f32> = (0..PILOT_PERIOD).map(|n| (n as f64 / PILOT_PERIOD as f64) as f32).collect();
        let buffer = context.create_buffer(1, PILOT_PERIOD as u32, rate as f32).map_err(e)?;
        buffer.copy_to_channel(&saw, 0).map_err(e)?;
        let pilot = context.create_buffer_source().map_err(e)?;
        pilot.set_buffer(Some(&buffer));
        pilot.set_loop(true);
        pilot.connect_with_audio_node_and_output_and_input(&merger, 0, 2).map_err(e)?;
        let pilot_start = ((context.current_time() + 0.05) * rate).ceil() as i64;
        pilot.start_with_when(pilot_start as f64 / rate).map_err(e)?;
```

```rust
        node.set_onaudioprocess(Some(closure.as_ref().unchecked_ref()));
        engine.connect_output(intake.as_ref()).map_err(|e| e.to_string())?;
        let recorder = Recorder { context, rate, node, intake, splitter, merger, pilot, silent, engine: engine.clone(), state, _closure: closure };
        recorder.measure_latency().await?;
        Ok(recorder)
    }
```

**Why the pilot.** A block's `playbackTime` is not where the block belongs: Chrome computes it when the page handles the event, from the context's sample counter at that moment, so it lies a render quantum (128 samples) or more off whenever the page handles a block late. The pilot is a looped sawtooth started at an exact context sample; its value times its period says which context sample each recorded sample is, modulo the period (65536 samples), and `playbackTime` only picks the period. A **reference click** the recorder starts itself at an exact sample, straight into its input, checks the pilot once and gives the recorder's latency. Blocks the page missed, got twice, or whose pilot does not run through them in order are left out and counted. The recorder runs on the page's main thread, so it cannot judge sound while the page is hidden. When it is dropped it calls `disconnect_output`, or the engine would keep feeding a dead graph.

`sample_of(t)` maps a timeline time to the context sample the engine starts sound for it at (through `context_time_for`), so expectations are in the same units as the recording:

```rust
    /// The audio-context sample number of a timeline time (where the engine starts its sound for it).
    pub fn sample_of(&self, timeline_time: f64) -> Option<i64> {
        self.engine.context_time_for(timeline_time).map(|t| (t * self.rate).round() as i64)
    }
```

### Measuring a recording

The checks use a few small, pure measurements, all in [`capture.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/capture.rs) and [`checks_cuts.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/checks_cuts.rs):

| Measurement | Proves |
| --- | --- |
| Click onsets (first sample above a threshold after recorded quiet) | Sounds start on their exact samples; seeks land where they should; beats are stamped at the right time |
| A reference click started on the context in the same recording | Timing independent of the recorder's own latency |
| The second-difference residual of a steady sine, `x[n+1] + x[n-1] - 2cos(w) x[n]` | No seam at stream joins, loop wraps, the resampler, or a rate change |
| The largest sample-to-sample step against the tone's own | Every cut is de-clicked (no cut may exceed twice the tone's own step) |
| RMS level, zero-crossing frequency, one component's amplitude | Volumes, mutes, fades, pans, cross-fades, rates, filters |
| Streamed samples against a whole-file decode in the page | A start or seek lands on the exact sample, bit for bit |

Test signals are made so every sample is known - a one-sample impulse at the context's own rate, a sine of a whole number of periods looped, and click tracks generated with ffmpeg's expression generator with their click positions written down. From [`checks_mix.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/checks_mix.rs):

```rust
/// The name of the self-test's one-sample click (a single sample of 1.0, then silence).
pub const IMPULSE: &str = "selftest-impulse";

/// Registers the one-sample click at the context's rate (so that no resampling blurs it).
pub fn ensure_impulse(engine: &AudioEngine) -> Result<(), String> {
    if engine.sound_info(IMPULSE).is_some() {
        return Ok(());
    }
    let rate = engine.sample_rate() as u32;
    let mut samples = vec![0.0f32; 256];
    samples[0] = 1.0;
    let block = SampleBlock::new(rate, vec![samples]).map_err(|e| e.to_string())?;
    engine.add_samples(IMPULSE, block, SoundOptions { analysis: false, ..SoundOptions::default() }).map(|_| ()).map_err(|e| e.to_string())
}
```

The continuity measure, from [`capture.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/capture.rs):

```rust
/// The continuity of a steady sine of `frequency` Hz at `rate`: the largest and the median of
/// |x[n+1] + x[n-1] - 2 cos(w) x[n]| over the samples (zero for a perfect sine whatever its level and phase; a gap,
/// a step or a click at a join makes it large), and the sine's peak level.
pub fn sine_residual(samples: &[f32], frequency: f64, rate: f64) -> (f64, f64, f64) {
    if samples.len() < 3 {
        return (0.0, 0.0, 0.0);
    }
    let c = 2.0 * (std::f64::consts::TAU * frequency / rate).cos();
    let mut residuals: Vec<f64> = samples.windows(3).map(|w| (w[2] as f64 + w[0] as f64 - c * w[1] as f64).abs()).collect();
    let peak = samples.iter().fold(0.0f64, |m, v| m.max(v.abs() as f64));
    let largest = residuals.iter().cloned().fold(0.0, f64::max);
    let middle = residuals.len() / 2;
    residuals.select_nth_unstable_by(middle, |a, b| a.total_cmp(b));
    (largest, residuals[middle], peak)
}
```

Compare levels as ratios to a level measured in the same check, never as absolute numbers, and judge continuity block by block: the recorder guarantees each block's own samples, while between blocks its times can be off. Two clock reads are not one moment either: a check that relates `position()` to `now()` reads them until `now()` is the same before and after.

### Running it headless, and what the backend saw

The result is the page's title, so a headless browser and its debugging endpoint are all a machine needs. From the sample's [`MAINTAINER-README.txt`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/MAINTAINER-README.txt):

```text
HEADLESS (how the sample was proven): start Chrome headless with a temporary
profile and the debugging port, then read the title:

    google-chrome --headless=new --remote-debugging-port=9334 \
        --user-data-dir=<an empty folder> --autoplay-policy=no-user-gesture-required \
        "http://127.0.0.1:5230/self-test?selftest"
    curl -s http://127.0.0.1:9334/json/list      # "title": "DONE n passed, m failed"
```

Without the autoplay switch, audio waits for a user action: run with `&click` and a driver that answers the page's "ACTION click" console line, or click by hand when the page asks. The `&click` and `&hide` runs need a driver that answers the ACTION lines over the debugging protocol; the page writes the line, then waits with a time limit for the effect to be visible from inside the page.

To prove what the page **asked the server for** - how many ranged reads a seek took, that nothing was fetched while paused - the sample's backend notes every track request (path and Range header) in a small in-memory log behind an inline middleware, and a `RequestsController` returns it. The build generates a client function for it, so the self-test calls it like any other action; no proxy and no browser tools are involved. The recipe "Count the backend requests a page makes, from the page" has the middleware, the log and the model.

The backend's sound-file library has ordinary .NET tests too - xUnit with [SilverAssertions](../../libraries/SilverAssertions.md), no web host, the files copied beside the test assembly by the assets project. From [`tests/AudioDemo.Assets.Tests/AudioLibraryTests.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/tests/AudioDemo.Assets.Tests/AudioLibraryTests.cs):

```csharp
/// <summary>The sound files beside the assembly, found by their file names, and what the backend serves them with.</summary>
public class AudioLibraryTests
{
    private static readonly AudioLibrary Library = new AudioLibrary();

    [Fact]
    public void EffectNames_lists_every_short_sound_by_its_lower_case_file_name()
        => Library.EffectNames.Should().Equal("beep.flac", "beep.mp3", "beep.wav", "buzz-seamless.flac", "buzz.flac", "chime.flac", "kick.flac", "snare.flac", "step.flac", "tick.flac", "tock.flac");

    [Fact]
    public void TrackNames_lists_every_track_by_its_lower_case_file_name()
        => Library.TrackNames.Should().Equal("ambient.ogg", "clicks-2s-48k.ogg", "clicks-48k.ogg", "clicks-cut-48k.ogg", "loop500-48k.ogg", "music.ogg", "tone441-44k.ogg", "tone500-48k.ogg");
```

Every recipe of this section - the pilot's phase, the latency measurement, onset finding, cut measurement, frame-by-frame clock sampling, proving a dropped handle unregisters - is in [BLUEPRINTS-Audio-TestingAudioInThePage.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TestingAudioInThePage.md). Browser tests of the audio pages written with the PlayTest add-in are covered in [Canvas, audio and evidence](../playtest/canvas-audio-and-evidence.md); testing a whole web application is [12 - Testing your web application](../12-testing-your-web-application.md).

## Browsers

The engine's browser behavior is verified in Google Chrome on Linux, by the sample's self-test: start times, joins, seeks, loops, pause and resume, rate, the hidden page, interruptions, mixing, positions, effects, analysis, the de-click fades of every cut, beat timing against clicks at known times, the calibration offset's glide, the prompt hook and pulled source, glided positions and distortion amounts, `stop_all()` and the timeline holds. Firefox, Safari (macOS, iPhone, iPad), and Chrome on Android or other systems are not verified: the engine is written for the documented behavior of each (interrupted states, a missing output latency) but has not been heard there. Two Chrome behaviors are worth knowing: each repeat of an echo after the first comes one render quantum (128 samples) later than its delay, and a script processor block's `playbackTime` can be off by a render quantum or more, which matters only to a recorder like the self-test's.

## What it does not do

- The package's .NET assembly plays, decodes and mixes nothing: the sound is the frontend's, through `codebrix-audio`.
- It fetches nothing, at build time or in the browser: the crates are in the archive, and the crate is handed the bytes the application downloads.
- It records nothing (no microphone), plays no MIDI and synthesizes no sound of its own; an application may hand it samples it made itself.
- Ogg/Opus is not supported; Ogg/Vorbis is.
- It carries no JavaScript, and it depends on and names no other member of the CodeBrix.WebPlatform family.

## Pitfalls

- **Referencing the package from the backend or a library instead of the build program.** `audio-crates/` is copied beside the program that references the package, and `Register()` and `ReadNotices()` look for it beside the running build program.
- **Calling `Register()` after `MaterializeAsync`, or not at all.** The frontend's `codebrix-audio` is then "no matching package" for cargo.
- **A FrontendBuilder of another platform version than the Core the package pins.** NuGet reports a version conflict. Use the CodeBrix.WebPlatform packages of the version the Audio package pins.
- **Using the package ID as a namespace.** Write `using CodeBrix.WebPlatform.Audio;`.
- **Setting `--cfg=web_sys_unstable_apis`** to reach a newer browser interface beside the engine. Name the `web-sys` feature in `Cargo.toml` instead; the switch would replace stable forms the platform relies on.
- **Naming the platform's types crate by path, or editing the patch in `.cargo/config.toml`.** Both are the platform's build output.
- **Treating `AudioCrates.PackageVersion` as SemVer.** It is a date stamp; its parts say nothing about API compatibility.
- **Expecting sound before the first click, tap or key.** The engine reports `NotStarted`, keeps the timeline on frame time, and starts the audio at the first action. A one-off sound asked for "now" before then is dropped.
- **Driving the engine from two loops** - your frame loop calling `tick()` and `run_frame_loop()` as well. Every frame then updates it twice. One loop.
- **Calling `tick()` late in the frame.** Call it early, before the picture asks for the frame's time.
- **Suspending, resuming or closing `audio_context()` yourself.** The engine reads it as the browser interrupting the sound. Use `pause()` and `resume()`.
- **Losing a stream's handle**, or leaving a page without stopping its stream. The stream plays on. Stop what a page started when it is left; find what plays with `playing()` and stop it with `stop_playing()` or `stop_all()`.
- **Leaving a group muted or faded on one page.** It silences what every other page plays in that group. Keep an undo.
- **Effects in MP3.** Unless the browser trims the encoder's padding, the start is late and a loop has a gap. FLAC for effects, Ogg/Vorbis for long tracks.
- **Looping a file that has fades at its ends.** A hole at every wrap. Make looping files a whole number of cycles with no fades.
- **Computing a copy's position from the time you asked it to start at.** Use `sound_position(id)` or `sound_timing(id).start_time`.
- **A streamed track served as a byte array built per request, without an ETag, or as `application/octet-stream`.** Serve it from a `[WireFile(CanSeek = true)]` action returning the file (or a stream over it) as `audio/ogg` with an ETag.
- **A stream request loop that never answers.** An `OggStream` only plays what the application hands it. Answer every `FetchRange` and `StreamFrom`.
- **Breaking out of a stream's request loop when the track ends.** A later seek or replay is then never answered. Keep the loop until `next_requests()` gives `None`.
- **Switching a seekable stream to `SequentialReads::OpenEnded`.** A browser downloads the whole rest of the file at once, again at every seek and loop pass. Leave the bounded default unless whole-file downloads are wanted.
- **Fading in a stream that begins when ready with `fade()` or a ramp from "now".** The fade runs before the stream is heard. Use `fade_in_at_start(seconds)`.
- **Pausing music by stopping it and playing it again from its position.** That reopens the stream: new reads, a new download, a gap. Use `OggStream::pause(at)` / `resume(at)`, or `pause_sound` / `resume_sound` for a copy.
- **Calling `seek()` every frame to keep something in step.** Each real seek stops what sounds. Follow `now()` or `time_at_frame()`; seek only to jump.
- **"Stopping" a raw stream with `finish_input()`.** What was pushed plays out. Use `stop(at)` or `close()`.
- **Pushing a generator's samples far ahead.** Something pushed 4 s ahead is heard 4 s later. Pull with `set_source`, or lower `track.buffer_ahead`.
- **Calling the engine from inside a hook or a pulled source.** The update is busy; the platform's providers give their last values.
- **Stereo files for positioned sounds.** The panner places one point. Use mono files.
- **Comparing a compressor's input levels with two copy volumes.** A copy's volume is applied after its effects; make two sounds of different levels instead.
- **A picture that trails or leads the sound by a steady amount on one device.** That is the output delay or the display path, not the analysis. Use the calibration offset (late by 80 ms: +0.080), best set by the user with a slider against a click track, or `set_output_delay` when the device's real delay is known.
- **A new package with a new crate version and a hand-made `Cargo.lock`.** The build refuses with the exact `cargo update --offline -p codebrix-audio` command to run.

## Related

- [CodeBrix.WebPlatform.Audio](../../libraries/CodeBrix.WebPlatform.Audio.md) - the library page for the package: its capabilities, API surface and license at a glance
- [Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - choosing and combining the add-ins, and sound and picture in step on the shared timeline with the SoundAndPicture sample
- [GameEngine](GameEngine.md) - sound effects and music inside a game
- [WebGpu](WebGpu.md) and [Animation](Animation.md) - the canvas clocks that follow the audio engine's timeline
- [07 - Files, downloads and generated documents](../07-files-downloads-and-generated-documents.md) - file answers, file sources, ranges and ETags on the backend
- [13 - Splitting for size and speed](../13-splitting-for-size-and-speed.md) - keeping the audio engine behind a code-split point, downloaded only by the pages that play sound (the platform's blueprints show it as patterns)
- [Canvas, audio and evidence](../playtest/canvas-audio-and-evidence.md) - browser tests of pages that play sound, with PlayTest
- [16 - Troubleshooting](../16-troubleshooting.md) - failures with a known cause, by symptom
- [SoundAndPicture](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/SoundAndPicture) in the CodeBrix.WebPlatform repository - the Audio add-in beside the WebGpu and Graphics packages in one application

## The sample: AudioDemo

[AudioDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/samples/AudioDemo) is a complete CodeBrix.WebPlatform application that plays sound through `codebrix-audio`, with no GPU drawing and no canvas. It takes the Audio package as a package from nuget.org, exactly as any application does. Its backend serves the sample's own sound files (FLAC, WAV and MP3 effects whole; Ogg/Vorbis tracks from a `[WireFile(CanSeek = true)]` action as `audio/ogg` with an ETag); its build program registers the bundle; its frontend has one page per feature group, all sharing one engine, and a self-test page.

| Page | Shows |
| --- | --- |
| Start | The audio's state, starting on the first click, the platform's providers, the engine's events |
| Exact times | A metronome and a drum pattern scheduled on the timeline |
| Formats | The same beep as FLAC, WAV and MP3; an Ogg/Vorbis file loaded whole; the error for bytes that are no sound; memory held |
| Streaming | A two-minute track streamed: progress, pause and resume, a seek to a typed time, its length; a server without seeking, a slow server under both underrun policies, a file that changes between reads |
| Loops | An intro and a repeating section; whole-track loops |
| Mixing | Groups, master, mute, fades, a cross-fade between two tracks, pan |
| Positional | A sound circling the listener; footsteps at points around it; equal-power and head-modelled panning |
| Effects | A filter sweep at exact times, echo, a reverb from an impulse response made in the page, compressor, distortion by hand and swept; a chain on a group |
| Own samples | A tone made in the page; a synthesized stream the engine pulls; the processing hook on a streamed track |
| Analysis | Waveform as text, spectrum and loudness as meters, the beat; a click track with its known ticks beside the beat flash, measured lateness, the calibration offset slider and the output delay choice |
| Timeline | State, time as heard, rate, timeline seeks, the output delay, the page-hidden behavior |
| Self-test | Every check of the engine without a person, measured on what the browser played |

Every page stops what it started and undoes what it changed when it is left; the layout's "Stop everything" is the engine's `stop_all()`, and the "what is playing" line under the state line answers why something is silent on every page. The sound files are the sample's own work, made with ffmpeg's expression generator, each with its exact command in [`AUDIO-FILES.txt`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/backend/AudioDemo.Assets/Audio/AUDIO-FILES.txt).

To run it you need the .NET SDK and Rust with the WebAssembly target (`rustup target add wasm32-unknown-unknown`); the build program checks and tells you, and installs nothing. From `samples/AudioDemo`:

```bash
dotnet run --project build/AudioDemo.BuildFrontend -- check
dotnet run --project build/AudioDemo.BuildFrontend -- generate
dotnet run --project build/AudioDemo.BuildFrontend -- build
dotnet run --project build/AudioDemo.BuildFrontend -- run
dotnet run --project build/AudioDemo.BuildFrontend -- serve
```

`run` builds and starts the backend at `http://localhost:5230/`. Restart the backend after a new frontend build: it reads the manifest once, when it starts. On a fresh clone the frontend does not compile until `generate` has written its generated code and crates. `dotnet test --solution AudioDemo.slnx` runs the sound-files tests. Open `http://localhost:5230/self-test?selftest` to run the self-test by hand (with Chrome's autoplay switch, or add `&click` and click when asked). The sample's [MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/MAINTAINER-README.txt) has its rules, layout and self-test in full; the application around the sound - the solution layout, the build program's commands, the release profile, the page shell and its Tailwind-only pieces - is in [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-ApplicationAndBuild.md).

## Documentation and source

| Document | Where |
| --- | --- |
| Complete API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/AGENT-README.txt) |
| Overview | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/README.md) |
| Map of every README in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/README-INDEX.txt) |
| The blueprints: every recipe by title | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Index.md) |
| Topics no sample demonstrates, with where each is documented | [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-NotYetCovered.md) |
| Tests, the maintainer tool and the sample | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/EXTRAS-README.txt) |
| The registration and materialize tests | [tests/CodeBrix.WebPlatform.Audio.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/tests/CodeBrix.WebPlatform.Audio.Tests) |
| The sample application | [samples/AudioDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/samples/AudioDemo) |
| Package | [`CodeBrix.WebPlatform.Audio.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Audio.ApacheLicenseForever) |

The blueprint files by topic: [GettingStarted](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-GettingStarted.md), [LoadingAndPlayingSounds](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-LoadingAndPlayingSounds.md), [MixingAndEffects](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-MixingAndEffects.md), [StreamingLongTracks](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-StreamingLongTracks.md), [TimelineTimingAndSync](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TimelineTimingAndSync.md), [PositionalSoundAndAnalysis](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-PositionalSoundAndAnalysis.md), [RawSamplesAndProcessing](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-RawSamplesAndProcessing.md), [ServingAudioFiles](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-ServingAudioFiles.md), [ApplicationAndBuild](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-ApplicationAndBuild.md) and [TestingAudioInThePage](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TestingAudioInThePage.md).

The package is Apache-2.0, `codebrix-audio` included. The third-party crates it carries keep their own permissive licenses, and their notices are handed to the build program to serve with the site. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [Plotter](Plotter.md) - the next add-in: charts, graphs and plots drawn through WebGPU
- [Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - the chapter that combines the add-ins, with sound and picture in step
- [The track index](../README.md) - every chapter and add-in of the CodeBrix.WebPlatform track
- [CodeBrix.WebPlatform.Audio on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio) - source, tests, the AudioDemo sample and the blueprints
