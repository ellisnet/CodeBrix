<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › [PlayTest](README.md) › Getting started</sub>

# Getting started with PlayTest

**By the end of this page you will have a browser-test project beside your CodeBrix.WebPlatform application that hosts the real backend inside the test process once per run, gives every test a fresh browser context and page with the backend's memory cleared, and runs headless or headed, on Chrome, Edge or Firefox, in landscape or portrait.** The tests are C# with xUnit v3 and drive the browser already installed on the machine; nothing is downloaded, and Node.js is never involved. The [hub page](README.md) shows a complete minimal example in one place; this page explains each piece with the code of the ControlGallery sample, whose tests exercise the whole PlayTest API.

## Requirements

- **.NET 10 or later**, and a test project that targets `net10.0` or later.
- **An installed browser**: Google Chrome (the default), Microsoft Edge or Mozilla Firefox, on Windows, Linux or macOS. PlayTest ships no browser and never downloads one.
- **The application's built frontend**, made by the application's own build program. Rust with the `wasm32-unknown-unknown` target is needed to build it, as for any CodeBrix.WebPlatform application; the tests themselves need no Rust.
- **xUnit v3 on the Microsoft Testing Platform runner**, for `[PlayTestFact]`, the command-line switches, the failure artifacts and recording.
- **A desktop session only for headed runs.** Headless runs, the default, need none.

## Build the frontend first

A CodeBrix.WebPlatform backend serves the built frontend from `frontend-built/` in its content root - the backend project's folder - and reads it once, when it starts. PlayTest never builds the frontend. Before testing, the launch checks that the folder holds an application (the frontend build's manifest `codebrix-frontends.toml` and an `index.html`), and otherwise fails with a `PlayTestException` that names the problem and the build program.

The ControlGallery sample builds it with its build program, run from the sample's folder. From the sample's [MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/MAINTAINER-README.txt):

```text
  dotnet run --project build/ControlGallery.BuildFrontend -- check
  dotnet run --project build/ControlGallery.BuildFrontend -- build
      builds the backend in Release (to map it), writes the generated client
      code and the crates into frontend/, builds the frontend in Release into
      backend/ControlGallery.Api/frontend-built/ and writes
      THIRD-PARTY-NOTICES.txt there
  dotnet run --project build/ControlGallery.BuildFrontend -- build --debug
      a Debug frontend (quicker, not shrunk, not compressed)
```

Two things follow from "the backend reads it once at start". Run the tests again after every frontend build: a new launch reads the new build. And no backend rebuild is needed for a new frontend, because the in-process host uses the backend's project folder as its content root. A Debug frontend (`build --debug`) is the quicker choice for a test loop.

A fixture can also build the frontend itself before the backend starts, through `PlayTestOptions.EnsureFrontendBuilt`. This is a pattern from the package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt); `RunProgramAsync` stands for the fixture's own small process runner, because PlayTest does not depend on the frontend builder:

```csharp
    new PlayTestOptions
    {
        // runs before the backend starts (in-process and separate-program modes)
        EnsureFrontendBuilt = () => RunProgramAsync("dotnet", "run --project ../../build/MyApp.BuildFrontend -- build"),
    }
```

A test that fails with the frontend-built message is not a failing test of your application: the frontend was never built, or was built into another folder. Build it, then launch again. After a rebuild, the backend under test must be restarted, which a new test run does.

## The test project

A PlayTest project is an xUnit v3 test program on the Microsoft Testing Platform runner, with a project reference to the backend. The package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt) gives the minimum project:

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

Notice what each part is for.

- **`OutputType` `Exe`.** An xUnit v3 test project is a program. Set it, or reference `Microsoft.NET.Test.Sdk`, which sets it - the ControlGallery project does the latter.
- **`UseMicrosoftTestingPlatformRunner` must be `true`.** Without it the test program runs with xUnit's own command line, and the PlayTest switches (`--browser`, `--headed`, `--screenshotfolder` and the rest) are not registered.
- **The `ProjectReference` to the backend** is what the in-process launch needs, together with the backend's `public partial class Program`, which CodeBrix.WebPlatform backends declare. No MSBuild of your own is needed for the content root: the package's dependency records the backend project's folder.
- **The optional project preferences** set the run's default browser, orientation and theme. They become assembly metadata of the test assembly; the command line and the environment override them. Leave them out to get Chrome, Landscape and Light.
- **Nothing else is added.** The package compiles a small runner adapter into the test project from its `buildTransitive` folder; it binds to the project's own xUnit and test-platform versions, and it builds clean with `<Nullable>enable</Nullable>` and `TreatWarningsAsErrors` if your project uses them.
- **Packages carry no `Version` attribute here**, as in the rest of these pages; NuGet resolves them.

The ControlGallery test project, [ControlGallery.PlayTests.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/ControlGallery.PlayTests.csproj), has the same shape and adds `Microsoft.NET.Test.Sdk` and `xunit.runner.visualstudio`. It writes `Nullable` and `ImplicitUsings` as `disable` and names every `using` line in each file; never `global using`.

> [!WARNING]
> Reference the package from a test project only - never from the backend, the frontend build program or an application library. And the package to search for is `CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever`; there is no package named plain `CodeBrix.WebPlatform.PlayTest`.

### global.json

The solution's `global.json` selects the same runner for `dotnet test`:

```json
{ "test": { "runner": "Microsoft.Testing.Platform" } }
```

The ControlGallery sample has its own [global.json](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/global.json) beside its own solution, and every command for it is run from its folder so that the file applies.

### Usings

```csharp
using CodeBrix.WebPlatform.PlayTest;    // EVERYTHING: the API, the
                                        // attributes, the launch layer,
                                        // PixelStats, the options
```

