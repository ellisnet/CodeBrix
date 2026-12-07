<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › [PlayTest](README.md) › Canvas, audio and evidence</sub>

# Canvas, audio and evidence

**This page covers what a CodeBrix.WebPlatform.PlayTest test can learn from pages that draw and play rather than show text - a 2D or WebGPU canvas tested through the state it publishes and measured statistically with `PixelStats`, a WebGPU page tested where the browser has an adapter and its fallback where it has none, sound checked through the page and through the audio context PlayTest observes - and the pictures and reports a test takes and leaves behind: screenshots, failure artifacts, a recording of every step, and one test run on several browsers.** Pictures are always measured in the running test, with tolerances, never against a stored image: GPUs, drivers, fonts and browsers differ between machines, and these tests pass on all of them.

The examples come from the ControlGallery sample in the [CodeBrix.WebPlatform.PlayTest repository](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery): its Canvas and Audio pages, [MediaTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/MediaTests.cs), [ScreenshotTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ScreenshotTests.cs) and [EvidenceTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/PlayTestOnly/EvidenceTests.cs). The helpers they use - `Page`, `Id("test-id")` for `Page.GetByTestId`, `Expect`, `Fixture.Application` for the running `PlayTestApplication` - come from the sample's base class, explained in [Getting started](getting-started.md). `.Should()` is [SilverAssertions](../../libraries/SilverAssertions.md).

## Canvas pages

### Publish the canvas's state, then wait for it

A canvas has no elements inside it for a locator to find, and the WebAssembly's state is not reachable from the test. So the PAGE publishes the few facts a test needs as attributes on the canvas element: `data-state="ready"` after the first frame, a frame count, the drawing surface's size, the adapter's name, and role `img` with a label. The gallery's WebGPU canvas writes them after each frame, from [canvas.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/canvas.rs):

```rust
        self.frames += 1;
        // The state a test reads: on the canvas element itself (the application's attributes; the host sets none of
        // these). Every frame for the count; the rest does not change.
        if let Some(canvas) = web::element::<web_sys::Element>(WEBGPU_CANVAS_ID) {
            let _ = canvas.set_attribute("data-frame-count", &self.frames.to_string());
            if self.frames == 1 {
                // The canvas shows a picture: role img, so that its label is its accessible name (the canvas host
                // gives a decorative canvas its aria-label but no role, and a label on an element without a role is
                // not announced).
                let _ = canvas.set_attribute("role", "img");
                let _ = canvas.set_attribute("data-state", "ready");
                let _ = canvas.set_attribute("data-adapter", &self.adapter);
                let _ = canvas.set_attribute("data-testid", "webgpu-canvas");
            }
            let _ = canvas.set_attribute("data-surface", &format!("{width}x{height}"));
        }
```

Where the browser offers no WebGPU, the page shows a fallback element instead, with test id `webgpu-fallback` and `data-state="unavailable"`. A test that must pass on every browser waits for either outcome with `Or`, then checks the one it got:

```csharp
[Collection(GalleryCollection.Name)]
public sealed class MediaTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    [Fact]
    public async Task The_WebGPU_canvas_is_drawn_or_says_WebGPU_is_unavailable()
    {
        await Page.GotoAsync("/canvas");
        var outcome = Page.Locator("#webgpu-canvas[data-state='ready']").Or(Page.GetByTestId("webgpu-fallback"));

        await Expect(outcome).ToBeVisibleAsync(new() { Timeout = 15000 });

        (await outcome.GetAttributeAsync("data-state")).Should().BeOneOf("ready", "unavailable");
        if (await Page.Locator("#webgpu-canvas[data-state='ready']").CountAsync() == 1)
        {
            await Expect(Page.GetByTestId("webgpu-canvas")).ToHaveAttributeAsync("data-surface", "320x180");
            await Expect(Page.GetByRole(AriaRole.Img, new() { Name = "The gallery picture drawn with WebGPU", Exact = false })).ToBeVisibleAsync();
        }
        else
        {
            await Expect(Page.GetByTestId("webgpu-fallback")).ToContainTextAsync("WebGPU is not available in this browser");
        }
    }

    [Fact]
    public async Task The_2D_canvas_is_drawn_at_its_size()
    {
        await Page.GotoAsync("/canvas");
        var canvas = Page.GetByRole(AriaRole.Img, new() { Name = "The gallery picture drawn on a 2D canvas" });

        await Expect(canvas).ToHaveAttributeAsync("data-state", "ready");

        var box = await canvas.BoundingBoxAsync();
        box.Width.Should().Be(320);
        box.Height.Should().Be(180);
    }
```

Three things to notice:

