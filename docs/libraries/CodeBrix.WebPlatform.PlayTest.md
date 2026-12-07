<sub>[CodeBrix](../../README.md) › [Libraries](README.md) › CodeBrix.WebPlatform.PlayTest</sub>

# CodeBrix.WebPlatform.PlayTest

**CodeBrix.WebPlatform.PlayTest is for user-level tests, written in C#, of CodeBrix.WebPlatform web
applications: a test drives a real installed browser - Google Chrome, Microsoft Edge or Mozilla Firefox -
the way a user would, pressing buttons, typing text and moving between pages, and asserts on what the
user would see.** One call starts the application's backend inside the test process and hands out pages
for it; lazy, strict locators, auto-waiting actions and retrying assertions do the rest. The browser is
driven directly from .NET over its own automation protocol, with no Node.js, no driver program and
nothing to download. You reference it from an xUnit v3 test project of a CodeBrix.WebPlatform
application.

| | |
| --- | --- |
| **Repository** | [ellisnet/CodeBrix.WebPlatform.PlayTest](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest) |
| **Packages** | [`CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever) |
| **License** | Apache License 2.0; see [License](#license) |
| **Requires** | .NET 10 or later; an xUnit v3 test project on the Microsoft.Testing.Platform runner; at least one supported browser installed on the machine that runs the tests (no browser is shipped or downloaded); the application's built frontend. Two dependencies arrive with the package: `Microsoft.AspNetCore.Mvc.Testing` (to host the backend in the test process) and [CodeBrix.Imaging](CodeBrix.Imaging.md) (to decode screenshots for pixel statistics) |
| **Use it from** | CodeBrix.WebPlatform web applications, from their test projects |
| **Platforms** | Google Chrome (the default), Microsoft Edge and Mozilla Firefox, on Windows, Linux and macOS |

## What it does

- Starts the application under test in one call: its backend hosted inside the test process on a real
  loopback port (with its services available to the test, and a hook to replace them), started as a
  program of its own, or a site already running; a fresh browser context per test, with the
  application's address, viewport and theme.
- Drives the browser through `IPage`, `ILocator`, `IBrowserContext`, `IBrowser`, `Assertions.Expect`,
  `AriaRole` and the option classes.
- Finds elements by role, text, label, placeholder, alt text, title, test id and CSS, with filtering,
  chaining, `First` / `Last` / `Nth`, `And` / `Or`, and strict mode.
- Waits before every action until its element is visible, enabled, stable and not covered, then sends real
  input: click, double-click, hover, fill, press, type, check, select, drag and drop, scroll, focus, tap,
  file upload.
- Sends keyboard, mouse and touch input, with held keys, chords and continuous pointer movement for
  game-style input.
- Retries assertions on locators and pages until they hold, with `Not`, the author's message and a call
  log of what happened.
- Handles several contexts and pages in one test (two signed-in users, live updates), popups, saved
  sign-in state, dialogs, file choosers, downloads, cookies, permissions, locale and time zone.
- Observes the network (requests, responses, bodies, WebSocket connections and frames, console messages,
  page errors) and intercepts it (fulfill, abort, delay or change a request by URL pattern).
- Takes page and element screenshots, with a `Stable` option that waits for a settled picture, and
  measures them with pixel statistics for checking rendered canvases - WebGPU included - by color
  shares, bounds and differences.
- Controls WebGPU at launch with adapter information, and observes the page's audio contexts.
- Adds runner support for xUnit v3: `[PlayTestFact]` / `[PlayTestTheory]` with `[PlayTestBrowser]` for one
  result row per browser, `[PlayTestOrientation]` for landscape (1920x1080) or portrait (1080x1920) pages,
  command-line switches, environment variables and project properties, headed mode with SlowMo,
  automatic failure screenshots and reports, and screenshot recording.

## When to use it

Use PlayTest for the tests a unit test cannot reach: the built frontend running in a real browser against
the real backend - forms, navigation, sign-in, live updates, downloads, canvases and sound. The backend's
own logic is better tested underneath it with xUnit, [SilverAssertions](SilverAssertions.md) and
[CodeBrix.TestMocks](CodeBrix.TestMocks.md); [Testing your web application](../webplatform/12-testing-your-web-application.md)
shows where each kind of test belongs. For a CodeBrix.Platform desktop application, the
[PlayTest test head](../platform/playtest/README.md) is the counterpart: the attribute names, preference
names, environment variable names, the fixed viewport and the evidence layout are the same on purpose, so
one habit serves both.

What it does not do:

- It does not ship, download or install a browser, and it does not drive Safari or WebKit.
- It does not use Node.js, and needs no separate driver program.
- It does not build the application's frontend.
- It does not reach into frames or embedded pages (the main frame only), service workers or web workers.
- It has no element or JavaScript handles (use locators and `EvaluateAsync`), no init scripts or exposed
  functions, no `SetContentAsync`, no tracing, video recording, HAR files, controlled clock, geolocation,
  device presets or extra browser command-line arguments.
- It does not compare screenshots with stored baselines, and it takes no selector strings other than CSS.
- It has no HTTP-only API client: a plain `HttpClient` serves for calling a backend directly.

## Getting started

```bash
dotnet add package CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever
```

Add it to a TEST project - never to an application, backend or build program. The package ID carries the
license suffix; the namespace does not, and every public type is in that one namespace. The retrying
assertions are a static class:

```csharp
using CodeBrix.WebPlatform.PlayTest;
using static CodeBrix.WebPlatform.PlayTest.Assertions;
```

Start the application once in a fixture, then test a page on all three browsers:

```csharp
using System.Threading.Tasks;
using CodeBrix.WebPlatform.PlayTest;
using Xunit;
using static CodeBrix.WebPlatform.PlayTest.Assertions;

public sealed class AppFixture : IAsyncLifetime
{
    public PlayTestApplication Application { get; private set; }

    public async ValueTask InitializeAsync()
        => Application = await PlayTestApplication.LaunchAsync<MyApp.Api.Program>();

    public async ValueTask DisposeAsync() => await Application.DisposeAsync();
}

public sealed class SignInTests(AppFixture fixture) : IClassFixture<AppFixture>
{
    [PlayTestFact]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge, Browser.Firefox)]
    public async Task Signing_in_shows_the_user_name()
    {
        var page = await fixture.Application.NewPageAsync();
        await page.GotoAsync("/sign-in");

        await page.GetByLabel("User name").FillAsync("alice");
        await page.GetByLabel("Password").FillAsync("alice-password");
        await page.GetByRole(AriaRole.Button, new() { Name = "Sign in" }).ClickAsync();

        await Expect(page.GetByTestId("user-name")).ToHaveTextAsync("Alice Example");
        await page.Context.CloseAsync();
    }
}
```

The test names no address and no browser: `GotoAsync` is relative to the application's address, and
`NewPageAsync` follows the current case's browser, so the one method runs as three result rows.

Run the tests on another browser, or headed and slowed down:

```bash
dotnet test --project MyApp.PlayTests --browser firefox
CODEBRIX_PLAYTEST_SLOWMO=400 dotnet test --project MyApp.PlayTests --headed
```

<details>
<summary>The minimum test project file and global.json</summary>

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <OutputType>Exe</OutputType>
    <Nullable>disable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <IsPackable>false</IsPackable>
    <UseMicrosoftTestingPlatformRunner>true</UseMicrosoftTestingPlatformRunner>
    <!-- optional project preferences -->
    <CodeBrixPlayTestBrowser>Chrome</CodeBrixPlayTestBrowser>
    <CodeBrixPlayTestPreferredOrientation>Landscape</CodeBrixPlayTestPreferredOrientation>
    <CodeBrixPlayTestPreferredTheme>Light</CodeBrixPlayTestPreferredTheme>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\backend\MyApp.Api\MyApp.Api.csproj" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever" />
    <PackageReference Include="xunit.v3" />
    <PackageReference Include="SilverAssertions.ApacheLicenseForever" />
  </ItemGroup>
</Project>
```

