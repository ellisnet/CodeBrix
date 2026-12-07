<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › PlayTest</sub>

# PlayTest

**This page set is about browser tests of CodeBrix.WebPlatform web applications: CodeBrix.WebPlatform.PlayTest lets a test written in C# with xUnit drive a real installed browser - Google Chrome, Microsoft Edge or Mozilla Firefox - the way a user would, pressing buttons, typing text and moving between pages, and assert on what the user would see.** One call starts the application's backend inside the test process and hands out pages for it; lazy, strict locators, actions that wait by themselves and retrying assertions do the rest. Testing a CodeBrix.Platform desktop application is a different library with its own page set: [PlayTest for CodeBrix.Platform applications](../../platform/playtest/README.md).

A test body, from the repository's [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/README.md):

```csharp
var page = await fixture.Application.NewPageAsync();
await page.GotoAsync("/sign-in");

await page.GetByLabel("User name").FillAsync("alice");
await page.GetByLabel("Password").FillAsync("alice-password");
await page.GetByRole(AriaRole.Button, new() { Name = "Sign in" }).ClickAsync();

await Expect(page.GetByTestId("user-name")).ToHaveTextAsync("Alice Example");
```

The browser is driven directly from .NET over its own automation protocol. There is no Node.js, no driver program and nothing to download: PlayTest uses the browser already installed on the machine, and nothing in it uses, needs or talks to Node.js - the same rule as the rest of [CodeBrix.WebPlatform](../01-what-is-codebrix-webplatform.md). The unit and integration tests underneath the browser tests are the subject of [12 - Testing your web application](../12-testing-your-web-application.md).

## What you get

- **The application under test in one call.** `PlayTestApplication.LaunchAsync<Program>()` hosts the application's ASP.NET Core backend inside the test process on a real loopback port, with its services available to the test and a hook to replace them. The backend can also be started as a program of its own, or a site that is already running can be attached.
- **A fresh browser context per test**, with the application's address, a fixed viewport and the run's color scheme already set, so tests never see each other's cookies, storage or open pages.
- **Locators** by role, text, label, placeholder, alt text, title, test id and CSS, with filtering, chaining, `First` / `Last` / `Nth`, `And` / `Or`, and strict mode.
- **Actions that wait** until their element is visible, enabled, stable and not covered, then send real input through the browser's input pipeline: click, double-click, hover, fill, press, type, check, select, drag and drop, scroll, focus, tap and file upload.
- **Keyboard, mouse and touch input**, with held keys, chords and continuous pointer movement for game-style input.
- **Retrying assertions** on locators and pages, with `Not`, the author's own message and a call log of what happened.
- **Several contexts and pages in one test** - two signed-in users, live updates - plus popups, saved sign-in state, dialogs, file choosers, downloads, cookies, permissions, locale and time zone.
- **The network**: requests, responses, bodies, WebSocket connections and frames, console messages and page errors observed, and requests fulfilled, aborted, delayed or changed by URL pattern.
- **Evidence**: page and element screenshots, a `Stable` option that waits for a settled picture, `PixelStats` for checking rendered canvases - WebGPU included - by color shares, bounds and differences, automatic failure screenshots and reports, and screenshot recording of a whole run.
- **WebGPU launch control** with adapter information, and observation of the page's audio contexts.
- **xUnit v3 runner support**: `[PlayTestFact]` / `[PlayTestTheory]` with `[PlayTestBrowser]` for one result row per browser, `[PlayTestOrientation]` for landscape (1920 x 1080) or portrait (1080 x 1920) pages, and command-line switches, environment variables and project properties for the run's preferences, headed mode and slow motion included.

## The package

