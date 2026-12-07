<sub>[CodeBrix](../../README.md) › [Libraries](README.md) › CodeBrix.WebPlatform.Audio</sub>

# CodeBrix.WebPlatform.Audio

**CodeBrix.WebPlatform.Audio plays pre-recorded sound files - MP3, WAV, FLAC and Ogg/Vorbis - in the browser frontend of a CodeBrix.WebPlatform application, tightly in step with the application's graphics.** The package brings the Rust crate `codebrix-audio` to the frontend as a crate bundle that the application's build program registers, so the frontend still builds offline with nothing to download. Its engine plays effects at exact times, streams and seeks long tracks, mixes, pans, places sounds in space, applies the browser's built-in effects and analyzes what is heard - all without JavaScript. This page is the catalog entry for the WebAssembly frontend add-in for CodeBrix.WebPlatform; for .NET and CodeBrix.Platform applications, the library to use is [CodeBrix.Audio](CodeBrix.Audio.md).

| | |
| --- | --- |
| **Repository** | [ellisnet/CodeBrix.WebPlatform.Audio](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio) |
| **Packages** | [`CodeBrix.WebPlatform.Audio.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Audio.ApacheLicenseForever) |
| **License** | Apache License 2.0; see [License](#license) |
| **Requires** | .NET 10 or later, and what every CodeBrix.WebPlatform application requires: the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for. Nothing more is installed for sound. The package pins `CodeBrix.WebPlatform.Core` at an exact version; use the CodeBrix.WebPlatform packages of that version |
| **Use it from** | CodeBrix.WebPlatform web applications, through the [Audio add-in](../webplatform/add-ins/Audio.md) |

## What it does

- Plays sound effects on the exact audio sample the timeline maps their time to, with copy limits, loops, fades, pan and per-copy pause and resume.
- Streams long Ogg/Vorbis tracks as they download: decoding with exact sample positions, seeking over partial-file requests, gapless loops of a whole track or a section, and a policy for running on or waiting when the network falls behind.
- Keeps one timeline shared by pictures and sound. It runs on frame time until audio starts, hands over to the audio clock without a jump, and gives a picture the time for its animation frame.
- Starts audio at the first click, tap or key on the page, as browsers require, and keeps loops and placed streams in position across that moment.
- Mixes through named groups and a master: volumes, mutes, fades and equal-power cross-fades, every change at an exact timeline time.
- Places sounds around a listener in meters, fixed or moved every frame, with equal-power or head-modeled panning and three distance models.
- Applies the browser's built-in effects - filters, echo, reverb, compression and distortion - to a copy, a stream, a group or everything, with parameters ramped at exact times or glided every frame.
- Analyzes what is heard - waveform, spectrum, loudness and beats - for meters and visualizers that need no canvas, each beat stamped at its own time.
- Plays the application's own samples: a block played as a sound, raw streams pushed or pulled shortly before they are heard, and a processing hook on a streamed track.
- Cuts sound without a click: every stop, seek and pause fades over a few milliseconds without moving the timeline.
- Registers itself as the platform's clock and sound providers, so a WebGPU canvas clock and the platform's shared timeline follow the sound.
- Hands the generated third-party notices of its crates to the build program, to serve with the site.

## When to use it

Reach for CodeBrix.WebPlatform.Audio whenever a CodeBrix.WebPlatform frontend plays recorded sound: a game's effects and music, a soundtrack in step with an animation, a player for long tracks, or a visualizer. It is the sound engine of the family; the [CodeBrix.WebPlatform.GameEngine](CodeBrix.WebPlatform.GameEngine.md) package builds its sound facade and music director on it, and the [CodeBrix.WebPlatform.WebGpu](CodeBrix.WebPlatform.WebGpu.md) canvas clock follows its timeline.

What it does not do:

- Its .NET assembly plays, decodes and mixes nothing. The sound is the frontend's, through `codebrix-audio`.
- It fetches nothing, at build time or in the browser. The application downloads the bytes - with the platform's generated client - and hands them to the engine.
- It records nothing (no microphone), plays no MIDI and synthesizes no sound of its own; an application may hand it samples it made itself.
- Ogg/Opus is not supported; Ogg/Vorbis is.
- It carries no JavaScript, and it depends on no other member of the CodeBrix.WebPlatform family, so an application may take it alone or beside any other add-in.

## Getting started

```bash
dotnet add package CodeBrix.WebPlatform.Audio.ApacheLicenseForever
```

Add the package to the application's build program - the program that references `CodeBrix.WebPlatform.FrontendBuilder` and materializes the frontend. The package copies its `audio-crates/` folder beside the build program; the backend and the frontend do not reference it. The package ID carries the license suffix and the namespace does not: you install `CodeBrix.WebPlatform.Audio.ApacheLicenseForever` and write `using CodeBrix.WebPlatform.Audio;`, which holds one public class, `AudioCrates`.

Register the crates before anything is materialized:

```csharp
using CodeBrix.WebPlatform.Audio;
using CodeBrix.WebPlatform.FrontendBuilder;

AudioCrates.Register();                     // before the frontend is materialized
var frontend = new PlatformFrontend(options);
var result = await frontend.MaterializeAsync();
```

Then name the crate in the frontend's `Cargo.toml`:

```toml
[dependencies]
codebrix-audio = "..."   # the version the package's archive carries
```

The frontend makes one engine at start-up and drives it once per animation frame:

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

Notice that nothing sounds yet: the engine reports `NotStarted` until the visitor's first click, tap or key, and the timeline runs on frame time until then.

## Key concepts

### A crate bundle the build program registers

The package carries `codebrix-audio` and the crates it builds on as one archive. `AudioCrates.Register()` hands them to the platform's frontend build as the bundle named `"audio"`, which writes them into the frontend's vendor folder beside the platform's own crates. Nothing registers itself: a package that is only referenced adds no crate. Every crate the bundle shares with the platform is at the platform's version and content, so registering it never stops a build on its own. [Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) explains crate bundles in full.

### One engine, one frame loop

`AudioEngine` lives in the wasm32-only module `codebrix_audio::browser`; there is one per page. It is driven once per animation frame from exactly one loop - `engine.tick(timestamp_ms)` from the application's own loop (a canvas host's frame, a game loop), or `engine.run_frame_loop()` when the application has none. Two loops would update it twice a frame. Every time the engine takes or reports is a timeline time in seconds.

### Loaded sounds and streams

Short sounds are loaded whole with `load_sound(name, &bytes, SoundOptions)` and played as copies with `play` or `play_with`. Long tracks are streamed with `open_stream`, which returns an `OggStream`: the stream never fetches, so the application loops over `next_requests()` and answers each request with its generated client. A seekable file is read in bounded ranged parts. Use FLAC for effects (lossless and exactly as long as what was recorded) and Ogg/Vorbis for long tracks.

### The backend side of a streamed track

The backend needs to know nothing about sound. It serves a long track from a `[WireFile(CanSeek = true)]` action that returns a file result with the content type `audio/ogg` and an entity tag; the platform answers the ranged reads itself, and the entity tag is how a file that changed between reads is noticed.

```csharp
[HttpGet("{file}")]
[WireFile(CanSeek = true)]
public IActionResult Track(string file) =>
    PhysicalFile(PathOf(file), "audio/ogg", null, new EntityTagHeaderValue(ETagOf(file)));
```

### The shared timeline

Sound and pictures read one timeline. `now()` is the time as heard (the output delay taken off), and `time_at_frame(ms)` is the time a picture should draw for an animation-frame timestamp. `pause()`, `resume()`, `seek(s)` and `set_rate(r)` act on the whole timeline; `pause_sound` and `OggStream::pause` hold one copy or one stream while everything else runs on. A calibration offset (`set_application_offset`) corrects a picture that runs steadily late or early against the sound on one device.

### Notices for a built site

The crates are compiled into the application's WebAssembly file, so their notices belong with the site, and the platform's notices do not cover them. `AudioCrates.ReadNotices()` returns them for the build program to serve after the application's own and the platform's.

## Examples

A complete build program that registers the crates, materializes and builds the frontend, and serves the notices with the site, from the package's AGENT-README:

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

The request loop of a streamed track, answering ranged reads and open-ended downloads with the generated client, from the package's AGENT-README:

```rust
while let Some(requests) = stream.next_requests().await {
    for request in requests {
        match request {
            StreamRequest::FetchRange { id, range } =>
                match api::music_range(&file, client_range(range)).await {
                    Ok(part) => stream.provide_range(id, part.start,
                        &part.bytes, part.total_size, part.etag.as_deref()),
                    Err(error) => stream.range_failed(id, &error.message()),
                },
            StreamRequest::StreamFrom { id, offset } => {
                let stream = stream.clone();
                spawn_local(async move {   // codebrix_audio::browser::spawn_local
                    match api::music_stream_from(&file, offset).await {
                        // The answer's ETag first (false: the file
                        // changed, or the download is not wanted).
                        Ok(mut body) if stream.stream_answered(id, body.etag()) => {
                            let _ = stream.pump(id, async || body.next().await).await;
                        }
                        Ok(_) => {}
                        Err(_) => stream.end_of_bytes(id),
                    }
                });
            }
            StreamRequest::Cancel { .. } => {}  // the pump stops by itself
        }
    }
}
```

Keep the loop running until `next_requests()` gives `None`: a stream that played to its end keeps waiting, because a later seek or replay asks for more.

The everyday engine calls on one screen, from the package's quick reference card:

```rust
use codebrix_audio::browser::*;
let engine = AudioEngine::new(EngineOptions::default())?;
engine.tick(frame_ms);                         // every frame, from the application's loop
engine.load_sound("hit", &bytes, SoundOptions::default()).await?;
let id = engine.play("hit", engine.now())?;
engine.sound_position(id);                     // seconds into the copy (None: ended)
let music = engine.open_stream("music", StreamFile::Seekable { size },
    StreamOptions::in_group("music"))?;        // answer next_requests()
music.fade_in_at_start(2.0);                   // from its first sound, whenever that is
music.seek(70.0);                              // exact sample, few ranged reads
engine.analysis(engine.now(), None, 256, 32);  // a visualizer
engine.time_at_frame(frame_ms);                // the picture's time
engine.set_application_offset(0.080);          // picture late by 80 ms: +0.080
engine.playing();  engine.stop_all();          // what plays; stop everything (faded)
```

## Using it in a CodeBrix.WebPlatform application

The [Audio add-in page](../webplatform/add-ins/Audio.md) is the full guide: starting after a user action, loading and playing, mixing and effects, streaming, the timeline and sync, positional sound, analysis, raw samples and testing audio in the page. Around it, the track covers the pieces an application with sound touches:

| Chapter | What it adds for sound |
| --- | --- |
| [03 - Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) | Where the build program registers crate bundles, and how the frontend's `Cargo.toml` names a bundle's crate |
| [07 - Files, downloads and generated documents](../webplatform/07-files-downloads-and-generated-documents.md) | File answers, file sources, ranges and entity tags - the backend half of every sound file |
| [14 - Building, shrinking and deploying](../webplatform/14-building-shrinking-and-deploying.md) | Writing the built site's notices file after every build |
| [15 - Graphics, animation, games, sound and charts](../webplatform/15-graphics-animation-games-sound-and-charts.md) | Combining the audio engine with the WebGPU canvas, the game engine and animation, and keeping sound and picture in step |
| [16 - Troubleshooting](../webplatform/16-troubleshooting.md) | Failures with a known cause, among them silence before the first click |

The package depends on `CodeBrix.WebPlatform.Core` at exactly the platform version its crates were chosen against. Take the `CodeBrix.WebPlatform.FrontendBuilder` package of that same version in the build program, or NuGet reports a version conflict at restore.

## Pitfalls

- Referencing the package from the backend or a library instead of the build program. The `audio-crates/` folder is copied beside the program that references the package, and `Register()` and `ReadNotices()` look for it there.
- Calling `AudioCrates.Register()` after `MaterializeAsync`, or not at all. The frontend's `codebrix-audio` dependency is then "no matching package" for cargo.
- Using the package ID as a namespace. `using CodeBrix.WebPlatform.Audio.ApacheLicenseForever;` does not compile; write `using CodeBrix.WebPlatform.Audio;`.
- Expecting sound before the first click, tap or key. Browsers allow audio only after a user action; the engine reports `NotStarted` and starts the audio itself at the first action, or from `engine.start()` called in a button handler.
- Driving the engine from two loops - `tick()` from the application's frame loop and `run_frame_loop()` as well. Every frame then updates it twice; use one.
- A stream request loop that never answers, or one that breaks out when the track ends. An `OggStream` only plays what the application hands it, and a later seek or replay would never be answered.
- Serving a streamed track as a byte array built per request, without an entity tag, or as `application/octet-stream`. Serve the file from a `[WireFile(CanSeek = true)]` action as `audio/ogg` with an entity tag.
- MP3 for effects. Unless the browser trims the encoder's padding, the start is late and a loop has a gap; use FLAC for effects and Ogg/Vorbis for long tracks.
- Stopping a raw stream with `finish_input()`. That only says no more samples are coming, and what was pushed plays out; `stop(at)` or `close()` silences it.
- Losing a stream's handle when a page is left. The stream plays on; stop what a page started when it is left, or find it with `playing()` and stop it with `stop_playing()` or `stop_all()`.
- Fading in a stream that begins when ready with `fade()` or a volume ramp from "now". The fade runs before the stream is heard; use `fade_in_at_start(seconds)`.
- Calling `seek()` every frame to keep something in step. Each real seek stops the sounds that are sounding; follow `now()` or `time_at_frame()` and seek only to jump.
- Stereo files for positioned sounds. The panner places one point, so use mono files.
- Suspending, resuming or closing `audio_context()` yourself. The engine reads that as the browser interrupting the sound; use `pause()` and `resume()`.
- Treating `AudioCrates.PackageVersion` as SemVer. It is a date stamp, and its parts say nothing about API compatibility.

## Samples and tools in the repository

| Name | What it demonstrates | Where |
| --- | --- | --- |
| AudioDemo | A complete CodeBrix.WebPlatform application with sound and no canvas: a backend that serves FLAC, WAV and MP3 effects whole and Ogg/Vorbis tracks from a seekable action, a build program that registers the audio crate bundle, one frontend page per feature group, and a self-test page that records the engine's output and measures every feature in the browser | [`samples/AudioDemo`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/samples/AudioDemo) |
| AudioDemo tracks action | The backend's streamed-track action: a file result as `audio/ogg` with an entity tag | [`TracksController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/backend/AudioDemo.Api/Controllers/TracksController.cs) |
| Package tests | Registration, the paths and identity, the crate archive, and a real materialize that compiles a frontend naming `codebrix-audio` offline | [`tests/CodeBrix.WebPlatform.Audio.Tests`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/tests/CodeBrix.WebPlatform.Audio.Tests) |
| Library checker | The repository's license and vendoring gate, with its tests; maintainer material, not a package | [`libs/CodeBrix.WebPlatform.Audio.LibraryChecker`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/libs/CodeBrix.WebPlatform.Audio.LibraryChecker) |