`global.json` beside the solution:

```json
{
  "sdk": { "version": "<the SDK you use>", "rollForward": "latestFeature" },
  "test": { "runner": "Microsoft.Testing.Platform" }
}
```

</details>

[PlayTest for CodeBrix.WebPlatform](../webplatform/playtest/README.md) and its
[getting started page](../webplatform/playtest/getting-started.md) build the test project, the fixture
and a base class step by step.

## Key concepts

### The test project

A PlayTest project is an xUnit v3 test project, which is a program (`OutputType` `Exe`), on the
Microsoft.Testing.Platform runner. `UseMicrosoftTestingPlatformRunner` MUST be true, or the PlayTest
switches (`--browser`, `--headed`, `--screenshotfolder` and the rest) are not registered; the solution's
`global.json` selects the runner for `dotnet test`. Nothing else is added: the package compiles a small
runner adapter into the test project. The in-process launch mode needs a `ProjectReference` to the backend
and the backend's `public partial class Program`, which CodeBrix.WebPlatform backends declare.

### One result row per browser

`[PlayTestFact]` and `[PlayTestTheory]` replace `[Fact]` and `[Theory]`, and `[PlayTestBrowser]` names the
browsers. Each browser is its own test case, with a display name ending in the browser and a
`PlayTestBrowser` trait to filter on. The attribute may sit on the method, the class or the assembly, and
the nearest level wins. A browser that is not installed fails the case by default
(`WhenMissing = MissingBrowser.Fail`) before any test code runs; `MissingBrowser.Skip` reports it skipped.
With no attribute at any level, the test runs once, on the project's default browser.