- **The canvas wait has a longer time limit** (`Timeout = 15000`): creating the GPU device and drawing the first frame take time, and assertions retry for 5 seconds by default.
- **Whether a browser has a WebGPU adapter depends on the machine, the browser and how it was started.** A test that must pass everywhere accepts both outcomes; separate tests check each outcome on the browsers where it is known - see [WebGPU](#webgpu).
- **The attributes only say the canvas is ready.** Check the PICTURE statistically with `PixelStats`, below - never pixel by pixel.

[Making pages testable](making-pages-testable.md#publish-a-canvass-state-on-the-canvas-element) shows the page's side in full, and the [WebGpu add-in](../add-ins/WebGpu.md) page shows the canvas host the gallery draws with.

## Measuring pictures with PixelStats

> [!IMPORTANT]
> THE RULE: `PixelStats` measures the PNG bytes a screenshot returned IN THE RUNNING TEST. No stored pictures, no baselines, no comparison with a picture from another machine or run. Assertions over rendered content are STATISTICAL - fractions, bounds, averages, all with tolerances. The only exact comparisons are between two captures of the same run.

### Checking what was drawn

To check that a picture has the right colors in the right places, take a `Stable` screenshot of the canvas (captured again until two captures in a row are identical), turn the PNG into `PixelStats.FromPng(bytes)`, and assert statistics: the size, the share of each color (`Coverage`), regions (`Region(x, y, w, h)`) and halves (`Half(PixelHalf.Left)`). The gallery draws the same picture on both of its canvases, as the test class's summary records:

```csharp
/// <summary>
/// THE PICTURE on both canvases (320x180 CSS pixels): dark blue (#1E3A8A), a red square (#EF4444) at 20,20 of 80x80, a
/// green circle (#22C55E) at 200,90 of radius 50 and a yellow bar (#FACC15) at 20,140 of 280x20.
/// </summary>
[Collection(GalleryCollection.Name)]
public sealed class EvidenceTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private static readonly PixelColor Blue = PixelColor.Parse("#1E3A8A");
    private static readonly PixelColor Red = PixelColor.Parse("#EF4444");
    private static readonly PixelColor Green = PixelColor.Parse("#22C55E");
    private static readonly PixelColor Yellow = PixelColor.Parse("#FACC15");

    [PlayTestFact]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge, Browser.Firefox)]
    public async Task The_2D_canvas_shows_the_gallery_picture()
    {
        await Page.GotoAsync("/canvas");
        var canvas = Id("canvas-2d");
        await Expect(canvas).ToHaveAttributeAsync("data-state", "ready");

        var picture = PixelStats.FromPng(await canvas.ScreenshotAsync(new() { Stable = true }));

        ShouldBeTheGalleryPicture(picture, tolerance: 8);
    }
```

The checks live in one helper, which the WebGPU test below reuses with a looser tolerance:

```csharp
    private static void ShouldBeTheGalleryPicture(PixelStats picture, int tolerance)
    {
        picture.Width.Should().Be(320);
        picture.Height.Should().Be(180);
        picture.DominantColor(tolerance).Should().NotBeNull(picture.ToString());
        // Most of it is the background; each shape fills the inside of its place (edges are anti-aliased: left out).
        picture.Coverage(Blue, tolerance).Should().BeInRange(0.6, 0.8, picture.ToString());
        picture.Region(24, 24, 72, 72).Coverage(Red, tolerance).Should().BeGreaterThan(0.95);
        picture.Region(180, 70, 40, 40).Coverage(Green, tolerance).Should().BeGreaterThan(0.95);
        picture.Region(24, 143, 272, 14).Coverage(Yellow, tolerance).Should().BeGreaterThan(0.95);
        // The left half holds the square, the right half the circle: different colours dominate besides the blue.
        picture.Half(PixelHalf.Left).Coverage(Red, tolerance).Should().BeGreaterThan(picture.Half(PixelHalf.Right).Coverage(Red, tolerance));
        picture.Half(PixelHalf.Right).Coverage(Green, tolerance).Should().BeGreaterThan(picture.Half(PixelHalf.Left).Coverage(Green, tolerance));
    }
```

Notice where each region sits: INSIDE its shape, a few pixels in from the edge. Edges are anti-aliased and differ between renderers, so they are left out. Notice also `picture.ToString()` passed as the assertion's reason: it describes the capture - size, colors, dominant color, luminance - so a failure message says what the picture actually was.

### Colors and tolerances

`PixelColor` holds R, G, B and A as unpremultiplied 8-bit values. Make one with `PixelColor.Parse("#RGB")` (also `#RGBA`, `#RRGGBB`, `#RRGGBBAA`), `FromRgb(r, g, b)` or `FromArgb(a, r, g, b)` (alpha first), or use `Black`, `White` and `Transparent`; `ToString()` is CSS hex.

A tolerance is the largest allowed difference of any one channel, 0 to 255. Give GPU output a looser one (16) than a 2D canvas (8). Luminance is Rec. 709, on the same 0 to 255 scale.

### The PixelStats members

`PixelStats.FromPng(byte[])` is the only way in; bytes that are not a PNG, or a damaged PNG, throw `PlayTestException` saying what is wrong. An instance never changes, so take one capture and measure it as often as you like.

| Member | What it measures |
| --- | --- |
| `Width`, `Height` | The capture's size in CSS pixels |
| `GetPixel(x, y)` | One pixel - for spot checks only |
| `Region(x, y, w, h)`, `Region(PixelBounds)` | One rectangle, measured the same way (outside the capture: `ArgumentOutOfRangeException`) |
| `Half(PixelHalf)` | The `Left`, `Right`, `Top` or `Bottom` half |
| `IsBlank` | Every pixel transparent or black |
| `IsUniform` | One color only - a canvas that drew nothing |
| `DistinctColorCount` | 1 is flat; a rendered scene has many |
| `Coverage(color, tolerance = 8)` | The fraction of pixels near that color |
| `DominantColor(tolerance = 0)` | The color most pixels have (`null` when empty) |
| `AverageColor(background = null, tolerance = 8)` | The mean color, optionally leaving out a background |
| `Bounds(background, tolerance = 8)` | A `PixelBounds?` around everything that is not background |
| `Centroid(background, tolerance = 8)` | The `(double X, double Y)?` center of the content |
| `MeanLuminance(background = null, tolerance = 8)` | The average brightness |
| `LuminanceVariance()` | Shading, texture and edges; 0 when flat |
| `MirrorSymmetry(PixelAxis, tolerance = 8)` | 1 is perfectly mirror-symmetric |
| `Difference(other, tolerance = 0)` | A `PixelDifference` (`ChangedFraction`, `MaxChannelDelta`); sizes must match |
| `DifferenceBounds(other, tolerance = 0)` | Where it changed, or `null` |
| `DiffersFrom(other, tolerance = 0)` | Whether anything changed (true for a different size) |
| `ToString()` | Size, colors, dominant color, luminance: for assertion messages |

### Comparing two captures of the same run

A picture that changes with input or time - a game, an animation, an interactive plot - is checked by comparing two captures taken in the same test. The package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt) shows the shape; no sample test uses it:

```csharp
    var canvas = page.GetByTestId("scene-canvas");
    var first = PixelStats.FromPng(await canvas.ScreenshotAsync(new() { Stable = true }));
    var clear = PixelColor.Parse("#1E1E2E");

    first.IsUniform.Should().BeFalse(first.ToString());           // something was drawn
    first.Coverage(clear, tolerance: 8).Should().BeInRange(0.4, 0.9);
    first.Bounds(clear).Should().NotBeNull();                     // where the content is
    first.Half(PixelHalf.Left).MeanLuminance(clear)
        .Should().BeGreaterThan(first.Half(PixelHalf.Right).MeanLuminance(clear));

    await page.Keyboard.PressAsync("ArrowRight");                 // an input changes the picture
    var second = PixelStats.FromPng(await canvas.ScreenshotAsync(new() { Stable = true }));
    second.DiffersFrom(first).Should().BeTrue();
    second.Difference(first, tolerance: 8).ChangedFraction.Should().BeGreaterThan(0.05);
```

To compare one area only, compare regions: `after.Region(r).Difference(before.Region(r))`. Held keys and continuous pointer movement for game-style input are in [Forms, input, dialogs and files](forms-input-dialogs-and-files.md#holding-keys-like-a-game-player).

### What never to assert

- `GetPixel` values compared with numbers written down on another machine.
- `DistinctColorCount` or `MaxChannelDelta` equal to an exact number for GPU content.
- Exact colors of anti-aliased edges.
- Text pixels: text uses the browser's own font, so captures of text differ between machines.
- A color with no tolerance: Firefox may paint white as `#FEFEFE`.

## WebGPU

### Require an adapter, or test the fallback

A WebGPU page must be tested where WebGPU really works, and its fallback where it does not. `app.WebGpu` describes the current test case's browser: `RequireAdapter()` fails the test with the reason when there is no adapter, and `IsAvailable` and `ToString()` describe what was found. PlayTest starts Chrome and Edge with what the platform needs for a real adapter; Firefox is never given WebGPU, so its page shows the fallback:

```csharp
    [PlayTestFact]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge)]
    public async Task The_WebGPU_canvas_draws_the_same_picture_where_the_browser_has_an_adapter()
    {
        var gpu = Fixture.Application.WebGpu;
        gpu.RequireAdapter();
        gpu.IsAvailable.Should().BeTrue(gpu.ToString());
        await Page.GotoAsync("/canvas");
        var canvas = Page.Locator("#webgpu-canvas[data-state='ready']");
        await Expect(canvas).ToBeVisibleAsync(new() { Timeout = 15000 });

        var picture = PixelStats.FromPng(await canvas.ScreenshotAsync(new() { Stable = true }));

        // GPU output: a looser tolerance than the 2D canvas's.
        ShouldBeTheGalleryPicture(picture, tolerance: 16);
    }

    [PlayTestFact]
    [PlayTestBrowser(Browser.Firefox)]
    public async Task Firefox_has_no_WebGPU_here_and_the_page_shows_its_fallback()
    {
        var gpu = Fixture.Application.WebGpu;
        await Page.GotoAsync("/canvas");

        gpu.IsAvailable.Should().BeFalse();
        Action require = () => gpu.RequireAdapter();
        require.Should().Throw<PlayTestNotSupportedException>().WithMessage("Using WebGPU is not supported on Firefox; this test cannot pass on Firefox.");
        await Expect(Id("webgpu-fallback")).ToContainTextAsync("WebGPU is not available in this browser");
    }
```

`app.WebGpu` is found once, when that browser launches. Read it after the page is open - the base class opens it before the test body - or await `app.GetWebGpuAsync(browser)`; reading it earlier throws. A non-secure origin (plain http on a host that is not loopback) has no WebGPU at all; the loopback address PlayTest serves the application on is fine.

### Testing the fallback on Chrome or Edge

To see the fallback on a browser that could draw, launch an application of its own with the GPU switched off. The option holds for that application's whole life, so it never belongs in the shared fixture. From the package's AGENT-README.txt:

```csharp
    await using var app = await PlayTestApplication.LaunchAsync<MyApp.Api.Program>();   // WebGpu: Available
    var page = await app.NewPageAsync();
    app.WebGpu.RequireAdapter();     // fails with the reason when the browser has no adapter
    await page.GotoAsync("/scene");

    await using var noGpu = await PlayTestApplication.LaunchAsync<MyApp.Api.Program>(
        new PlayTestOptions { WebGpu = PlayTestWebGpu.Unavailable });                       // the fallback path
```

`PlayTestOptions.WebGpu` set to `null` or `Available` (the default) starts Chrome and Edge with what a real adapter needs; `Unavailable` starts them with the GPU off, so the application's own fallback shows. The low-level `IBrowserType.LaunchAsync` path sets nothing. The recipe "Check in a browser which pieces a page downloads, with and without WebGPU" in the CodeBrix.WebPlatform repository's [BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md) is a pattern that launches such an application.

### What app.WebGpu tells you

| Member | Meaning |
| --- | --- |
| `Browser`, `Requested` | The case's browser and what was asked for it |
| `IsAvailable` | A page of the application is given an adapter |
| `AdapterVendor`, `AdapterArchitecture`, `AdapterDevice`, `AdapterDescription` | The adapter, as the browser reports it |
| `FeatureStatus`, `GpuDescription` | Chrome and Edge's own GPU status |
| `UnavailableReason` | Why there is no adapter |
| `RequireAdapter()` | Fails the test with the reason when there is none |
| `ToString()` | All of it, for an assertion message |

`app.WebGpuOption` is the option the application was launched with. Whether a machine gives a real adapter depends on its GPU and driver, so assert `IsAvailable` or call `RequireAdapter()` before testing GPU output. The [WebGpu add-in](../add-ins/WebGpu.md) page covers the no-WebGPU path from the application's side.

## Sound

### A page that plays sound

A page plays audio, and the test checks that it starts, runs and stops - without anyone listening. The gallery's Audio page publishes its audio context's state and whether the tone plays as text; the test clicks Play and Stop and asserts those. Opened with `?autostart`, the page starts the tone without a click:

```csharp
    [Fact]
    public async Task The_tone_runs_when_played_and_stops()
    {
        await Page.GotoAsync("/audio");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Play tone" }).ClickAsync();

        await Expect(Id("audio-state")).ToHaveTextAsync("Audio context: running");
        await Expect(Id("tone-playing")).ToHaveTextAsync("Tone playing: true");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Stop" }).ClickAsync();
        await Expect(Id("tone-playing")).ToHaveTextAsync("Tone playing: false");
        await Expect(Id("audio-status")).ToHaveTextAsync("Tone stopped");
    }

    [Fact]
    public async Task The_tone_starts_without_a_click_when_the_page_is_opened_to_start_it()
    {
        await Page.GotoAsync("/audio?autostart");

        await Expect(Id("audio-state")).ToHaveTextAsync("Audio context: running");
        await Expect(Id("tone-playing")).ToHaveTextAsync("Tone playing: true");
        await Expect(Id("audio-log")).ToContainTextAsync("Autostart requested");
    }
```

The page reads the switch from the address it was opened with, through the platform's `opened_query_value`, from [audio.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/audio.rs):

```rust
    let autostart = use_hook(|| codebrix_webplatform::browser::opened_query_value("autostart").is_some());
    use_hook({
        let (tone, app) = (tone.clone(), app.clone());
        move || {
            if autostart {
                note(log, "Autostart requested");
                play(&tone, &app, log, state, playing);
            }
        }
    });
```

The browsers PlayTest launches always let sound start without a user gesture (`app.Audio.StartsWithoutUserGesture`), so no artificial click is needed. A browser that requires a gesture would leave the context "suspended" - which is exactly what the read-out would show.

### Observing the page's audio context

For proof that the audio really runs - a running audio context whose clock advances, not only the page saying so - `app.Audio.WaitForRunningAsync(page)` waits (10 seconds by default) for such a context and returns it, and `app.Audio.ContextsAsync(page)` lists every context of the document:

```csharp
    [PlayTestFact]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge)]
    public async Task The_tone_runs_an_audio_context_whose_clock_advances()
    {
        // Sound may start without a click under test, and the browser is muted unless the run says --audible.
        await Page.GotoAsync("/audio?autostart");

        var context = await Fixture.Application.Audio.WaitForRunningAsync(Page);

        context.IsRunning.Should().BeTrue(context.ToString());
        context.Type.Should().Be("realtime");
        context.CurrentTime.Should().BeGreaterThan(0);
        await Expect(Id("tone-playing")).ToHaveTextAsync("Tone playing: true");
    }
```

A returned `PlayTestAudioContext` has `Id`, `Type` (`"realtime"` or `"offline"`), `State` (`"suspended"`, `"running"` or `"closed"`), `IsRunning`, `SampleRate`, `CallbackBufferSize`, `MaxOutputChannelCount`, `CurrentTime` in seconds, and `RenderCapacity`. A new document starts with no contexts. A wait that runs out fails with "Timed out after ... waiting for a running audio context whose clock advances. Last seen: ...".

Observing audio contexts works on Chrome and Edge; on Firefox the calls fail with "Observing audio contexts is not supported on Firefox; this test cannot pass on Firefox." Sound still plays on Firefox without a click, so the page's own read-outs work there.

### Muted or audible

The browser is MUTED unless the run asks otherwise. A muted browser still runs its audio, so every observation above is the same either way:

| Where | How to make it audible |
| --- | --- |
| Command line | `--audible` (and `--muted` to force silence) |
| Environment | `CODEBRIX_PLAYTEST_AUDIBLE=true` |
| Project file | `<CodeBrixPlayTestAudible>true</CodeBrixPlayTestAudible>` |
| Code | `PlayTestOptions.Audible` |

`app.Audible` and `app.Audio.Audible` report the setting. Assert existence, state and an advancing clock - never an exact sample rate or buffer size, which depend on the sound device. Whether it SOUNDS right is for a person listening, with `--audible --headed`. A page that plays through the [Audio add-in](../add-ins/Audio.md) is observed the same way.

## Screenshots

### The page, the whole page, an element or an area

`Page.ScreenshotAsync()` captures the viewport as PNG bytes; `locator.ScreenshotAsync()` captures one element's box. Captures are at scale 1: one pixel is one CSS pixel. The gallery's tests check screenshots as pictures of the expected size, reading the width and height from the PNG header:

```csharp
[Collection(GalleryCollection.Name)]
public sealed class ScreenshotTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private static readonly byte[] PngSignature = { 0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A };

    /// <summary>The width and height a PNG's header gives.</summary>
    private static (int Width, int Height) PngSize(byte[] png)
    {
        png.Length.Should().BeGreaterThan(24);
        png.AsSpan(0, 8).ToArray().Should().Equal(PngSignature);
        return (BinaryPrimitives.ReadInt32BigEndian(png.AsSpan(16, 4)), BinaryPrimitives.ReadInt32BigEndian(png.AsSpan(20, 4)));
    }

    [Fact]
    public async Task A_page_screenshot_is_a_PNG_of_the_viewport()
    {
        await Page.GotoAsync("/locators");
        await Expect(Id("gallery-picture")).ToBeVisibleAsync();

        var png = await Page.ScreenshotAsync();

        PngSize(png).Should().Be((1920, 1080));
    }

    [Fact]
    public async Task A_full_page_screenshot_is_as_tall_as_the_page()
    {
        await Page.GotoAsync("/actions");
        await Expect(Id("far-button")).ToBeAttachedAsync();

        var png = await Page.ScreenshotAsync(new() { FullPage = true });

        var (width, height) = PngSize(png);
        width.Should().Be(1920);
        height.Should().BeGreaterThan(2400);
    }

    [Fact]
    public async Task An_element_screenshot_is_the_size_of_the_element()
    {
        await Page.GotoAsync("/canvas");
        var canvas = Page.GetByTestId("canvas-2d");
        await Expect(canvas).ToHaveAttributeAsync("data-state", "ready");

        var png = await canvas.ScreenshotAsync();

        PngSize(png).Should().Be((320, 180));
    }

    [Fact]
    public async Task A_clipped_screenshot_is_saved_to_a_file_as_well()
    {
        var folder = Directory.CreateTempSubdirectory("control-gallery-");
        try
        {
            var path = Path.Combine(folder.FullName, "clip.png");
            await Page.GotoAsync("/");
            await Expect(Id("site-name")).ToBeVisibleAsync();

            var png = await Page.ScreenshotAsync(new() { Clip = new Clip { X = 0, Y = 0, Width = 200, Height = 100 }, Path = path });

            PngSize(png).Should().Be((200, 100));
            (await File.ReadAllBytesAsync(path, TestContext.Current.CancellationToken)).Should().Equal(png);
        }
        finally
        {
            folder.Delete(true);
        }
    }

    [Fact]
    public async Task A_screenshot_can_be_a_JPEG()
    {
        await Page.GotoAsync("/");
        await Expect(Id("site-name")).ToBeVisibleAsync();

        var jpeg = await Page.ScreenshotAsync(new() { Type = ScreenshotType.Jpeg, Quality = 80 });

        jpeg[0].Should().Be(0xFF);
        jpeg[1].Should().Be(0xD8);
    }
}
```

These tests check SIZES, never pixels: text uses the browser's own font, so captures of text differ between machines. Element screenshots wait until the element is visible, like an action, scroll it into view and capture its box - on Chrome and Edge enclosed in whole pixels, so a box at a fractional position is one pixel wider.

| Option | Meaning |
| --- | --- |
| `Path` | Also write the file; folders are made, and the bytes are returned too |
| `Type` | `Png` (default), `Jpeg` or `Webp`; without it, the path's extension decides (`.png`, `.jpg`, `.jpeg`) |
| `Quality` | 0 to 100, not with PNG |
| `FullPage` | The whole scrollable page instead of the viewport |
| `Clip` | One area, trimmed to the viewport or page; nothing left fails |
| `OmitBackground` | No default page background (not on Firefox) |
| `Caret` | `Hide` by default |
| `Animations` | `Allow` by default; `Disabled` freezes finite animations at their end and infinite ones at their start (Chrome and Edge) |
| `Scale`, `Timeout` | The capture's scale and time limit |
| `Stable` | Capture again until two consecutive captures are identical - see below |

### Stable screenshots

`Stable = true` captures again about every 100 ms until two consecutive captures are identical, and returns that one. Use it whenever the picture may still be settling - a canvas after its first frames, text while web fonts load, since captures do not wait for web fonts by themselves. When the area never settles, it fails with a `System.TimeoutException` saying it was "Waiting for two consecutive identical screenshots."

> [!WARNING]
> An endless animation inside the captured area - a spinner, a looping canvas - never settles, so a `Stable` capture of it always times out. Capture an area without it, or freeze animations with `Animations = ScreenshotAnimations.Disabled` (Chrome and Edge).

A plain capture is quicker; use `Stable` only where the picture may still change.

### Measuring a whole page

A smoke check that a page rendered - not blank, the expected background, real content on it - on every browser, measured from a `Stable` page screenshot:

```csharp
    [PlayTestFact]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge, Browser.Firefox)]
    public async Task A_stable_screenshot_of_the_home_page_is_the_settled_viewport()
    {
        await Page.GotoAsync("/");
        await Expect(Id("home-intro")).ToBeVisibleAsync();

        var page = PixelStats.FromPng(await Page.ScreenshotAsync(new() { Stable = true }));

        page.Width.Should().Be(1920);
        page.Height.Should().Be(1080);
        // A white page with text on it: mostly (near) white - Firefox here paints this white as #FEFEFE, which is why
        // colours are compared with a tolerance - but not one flat colour.
        page.Coverage(PixelColor.White, tolerance: 8).Should().BeGreaterThan(0.5, page.ToString());
        page.IsUniform.Should().BeFalse();
        page.DistinctColorCount.Should().BeGreaterThan(16);
    }
```

The size equals the viewport, the background covers most of it within a tolerance, and it is not one flat color. Nothing here depends on the font, so the test passes on every machine.

## The evidence a failing test leaves

### Failure artifacts

There is nothing to write. When a test BODY fails in an xUnit v3 project, PlayTest writes - before the test's clean-up closes its pages - a folder:

```text
TestResults/PlayTest/<namespace below the root>/<Class>/<method>[/<Browser>][/test-case-N]/
```

under the run's working directory, which under Microsoft.Testing.Platform is the test project's output folder (`bin/<Configuration>/<tfm>/`). It holds:

| File | What it is |
| --- | --- |
| `page-1.png`, `page-2.png`, ... | A screenshot of each open page of the test |
| `failure.txt` | The test, the browser, the errors, each page's address, and the recent event stream of the test's contexts: actions with their steps and timing, navigation, console, requests and responses |

The test's output names the folder: "PlayTest failure artifacts (...): &lt;folder&gt;". Nothing is written for passed or skipped tests, for a test that failed before its body, or for one that never had a PlayTest page. A test's pages are those of the contexts it made - also in its constructor or `InitializeAsync` for `[PlayTestFact]` and `[PlayTestTheory]` cases - and any page it acted on; parallel tests each get their own.

Every time limit that runs out also says why in its message. Actions and navigation wait 30 seconds by default and throw `System.TimeoutException` with a CALL LOG of the operation's steps and what the page did meanwhile; assertions retry for 5 seconds and throw `PlayTestAssertionException` with what was expected, what was last seen and the same call log.

### Recording every step of a run

For a picture of every step of a passing run, record it with `--screenshotfolder`. The folder must already exist and be EMPTY. These are the sample's own commands, from its [MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/MAINTAINER-README.txt), with the headed, slowed-down run beside it:

```text
WATCHING A RUN (a desktop session is needed; never in an unattended run):
  CODEBRIX_PLAYTEST_SLOWMO=400 dotnet test --project tests/ControlGallery.PlayTests --headed --filter-class ControlGallery.Tests.FormTests
      the real browser window, every operation slowed down (SlowMo is 250 ms
      when headed unless the variable says otherwise)
  mkdir -p ~/Temp/gallery-shots && dotnet test --project tests/ControlGallery.PlayTests --screenshotfolder ~/Temp/gallery-shots
      a screenshot after every page operation of every test, with
      screenshot-index.json (the folder must exist and be empty)
```

The recording folder receives `screenshot-index.json` and, per test, these pictures:

| File | Taken |
| --- | --- |
| `screenshot-start.png` | Each page at the start of the body (`-page-2` for a second page) |
| `screenshot-1.png`, `screenshot-2.png`, ... | After every outermost PlayTest page operation: action, wait, assertion |
| `screenshot-final.png` | At the end, also when the test failed |

- **One image per outermost operation.** Nested operations and retries add none.
- **Browser cases add a `<Browser>/` level**, theory rows `test-case-N/`, and repeated runs `attempt-N/`.
- **The index** records the run - machine, assemblies, resolved preferences with their sources - and per test its id, name, browser, arguments, outcome, errors, duration, failure-artifacts folder and every screenshot (kind, step, operation, target, page, address, viewport, color scheme).
- **Tests may run in parallel while recording.** Recording needs an xUnit v3 project; `PlayTestOptions.ScreenshotFolder` turns it on from code.

Relative, absolute and `~/` paths are accepted. There is no trace or video recording in PlayTest: screenshots, `failure.txt` and the recording are its evidence.

### Watching a run

Tests run headless by default. `--headed` (or `CODEBRIX_PLAYTEST_HEADED=1`, or `PlayTestOptions.Headless = false`) shows the real browser windows and needs a desktop session; keep unattended runs headless. SlowMo pauses before every PlayTest operation: 250 ms when headed and 0 headless by default, changed with `CODEBRIX_PLAYTEST_SLOWMO=<ms>` or `PlayTestOptions.SlowMo`. [Getting started](getting-started.md) lists every switch, environment variable and project property.

## Several browsers

### One test, one result row per browser

Use `[PlayTestFact]` and `[PlayTestTheory]` in place of `[Fact]` and `[Theory]`, and name the browsers with `[PlayTestBrowser]`. Each browser is its own test case - the display name ends in " [Firefox]" and the case carries the trait `PlayTestBrowser=Firefox` - and a theory runs rows times browsers. The application's `NewPageAsync` opens the page in the CURRENT case's browser, so the test body names no browser. From [BrowserTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/PlayTestOnly/BrowserTests.cs):

```csharp
[Collection(GalleryCollection.Name)]
public sealed class BrowserTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    [PlayTestTheory]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge, Browser.Firefox)]
    [InlineData(GallerySteps.Alice, "Alice Example")]
    [InlineData(GallerySteps.Bob, "Bob Example")]
    public async Task Each_user_signs_in_and_sees_their_name_on_every_browser(string userName, string shownAs)
    {
        Fixture.Application.BrowserKind.Should().Be(PlayTestRun.CurrentBrowser.Value);

        await GallerySteps.SignInAsync(Page, userName);

        await Expect(Id("header-user")).ToHaveTextAsync("Signed in as " + shownAs);
    }
```

The rules, which [Getting started](getting-started.md#run-one-test-on-several-browsers) also covers from the fixture's side:

- **A browser that is not installed FAILS the case by default**, before any test code runs: "This test requires Firefox, which was not found on this host." Say `[PlayTestBrowser(Browser.Firefox, WhenMissing = MissingBrowser.Skip)]` for an optional browser, or pass `--missing-browser skip` for the whole run.
- **`[PlayTestBrowser]` may sit on the method, the class or the assembly**; the NEAREST level that has any wins.
- **A plain `[Fact]` carrying `[PlayTestBrowser]` on its method fails** with a message telling you to use `[PlayTestFact]`.
- **No attribute at any level**: the test runs once, on the run's default browser - Chrome unless `--browser`, `CODEBRIX_PLAYTEST_BROWSER` or `<CodeBrixPlayTestBrowser>` says otherwise.
- **Run one browser's cases only** with `--filter-trait "PlayTestBrowser=Firefox"`.

### Leave out a browser that cannot do what a test needs

Firefox is driven over WebDriver BiDi, whose commands cover less than the protocol Chrome and Edge speak. A call that needs something Firefox cannot do FAILS AT THE CALL - never a silent skip - with `PlayTestNotSupportedException` and a fixed message, so a test names only the browsers that can, and a test can even assert the failure:

```csharp
    // Firefox's protocol cannot read an element's accessible description, so this test names Chrome and Edge only.
    [PlayTestFact]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge)]
    public async Task The_tooltip_is_the_accessible_description_of_its_button()
    {
        await Page.GotoAsync("/actions");
        var hover = Page.GetByRole(AriaRole.Button, new() { Name = "Hover me" });

        await hover.HoverAsync();

        await Expect(hover).ToHaveAccessibleDescriptionAsync("Tooltip text");
    }

    // What the same assertion does on Firefox: it fails at once, saying why (here the failure is what the test checks).
    [PlayTestFact]
    [PlayTestBrowser(Browser.Firefox)]
    public async Task On_Firefox_an_assertion_it_cannot_make_fails_saying_so()
    {
        await Page.GotoAsync("/actions");
        var hover = Page.GetByRole(AriaRole.Button, new() { Name = "Hover me" });
        await hover.HoverAsync();

        Func<Task> describe = () => Expect(hover).ToHaveAccessibleDescriptionAsync("Tooltip text");

        await describe.Should().ThrowAsync<PlayTestNotSupportedException>()
            .WithMessage("Reading an element's accessible name, description or role is not supported on Firefox; this test cannot pass on Firefox.");
    }
```

The capabilities this page meets that Firefox lacks:

| What | Calls that meet it |
| --- | --- |
| Using WebGPU | `app.WebGpu.RequireAdapter()` (`IsAvailable` is false) |
| Observing audio contexts | `app.Audio.ContextsAsync` / `WaitForRunningAsync` |
| Taking a screenshot without the page's default background | `ScreenshotAsync` with `OmitBackground = true` (png, webp) |
| Stopping animations for a screenshot | `ScreenshotAsync` with `Animations = ScreenshotAnimations.Disabled` |

Firefox also never draws the text caret in captures, and since every Firefox page is a window of its own, a focus ring can be missing from a screenshot when tests run in parallel - the focused element still passes `ToBeFocusedAsync`. The full list is the WHAT FIREFOX CANNOT DO section of [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt).

## Pitfalls

- **Comparing screenshots with pictures from another machine or run.** Assert statistically with `PixelStats`, inside the running test.
- **Asserting colors with no tolerance, or anti-aliased edges at all.** Measure inside each shape, with 8 for a 2D canvas and 16 for GPU output.
- **A `Stable` capture of an area with an endless animation.** It never settles; capture around it, or disable animations.
- **Reading `app.WebGpu` before the case's browser launched.** Open a page first, or await `app.GetWebGpuAsync(browser)`.
- **Testing the WebGPU fallback in the shared fixture.** `PlayTestWebGpu.Unavailable` holds for an application's whole life; give the fallback test an application of its own.
- **Asserting an exact audio sample rate or buffer size.** Assert state and an advancing clock.
- **Asserting text pixels.** Text uses the browser's own font; check sizes or read the text.
- **Reading a recording folder that was not empty.** The folder must exist and be empty before the run.

---

**Where to go next**

- [Making pages testable](making-pages-testable.md) - publishing canvas, fallback and audio state for these tests to wait for
- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - the add-ins whose pages these tests check
- [BLUEPRINTS-PlayTest-CanvasAudioAndEvidence.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-CanvasAudioAndEvidence.md) - every recipe of this page, with the files they came from
- [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt) - the complete reference for `PixelStats`, WebGPU, sound and evidence