AudioDemo has its own solution, outside the root solution, its own tests of its sound-file library and its own MAINTAINER-README.txt with how to build it, run it and run the self-test. Its sound files were made for the sample.

The repository's blueprints are how-to recipes drawn from AudioDemo, one file per topic, each recipe with its code and the sample file it came from. Start at [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Index.md):

| Blueprint file | What it covers |
| --- | --- |
| [BLUEPRINTS-Audio-GettingStarted.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-GettingStarted.md) | Registering the bundle and writing the notices, the one engine and its frame loop, the first user action, pages that stop what they started, finding out why something is silent, cuts without a click |
| [BLUEPRINTS-Audio-LoadingAndPlayingSounds.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-LoadingAndPlayingSounds.md) | Loading effects once through the generated client, choosing FLAC, playing copies on exact samples, copy limits and loops |
| [BLUEPRINTS-Audio-MixingAndEffects.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-MixingAndEffects.md) | Groups, volumes, mutes, fades, cross-fades, pan, and the browser's effects ramped or glided |
| [BLUEPRINTS-Audio-StreamingLongTracks.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-StreamingLongTracks.md) | Opening a stream and answering its requests, bounded ranged reads, seeking, loops, underruns and a file that changes on the server |
| [BLUEPRINTS-Audio-TimelineTimingAndSync.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TimelineTimingAndSync.md) | Pausing, seeking and rate, the hidden page, drawing from `time_at_frame`, beats, a calibration offset |
| [BLUEPRINTS-Audio-PositionalSoundAndAnalysis.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-PositionalSoundAndAnalysis.md) | Sounds placed around a listener, and the waveform, spectrum, loudness and beats of what is heard |
| [BLUEPRINTS-Audio-RawSamplesAndProcessing.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-RawSamplesAndProcessing.md) | Blocks of samples, raw streams pushed or pulled, and a processing hook on a streamed track |
| [BLUEPRINTS-Audio-ServingAudioFiles.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-ServingAudioFiles.md) | The backend half: a library of sound files, strong entity tags, and actions read in parts or as they arrive |
| [BLUEPRINTS-ApplicationAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-ApplicationAndBuild.md) | AudioDemo apart from its sound: the solution, the build program, the backend, the engine shared with every page, routes and page pieces |
| [BLUEPRINTS-Audio-TestingAudioInThePage.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TestingAudioInThePage.md) | An in-page self-test that records the engine's output and measures onsets, seams, cuts, levels and frequencies |
| [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-NotYetCovered.md) | The audio topics AudioDemo does not demonstrate, with where each is documented |