```csharp
[PlayTestFact]
[PlayTestBrowser(Browser.Chrome)]                                    // Chrome required
[PlayTestBrowser(Browser.Firefox, WhenMissing = MissingBrowser.Skip)] // Firefox optional
public async Task Dashboard_loads() { /* ... */ }
```

### Orientation and theme

Every page has a fixed viewport at device scale 1: 1920 x 1080 CSS pixels in landscape (the default) or
1080 x 1920 in portrait, chosen per test with `[PlayTestOrientation(ScreenOrientation.Portrait)]`. The
color scheme is the run's simulated theme, light unless the run asks for dark, and never follows the
desktop's own theme - so a test gives the same answer on every machine.

### Preferences

Each preference is resolved once, highest priority first: code (`PlayTestOptions`), command-line switch,
environment variable, MSBuild property in the test project, default.

| Preference | Switch | Environment variable | Default |
| --- | --- | --- | --- |
| Default browser | `--browser=chrome\|edge\|firefox` | `CODEBRIX_PLAYTEST_BROWSER` | Chrome |
| Missing browser | `--missing-browser=skip\|fail` | `CODEBRIX_PLAYTEST_MISSING_BROWSER` | per test |
| Orientation | `--orientation=landscape\|portrait` | `CODEBRIX_PLAYTEST_ORIENTATION` | landscape |
| Theme | `--theme=light\|dark` | `CODEBRIX_PLAYTEST_THEME` | light |
| Headed | `--headed` / `--headless` | `CODEBRIX_PLAYTEST_HEADED` | headless |
| Sound | `--audible` / `--muted` | `CODEBRIX_PLAYTEST_AUDIBLE` | muted |
| SlowMo | - | `CODEBRIX_PLAYTEST_SLOWMO` | 250 ms headed, 0 headless |
| Screenshot recording | `--screenshotfolder=<path>` | - | off |

`CODEBRIX_PLAYTEST_CHROME_PATH`, `_EDGE_PATH` and `_FIREFOX_PATH` override where each browser is found.