| Package | What it is | Reference it from |
| --- | --- | --- |
| [`CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever) | The launch layer, the browser API (pages, locators, actions, assertions, network, evidence) and the xUnit v3 runner support | A test project only - never an application, a backend or a build program |

The package is Apache 2.0. Its assembly and its one namespace are `CodeBrix.WebPlatform.PlayTest`: every public type is in that namespace, the option classes and small data types included, so one `using` line serves a test file. There is no package named plain `CodeBrix.WebPlatform.PlayTest`; the package ID ends in `.ApacheLicenseForever`.

Two dependencies arrive with it, and a test project does not add them itself: `Microsoft.AspNetCore.Mvc.Testing`, which hosts the backend inside the test process, and [CodeBrix.Imaging](../../libraries/CodeBrix.Imaging.md), which decodes screenshots for pixel statistics. The library page [CodeBrix.WebPlatform.PlayTest](../../libraries/CodeBrix.WebPlatform.PlayTest.md) has the package facts in one place, and the authoritative API reference is the package's own [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt), which also ships inside the package.

## What a test run needs

- **.NET 10 or later.** The test project targets `net10.0` or later.
- **At least one supported browser, installed**: Google Chrome (the default), Microsoft Edge or Mozilla Firefox, on Windows, Linux or macOS. The package ships no browser and never downloads one.
- **The application's built frontend.** A CodeBrix.WebPlatform backend serves the frontend its build program built, and PlayTest never builds it. Rust is needed only to build the frontend, as for any CodeBrix.WebPlatform application - see [02 - Your first web application](../02-your-first-web-application.md) for the toolchain.
- **xUnit v3 on the Microsoft Testing Platform runner** for the attributes, the switches, the failure artifacts and recording. Under another runner the API and `PlayTestApplication` work, and so do environment variables and project properties, but there are no per-browser cases, no switches, no failure artifacts and no recording.

## How it fits into a solution

A PlayTest project is an ordinary test project beside the application. It references the backend project, so the backend's own `Program` can run inside the test process, and it reads the frontend the build program has already built into the backend's folder.

```mermaid
flowchart LR
  Build[Build program] -->|builds the frontend into| Built[frontend-built in the backend folder]
  Front[Rust frontend] --> Build
  Api[Backend project] --> Built
  Api --> Tests[MyApp.PlayTests]
  Pkg[CodeBrix.WebPlatform.PlayTest] --> Tests
  Tests -->|drives| Browser[Installed Chrome, Edge or Firefox]
```

```text
backend/MyApp.Api/               the ASP.NET Core backend (public partial class Program)
  frontend-built/                build output: the frontend the backend serves
build/MyApp.BuildFrontend/       the build program that builds the frontend
frontend/                        the Rust frontend
tests/MyApp.PlayTests/           the browser tests: xUnit v3, a reference to the backend
```

One application is started per test process and shared by every test; each test gets a fresh browser context and page from it. A context is cheap and a browser launch is not, which is why the fixture starts things once.

### How PlayTest reads the page

PlayTest asks the browser itself - its accessibility tree, element boxes, computed styles and hit tests - over the browser's automation protocol, and reasons in C#. Accessible names, descriptions and roles are therefore the browser's own. A small catalog of named script functions of the library's own is used only where a browser's protocol has no answer (mostly on Firefox); it works under the application's strict Content-Security-Policy, and nothing is added to or changed in the page.

### The web sibling of the desktop PlayTest

The two PlayTest libraries test different things - this one drives a browser over a web application, the other runs a CodeBrix.Platform application's XAML offscreen - but the attribute names, preference names, environment variable names, the fixed viewport and the evidence layout are the same on purpose, so one habit serves both. A team that already writes [desktop PlayTests](../../platform/playtest/README.md) will recognize `[PlayTestOrientation]`, `CODEBRIX_PLAYTEST_THEME` and `--screenshotfolder` here.

## A complete minimal example

The example application has a backend project `backend/MyApp.Api`, a sign-in page at `/sign-in` with a "User name" field, a "Password" field and a "Sign in" button, and a `user-name` test id that shows who is signed in. The files below are the package's own complete example, from its [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt).

**1. `tests/MyApp.PlayTests/MyApp.PlayTests.csproj`** - an xUnit v3 test program on the Microsoft Testing Platform runner, with a reference to the backend:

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

`UseMicrosoftTestingPlatformRunner` is what registers PlayTest's switches with the test program. [SilverAssertions](../../libraries/SilverAssertions.md) is the value-assertion library the examples use for `Should()`; any value-assertion library works.

**2. `global.json`** beside the solution selects the same runner for `dotnet test`:

```json
{ "test": { "runner": "Microsoft.Testing.Platform" } }
```

**3. `tests/MyApp.PlayTests/AppFixture.cs`** - starts the application once for the run, shares it through a collection, and gives every test a fresh page in a base class:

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

**4. `tests/MyApp.PlayTests/SignInTests.cs`** - one test on three browsers and one in portrait:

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

The first test runs once per browser it names, each as its own result row ("... [Firefox]"). The second names no browser, so it runs once on the run's default browser, Chrome unless the run says otherwise, with a 1080 x 1920 page.

**5. Build the frontend, then run the tests.** The application's build program builds the frontend (`dotnet run --project build/MyApp.BuildFrontend -- build`); then `dotnet test` runs the suite. These command lines are the repository README.md's and AGENT-README's:

```bash
dotnet test --project MyApp.PlayTests --browser firefox
CODEBRIX_PLAYTEST_SLOWMO=400 dotnet test --project MyApp.PlayTests --headed
dotnet test --project MyApp.PlayTests --browser edge --theme dark
```

Runs are headless by default. `--browser firefox` makes Firefox the default browser for tests that name none; `--headed` shows the real browser windows, and the environment variable slows every operation down so that a person can follow along; `--theme dark` gives every page the dark color scheme. [Getting started](getting-started.md) explains every piece and every switch.

> [!IMPORTANT]
> PlayTest tests the frontend the backend serves and never builds it. When the frontend has not been built, the launch fails with a `PlayTestException` that names the problem and the build program. Build the frontend first, and run the tests again after every frontend build - the backend reads the built frontend once, when it starts.

## Three ways to start the application

| Mode | Call | When |
| --- | --- | --- |
| In process (the normal mode) | `PlayTestApplication.LaunchAsync<MyApp.Api.Program>()` | The test project references the backend; `app.Services` reads and prepares backend state directly |
| A separate program | `PlayTestApplication.LaunchProcessAsync(PlayTestProcessStartInfo.ForProject(...))` | The backend must run as a process of its own, from its project or a published folder |
| A site already running | `PlayTestApplication.AttachAsync("http://127.0.0.1:5251/")` | Something else starts the site; PlayTest starts and stops nothing |

All three hand out pages and contexts the same way. [Getting started](getting-started.md#other-ways-to-start-the-application) shows each.

## The browsers

| Browser | How it is chosen | Notes |
| --- | --- | --- |
| Google Chrome | `Browser.Chrome`; the default | Every capability |
| Microsoft Edge | `Browser.Edge`, `--browser edge` | Behaves the same as Chrome |
| Mozilla Firefox | `Browser.Firefox`, `--browser firefox` | A few capabilities are missing; a call that needs one fails at the call with a message that says so, never silently |

PlayTest finds each browser in its standard install locations, starts it with a fresh temporary profile, and removes the profile and ends the browser's processes at teardown, also when a test fails. The [Firefox list](getting-started.md#what-firefox-cannot-do) says exactly which calls fail there.

## The pages

| Page | What it covers |
| --- | --- |
| [Getting started](getting-started.md) | The test project, `global.json`, the built frontend, the fixture that starts the application and the browser once, a fresh page per test, reading and resetting backend state, shared steps, the other hosting modes, running headless or headed, browsers per test, orientation and the run's preferences |
| [Locators, actions and assertions](locators-actions-and-assertions.md) | Navigation and the browser's history, every locator kind, strict mode, filtering and chaining, hidden versus missing elements, the retrying assertions and their time limits, and clicks, hovers, focus and scrolling with the checks every action waits for |
| [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) | Every kind of form control, typed keys, chords and held keys, the mouse and the wheel, drag and drop, the browser's dialogs, uploads, downloads, the clipboard and popups |
| [Network, state and environment](network-state-and-environment.md) | Waiting for and reading requests and responses, routes that stub, abort or delay, WebSockets and live updates between two users, cookies and saved sign-in state, viewport, color scheme, locale, time zone and permissions |
| [Canvas, audio and evidence](canvas-audio-and-evidence.md) | Canvas and WebGPU pages measured with `PixelStats`, sound, screenshots, the evidence a failing test leaves, and recording a run |
| [Making pages testable](making-pages-testable.md) | Building pages and a backend that a test can drive: roles, names, test ids, status lines, published state, and backend state and reset hooks |

## What PlayTest does not do

- It does not ship, download or install a browser; one must already be installed on the machine that runs the tests.
- It does not use Node.js and needs no separate driver program.
- It does not build the application's frontend.
- It drives Chrome, Edge and Firefox and no other browser.
- It does not reach into frames or embedded pages (the main frame only), service workers or web workers.
- It has no element or JavaScript handles (use locators and `EvaluateAsync`), no init scripts or exposed functions, no `SetContentAsync`, no tracing, video recording, HAR files, controlled clock, geolocation, device presets or extra browser command-line arguments.
- It does not compare screenshots with stored baselines; pictures are measured statistically in the running test.
- It takes no selector strings other than CSS.
- It has no HTTP-only API client: a plain `HttpClient` serves for calling a backend directly, as in the backend tests of [12 - Testing your web application](../12-testing-your-web-application.md).

## Samples and source

| What | Where |
| --- | --- |
| ControlGallery, an application with every kind of control and interaction, and its browser tests | [samples/ControlGallery](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery) - described in [17 - Reference applications](../17-reference-applications.md#controlgallery) |
| The fixture and base class a consumer copies | [tests/ControlGallery.PlayTests](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery/tests/ControlGallery.PlayTests) |
| Tests of every control and interaction | [tests/Shared](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery/tests/Shared) |
| Browsers per test, orientation, `PixelStats`, WebGPU and sound | [tests/ControlGallery.PlayTests/PlayTestOnly](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery/tests/ControlGallery.PlayTests/PlayTestOnly) |
| The blueprints: how-to recipes drawn from ControlGallery, one file per topic | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-Index.md) |
| The library's own tests, by area | [tests/CodeBrix.WebPlatform.PlayTest.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/tests/CodeBrix.WebPlatform.PlayTest.Tests) |
| The API reference | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt), also inside the package |

---

**Where to go next**

- [Getting started](getting-started.md) - the first page of this set
- [12 - Testing your web application](../12-testing-your-web-application.md) - the backend, build-program and in-page tests underneath the browser tests
- [Making pages testable](making-pages-testable.md) - what the pages and the backend give the tests
- [The repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest) - source, tests and the ControlGallery sample