The retrying assertions are a static class. Either call `Assertions.Expect(...)`, as the samples' base class does, or import it:

```csharp
using static CodeBrix.WebPlatform.PlayTest.Assertions;   // Expect(...)
```

### Other runners and custom entry points

A custom Microsoft Testing Platform entry point must call its generated `AddSelfRegisteredExtensions(builder, args)`, or the switches are missing. Under another runner - VSTest, MSTest or NUnit - the API and `PlayTestApplication` work, and so do the environment variables and the project properties; there are no per-browser `[PlayTestFact]` cases, no switches, no failure artifacts and no recording.

## Start the application once per run

Every browser test needs the backend running on a real address and a browser to open it. Starting both is the expensive part of a run, so it happens once, in an xUnit fixture, and every test shares it. The ControlGallery fixture, from [GalleryFixture.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/GalleryFixture.cs):

```csharp
/// <summary>
/// Starts what every test needs ONCE for the whole run, the CodeBrix.WebPlatform.PlayTest way: one call hosts the
/// gallery's backend inside this process on a free loopback port and gets the browser ready (Chrome by default,
/// headless, landscape 1920x1080, light theme, sound allowed to start without a click - the project's preferences).
/// Because the backend runs in this process, its state is read and cleared through its own services.
/// </summary>
public sealed class GalleryFixture : IAsyncLifetime
{
    /// <summary>The application under test: the hosted backend and the browser.</summary>
    public PlayTestApplication Application { get; private set; }

    /// <summary>The backend's address, without a trailing slash (http://127.0.0.1:port).</summary>
    public string BaseUrl => Application.BaseUrl.TrimEnd('/');

    /// <inheritdoc/>
    public async ValueTask InitializeAsync()
    {
        Application = await PlayTestApplication.LaunchAsync<ControlGallery.Api.Program>(new PlayTestOptions
        {
            ConfigureWebHost = builder => builder.ConfigureLogging(logging => logging.SetMinimumLevel(LogLevel.Warning)),
        });
    }
```

The same file ends the run and shares the fixture with every test class through one collection:

```csharp
    /// <inheritdoc/>
    public async ValueTask DisposeAsync()
    {
        if (Application != null)
        {
            await Application.DisposeAsync();
        }
    }
}

/// <summary>The one collection every test class belongs to: the tests share the fixture and run one at a time.</summary>
[CollectionDefinition(Name)]
public sealed class GalleryCollection : ICollectionFixture<GalleryFixture>
{
    /// <summary>The collection's name.</summary>
    public const string Name = "Control Gallery";
}
```

Each test class joins the collection and takes the fixture through its primary constructor, as in [FormTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/FormTests.cs):

```csharp
[Collection(GalleryCollection.Name)]
public sealed class FormTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private ILocator Log => Id("forms-log");
```

The one call does what a hand-written fixture would do in many steps.

- **`PlayTestApplication.LaunchAsync<Program>()`** runs the backend's own `Program` inside the test process, through ASP.NET Core's test host, on a real loopback port - a free one unless `PlayTestOptions.Port` fixes it. A browser reaches it like any site.
- **The browser is launched on first need**, headless unless the run is headed, with the fixed 1920 x 1080 landscape viewport, the light color scheme and sound allowed to start without a click. One browser of each kind is shared for the application's life and launched again if it was closed.
- **`BaseUrl`** is the application's address and ends in `/`. Every context the application makes uses it as its base address, so `GotoAsync("/forms")` works; the gallery's fixture trims the slash so that tests can write `BaseUrl + "/actions"`.
- **`ConfigureWebHost`** reaches the web host builder - settings and logging; here only warnings and errors from the backend's log. The server and its address are PlayTest's.
- **`DisposeAsync`** closes the application's contexts, then its browsers, then stops the backend; it is safe to call twice. Guard it with a null check, because `InitializeAsync` may have failed.

Tests in one collection share the fixture and run one at a time. Several applications may run in one process, each with its own port and browsers, but one per test process, in a collection or assembly fixture, is the normal shape.

> [!TIP]
> The backend runs in the **Production** environment by default (`PlayTestOptions.DefaultEnvironmentName`), so the tests see the strict Content-Security-Policy, the headers and the error bodies users get. Set `PlayTestOptions.EnvironmentName = "Development"` only if you mean it.

### Replacing a backend service for the run

`PlayTestOptions.ConfigureServices` runs after the application's own registrations, so it can replace a service - a fixed clock or a fake sender - for the whole run. A pattern from the package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt):

```csharp
        new PlayTestOptions
        {
            ConfigureServices = services =>                // RemoveAll: using
            {                                              // Microsoft.Extensions.DependencyInjection.Extensions
                services.RemoveAll<IClock>();
                services.AddSingleton<IClock>(new FixedClock());
            },
        }
```

If the test project's own namespaces clash with the backend's root namespace, reference the backend with `Aliases="MyBackend"` and write `extern alias MyBackend;` in the files that name its types.

### PlayTestOptions