### Launching the application

`PlayTestApplication` is the web application under test: its backend plus the browsers that open it.
Start ONE per test process in a fixture, take a fresh page or context from it per test, and dispose it at
the end of the run.

| Mode | Call | Notes |
| --- | --- | --- |
| In process (the normal mode) | `PlayTestApplication.LaunchAsync<MyApp.Api.Program>()` | The backend's own `Program` on a real loopback port; `app.Services` is the backend's service provider; `ConfigureServices` replaces services |
| A separate program | `PlayTestApplication.LaunchProcessAsync(PlayTestProcessStartInfo.ForProject(path))` | Started with `dotnet run`, stopped with every process it started; state is read over HTTP |
| A site already running | `PlayTestApplication.AttachAsync(url)` | Starts and stops nothing |

The backend runs in the Production environment by default, so tests see the strict
Content-Security-Policy, headers and error bodies users get. `app.WaitForAsync(probe, predicate)` polls
backend state until it holds.

### The frontend-built rule

A CodeBrix.WebPlatform backend serves the BUILT frontend from `frontend-built/` and reads it once at
start-up. PlayTest never builds the frontend: it checks that the folder holds an application and otherwise
fails with a message naming the build program. Build the frontend first, or let the fixture do it with
`PlayTestOptions.EnsureFrontendBuilt`, and relaunch after a rebuild.

### Locators, actions and assertions

Locators are LAZY - resolved again on every use - and STRICT: an action or read meant for one element
fails at once when several match. Names and texts match a case-insensitive substring unless
`Exact = true`; `GetByTestId` matches `data-testid`. Every action waits up to 30 seconds by default for its
element to be ready and then sends real input through the browser's input pipeline; every assertion
retries for 5 seconds by default and then throws `PlayTestAssertionException` with what was expected, what
was last seen and a call log. A CodeBrix.WebPlatform frontend renders after the load event, so wait for
what the user sees - the retrying assertions - not for load states.

### Network, popups and saved state

The `RunAndWaitFor...` forms start waiting BEFORE the action, for a response, a popup, a download, a
WebSocket or a console message. `page.RouteAsync` stubs, aborts, delays or changes requests by URL
pattern. `context.StorageStateAsync` saves cookies and local storage, and a new context can start signed
in from it.

### Evidence and pixel statistics

When a test body fails, PlayTest writes a screenshot of each open page and a `failure.txt` with the
recent events under `TestResults/PlayTest/` in the test project's output folder. `--screenshotfolder`
records a screenshot after every outermost operation. `PixelStats` measures the PNG bytes a screenshot
returned in the running test - coverage of a color, bounds, centroid, luminance, symmetry, differences
between two captures - because GPU output, fonts and anti-aliasing differ between machines, drivers and
browsers. There are no stored pictures and no baselines.

### WebGPU and sound

`PlayTestOptions.WebGpu` starts Chrome and Edge with what the platform needs for a real adapter
(`Available`, the default) or with the GPU switched off (`Unavailable`) so the application's own fallback
shows. `app.WebGpu` describes the adapter, and `RequireAdapter()` fails with the reason when there is none.
`app.Audio` observes the page's audio contexts; the browser is muted by default but still runs its audio,
and sound may start without a user gesture.

### What Firefox cannot do

Firefox is driven over a protocol whose commands cover less. A call that needs something it cannot do
fails at the call - it is never skipped - with `PlayTestNotSupportedException` and the message
`<What> is not supported on Firefox; this test cannot pass on Firefox.` The gaps include hidden-role
queries, accessible descriptions, touch input, HTML5 drag and drop, WebSocket frames, WebGPU and audio
contexts; name Chrome and Edge in `[PlayTestBrowser]` for such a test.

## Examples

A fixture for the whole run and a base class that hands every test a fresh page and closes its contexts:

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using CodeBrix.WebPlatform.PlayTest;
using Microsoft.AspNetCore.Hosting;          // ConfigureLogging on the web host builder
using Microsoft.Extensions.Logging;
using Xunit;