## Documentation and source

| Document | Where |
| --- | --- |
| Overview (README) | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/README.md) |
| Complete API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/AGENT-README.txt) |
| How-to recipes from the sample | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Index.md) |
| Non-package content in the repository | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/EXTRAS-README.txt) |
| Map of every document in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/README-INDEX.txt) |
| Tests (worked examples of the package) | [tests/CodeBrix.WebPlatform.Audio.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/tests/CodeBrix.WebPlatform.Audio.Tests) |
| Samples | [samples/AudioDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/tree/main/samples/AudioDemo) |

The crate's own reference is its doc comments: run `cargo doc` in a materialized frontend, with `--target wasm32-unknown-unknown` to include the `browser` module. XML documentation ships alongside the .NET assembly.

## License

CodeBrix.WebPlatform.Audio is licensed under the Apache License 2.0, and the license is also named in the package ID (`CodeBrix.WebPlatform.Audio.ApacheLicenseForever`). For the provenance and licensing of open source code included in this library, see [THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/THIRD-PARTY-NOTICES.txt) in the repository.

---

**Where to go next**

- [Audio add-in](../webplatform/add-ins/Audio.md) - the full guide to sound in a CodeBrix.WebPlatform frontend
- [Graphics, animation, games, sound and charts](../webplatform/15-graphics-animation-games-sound-and-charts.md) - how the audio engine combines with the other add-ins
- [Library catalog](README.md) - every CodeBrix library by topic
- [ellisnet/CodeBrix.WebPlatform.Audio on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio) - source, tests and the AudioDemo sample