| Member | Default | Meaning |
| --- | --- | --- |
| `Port` | a free port | A fixed loopback port for the backend |
| `EnvironmentName` | `Production` | The backend's environment |
| `EnsureFrontendBuilt` | none | A `Func<Task>` run before the backend starts, to build the frontend |
| `ConfigureServices` | none | Replaces services after the application's registrations |
| `ConfigureWebHost` | none | Reaches the web host builder: settings, logging |
| `WebGpu` | `Available` | `PlayTestWebGpu.Unavailable` starts Chrome and Edge with the GPU off - see [Canvas, audio and evidence](canvas-audio-and-evidence.md) |
| `Browser`, `MissingBrowser`, `Orientation`, `Theme`, `Headless`, `Audible`, `SlowMo`, `ScreenshotFolder` | resolved | The run's preferences - see [The run's preferences](#the-runs-preferences) |
| `ConfigurationAssembly` | the entry assembly | Which assembly the project preferences are read from |

`PlayTestOptions` has a copy constructor, `PlayTestOptions(PlayTestOptions clone)`. A preference assigned in code wins over the command line, the environment and the project, so leave the preference members unset unless the project must always run one way - otherwise `--headed` or `--theme dark` stops having any effect.

### What the application gives a test

| Member | What it is |
| --- | --- |
| `BaseUrl` | The application's address, ending in `/` |
| `NewPageAsync(options)` | A page in a fresh context of the current test case's browser, with the base address, the fixed viewport of the case's orientation and the theme's color scheme; options the caller sets win |
| `NewContextAsync(options)` | A fresh context (its own cookies and storage) with the same settings: another user. Contexts still open are closed at disposal |
| `GetBrowserAsync()`, `GetBrowserAsync(Browser)` | The shared `IBrowser` of a kind |
| `WaitForAsync(probe, predicate, timeout, description)` | Polls a `Func<T>` or `Func<Task<T>>` until the predicate holds; 10 s by default (`PlayTestApplication.DefaultWaitTimeout`) |
| `Services` | In process only: the backend's `IServiceProvider` |
| `HostingMode`, `EnvironmentName` | How the backend was started, and its environment (null when attached) |
| `Browser`, `BrowserKind` | The default browser, and the browser in use now (the case's, else the default) |
| `Headless`, `Audible`, `SlowMo`, `SystemTheme`, `Orientation`, `Preferences` | The resolved run preferences |
| `WebGpu`, `WebGpuOption`, `GetWebGpuAsync(Browser)`, `Audio` | WebGPU and sound - see [Canvas, audio and evidence](canvas-audio-and-evidence.md) |

## Give every test a fresh page

Tests must not see each other's cookies, storage, open pages or held keys. A browser context is cheap and a browser launch is not, so each test gets a new context and page from the shared application. ControlGallery's abstract base class does that before each test, keeps every context the test opens, and closes them all afterwards. From [ApplicationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/ApplicationTests.cs):

```csharp
/// <summary>
/// The base of every test class, and the small helpers the shared tests use, written for
/// CodeBrix.WebPlatform.PlayTest. Every test starts with the backend's memory cleared and a fresh browser context and
/// page (landscape 1920x1080, light colour scheme); everything a test opens is closed after it.
/// </summary>
public abstract partial class ApplicationTests : IAsyncLifetime
{
    private readonly List<IBrowserContext> contexts = new List<IBrowserContext>();

    /// <summary>Creates the test class around the shared fixture.</summary>
    /// <param name="fixture">The backend and browser of the run.</param>
    protected ApplicationTests(GalleryFixture fixture)
    {
        Fixture = fixture;
    }

    /// <summary>The backend and browser of the run.</summary>
    protected GalleryFixture Fixture { get; }

    /// <summary>The test's browser context.</summary>
    protected IBrowserContext Context { get; private set; }

    /// <summary>The test's page.</summary>
    protected IPage Page { get; private set; }

    /// <summary>The backend's address, without a trailing slash.</summary>
    protected string BaseUrl => Fixture.BaseUrl;

    /// <summary>The element of a test id on the test's page.</summary>
    /// <param name="testId">The <c>data-testid</c>.</param>
    /// <returns>The locator.</returns>
    protected ILocator Id(string testId) => Page.GetByTestId(testId);

    /// <summary>The retrying assertions on a locator.</summary>
    /// <param name="locator">The locator.</param>
    /// <returns>The assertions.</returns>
    protected static ILocatorAssertions Expect(ILocator locator) => Assertions.Expect(locator);
```

The rest of the class makes a second context, resets the backend, and opens and closes the test's page:

```csharp
    /// <summary>
    /// Another browser context, for a second user: the gallery's settings unless the options say otherwise. It is
    /// closed after the test.
    /// </summary>
    /// <param name="options">Settings of the test's own, or null.</param>
    /// <returns>The context.</returns>
    protected async Task<IBrowserContext> NewContextAsync(BrowserNewContextOptions options = null)
    {
        var context = await Fixture.NewContextAsync(options);
        contexts.Add(context);
        return context;
    }

    /// <summary>Clears what the backend remembers.</summary>
    /// <returns>The reset.</returns>
    protected Task ResetAsync() => Fixture.ResetAsync();

    /// <summary>What the backend remembers, as JSON (camel-case names).</summary>
    /// <returns>The state.</returns>
    protected Task<JsonElement> BackendStateAsync() => Fixture.BackendStateAsync();

    /// <inheritdoc/>
    public async ValueTask InitializeAsync()
    {
        await ResetAsync();
        // The high-level shape: the application hands out a page in a fresh context of its own settings.
        Page = await Fixture.Application.NewPageAsync();
        Context = Page.Context;
        contexts.Add(Context);
    }

    /// <inheritdoc/>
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

Notice what the base class does not have to do.

- **It names no browser.** `NewPageAsync` and `NewContextAsync` follow the current test case's browser and orientation by themselves (see [Run one test on several browsers](#run-one-test-on-several-browsers)).
- **It releases nothing.** Keys and mouse buttons still held when a context closes are released, so none leak into the next test.
- **It sets no viewport or scheme.** A context made through the application, rather than through `browser.NewContextAsync`, gets the application's settings; options the caller sets win.
- **The helpers are small.** `Id(...)` is `Page.GetByTestId(...)` - the gallery gives every control a `data-testid` (see [Making pages testable](making-pages-testable.md)) - and `Expect` forwards to `Assertions.Expect`.

## Read and reset the backend's state

A test often wants to know what the backend received - a form post, an upload, a chat message - or must start from an empty backend, without test-only HTTP endpoints. Because the in-process launch runs the backend in the test process, `app.Services` is the backend's own service provider. ControlGallery keeps everything its backend remembers in one singleton, `GalleryState`; the fixture resets it before each test and serializes a snapshot for assertions. From [GalleryFixture.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/GalleryFixture.cs):

```csharp
    /// <summary>Clears what the backend remembers, directly through its state service.</summary>
    /// <returns>The reset.</returns>
    public Task ResetAsync()
    {
        Application.Services.GetRequiredService<GalleryState>().Reset();
        return Task.CompletedTask;
    }

    /// <summary>What the backend remembers, read directly from its state service, as JSON (camel-case names).</summary>
    /// <returns>The state.</returns>
    public Task<JsonElement> BackendStateAsync()
    {
        var snapshot = Application.Services.GetRequiredService<GalleryState>().Snapshot();
        return Task.FromResult(JsonSerializer.SerializeToElement(snapshot, JsonSerializerOptions.Web));
    }
```

The backend's state service, registered as a singleton in its `Program`, from [GalleryState.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/backend/ControlGallery.Api/State/GalleryState.cs):

```csharp
/// <summary>
/// Everything the backend remembers, in one singleton service, so that a test that runs the backend inside its own
/// process can read it (and prepare it) through the backend's services, and a test against a running backend can
/// read it with <c>GET /api/test/state</c> and clear it with <c>POST /api/test/reset</c>. Every member is safe to use
/// from several requests at once. Nothing here survives a restart.
/// </summary>
public sealed class GalleryState
```

A test then checks the backend's state after the page has acted. Here the test answers the page's request itself and reads the backend's count to prove the backend was never called. From [NetworkTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/NetworkTests.cs):

```csharp
    [Fact]
    public async Task RouteAsync_fulfils_a_call_with_an_answer_of_the_test()
    {
        await Page.RouteAsync("**/api/network/fast", route => route.FulfillAsync(new()
        {
            Status = 200,
            ContentType = "application/json",
            Body = "{\"message\":\"from the test\",\"count\":42}",
        }));
        await Page.GotoAsync("/network");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();

        await Expect(Id("result-fast")).ToHaveTextAsync("from the test #42");
        (await BackendStateAsync()).GetProperty("fastCount").GetInt32().Should().Be(0);

        await Page.UnrouteAllAsync();
        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();
        await Expect(Id("result-fast")).ToHaveTextAsync("fast #1");
    }
```

The order matters. The test asserts what the page shows first, with a retrying assertion; by the time the page shows the answer, the request is over, and the value check with `Should()` that follows needs no waiting. When a request may still be on its way and the page shows nothing to wait for, poll the backend with `WaitForAsync`. A pattern from the package's AGENT-README.txt:

```csharp
        var saved = await app.WaitForAsync(
            () => app.Services.GetRequiredService<OrderStore>().Count,
            count => count == 1, description: "the order to be stored");
```

It fails with `Timed out after N ms waiting for <description>. Last observed value: <value>` when the predicate never holds. `app.Services` exists only in the in-process mode; with a separate program or an attached site, read state over HTTP with the asynchronous `WaitForAsync` form - [Making pages testable](making-pages-testable.md) shows the state and reset endpoints for that case.

The frontend runs inside the browser, so its model objects cannot be read from C#. In the page, `page.EvaluateAsync<T>(...)` reads what script can see (see [Network, state and environment](network-state-and-environment.md)); a canvas application publishes its key state as attributes or accessible text on an element, which the retrying assertions then read.

## Write a step several test classes share

When several test classes need the same preparation - signing a demonstration user in, say - write it once as a static method that takes the page to act on, drives the user interface as a visitor would, and ends with a retrying assertion that the step finished. From [GallerySteps.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/GallerySteps.cs):

```csharp
namespace ControlGallery.Tests;

/// <summary>Steps several test classes take, written once.</summary>
public static class GallerySteps
{
    /// <summary>The first demonstration user.</summary>
    public const string Alice = "alice";

    /// <summary>The second demonstration user.</summary>
    public const string Bob = "bob";

    /// <summary>Signs a demonstration user in on the "Sign-in and storage" page, as a visitor would.</summary>
    /// <param name="page">The page to sign in on (it is taken to /state).</param>
    /// <param name="userName">alice or bob.</param>
    /// <returns>The sign-in, finished when the page shows the user.</returns>
    public static async Task SignInAsync(IPage page, string userName)
    {
        await page.GotoAsync("/state");
        var form = page.GetByRole(AriaRole.Form, new() { Name = "Sign in" });
        await form.GetByLabel("User name").FillAsync(userName);
        await form.GetByLabel("Password").FillAsync(userName + "-password");
        await form.GetByRole(AriaRole.Button, new() { Name = "Sign in" }).ClickAsync();
        await Assertions.Expect(page.GetByTestId("signed-in-as")).ToHaveTextAsync("Signed in as " + userName);
    }
}
```

Any test uses it, for its own page or a second user's. From [StateTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/StateTests.cs):

```csharp
    [Fact]
    public async Task Signing_in_and_out_changes_who_the_pages_show()
    {
        await GallerySteps.SignInAsync(Page, GallerySteps.Alice);

        await Expect(Id("header-user")).ToHaveTextAsync("Signed in as Alice Example");
        (await BackendStateAsync()).GetProperty("signedInUsers")[0].GetString().Should().Be("alice");

        await Page.ReloadAsync();
        await Expect(Id("signed-in-as")).ToHaveTextAsync("Signed in as alice");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Sign out" }).ClickAsync();
        await Expect(Id("signed-in-as")).ToHaveTextAsync("Not signed in");
        await Expect(Id("header-user")).ToHaveTextAsync("Not signed in");
        await Expect(Page.GetByRole(AriaRole.Form, new() { Name = "Sign in" })).ToBeVisibleAsync();
    }
```

Three habits make the step safe. Taking the page as a parameter lets one step serve two users in one test, as the live-update test in [Network, state and environment](network-state-and-environment.md) does. Scoping the locators to the form (`form.GetByLabel(...)`) avoids strict-mode violations on a page with other fields. And the final assertion is what makes the step finished: a step that only clicked would leave the next action racing the sign-in.

## Other ways to start the application

The in-process mode is the normal one, and the only one the ControlGallery sample uses. Two other modes exist for a backend that cannot run in the test process; both are patterns from the package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt).

**A separate program**, started from its project or from a published folder:

```csharp
    await using var app = await PlayTestApplication.LaunchProcessAsync(
        PlayTestProcessStartInfo.ForProject("../../backend/MyApp.Api/MyApp.Api.csproj"));

    await using var app2 = await PlayTestApplication.LaunchProcessAsync(
        new PlayTestProcessStartInfo("dotnet", "MyApp.Api.dll")
        {
            WorkingDirectory = publishFolder,
            Url = "http://127.0.0.1:5251",
        });
```

- The backend starts on `startInfo.Url`, else on the loopback address at `PlayTestOptions.Port`, else on a free port. The program gets the address as `ASPNETCORE_URLS` and a final `--urls <address>` argument (`PassUrlsArgument`, default true), and `ASPNETCORE_ENVIRONMENT` from `EnvironmentName` (Production) unless `startInfo.Environment` sets it.
- `ForProject(path, configuration, noBuild)` runs `dotnet run --project <path> --no-launch-profile`; arguments for the backend itself go at the end of `startInfo.Arguments`.
- The launch waits until the address answers (any HTTP status) for `StartTimeout` - two minutes by default (`PlayTestProcessStartInfo.DefaultStartTimeout`). A program that exits first or never answers fails with its exit code and last output lines, and the launch refuses at once when something already listens at the address.
- At disposal the program and every process it started are stopped: asked to stop first on Linux and macOS, ended after a grace period. Only processes it started are touched.
- The frontend check looks at `startInfo.ContentRoot`, else its `WorkingDirectory`; `CheckFrontendBuilt = false` skips it. `app.Services` is not available: read state over HTTP.

**A site already running:**

```csharp
    await using var app = await PlayTestApplication.AttachAsync("http://127.0.0.1:5251/");
```

It starts and stops nothing and only checks that the address answers. The port, the environment, the frontend check and the service options do not apply.

### Without the launch layer

For a site that `PlayTestApplication` does not start, or for full control over the browser, the low-level entry point launches browsers directly. From the package's AGENT-README.txt:

```csharp
    using var playTest = await PlayTest.CreateAsync();
    await using var chrome = await playTest.Chromium.LaunchAsync();                                // Google Chrome
    await using var edge = await playTest.Chromium.LaunchAsync(new() { Channel = "msedge" });      // Microsoft Edge
    await using var firefox = await playTest.Firefox.LaunchAsync();                                // Mozilla Firefox
    var page = await chrome.NewPageAsync(new() { BaseURL = "http://127.0.0.1:5251" });
```

The channels are `"chrome"` (the default) and `"msedge"`. `BrowserTypeLaunchOptions` takes `Channel`, `ExecutablePath`, `Headless`, `SlowMo` and `Timeout` (180 s by default); unset values come from the run's preferences. This path sets no WebGPU switches and has no application settings, so pass `BaseURL`, `ViewportSize` and `ColorScheme` yourself if the fixed defaults do not suit. `Dispose()` closes every browser it launched.

## Running the suite

Tests run headless by default. Switches on `dotnet test` or on the test program itself choose the browser, the orientation, the theme, headed mode, sound and recording. The ControlGallery commands, from its [MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/MAINTAINER-README.txt):

```text
  dotnet test --project tests/ControlGallery.PlayTests --browser edge
  dotnet test --project tests/ControlGallery.PlayTests --browser firefox
      the shared suite on Edge or Firefox instead (the switch changes the
      default browser; the PlayTest-only tests keep their own browsers). On
      Firefox, the shared tests that need what Firefox's protocol cannot do
      FAIL with "<what> is not supported on Firefox; this test cannot pass on
      Firefox." (THE PLAYTESTS PROJECT lists them).
```

Watching a run needs a desktop session. `--headed` shows the real browser windows, and SlowMo pauses before every PlayTest operation - 250 ms when headed and 0 when headless, unless `CODEBRIX_PLAYTEST_SLOWMO` says otherwise. The same MAINTAINER-README watches one class, slowed down further:

```text
  CODEBRIX_PLAYTEST_SLOWMO=400 dotnet test --project tests/ControlGallery.PlayTests --headed --filter-class ControlGallery.Tests.FormTests
```

The test program can also be run directly, which shows every PlayTest switch with `--help` and the passed tests with `--output detailed`:

```text
  dotnet tests/ControlGallery.PlayTests/bin/Debug/net10.0/ControlGallery.PlayTests.dll --output detailed
```

- **Run one browser's cases only** with a trait filter: `dotnet test --project MyApp.PlayTests --filter-trait "PlayTestBrowser=Firefox"`, or `--filter-not-trait "PlayTestBrowser=Chrome"` on the test program.
- **When running a whole solution**, pass PlayTest switches only if every test project in it is a PlayTest project; other test projects may reject an unknown switch.
- **Keep unattended runs headless.**

### Exit codes

| Outcome | Exit code |
| --- | --- |
| All selected tests passed, or some skipped | 0 |
| Failures | Non-zero (2 from the test program) |
| Every selected test skipped - for example a missing browser with `--missing-browser skip` | 0, and `dotnet test` prints "Zero tests ran" |
| A filter that selects no test at all | 8 |

A CI step that must notice an all-skipped run should check the summary, or pass `--minimum-expected-tests 1`, rather than trust the exit code alone. "Zero tests ran" from `dotnet test` can also hide an option error: run the test program directly to see the diagnostic.

### The run's preferences

Each preference is resolved once, highest priority first: code (`PlayTestOptions`), then the command-line switch, then the environment variable, then the MSBuild property in the test project, then the default. Values are case-insensitive, an unset or empty environment variable falls through, and only the selected value is parsed.

| Preference | Switch | Environment variable | Project property | Default |
| --- | --- | --- | --- | --- |
| Default browser | `--browser=chrome\|edge\|firefox` | `CODEBRIX_PLAYTEST_BROWSER` | `<CodeBrixPlayTestBrowser>` | Chrome |
| Missing browser, forced for every case | `--missing-browser=skip\|fail` | `CODEBRIX_PLAYTEST_MISSING_BROWSER` | `<CodeBrixPlayTestMissingBrowser>` | Per test (`WhenMissing`) |
| Orientation | `--orientation=landscape\|portrait` | `CODEBRIX_PLAYTEST_ORIENTATION` | `<CodeBrixPlayTestPreferredOrientation>` | Landscape |
| Theme (the pages' color scheme) | `--theme=light\|dark` | `CODEBRIX_PLAYTEST_THEME` | `<CodeBrixPlayTestPreferredTheme>` | Light |
| Headed | `--headed` (or `--nonheadless`), `--headless` | `CODEBRIX_PLAYTEST_HEADED` (`1`, `0`, `true`, `false`) | - | Headless |
| Sound | `--audible`, `--muted` | `CODEBRIX_PLAYTEST_AUDIBLE` | `<CodeBrixPlayTestAudible>` | Silent (the browser is muted) |
| SlowMo, in milliseconds | - | `CODEBRIX_PLAYTEST_SLOWMO` | - | 250 headed, 0 headless |
| Screenshot recording | `--screenshotfolder=<path>` | - | - | Off |

- `--theme=dark` and `--theme dark` both work, and every switch appears in `--help`.
- A bad switch is rejected before any test runs ("--browser must be chrome, edge or firefox; received 'safari'."); a bad environment value fails every PlayTest case, naming it ("CODEBRIX_PLAYTEST_THEME must be Light or Dark; received 'blue'."); a bad project property is a build error. `--headed` with `--headless`, or `--audible` with `--muted`, is rejected.
- The runner decides the browser cases at discovery, before any fixture runs, so for the default browser of tests without `[PlayTestBrowser]` only the switch, environment and project levels apply.
- `PlayTestRun.Preferences` is the run's resolved set, and every value carries its source (`PlayTestPreferenceSource`: `Code`, `CommandLine`, `EnvironmentVariable`, `ProjectProperty`, `Default`).
- The orientation, theme, headed, audible and slow-motion variable names and the project property names are the desktop [PlayTest](../../platform/playtest/running-and-switches.md)'s own names, on purpose.

Browser discovery can be overridden per browser with `CODEBRIX_PLAYTEST_CHROME_PATH`, `CODEBRIX_PLAYTEST_EDGE_PATH` and `CODEBRIX_PLAYTEST_FIREFOX_PATH`. An override that points at a file that does not exist means "not installed" - the way to simulate a missing browser.

## Run one test on several browsers

The same user journey often must work on Chrome, Edge and Firefox, with one result row per browser. Use `[PlayTestFact]` / `[PlayTestTheory]` in place of `[Fact]` / `[Theory]`, and name the browsers with `[PlayTestBrowser(...)]`. Each browser is its own test case: the display name ends in " [Firefox]" and the case carries the trait `PlayTestBrowser=Firefox`. A theory runs rows times browsers. From [BrowserTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/PlayTestOnly/BrowserTests.cs):

```csharp
/// <summary>
/// PLAYTEST ONLY (not in tests/Shared): one test, several browsers. [PlayTestFact] and [PlayTestTheory] run a test once
/// per browser that [PlayTestBrowser] names, each as its own result row ("... [Firefox]", trait PlayTestBrowser=Firefox).
/// The fixture's NewPageAsync opens the page in the CURRENT case's browser, so the test body names no browser.
/// A test that needs what one browser cannot do leaves that browser out of its list; what Firefox cannot do fails at
/// the call with a message saying so, never silently.
/// </summary>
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

The test body names no browser: the base class's `NewPageAsync` opens the page in the current case's browser.

- **`Browser`** is `Chrome`, `Edge` or `Firefox`. `[PlayTestFact]` and `[PlayTestTheory]` accept everything `[Fact]` and `[Theory]` accept - `Skip`, `Explicit`, `Timeout`, `DisplayName` and the rest.
- **A browser that is not installed fails the case by default**, before any test code runs (no constructor, no `InitializeAsync`), with "This test requires Firefox, which was not found on this host." Say `[PlayTestBrowser(Browser.Firefox, WhenMissing = MissingBrowser.Skip)]` for an optional browser, or pass `--missing-browser skip` for the run.
- **Levels.** `[PlayTestBrowser]` may sit on the method, the class (base classes count) or the assembly. The nearest level that has any wins, for the browser list and for `WhenMissing`; the attributes at that level merge, each browser keeping its own `WhenMissing`. Naming a browser twice at one level, or an attribute naming no browser, fails the case with a message naming where.
- **No attribute at any level**: the test runs once, on the run's default browser.
- **A plain `[Fact]` or `[Theory]` with `[PlayTestBrowser]` on its method fails** with a message telling you to use `[PlayTestFact]`. Class- and assembly-level `[PlayTestBrowser]` are ignored by plain tests, so ordinary unit tests can sit beside PlayTests.
- **Which browser is this case for?** `PlayTestRun.CurrentBrowser` and `PlayTestRun.CurrentOrientation` are set for every `[PlayTestFact]` / `[PlayTestTheory]` case before its class is constructed, so the constructor, `InitializeAsync` and the body all see them; they are null elsewhere. `app.BrowserKind` is the browser in use now. `PlayTestBrowsers.IsInstalled(Browser.Firefox)` answers whether a browser is installed.
- The browser cases of one method share their test class and collection, so they run one after another.

A mixed requirement - one browser required, another optional - is two attributes. From the AGENT-README:

```csharp
    [PlayTestFact]
    [PlayTestBrowser(Browser.Chrome)]                                    // Chrome required
    [PlayTestBrowser(Browser.Firefox, WhenMissing = MissingBrowser.Skip)] // Firefox optional
    public async Task Dashboard_loads() { /* ... */ }
```

### Leave out a browser that cannot do what a test needs

When a test needs something one browser's protocol cannot do, name only the browsers that can. On a browser that cannot, the call fails at once with `PlayTestNotSupportedException` and a fixed message - never a silent skip - so a test can even assert that. From [BrowserTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/PlayTestOnly/BrowserTests.cs):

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

### What Firefox cannot do

Chrome and Edge behave the same. On Firefox, every call below fails at the call with `PlayTestNotSupportedException` (a `PlayTestException`) and exactly the message `<What> is not supported on Firefox; this test cannot pass on Firefox.`, where `<What>` is the text in the first column. Everything else works on Firefox.

| `<What>` | The calls that meet it |
| --- | --- |
| `Finding elements by role including hidden ones` | `GetByRole(..., new() { IncludeHidden = true })` |
| `Reading an element's accessible name, description or role` | `GetByRole` with `Description`; `ToHaveAccessibleDescriptionAsync`; `ToHaveAccessibleNameAsync` with a regular expression or `IgnoreCase` (an exact name works) |
| `Reading an element's JavaScript properties other than value, checked and indeterminate` | `ToHaveJSPropertyAsync` for any other property |
| `Touch input` | `TapAsync`, `page.Touchscreen.TapAsync` |
| `Emulating a touch screen` | `BrowserNewContextOptions.HasTouch = true` (fails at `NewContextAsync`) |
| `HTML5 drag and drop` | `DragToAsync` / `DragAndDropAsync` with a draggable source; pointer-event drags work |
| `Cancelling a download` | `IDownload.CancelAsync` of a download still running |
| `Emulating the "no-preference" colour scheme` | `ColorScheme.NoPreference` |
| `Reading WebSocket frames` | `IWebSocket.FrameSent` / `FrameReceived` handlers |
| `Observing when a WebSocket closes` | `IWebSocket.Close` / `SocketError` handlers, `IsClosed` |
| `Reading the body of an error page the browser does not display` | `BodyAsync` / `TextAsync` / `JsonAsync` of such a navigation's error response; its status and headers work |
| `Taking a screenshot without the page's default background` | `ScreenshotAsync` with `OmitBackground = true` |
| `Stopping animations for a screenshot` | `ScreenshotAsync` with `Animations = ScreenshotAnimations.Disabled` |
| `Using WebGPU` | `app.WebGpu.RequireAdapter()` (`IsAvailable` is false) |
| `Observing audio contexts` | `app.Audio.ContextsAsync` / `WaitForRunningAsync` |

The first column holds the library's exact message texts. A few differences on Firefox are not failures: role names other than exact ones are matched in two steps (use `Exact = true` when an element is not found - see [Locators, actions and assertions](locators-actions-and-assertions.md#find-elements-by-role-and-accessible-name)), captures never show the text caret, every Firefox page is a window of its own so a focus ring can be missing from a screenshot while tests run in parallel, and a popup's very first request can occasionally slip past a context route. To run a test on Chrome and Edge only, write `[PlayTestBrowser(Browser.Chrome, Browser.Edge)]`.

## Run a test in portrait

Every page has a fixed viewport at device scale 1: 1920 x 1080 CSS pixels in landscape, the default, and 1080 x 1920 in portrait. `screen.width`, `screen.height` and the screen orientation follow it. `[PlayTestOrientation(ScreenOrientation.Portrait)]` gives a test a portrait page; naming `Landscape` explicitly keeps a test landscape even in a run started with `--orientation portrait`. From [OrientationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/PlayTestOnly/OrientationTests.cs):

```csharp
[Collection(GalleryCollection.Name)]
public sealed class OrientationTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    [PlayTestFact]
    [PlayTestOrientation(ScreenOrientation.Portrait)]
    [PlayTestBrowser(Browser.Chrome, Browser.Edge, Browser.Firefox)]
    public async Task A_portrait_test_gets_a_1080x1920_page_with_the_navigation_above_it()
    {
        await Page.GotoAsync("/environment");

        await Expect(Id("viewport-size")).ToHaveTextAsync("Viewport: 1080x1920");
        await Expect(Id("orientation")).ToHaveTextAsync("Orientation: portrait");
        var navigation = await Id("main-nav").BoundingBoxAsync();
        var content = await Id("page-content").BoundingBoxAsync();
        (navigation.Y + navigation.Height).Should().BeLessThanOrEqualTo(content.Y);
    }

    // Named explicitly, so the test stays landscape even in a run started with --orientation portrait.
    [PlayTestFact]
    [PlayTestOrientation(ScreenOrientation.Landscape)]
    public async Task A_landscape_test_has_the_navigation_beside_the_page()
    {
        await Page.GotoAsync("/environment");

        await Expect(Id("viewport-size")).ToHaveTextAsync("Viewport: 1920x1080");
        await Expect(Id("orientation")).ToHaveTextAsync("Orientation: landscape");
        var navigation = await Id("main-nav").BoundingBoxAsync();
        var content = await Id("page-content").BoundingBoxAsync();
        (navigation.X + navigation.Width).Should().BeLessThanOrEqualTo(content.X);
    }
}
```

The layout is checked by comparing element boxes, not pixels. The gallery's layout switches with Tailwind's `landscape:` and `portrait:` variants alone, which follow the viewport's shape.

- `[PlayTestOrientation]` may sit on the method, the class (and bases) or the assembly; the nearest wins. A theory row may carry its own orientation as a trait: `[InlineData("wide", Traits = new[] { PlayTestOrientationAttribute.CaseTraitName, "Landscape" })]`. The order is the row trait, the method, the class, the assembly, else the run's Orientation preference.
- Inside a test, `page.SetViewportSizeAsync(1080, 1920)` turns or resizes one page, and a context's own `ViewportSize` and `ColorScheme` options override the fixed values - see [Network, state and environment](network-state-and-environment.md).
- The color scheme a page sees never follows the desktop's own theme: every browser is launched with the simulated theme fixed, light unless the run asks for dark, so a test gives the same answer on a light-themed and a dark-themed machine.

## When a test fails

A failed action or navigation throws `System.TimeoutException` when its time limit runs out ("Timeout 30000ms exceeded."), with what was waited for and a call log of the operation's steps and of what the page did meanwhile. A failed assertion throws `PlayTestAssertionException`, a `PlayTestException`, with the author's message, what was expected, the locator, what was last seen, the time limit and the call log. [Locators, actions and assertions](locators-actions-and-assertions.md#time-limits) covers the limits.

In an xUnit v3 project, PlayTest also writes evidence by itself when a test body fails: a screenshot of each open page of the test and a `failure.txt` with the test, the browser, the errors, each page's address and the recent actions, navigation, console and network, in a folder under `TestResults/PlayTest/` in the test project's output folder. The test's output names the folder. [Canvas, audio and evidence](canvas-audio-and-evidence.md) shows the layout, and screenshot recording of a whole run with `--screenshotfolder`.

## Keep browser tests stable

The habits the ControlGallery tests practice, which keep a suite fast and free of flaky failures:

- **Start the application once per run**; give each test a fresh context and page; reset the backend's state before each test.
- **Never wait with fixed delays** (`WaitForTimeoutAsync`) to "let the page settle". Actions wait for their element, assertions retry, and the `RunAndWaitFor...` forms start waiting before the action.
- **Find elements as a user does** - role and name, label, text - and narrow them (scope to a form, a list, a region; `Exact = true`; `Filter`) so that strict mode never trips.
- **Assert user-interface state with the retrying `Expect`**; assert values with `Should()` after the page has shown the state.
- **Raise the time limit only on the one slow wait.**
- **Bound every hand-made wait** (a `TaskCompletionSource`) with a timeout and the test's cancellation token.
- **Check pictures statistically** with `PixelStats` and tolerances, check sizes rather than pixels for text, and never compare with pictures from another machine.
- **Name the browsers a test can pass on**; Firefox's gaps fail loudly by design.
- **Do not run clipboard tests in parallel on one browser** - a browser has one clipboard for all its contexts.
- **Prefer a plain screenshot to a `Stable` one** unless the picture may still change; a plain capture is quicker.

## Pitfalls

- **Referencing the package from an application or backend project.** It is for test projects only.
- **Forgetting `UseMicrosoftTestingPlatformRunner`.** The switches are then unknown to the test program.
- **Putting `[PlayTestBrowser]` on a plain `[Fact]` or `[Theory]`.** The test fails with a message; use `[PlayTestFact]` / `[PlayTestTheory]`.
- **Expecting a missing browser to skip.** The default is to fail; say `WhenMissing = MissingBrowser.Skip`, or pass `--missing-browser skip`.
- **Testing a frontend that was not built.** The launch fails with the frontend-built message. Build it, or use `EnsureFrontendBuilt`, and relaunch after a rebuild.
- **Expecting the Development environment.** The backend runs in Production unless `EnvironmentName` says otherwise.
- **Assigning preferences in code "to be safe".** A value set on `PlayTestOptions` beats every switch and variable.
- **Treating "Zero tests ran" with exit code 0 as success in CI.**

## Checklist

- [ ] The test project is an xUnit v3 `Exe` with `UseMicrosoftTestingPlatformRunner` set to `true`, references the backend project, and references `CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever` - and no application project references the package
- [ ] `global.json` selects the Microsoft Testing Platform runner
- [ ] The frontend is built before the run, and the tests run again after every frontend build
- [ ] One fixture starts the application once with `PlayTestApplication.LaunchAsync<Program>()`, shares it through a collection, and disposes it with a null check
- [ ] Every test resets the backend's state and gets a fresh page from `NewPageAsync`; every context it opens is closed after it
- [ ] Backend state is read through `app.Services` after the page has shown the outcome, or with `WaitForAsync`
- [ ] Tests that must pass on several browsers use `[PlayTestFact]` / `[PlayTestTheory]` with `[PlayTestBrowser]`, and leave out a browser that cannot do what they need
- [ ] The fixture leaves the preference members of `PlayTestOptions` unset, so that switches and variables work
- [ ] Unattended runs are headless, and CI checks for an all-skipped run

---

**Where to go next**

- [Locators, actions and assertions](locators-actions-and-assertions.md) - what a test does once it has its page
- [Making pages testable](making-pages-testable.md) - the roles, names, test ids and state service the tests rely on
- [BLUEPRINTS-PlayTest-SetupAndFixtures.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-SetupAndFixtures.md) - the setup recipes with the files they came from
- [PlayTest](README.md) - the hub page and the complete minimal example