namespace MyApp.PlayTests;

public sealed class AppFixture : IAsyncLifetime
{
    public PlayTestApplication Application { get; private set; }

    public async ValueTask InitializeAsync()
        => Application = await PlayTestApplication.LaunchAsync<MyApp.Api.Program>(new PlayTestOptions
        {
            ConfigureWebHost = builder => builder.ConfigureLogging(logging => logging.SetMinimumLevel(LogLevel.Warning)),
        });

    public async ValueTask DisposeAsync()
    {
        if (Application != null)
        {
            await Application.DisposeAsync();
        }
    }
}

[CollectionDefinition(Name)]
public sealed class AppCollection : ICollectionFixture<AppFixture>
{
    public const string Name = "My application";
}

public abstract class ApplicationTests : IAsyncLifetime
{
    private readonly List<IBrowserContext> contexts = new List<IBrowserContext>();

    protected ApplicationTests(AppFixture fixture) => Fixture = fixture;

    protected AppFixture Fixture { get; }

    protected IPage Page { get; private set; }

    protected static ILocatorAssertions Expect(ILocator locator) => Assertions.Expect(locator);

    protected static IPageAssertions Expect(IPage page) => Assertions.Expect(page);

    protected async Task<IBrowserContext> NewContextAsync(BrowserNewContextOptions options = null)
    {
        var context = await Fixture.Application.NewContextAsync(options);
        contexts.Add(context);
        return context;
    }

    public async ValueTask InitializeAsync()
    {
        Page = await Fixture.Application.NewPageAsync();   // the current case's browser and orientation
        contexts.Add(Page.Context);
    }

    public async ValueTask DisposeAsync()
    {
        foreach (var context in contexts)
        {
            await context.CloseAsync();
        }
        contexts.Clear();
    }
}
```

A test class on that base, with a portrait-only test:

```csharp
using System.Threading.Tasks;
using CodeBrix.WebPlatform.PlayTest;
using Xunit;

namespace MyApp.PlayTests;

[Collection(AppCollection.Name)]
public sealed class SignInTests(AppFixture fixture) : ApplicationTests(fixture)
{
    [PlayTestFact]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge, Browser.Firefox)]
    public async Task Signing_in_shows_the_user_name()
    {
        //Arrange
        await Page.GotoAsync("/sign-in");

        //Act
        await Page.GetByLabel("User name").FillAsync("alice");
        await Page.GetByLabel("Password").FillAsync("alice-password");
        await Page.GetByRole(AriaRole.Button, new() { Name = "Sign in" }).ClickAsync();

        //Assert
        await Expect(Page).ToHaveURLAsync("/home");     // relative to BaseURL
        await Expect(Page.GetByTestId("user-name")).ToHaveTextAsync("Alice Example");
    }

    [PlayTestFact]
    [PlayTestOrientation(ScreenOrientation.Portrait)]
    public async Task The_menu_button_shows_in_portrait()
    {
        //Act
        await Page.GotoAsync("/");

        //Assert
        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Menu" })).ToBeVisibleAsync();
    }
}
```

A canvas test on Chrome and Edge that requires a WebGPU adapter, waits for the state the page publishes
and measures the picture statistically (`Should()` is SilverAssertions):

```csharp
[PlayTestFact]
[PlayTestBrowser(Browser.Chrome, Browser.Edge)]
public async Task The_scene_draws_on_the_canvas()
{
    //Arrange
    Fixture.Application.WebGpu.RequireAdapter();
    await Page.GotoAsync("/scene");
    var canvas = Page.Locator("#scene[data-state='ready']");
    await Expect(canvas).ToBeVisibleAsync(new() { Timeout = 15000 });

    //Act
    var picture = PixelStats.FromPng(await canvas.ScreenshotAsync(new() { Stable = true }));

    //Assert
    picture.IsUniform.Should().BeFalse(picture.ToString());
    picture.Coverage(PixelColor.Parse("#1E3A8A"), tolerance: 16).Should().BeGreaterThan(0.3);
}
```

Stubbing a backend call so the page shows known data:

```csharp
await page.RouteAsync("**/api/items", route => route.FulfillAsync(new()
{
    Json = new[] { new { id = 1, name = "Stubbed" } },
}));
```

## Using it in a CodeBrix.WebPlatform application

The test project sits beside the backend and the build program in the application's solution and
references the backend project. Make the pages testable as you build them: native roles, accessible names
and test ids on every control, a status line that says what happened, and state published as text or
attributes - who is signed in, whether a canvas is ready - so a test can assert it with the retrying
`Expect`.

| Subject | Page |
| --- | --- |
| What PlayTest is, the page set, a first test | [PlayTest for CodeBrix.WebPlatform](../webplatform/playtest/README.md) |
| The test project, the fixture, a fresh page per test, headless or headed | [Getting started](../webplatform/playtest/getting-started.md) |
| Navigation, every locator kind, actions and assertions | [Locators, actions and assertions](../webplatform/playtest/locators-actions-and-assertions.md) |
| Forms, keyboard and pointer, dialogs, uploads, downloads, clipboard, popups | [Forms, input, dialogs and files](../webplatform/playtest/forms-input-dialogs-and-files.md) |
| Requests, real-time connections, storage, viewport, color scheme, locale | [Network, state and environment](../webplatform/playtest/network-state-and-environment.md) |
| Canvas and WebGPU pages, audio, screenshots, failure evidence | [Canvas, audio and evidence](../webplatform/playtest/canvas-audio-and-evidence.md) |
| Roles, names, test ids, status lines and backend reset hooks | [Making pages testable](../webplatform/playtest/making-pages-testable.md) |
| Where browser tests sit among the application's tests | [Testing your web application](../webplatform/12-testing-your-web-application.md) |

The recipes are the repository's blueprint files, drawn from the ControlGallery sample and its tests;
start at
[BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-Index.md).

## Pitfalls

- Referencing the package from an application, backend or build project. It is for test projects only.
- Searching for a package named plain `CodeBrix.WebPlatform.PlayTest`. The package ID ends in
  `.ApacheLicenseForever`.
- Forgetting `UseMicrosoftTestingPlatformRunner`: the switches are then unknown to the test program.
- Putting `[PlayTestBrowser]` on a plain `[Fact]` or `[Theory]`: the test fails with a message; use
  `[PlayTestFact]` / `[PlayTestTheory]`.
- Expecting a missing browser to skip: the default is FAIL. Say `WhenMissing = MissingBrowser.Skip`, or
  pass `--missing-browser skip`.
- Testing a frontend that was not built: the launch fails with the frontend-built message. Build it (or
  use `EnsureFrontendBuilt`), and relaunch after a rebuild - the backend reads it once at start-up.
- Expecting the Development environment: the backend runs in Production unless `EnvironmentName` says
  otherwise.
- Selector strings with `text=`, `xpath=`, `>>` or `:has-text`: selectors are CSS only; use the `GetBy...`
  locators.
- Acting on a locator that matches several elements: strict mode fails at once. Use `First` / `Nth` or
  narrow it.
- Waiting for load states before asserting on a CodeBrix.WebPlatform page: the page renders after load;
  assert with `Expect`, which retries.
- Attaching a dialog handler that never answers: the action times out. With no handler at all, dialogs
  are dismissed for you.
- Reading `app.WebGpu` before the case's browser launched: open a page first, or await
  `app.GetWebGpuAsync(browser)`.
- Comparing screenshots pixel-exactly with pictures from another machine or run, or asserting an exact
  audio sample rate: assert statistically with `PixelStats`, and assert existence, state and an advancing
  clock for audio.
- Running clipboard tests in parallel on one browser: a browser has one clipboard for all its contexts.
- Using Firefox for a capability it lacks: name Chrome and Edge in `[PlayTestBrowser]` for such a test.
- Treating "Zero tests ran" with exit code 0 as success in CI: an all-skipped run exits with 0. Check the
  summary, or pass `--minimum-expected-tests 1`.
- Starting the application per test: start it once per test process and take a fresh context per test - a
  context is cheap, a browser launch is not. Prefer the `RunAndWaitFor...` forms and retrying assertions to
  fixed delays.

## Samples and tools in the repository

| Name | What it demonstrates | Where |
| --- | --- | --- |
| ControlGallery | A normal CodeBrix.WebPlatform application - an ASP.NET Core backend, its build program and a Rust / Dioxus frontend under the platform's strict Content-Security-Policy - with one page per group of controls and interactions: buttons, links, text inputs, checkboxes, radio groups, select lists, sliders, date and file inputs, dialogs, menus, tabs, tables and lists; click, hover, typing and key chords, drag and drop, scrolling, the clipboard, uploads and downloads; navigation, sign-in, live updates over a SignalR hub for two users, delayed and failing responses, light and dark themes, landscape and portrait layouts, a WebGPU canvas and a page with plain browser audio. Every control has a role, an accessible name and a test id | [`samples/ControlGallery`](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery) |
| ControlGallery tests | The fixture and base class, consuming the package exactly as a consumer does, and the tests a consumer copies from: every control and interaction, plus `[PlayTestBrowser]` across Chrome, Edge and Firefox, `[PlayTestOrientation]`, Stable screenshots measured with `PixelStats`, WebGPU and sound | [`samples/ControlGallery/tests/ControlGallery.PlayTests`](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery/tests/ControlGallery.PlayTests) |
| The fixture application | The CodeBrix.WebPlatform application the library's own tests drive in real browsers, with pages built so that every test has a visible, deterministic outcome | [`tests/CodeBrix.WebPlatform.PlayTest.Tests.Site`](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/tests/CodeBrix.WebPlatform.PlayTest.Tests.Site) |
| Library tests | The launch layer, the browser engine, the network, evidence and the runner, by area, against Chrome, Edge and Firefox | [`tests/CodeBrix.WebPlatform.PlayTest.Tests`](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/tests/CodeBrix.WebPlatform.PlayTest.Tests) |

ControlGallery has its own solution, `global.json` and documentation; build and run it from its own
folder, as its `MAINTAINER-README.txt` describes, never from the repository root.

## Documentation and source

| Document | Where |
| --- | --- |
| Overview (README) | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/README.md) |
| Complete API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt) |
| How-to recipes from the ControlGallery sample | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-Index.md) |
| Testing topics the sample does not demonstrate yet | [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-NotYetCovered.md) |
| Non-package content in the repository | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/EXTRAS-README.txt) |
| Map of every document in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/README-INDEX.txt) |
| Tests (worked examples of every API) | [tests/CodeBrix.WebPlatform.PlayTest.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/tests/CodeBrix.WebPlatform.PlayTest.Tests) |
| Samples | [samples/ControlGallery](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery) |

XML documentation ships alongside the assembly.

## License

CodeBrix.WebPlatform.PlayTest is licensed under the Apache License 2.0, and the license is also named in
the package ID (`CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever`). For the provenance and licensing of
open source code included in this library, see
[THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/THIRD-PARTY-NOTICES.txt)
in the repository.

---

**Where to go next**

- [PlayTest for CodeBrix.WebPlatform](../webplatform/playtest/README.md) - the browser-testing pages of the track, from a first test onward
- [Testing your web application](../webplatform/12-testing-your-web-application.md) - backend, frontend and browser tests together
- [Library catalog](README.md) - every CodeBrix library by topic
- [ellisnet/CodeBrix.WebPlatform.PlayTest on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest) - source, tests and samples
