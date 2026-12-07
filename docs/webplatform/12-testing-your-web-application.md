<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Testing your web application</sub>

# Testing your web application

**By the end of this chapter you will have backend test projects that run with one `dotnet test` command, unit tests that hand controllers, hubs and services mocks from CodeBrix.TestMocks and assert with SilverAssertions, integration tests that host the real backend and test every kind of endpoint, the security rules and the hubs, a throw-away PostgreSQL and Redis server started through CodeBrix.Docker, tests of the build program and of the frontend's Rust code, in-page self-tests a headless browser can read, and a pointer to the browser tests of CodeBrix.WebPlatform.PlayTest.** Every recipe below comes from the test projects of the sample applications in the eight CodeBrix.WebPlatform repositories, or is a pattern from their blueprints, and says which.

A CodeBrix.WebPlatform application is C#/.NET on the backend and Rust compiled to WebAssembly on the frontend, and its tests follow the same split. The backend, the build program and the backend's libraries are tested with xUnit v3, SilverAssertions and CodeBrix.TestMocks in ordinary .NET test projects. The frontend's logic is tested natively with `cargo test`, with no browser and no WebAssembly build. What only a real browser can show is checked in the page itself, by self-tests switched on from the address, and by PlayTest, which drives an installed browser from C#. Nothing in any of it uses Node.js.

## The layers and the test that fits each

The samples answer "what kind of test?" the same way every time: a test runs the real thing wherever the real thing is the behavior under test, and a mock only where the real thing cannot show what the test is about.

```mermaid
flowchart TB
  Rules[Pure rules and helpers] --> Unit[xUnit unit tests]
  Ctl[Controllers, hubs, services] --> Mocks[Unit tests with TestMocks]
  Data[Repositories and SQL] --> Pg[Real PostgreSQL in Docker]
  Api[Routes, auth, hubs, contract] --> Host[Real backend in a test host]
  Build[Build program and contract map] --> Unit
  Rust[Frontend Rust logic] --> Cargo[cargo test, native]
  Page[What only a browser shows] --> Self[In-page self-tests and PlayTest]
```

| What is tested | Kind of test | Why |
| --- | --- | --- |
| Pure rules (dates, colors, formulas) | Plain xUnit facts and theories | Nothing to set up |
| SQL, schema, user isolation in queries | Real PostgreSQL in a Docker container | The database is the behavior |
| Routes, sign-in, cookies, status codes, contract shape, hubs over WebSocket | The real pipeline over real PostgreSQL (and Redis) | The framework is the behavior |
| A controller's or hub's own decisions, the order of side effects, failure handling, the clock and randomness | Unit tests with CodeBrix.TestMocks | Only the class's own logic is under test, and failures must happen on cue |
| Redis commands, expiry, publish/subscribe delivery | Real Redis in a Docker container | The server is the behavior |
| What a cache does when Redis fails | A mocked `IDatabase` | A real server cannot be made to fail on cue |
| The build program and the declared contract | xUnit tests that map the real backend | A contract gap should fail `dotnet test`, before any frontend build |
| The frontend's arithmetic, parsing, hub handling | Native `cargo test` | Fast, no browser |
| Timing, sound, GPU drawing, real user input | In-page self-tests, PlayTest | Only a real browser can show it |

The table is the one in [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md) ("Decide what to mock and what to run for real"), widened to the whole application. A test may mix the two kinds: a relay test later in this chapter runs on a real Redis server and puts mocks where SignalR would be.

> [!TIP]
> Do not mock what you own and is cheap to build: an in-memory class, a model, a pure function. A mock of a library interface (`IDatabase`, `IHubContext`) checks only that your code made the call you expected, so keep one real-server test for each such call. CodeBrix.TestMocks does not fake HTTP, databases, the clock or the file system; mock your own abstractions over them.

The WorkSite sample in the CodeBrix.WebPlatform repository is the reference for backend tests: every REST action, sign-in, cookies, refresh rotation, the request marker, rate limits, security headers, static files, start-up configuration, every hub, the repositories, migrations, seeding, user isolation, the pure rules, the build program and the contract map are tested there. Most of the recipes below come from it.

## The test projects

### One test project per library, and one for the API

Each test project sits under `backend/tests/` and references the one project it tests. The projects use xUnit v3, which makes a test project an executable (hence `OutputType Exe`), and SilverAssertions for fluent assertions. The database and API tests add CodeBrix.Docker for a throw-away PostgreSQL container, and the API tests add ASP.NET Core's `Microsoft.AspNetCore.Mvc.Testing` for `WebApplicationFactory`. This is the API test project, adapted from [WorkSite.Api.Tests.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/WorkSite.Api.Tests.csproj) with the package IDs resolved and the versions left out (the project file pins each one).

```xml
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
  <Nullable>disable</Nullable>
  <ImplicitUsings>disable</ImplicitUsings>
  <OutputType>Exe</OutputType>
  <IsPackable>false</IsPackable>
  <RootNamespace>WorkSite.Api.Tests</RootNamespace>
</PropertyGroup>

<ItemGroup>
  <ProjectReference Include="..\..\WorkSite.Api\WorkSite.Api.csproj" />
</ItemGroup>

<ItemGroup>
  <PackageReference Include="CodeBrix.Docker.MitLicenseForever" />
  <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" />
  <PackageReference Include="Microsoft.NET.Test.Sdk" />
  <PackageReference Include="SilverAssertions.ApacheLicenseForever" />
  <PackageReference Include="xunit.runner.visualstudio">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
  </PackageReference>
  <PackageReference Include="xunit.v3" />
</ItemGroup>
```

Notice what is not there: a pure-rules project (`WorkSite.Core.Tests`) needs nothing but the Core project, and the data-access project needs CodeBrix.Docker but not the ASP.NET Core test host. Each library opens its internals to its own test project with one file, here [InternalsVisibleTo.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/InternalsVisibleTo.cs) of the data library:

```csharp
using System.Runtime.CompilerServices;

[assembly: InternalsVisibleTo("WorkSite.DataAccess.Tests")]
```

The packages are [CodeBrix.Docker.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.Docker.MitLicenseForever), [SilverAssertions.ApacheLicenseForever](https://www.nuget.org/packages/SilverAssertions.ApacheLicenseForever) and, for the unit-test project below, [CodeBrix.TestMocks.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.TestMocks.ApacheLicenseForever). Nothing is installed on the machine for the database tests but Docker itself: CodeBrix.Docker talks to the daemon over its socket or pipe, needs a reachable Linux daemon (Docker Desktop in Linux-container mode on Windows and macOS), and finds it through `DOCKER_HOST` or the platform default.

### The runner, chosen once in global.json

The samples carry no `global.json`, runsettings or `xunit.runner.json` of their own: the repository root's `global.json` applies to everything below it, and its `test` section picks Microsoft.Testing.Platform as the runner. This is the section, from the [CodeBrix.WebPlatform repository's global.json](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/global.json):

```json
    "test": {
        "runner": "Microsoft.Testing.Platform"
    }
```

With that runner the solution is named with `--solution`. WorkSite's [MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/MAINTAINER-README.txt) gives the two commands:

```text
The backend alone builds and tests with plain dotnet:

    dotnet build WorkSite.slnx
    dotnet test --solution WorkSite.slnx

The backend tests start a throw-away PostgreSQL container through
CodeBrix.Docker and fail (they do not skip) when Docker is not available.
```

Notice the last sentence: it is a rule of the samples, and a section below explains it. The same `global.json` also pins the SDK band in its `sdk` section, so an application copied out of the repository needs a `global.json` with both sections. No sample has a runner configuration file: parallelism, timeouts and culture are xUnit v3's defaults.

> [!WARNING]
> Do not pass `--nologo` to `dotnet test` in Microsoft Testing Platform mode; the CodeBrix.TestMocks AGENT-README warns against it in its INSTALLATION section. Without the `test` section in `global.json`, `dotnet test` on the .NET 10 SDK refuses to run xUnit v3 tests at all.

### A Tests folder in the solution

The sample's `.slnx` has a `/Tests/` folder listing every test project, including the build program's tests, which live beside the build program (`build/WorkSite.BuildFrontend.Tests`) rather than under `backend/tests`. From [WorkSite.slnx](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/WorkSite.slnx):

```xml
<Solution>
  <Folder Name="/Tests/">
    <Project Path="backend/tests/WorkSite.Api.Tests/WorkSite.Api.Tests.csproj" />
    <Project Path="backend/tests/WorkSite.Core.Tests/WorkSite.Core.Tests.csproj" />
    <Project Path="backend/tests/WorkSite.DataAccess.Tests/WorkSite.DataAccess.Tests.csproj" />
    <Project Path="build/WorkSite.BuildFrontend.Tests/WorkSite.BuildFrontend.Tests.csproj" />
  </Folder>
  <Project Path="backend/libs/WorkSite.Core/WorkSite.Core.csproj" />
  <Project Path="backend/libs/WorkSite.DataAccess/WorkSite.DataAccess.csproj" />
  <Project Path="backend/WorkSite.Api/WorkSite.Api.csproj" />
  <Folder Name="/Build/">
    <Project Path="build/WorkSite.BuildFrontend/WorkSite.BuildFrontend.csproj" />
```

Notice that `dotnet test --solution` now finds every test project, and an editor shows them apart from the projects that ship. The build program's test project references the backend project too (to map its contract), so building the Tests folder builds the backend.

### A unit-test project beside the Docker-backed tests

Unit tests whose every dependency is a mock need no Docker, no database and no web host. A project of their own runs in moments on any machine, and its name says what kind of test lives there. This is a pattern from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md), written against a WorkSite-shaped backend (no project of this name ships in the repository):

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>disable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <OutputType>Exe</OutputType>
    <IsPackable>false</IsPackable>
    <RootNamespace>WorkSite.Api.UnitTests</RootNamespace>
  </PropertyGroup>

  <!--
    Unit tests of the API's own classes, every dependency a mock: no Docker, no database, no Redis,
    no web host. What needs the real thing is in WorkSite.Api.Tests.
  -->
  <ItemGroup>
    <ProjectReference Include="..\..\WorkSite.Api\WorkSite.Api.csproj" />
  </ItemGroup>

  <!-- The package references: the TestMocks library, SilverAssertions, xunit.v3,
       xunit.runner.visualstudio and Microsoft.NET.Test.Sdk (see Watch for). -->

</Project>
```

The project goes into the same `/Tests/` folder as `WorkSite.Api.Tests`, so `dotnet test --solution` runs both. Its folders mirror the API project (`Caching/`, `Controllers/`, `Hubs/`, plus `TestDoubles/` for the helpers every test uses). A class name can appear in both projects (`TimerHubTests` as a unit test in one and a SignalR-over-WebSocket test in the other); the namespaces keep them apart.

> [!IMPORTANT]
> CodeBrix.TestMocks brings `xunit.v3.extensibility.core` as a dependency of its own. If the project's `xunit.v3` reference is older than the release that dependency asks for, restore reports NU1608, a warning, and a zero-warnings build fails. Raise `xunit.v3` to a stable release that matches.

### Names that read as sentences

One test class per file, named `<ClassUnderTest>Tests`, in a folder that mirrors what it tests (`WorkSite.Api.Tests` has `Endpoints/`, `Auth/`, `Security/`, `Hosting/`, `Hubs/`, `Scenarios/` and `Infrastructure/`). A method is named `MemberName_snake_case_description` when it tests one member, or a plain `snake_case_description` when it states a rule. Bodies are marked with `//Arrange`, `//Act` and `//Assert` (no space after the slashes), leaving out the parts a test does not have; a one-line rule is an expression-bodied fact. This is [ClientColorsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Core.Tests/Models/ClientColorsTests.cs), whole:

```csharp
using SilverAssertions;
using WorkSite.Core.Models;
using Xunit;

namespace WorkSite.Core.Tests.Models;

public class ClientColorsTests
{
    [Fact]
    public void All_lists_the_ten_contract_colours()
        => ClientColors.All.Should().Equal("slate", "red", "orange", "amber", "green", "teal", "sky", "indigo", "violet", "pink");

    [Theory]
    [InlineData("teal", true)]
    [InlineData("Teal", false)]
    [InlineData("blue", false)]
    [InlineData("", false)]
    [InlineData(null, false)]
    public void IsValid_accepts_only_listed_lower_case_colours(string color, bool expected)
        => ClientColors.IsValid(color).Should().Be(expected);
}
```

Notice that `using SilverAssertions;` is the only assertion using a file needs. Endpoint tests start with the HTTP verb (`post_creates_...`, `get_by_id_answers_200_or_404`), hub tests with the hub method (`Estimate_...`), repository tests with the method (`CreateAsync_...`), so the runner's output groups by what is being exercised. Scenario classes that walk a whole story end in `Scenario` (`UserIsolationScenario`), not `Tests`. Some samples write explicit types and others use `var`; both build without warnings, so follow the project you are in.

### Which sample to copy

Each sample with .NET tests, the repository it lives in, and what its tests cover. The table is from "Compare what each sample tests" in [BLUEPRINTS-Testing-ProjectsAndAssertions.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ProjectsAndAssertions.md).

| Sample (repository) | Test projects | Host | Database | What is tested |
| --- | --- | --- | --- | --- |
| WorkSite (CodeBrix.WebPlatform) | Api.Tests, DataAccess.Tests, Core.Tests, BuildFrontend.Tests | WebApplicationFactory, in memory | PostgreSQL container per run, database per class | Every REST action, auth and cookies, refresh rotation, request marker, rate limits, security headers, static files, start-up configuration, every hub, repositories, migrations, seeding, user isolation, pure rules, the build program and the contract map |
| SoundAndPicture (CodeBrix.WebPlatform) | Assets.Tests | None | None | Sound library names, content types, ETags, sound-file header facts |
| BrixInvaders (CodeBrix.WebPlatform.GameEngine) | Api.Tests, Assets.Tests | Kestrel on a free port | None | File source against the game crate's manifest, hostile names, cancellation, concurrency; over HTTP: whole file, range, 416, Brotli with a weak ETag, 304, 404 |
| GoddessTempleDiscovery (CodeBrix.WebPlatform.GameEngine) | Api.Tests, Journal.Tests, Assets.Tests | None | None | A shelf with a clock function, a record validator with hostile input, PDF content and fonts, file source |
| GameEngineDemo (CodeBrix.WebPlatform.GameEngine) | Assets.Tests | None | None | Every name the frontend's Rust asks for is served, content types, strong ETags, licenses beside packs |
| GraphicsDemo (CodeBrix.WebPlatform.WebGpu) | Assets.Tests | None | None | Model files and their external files, models built in code, Lottie, pictures, SVG documents, fonts, captions |
| AudioDemo (CodeBrix.WebPlatform.Audio) | Assets.Tests | None | None | Effect and track names, content types, magic bytes, ETags, missing-folder message |
| PlotterDemo (CodeBrix.WebPlatform.Plotter) | Station.Tests, Assets.Tests | None | None | Deterministic weather readings, ranges, a formula within tolerance; fonts by name, read once, licenses |
| ControlGallery (CodeBrix.WebPlatform.PlayTest) | PlayTests | The backend in the test process | None | Browser tests of every kind of control and interaction |

Only WorkSite needs Docker for its tests; every other sample's .NET tests run anywhere the .NET SDK is installed. ApplicationSplitter is checked by building it and in a browser, and CardsAndDiceDemo by an in-page walkthrough (`?selftest`).

## SilverAssertions idioms by family

Every assertion in the samples is SilverAssertions' `Should()`, chosen so that a failure says what was expected and what came instead. [SilverAssertions](../libraries/SilverAssertions.md) has the whole vocabulary; this section is the part the web samples use, family by family.

| Need | Assertion |
| --- | --- |
| A value | `x.Should().Be(expected)` |
| The very object, not a copy | `Should().BeSameAs(expected)` |
| Narrow a type and keep going | `result.Should().BeOfType<ObjectResult>().Which...` |
| Some properties of an object | `Should().BeEquivalentTo(new { A = 1, B = 2 })` |
| A whole graph, order of lists included | `BeEquivalentTo(expected, o => o.WithStrictOrdering())` |
| A list in this exact order | `Should().Equal("invalidate", "notify")` |
| Exactly one item, then about it | `Should().ContainSingle().Which...` |
| One dictionary entry's value | `Should().ContainKey("projectId").WhoseValue...` |
| A duration near a value | `ttl.Value.Should().BeCloseTo(TimeSpan.FromMinutes(5), TimeSpan.FromSeconds(10))` |
| A floating-point result | `Should().BeApproximately(9.26, 0.01)` |
| An async failure | `await act.Should().ThrowAsync<T>().WithMessage("*part*")` |
| An async success | `await act.Should().NotThrowAsync()` |
| Something that finishes later | `await tcs.Should().CompleteWithinAsync(timeout)` |

### Values, identity and null

`Be` for values (strings, numbers, enums, dates, Guids), `BeTrue()` and `BeFalse()` for flags, `BeNull()` and `NotBeNull()`, and `BeSameAs` when the test is about the same instance. Records are compared member by member with `Be`, not as whole objects. From [TimeEntryRepositoryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Repositories/TimeEntryRepositoryTests.cs):

```csharp
    [Fact]
    public async Task CreateAsync_stores_the_entry_with_project_and_client_names()
    {
        //Arrange
        var user = await TestData.UserAsync(_database.DataSource);
        var client = await TestData.ClientAsync(_database.DataSource, user.Id, "Riverbend");
        var project = await TestData.ProjectAsync(_database.DataSource, user.Id, client.Id, "Reminders");

        //Act
        var entry = await TestData.EntryAsync(_database.DataSource, user.Id, project.Id, new DateOnly(2026, 11, 16), 3.75m,
            billable: false, description: "Templates");

        //Assert
        entry.ProjectId.Should().Be(project.Id);
        entry.ProjectName.Should().Be("Reminders");
        entry.ClientId.Should().Be(client.Id);
        entry.ClientName.Should().Be("Riverbend");
        entry.WorkDate.Should().Be(new DateOnly(2026, 11, 16));
        entry.Hours.Should().Be(3.75m);
        entry.IsBillable.Should().BeFalse();
        entry.Description.Should().Be("Templates");
        entry.UpdatedAt.Should().Be(entry.CreatedAt);
    }
```

Notice the decimal: `Be` on a decimal compares the value exactly, which is why money and hours are decimals compared with `Be` and never approximately. `BeSameAs` is the assertion for a cache, from [FontLibraryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/tests/PlotterDemo.Assets.Tests/FontLibraryTests.cs) in the Plotter repository:

```csharp
    [Fact]
    public void GetFont_reads_a_font_once_and_hands_out_the_same_file_again()
    {
        //Arrange
        FontFile first = Library.GetFont("roboto-regular.ttf");

        //Act
        FontFile second = Library.GetFont("ROBOTO-REGULAR.TTF");

        //Assert
        second.Should().BeSameAs(first);
        first.ETag.Should().StartWith("\"").And.EndWith("\"");
        first.ETag.Length.Should().Be(66);
    }
```

Notice `.And`: it keeps asserting on the same subject. `ReferenceEquals(first, again).Should().BeTrue()` says the same thing as `BeSameAs`, but only `BeSameAs` names both objects when it fails.

### Collections: in order, or as a set

Pick the assertion by what the contract promises:

- `Equal(...)` when order is part of it (sorted lists, newest first, error fields a helper sorts);
- `BeEquivalentTo(...)` when only the set matters (the property names of a JSON body, the files on disk);
- `OnlyContain(predicate)` for a rule every item keeps, chained with `.And.HaveCount(n)` when the count matters too;
- `ContainSingle().Which` to assert one item and then look inside it;
- `BeInAscendingOrder(...)` (with a key selector or a comparer) and `OnlyHaveUniqueItems()` for ordering and duplicate rules;
- `ContainInOrder(...)` for a subsequence, such as command-line arguments.

From the same [TimeEntryRepositoryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Repositories/TimeEntryRepositoryTests.cs), the assertions of a paging test:

```csharp
        //Assert
        firstPage.TotalCount.Should().Be(10);
        firstPage.TotalHours.Should().Be(15m);
        firstPage.Page.Should().Be(1);
        firstPage.PageSize.Should().Be(4);
        firstPage.Items.Select(e => e.WorkDate.Day).Should().Equal(10, 9, 8, 7);
        lastPage.Items.Select(e => e.WorkDate.Day).Should().Equal(2, 1);
        lastPage.TotalHours.Should().Be(15m);
        ranged.Items.Select(e => e.WorkDate.Day).Should().Equal(7, 6, 5, 4, 3);
        ranged.TotalHours.Should().Be(7.5m);
        clientOnly.Items.Should().OnlyContain(e => e.ClientId == clientA.Id).And.HaveCount(5);
        projectOnly.Items.Should().OnlyContain(e => e.ProjectId == projectB.Id).And.HaveCount(5);
        nonBillable.Items.Select(e => e.WorkDate.Day).Should().Equal(10, 9, 8, 7);
    }
```

Notice `.And.HaveCount(5)` after `OnlyContain`: `OnlyContain` passes on an empty collection, so the samples chain the count, or assert it first, wherever an empty answer would be a bug. A command line is checked as a subsequence, from [ContainerStepTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/Steps/ContainerStepTests.cs):

```csharp
    [Fact]
    public void ComposeArguments_always_name_our_compose_file_and_settings_file()
    {
        //Arrange
        var paths = new BuilderPaths(new WorkSiteLayout(Path.Combine(Path.GetTempPath(), "repo", "samples", "WorkSite")));
        var step = new ContainerStep(new ToolRunner(null), paths);

        //Act
        var arguments = step.ComposeArguments("up", "--detach");

        //Assert
        arguments.Should().ContainInOrder("compose", "--file", paths.ComposeFile, "--env-file", paths.EnvFile, "up", "--detach");
    }
```

`BeEquivalentTo` ignores order, so use it only where order does not matter. When the file sources list names, the tests state ordinal order (`BeInAscendingOrder(StringComparer.Ordinal)`), because the sources list names in ordinal order on every platform.

### Strings by fragment, prefix, pattern or length

A header, a cookie, a generated secret, an id or a message often has a format rather than one exact value. `Contain` and `NotContain` check a fragment, `StartWith` and `EndWith` a prefix or suffix (a UTC timestamp ends with "Z"), `MatchRegex` a whole format, `HaveLength` a generated secret, `NotBeNullOrWhiteSpace` that something is there, and `BeEmpty()` an empty body. From [JournalShelfTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/tests/GoddessTempleDiscovery.Api.Tests/JournalShelfTests.cs) in the GameEngine repository:

```csharp
    [Fact]
    public void Build_keeps_the_pdf_under_a_new_id_with_the_journals_file_name()
    {
        //Arrange
        var shelf = Shelf();

        //Act
        var (id, pdf) = shelf.Build(Record(), TestContext.Current.CancellationToken);

        //Assert
        id.Should().MatchRegex("^[0-9a-f]{32}$");
        shelf.Find(id).Should().BeSameAs(pdf);
        pdf.FileName.Should().Be("Goddess Temple Discovery - Field Journal 2026-11-28.pdf");
        System.Text.Encoding.ASCII.GetString(pdf.Bytes, 0, 5).Should().Be("%PDF-");
    }
```

Notice that `MatchRegex` gives a failure message that shows the string, which `Regex.IsMatch(...).Should().BeTrue()` does not. Generated secrets are checked with `HaveLength`, never by value (see [the build program's helpers](#the-programs-own-helpers-and-the-applications-rules)).

> [!NOTE]
> `WithMessage` on an exception assertion takes a wildcard pattern (`*` and `?`), not a regular expression. Without wildcards it is an exact match.

### Numbers and times within a tolerance

`BeApproximately(expected, precision)` is for `float`, `double` and `decimal`; `BeInRange(low, high)`, `BeGreaterThan` and `BeLessThan` are for plausibility; `BeCloseTo(expected, TimeSpan)` is for `DateTime`, `TimeSpan` and `DateTimeOffset` values that depend on "now"; `BeAfter`, `BeOnOrAfter` and `BeOnOrBefore` order things in time. From [WeatherStationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/tests/PlotterDemo.Station.Tests/WeatherStationTests.cs) in the Plotter repository:

```csharp
    [Fact]
    public void DewPoint_follows_the_Magnus_formula()
    {
        //Arrange
        const double saturated = 100;

        //Act
        double atSaturation = WeatherStation.DewPoint(20, saturated);
        double atHalf = WeatherStation.DewPoint(20, 50);

        //Assert
        atSaturation.Should().BeApproximately(20, 1e-9);
        atHalf.Should().BeApproximately(9.26, 0.01);
    }
```

> [!WARNING]
> `BeCloseTo` on numbers is for integral types only and takes an unsigned delta; for `float`, `double` and `decimal` use `BeApproximately` (SilverAssertions AGENT-README, COMMON PITFALLS). A time the test computed itself and the database stored is compared with a tolerance (`BeCloseTo(newExpiry, TimeSpan.FromSeconds(1))`); two values that both came back from the database are compared exactly.

### Exceptions and async code

A repository, a migrator or a hub call that must fail with a typed exception is written as a `Func<Task>` and asserted with `await act.Should().ThrowAsync<T>()`. The awaited result's `.Which` is the exception, so its fields can be checked in one line. From [TimeEntryRepositoryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Repositories/TimeEntryRepositoryTests.cs):

```csharp
    [Fact]
    public async Task CreateAsync_rejects_another_users_project()
    {
        //Arrange
        var owner = await TestData.UserAsync(_database.DataSource);
        var intruder = await TestData.UserAsync(_database.DataSource);
        var client = await TestData.ClientAsync(_database.DataSource, owner.Id);
        var project = await TestData.ProjectAsync(_database.DataSource, owner.Id, client.Id);

        //Act
        Func<Task> act = () => TestData.EntryAsync(_database.DataSource, intruder.Id, project.Id, new DateOnly(2026, 11, 2), 1m);

        //Assert
        (await act.Should().ThrowAsync<ReferenceNotFoundException>()).Which.Field.Should().Be("projectId");
    }
```

To test cancellation, cancel the source before the call, so the call must throw at once rather than race a timer. From [BrixInvadersFileSourceTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/tests/BrixInvaders.Assets.Tests/BrixInvadersFileSourceTests.cs):

```csharp
    [Fact]
    public async Task OpenReadAsync_throws_when_canceled()
    {
        //Arrange
        using var canceled = new CancellationTokenSource();
        await canceled.CancelAsync();

        //Act
        var act = async () => await Source.OpenReadAsync("Music/out-of-the-flood.ogg", canceled.Token);

        //Assert
        await act.Should().ThrowAsync<OperationCanceledException>();
    }
```

> [!WARNING]
> An async assertion that is not awaited passes silently (SilverAssertions AGENT-README, COMMON PITFALLS). Every `ThrowAsync`, `NotThrowAsync` and `CompleteWithinAsync` in the samples is awaited, `WithMessage` included. `Throw<T>` exists only for `Action` and `Func<T>`; a `Func<Task>` offers `ThrowAsync<T>`.

### A JSON body pinned member by member

An endpoint test checks the wire contract, not the C# model: a renamed property, an extra field or a null where the frontend expects a value must fail the test even when the model still round-trips. The samples read the body into a `JsonElement`, assert the set of member names with `BeEquivalentTo`, then read each value with `GetString()`, `GetDecimal()`, `GetBoolean()`, `GetInt32()`, and `ValueKind` for an explicit null. From [ProjectsEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/ProjectsEndpointsTests.cs):

```csharp
    [Fact]
    public async Task post_creates_a_project_and_answers_201_with_the_contract_shape()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var clientId = await TestUsers.CreateClientAsync(client, "Cedar");

        //Act
        var response = await client.PostAsync("/api/projects", new
        {
            clientId,
            name = "Portal",
            description = "Client portal",
            hourlyRate = 140.5m,
            isBillable = true,
        });

        //Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        var body = await ApiClient.JsonAsync(response);
        body.EnumerateObject().Select(p => p.Name).Should().BeEquivalentTo(
            "id", "clientId", "clientName", "name", "description", "hourlyRate", "isBillable", "isArchived", "createdAt", "totalHours");
        body.GetProperty("clientId").GetString().Should().Be(clientId);
        body.GetProperty("clientName").GetString().Should().Be("Cedar");
        body.GetProperty("hourlyRate").GetDecimal().Should().Be(140.5m);
        body.GetProperty("isBillable").GetBoolean().Should().BeTrue();
    }
```

A companion test in the same file, `post_accepts_a_null_rate_and_defaults_billable_to_true`, checks an explicit null with `GetProperty("hourlyRate").ValueKind`. Notice `GetDecimal()`: a money or hours figure is compared without floating-point rounding. The helper that reads the body clones the root element before the document is disposed, because a `JsonElement` from a disposed `JsonDocument` cannot be read. From [ApiClient.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/ApiClient.cs):

```csharp
    /// <summary>Reads a response body as JSON.</summary>
    /// <param name="response">The response.</param>
    /// <returns>The root element.</returns>
    public static async Task<JsonElement> JsonAsync(HttpResponseMessage response)
    {
        var text = await response.Content.ReadAsStringAsync(TestContext.Current.CancellationToken);
        using var document = JsonDocument.Parse(text);
        return document.RootElement.Clone();
    }
```

Timestamps are asserted as text (`EndWith("Z")`), which is what the browser receives, and dates without a time as `yyyy-MM-dd` strings. `TryGetProperty("passwordHash", out _).Should().BeFalse()` is the form for "this member must never appear". The samples use no object-graph `BeEquivalentTo` against a C# object for a response body.

### Failure messages that name the item

Every SilverAssertions assertion ends with `(string because = "", params object[] becauseArgs)`. Inside a loop the samples pass the item's name as the "because"; elsewhere they pass the reason as a phrase. From [BrixInvadersFileSourceTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/tests/BrixInvaders.Assets.Tests/BrixInvadersFileSourceTests.cs):

```csharp
    [Fact]
    public void ListFiles_gives_every_file_the_length_and_last_change_of_its_copy_and_the_tag_of_its_bytes()
    {
        foreach (var file in Source.ListFiles())
        {
            //Arrange
            var path = Path.Combine(Source.Folder, file.Name);

            //Act
            var bytes = File.ReadAllBytes(path);

            //Assert
            file.Length.Should().Be(bytes.LongLength, file.Name);
            file.ETag.Should().Be(FileSourceFile.ETagFromContent(bytes), file.Name);
            file.LastModified.Should().Be(new DateTimeOffset(File.GetLastWriteTimeUtc(path), TimeSpan.Zero), file.Name);
        }
    }
```

Notice that when this fails you read which file failed without a debugger. The "because" text is appended to the failure message, and the word "because" is added in front when the text does not start with it, so write it as the end of a sentence (`"the session-refresh path is generated"`). The samples use no `ITestOutputHelper` and no traits for diagnostics: they go into exception messages and "because" phrases, where the runner shows them on failure.

### Your own assertion helpers

A helper that asserts, such as WorkSite's check of the platform's error body, is marked with SilverAssertions' `[CustomAssertion]`. The attribute tells SilverAssertions to skip the method when it works out the subject's name for a failure message; without it, a failure names the helper's own variables instead of the response under test. The helper itself is in [Testing each kind of endpoint](#testing-each-kind-of-endpoint) below. A helper that only reads, such as `ErrorFields()`, needs no mark.

## xUnit idioms the samples use

### Facts, and theories whose cases are inline data

`[Fact]` is for one case and `[Theory]` with one `[InlineData]` per case is for many. A trailing comment on an `[InlineData]` line says why the case is there. Attribute arguments must be constants, so a decimal case is written as a double and cast inside the test, and dates are written as strings and parsed. From [ReportPeriodsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Core.Tests/Models/ReportPeriodsTests.cs):

```csharp
    [Theory]
    [InlineData("2026-11-16", "2026-11-16")] //Monday
    [InlineData("2026-11-18", "2026-11-16")] //Wednesday
    [InlineData("2026-11-22", "2026-11-16")] //Sunday belongs to the week that started on Monday
    [InlineData("2026-03-01", "2026-02-23")] //across a month boundary
    [InlineData("2027-01-01", "2026-12-28")] //across a year boundary
    public void StartOfWeek_is_the_monday_on_or_before_the_date(string date, string monday)
        => ReportPeriods.StartOfWeek(DateOnly.Parse(date)).Should().Be(DateOnly.Parse(monday));
```

And a theory over the edges of a validation rule, with the decimal written as a double, from [TimeEntriesEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/TimeEntriesEndpointsTests.cs):

```csharp
    [Theory]
    [InlineData(0, "hours")]
    [InlineData(-1, "hours")]
    [InlineData(24.01, "hours")]
    [InlineData(1.125, "hours")]
    public async Task post_rejects_hours_outside_the_contract(double hours, string field)
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var projectId = await TestUsers.CreateProjectAsync(client, await TestUsers.CreateClientAsync(client));

        //Act
        var response = await client.PostAsync("/api/time-entries",
            new { projectId, workDate = "2026-11-16", hours = (decimal)hours });

        //Assert
        var problem = await response.ShouldBeProblemAsync(HttpStatusCode.BadRequest, "validation_failed");
        problem.ErrorFields().Should().Equal(field);
    }
```

Notice that each case runs as its own test in the report, so one failing case does not hide the rest; a theory over routes (`[InlineData("GET", "/api/clients")]`) is how the security tests below cover every route. `[InlineData(null, false)]` passes a null case (the parameter must be a reference or nullable type), and non-ASCII cases are written straight into the attribute, since the files are UTF-8. The WorkSite tests keep every case a constant; where the cases come from data the application owns (every scene of a catalog, say), the blueprints use `[MemberData]` over a static property.

> [!NOTE]
> A lone surrogate character does not survive the trip through the test runner. Build such strings in the test body, never as `[InlineData]`, as GoddessTempleDiscovery's validator tests do.

### A class fixture for one database or one host per test class

When setting up costs real time (a migrated database, a started host) and the tests of one class can share it, the fixture class implements xUnit v3's `IAsyncLifetime` (`ValueTask InitializeAsync()` and `ValueTask DisposeAsync()`). The test class declares `IClassFixture<TFixture>` and takes the fixture in its constructor; xUnit builds one fixture per class before the first test and disposes it after the last. From [DatabaseFixture.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Infrastructure/DatabaseFixture.cs) and [SessionRepositoryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Repositories/SessionRepositoryTests.cs):

```csharp
/// <summary>Class fixture: a fresh, fully migrated database for one test class.</summary>
public sealed class DatabaseFixture : IAsyncLifetime
{
    /// <summary>The connection string of this class's database.</summary>
    public string ConnectionString { get; private set; }

    /// <summary>A data source for this class's database.</summary>
    public PgSqlDataSource DataSource { get; private set; }

    /// <inheritdoc />
    public async ValueTask InitializeAsync()
    {
        ConnectionString = await PostgresServer.ForDatabaseAsync(PostgresServer.NewDatabaseName("dal"));
        await new DatabaseMigrator(ConnectionString).MigrateAsync(TestContext.Current.CancellationToken);
        DataSource = PgSqlDataSource.Create(ConnectionString);
    }

    /// <inheritdoc />
    public async ValueTask DisposeAsync()
    {
        if (DataSource != null)
        {
            await DataSource.DisposeAsync();
        }
    }
}
```

```csharp
public class SessionRepositoryTests : IClassFixture<DatabaseFixture>
{
    private readonly SessionRepository _sessions;
    private readonly DatabaseFixture _database;

    public SessionRepositoryTests(DatabaseFixture database)
    {
        _database = database;
        _sessions = new SessionRepository(database.DataSource);
    }
```

Notice that the test class builds the object under test from the fixture in its own constructor: xUnit makes a new test-class instance for every test, so per-test state (an instance field) is fresh each time while per-class state lives in the fixture. Test classes run in parallel with each other by default, and a class fixture is shared only inside its class, which is why WorkSite gives every class its own database and keeps the tests of one class apart with unique users.

A `WebApplicationFactory` is already disposable; WorkSite's factory adds `IAsyncLifetime` for its own set-up and overrides `DisposeAsync` to stop the host first and then delete its temporary content root.

### An assembly fixture for a resource the whole run shares

The backend samples use no collection fixtures. A resource shared by the whole run (the PostgreSQL container) is a lazily started static, cleaned up by an xUnit v3 assembly fixture: one instance for the whole run, disposed once at its end. The fixture and its registration are in [The throw-away PostgreSQL server](#the-throw-away-postgresql-server) below. PlayTest's browser tests are the exception: they share one started application through a collection fixture, so the tests of the collection run one at a time.

### A static Lazy for an expensive result the tests only read

Many tests read different facts off the same expensive, immutable result (a whole PDF built from a recorded game) and need no set-up or tear-down. A `private static readonly Lazy<...>` per input does it: the first test that touches `.Value` builds it and the rest reuse it. From [JournalPdfBuilderTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/tests/GoddessTempleDiscovery.Journal.Tests/JournalPdfBuilderTests.cs):

```csharp
/// <summary>The Field Journal PDF, built from real records.</summary>
public class JournalPdfBuilderTests
{
    private static readonly Lazy<(FieldJournalRecord Record, JournalPdf Pdf)> Full = new(() => Build(Records.FullGame()));

    private static readonly Lazy<(FieldJournalRecord Record, JournalPdf Pdf)> Short = new(() => Build(Records.ThreeSeasons()));

    private static (FieldJournalRecord, JournalPdf) Build(FieldJournalRecord record) => (record, new JournalPdfBuilder().Build(record));

    private static string Words(string text) => string.Join(" ", text.Split((char[])null, StringSplitOptions.RemoveEmptyEntries));

    [Fact]
    public void a_short_game_builds_a_pdf()
    {
        //Arrange
        var bytes = Short.Value.Pdf.Bytes;

        //Assert
        Encoding.ASCII.GetString(bytes, 0, 5).Should().Be("%PDF-");
        Encoding.ASCII.GetString(bytes, bytes.Length - 32, 32).TrimEnd('\r', '\n', ' ').Should().EndWith("%%EOF");
    }
```

The same reasoning gives every asset-library test class one static instance of the library under test (`private static readonly FontLibrary Library = new FontLibrary();`). Only share what the tests do not change: a test that needs a library in a different state (a second instance over the same folder, a missing folder) builds its own.

### The test's cancellation token, passed to every call that waits

In xUnit v3, `TestContext.Current.CancellationToken` is passed to every awaited API that takes a token, inside helpers too, so the tests themselves stay short. When a run is canceled or a test times out, the awaited HTTP call, file read or socket read then stops at once instead of holding the run, and the build stays free of the analyzer warning (xUnit1051) that flags a token-taking call given no token. Where a helper needs its own deadline, it links a source to the test's token, sets `CancelAfter`, and turns its own timeout into a `TimeoutException` while letting the test's cancellation through. From [HubTestConnection.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/HubTestConnection.cs):

```csharp
    /// <summary>Waits for the next message the hub sends with a given name.</summary>
    /// <param name="target">The message name, such as <c>Tick</c>.</param>
    /// <param name="timeout">How long to wait.</param>
    /// <returns>The message's arguments.</returns>
    /// <exception cref="TimeoutException">No such message arrived in time.</exception>
    public async Task<JsonElement[]> NextAsync(string target, TimeSpan timeout)
    {
        using var limit = CancellationTokenSource.CreateLinkedTokenSource(TestContext.Current.CancellationToken);
        limit.CancelAfter(timeout);
        try
        {
            return await Channel(target).Reader.ReadAsync(limit.Token);
        }
        catch (OperationCanceledException) when (!TestContext.Current.CancellationToken.IsCancellationRequested)
        {
            throw new TimeoutException($"No '{target}' message arrived within {timeout.TotalSeconds:0.#} s.");
        }
    }
```

A test that must observe the cancellation of the code under test makes its own canceled source, as `OpenReadAsync_throws_when_canceled` above does, rather than using the test's token.

### Fail, never skip, when an outside dependency is missing

The samples use no skipping at all: no `Skip`, `SkipUnless`, `Assert.Skip`, `[Trait]` filters or `Explicit`. A skipped test reads as green in a summary, and a missing service should be loud. When Docker cannot be reached, the lazy start throws an exception whose message says what is missing and how to fix it, and every database test fails with that sentence. From [PostgresServer.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/PostgresServer.cs):

```csharp
    private static Exception DockerNotAvailable(string detail, Exception inner)
        => new InvalidOperationException(
            $"Docker not available: {detail}. These tests run against a PostgreSQL container ({Image}) started " +
            "through CodeBrix.Docker; start the Docker daemon (and make sure this user may use it), then run them again.",
            inner);
```

The one environment-variable switch in the samples only adds an output for a developer to look at, and the test passes either way. From [JournalPdfBuilderTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/tests/GoddessTempleDiscovery.Journal.Tests/JournalPdfBuilderTests.cs):

```csharp
    [Fact]
    public void writes_the_journal_when_asked()
    {
        //Only with GODDESSTEMPLE_DUMP_JOURNAL=<file>: a look at the pages by eye
        var path = Environment.GetEnvironmentVariable("GODDESSTEMPLE_DUMP_JOURNAL");
        if (!string.IsNullOrWhiteSpace(path))
        {
            File.WriteAllBytes(path, Full.Value.Pdf.Bytes);
        }
    }
```

## Mocking with CodeBrix.TestMocks

[CodeBrix.TestMocks](../libraries/CodeBrix.TestMocks.md) is the family's mocking and test-data library: `Mock<T>` with setups, returns, callbacks and verification, argument matchers, strict and loose behavior, call sequences, and `[AutoMockData]` for xUnit v3 theories that build the class under test and its mocks. This section goes through it one technique at a time, the way a backend test needs each one. The WorkSite sample's own tests run everything against the real database and the real pipeline, so most of the mock-based code here is a pattern from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md) and [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md), written against a WorkSite-shaped backend: its repositories, its change notifier and hubs, and a report cache in front of a repository with Redis behind it. No application in the repository contains these tests. The repositories, the notifier and the hubs they exercise are WorkSite's; the report cache is the one [BLUEPRINTS-RedisCaching.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RedisCaching.md) builds, described in [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md).

The usings a mock-based test file needs, from the same pattern:

```csharp
using CodeBrix.TestMocks.AutoFixture.AutoMock.Data;
using CodeBrix.TestMocks.AutoFixture.Xunit3;
using CodeBrix.TestMocks.Mocking;
```

`CodeBrix.TestMocks.Mocking` alone is enough for hand-built mocks; the other two are for `[AutoMockData]`. The package ID is `CodeBrix.TestMocks.ApacheLicenseForever`; the assembly and namespace root is `CodeBrix.TestMocks`.

### When to mock, and when to run the real thing

The samples' rule, from the table at the top of this chapter: mocks earn their place where the real thing cannot show what the test is about. A controller's own decisions, the order of two side effects, what code does when a dependency fails, and anything that depends on the clock or on random values are mock territory. SQL, HTTP routing, authentication, cookies, the contract's shape and the hubs' wire behavior are exactly what a mock would get wrong, so WorkSite tests them for real.

Inside one mock-based test the same rule applies to each collaborator. This field list is from a pattern hub test in [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
//The hub's collaborators. RunningTimers is real: it is a small in-memory class of the
//application's own, and the real one is simpler than a mock of it would be.
private readonly RunningTimers _timers = new();
private readonly Mock<IProjectRepository> _projects = new();
private readonly Mock<ITimeEntryRepository> _entries = new();
private readonly Mock<IChangeNotifier> _changes = new();
private readonly Mock<TimeProvider> _clock = new();
private readonly Mock<ITimerClient> _userConnections = new();
```

Notice the mix: the repositories, the notifier, the clock and the hub's typed client are mocks, and the timer list is the real class. xUnit creates a new instance of the test class for every test, so mocks kept in fields start clean each time.

### Setting up a mock and what it returns

`new Mock<T>()` makes a mock of an interface, an abstract class or a class with virtual members; `.Object` is the instance to hand to the code under test, never the `Mock<T>` itself. `Setup(expression).Returns(value)` answers a synchronous call, `ReturnsAsync(value)` an async one. From a pattern in [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md), a cached repository whose database must see the request's own cancellation token:

```csharp
[Fact]
public async Task GetSummaryAsync_passes_the_request_token_to_the_database()
{
    //Arrange
    using var request = new CancellationTokenSource();
    var cache = new Mock<IReportCache>();
    var database = new Mock<IReportRepository>();
    database.Setup(d => d.GetSummaryAsync(It.IsAny<Guid>(), It.IsAny<ReportQuery>(), It.IsAny<CancellationToken>()))
        .ReturnsAsync(new ReportSummary());
    var sut = new CachedReportRepository(database.Object, cache.Object);

    //Act
    await sut.GetSummaryAsync(UserId, October(), request.Token);

    //Assert
    database.Verify(d => d.GetSummaryAsync(UserId, It.Is<ReportQuery>(q => q.GroupBy == ReportGroupBy.Project), request.Token),
        Times.Once());
}
```

Notice that the setup is broad (`It.IsAny` everywhere) and the verification is narrow: the setup only has to answer, the verification states what the test is about. The cache here is a loose mock with no setup at all; a loose mock's unconfigured async method returns a completed task with a default result, so it answers "nothing cached" without a line of set-up.

A return can be computed from the call's arguments with `Returns<T1, T2>(...)`. This pattern from [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md) makes a mocked `Random` always return the largest value a range allows:

```csharp
random.Setup(r => r.Next(It.IsAny<int>(), It.IsAny<int>())).Returns<int, int>((_, maxExclusive) => maxExclusive - 1);
```

A fixed `Returns(3)` there would break the ranges the code relies on. A setup can also reach through a chain: `hub.Setup(h => h.Clients.User(It.IsAny<string>()).Changed(It.IsAny<DataChange>()))` is a recursive setup, and the mocks behind `hub.Clients` and `User(...)` are created on the way. `Mock.Get(hub.Object.Clients)` fetches one of them afterwards if a test needs to verify on it.

### Matching arguments precisely

Plain values match by equality, `It.Is<T>(predicate)` matches on the parts that matter, and `It.IsAny<T>()` is for the arguments the test does not care about. `It.IsAny` everywhere lets a wrong call through and fails later, somewhere less clear. This theory, a pattern from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md), proves a controller reads the grouping it was given as text:

```csharp
[Theory]
[InlineData("project", ReportGroupBy.Project)]
[InlineData(" WEEK ", ReportGroupBy.Week)]
[InlineData("month", ReportGroupBy.Month)]
public async Task Summary_reads_the_grouping_as_text(string groupBy, ReportGroupBy expected)
{
    //Arrange
    var reports = new Mock<IReportRepository>();
    reports.Setup(r => r.GetSummaryAsync(It.IsAny<Guid>(), It.IsAny<ReportQuery>(), It.IsAny<CancellationToken>()))
        .ReturnsAsync(new ReportSummary());
    var sut = Create(reports.Object, TimeProvider.System);

    //Act
    await sut.Summary(new DateOnly(2026, 10, 1), new DateOnly(2026, 10, 31), groupBy, null, null,
        TestContext.Current.CancellationToken);

    //Assert
    reports.Verify(r => r.GetSummaryAsync(UserId, It.Is<ReportQuery>(q => q.GroupBy == expected), It.IsAny<CancellationToken>()),
        Times.Once());
}
```

Notice `It.Is<ReportQuery>`: a request object is a new instance per call, so equality by reference would fail, and its properties are matched instead.

> [!IMPORTANT]
> In a setup or verify expression every argument must be written out, optional ones included. The repository methods end in `CancellationToken cancellationToken = default`, and an expression tree cannot leave an optional argument out (C# error CS0854), so every setup and verify names it, usually as `It.IsAny<CancellationToken>()`. The same holds for a library method such as `GetDatabase(int db = -1, object asyncState = null)`.

### Capturing what a dependency was given

When the assertion is about the object the code under test built and passed on (the query a controller made from its query string, the input a hub gave the repository), capture it. There are two ways: a typed `Callback<...>` that stores the argument in a local, or `Capture.In(list)` written in place of the argument. Then assert on the captured object with a partial, anonymous expectation in `BeEquivalentTo`, which compares only the members the expectation names. Both are patterns from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
ReportQuery asked = null;
var summary = new ReportSummary();
reports.Setup(r => r.GetSummaryAsync(UserId, It.IsAny<ReportQuery>(), It.IsAny<CancellationToken>()))
    .Callback<Guid, ReportQuery, CancellationToken>((_, query, _) => asked = query)
    .ReturnsAsync(summary);
```

```csharp
asked.Should().BeEquivalentTo(new
{
    From = new DateOnly(2026, 2, 1),
    To = new DateOnly(2026, 2, 28),
    GroupBy = ReportGroupBy.Client,
});
```

```csharp
var stored = new List<ReportSummary>();
cache.Setup(c => c.SetSummaryAsync(UserId, query, Capture.In(stored))).Returns(Task.CompletedTask);
```

```csharp
stored.Should().ContainSingle().Which.Should().BeSameAs(computed);
```

Notice three rules. The callback's type arguments must match the method's parameters in order, optional ones included (`Guid, ReportQuery, CancellationToken`). `Callback` comes before `ReturnsAsync` in the chain for a method that returns a value. And with an anonymous expectation you leave out what you do not care about rather than calling `Excluding(...)` on it.

### Different answers on successive calls

`SetupSequence(...)` lists one answer per call; `ReturnsAsync` and `ThrowsAsync` work in a sequence as they do in a setup. A pattern from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md), a delete that succeeds and then finds nothing:

```csharp
[Fact]
public async Task Delete_answers_404_the_second_time()
{
    //Arrange
    var id = Guid.NewGuid();
    _entries.SetupSequence(e => e.DeleteAsync(UserId, id, It.IsAny<CancellationToken>()))
        .ReturnsAsync(true)
        .ReturnsAsync(false);
    var sut = CreateController();

    //Act
    var first = await sut.Delete(id, TestContext.Current.CancellationToken);
    var second = await sut.Delete(id, TestContext.Current.CancellationToken);

    //Assert
    first.Should().BeOfType<NoContentResult>();
    second.Should().BeOfType<ObjectResult>().Which.StatusCode.Should().Be(404);
    _changes.Verify(c => c.NotifyAsync(UserId, ChangedEntity.TimeEntry, ChangeKind.Deleted, id), Times.Once());
}
```

Notice the last line, which is the point of the test: the change notice goes out once, for the delete that happened. A sequence that runs out returns the type's default, which shows up as a nonsense value rather than a clear failure; when the number of calls may change, prefer a plain `Setup` that returns a variable the test moves forward.

### Failing on cue

The interesting branch often runs only when a dependency throws: a foreign key that vanished between the check and the insert, a database that timed out. `ThrowsAsync(exception)` on an async setup makes it happen. If the code turns the exception into an answer, assert the answer; if it lets the exception through, wrap the call in a `Func<Task>` and assert with an awaited `ThrowAsync<T>()`. Then check what did not happen afterwards. Two patterns from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
[Fact]
public async Task Create_turns_a_project_deleted_meanwhile_into_a_validation_error()
{
    //Arrange
    var project = GivenProject();
    _entries.Setup(e => e.CreateAsync(UserId, It.IsAny<TimeEntryInput>(), It.IsAny<CancellationToken>()))
        .ThrowsAsync(new ReferenceNotFoundException("project_id"));
    var sut = CreateController();

    //Act
    var result = await sut.Create(Request(project.Id), TestContext.Current.CancellationToken);

    //Assert
    result.Should().BeOfType<ObjectResult>().Which.Value.Should().BeOfType<ApiProblem>()
        .Which.Errors.Should().ContainKey("projectId");
    _changes.Verify(c => c.NotifyAsync(It.IsAny<Guid>(), It.IsAny<ChangedEntity>(), It.IsAny<ChangeKind>(), It.IsAny<Guid>()),
        Times.Never());
}
```

```csharp
[Fact]
public async Task GetSummaryAsync_does_not_cache_when_the_database_fails()
{
    //Arrange
    var cache = new Mock<IReportCache>();
    var database = new Mock<IReportRepository>();
    database.Setup(d => d.GetSummaryAsync(It.IsAny<Guid>(), It.IsAny<ReportQuery>(), It.IsAny<CancellationToken>()))
        .ThrowsAsync(new TimeoutException("The database did not answer."));
    var sut = new CachedReportRepository(database.Object, cache.Object);

    //Act
    var act = () => sut.GetSummaryAsync(UserId, October(), TestContext.Current.CancellationToken);

    //Assert
    await act.Should().ThrowAsync<TimeoutException>().WithMessage("*did not answer*");
    cache.Verify(c => c.SetSummaryAsync(It.IsAny<Guid>(), It.IsAny<ReportQuery>(), It.IsAny<ReportSummary>()), Times.Never());
}
```

`ThrowsAsync` returns a faulted task, as a real async method does; `Throws` throws during the call itself, which behaves differently for code that starts several calls before awaiting them.

### A library's own interface failing on cue

The code must survive a failure of something it does not own (Redis unreachable, a command timing out), and a real server will not fail on cue. CodeBrix.Redis is used through interfaces (`IConnectionMultiplexer`, `IDatabase`), so a mock of the multiplexer can hand out a mocked database whose calls throw the library's own exception types, while the application's code, its key-prefixing view included, runs for real on top. Patterns from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
private readonly Mock<IDatabase> _database = new();
private readonly Mock<ILogger<RedisReportCache>> _logger = new();

private RedisReportCache CreateCache()
{
    var redis = new Mock<IConnectionMultiplexer>();
    redis.Setup(r => r.GetDatabase(It.IsAny<int>(), It.IsAny<object>())).Returns(_database.Object);
    return new RedisReportCache(redis.Object, new CacheSettings { KeyPrefix = "worksite:" }, _logger.Object);
}
```

```csharp
[Fact]
public async Task GetSummaryAsync_is_a_miss_when_redis_cannot_be_reached()
{
    //Arrange
    _database.Setup(d => d.HashGetAsync(It.IsAny<RedisKey>(), It.IsAny<RedisValue>(), It.IsAny<CommandFlags>()))
        .ThrowsAsync(new RedisConnectionException(ConnectionFailureType.UnableToConnect, CommandFlags.None, "No connection is available."));
    var sut = CreateCache();

    //Act
    var cached = await sut.GetSummaryAsync(UserId, Query());

    //Assert
    cached.Should().BeNull();
    _logger.Verify(l => l.Log(LogLevel.Warning, It.IsAny<EventId>(), It.IsAny<It.IsAnyType>(),
            It.IsAny<RedisConnectionException>(), (Func<It.IsAnyType, Exception, string>)It.IsAny<object>()),
        Times.Once());
}
```

A companion test verifies `HashGetAsync` with the full prefixed key: `WithKeyPrefix` wraps whatever database it is given, so the mock receives the prefixed key, exactly what a server would. Use the exception constructors that take `CommandFlags`; the ones without it are marked obsolete, and the CS0618 warning fails a zero-warnings build. A mocked `IDatabase` cannot tell you that a command is valid or that a transaction commits; the [cache tests against a real Redis server](#the-cache-against-a-real-redis-server) below do that.

### Verifying calls, counts and the absence of calls

When the behavior under test is a side effect (a notice sent once, a store never written, a property never read), verify it. `Verify(expression, Times.X())` checks methods, `VerifyGet` checks property reads, and `VerifyNoOtherCalls()` checks "and nothing besides what I verified". `Times` offers `Once`, `Never`, `AtLeastOnce`, `Exactly(n)`, `Between(...)` and more. Patterns from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
clients.Verify(c => c.User(It.IsAny<string>()), Times.Once());
clients.VerifyGet(c => c.All, Times.Never());
```

```csharp
_entries.Verify(e => e.CreateAsync(It.IsAny<Guid>(), It.IsAny<TimeEntryInput>(), It.IsAny<CancellationToken>()), Times.Never());
_changes.VerifyNoOtherCalls();
```

```csharp
[Fact]
public async Task Summary_rejects_a_range_that_ends_before_it_starts()
{
    //Arrange
    var reports = new Mock<IReportRepository>();
    var sut = Create(reports.Object, TimeProvider.System);

    //Act
    var result = await sut.Summary(new DateOnly(2026, 10, 31), new DateOnly(2026, 10, 1), null, null, null,
        TestContext.Current.CancellationToken);

    //Assert
    result.Should().BeOfType<ObjectResult>().Which.StatusCode.Should().Be(400);
    reports.VerifyNoOtherCalls();
}
```

`VerifyNoOtherCalls` fails on any call that no earlier `Verify` covered, and a setup alone does not count as verified, so verify the calls you expect first and then call it. Always verify against the mock the code under test received: with hand-built mocks that is automatic, and with auto-generated ones it needs `[Frozen]` (below).

### Strict and loose mocks

A mock is loose by default: a call nobody set up returns a default value. `new Mock<T>(MockBehavior.Strict)` with no setups throws a `MockException` on any call, so the test fails at the offending call with its name in the message. Use it for the one dependency the test is about, when the point is that it is never touched: a cache hit must not reach the database, an invalid request must not reach the repository. A pattern from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
[Fact]
public async Task GetSummaryAsync_returns_a_cached_summary_without_asking_the_database()
{
    //Arrange
    var query = October();
    var cachedSummary = new ReportSummary { TotalHours = 12.5m };
    var cache = new Mock<IReportCache>();
    cache.Setup(c => c.GetSummaryAsync(UserId, query)).ReturnsAsync(cachedSummary);
    //Strict: any call the test did not set up throws, so "the database was never asked" is
    //checked by the mock itself.
    var database = new Mock<IReportRepository>(MockBehavior.Strict);
    var sut = new CachedReportRepository(database.Object, cache.Object);

    //Act
    var summary = await sut.GetSummaryAsync(UserId, query, TestContext.Current.CancellationToken);

    //Assert
    summary.Should().BeSameAs(cachedSummary);
    cache.Verify(c => c.SetSummaryAsync(It.IsAny<Guid>(), It.IsAny<ReportQuery>(), It.IsAny<ReportSummary>()), Times.Never());
}
```

Notice that everything else stays loose, so unrelated calls do not break the test. Strict everywhere makes every refactor break tests that are not about it; the TestMocks AGENT-README advises loose mocks plus `VerifyNoOtherCalls()` as the alternative. A strict mock's exception is thrown inside the code under test, so if that code catches broad exceptions the failure can turn into a wrong answer instead of a failed test: assert the answer too.

### The order of two side effects

Order can be part of the contract. The change notifier must clear the user's cached reports before it tells the user's tabs, because a tab that hears "your data changed" asks again at once and must not be answered from the cache. There are two ways to test it, both in TestMocks: a callback log asserted with `Equal` (order matters, unlike `BeEquivalentTo`), or a `MockSequence` of strict mocks whose setups are made `InSequence`, so a call out of turn throws. Both are patterns from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
[Fact]
public async Task NotifyAsync_clears_the_users_reports_before_telling_the_connections()
{
    //Arrange
    var order = new List<string>();
    var cache = new Mock<IReportCache>();
    cache.Setup(c => c.InvalidateAsync(UserId)).Callback(() => order.Add("invalidate")).Returns(Task.CompletedTask);
    var hub = new Mock<IHubContext<ChangesHub, IChangesClient>>();
    //A recursive setup: the mock behind hub.Clients is created on the way.
    hub.Setup(h => h.Clients.User(It.IsAny<string>()).Changed(It.IsAny<DataChange>()))
        .Callback(() => order.Add("notify"))
        .Returns(Task.CompletedTask);
    var sut = new ChangeNotifier(hub.Object, cache.Object);

    //Act
    await sut.NotifyAsync(UserId, ChangedEntity.Project, ChangeKind.Updated, Guid.NewGuid());

    //Assert
    order.Should().Equal("invalidate", "notify");
}
```

```csharp
[Fact]
public async Task NotifyAsync_runs_the_two_steps_in_a_strict_sequence()
{
    //Arrange
    var sequence = new MockSequence();
    var cache = new Mock<IReportCache>(MockBehavior.Strict);
    var userConnections = new Mock<IChangesClient>(MockBehavior.Strict);
    cache.InSequence(sequence).Setup(c => c.InvalidateAsync(UserId)).Returns(Task.CompletedTask);
    userConnections.InSequence(sequence).Setup(u => u.Changed(It.IsAny<DataChange>())).Returns(Task.CompletedTask);
    var hub = new Mock<IHubContext<ChangesHub, IChangesClient>>();
    hub.Setup(h => h.Clients.User(UserId.ToString("D"))).Returns(userConnections.Object);
    var sut = new ChangeNotifier(hub.Object, cache.Object);

    //Act
    var act = () => sut.NotifyAsync(UserId, ChangedEntity.Client, ChangeKind.Created, Guid.NewGuid());

    //Assert
    await act.Should().NotThrowAsync();
    cache.VerifyAll();
    userConnections.VerifyAll();
}
```

Use strict mocks with `MockSequence`: on a loose mock a call out of turn matches no setup and quietly returns a default value, so nothing fails. `VerifyAll()` at the end proves both steps ran; the sequence alone proves only that nothing ran out of turn. Check that such a test can fail: swapping the two lines in the notifier makes both tests above fail, the first with "differs at index 0" and the second with a `MockException` for the strict behavior.

### Async methods

Async members get their own answers: `ReturnsAsync(value)` for a completed task with a result, `ThrowsAsync(exception)` for a faulted one, and `Returns(Task.CompletedTask)` for a plain `Task`. A loose mock's unconfigured async method already returns a completed task (with a default result), so `await _changes.NotifyAsync(...)` inside an action needs no setup when the test only verifies the call afterwards. Assertions on async code are awaited: `await act.Should().ThrowAsync<T>()`, `await act.Should().NotThrowAsync()`, and `await tcs.Should().CompleteWithinAsync(timeout)` for something that finishes later ([waiting for an effect on another thread](#waiting-for-an-effect-on-another-thread) below).

### Checking a logger call

Logging can be part of the behavior: a cache that swallows a Redis outage must say so in the log, or nobody will ever know the cache is off. `ILogger<T>.Log` is a generic method (`Log<TState>`) whose state type is internal to the logging extensions, so TestMocks' type matcher `It.IsAnyType` stands in for it, and one `Verify` matches "a warning, with this exception type, whatever the message object". A pattern from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
_logger.Verify(l => l.Log(LogLevel.Error, It.IsAny<EventId>(), It.IsAny<It.IsAnyType>(),
        It.IsAny<RedisTimeoutException>(), (Func<It.IsAnyType, Exception, string>)It.IsAny<object>()),
    Times.Once());
```

`LogWarning(...)` and its siblings are extension methods a mock cannot see; verify the interface method they all call, `Log`, as above. Assert the level and the exception type and leave the text to the code, because a test that pins a log message's wording breaks on every edit of it. Where the log does not matter, pass `NullLogger<T>.Instance` from the logging abstractions instead of a mock.

### Auto-mock data: AutoMockData and Frozen

A class with several interface dependencies, tested with a few anonymous values (a user id, a query, a summary), makes `new Mock<...>()` and `new ...()` for each one noise. `[Theory, AutoMockData]` generates every parameter: values for the plain types, mocks for interfaces and abstract classes, and the class under test built from them. `[Frozen]` on a mock parameter makes the class under test receive that same mock, so the test can set it up and verify it. A pattern from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md):

```csharp
[Theory, AutoMockData]
public async Task GetSummaryAsync_caches_what_the_database_computed(
    [Frozen] Mock<IReportCache> cache,
    [Frozen] Mock<IReportRepository> database,
    Guid userId,
    ReportQuery query,
    ReportSummary computed,
    CachedReportRepository sut)
{
    //Arrange
    //AutoMockData configures every member of a mock to return generated values, so a miss has
    //to be set up: unconfigured, the cache would "hit" with a made-up summary.
    cache.Setup(c => c.GetSummaryAsync(userId, query)).ReturnsAsync((ReportSummary)null);
    database.Setup(d => d.GetSummaryAsync(userId, query, It.IsAny<CancellationToken>())).ReturnsAsync(computed);

    //Act
    var summary = await sut.GetSummaryAsync(userId, query, TestContext.Current.CancellationToken);

    //Assert
    summary.Should().BeSameAs(computed);
    cache.Verify(c => c.SetSummaryAsync(userId, query, computed), Times.Once());
}
```

> [!WARNING]
> Without `[Frozen]` the mock you configure and the mock the class received are different instances, and `Verify` says the call never happened. `[AutoMockData]` also turns on `ConfigureMembers`: an unconfigured member of a mock returns a generated value, not null, so a test that needs "nothing there" (a cache miss) must set it up, the opposite of a hand-made loose mock.

Generated values are arbitrary, so assert relationships (what went in came out), never their content. A controller is a poor fit for auto-building, because `ControllerBase` has many settable properties the fixture would try to fill; build controllers by hand, as [the controller tests](#unit-testing-controllers-and-hubs) below do.

### Waiting for an effect on another thread

Some effects arrive later and elsewhere: a message published on Redis is delivered by a background service on its own loop, and a `Task.Delay` guess makes the test slow or flaky. Complete a `TaskCompletionSource` from the mock's callback and await it with SilverAssertions' `CompleteWithinAsync(timeout)`, which fails with a clear message when the time runs out and, for a `TaskCompletionSource<T>`, hands the result on through `.Which`. In this pattern from [BLUEPRINTS-Testing-MockingBasics.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-MockingBasics.md), Redis is the real server and the mocks stand where SignalR would be:

```csharp
/// <summary>Starts one instance's relay over a mocked hub whose user connections are <paramref name="userConnections"/>.</summary>
private async Task StartInstanceAsync(Mock<IChangesClient> userConnections)
{
    var hub = new Mock<IHubContext<ChangesHub, IChangesClient>>();
    hub.Setup(h => h.Clients.User(HubUserIdProvider.IdOf(UserId))).Returns(userConnections.Object);
    var relay = new RedisChangeRelay(await ConnectAsync(), hub.Object, _keyPrefix, NullLogger<RedisChangeRelay>.Instance);
    await relay.StartAsync(TestContext.Current.CancellationToken);
    _relays.Add(relay);
}
```

```csharp
[Fact]
public async Task NotifyAsync_reaches_the_users_connections_on_every_instance()
{
    //Arrange
    var onFirst = new TaskCompletionSource<DataChange>(TaskCreationOptions.RunContinuationsAsynchronously);
    var onSecond = new TaskCompletionSource<DataChange>(TaskCreationOptions.RunContinuationsAsynchronously);
    var firstConnections = new Mock<IChangesClient>();
    firstConnections.Setup(c => c.Changed(It.IsAny<DataChange>())).Callback<DataChange>(c => onFirst.TrySetResult(c))
        .Returns(Task.CompletedTask);
    var secondConnections = new Mock<IChangesClient>();
    secondConnections.Setup(c => c.Changed(It.IsAny<DataChange>())).Callback<DataChange>(c => onSecond.TrySetResult(c))
        .Returns(Task.CompletedTask);
    await StartInstanceAsync(firstConnections);
    await StartInstanceAsync(secondConnections);
    var notifier = await CreateNotifierAsync();
    var entryId = Guid.NewGuid();

    //Act
    await notifier.NotifyAsync(UserId, ChangedEntity.TimeEntry, ChangeKind.Created, entryId);

    //Assert
    var expected = new { Entity = ChangedEntity.TimeEntry, Kind = ChangeKind.Created, Id = entryId };
    (await onFirst.Should().CompleteWithinAsync(TimeSpan.FromSeconds(5))).Which.Should().BeEquivalentTo(expected);
    (await onSecond.Should().CompleteWithinAsync(TimeSpan.FromSeconds(5))).Which.Should().BeEquivalentTo(expected);
}
```

Notice `TaskCreationOptions.RunContinuationsAsynchronously`, which keeps the awaiting test code off the relay's thread, and `TrySetResult` rather than `SetResult`, because a second delivery would otherwise throw inside the relay where the test never sees it. The test class owns what it started: its `IAsyncLifetime.DisposeAsync` stops the relays and disposes the connections.

## Seams a unit test needs

A mock can stand in only for an interface or for virtual members, and "now" and "random" cannot be mocked at all unless the code reads them through something passed in. Three seams cover what the samples need: an interface on the one concrete dependency a mock cannot replace, the registered `TimeProvider`, and a `Random` passed in.

### An interface, only where a test needs one

WorkSite's controllers and timer hub take the change notifier, a sealed class, as their dependency:

```csharp
/// <summary>Tells a user's connections that one of their records changed.</summary>
public sealed class ChangeNotifier
{
    private readonly IHubContext<ChangesHub, IChangesClient> _hub;
```

That is from [ChangeNotifier.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ChangeNotifier.cs); a unit test of a controller cannot replace it. The seam, a pattern from [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md), is one interface with the one method callers use:

```csharp
/// <summary>
/// Everything that changes a user's data calls this once, after the change is stored. The
/// controllers and hubs depend on the interface so a unit test can hand them a mock.
/// </summary>
public interface IChangeNotifier
{
    /// <summary>Records that one of a user's records changed.</summary>
    /// <param name="userId">The user whose data changed.</param>
    /// <param name="entity">The kind of record.</param>
    /// <param name="kind">What happened to it.</param>
    /// <param name="id">The record's id.</param>
    /// <returns>A task that completes when the change has been passed on.</returns>
    Task NotifyAsync(Guid userId, ChangedEntity entity, ChangeKind kind, Guid id);
}
```

The class then implements it (`public sealed class ChangeNotifier : IChangeNotifier`), the controllers and the timer hub name the interface in their constructors, and the registration adds it under the interface. Nothing else changes. The repositories already have interfaces (`IReportRepository`, `ITimeEntryRepository` and the rest) because the data library is consumed through them, so they need no change to be mocked.

One interface per seam a test needs, not one per class: a mock of a class the application owns and can build cheaply (`RunningTimers`) buys nothing. After such a refactor, run the integration tests too. They prove the registration resolves, because a controller whose constructor names a type nobody registered fails at the first request.

### The clock, read through TimeProvider

An action that computes "the current month" or "today" from `DateTime.UtcNow` makes a test of its default depend on the day the test runs, and the month-end edge cannot be tested at all. WorkSite registers `TimeProvider.System` once, as the one clock its hubs, controllers and demo seed read "now" from, in [WorkSiteHubs.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/WorkSiteHubs.cs):

```csharp
        // The one clock the hubs, the controllers and the demo seed read "now" from; the tests put a known one in its place.
        services.TryAddSingleton(TimeProvider.System);
```

The reports controller takes it in its constructor and reads `GetUtcNow()` from it, in [ReportsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ReportsController.cs):

```csharp
    private (DateOnly From, DateOnly To) Range(ValidationErrors errors, DateOnly? from, DateOnly? to)
    {
        var today = DateOnly.FromDateTime(_time.GetUtcNow().UtcDateTime);
        var start = from ?? ReportPeriods.StartOfMonth(today);
        var end = to ?? ReportPeriods.EndOfMonth(today);
        if (start > end)
        {
            errors.Add("to", "The end date must be on or after the start date.");
        }

        return (start, end);
    }
```

`TimeProvider` is an abstract class whose `GetUtcNow` is virtual, so a TestMocks mock of it is a clock that says what the test wants, with no extra package. A small helper, a pattern from [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md), makes a stopped clock, and a test names the exact instant:

```csharp
/// <summary>
/// Clocks for code that takes a <see cref="TimeProvider"/>. <see cref="TimeProvider"/> is an
/// abstract class whose <c>GetUtcNow</c> is virtual, so a mock of it is a clock that says what the
/// test wants.
/// </summary>
public static class Clock
{
    /// <summary>A clock stopped at one instant.</summary>
    /// <param name="utcNow">The instant every call returns.</param>
    /// <returns>The mock; hand <c>.Object</c> to the code under test.</returns>
    public static Mock<TimeProvider> At(DateTimeOffset utcNow)
    {
        var clock = new Mock<TimeProvider>();
        clock.Setup(c => c.GetUtcNow()).Returns(utcNow);
        return clock;
    }
}
```

```csharp
[Fact]
public async Task Summary_defaults_to_the_month_the_clock_is_in()
{
    //Arrange
    var clock = Clock.At(new DateTimeOffset(2026, 2, 14, 23, 30, 0, TimeSpan.Zero));
    var reports = new Mock<IReportRepository>();
    ReportQuery asked = null;
    var summary = new ReportSummary();
    reports.Setup(r => r.GetSummaryAsync(UserId, It.IsAny<ReportQuery>(), It.IsAny<CancellationToken>()))
        .Callback<Guid, ReportQuery, CancellationToken>((_, query, _) => asked = query)
        .ReturnsAsync(summary);
    var sut = Create(reports.Object, clock.Object);

    //Act
    var result = await sut.Summary(null, null, null, null, null, TestContext.Current.CancellationToken);

    //Assert
    result.Should().BeOfType<OkObjectResult>().Which.Value.Should().BeSameAs(summary);
    asked.Should().BeEquivalentTo(new
    {
        From = new DateOnly(2026, 2, 1),
        To = new DateOnly(2026, 2, 28),
        GroupBy = ReportGroupBy.Client,
    });
}
```

Notice the instant: late on a February evening, so the test proves both the month's first day and its last. A test that does not care about the time passes `TimeProvider.System`, and needs no mock. Convert with `.UtcDateTime` before `DateOnly.FromDateTime`, because `GetUtcNow()` returns a `DateTimeOffset`. Code that reads the clock must not be `static`: it reads the injected `TimeProvider` field. The integration tests use the same seam from the other side, with a [fixed server date](#a-fixed-server-date-with-a-test-clock) the test host puts in place of the system clock.

### A clock stepped through a sequence of instants

When the code reads the clock more than once and time must pass between the reads (a timer started at 10:00 and stopped at 11:30 must record 1.5 hours), `SetupSequence` gives each call the next value. Count the reads in the code under test, list one value per read, and say why in a comment. A pattern from [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md):

```csharp
[Fact]
public async Task Stop_records_the_elapsed_time_as_an_entry_dated_today()
{
    //Arrange
    var project = GivenProject();
    var start = new DateTimeOffset(2026, 3, 2, 10, 0, 0, TimeSpan.Zero);
    //Start reads the clock twice (the start time, then the state it sends); Stop reads it once.
    _clock.SetupSequence(c => c.GetUtcNow())
        .Returns(start)
        .Returns(start)
        .Returns(start.AddMinutes(90));
    TimeEntryInput recorded = null;
    _entries.Setup(e => e.CreateAsync(UserId, It.IsAny<TimeEntryInput>(), It.IsAny<CancellationToken>()))
        .Callback<Guid, TimeEntryInput, CancellationToken>((_, input, _) => recorded = input)
        .ReturnsAsync(new TimeEntry { Id = Guid.NewGuid() });
    var hub = CreateHub();
    await hub.Start(project.Id, "  Measuring  ");

    //Act
    var entry = await hub.Stop();

    //Assert
    recorded.Should().BeEquivalentTo(new
    {
        ProjectId = project.Id,
        Hours = 1.5m,
        WorkDate = new DateOnly(2026, 3, 2),
        Description = "Measuring",
    });
    _changes.Verify(c => c.NotifyAsync(UserId, ChangedEntity.TimeEntry, ChangeKind.Created, entry.Id), Times.Once());
    _userConnections.Verify(u => u.TimerChanged(It.Is<TimerState>(s => !s.IsRunning)), Times.Once());
}
```

A sequence that runs out returns `DateTimeOffset.MinValue`, which shows up as a nonsense duration rather than a clear failure; when the number of reads may change, prefer a plain `Setup` that returns a variable the test moves forward.

### A clock function the test moves by hand

A service that expires things over time can take a `Func<DateTimeOffset>` instead of a `TimeProvider`. Its public parameterless constructor uses the system clock, so dependency injection needs no factory, and its second constructor is for tests. From [JournalShelf.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Api/Journal/JournalShelf.cs) in the GameEngine repository:

```csharp
    /// <summary>Makes the shelf (the clock is the system's).</summary>
    public JournalShelf()
        : this(() => DateTimeOffset.UtcNow)
    {
    }

    /// <summary>Makes the shelf with a clock of its own (for tests).</summary>
    /// <param name="now">The clock.</param>
    public JournalShelf(Func<DateTimeOffset> now)
    {
        _now = now ?? throw new ArgumentNullException(nameof(now));
    }
```

The test class holds a `_now` field, builds the service with `() => _now`, and moves `_now` between steps, from [JournalShelfTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/tests/GoddessTempleDiscovery.Api.Tests/JournalShelfTests.cs):

```csharp
public class JournalShelfTests
{
    private DateTimeOffset _now = new DateTimeOffset(2026, 11, 28, 12, 0, 0, TimeSpan.Zero);

    private JournalShelf Shelf() => new JournalShelf(() => _now);
```

```csharp
    [Fact]
    public void Find_gives_nothing_for_an_unknown_id_or_after_the_journal_is_given_up()
    {
        //Arrange
        var shelf = Shelf();
        var (id, _) = shelf.Build(Record(), TestContext.Current.CancellationToken);

        //Act
        _now += JournalShelf.KeptFor;

        //Assert
        shelf.Find(id).Should().BeNull();
        shelf.Find("no-such-id").Should().BeNull();
        shelf.Find(null).Should().BeNull();
    }
```

Notice that the test checks expiry without sleeping: the clock is a field, so time passes when the test says so.

### Random values passed in, seeded or mocked

A service that produces made-up values (demo figures, jitter, sample data) must either give the same values every run or say exactly which values the "random" source gives. WorkSite takes the seam the right way: the class has a constructor that receives the `Random`, and the convenience constructor the container uses makes a new one. From [ActivityFeed.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ActivityFeed.cs):

```csharp
    /// <summary>Creates the feed.</summary>
    /// <param name="time">The clock the starting values are taken from.</param>
    public ActivityFeed(TimeProvider time)
        : this(time.GetUtcNow(), new Random())
    {
    }

    /// <summary>Creates the feed from a given instant and source of made-up values.</summary>
    /// <param name="now">The instant the starting values are taken from.</param>
    /// <param name="random">The source of the made-up changes.</param>
    public ActivityFeed(DateTimeOffset now, Random random)
    {
        _random = random;
        var minutes = (int)now.TimeOfDay.TotalMinutes;
        _hours = Math.Round(120m + (minutes * 1.85m), 2);
        _entries = 60 + (minutes * 2 / 3);
        _people = 40 + (minutes % 37);
    }
```

A seeded `new Random(n)` gives the same sequence every run, for properties that must hold whatever the values are. From [ActivityHubTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/ActivityHubTests.cs):

```csharp
    [Fact]
    public void Advance_never_takes_hours_or_entries_back()
    {
        //Arrange
        var feed = new ActivityFeed(new DateTimeOffset(2026, 11, 18, 9, 30, 0, TimeSpan.Zero), new Random(7));
        var previous = feed.Current;

        //Act + Assert
        for (var i = 0; i < 200; i++)
        {
            var next = feed.Advance();
            next.HoursLoggedToday.Should().BeGreaterThan(previous.HoursLoggedToday);
            next.EntriesToday.Should().BeGreaterThan(previous.EntriesToday);
            next.PeopleTrackingNow.Should().BeInRange(12, 180);
            previous = next;
        }
    }
```

A mock of `Random` (its `Next` methods are virtual) is for asserting exact results. A pattern from [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md):

```csharp
[Fact]
public void Invent_takes_the_person_and_the_hours_from_the_random()
{
    //Arrange
    var random = new Mock<Random>();
    random.Setup(r => r.Next(1, 17)).Returns(6);
    random.Setup(r => r.Next(It.IsAny<int>())).Returns(0);
    var projectId = Guid.NewGuid();

    //Act
    var activity = ProjectFeedTicker.Invent(projectId, "Site survey", random.Object, Midnight);

    //Assert
    activity.Should().BeEquivalentTo(new
    {
        ProjectId = projectId,
        Person = "Maria",
        Hours = 1.5m,
        Text = "logged 1.5 h",
        At = Midnight.UtcDateTime,
    });
}
```

Exact-argument and `It.IsAny` setups can sit side by side on one mock: the most recent matching setup wins, so put the general one first. `Random.Shared` is static and cannot be replaced, so code that must be testable takes its `Random` as a parameter, as `ProjectFeedTicker.Invent` does. Keep `RandomNumberGenerator` for secrets (WorkSite's refresh tokens); those are tested by their properties (length, uniqueness), never by value.

A background sender's message builder follows the same rule: a public static method that takes everything it needs (a number, a `Random`, an instant), so its content is testable without starting the sender, as `ProjectFeedTicker.Invent` and `NotificationTicker.Reminder` are in [WorkSite's hubs](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/WorkSite/backend/WorkSite.Api/Hubs).

## Unit-testing controllers and hubs

A controller or a hub is an ordinary class. A unit test builds it with `new`, hands it mocks of its repositories, a clock and a signed-in user, calls the action or hub method directly, and asserts on what it returned and what the mocks were asked. The integration tests already prove that the route is reachable and authorized; the unit test proves what the class decides. Everything in this section is a pattern from [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md).

### A signed-in user without a token

A controller action reads the user id from `User` (here through `User.GetUserId()`, the access token's `sub` claim). Called directly there is no authentication handler and no token, so the test supplies the principal itself with one small helper:

```csharp
/// <summary>
/// A signed-in user as a controller or hub sees one: a principal carrying the claim the access
/// token carries. No token, no authentication handler - the unit under test only reads the claim.
/// </summary>
public static class SignedIn
{
    /// <summary>The principal of a signed-in user.</summary>
    /// <param name="userId">The user.</param>
    /// <returns>The principal.</returns>
    public static ClaimsPrincipal Principal(Guid userId)
        => new(new ClaimsIdentity([new Claim(AuthClaims.UserId, userId.ToString())], authenticationType: "Test"));

    /// <summary>A controller context whose request is made by a signed-in user.</summary>
    /// <param name="userId">The user.</param>
    /// <returns>The context, ready to assign to <c>controller.ControllerContext</c>.</returns>
    public static ControllerContext Controller(Guid userId)
        => new() { HttpContext = new DefaultHttpContext { User = Principal(userId) } };
}
```

```csharp
private static ReportsController Create(IReportRepository reports, TimeProvider time)
    => new(reports, time) { ControllerContext = SignedIn.Controller(UserId) };
```

Notice the claim name: the helper uses the application's own constant (`AuthClaims.UserId`), not a literal, so it follows a change of claim. `[Authorize]` is not evaluated when an action is called directly; whether an action refuses an anonymous caller is an integration test, and WorkSite has one for [every protected route](#an-empty-401-on-every-protected-route).

### A controller action with mocked repositories

A test class keeps its mocks as fields and states only what is special about each test through small `Given...` helpers:

```csharp
public class TimeEntriesControllerTests
{
    private static readonly Guid UserId = Guid.Parse("0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d");
    private static readonly DateTimeOffset Now = new(2026, 3, 2, 9, 0, 0, TimeSpan.Zero);

    private readonly Mock<ITimeEntryRepository> _entries = new();
    private readonly Mock<IProjectRepository> _projects = new();
    private readonly Mock<IClientRepository> _clients = new();
    private readonly Mock<IChangeNotifier> _changes = new();

    private TimeEntriesController CreateController()
        => new(_entries.Object, _projects.Object, _clients.Object, _changes.Object, Clock.At(Now).Object)
        {
            ControllerContext = SignedIn.Controller(UserId),
        };

    private Project GivenProject(bool archived = false, bool billable = true)
    {
        var project = new Project { Id = Guid.NewGuid(), ClientId = Guid.NewGuid(), IsArchived = archived, IsBillable = billable };
        _projects.Setup(p => p.GetAsync(UserId, project.Id, It.IsAny<CancellationToken>())).ReturnsAsync(project);
        _clients.Setup(c => c.GetAsync(UserId, project.ClientId, It.IsAny<CancellationToken>()))
            .ReturnsAsync(new Client { Id = project.ClientId });
        return project;
    }
```

```csharp
[Fact]
public async Task Create_stores_the_entry_with_the_projects_billable_setting_and_announces_it()
{
    //Arrange
    var project = GivenProject(billable: false);
    var stored = new TimeEntry { Id = Guid.NewGuid(), ProjectId = project.Id };
    _entries.Setup(e => e.CreateAsync(UserId, It.IsAny<TimeEntryInput>(), It.IsAny<CancellationToken>())).ReturnsAsync(stored);
    var sut = CreateController();

    //Act
    var result = await sut.Create(Request(project.Id), TestContext.Current.CancellationToken);

    //Assert
    var created = result.Should().BeOfType<CreatedResult>().Which;
    created.Location.Should().Be($"/api/time-entries/{stored.Id}");
    created.Value.Should().BeSameAs(stored);
    _entries.Verify(e => e.CreateAsync(UserId,
            It.Is<TimeEntryInput>(i => i.ProjectId == project.Id && i.Hours == 2.5m && !i.IsBillable && i.Description == "Planning"),
            It.IsAny<CancellationToken>()),
        Times.Once());
    _changes.Verify(c => c.NotifyAsync(UserId, ChangedEntity.TimeEntry, ChangeKind.Created, stored.Id), Times.Once());
}
```

Notice `BeOfType<CreatedResult>().Which`, which hands the typed result on for further assertions, and `BeSameAs`, which proves the action returned the repository's object rather than a copy. The same controller's "at most one day in the future" rule is tested with a stopped clock and a strict project repository (`Create_rejects_a_work_date_two_days_after_the_clocks_today` in the blueprint), so a work date two days ahead is refused with a `workDate` error before any repository is asked.

### The standard error body from a controller

An action answers a problem with the platform's standard error body, `ApiProblem` (status, code, errors per field). Over HTTP the integration tests read the JSON; in a unit test the action returns the object itself. WorkSite's controllers return an `ObjectResult` whose `Value` is an `ApiProblem` (the base class's `Invalid` and `ItemNotFound`), so a SilverAssertions chain narrows the result and the value with `BeOfType<T>()` and continues with `.Which`:

```csharp
[Theory]
[InlineData("1")]
[InlineData("year")]
public async Task Summary_rejects_an_unknown_grouping_without_asking_the_repository(string groupBy)
{
    //Arrange
    var reports = new Mock<IReportRepository>(MockBehavior.Strict);
    var sut = Create(reports.Object, TimeProvider.System);

    //Act
    var result = await sut.Summary(null, null, groupBy, null, null, TestContext.Current.CancellationToken);

    //Assert
    var problem = result.Should().BeOfType<ObjectResult>().Which.Value.Should().BeOfType<ApiProblem>().Which;
    problem.Status.Should().Be(400);
    problem.Code.Should().Be("validation_failed");
    problem.Errors.Should().ContainKey("groupBy");
}
```

One field's messages are reached with `ContainKey(...).WhoseValue`:

```csharp
var problem = result.Should().BeOfType<ObjectResult>().Which.Value.Should().BeOfType<ApiProblem>().Which;
problem.Errors.Should().ContainKey("projectId").WhoseValue.Should().ContainSingle()
    .Which.Should().StartWith("This project is archived");
```

`"validation_failed"` is the platform's code for a validation problem (`ApiProblemCodes.ValidationFailed` in the Core library). `ItemNotFound()` is also an `ObjectResult` with status 404, not a `NotFoundResult`, so assert `.Which.StatusCode.Should().Be(404)`. The error body's content type and JSON names are the pipeline's business; keep one integration test per kind of problem for those, as WorkSite does.

### A hub method with a mocked caller context and clients

A hub is constructed with its dependencies, and then the test sets the two properties SignalR sets for each call: `Context`, a mocked `HubCallerContext` (who is calling, and the connection's `ConnectionAborted` token), and `Clients`, a mocked `IHubCallerClients<TClient>` whose `User(id)` returns a mocked client interface:

```csharp
private TimerHub CreateHub()
{
    //What SignalR gives a hub for one call: who is calling, and the clients it can reach.
    var context = new Mock<HubCallerContext>();
    context.Setup(c => c.User).Returns(SignedIn.Principal(UserId));
    context.Setup(c => c.ConnectionAborted).Returns(CancellationToken.None);
    var clients = new Mock<IHubCallerClients<ITimerClient>>();
    clients.Setup(c => c.User(HubUserIdProvider.IdOf(UserId))).Returns(_userConnections.Object);
    return new TimerHub(_timers, _projects.Object, _entries.Object, _changes.Object, _clock.Object)
    {
        Context = context.Object,
        Clients = clients.Object,
    };
}
```

```csharp
[Fact]
public async Task Start_sends_the_running_timer_to_every_tab_of_the_user()
{
    //Arrange
    var project = GivenProject();
    _clock.Setup(c => c.GetUtcNow()).Returns(new DateTimeOffset(2026, 3, 2, 10, 0, 0, TimeSpan.Zero));
    var hub = CreateHub();

    //Act
    var state = await hub.Start(project.Id, "Measuring");

    //Assert
    state.Should().BeEquivalentTo(new { IsRunning = true, ProjectName = "Site survey", ClientName = "Harbor Works" });
    _userConnections.Verify(u => u.TimerChanged(state), Times.Once());
}
```

Typed hubs (`Hub<ITimerClient>`) are what make this practical: the client is an interface the mock implements, and the verification names the message method, where an untyped `SendAsync("name", ...)` would have to be matched by string. `HubCallerContext` is an abstract class, and only the members the hub reads need setups. The id the hub sends to must be the one the test set up, and `HubUserIdProvider.IdOf(userId)` is the application's single formatting of a user id for SignalR, so the test uses it too.

### A hub refusal fit to show

A hub refuses a call with a `HubException`, whose message SignalR passes to the caller and the frontend shows. Wrap the call in a `Func<Task>`, await `ThrowAsync<HubException>().WithMessage(...)`, then verify that nothing was sent or stored:

```csharp
[Fact]
public async Task Start_refuses_an_archived_project_with_a_message_fit_to_show()
{
    //Arrange
    var project = GivenProject(archived: true);
    var hub = CreateHub();

    //Act
    var act = () => hub.Start(project.Id, "Measuring");

    //Assert
    await act.Should().ThrowAsync<HubException>().WithMessage("This project is archived*");
    _timers.Get(UserId).Should().BeNull();
    _userConnections.VerifyNoOtherCalls();
}
```

Only a `HubException`'s message reaches the client; any other exception reaches it as a generic error. Asserting the exact type keeps a stray `InvalidOperationException` from passing. The same refusal is tested over a real connection in [hub tests over a real connection](#hub-tests-over-a-real-connection) below.

### A service that sends through IHubContext

A service outside the hub (a controller helper, a background ticker, the change notifier) sends to connections through `IHubContext<THub, TClient>`. The test mocks three things (the context, its `Clients` and the client interface), wires them with `Setup(...).Returns(...)`, and captures the message with a typed callback:

```csharp
[Fact]
public async Task NotifyAsync_sends_the_change_to_every_connection_of_the_user()
{
    //Arrange
    var hub = new Mock<IHubContext<ChangesHub, IChangesClient>>();
    var clients = new Mock<IHubClients<IChangesClient>>();
    var userConnections = new Mock<IChangesClient>();
    hub.Setup(h => h.Clients).Returns(clients.Object);
    clients.Setup(c => c.User(UserId.ToString("D"))).Returns(userConnections.Object);
    DataChange sent = null;
    userConnections.Setup(u => u.Changed(It.IsAny<DataChange>()))
        .Callback<DataChange>(change => sent = change)
        .Returns(Task.CompletedTask);
    var entryId = Guid.NewGuid();
    var sut = new ChangeNotifier(hub.Object, new Mock<IReportCache>().Object);

    //Act
    await sut.NotifyAsync(UserId, ChangedEntity.TimeEntry, ChangeKind.Deleted, entryId);

    //Assert
    sent.Should().BeEquivalentTo(new { Entity = ChangedEntity.TimeEntry, Kind = ChangeKind.Deleted, Id = entryId });
    clients.Verify(c => c.User(It.IsAny<string>()), Times.Once());
    clients.VerifyGet(c => c.All, Times.Never());
}
```

Notice the last line: `VerifyGet(c => c.All, Times.Never())` is the unit-level form of "one user's change is never broadcast". WorkSite's integration test `one_users_changes_are_not_announced_to_another_user` proves the same over real connections.

## Hosting the real backend in a test

Integration tests go through everything a browser's request goes through: routing, authentication, the platform's error bodies, the security headers and the serving of the built frontend. The samples host the backend two ways, and WorkSite's API tests add a browser-like client, a vocabulary of data helpers and a test clock on top. The recipes are in [BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md).

### A WebApplicationFactory with its own content root and a fake built frontend

WorkSite's `WorkSiteApiFactory` is a `WebApplicationFactory<Program>` subclass that is also an xUnit class fixture. On initialization it creates a temporary content root, copies the backend's `appsettings.json` into it, writes a tiny fake built frontend into `frontend-built/` (an `index.html`, a `.wasm` file, a stylesheet and the frontend manifest), gets a fresh database, and adds the settings the backend needs. From [WorkSiteApiFactory.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/WorkSiteApiFactory.cs):

```csharp
    /// <inheritdoc />
    public virtual async ValueTask InitializeAsync()
    {
        ContentRoot = Directory.CreateTempSubdirectory("worksite-contentroot-").FullName;
        // The backend's settings come from the content root, as in the project folder.
        File.Copy(Path.Combine(AppContext.BaseDirectory, "appsettings.json"), Path.Combine(ContentRoot, "appsettings.json"));
        if (WithFrontendFiles)
        {
            Directory.CreateDirectory(BuiltFrontendDirectory);
            await File.WriteAllTextAsync(Path.Combine(BuiltFrontendDirectory, "index.html"),
                "<!doctype html><html><head><title>WorkSite</title></head><body><div id=\"main\"></div></body></html>",
                TestContext.Current.CancellationToken);
            await File.WriteAllBytesAsync(Path.Combine(BuiltFrontendDirectory, "app.wasm"), [0x00, 0x61, 0x73, 0x6d, 0x01, 0x00, 0x00, 0x00],
                TestContext.Current.CancellationToken);
            await File.WriteAllTextAsync(Path.Combine(BuiltFrontendDirectory, "styles.css"), "body { margin: 0; }",
                TestContext.Current.CancellationToken);
            await File.WriteAllTextAsync(Path.Combine(BuiltFrontendDirectory, FrontendManifest.FileName), BuiltManifest,
                TestContext.Current.CancellationToken);
        }

        if (WithValidConfiguration)
        {
            ConnectionString = await PostgresServer.ForDatabaseAsync(PostgresServer.NewDatabaseName("api"));
            _settings.TryAdd("ConnectionStrings:WorkSite", ConnectionString);
            _settings.TryAdd("Jwt:SigningKey", "test-signing-key-" + Guid.NewGuid().ToString("N"));
            _settings.TryAdd("RateLimiting:AuthPermitLimit", "100000");
        }

        Configure();
    }
```

`ConfigureWebHost` then sets the environment, the content root and every setting, quiets the logs, and puts the test clock in place of the system clock:

```csharp
    /// <inheritdoc />
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment(EnvironmentName);
        builder.UseContentRoot(ContentRoot);
        foreach (var (key, value) in _settings)
        {
            builder.UseSetting(key, value);
        }

        builder.UseSetting("Logging:LogLevel:Default", "Warning");
        builder.UseSetting("Logging:LogLevel:Microsoft.AspNetCore", "Warning");
        builder.UseSetting("Logging:LogLevel:PgSql", "Warning");
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<TimeProvider>();
            services.AddSingleton<TimeProvider>(Clock);
        });
    }
```

The fake frontend manifest is kept as literal text on purpose:

```csharp
    /// <summary>
    /// The frontend manifest the frontend build writes into frontend-built/ for WorkSite's one application
    /// (the default one, at the site root): exactly the text of the platform's
    /// FrontendManifestWriter.Create(FrontendApplicationSet.SingleDefault). It is kept as written
    /// text on purpose: the backend reads the manifest strictly, so if the build ever writes
    /// something else, these tests stop at start-up instead of passing with a stale fake.
    /// </summary>
    public const string BuiltManifest =
        "# Written by CodeBrix.WebPlatform.FrontendBuilder when the frontend is built: the frontend\n"
        + "# applications in this folder, for the backend that serves them.\n"
        + "# Build output: never edit it and do not commit it; every build writes it anew.\n"
        + "written-by = \"CodeBrix.WebPlatform.FrontendBuilder\"\n"
        + "format = 1\n"
        + "\n"
        + "[[application]]\n"
        + "name = \"app\"\n"
        + "default = true\n"
        + "folder = \"\"\n";
```

> [!IMPORTANT]
> `UseWebRoot` does not place a built frontend: the backend looks in `frontend-built/` of its content root, so the test host needs a content root of its own (core AGENT-README, THE BUILT FRONTEND FOLDER AND wwwroot/). Settings are read from the content root too, which is why `appsettings.json` is copied there. And the backend reads the manifest strictly: anything the build would not have written is refused at start-up.

Notice three more choices. The client's base address is `https://localhost`, because the session cookies are `Secure`. Rate limits are lifted (`AuthPermitLimit` 100000) so many sign-ins in one class do not trip them, and a dedicated factory puts them back for the rate-limit tests. And the factory only names a new database; the backend's own start-up creates and migrates it (see [one database per test class](#one-database-per-test-class)). For a site of several frontend applications the manifest would be the text of `FrontendManifestWriter.Create(...)` for every application, each named application's fake site would go into `frontend-built/<name>/`, and the tests would check deep links per application; no sample has such a test host, and the several-application sample is checked in a browser instead.

### The in-memory test server, or a real Kestrel port

Two ways appear in the samples. WorkSite's `WebApplicationFactory<Program>` runs the real pipeline on an in-memory test server, and its clients are made with cookies and redirects off and an https base address, so the test sees every `Set-Cookie` and every redirect and `Secure` cookies are sent back. From [WorkSiteApiFactory.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/WorkSiteApiFactory.cs):

```csharp
    /// <summary>A browser-like client with its own cookie jar.</summary>
    /// <returns>The client.</returns>
    public ApiClient CreateApiClient()
        => new(CreateClient(new WebApplicationFactoryClientOptions
        {
            BaseAddress = BaseAddress,
            HandleCookies = false,
            AllowAutoRedirect = false,
        }));
```

BrixInvaders, in the GameEngine repository, starts the backend's own `Program.CreateApplication(args)` with Kestrel on `http://127.0.0.1:0` (a free port) and an empty content root, and reads the answers with a plain `HttpClient` whose automatic decompression is off, which is what a test of Brotli bodies and byte ranges needs. From [RunningBackend.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/tests/BrixInvaders.Api.Tests/RunningBackend.cs):

```csharp
public sealed class RunningBackend : IAsyncLifetime
{
    private WebApplication _app;
    private DirectoryInfo _contentRoot;

    /// <summary>The client, its base address the backend's.</summary>
    public HttpClient Client { get; private set; }

    /// <summary>The folder the backend serves the game's files from (beside the test assembly).</summary>
    public static string FilesFolder => Path.Combine(AppContext.BaseDirectory, "BrixInvaders.Assets");

    /// <inheritdoc/>
    public async ValueTask InitializeAsync()
    {
        _contentRoot = Directory.CreateTempSubdirectory("brixinvaders-api-tests-");
        _app = Program.CreateApplication(new[]
        {
            "--urls", "http://127.0.0.1:0",
            "--contentRoot", _contentRoot.FullName,
            "--Logging:LogLevel:Default", "Warning",
        });
        await _app.StartAsync(TestContext.Current.CancellationToken);
        Client = new HttpClient(new HttpClientHandler { AutomaticDecompression = System.Net.DecompressionMethods.None })
        {
            BaseAddress = new Uri(_app.Urls.First()),
        };
    }

    /// <inheritdoc/>
    public async ValueTask DisposeAsync()
    {
        Client?.Dispose();
        if (_app != null)
        {
            await _app.StopAsync();
            await _app.DisposeAsync();
        }

        _contentRoot?.Delete(true);
    }
}
```

The test project references the backend project (which copies the asset files beside the test assembly) and the ASP.NET Core framework. From [BrixInvaders.Api.Tests.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/tests/BrixInvaders.Api.Tests/BrixInvaders.Api.Tests.csproj):

```xml
  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
  </ItemGroup>

  <ItemGroup>
    <!--
      The backend, started on a free loopback port as it starts in a normal run (Program.CreateApplication), and,
      through it, the game's files copied beside the test assembly (BrixInvaders.Assets/).
    -->
    <ProjectReference Include="..\..\backend\BrixInvaders.Api\BrixInvaders.Api.csproj" />
  </ItemGroup>
```

| Host | Use it when | Needs |
| --- | --- | --- |
| `WebApplicationFactory<Program>` (in memory) | Most API, security and hub tests; a WebSocket client comes with it | `Program` reachable from the test assembly, `Microsoft.AspNetCore.Mvc.Testing` |
| Kestrel on a free port | The answer must be seen exactly as sent: compression, ranges, conditional requests | A factory method such as `CreateApplication` that builds the app without running it |

Both set logging to `Warning` so test output is not flooded. An empty content root means "no frontend built", and the backend still serves its API and file sources.

### Variants as small factory subclasses

Some tests need the Production environment, the demo account, tight rate limits, no built frontend, or a broken configuration. Each is a different host, so each is a different fixture: the base factory exposes virtual hooks (`EnvironmentName`, `WithFrontendFiles`, `WithValidConfiguration`, `Configure`) and a `Set(key, value)` method, and each variant is a tiny sealed subclass a test class picks with `IClassFixture<...>`. From [ProductionApiFactory.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/ProductionApiFactory.cs) and [EmptyWebRootApiFactory.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/EmptyWebRootApiFactory.cs):

```csharp
/// <summary>A factory in the Production environment with a custom Content-Security-Policy.</summary>
public sealed class ProductionApiFactory : WorkSiteApiFactory
{
    /// <summary>The policy the factory configures.</summary>
    public const string ContentSecurityPolicy = "default-src 'self'; img-src 'self' https://images.example";

    /// <inheritdoc />
    protected override string EnvironmentName => "Production";

    /// <inheritdoc />
    protected override void Configure() => Set("Security:ContentSecurityPolicy", ContentSecurityPolicy);
}
```

```csharp
/// <summary>A factory with no built frontend (no frontend-built/), as before the frontend has been built.</summary>
public sealed class EmptyWebRootApiFactory : WorkSiteApiFactory
{
    /// <inheritdoc />
    protected override bool WithFrontendFiles => false;
}
```

The demo account and tight rate limits are two more subclasses of the same shape (`DemoApiFactory`, `RateLimitedApiFactory`). The base factory adds its own settings with `TryAdd`, so a value a subclass `Set`s wins, and `Set` with `""` clears an inherited one. Configuration keys use `:` in tests and `__` in environment variables; both reach the same settings.

### A client that talks to the API the way the browser does

Tests that sign in, keep the session and call the API should meet the same rules the browser does: cookies sent only to their path, the request marker on state-changing requests, camelCase JSON. `ApiClient` wraps the test server's `HttpClient` and keeps its own cookie jar, honoring each cookie's path and expiry. It reads the request marker from the backend's assembly attribute, so it never types the value, and adds it to POST, PUT and DELETE unless a test says not to. From [ApiClient.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/ApiClient.cs):

```csharp
    /// <summary>The backend's declared request marker, which the frontend sends in X-Requested-With.</summary>
    private static readonly string RequestMarker = WireRequestMarkerAttribute.GetValue(typeof(Program).Assembly);
```

```csharp
    /// <summary>Sends a request with the jar's cookies and stores the cookies of the response.</summary>
    /// <param name="request">The request.</param>
    /// <param name="withRequestedWith">Whether to send X-Requested-With.</param>
    /// <returns>The response.</returns>
    public async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, bool withRequestedWith = false)
    {
        if (withRequestedWith)
        {
            request.Headers.Add(WireRequestMarkerAttribute.HeaderName, RequestMarker);
        }

        var path = request.RequestUri.IsAbsoluteUri ? request.RequestUri.AbsolutePath : "/" + request.RequestUri.OriginalString.TrimStart('/');
        var cookies = _cookies.Where(c => path.StartsWith(c.Value.Path, StringComparison.Ordinal))
            .Select(c => c.Key + "=" + c.Value.Value).ToList();
        if (cookies.Count > 0)
        {
            request.Headers.Add("Cookie", string.Join("; ", cookies));
        }

        var response = await _http.SendAsync(request, TestContext.Current.CancellationToken);
        LastSetCookies = response.Headers.TryGetValues("Set-Cookie", out var values) ? values.ToList() : [];
        foreach (var header in LastSetCookies)
        {
            Store(header);
        }

        return response;
    }
```

Notice why the jar lives in the test: with the handler's own cookie container the test could not see or replace cookies. Keeping it here makes cookie paths testable (the refresh cookie on `/api/auth` must never reach other routes), and `LastSetCookies` lets a test read `HttpOnly`, `Secure`, `SameSite=Strict` and expiry. Bodies are serialized with `JsonSerializerOptions.Web` (camelCase). Several `ApiClient`s in one test are several browsers: a laptop and a phone, a writer and a bystander, an attacker replaying a cookie.

### Test data through the API, with a small vocabulary of helpers

Most endpoint tests need a signed-in user who owns a client, a project and some entries before the request under test. A static class of helpers each sends one real request, asserts it succeeded, and returns the new id; every name defaults to a unique one. From [TestUsers.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/TestUsers.cs):

```csharp
/// <summary>Registers users and creates their data over HTTP.</summary>
public static class TestUsers
{
    /// <summary>The password every test user gets.</summary>
    public const string Password = "correct horse battery";

    /// <summary>A unique username.</summary>
    /// <param name="prefix">The start of the name.</param>
    /// <returns>The username.</returns>
    public static string NewUsername(string prefix = "user") => prefix + "_" + Guid.NewGuid().ToString("N")[..8];

    /// <summary>Registers a new user, leaving the client signed in.</summary>
    /// <param name="client">The client.</param>
    /// <param name="username">The username, or null for a unique one.</param>
    /// <returns>The User body.</returns>
    public static async Task<JsonElement> RegisterAsync(ApiClient client, string username = null)
    {
        username ??= NewUsername();
        var response = await client.PostAsync("/api/auth/register", new
        {
            firstName = "Test",
            lastName = "Person",
            email = username + "@example.com",
            username,
            password = Password,
        });
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        return await ApiClient.JsonAsync(response);
    }
```

`CreateClientAsync`, `CreateProjectAsync` and `CreateEntryAsync` follow the same shape. Notice that the helpers assert `Created` themselves, so a broken create fails at the line that set the data up rather than later in a confusing place. Because every test registers its own user, the tests of one class share one database without seeing each other's rows. Data the assertions depend on is set up in the test, or in a named `SampleAsync` whose doc comment lists the rows; unique defaults are only for data the test does not look at. The data-access tests have the same vocabulary one layer down, through the repositories ([TestData.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Infrastructure/TestData.cs)).

### A fixed server date with a test clock

The backend works out "today" for itself (the current month of a report, the latest work date it accepts, the dashboard's fallback day, the demo account's history), and a test must know that date exactly, whenever the run happens and even if it crosses midnight. The backend registers one `TimeProvider`, and the controllers, the hubs and the demo seed read `GetUtcNow()` from it; none of them reads `DateTime.UtcNow`. The API test project's `TestClock` derives from `TimeProvider`, starts at midday UTC on a fixed `TestClock.Today`, and runs at the wall clock's pace. From [TestClock.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/TestClock.cs):

```csharp
/// <summary>
/// The clock the backend reads "now" from in the tests: the <see cref="TimeProvider"/> the factories
/// put in place of <see cref="TimeProvider.System"/>. It starts at midday UTC on <see cref="Today"/>
/// and runs at the wall clock's pace, so the server's UTC date is <see cref="Today"/> for the whole
/// run (twelve hours before it could change) while the hubs' tickers and timers still see time pass.
/// A test names dates relative to <see cref="Today"/> and gets exactly the server's answer, whenever
/// the run happens and even when it crosses midnight on the wall clock.
/// </summary>
/// <remarks>
/// Only the code that takes a <see cref="TimeProvider"/> reads this clock: the controllers' "today",
/// the hubs and the demo seed. Sign-in does not: access tokens, refresh sessions and cookie expiry
/// stay on the wall clock, because the token handler, the session store and the browser check them against it.
/// </remarks>
public sealed class TestClock : TimeProvider
{
    /// <summary>The server's UTC date in every test host.</summary>
    public static readonly DateOnly Today = new(2026, 12, 16);

    private readonly DateTimeOffset _start = new(Today.ToDateTime(new TimeOnly(12, 0)), TimeSpan.Zero);
    private readonly long _startedAt = TimeProvider.System.GetTimestamp();

    /// <inheritdoc />
    public override DateTimeOffset GetUtcNow() => _start + TimeProvider.System.GetElapsedTime(_startedAt);
}
```

The factory holds one clock (`public TestClock Clock { get; } = new();`) and, in `ConfigureTestServices` (shown above), removes the registered clock and adds its own. `ConfigureTestServices` runs after the application's own registrations, so `RemoveAll<TimeProvider>()` followed by `AddSingleton` leaves the test clock as the only one, and the factory's `Clock` is the same instance the backend reads. Tests then name dates relative to `TestClock.Today`, as in this one from [TimeEntriesEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/TimeEntriesEndpointsTests.cs):

```csharp
    [Fact]
    public async Task post_accepts_twenty_four_hours_and_a_date_one_day_ahead()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var projectId = await TestUsers.CreateProjectAsync(client, await TestUsers.CreateClientAsync(client));
        var tomorrow = TestClock.Today.AddDays(1).ToString("yyyy-MM-dd", CultureInfo.InvariantCulture);

        //Act
        var response = await client.PostAsync("/api/time-entries", new { projectId, workDate = tomorrow, hours = 24m });

        //Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
    }
```

> [!WARNING]
> Never compute an expected date in a test from `DateTime.UtcNow`: the server is not reading that clock, and the two can disagree. Reach for `TestClock.Today` only where the server's own date is part of the answer (a default range, a fallback, a "not in the future" rule); data with fixed dates needs no clock at all. Only code that takes the `TimeProvider` reads the test clock, so a cookie test measures lifetimes from `DateTimeOffset.UtcNow`.

Starting at midday leaves twelve hours before the server's date could change during a run, and running at the wall clock's pace keeps the hubs' tickers and timers moving. The data-access tests have no host and no `TestClock`: there the repositories take "today" as an argument.

## Testing each kind of endpoint

[05 - Endpoint kinds](05-endpoint-kinds.md) catalogs the actions, parameters and answers the platform maps; this section is how the samples prove each kind. Every test below uses the factory, the client and the helpers above.

### The platform's error body, asserted in one helper

Every error answer of a platform backend is the platform's `ApiProblem` (`application/problem+json` with `status`, `code`, `title` and, for validation, `errors` by field), except the empty 401 for "not signed in". Tests should check that shape the same way everywhere, so WorkSite has extension methods: `ShouldBeProblemAsync(status, code)` checks status, content type and body and returns the body, `ErrorFields()` lists the fields in `errors`, sorted, and `ShouldBeEmptyUnauthorizedAsync()` checks the empty 401. From [ProblemAssertions.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/ProblemAssertions.cs):

```csharp
    [CustomAssertion]
    public static async Task<JsonElement> ShouldBeProblemAsync(this HttpResponseMessage response, HttpStatusCode status, string code)
    {
        response.StatusCode.Should().Be(status);
        response.Content.Headers.ContentType?.MediaType.Should().Be("application/problem+json");
        var body = await ApiClient.JsonAsync(response);
        body.GetProperty("status").GetInt32().Should().Be((int)status);
        body.GetProperty("code").GetString().Should().Be(code);
        body.GetProperty("title").GetString().Should().NotBeNullOrWhiteSpace();
        return body;
    }

    /// <summary>The field names in a problem's <c>errors</c>.</summary>
    /// <param name="problem">The body.</param>
    /// <returns>The names, sorted.</returns>
    public static string[] ErrorFields(this JsonElement problem)
        => problem.TryGetProperty("errors", out var errors)
            ? errors.EnumerateObject().Select(p => p.Name).OrderBy(n => n, StringComparer.Ordinal).ToArray()
            : [];
```

Notice `[CustomAssertion]` on the helper that asserts, and the ordinal sort in `ErrorFields()`, which is why validation tests can use `Equal` on the field names. The codes the WorkSite tests see include `validation_failed`, `not_found`, `conflict`, `invalid_credentials`, `missing_request_header`, `forbidden_origin` and `rate_limited`; the field names are camelCase, as on the wire.

### A create action

A POST that creates a record is checked for the status, the `Location` header pointing at the new record's GET address, the exact set of member names, the values as sent, the values the server fills in (defaults, trimmed text, zero totals), and what a missing optional member becomes. From [ClientsEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/ClientsEndpointsTests.cs), with the contact lines of the request body trimmed:

```csharp
    [Fact]
    public async Task post_creates_a_client_and_answers_201_with_the_contract_shape()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);

        //Act
        var response = await client.PostAsync("/api/clients", new
        {
            name = "  Harbor Light  ",
            notes = "Invoices monthly.",
            color = "amber",
        });

        //Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        var body = await ApiClient.JsonAsync(response);
        response.Headers.Location.ToString().Should().Be("/api/clients/" + body.GetProperty("id").GetString());
        body.EnumerateObject().Select(p => p.Name).Should().BeEquivalentTo(
            "id", "name", "contactName", "contactEmail", "notes", "color", "isArchived", "createdAt", "projectCount", "totalHours");
        body.GetProperty("name").GetString().Should().Be("Harbor Light");
        body.GetProperty("color").GetString().Should().Be("amber");
        body.GetProperty("isArchived").GetBoolean().Should().BeFalse();
        body.GetProperty("projectCount").GetInt32().Should().Be(0);
        body.GetProperty("totalHours").GetDecimal().Should().Be(0m);
    }
```

Notice the padded name: the test proves the server trims input. A companion test (`post_treats_missing_optional_text_as_empty_strings`) sends only the required members and asserts that the optional text comes back as `""`.

### Validation and the field list

An action validates its body or query and answers 400 with the error body, whose `errors` names each bad field. Send exactly one bad thing per case where you can (a theory), and several at once where the point is that all are reported; malformed values (a date in the wrong format, text where a number belongs) are validation failures too, not 500s. From [TimeEntriesEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/TimeEntriesEndpointsTests.cs):

```csharp
    [Fact]
    public async Task post_rejects_a_date_two_days_ahead_a_long_description_and_missing_fields()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var projectId = await TestUsers.CreateProjectAsync(client, await TestUsers.CreateClientAsync(client));
        var later = TestClock.Today.AddDays(2).ToString("yyyy-MM-dd", CultureInfo.InvariantCulture);

        //Act
        var future = await client.PostAsync("/api/time-entries",
            new { projectId, workDate = later, hours = 1m, description = new string('d', 501) });
        var empty = await client.PostAsync("/api/time-entries", new { });

        //Assert
        (await future.ShouldBeProblemAsync(HttpStatusCode.BadRequest, "validation_failed"))
            .ErrorFields().Should().Equal("description", "workDate");
        (await empty.ShouldBeProblemAsync(HttpStatusCode.BadRequest, "validation_failed"))
            .ErrorFields().Should().Equal("hours", "projectId", "workDate");
    }

    [Fact]
    public async Task post_rejects_a_malformed_date_or_number_as_validation_failed()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var projectId = await TestUsers.CreateProjectAsync(client, await TestUsers.CreateClientAsync(client));

        //Act
        var badDate = await client.PostAsync("/api/time-entries", new { projectId, workDate = "16/11/2026", hours = 1m });
        var badHours = await client.PostAsync("/api/time-entries", new { projectId, workDate = "2026-11-16", hours = "lots" });

        //Assert
        (await badDate.ShouldBeProblemAsync(HttpStatusCode.BadRequest, "validation_failed")).ErrorFields().Should().Equal("workDate");
        (await badHours.ShouldBeProblemAsync(HttpStatusCode.BadRequest, "validation_failed")).ErrorFields().Should().Equal("hours");
    }
```

Notice `new { }` as a body: it proves the required fields are named. The title is asserted once ("One or more fields are invalid.") and a field's first message only where its wording matters to the user (WorkSite's `FirstError` helper in [AuthEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Auth/AuthEndpointsTests.cs)). A validator can also be tested without a host: GoddessTempleDiscovery's [FieldJournalValidatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/tests/GoddessTempleDiscovery.Journal.Tests/FieldJournalValidatorTests.cs) breaks a valid record one way per test and asserts exactly which field paths are reported, no more and no less:

```csharp
    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("28/11/2026")]
    [InlineData("2026-13-01")]
    [InlineData("2026-02-30")]
    [InlineData("1899-12-31")]
    [InlineData("2026-11-28T00:00")]
    [InlineData(" 2026-11-28")]
    public void a_date_that_is_not_a_real_yyyy_mm_dd_date_is_refused(string date)
    {
        //Arrange
        var record = Records.Small();
        record.Date = date;

        //Assert
        Fields(record).Should().Equal("date");
    }
```

### A malformed or wrong-type request body

A client that sends a form post or broken JSON to a JSON action must still get the standard error body, never an HTML page or an exception: a non-JSON content type answers 415 with `application/problem+json`, and broken JSON answers 400 `validation_failed` with at least one field. From [AuthenticationRequiredTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Security/AuthenticationRequiredTests.cs):

```csharp
    [Fact]
    public async Task a_non_json_body_answers_415_with_the_contract_body()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);

        //Act
        var response = await client.PostRawAsync("/api/clients", "name=x", "application/x-www-form-urlencoded");

        //Assert
        response.StatusCode.Should().Be(HttpStatusCode.UnsupportedMediaType);
        response.Content.Headers.ContentType.MediaType.Should().Be("application/problem+json");
        (await ApiClient.JsonAsync(response)).GetProperty("status").GetInt32().Should().Be(415);
    }
```

Its companion, `malformed_json_answers_400_validation_failed`, posts `{ "name": ` as `application/json` and asserts `validation_failed` with at least one error field.

### Not-found and conflict, for every verb

A record can be missing (an unknown id, one already deleted) or blocked (children still attached), and each verb must answer with the right code. One test per rule acts with GET, PUT and DELETE against the same unknown address; a delete that would orphan rows answers 409 `conflict` whose title tells the user what to do instead; deleting twice answers 204 and then 404. From [ProjectsEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/ProjectsEndpointsTests.cs):

```csharp
    [Fact]
    public async Task get_put_and_delete_answer_404_for_an_unknown_project()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var clientId = await TestUsers.CreateClientAsync(client);
        var unknown = "/api/projects/" + Guid.NewGuid();

        //Act
        var get = await client.GetAsync(unknown);
        var put = await client.PutAsync(unknown, new { clientId, name = "X" });
        var delete = await client.DeleteAsync(unknown);

        //Assert
        await get.ShouldBeProblemAsync(HttpStatusCode.NotFound, "not_found");
        await put.ShouldBeProblemAsync(HttpStatusCode.NotFound, "not_found");
        await delete.ShouldBeProblemAsync(HttpStatusCode.NotFound, "not_found");
    }
```

Its companion, `delete_answers_409_while_time_entries_remain_and_204_otherwise`, asserts the 409 `conflict` body and that its title contains "Archive it instead." Name conflicts are case-insensitive in WorkSite, and the tests send the other case on purpose (`"duplicate co"` against `"Duplicate Co"`).

### Lists: order, filters, paging and totals

A GET that returns a page of a filtered, ordered set with totals over the whole set is tested with a small known set (a loop over days), then a page, the defaults, a filtered set and another filter in one test: the order of the returned keys with `Equal`, the paging numbers, and totals that cover the whole filtered set rather than the page. A theory sends each bad filter and asserts the one field it names. From [TimeEntriesEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/TimeEntriesEndpointsTests.cs):

```csharp
    [Theory]
    [InlineData("pageSize=0", "pageSize")]
    [InlineData("pageSize=101", "pageSize")]
    [InlineData("page=0", "page")]
    [InlineData("from=2026-10-09&to=2026-10-01", "to")]
    [InlineData("from=yesterday", "from")]
    [InlineData("billable=maybe", "billable")]
    [InlineData("clientId=not-a-guid", "clientId")]
    public async Task get_rejects_invalid_filters(string query, string field)
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);

        //Act
        var response = await client.GetAsync("/api/time-entries?" + query);

        //Assert
        (await response.ShouldBeProblemAsync(HttpStatusCode.BadRequest, "validation_failed")).ErrorFields().Should().Equal(field);
    }
```

The paging test itself, `get_pages_filters_and_totals_the_whole_filtered_set`, is in the same file. A filter that names another user's client is not tested here: it belongs to the [user-isolation scenario](#user-isolation-proved-at-both-layers).

### An action that depends on today's date

An answer that depends on "today" (this week, this month, the last fourteen days) is pinned by letting the caller pass the date. WorkSite's dashboard action takes an optional `today` query parameter, which the frontend fills with the browser's local date, and falls back to the server's UTC date read from the registered `TimeProvider`. From [DashboardController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/DashboardController.cs):

```csharp
    /// <summary>The dashboard as seen on <paramref name="today"/>.</summary>
    /// <param name="today">The browser's local date; the server's UTC date when absent.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the dashboard.</returns>
    [HttpGet]
    [ProducesResponseType(typeof(Dashboard), StatusCodes.Status200OK)]
    public async Task<IActionResult> Get([FromQuery] DateOnly? today, CancellationToken cancellationToken)
        => Ok(await _dashboard.GetAsync(CurrentUserId, today ?? DateOnly.FromDateTime(_time.GetUtcNow().UtcDateTime), cancellationToken));
```

A test passes a fixed date and asserts exact figures (`get_returns_the_contract_shape_for_the_given_day` in [DashboardEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/DashboardEndpointsTests.cs)); one more leaves it out and asserts the fallback against `TestClock.Today`:

```csharp
    [Fact]
    public async Task get_without_today_uses_the_servers_utc_date()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);

        //Act
        var body = await ApiClient.JsonAsync(await client.GetAsync("/api/dashboard"));

        //Assert
        body.GetProperty("dailyHours")[13].GetProperty("date").GetString()
            .Should().Be(TestClock.Today.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture));
    }
```

Notice the division of labor: the fixed-date tests carry the arithmetic, and the fallback test only checks which day the server chose. A malformed `today` (`?today=tomorrow`) is a validation failure on the `today` field, not a 500.

### A CSV download

An action that returns a file the browser saves has bytes that are the contract. Assert the media type, the whole `Content-Disposition` value, and the body line by line, with data chosen to hit every escaping rule: a comma inside a description, a double quote, and text a spreadsheet would run as a formula. From [ReportsEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/ReportsEndpointsTests.cs):

```csharp
    [Fact]
    public async Task export_returns_a_csv_attachment_with_the_contract_columns()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await SampleAsync(client);

        //Act
        var response = await client.GetAsync("/api/reports/export.csv?from=2026-10-01&to=2026-11-30");

        //Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        response.Content.Headers.ContentType.MediaType.Should().Be("text/csv");
        response.Content.Headers.ContentDisposition.ToString()
            .Should().Be("attachment; filename=\"worksite-time-2026-10-01-to-2026-11-30.csv\"");
        var csv = await response.Content.ReadAsStringAsync(TestContext.Current.CancellationToken);
        var lines = csv.Split("\r\n");
        lines[0].Should().Be("Date,Client,Project,Hours,Billable,Rate,Amount,Description");
        lines[1].Should().Be("2026-10-30,Report Co,Report work,4.00,Yes,150.00,600.00,\"Design, review\"");
        lines[2].Should().Be("2026-11-02,Report Co,Report work,2.00,No,150.00,,'=SUM(A1)");
        lines[3].Should().Be("2026-11-09,Report Co,Report work,0.50,Yes,150.00,75.00,\"Said \"\"hello\"\"\"");
        lines[4].Should().Be("");
    }
```

Notice `'=SUM(A1)`: a leading `'` keeps a spreadsheet from evaluating text that starts with `=`. The file ends with `\r\n`, so splitting gives an empty last element. A second test, `export_answers_no_store_so_one_users_records_are_never_cached`, pins `Cache-Control: no-store`: the export is one user's records, and the Backend library sets no global no-store on `/api` answers, so the action sets the header itself and the test keeps it there. The zip, PDF and workbook downloads are covered in [tests of generated documents](#tests-of-generated-documents) below.

### Files: whole, by range, compressed, and not modified

A backend that serves files through a declared file source is tested against a running backend on a real Kestrel port with no automatic decompression, so the test sees each answer as sent. From BrixInvaders' [FileSourceServingTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/tests/BrixInvaders.Api.Tests/FileSourceServingTests.cs), a ranged read:

```csharp
    [Fact]
    public async Task An_Ogg_track_is_served_by_range_with_its_Content_Range()
    {
        //Arrange
        var bytes = File.ReadAllBytes(Path.Combine(RunningBackend.FilesFolder, Track));
        using var request = new HttpRequestMessage(HttpMethod.Get, Prefix + Track);
        request.Headers.Range = new RangeHeaderValue(1_000_000, 1_065_535);
        request.Headers.AcceptEncoding.Add(new StringWithQualityHeaderValue("br"));

        //Act
        using var answer = await _backend.Client.SendAsync(request, TestContext.Current.CancellationToken);
        var body = await answer.Content.ReadAsByteArrayAsync(TestContext.Current.CancellationToken);

        //Assert
        answer.StatusCode.Should().Be(HttpStatusCode.PartialContent);
        answer.Content.Headers.ContentType.MediaType.Should().Be("audio/ogg");
        answer.Content.Headers.ContentEncoding.Should().BeEmpty();
        answer.Content.Headers.ContentRange.ToString().Should().Be($"bytes 1000000-1065535/{bytes.Length}");
        answer.Headers.ETag.IsWeak.Should().BeFalse();
        body.Should().Equal(bytes.Skip(1_000_000).Take(65_536));
    }
```

And a conditional request answered from the browser's copy:

```csharp
    [Fact]
    public async Task A_file_the_browser_holds_is_answered_not_modified()
    {
        //Arrange
        var bytes = File.ReadAllBytes(Path.Combine(RunningBackend.FilesFolder, Sheet));
        using var request = new HttpRequestMessage(HttpMethod.Get, Prefix + Sheet);
        request.Headers.IfNoneMatch.Add(new EntityTagHeaderValue(FileSourceFile.ETagFromContent(bytes)));

        //Act
        using var answer = await _backend.Client.SendAsync(request, TestContext.Current.CancellationToken);

        //Assert
        answer.StatusCode.Should().Be(HttpStatusCode.NotModified);
    }
```

Notice that the expected ETag is computed from the file's bytes with the platform's own helper, `FileSourceFile.ETagFromContent`, so the test does not restate the tag format. A compressed answer carries a weak ETag and `Vary: Accept-Encoding`, a range answer is never compressed, a range past the end answers 416 with `bytes */<size>`, and a file the source does not serve answers 404 with `application/problem+json`. A file library can also be tested without any host, against the real files copied beside the tests, as SoundAndPicture's [SoundLibraryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/tests/SoundAndPicture.Assets.Tests/SoundLibraryTests.cs) does:

```csharp
    [Fact]
    public void GetEffect_and_GetTrack_answer_null_for_a_name_that_is_not_a_sound_of_their_set()
    {
        //Arrange
        string[] names = { "no-such-sound.flac", "SOUND-FILES.txt", "music.ogg", "../tracks/music.ogg", null };

        //Act
        bool any = false;
        foreach (string name in names) any |= Library.GetEffect(name) != null;
        any |= Library.GetTrack("hit.flac") != null;

        //Assert
        any.Should().BeFalse();
    }
```

Include path-like and wrong-set names among the refused ones, and test that an entity tag is stable for the same bytes and differs between files. [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) is where file sources are built.

### Serving the built frontend, and the API before it is built

Against the factory's fake built frontend, page routes answer `text/html` with the `index.html`, `/app.wasm` answers `application/wasm`, a missing asset is a real 404 (not the application's `index.html`), and unknown `/api` routes answer the `not_found` error body rather than HTML. From [StaticFilesTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hosting/StaticFilesTests.cs):

```csharp
    [Theory]
    [InlineData("/api/no-such-route")]
    [InlineData("/api")]
    [InlineData("/api/clients/not-a-guid")]
    [InlineData("/api/app/clients")]
    [InlineData("/api/reports/export.pdf")]
    public async Task unknown_api_routes_are_404_with_the_contract_body(string path)
    {
        //Arrange
        using var client = _factory.CreateApiClient();

        //Act
        var response = await client.GetAsync(path);

        //Assert
        var problem = await response.ShouldBeProblemAsync(HttpStatusCode.NotFound, "not_found");
        problem.GetRawText().Should().NotContain("<html");
    }
```

A route whose id does not match its constraint (`/api/clients/not-a-guid`) is an unknown route too, answered with the same body. The empty-web-root factory proves the other half, that a developer running the backend from a fresh clone (or the tests on a machine with no Rust) gets a working API and app routes that do not pretend to be a page. From [EmptyWebRootTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hosting/EmptyWebRootTests.cs):

```csharp
    [Fact]
    public async Task the_api_works_before_the_frontend_is_built()
    {
        //Arrange
        using var client = _factory.CreateApiClient();

        //Act
        var health = await client.GetAsync("/api/health");
        await TestUsers.RegisterAsync(client);
        var clients = await client.GetAsync("/api/clients");

        //Assert
        health.StatusCode.Should().Be(HttpStatusCode.OK);
        clients.StatusCode.Should().Be(HttpStatusCode.OK);
    }
```

### Start-up that refuses a broken configuration

A deployment without its database setting must fail at once with the variable's name, not later with a connection error. A factory subclass that skips the database and clears the required settings is started inside the test, which searches the failure's full text for the sentences the settings check writes. From [ConfigurationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hosting/ConfigurationTests.cs):

```csharp
    [Fact]
    public async Task startup_fails_clearly_without_a_connection_string_or_signing_key()
    {
        //Act
        var message = await StartupFailureAsync(new Dictionary<string, string>());

        //Assert
        message.Should().Contain("ConnectionStrings__WorkSite is required");
        message.Should().Contain("Jwt__SigningKey is required");
    }
```

```csharp
    /// <summary>Starts the application with exactly these settings and returns the failure text.</summary>
    private static async Task<string> StartupFailureAsync(IReadOnlyDictionary<string, string> settings)
    {
        await using var factory = new MisconfiguredApiFactory(settings);
        await factory.InitializeAsync();
        Action start = () => factory.CreateClient();

        var failure = start.Should().Throw<Exception>().Which;
        return failure.ToString();
    }
```

Notice that the expected sentences use the `__` form an operator sets in an environment variable, and that `failure.ToString()` includes inner exceptions, where the host's start-up error ends up. The settings are checked before the database is touched, so these tests need no PostgreSQL at all.

## Security tests

[11 - Security and sign-in](11-security-and-sign-in.md) builds the rules; these tests prove each one through the real pipeline.

### An empty 401 on every protected route

Every action that needs a session must refuse a visitor the same way, and a new action must not be forgotten. One theory carries one `[InlineData(method, path)]` per protected route, with a placeholder id where the route has one, an empty JSON body for POST and PUT, and the request marker sent (so the 401 is about the session, not the marker). From [AuthenticationRequiredTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Security/AuthenticationRequiredTests.cs), with most rows trimmed:

```csharp
public class AuthenticationRequiredTests : IClassFixture<ApiFactory>
{
    private const string AnyId = "01234567-89ab-cdef-0123-456789abcdef";

    private readonly ApiFactory _factory;

    public AuthenticationRequiredTests(ApiFactory factory)
    {
        _factory = factory;
    }

    [Theory]
    [InlineData("GET", "/api/auth/me")]
    [InlineData("PUT", "/api/auth/profile")]
    [InlineData("POST", "/api/auth/change-password")]
    [InlineData("GET", "/api/clients")]
    [InlineData("POST", "/api/clients")]
    [InlineData("GET", "/api/clients/" + AnyId)]
    [InlineData("PUT", "/api/clients/" + AnyId)]
    [InlineData("DELETE", "/api/clients/" + AnyId)]
    [InlineData("GET", "/api/dashboard")]
    [InlineData("GET", "/api/reports/summary")]
    [InlineData("GET", "/api/reports/export.csv")]
    public async Task authenticated_routes_answer_an_empty_401_when_signed_out(string method, string path)
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        var request = new HttpRequestMessage(new HttpMethod(method), path);
        if (method is "POST" or "PUT")
        {
            request.Content = new StringContent("{}", Encoding.UTF8, "application/json");
        }

        //Act
        var response = await client.SendAsync(request, withRequestedWith: true);

        //Assert
        await response.ShouldBeEmptyUnauthorizedAsync();
    }
```

Notice the empty body: the platform answers a missing session without the error body, which the frontend's session refresh relies on. The list is kept by hand; the build-program test that maps the real backend's controllers changes whenever a controller is added, which is the reminder to add its routes here.

### Sign-in cookies: path, flags and lifetime

The session lives in cookies the page cannot read, and their attributes are the security: `HttpOnly`, `Secure`, `SameSite=Strict`, the narrowest path, the right lifetime, and expiry on sign-out. The browser-like client records the last response's `Set-Cookie` headers, one helper picks a cookie's header and another reads its `expires=` into a `TimeSpan` from now. From [AuthCookieTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Auth/AuthCookieTests.cs):

```csharp
    [Fact]
    public async Task sign_in_sets_an_http_only_secure_strict_access_cookie_on_the_api_path()
    {
        //Arrange
        using var client = _factory.CreateApiClient();

        //Act
        await TestUsers.RegisterAsync(client);

        //Assert
        var access = Header(client, "ws_access");
        access.Should().Contain("path=/api;");
        access.Should().Contain("httponly");
        access.Should().Contain("secure");
        access.Should().Contain("samesite=strict");
        ExpiresIn(access).Should().BeCloseTo(TimeSpan.FromMinutes(15), TimeSpan.FromMinutes(1));
    }
```

```csharp
    private static string Header(ApiClient client, string name)
        => client.LastSetCookies.Single(h => h.StartsWith(name + "=", StringComparison.Ordinal)).ToLowerInvariant() + ";";

    private static TimeSpan ExpiresIn(string header)
    {
        var part = header.Split(';').Select(p => p.Trim()).Single(p => p.StartsWith("expires=", StringComparison.Ordinal));
        return DateTimeOffset.Parse(part.Substring(8)) - DateTimeOffset.UtcNow;
    }
```

Notice the `";"` the helper appends after lower-casing: `Contain("path=/api;")` then cannot match `path=/api/auth`. The lifetime is measured from `DateTimeOffset.UtcNow`, not from the test clock, because cookie expiry stays on the wall clock the browser checks it against. A logout test asserts that both cookies come back expired on their own paths.

### A failed sign-in that gives nothing away

A wrong password and an unknown user must look the same from outside, or an attacker can list the accounts. From [AuthEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Auth/AuthEndpointsTests.cs):

```csharp
    [Fact]
    public async Task login_with_a_wrong_password_or_unknown_user_gives_the_same_401()
    {
        //Arrange
        using var registration = _factory.CreateApiClient();
        var user = await TestUsers.RegisterAsync(registration);
        using var client = _factory.CreateApiClient();

        //Act
        var wrongPassword = await client.PostAsync("/api/auth/login",
            new { identifier = user.GetProperty("username").GetString(), password = "wrong password" });
        var unknownUser = await client.PostAsync("/api/auth/login",
            new { identifier = TestUsers.NewUsername("nobody"), password = TestUsers.Password });

        //Assert
        var first = await wrongPassword.ShouldBeProblemAsync(HttpStatusCode.Unauthorized, "invalid_credentials");
        var second = await unknownUser.ShouldBeProblemAsync(HttpStatusCode.Unauthorized, "invalid_credentials");
        first.GetProperty("title").GetString().Should().Be("The username or password is incorrect.");
        second.GetProperty("title").GetString().Should().Be(first.GetProperty("title").GetString());
        first.TryGetProperty("errors", out _).Should().BeFalse();
        client.Cookie("ws_access").Should().BeNull();
    }
```

### Session revocation and refresh-token rotation

Sessions can be ended (logout, a password change) and refresh tokens rotate; a replayed old token must end the whole session. Each `ApiClient` is one browser, and copying a cookie from one to another with `Cookie` and `SetCookie` plays a second device or an attacker. From [RefreshTokenTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Auth/RefreshTokenTests.cs):

```csharp
    [Fact]
    public async Task reusing_a_replaced_refresh_token_revokes_the_whole_session()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var stolen = client.Cookie("ws_refresh");
        (await client.PostAsync("/api/auth/refresh")).StatusCode.Should().Be(HttpStatusCode.OK);
        using var attacker = _factory.CreateApiClient();
        attacker.SetCookie("ws_refresh", stolen, "/api/auth");

        //Act
        var reuse = await attacker.PostAsync("/api/auth/refresh");

        //Assert
        await reuse.ShouldBeEmptyUnauthorizedAsync();
        await (await client.GetAsync("/api/auth/me")).ShouldBeEmptyUnauthorizedAsync();
        await (await client.PostAsync("/api/auth/refresh")).ShouldBeEmptyUnauthorizedAsync();
    }
```

Notice that the victim's own session ends too: once the stolen token is replayed, `/api/auth/me` and `/api/auth/refresh` answer an empty 401 for everyone holding it. `change_password_keeps_this_session_and_revokes_every_other_one` in [AuthEndpointsTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Auth/AuthEndpointsTests.cs) plays a laptop and a phone the same way.

### Tokens and passwords that never leave the server

Leaks are tested directly. The factory exposes its database's connection string, so a test can query the table behind the API and prove the refresh token in the cookie is not stored (only its hash is), from [AuthCookieTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Auth/AuthCookieTests.cs):

```csharp
    [Fact]
    public async Task the_refresh_cookie_is_not_a_stored_value()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var token = client.Cookie("ws_refresh");

        //Act
        await using var connection = new PgSqlConnection(_factory.ConnectionString);
        var stored = await connection.ExecuteScalarAsync<long>(
            "SELECT count(*) FROM sessions WHERE encode(refresh_token_hash, 'escape') LIKE '%' || @token || '%'",
            new { token }, cancellationToken: TestContext.Current.CancellationToken);

        //Assert
        stored.Should().Be(0);
    }
```

Other tests read a response as raw text and assert the secret is absent; the demo-account test checks that `/api/meta` offers the demo account without its password anywhere in the response (`text.Should().NotContain(DemoApiFactory.Password)`).

### The request marker

State-changing API requests must carry the backend's declared request marker in `X-Requested-With`. A theory sends every state-changing verb (POST, PUT, DELETE and PATCH) without the marker and expects 400 `missing_request_header` with no `errors` member; other facts read the declared value, send a wrong value, prove a refused request changed nothing, and show that a GET and a page address outside `/api` need no marker. From [RequestedWithTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Security/RequestedWithTests.cs):

```csharp
    [Fact]
    public void the_demanded_value_is_the_marker_the_backend_declares_for_its_frontend()
    {
        //Act
        var declared = WireRequestMarkerAttribute.GetValue(typeof(Program).Assembly);

        //Assert
        declared.Should().Be("WorkSite");
        WireRequestMarkerAttribute.HeaderName.Should().Be("X-Requested-With");
    }

    [Fact]
    public async Task a_refused_request_changes_nothing()
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);

        //Act
        await client.PostAsync("/api/clients", new { name = "Sneaky", color = "red" }, withRequestedWith: false);

        //Assert
        (await ApiClient.JsonAsync(await client.GetAsync("/api/clients"))).GetArrayLength().Should().Be(0);
    }
```

A wrong value (`XMLHttpRequest`) is refused like a missing one, with the same code. Notice that the test reads the declared value from the backend's assembly, so renaming the marker in one place cannot leave the tests behind.

### Rate limits

Sign-in, register and refresh are rate limited, and a test must reach the limit quickly and prove other routes are not limited. A factory subclass, [RateLimitedApiFactory.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/RateLimitedApiFactory.cs), sets a tiny limit through configuration (three requests a minute on each of the three routes), where the standard factory sets it very high. The test spends the allowance, then asserts 429 with code `rate_limited`, no `errors` member, and a `Retry-After` header. From [RateLimitingTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Security/RateLimitingTests.cs):

```csharp
    [Theory]
    [InlineData("/api/auth/login")]
    [InlineData("/api/auth/register")]
    [InlineData("/api/auth/refresh")]
    public async Task requests_over_the_limit_answer_429_with_the_contract_body(string path)
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        for (var i = 0; i < RateLimitedApiFactory.PermitLimit; i++)
        {
            var allowed = await client.PostAsync(path, new { });
            allowed.StatusCode.Should().NotBe(HttpStatusCode.TooManyRequests);
        }

        //Act
        var response = await client.PostAsync(path, new { });

        //Assert
        var problem = await response.ShouldBeProblemAsync(HttpStatusCode.TooManyRequests, "rate_limited");
        problem.TryGetProperty("errors", out _).Should().BeFalse();
        response.Headers.RetryAfter.Should().NotBeNull();
    }
```

The limit is per route and window, and the class shares one factory: each theory case uses a different route, so the cases do not spend each other's allowance.

### Security headers on every kind of response

The security headers must be on API answers, error answers, the page and static files alike, and HSTS only in Production. A theory over an API route, a protected route, an unknown API route, the root page, an app route, a static file and a missing file asserts each header. From [SecurityHeadersTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Security/SecurityHeadersTests.cs):

```csharp
    private const string DefaultPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; " +
        "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'";
```

```csharp
    [Theory]
    [InlineData("/api/health")]
    [InlineData("/api/auth/me")]
    [InlineData("/api/no-such-route")]
    [InlineData("/")]
    [InlineData("/app/time")]
    [InlineData("/styles.css")]
    [InlineData("/missing.png")]
    public async Task every_response_carries_the_security_headers(string path)
    {
        //Arrange
        using var client = _factory.CreateApiClient();

        //Act
        var response = await client.GetAsync(path);

        //Assert
        Header(response, "X-Content-Type-Options").Should().Be("nosniff");
        Header(response, "X-Frame-Options").Should().Be("DENY");
        Header(response, "Referrer-Policy").Should().Be("no-referrer");
        Header(response, "Content-Security-Policy").Should().Be(DefaultPolicy);
    }
```

Notice the missing file and the unknown API route in the theory: a 404 must carry the headers as well. The policy is WorkSite's own, handed to the platform's options from its `appsettings.json`; it allows `'wasm-unsafe-eval'`, which lets the browser compile the WebAssembly, and forbids inline styles. The Production factory proves HSTS is sent, but only for a real-looking host name, because HSTS is never sent for localhost (`production_sends_hsts_on_https` in [ProductionHeadersTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Security/ProductionHeadersTests.cs)), and that a configured policy replaces the default.

## Hub tests over a real connection

[06 - Live updates with SignalR](06-live-updates-with-signalr.md) declares the hubs; these tests go through the real pipeline (the Origin check, cookie authentication, the hub) exactly as a browser connects, without referencing a SignalR client package.

### A WebSocket test connection with no client package

`HubTestConnection` opens the test server's WebSocket client with an `Origin` header and the signed-in client's cookies for the hub's path, sends the JSON protocol handshake, and runs a read loop that splits frames on the record separator (`\u001e`) and dispatches by message type: invocations to a channel per message name, stream items to a list per stream, completions to a waiting task. Its test API is `InvokeAsync`, `NextAsync(name, timeout)`, `StaysSilentAsync`, `StartStreamAsync`, `ItemsOf`, `CompletionOfAsync` and `CancelStreamAsync`. From [HubTestConnection.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/HubTestConnection.cs):

```csharp
    public static async Task<HubTestConnection> ConnectAsync(WorkSiteApiFactory factory, string path, ApiClient signedInAs = null,
        string origin = "https://localhost")
    {
        var client = factory.Server.CreateWebSocketClient();
        var cookies = signedInAs?.CookieHeader(path);
        client.ConfigureRequest = request =>
        {
            if (origin != null)
            {
                request.Headers.Origin = origin;
            }

            if (cookies != null)
            {
                request.Headers.Cookie = cookies;
            }
        };
        var socket = await client.ConnectAsync(new Uri("wss://localhost" + path), TestContext.Current.CancellationToken);
        var connection = new HubTestConnection(socket);
        try
        {
            await connection.SendTextAsync("{\"protocol\":\"json\",\"version\":1}");
            var answer = await connection._handshake.Task.WaitAsync(TimeSpan.FromSeconds(15), TestContext.Current.CancellationToken);
            if (answer.TryGetProperty("error", out var error))
            {
                throw new HubTestException(error.GetString());
            }
        }
        catch
        {
            await connection.DisposeAsync();
            throw;
        }

        return connection;
    }
```

A test with two tabs of one user, one invocation and two pushed messages, from [TimerHubTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/TimerHubTests.cs):

```csharp
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var projectId = await NewProjectAsync(client, "Site build");
        await using var firstTab = await HubTestConnection.ConnectAsync(_factory, "/api/hubs/timer", client);
        await using var secondTab = await HubTestConnection.ConnectAsync(_factory, "/api/hubs/timer", client);

        //Act
        var state = await firstTab.InvokeAsync("Start", projectId, "  Laying foundations  ");
        var seenElsewhere = await secondTab.NextAsync("TimerChanged", TimeSpan.FromSeconds(5));
        var tick = await secondTab.NextAsync("Tick", TimeSpan.FromSeconds(5));
```

And a streamed method, then its items, from [ReportProgressHubTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/ReportProgressHubTests.cs):

```csharp
        //Act
        var stream = await connection.StartStreamAsync("Generate", "2026-11-01", "2026-11-30");
        await connection.CompletionOfAsync(stream);

        //Assert
        var items = connection.ItemsOf(stream);
        items.Select(i => i.GetProperty("percent").GetInt32()).Should().Equal(10, 20, 30, 40, 50, 60, 70, 80, 90, 100);
```

Message arguments are checked as JSON (`GetProperty("isRunning")`), which pins the camelCase names and the enum representation the frontend receives. SignalR answers the handshake before it adds the connection to the hub's connections, so a broadcast sent at that moment may miss it; a hub method called after `ConnectAsync` returns is always handled after the adding.

### The hubs' Origin and sign-in rules

Requests below `/api/hubs` from another origin are refused (a browser does not apply the same-origin policy to WebSockets), and signed-in hubs refuse visitors and ended sessions. The negotiate call (`POST <hub>/negotiate?negotiateVersion=1`) is an ordinary HTTP request, so most cases are theory rows checked with `ShouldBeProblemAsync`. From [HubOriginTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/HubOriginTests.cs):

```csharp
    [Theory]
    [InlineData("/api/hubs/clock", "https://evil.example")]
    [InlineData("/api/hubs/clock", "http://localhost")]
    [InlineData("/api/hubs/clock", "https://localhost:444")]
    [InlineData("/api/hubs/clock", null)]
    [InlineData("/api/hubs/timer", "https://evil.example")]
    [InlineData("/api/hubs/timer", null)]
    [InlineData("/api/hubs/session", "null")]
    public async Task every_hub_refuses_a_connection_that_does_not_come_from_the_site(string hubPath, string origin)
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);

        //Act
        var response = await client.SendAsync(Negotiate(hubPath, origin), withRequestedWith: true);

        //Assert
        await ProblemAssertions.ShouldBeProblemAsync(response, HttpStatusCode.Forbidden, "forbidden_origin");
    }
```

Notice the rows: a different scheme, a different port, no Origin at all and the literal `"null"` origin are all refused. The negotiate call needs the request marker too. A signed-in hub answers a visitor's negotiate with an empty 401, like the REST API, and `a_signed_in_hub_stops_accepting_a_session_that_has_signed_out` in [HubAuthenticationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/HubAuthenticationTests.cs) replays a signed-out session's cookies on a fresh client to prove the hub checks that the session is still live, not only that the token is well formed. A refused WebSocket handshake surfaces from the test server's WebSocket client as an `InvalidOperationException`, and the test asserts that type.

### A hub refusal as the sentence the user will see

A hub method refuses bad input with a `HubException` whose message the frontend shows as it is. The test connection strips SignalR's "An unexpected error occurred invoking ..." wrapper the same way the frontend's client does, so the test sees what the user sees. From [EstimatorHubTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/EstimatorHubTests.cs):

```csharp
    [Theory]
    [InlineData(0, 100, "Hours must be more than 0 and at most 24.")]
    [InlineData(24.5, 100, "Hours must be more than 0 and at most 24.")]
    [InlineData(8, -1, "The rate must be between 0 and 10,000.")]
    [InlineData(8, 10001, "The rate must be between 0 and 10,000.")]
    public async Task Estimate_answers_out_of_range_input_with_a_sentence_fit_to_show(double hours, double rate, string expected)
    {
        //Arrange
        await using var connection = await HubTestConnection.ConnectAsync(_factory, "/api/hubs/estimator");

        //Act
        Func<Task> act = () => connection.InvokeAsync("Estimate", hours, rate);

        //Assert
        (await act.Should().ThrowAsync<HubTestException>()).Which.Message.Should().Be(expected);
    }
```

```csharp
    /// <summary>
    /// SignalR wraps a <c>HubException</c>'s message as "An unexpected error occurred invoking
    /// 'X' on the server. HubException: the message". The frontend's SignalR client keeps what
    /// follows the marker, and so does this.
    /// </summary>
    internal static string Sentence(string error)
    {
        const string marker = " HubException: ";
        var at = error == null ? -1 : error.IndexOf(marker, StringComparison.Ordinal);
        return at < 0 ? error : error.Substring(at + marker.Length).Trim();
    }
```

The same sentence is tested from the page's side, natively, with the shared crate's [fake hub](#hub-handling-with-the-fake-hub).

### Announcements that reach only their owner

Changes made over REST are pushed to the user's open pages; another user and a refused change must hear nothing. Connect with the user's cookies, act over REST with the same client, and wait for the next message by name with a timeout; for the negative cases `StaysSilentAsync(name, period)` returns true when no such message arrives. From [ChangesHubTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/ChangesHubTests.cs):

```csharp
    [Fact]
    public async Task one_users_changes_are_not_announced_to_another_user()
    {
        //Arrange
        using var writer = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(writer);
        using var bystander = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(bystander);
        await using var connection = await HubTestConnection.ConnectAsync(_factory, "/api/hubs/changes", bystander);

        //Act
        await TestUsers.CreateClientAsync(writer);

        //Assert
        (await connection.StaysSilentAsync("Changed", TimeSpan.FromSeconds(1.5))).Should().BeTrue();
    }
```

A silence test costs its whole period every run, so keep the period short and the number of such tests small.

### Sending from the server side, and resending until heard

A message normally sent by a background ticker on its own schedule is sent by the test through the typed `IHubContext<THub, TClient>` from the factory's `Services`, with values from the same public static builder the ticker uses. From [ProjectFeedHubTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/ProjectFeedHubTests.cs):

```csharp
    private Task SendAsync(string projectId, string projectName)
    {
        var hub = _factory.Services.GetRequiredService<IHubContext<ProjectFeedHub, IProjectFeedClient>>();
        var id = Guid.Parse(projectId);
        return hub.Clients.Group(ProjectFeedGroups.GroupOf(id))
            .Activity(ProjectFeedTicker.Invent(id, projectName, new Random(3), new DateTimeOffset(2026, 11, 18, 10, 0, 0, TimeSpan.Zero)));
    }
```

That test needs no resend, because its connection calls `Join` first and a hub method call made after the handshake is always handled after the connection was added. For an all-clients send to a hub with no such method, `NotificationsHubTests` repeats the send until its connection hears it, passing over the ticker's own messages ([NotificationsHubTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/NotificationsHubTests.cs)).

### A hub's bookkeeping, without a connection

A hub that keeps state about connections (who is in which session, who listens to which group) has rules that are easier to prove on the plain class than through sockets. The helper classes are public and need nothing from SignalR, and these facts sit in the same test class as the connection tests of that hub. `OfSession_and_OfUserExcept_pick_the_right_connections` in [SessionHubTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/SessionHubTests.cs) feeds `SessionConnections` connection ids and Guids for a laptop, a phone and a stranger and asserts which connections each question picks; `ProjectFeedGroups` is tested the same way.

## Throw-away database servers through CodeBrix.Docker

The data-access and API tests run against a real PostgreSQL server that the test run starts and removes itself, through [CodeBrix.Docker](../libraries/CodeBrix.Docker.md), with nothing to set up on the machine but Docker. A Redis server for cache tests is started the same way. The recipes are in [BLUEPRINTS-Testing-DatabaseContainers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DatabaseContainers.md); [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) is where the repositories and the migrator under test are built.

```mermaid
flowchart LR
  Run[Test run] --> Lazy[Lazy start, once per run]
  Lazy --> Ping{Docker answers?}
  Ping -- no --> Fail[Every database test fails with the fix]
  Ping -- yes --> Pg[PostgreSQL container, free port]
  Pg --> DbA[Database for test class A]
  Pg --> DbB[Database for test class B]
  Run --> End[Assembly fixture removes the container]
```

### The throw-away PostgreSQL server

**Docker present, or a failure that says what to do.** `DockerClient.Create()` resolves the daemon's endpoint, and `client.System.PingAsync` returns false when nothing answers (it never throws for a Docker-side or transport problem). Either failure becomes one `InvalidOperationException` that names the image, the library and the remedy. The start is wrapped in a `Lazy<Task<string>>`, so every test that asks for the server gets the same task, and the same failure. From [PostgresServer.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Infrastructure/PostgresServer.cs) of the data-access tests:

```csharp
    private static readonly Lazy<Task<string>> Started = new(() => Task.Run(StartAsync), LazyThreadSafetyMode.ExecutionAndPublication);
    private static readonly object StopLock = new();
    private static string _containerId;
    private static bool _stopped;

    /// <summary>A connection string for the server's maintenance database; starts the container on first use.</summary>
    /// <returns>The connection string.</returns>
    public static Task<string> GetServerConnectionStringAsync() => Started.Value;
```

```csharp
    private static async Task<string> StartAsync()
    {
        using var cts = new CancellationTokenSource(TimeSpan.FromMinutes(5));
        var cancellationToken = cts.Token;

        DockerClient client;
        try
        {
            client = DockerClient.Create();
        }
        catch (Exception e)
        {
            throw DockerNotAvailable(e.Message, e);
        }

        using (client)
        {
            if (!await client.System.PingAsync(cancellationToken))
            {
                throw DockerNotAvailable($"the daemon at '{client.Endpoint}' did not answer", null);
            }
```

Notice `client.Endpoint` in the message, which tells the developer which daemon did not answer, and the five-minute token of its own, so a hung daemon or a slow pull fails the run instead of hanging it. `Task.Run(StartAsync)` inside the `Lazy` keeps the start off whatever synchronization context first asked for it.

**The image, pulled only when missing.** `client.Images.InspectAsync(image)` succeeds when the image is local and throws `DockerImageNotFoundException` when it is not; only then is it pulled:

```csharp
            await RemoveOrphansAsync(client, cancellationToken);
            try
            {
                await client.Images.InspectAsync(Image, cancellationToken);
            }
            catch (DockerImageNotFoundException)
            {
                await client.Images.PullAsync(Image, progress: null, cancellationToken);
            }
```

> [!IMPORTANT]
> `Containers.CreateAsync` never pulls: it throws `DockerImageNotFoundException` for an image that is not local (CodeBrix.Docker AGENT-README, LIFECYCLE). Pull first, as above. The image reference is one constant pinned to a PostgreSQL major version, the same one the Compose `db` service uses, so the tests run against the server the deployment runs.

**A container nothing else can collide with.** A `ContainerSpec` carries the image; a unique name (process id plus a GUID, cut to 48 characters); a `Command` that overrides the server's settings for speed and many connections; `Env` with a random password; `Labels` naming the run, project, process and machine; one `PortBinding` publishing 5432 on a free local port; and a `HealthcheckSpec` running `pg_isready` over TCP every second. `CreateAsync` returns the id, which is stored for clean-up before the container starts:

```csharp
            var password = Guid.NewGuid().ToString("N");
            var hostPort = FreeTcpPort();
            var id = await client.Containers.CreateAsync(new ContainerSpec
            {
                Image = Image,
                Name = $"worksite-tests-{Environment.ProcessId}-{Guid.NewGuid():N}"[..48],
                Command = ["postgres", "-c", "max_connections=300", "-c", "fsync=off", "-c", "synchronous_commit=off"],
                Env = { "POSTGRES_PASSWORD=" + password },
                Labels =
                {
                    [RunLabel] = "1",
                    [ProjectLabel] = ProjectName,
                    [PidLabel] = Environment.ProcessId.ToString(),
                    [HostLabel] = Environment.MachineName,
                },
                PortBindings = { new PortBinding(5432, hostPort) },
                Healthcheck = new HealthcheckSpec
                {
                    //Over TCP: the image's first-start init server listens on the Unix socket only.
                    Test = ["CMD-SHELL", "pg_isready -h 127.0.0.1 -p 5432 -U postgres"],
                    Interval = TimeSpan.FromSeconds(1),
                    Timeout = TimeSpan.FromSeconds(5),
                    Retries = 120,
                },
            }, cancellationToken);
            lock (StopLock)
            {
                _containerId = id;
            }

            AppDomain.CurrentDomain.ProcessExit += (_, _) => Stop();
            await client.Containers.StartAsync(id, cancellationToken);
```

The free port is found by binding port 0 on loopback and closing the listener (`FreeTcpPort`). Notice the trade in `Command`: `fsync=off` and `synchronous_commit=off` give up durability for speed, which is right for a server that is thrown away and never for real data, and `max_connections=300` covers every test class having its own database and its own pool. The health check goes over TCP on purpose, because during its first start the image runs an init server on the Unix socket only and a socket check would report healthy too early. A `PortBinding` with a host port publishes the port; without one it is only exposed. The test container is separate from the Compose database, so the tests never touch the developer's data.

**Healthy, then connectable.** `client.Diagnostics.WaitForHealthyAsync(id, timeout, token)` polls the container's health state; on failure the container's last 40 log lines go into the exception. Then an unpooled connection is opened in a loop until it works, because healthy means `pg_isready` answered and a real open proves the password and the database:

```csharp
            await client.Containers.StartAsync(id, cancellationToken);
            try
            {
                await client.Diagnostics.WaitForHealthyAsync(id, TimeSpan.FromMinutes(2), cancellationToken);
            }
            catch (Exception e)
            {
                var logs = await client.Containers.GetLogsAsync(id, tail: 40, cancellationToken: cancellationToken);
                throw new InvalidOperationException(
                    $"The PostgreSQL test container did not become healthy: {e.Message}{Environment.NewLine}{logs.Combined}", e);
            }

            var connectionString =
                $"Host=127.0.0.1;Port={hostPort};Username=postgres;Password={password};Database=postgres;" +
                "SSL Mode=Disable;Timeout=30;Command Timeout=60";
            await WaitUntilConnectableAsync(connectionString, cancellationToken);
            return connectionString;
        }
```

`WaitForHealthyAsync` fails fast, not only on timeout: it throws at once when the container has no health check or has stopped running. `;Pooling=false` on the probe keeps failed attempts out of the pool the tests will use, and the `when (DateTime.UtcNow < deadline)` filter lets the last failure propagate with its own exception once the minute is up.

**Removed when the run ends, and orphans from crashed runs.** Three layers make sure no container is left running, after a normal end, after Ctrl+C, and after a run that was killed. An xUnit v3 assembly fixture calls `PostgresServer.Stop()` when the run ends and starts nothing; `AppDomain.ProcessExit` calls the same `Stop()`, which is safe to call twice; and on the next start, containers carrying this project's labels are removed when their labels name this machine and a process id that has ended. From [TestAssemblySetup.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Infrastructure/TestAssemblySetup.cs), [PostgresServerLifetime.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Infrastructure/PostgresServerLifetime.cs) and `PostgresServer.cs`:

```csharp
using WorkSite.DataAccess.Tests.Infrastructure;
using Xunit;

[assembly: AssemblyFixture(typeof(PostgresServerLifetime))]
```

```csharp
/// <summary>Assembly fixture that removes the PostgreSQL test container when the run ends. Starts nothing.</summary>
public sealed class PostgresServerLifetime : IAsyncDisposable
{
    /// <inheritdoc />
    public ValueTask DisposeAsync()
    {
        PostgresServer.Stop();
        return ValueTask.CompletedTask;
    }
}
```

```csharp
    /// <summary>Removes test containers left behind by earlier runs whose process has gone.</summary>
    private static async Task RemoveOrphansAsync(DockerClient client, CancellationToken cancellationToken)
    {
        var containers = await client.Containers.ListAsync(all: true,
            new Dictionary<string, string> { [RunLabel] = "1", [ProjectLabel] = ProjectName }, cancellationToken);
        foreach (var container in containers)
        {
            if (container.Labels == null
                || !container.Labels.TryGetValue(HostLabel, out var host) || host != Environment.MachineName
                || !container.Labels.TryGetValue(PidLabel, out var pidText) || !int.TryParse(pidText, out var pid)
                || IsProcessAlive(pid))
            {
                continue;
            }

            await client.Containers.RemoveAsync(container.Id, force: true, removeVolumes: true, cancellationToken);
        }
    }
```

Notice the machine-name and process-id checks: they are what make two test runs side by side safe, since neither removes the other's live container. `ListAsync(all: true, ...)` includes stopped containers, where the default lists running ones only. `Stop()` is synchronous (`GetAwaiter().GetResult()`) because `ProcessExit` handlers cannot await, and it does nothing when the container never started, so a run in which no test asked for the server removes nothing. The databases inside the container are never dropped one by one: removing the container with `removeVolumes: true` removes them all. The API tests carry the same three files with a project label of their own, so the two projects can run side by side.

### One database per test class

Tests that write rows must not see each other's data, but a database per test is slow. One database per test class, plus unique names inside it, keeps them apart and fast. The data-access tests use the `DatabaseFixture` shown in [the xUnit section](#a-class-fixture-for-one-database-or-one-host-per-test-class): it asks the server for a uniquely named database, runs the real `DatabaseMigrator` on it (which creates it), and exposes a `PgSqlDataSource`. Because the fixture runs the real migrator, every test run also proves the schema scripts apply to an empty database. `TestData` then creates rows through the real repositories, with unique usernames and names, from [TestData.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Infrastructure/TestData.cs):

```csharp
    public static Task<User> UserAsync(PgSqlDataSource dataSource, string prefix = "user")
    {
        var name = prefix + "_" + Unique();
        return new UserRepository(dataSource).CreateAsync(new NewUser
        {
            FirstName = "Test",
            LastName = "User",
            Email = name + "@example.com",
            Username = name,
            PasswordHash = "not-a-real-hash",
        }, TestContext.Current.CancellationToken);
    }
```

The API factory takes a different route to the same end. It asks the shared server for a connection string to a new database name and hands it to the host as `ConnectionStrings:WorkSite` (see `InitializeAsync` in [hosting the real backend](#a-webapplicationfactory-with-its-own-content-root-and-a-fake-built-frontend)), but it does not create the database: the backend's own `Program` runs the migrator on start, which creates and migrates it. Every API test run therefore also exercises the start-up path the container deployment uses.

### The data layer against the real database

**Querying the database directly.** A test that must look past the repository (which tables exist, what a migration recorded, what a column holds) uses tiny helpers that open a fresh `PgSqlConnection` and run one mapper call. From [DatabaseMigratorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Schema/DatabaseMigratorTests.cs):

```csharp
    private static async Task<List<string>> TablesAsync(string connectionString)
    {
        await using var connection = new PgSqlConnection(connectionString);
        var tables = await connection.QueryAsync<string>(
            "SELECT table_name FROM information_schema.tables WHERE table_schema = 'public'",
            cancellationToken: TestContext.Current.CancellationToken);
        return tables.ToList();
    }

    private static async Task<T> ScalarAsync<T>(string connectionString, string sql)
    {
        await using var connection = new PgSqlConnection(connectionString);
        return await connection.ExecuteScalarAsync<T>(sql, cancellationToken: TestContext.Current.CancellationToken);
    }
```

`QueryAsync<string>` maps the first column of each row for simple types, and `count(*)` is read through `ExecuteScalarAsync<long>` because it is `bigint`.

**Storage conventions pinned.** Repository tests write through the real repository and read back, so a later change cannot quietly turn `""` into NULL, drop a UTC kind, or touch `created_at` on update: missing optional text comes back as `""`, a missing rate as `null`, `CreatedAt.Kind` as `Utc`, and an update moves `UpdatedAt` but not `CreatedAt` (with a 20 ms delay before the update so the two timestamps cannot be equal). `CreateAsync_stores_missing_optional_text_as_empty` in [ClientRepositoryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Repositories/ClientRepositoryTests.cs) is the shape: create with `null` optional text, and assert `""` back.

**A repository's refusals.** The data layer enforces ownership, expiry and revocation in SQL, and only the real database proves the SQL. Each test makes its own users, sets up every case the rule must refuse, and asserts each answer, with the cancellation token taken once into a local. From [SessionRepositoryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Repositories/SessionRepositoryTests.cs):

```csharp
    [Fact]
    public async Task IsLiveAsync_is_false_for_another_user_a_revoked_or_an_expired_session()
    {
        //Arrange
        var token = TestContext.Current.CancellationToken;
        var user = await TestData.UserAsync(_database.DataSource);
        var other = await TestData.UserAsync(_database.DataSource);
        var revoked = await _sessions.CreateAsync(user.Id, NewHash(), DateTime.UtcNow.AddDays(1), token);
        await _sessions.RevokeAsync(revoked.Id, token);
        var expired = await _sessions.CreateAsync(user.Id, NewHash(), DateTime.UtcNow.AddMinutes(-1), token);
        var live = await _sessions.CreateAsync(user.Id, NewHash(), DateTime.UtcNow.AddDays(1), token);

        //Act
        var asOtherUser = await _sessions.IsLiveAsync(live.Id, other.Id, token);
        var whenRevoked = await _sessions.IsLiveAsync(revoked.Id, user.Id, token);
        var whenExpired = await _sessions.IsLiveAsync(expired.Id, user.Id, token);
        var whenUnknown = await _sessions.IsLiveAsync(Guid.NewGuid(), user.Id, token);

        //Assert
        asOtherUser.Should().BeFalse();
        whenRevoked.Should().BeFalse();
        whenExpired.Should().BeFalse();
        whenUnknown.Should().BeFalse();
    }
```

Notice that an expired row is written with an expiry in the past rather than by waiting, and that the times are wall-clock times, because the session store compares expiry with `DateTime.UtcNow` itself.

**Schema migrations.** Each migration test takes a new database name. The migrator's second constructor takes the script list, so a test applies only the embedded version 1, then migrates with an extra script of its own, or with a deliberately broken one. From [DatabaseMigratorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Schema/DatabaseMigratorTests.cs):

```csharp
    private static readonly MigrationScript Broken = new(2, "broken",
        "CREATE TABLE half_done (id integer PRIMARY KEY);\nSELECT 1 / 0;");
```

```csharp
    [Fact]
    public async Task MigrateAsync_rolls_back_a_failing_script_and_keeps_the_recorded_version()
    {
        //Arrange
        var connectionString = await PostgresServer.ForDatabaseAsync(PostgresServer.NewDatabaseName("mig"));
        var initial = MigrationScript.LoadEmbedded().Where(s => s.Version == 1).ToList();
        await new DatabaseMigrator(connectionString, initial).MigrateAsync(TestContext.Current.CancellationToken);
        var migrator = new DatabaseMigrator(connectionString, [.. initial, Broken]);

        //Act
        Func<Task> act = () => migrator.MigrateAsync(TestContext.Current.CancellationToken);

        //Assert
        var failure = await act.Should().ThrowAsync<MigrationFailedException>();
        failure.Which.Version.Should().Be(2);
        failure.Which.InnerException.Should().BeOfType<PostgresException>();
        (await migrator.GetCurrentVersionAsync(TestContext.Current.CancellationToken)).Should().Be(1);
        (await TablesAsync(connectionString)).Should().NotContain("half_done");
    }

    [Fact]
    public async Task MigrateAsync_applies_each_script_once_when_instances_start_together()
    {
        //Arrange
        var connectionString = await PostgresServer.ForDatabaseAsync(PostgresServer.NewDatabaseName("mig"));
        var migrators = Enumerable.Range(0, 4).Select(_ => new DatabaseMigrator(connectionString)).ToList();

        //Act
        var results = await Task.WhenAll(migrators.Select(m => m.MigrateAsync(TestContext.Current.CancellationToken)));

        //Assert
        results.Sum(r => r.AppliedScripts.Count).Should().Be(MigrationScript.LoadEmbedded().Count);
        results.Should().OnlyContain(r => r.CurrentVersion == migrators[0].LatestVersion);
        (await ScalarAsync<long>(connectionString, "SELECT count(*) FROM schema_version"))
            .Should().Be(MigrationScript.LoadEmbedded().Count);
    }
```

Notice what the broken script does: it creates a table before it fails, and the test checks the table is gone, which proves the whole script ran in one transaction. The second test starts several migrators at once, as several backend instances would, and proves each script is applied once.

### User isolation, proved at both layers

The most important promise of a multi-user backend, that one user never sees or changes another's data, deserves a test that walks every read and write path, at the repository layer and again over HTTP. A scenario class sets up two users with a client, a project and an entry each, and acts as user B with user A's ids. From [UserIsolationScenario.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Scenarios/UserIsolationScenario.cs):

```csharp
        //Act
        var clientUpdate = await new ClientRepository(ds).UpdateAsync(b.UserId, a.ClientId,
            new ClientInput { Name = "Hijacked", Color = "red" }, token);
        var projectUpdate = await new ProjectRepository(ds).UpdateAsync(b.UserId, a.ProjectId,
            new ProjectInput { ClientId = b.ClientId, Name = "Hijacked" }, token);
        var entryUpdate = await new TimeEntryRepository(ds).UpdateAsync(b.UserId, a.EntryId,
            new TimeEntryInput { ProjectId = b.ProjectId, WorkDate = Day, Hours = 1m }, token);
        var entryDelete = await new TimeEntryRepository(ds).DeleteAsync(b.UserId, a.EntryId, token);
        var projectDelete = await new ProjectRepository(ds).DeleteAsync(b.UserId, a.ProjectId, token);
        var clientDelete = await new ClientRepository(ds).DeleteAsync(b.UserId, a.ClientId, token);

        //Assert
        clientUpdate.Should().BeNull();
        projectUpdate.Should().BeNull();
        entryUpdate.Should().BeNull();
        entryDelete.Should().BeFalse();
        projectDelete.Should().Be(DeleteOutcome.NotFound);
        clientDelete.Should().Be(DeleteOutcome.NotFound);
        (await new ClientRepository(ds).GetAsync(a.UserId, a.ClientId, token)).Name.Should().Be("A's client");
        (await new TimeEntryRepository(ds).GetAsync(a.UserId, a.EntryId, token)).Hours.Should().Be(5m);
```

Over HTTP, in [UserIsolationOverHttpScenario.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Scenarios/UserIsolationOverHttpScenario.cs), each answer is a 404 with the platform's error body, lists and reports are empty, and referencing the other user's client or project is a validation error on that field. "Not yours" and "does not exist" give the same answer, so the API never confirms that someone else's id exists.

Generated demo data is tested the same way from two sides: one test seeds the class's database and a second, fresh database with the same request (the same "today") and compares the entries as sorted tuples, and another checks ranges and shares (weekday share, billable share, hours per day) rather than exact numbers ([DemoDataSeederTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Seeding/DemoDataSeederTests.cs)).

### A throw-away Redis server, the same way

Tests that need a real Redis server start one through CodeBrix.Docker exactly as `PostgresServer` starts PostgreSQL: lazily, once per run, on a free port, labeled for orphan removal, healthy before use, removed by an assembly fixture, and failing (never skipping) when Docker is missing. No sample's tests do this; it is a pattern from [BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md). Its `NewKeyPrefix(testName)` hands each test class a prefix of its own (`test:<name>:<guid>:`), so tests share the one server without clearing it. The container is a pure cache with nothing written to disk, and since the image has no health check of its own, the spec adds one:

```csharp
var hostPort = FreeTcpPort();
var id = await client.Containers.CreateAsync(new ContainerSpec
{
    Image = Image,
    Name = $"worksite-redis-tests-{Environment.ProcessId}-{Guid.NewGuid():N}"[..48],
    //A pure cache: nothing is written to disk.
    Command = ["redis-server", "--save", "", "--appendonly", "no"],
    Labels =
    {
        [RunLabel] = "1",
        [ProjectLabel] = ProjectName,
        [PidLabel] = Environment.ProcessId.ToString(),
        [HostLabel] = Environment.MachineName,
    },
    PortBindings = { new PortBinding(6379, hostPort) },
    //The image has no health check of its own.
    Healthcheck = new HealthcheckSpec
    {
        Test = ["CMD", "redis-cli", "ping"],
        Interval = TimeSpan.FromSeconds(1),
        Timeout = TimeSpan.FromSeconds(5),
        Retries = 60,
    },
}, cancellationToken);
```

And both servers are removed when the run ends, each by its own assembly fixture:

```csharp
[assembly: AssemblyFixture(typeof(PostgresServerLifetime))]
[assembly: AssemblyFixture(typeof(RedisServerLifetime))]
```

Notice the project label of its own (`WorkSite.Api.Tests.Redis`): the orphan sweep filters by it, so the Redis sweep never removes a live PostgreSQL test container and the other way round. The alpine images have no bash, so the health check uses the `CMD` form, which runs `redis-cli` directly. One server serves the whole run, so give each test or test class its own key prefix instead of flushing the database, and tests can run in parallel. The fixture starts nothing, so tests that never ask for Redis never start the container and unit tests elsewhere stay Docker-free.

### The cache against a real Redis server

What a mock cannot prove, a real server can: the commands are valid, the round trip through JSON loses nothing, the expiry is really set, and clearing one user leaves the others. The test class connects its own multiplexer to the shared server and uses a key prefix no other test uses. These are patterns from [BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md), against the report cache [BLUEPRINTS-RedisCaching.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RedisCaching.md) builds:

```csharp
[Fact]
public async Task SetSummaryAsync_writes_one_prefixed_hash_per_user_with_the_configured_expiry()
{
    //Arrange
    var userId = Guid.NewGuid();
    var key = _settings.KeyPrefix + ReportCacheKeys.User(userId);

    //Act
    await _cache.SetSummaryAsync(userId, October(ReportGroupBy.Client), Summary());
    await _cache.SetSummaryAsync(userId, October(ReportGroupBy.Project), Summary());

    //Assert
    var db = _redis.GetDatabase();
    (await db.KeyTypeAsync(key)).Should().Be(RedisType.Hash);
    (await db.HashLengthAsync(key)).Should().Be(2);
    var ttl = await db.KeyTimeToLiveAsync(key);
    ttl.Should().NotBeNull();
    ttl.Value.Should().BeCloseTo(TimeSpan.FromMinutes(5), TimeSpan.FromSeconds(10));
}
```

Notice that the test takes the server's word for time: a TTL is read back, not waited out. `KeyTimeToLiveAsync` returns `TimeSpan?`, null when the key has no expiry, which is exactly the failure the cache's transaction prevents, so assert `NotBeNull` first. A fresh `Guid` user per test keeps tests apart even within one prefix, and `InvalidateAsync_forgets_only_that_users_reports` proves that clearing one user leaves the others.

End to end, a factory subclass sets the Redis connection string and its own key prefix before the host starts, and a test proves a cache hit by changing the cached copy behind the backend's back, since only an answer from the cache can return it:

```csharp
[Fact]
public async Task a_second_summary_is_answered_from_the_cache()
{
    //Arrange
    using var client = _factory.CreateApiClient();
    var userId = (await TestUsers.RegisterAsync(client)).GetProperty("id").GetGuid();
    await client.GetAsync(October);
    //Change the cached copy behind the backend's back: only a cache hit can return it.
    await Redis.HashSetAsync(UserKey(userId), "2026-10-01|2026-10-31|client|-|-",
        "{\"from\":\"2026-10-01\",\"to\":\"2026-10-31\",\"groupBy\":\"client\",\"totalHours\":999,\"rows\":[]}");

    //Act
    var body = await ApiClient.JsonAsync(await client.GetAsync(October));

    //Assert
    body.GetProperty("totalHours").GetDecimal().Should().Be(999m);
}
```

The other factories set no Redis connection string, so every other endpoint and hub test keeps running without a cache and without the Redis container; the optional-cache design is what makes that free. Delivery order on a real publish/subscribe channel is proved the same way: start one relay over a mocked hub, publish a run of notices with known ids, collect the ids the mock receives, wait with `CompleteWithinAsync`, and compare with `Equal`.

## Tests of generated documents

A backend that builds zip, PDF and workbook downloads with [CodeBrix.Compression](../libraries/CodeBrix.Compression.md), [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) and [FreePPlus](../libraries/FreePPlus.md) tests them by reading each file back. The recipes below are patterns from [BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md), written against a WorkSite-shaped report backend; [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) builds the documents. Each endpoint test uses a project helper, `ShouldBePrivateAttachmentAsync`, which checks the 200 status, the content type, the attachment's file name and `Cache-Control: no-store`, and returns the body's bytes.

**A zip archive** is read back sequentially with CodeBrix.Compression's `ZipInputStream`:

```csharp
public static List<(string Name, string Text, bool Unicode)> ReadZip(byte[] zip)
{
    var entries = new List<(string, string, bool)>();
    using var input = new ZipInputStream(new MemoryStream(zip));
    ZipEntry entry;
    while ((entry = input.GetNextEntry()) != null)
    {
        using var text = new MemoryStream();
        input.CopyTo(text);
        entries.Add((entry.Name, Encoding.UTF8.GetString(text.ToArray()), entry.IsUnicodeText));
    }

    return entries;
}
```

A unit test of the builder writes into a test stream that behaves like a response body (it cannot seek and refuses synchronous writes). To see the real headers of a streamed answer, send the request with `HttpCompletionOption.ResponseHeadersRead`; with `HttpClient`'s default the body is read into memory first and `ContentLength` is then the buffered length.

**A PDF** offers no text extraction and its page content is compressed, but the structure of the file catches most regressions: check the `%PDF-` signature, open the bytes with CodeBrix.PdfDocuments' `PdfReader.Open(stream, PdfDocumentOpenMode.Import)` for `PageCount` and `Info`, and scan the `/BaseFont` entries to see which fonts it embeds:

```csharp
public async Task timesheet_is_a_one_page_pdf_set_in_the_embedded_font()
{
    //Arrange
    using var client = _factory.CreateApiClient();
    await SampleAsync(client);

    //Act
    var response = await client.GetAsync("/api/reports/timesheet.pdf?" + Range);

    //Assert
    var pdf = await response.ShouldBePrivateAttachmentAsync("application/pdf", "worksite-timesheet-2026-10-01-to-2026-11-30.pdf");
    Encoding.ASCII.GetString(pdf, 0, 5).Should().Be("%PDF-");
    using var document = PdfReader.Open(new MemoryStream(pdf), PdfDocumentOpenMode.Import);
    document.PageCount.Should().Be(1);
    document.Info.Title.Should().Be("Timesheet 2026-10-01 to 2026-11-30");
    document.Info.Author.Should().Be("Test Person");
    DownloadAssertions.PdfFontNames(pdf).Should().Equal("Roboto#20Regular", "Roboto,Bold");
}
```

Font object dictionaries are not compressed, so the `/BaseFont` scan works on the saved bytes; searching the bytes for page text does not. For a document composed with CodeBrix.PdfDocCreate, render it in the test and read `renderer.PageCount` and `renderer.PdfDocument.Outlines`; `PageCount` on a fresh renderer throws, so lay the document out first.

**A workbook** is opened with FreePPlus as a package, and the test checks sheets, heads, types, styles, widths and formulas:

```csharp
using var package = new ExcelPackage(new MemoryStream(xlsx));
package.Workbook.Worksheets.Select(s => s.Name).Should().Equal("Summary", "Entries");
package.Workbook.Properties.Title.Should().Be("Time report 2026-10-01 to 2026-11-30");

var entries = package.Workbook.Worksheets["Entries"];
Enumerable.Range(1, 8).Select(c => entries.Cells[1, c].Text).Should()
    .Equal("Date", "Client", "Project", "Hours", "Billable", "Rate", "Amount", "Description");
entries.Cells[1, 1].Style.Font.Bold.Should().BeTrue();
entries.Cells[2, 1].GetValue<DateTime>().Should().Be(new DateTime(2026, 10, 30));
entries.Cells[2, 1].Style.Numberformat.Format.Should().Be("yyyy-mm-dd");
entries.Cells[2, 4].GetValue<decimal>().Should().Be(4m);
entries.Cells[3, 8].Value.Should().Be("=SUM(A1)");
entries.Cells[3, 8].Formula.Should().BeEmpty();
```

Notice the last two lines: a description typed as `=SUM(A1)` reads back as that text, with no formula behind it. `Text` is what the spreadsheet shows, `GetValue<T>()` a typed value, `Value` the raw stored value (a stored date reads back from `Value` as its serial number), and `Calculate()` comes before reading a formula's result.

**Every download** is added to the [signed-out theory](#an-empty-401-on-every-protected-route), gets one isolation test that fetches the files as a second user and finds none of the first user's rows, and is asserted in the build program's tests to be a file address that needs sign-in (`endpoints.Should().OnlyContain(e => e.IsFile && e.RequiresSignIn)`).

## Tests that hold files and content to the code

Some guards run as ordinary unit tests over files rather than over one class's logic, and fail the moment content, assets or download size drift from what the code expects. They are patterns in [BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md), apart from the asset-library tests, which every add-in sample has.

| Guard | What it reads | What fails it |
| --- | --- | --- |
| Embedded content equals its source folder | The embedded set and the folder on disk | A file added but not embedded, a stale build |
| Every required text is present | The content, walked against the contract attributes (`[WireOptional]`) | An empty caption or label |
| Links and keys resolve | The frontend's `#[route("...")]` lines and a `pub const` key array, read as text | A renamed route, a typo in a key |
| Wording rules | Every content string and every string literal of the frontends' Rust | A banned word or a misspelled name anywhere |
| Theme tokens equal the Rust palette | The Tailwind theme's `--color-*` tokens and `palette.rs` | An edit to one copy only |
| Every font the theme names exists, with its license | The theme's `url(...)` values and the font folders | A missing face, a family folder without its license |
| GPU packages stay out of the backend | Every backend and test project file and `using` line | A WebGpu package referenced from the backend |
| Size and triangle budgets per scene | Each scene's model files, compressed with Brotli in the test | A new model crossing what a page can afford |
| Every file the frontend asks for is served | The game crate's manifest and the backend's file source | A file renamed on one side only |

Two rules make them work. A test that reads Rust with a regular expression is tied to the source's layout, so keep the layout simple and assert the lists it reads are not empty: a layout change then fails loudly instead of checking nothing. And a test that reads the source tree finds the application's folder by walking up from `AppContext.BaseDirectory` to the folder that holds the solution file, as PlotterDemo's [FontLibraryTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/samples/PlotterDemo/tests/PlotterDemo.Assets.Tests/FontLibraryTests.cs) does:

```csharp
    /// <summary>The sample's folder (the one with PlotterDemo.slnx), above the test's output folder.</summary>
    private static string SampleFolder()
    {
        for (DirectoryInfo directory = new DirectoryInfo(AppContext.BaseDirectory); directory != null; directory = directory.Parent)
        {
            if (File.Exists(Path.Combine(directory.FullName, "PlotterDemo.slnx"))) return directory.FullName;
        }

        throw new InvalidOperationException("The sample's folder (the one with PlotterDemo.slnx) was not found above " + AppContext.BaseDirectory + ".");
    }
```

Such a test works only from a clone of the repository, not from a published test assembly; the samples accept that for checks that hold two sides of the application to each other.

## Build-program tests

The build program has its own test project beside it. It references the real backend, maps its contract with the BackendMapper, and asserts on the map; it scans the frontend's hand-written Rust for facts that must only be generated; it checks the options and a real materialize against a throw-away folder; and it unit-tests the program's own helpers. [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) explains what is being tested. The recipes are in [BLUEPRINTS-Testing-BuildProgramAndFrontend.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md).

### The real backend's contract, proved fully declared

A contract gap (an undeclared nullable string, a missing `[Authorize]`, a hub outside `/api`) should fail `dotnet test`, before anyone runs the frontend build. The test project references the real backend project, so the backend's assembly lands in the test output. From [WorkSite.BuildFrontend.Tests.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/WorkSite.BuildFrontend.Tests.csproj):

```xml
  <ItemGroup>
    <ProjectReference Include="..\WorkSite.BuildFrontend\WorkSite.BuildFrontend.csproj" />
    <!-- The real backend, so a test can prove that its contract is fully declared (WorkSiteFrontendTests). -->
    <ProjectReference Include="..\..\backend\WorkSite.Api\WorkSite.Api.csproj" />
  </ItemGroup>
```

The test maps it with the build program's own type map and asserts on the map. From [WorkSiteFrontendTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/WorkSiteFrontendTests.cs):

```csharp
    private static string BackendAssembly => Path.Combine(AppContext.BaseDirectory, "WorkSite.Api.dll");

    private static BackendMap MapBackend() => BackendMapper.Map(new BackendMapOptions { AssemblyPath = BackendAssembly, Types = WorkSiteFrontend.CreateTypeMap() });

    private static BuilderPaths ArrangePaths(TempFolder folder) => new BuilderPaths(new WorkSiteLayout(Path.Combine(folder.Path, "samples", "WorkSite")));

    [Fact]
    public void MapBackend_finds_the_real_backends_contract_fully_declared()
    {
        //Act
        var map = MapBackend();

        //Assert
        map.AssemblyName.Should().Be("WorkSite.Api");
        map.Controllers.Select(c => c.Name).Should().Equal("Auth", "Clients", "Dashboard", "Meta", "Projects", "Reports", "TimeEntries");
        map.Controllers.SelectMany(c => c.Endpoints).Select(e => e.RouteTemplate).Where(r => !r.StartsWith("/api/", StringComparison.Ordinal)).Should().BeEmpty();
        map.Structs.Select(s => s.Name).Should().Contain("TimeEntry");
        map.Structs.Select(s => s.Name).Should().Contain("UserResponse");
    }
```

```csharp
    [Fact]
    public void the_backend_declares_its_request_marker_and_its_session_refresh_for_the_frontend()
    {
        //Act
        var map = MapBackend();

        //Assert
        map.RequestMarker.Should().Be(WireRequestMarkerAttribute.GetValue(typeof(WorkSite.Api.Program).Assembly));
        map.SessionRefresh.ActionName.Should().Be("Refresh");
        map.SessionRefresh.RouteTemplate.Should().Be("/api/auth/refresh");
        map.SessionRefreshController.Name.Should().Be("Auth");
        map.SessionRefresh.Response.Struct.Name.Should().Be("UserResponse");
    }
```

Notice that `BackendMapper.Map` fails with every problem listed when the contract is not fully declared, so the first test already fails on any gap. The controller list is an exact `Equal`, so a new controller fails this test until it is added, a reminder to add its routes to the signed-out theory too. Other facts in the same class check the hubs (every one under `/api/hubs/`, and which need sign-in) and that the CSV export is a file address while the refresh call is open to visitors.

> [!WARNING]
> Map the build or publish output (here the test's own output folder), never a lone copied assembly: the mapper needs the dependencies beside it (core AGENT-README, COMMON PITFALLS).

### No fact about the backend stated by hand in the frontend

The request marker, the session-refresh path and the client set-up are generated from the backend. A test that scans the frontend's hand-written Rust for those facts stops anyone from typing them again, where they would drift. From [WorkSiteFrontendTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/WorkSiteFrontendTests.cs):

```csharp
    [Fact]
    public void the_frontend_states_no_fact_about_the_backend_by_hand()
    {
        //Arrange
        var layout = WorkSiteLayout.Find(AppContext.BaseDirectory);
        var sources = Directory.EnumerateFiles(Path.Combine(layout.Frontend, "src"), "*.rs", SearchOption.AllDirectories)
            .Where(f => !f.StartsWith(Path.Combine(layout.Frontend, "src", "generated"), StringComparison.Ordinal))
            .ToDictionary(f => Path.GetRelativePath(layout.Frontend, f), File.ReadAllText);

        //Assert
        sources.Should().NotBeEmpty();
        sources.Where(s => s.Value.Contains("X-Requested-With", StringComparison.Ordinal)).Select(s => s.Key).Should().BeEmpty("the generated configure_platform sends the declared marker");
        sources.Where(s => s.Value.Contains("/api/auth/refresh", StringComparison.Ordinal)).Select(s => s.Key).Should().BeEmpty("the session-refresh path is generated");
        sources.Where(s => s.Value.Contains("api::client::configure", StringComparison.Ordinal) || s.Value.Contains("signalr::configure", StringComparison.Ordinal)).Select(s => s.Key).Should().BeEmpty("the clients are set up by one generated call");
    }
```

The frontend's one set-up call is the generated `configure_platform(on_session_refreshed, on_session_ended)`, made in its `main.rs`.

### The options and a real materialize, against a throw-away folder

Tests build the build program's options for a sample layout inside a `TempFolder` and assert on each path and default (`options.DxPath.Should().BeNull("dx comes from the host-tools package")`, the vendor and generated-client folders, `CrateMode.PlatformCratesOnly`). The prerequisite check runs for real and must find dx, wasm-bindgen and Tailwind in the host-tools package beside the test program, because the host-tools package copies its programs beside the test program too when the test project references the build program. Materialize then runs against the temp folder with a minimal `Cargo.toml` and the test output's assemblies copied where the backend assembly is expected (`BackendProjectPath = null`, so nothing is built). From [WorkSiteFrontendTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/WorkSiteFrontendTests.cs), what the materialize test runs and asserts:

```csharp
        //Act
        var first = await frontend.MaterializeAsync(TestContext.Current.CancellationToken);
        var second = await frontend.MaterializeAsync(TestContext.Current.CancellationToken);

        //Assert
        first.GeneratedFiles.Should().HaveCount(4);
        second.WasUpToDate.Should().BeTrue();
        Directory.EnumerateFiles(options.GeneratedClientDirectory).Select(Path.GetFileName).Order(StringComparer.Ordinal).Should().Equal(".gitignore", "api.rs", "hubs.rs", "mod.rs", "models.rs");
        File.ReadAllText(Path.Combine(options.GeneratedClientDirectory, RustClientGenerator.IgnoreFileName)).Should().Be(RustClientGenerator.IgnoreFileText, "the generated folder ignores itself in git");
        File.ReadAllText(Path.Combine(options.GeneratedClientDirectory, "hubs.rs")).Should().Contain("use codebrix_webplatform::signalr::{self as signalr,");
        File.ReadAllText(Path.Combine(options.GeneratedClientDirectory, "mod.rs")).Should()
            .Contain("pub const REQUEST_MARKER: &str = \"WorkSite\";")
            .And.Contain("pub const SESSION_REFRESH_PATH: &str = \"/api/auth/refresh\";")
            .And.Contain("pub fn configure_platform(on_session_refreshed: impl Fn(UserResponse) + 'static, on_session_ended: impl Fn() + 'static)");
        File.Exists(Path.Combine(options.SharedCrateDirectory, "src", "lib.rs")).Should().BeTrue();
        File.Exists(Path.Combine(options.SharedCrateDirectory, "src", "signalr", "mod.rs")).Should().BeTrue();
        first.VendorChanged.Should().BeTrue();
        Directory.EnumerateDirectories(options.VendorDirectory).Select(Path.GetFileName).Should()
            .Contain(name => name.StartsWith("dioxus-", StringComparison.Ordinal) && char.IsDigit(name["dioxus-".Length]), "the platform's crates include dioxus, whatever its version");
        File.ReadAllText(options.CargoConfigurationFile).Should().Contain("directory = \"platform/vendor\"");
```

Notice the second materialize: with nothing changed it reports `WasUpToDate`, and the test runs it twice to prove that. The vendored-crates check looks for a `dioxus-<digit>` folder whatever the version, so the test keeps passing when the platform moves to a newer one; never pin a crate's version folder in a test.

### The program's own helpers, and the application's rules

The build program's own logic (a `.env` parser and generator, the path layout, a process runner, a certificate step) runs on developer machines and in Docker set-up, and deserves the same tests as the backend. Keep it in small static or path-only classes the tests can call with strings and temporary paths. Generated secrets are checked for length, alphabet and difference between calls, never for a value. From [EnvFileTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/EnvFileTests.cs):

```csharp
    [Fact]
    public void Parse_reads_key_value_lines_and_skips_comments_and_blanks()
    {
        //Act
        var values = EnvFile.Parse("# a comment\n\nA=1\r\n B = two words \nC=\"quoted value\"\nD='single'\nnot a pair\n=novalue\nE=a=b\n");

        //Assert
        values["A"].Should().Be("1");
        values["B"].Should().Be("two words");
        values["C"].Should().Be("quoted value");
        values["D"].Should().Be("single");
        values["E"].Should().Be("a=b");
        values.Should().HaveCount(5);
        EnvFile.Parse(null).Should().BeEmpty();
    }
```

Process tests run `dotnet` itself (always present) and a program that does not exist, and certificate tests create a self-signed certificate in the test and export it as a `.pfx`, so no development certificate on the machine is touched. Rules that one careless edit can break (packages only from nuget.org, the database never published to the host, secrets only from the settings file, a pinned image version) are read from the files and checked on every run. From [ContainerStepTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/Steps/ContainerStepTests.cs):

```csharp
    [Fact]
    public void the_compose_file_keeps_the_database_private_and_takes_its_secrets_from_the_settings_file()
    {
        //Arrange
        var layout = WorkSiteLayout.Find(AppContext.BaseDirectory);
        var compose = File.ReadAllText(new BuilderPaths(layout).ComposeFile);
        var database = compose.Substring(compose.IndexOf("  db:", StringComparison.Ordinal), compose.IndexOf("  web:", StringComparison.Ordinal) - compose.IndexOf("  db:", StringComparison.Ordinal));

        //Assert
        database.Should().NotContain("ports:");
        compose.Should().Contain("${WORKSITE_DB_PASSWORD").And.Contain("${WORKSITE_JWT_SIGNING_KEY").And.Contain("${WORKSITE_CERT_PASSWORD");
        compose.Should().Contain("127.0.0.1:");
        compose.Should().Contain("image: postgres:").And.NotContain("postgres:latest");
    }
```

Text checks on the Compose file are crude, but they need no Docker and no YAML parser, and they guard exactly the promises the sample's MAINTAINER-README makes. Put the reason into the assertion's message ("WorkSite builds on the published packages only..."), so a failure explains the rule. [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) is where that Compose file comes from.

## Native Rust tests of frontend code

A frontend's logic is tested with plain `cargo test` on the development machine: no browser, no WebAssembly build and no running backend. What makes it possible is the code's organization, not a test framework: pure functions with no browser or Dioxus dependency, live modules that keep their decisions in plain functions and types, generated models that need only serde and the shared crate's `Date`, and the shared crate's SignalR client with a fake hub that runs natively. Components stay thin and are not unit-tested. The recipes are in [BLUEPRINTS-Testing-BuildProgramAndFrontend.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md) and [BLUEPRINTS-Testing-FrontendNativeAndInPage.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-FrontendNativeAndInPage.md).

### Running them

The tests live beside the code in `#[cfg(test)] mod tests` blocks and run with `cargo test --offline` in the frontend's folder, after the build program's `generate` command has materialized the frontend once, so the vendored crates are there to point at. Anything that calls `web_sys` (the `platform` module, the browser's date) is kept out of the tested functions, which take the value instead (a `today: Date` parameter, `now: fn() -> f64`, `reduced_motion: bool`).

> [!IMPORTANT]
> Plain `cargo test` inside a shared crate's own folder has no vendored configuration (the build writes it into each frontend, never into the shared folder), so it reaches for the network. Run a shared crate's tests from a frontend's folder after the materialize step, with `--manifest-path` pointing at the shared crate; the frontend's `.cargo/config.toml` then points cargo at the vendored crates, offline.

This command is a pattern from [BLUEPRINTS-Testing-FrontendNativeAndInPage.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-FrontendNativeAndInPage.md):

```bash
cd frontends/site && cargo test --offline --manifest-path ../shared/Cargo.toml --target-dir target/shared-tests
```

### Pure functions with native tests

A chart's axis maximum, bar lengths and which labels to print go subtly wrong more often than they look, and are cheap to test without a browser. WorkSite keeps them in `util/report.rs`, from [report.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/report.rs):

```rust
/// A "nice" axis maximum at or above `max`, divisible into four even steps
/// (1, 2, 2.5 or 5 times a power of ten per step). Never below 1.
pub fn nice_axis_max(max: f64) -> f64 {
    if !max.is_finite() || max <= 1.0 {
        return 1.0;
    }
    let raw_step = max / 4.0;
    let magnitude = 10f64.powf(raw_step.log10().floor());
    for factor in [1.0, 2.0, 2.5, 5.0, 10.0] {
        let step = factor * magnitude;
        if step * 4.0 >= max - 1e-9 {
            return step * 4.0;
        }
    }
    raw_step * 4.0
}
```

```rust
    #[test]
    fn nice_axis_max_rounds_up_to_even_quarters() {
        assert_eq!(nice_axis_max(0.0), 1.0);
        assert_eq!(nice_axis_max(0.5), 1.0);
        assert_eq!(nice_axis_max(3.0), 4.0);
        assert_eq!(nice_axis_max(4.0), 4.0);
        assert_eq!(nice_axis_max(7.5), 8.0);
        assert_eq!(nice_axis_max(9.0), 10.0);
        assert_eq!(nice_axis_max(10.0), 10.0);
        assert_eq!(nice_axis_max(11.0), 20.0);
        assert_eq!(nice_axis_max(37.0), 40.0);
        assert_eq!(nice_axis_max(160.0), 200.0);
        assert_eq!(nice_axis_max(f64::NAN), 1.0);
        for max in [1.1, 2.3, 5.9, 13.0, 47.0, 99.0, 151.0, 999.0] {
            let axis = nice_axis_max(max);
            assert!(axis >= max, "{max} -> {axis}");
            assert!(axis <= max * 2.5, "{max} -> {axis}");
        }
    }
```

Notice the loop at the end: besides exact cases, the test states the function's promise (at or above the input, never more than two and a half times it) over a spread of inputs.

### The generated contract's JSON shape

Without a browser you can know that the generated Rust models read what the backend writes (camelCase names, a null rate, a `DateOnly` as `yyyy-MM-dd`) and write what it expects. Plain `#[test]` functions deserialize literal JSON into the generated types and serialize request bodies back. From [ext.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/api/ext.rs):

```rust
    #[test]
    fn project_reads_a_null_rate() {
        let json = r#"{"id":"p1","clientId":"c1","clientName":"Acme","name":"Site","description":"","hourlyRate":null,"isBillable":true,"isArchived":false,"createdAt":"x","totalHours":0}"#;
        let project: Project = serde_json::from_str(json).unwrap();
        assert_eq!(project.hourly_rate, None);
    }
```

`Date` from the shared crate is the generated type for a .NET `DateOnly`; compare it with `Date::parse("...")`. [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) is where those types come from.

### Hub handling with the fake hub

`codebrix_webplatform::signalr::testing`, which exists in native builds only, lets plain `cargo test` prove that a page decodes what a hub sends, calls the hub with the right arguments, reacts to reconnects and to the server's errors, and cancels streams it drops. It offers `FakeHub::install(&HUB)` (before connecting), `push(method, args)`, `on_invoke`, `on_stream`, `on_stream_open`, `on_stream_error` and `drop_connection()`, and what to look at afterwards: `sent()` and `cancelled_streams()`. `settle()` runs the client until nothing more happens, and `block_on` runs an invoke or a stream's `next()`. From [estimator.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/estimator.rs), a stand-in for the backend's estimator with its range check and the server's error wrapping:

```rust
    /// A stand-in for the backend's estimator, with its range checks and its error wrapping.
    fn install() -> FakeHub {
        let fake = FakeHub::install(&ESTIMATOR_HUB);
        fake.on_invoke("Estimate", |args| {
            let hours = arg::<f64>(args, 0).unwrap_or_default();
            let rate = arg::<f64>(args, 1).unwrap_or_default();
            if hours <= 0.0 || hours > 24.0 {
                return Err("An unexpected error occurred invoking 'Estimate' on the server. HubException: Hours must be more than 0 and at most 24.".to_string());
            }
            let amount = hours * rate;
            Ok(json!({"hours": hours, "rate": rate, "amount": amount, "weeklyAmount": amount * 5.0}))
        });
        fake
    }
```

```rust
    #[test]
    fn out_of_range_input_shows_the_servers_sentence() {
        let _fake = install();
        let hub = EstimatorHub::connect();
        assert_eq!(block_on(estimate(&hub, "30", "90")), Err("Hours must be more than 0 and at most 24.".to_string()));
    }

    #[test]
    fn text_that_is_not_a_number_never_reaches_the_server() {
        let fake = install();
        let hub = EstimatorHub::connect();
        assert_eq!(block_on(estimate(&hub, "lots", "90")), Err("Enter the hours as a number, such as 7.5.".to_string()));
        assert_eq!(block_on(estimate(&hub, "8", "")), Err("Enter the hourly rate as a number, such as 90.".to_string()));
        assert!(fake.sent().is_empty());
    }
```

And a stream dropped part-way, which must cancel it on the server, from [report_progress.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/report_progress.rs):

```rust
    #[test]
    fn dropping_a_run_part_way_cancels_it_on_the_server() {
        let fake = FakeHub::install(&REPORT_PROGRESS_HUB);
        fake.on_stream_open("Generate", |_| vec![json!({"percent": 10, "stage": "Collecting time entries", "isComplete": false})]);
        let hub = ReportProgressHub::connect();
        let day = Date::parse("2026-11-30").unwrap();
        let mut stream = hub.generate(day, day);
        let first = block_on(stream.next());
        assert_eq!(ReportRun::started().next(first).percent(), 10);
        drop(stream);
        codebrix_webplatform::signalr::testing::settle();
        assert_eq!(fake.cancelled_streams(), 1);
    }
```

Notice that the fake's errors are written the way the server writes a `HubException`, and `HubError::message()` returns only the sentence after the marker, which is the same sentence the backend's [hub refusal test](#a-hub-refusal-as-the-sentence-the-user-will-see) asserts. Everything is per thread, so each test installs its own fake. The core AGENT-README's TESTING WITH THE FAKE HUB section has the whole API.

### Rules crates, golden seeds and a state hash

A game's rules live in a crate with no web dependency and are tested natively from a module inside the crate, where the tests can reach `pub(crate)` state the public API keeps read-only and a few `#[cfg(test)]` hooks that do not exist in a release build. Determinism is fenced with a state hash and golden-seed runs that pin a whole game. From BrixInvaders' [golden_seed_runs.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/BrixInvaders/frontend/crates/brixinvaders-rules/src/tests/golden_seed_runs.rs) in the GameEngine repository:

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

#[test]
fn golden_seed_pilot_run() {
    assert_eq!(play(Difficulty::Pilot, 1, 20_260_923), (7740, 17_892_244_461_283_368_371, 1, 4, StagePhase::WaveActive));
}
```

Notice that the scripted input is itself deterministic (the attract pilot is a pure function of state, and the bomb is on a fixed step count). Pinned values are a statement about the rules: a deliberate change means updating the pins and saying so, and an unintended one is a bug. Pinned hashes are host values, because a WebAssembly build uses Rust's own math functions, which may differ in the last bit. [BLUEPRINTS-TestingGames-RulesAndBackendTests.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-RulesAndBackendTests.md) in the GameEngine repository has the rest: a harness that sets exact positions, decks supplied through a trait, the session's screen flow without an engine, input bindings with simulated keys and pads, music moments against a recording sound output, and whole games played through the real engine in a host test. The [GameEngine add-in page](add-ins/GameEngine.md) covers testing games end to end.

## In-page self-tests

Timing, devices, sound and GPU drawing can only be checked in a real browser, and the samples check them without a person: a self-test switched on from the address runs every check, writes one PASS or FAIL line per check, with what was measured, to the page and the console, and ends by putting "DONE n passed, m failed" into the page's title, where a headless browser's debugging endpoint can read it. The demo applications of the Audio, GameEngine, Plotter and WebGpu repositories have one each, as does SoundAndPicture in the core repository, and the shape is the same in each.

### The shape: an address switch, PASS and FAIL lines, a summary in the title

The self-test is an ordinary page of the application (a `/self-test` route) whose component starts the run once when the start-up address carried `?selftest`; a button starts the same run by hand, and a guard keeps a second start from running it twice. Each check is an async function returning `Result<String, String>`, `Ok(details)` for PASS and `Err(details)` for FAIL, always with what was measured. From SoundAndPicture's [selftest/mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/selftest/mod.rs):

```rust
/// What a check reports: Ok(details) for PASS, Err(details) for FAIL.
pub type Outcome = Result<String, String>;
```

```rust
/// True when the address asks for the self-test.
pub fn requested() -> bool {
    web::query_flag("selftest")
}
```

```rust
struct Report {
    lines: Signal<Vec<String>>,
    passed: usize,
    failed: usize,
}

impl Report {
    fn line(&mut self, text: String) {
        web::console_log(&text);
        self.lines.write().push(text);
    }

    fn check(&mut self, name: &str, outcome: Outcome) {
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

    fn finish(&mut self, note: &str) {
        let summary = format!("DONE {} passed, {} failed{note}", self.passed, self.failed);
        web::set_title(&summary);
        self.line(summary);
    }
}

/// Ok when `condition`, with `detail`; else Err with it.
pub fn verdict(condition: bool, detail: String) -> Outcome {
    if condition {
        Ok(detail)
    } else {
        Err(detail)
    }
}
```

Notice that every line goes to the console too: the console log is the only record a headless run leaves, so put the details of every check in its line, pass or fail. A check that cannot go on (no canvas drew within its limit: no WebGPU) finishes the run early with a note in the summary rather than reporting a cascade of failures, and a game whose files failed to load still produces a result, so the driver never waits forever.

### Waiting without blocking the page

A self-test step must wait until something has happened (a canvas drew, the audio started) but not forever. Every wait is an `await` on a timer or an animation frame, with a limit, so the page's own frame loop keeps running while a check waits. From the same [selftest/mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/selftest/mod.rs):

```rust
/// Waits until `condition` holds (checked every animation frame), at most `seconds`; true when it held.
pub async fn wait_for(seconds: f64, mut condition: impl FnMut() -> bool) -> bool {
    let until = web::now_ms() + seconds * 1000.0;
    while web::now_ms() < until {
        if condition() {
            return true;
        }
        web::next_frame().await;
    }
    condition()
}
```

A condition that never holds returns false at the deadline; report that as a FAIL with what was seen, not as a hang.

### Choosing checks from the address

A full run can be long, so the switches ride on the start-up address after `?selftest`. AudioDemo documents its own at the top of its self-test module, in [selftest/mod.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/mod.rs) in the Audio repository:

```rust
//! The self-test: every feature of the engine exercised without a person, measured where it can be measured, one
//! PASS or FAIL line per check in the page and the console, and a summary in the page's title ("DONE n passed, m
//! failed"), so that a browser without a screen can run it and its result be read back.
//!
//! Address switches (with `?selftest`, read at start-up):
//!   &quick            the long checks shortened (the long stream 30 s instead of 130 s)
//!   &only=a,b         only the checks whose names start with one of these
//!   &hide             also the page-hidden check: the page asks its driver (over the debugging protocol) to put it in
//!                     the background and back ("ACTION hide" / "ACTION show" in the console)
//!   &click            audio is not allowed to start by itself: the page asks its driver for a click ("ACTION click")
//!                     after checking what happens before audio starts
//!
//! What it hears comes from a recorder on the engine's output (capture.rs), so that what is measured is what the
//! browser played: sample positions, levels, frequencies, seams.
```

Names are matched by prefix, so pick check names whose first words group them. Checks that need an outside driver run only when their switch is given, so a plain run never waits for an action nobody will take. Read the switches once at start-up, before the router replaces the address and takes the query string away.

### Reading the result from a headless browser

The page needs no special endpoint: the result is the page's title, and a browser's remote-debugging endpoint lists open pages with their titles. AudioDemo's [MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/MAINTAINER-README.txt) gives the commands it was proven with:

```text
HEADLESS (how the sample was proven): start Chrome headless with a temporary
profile and the debugging port, then read the title:

    google-chrome --headless=new --remote-debugging-port=9334 \
        --user-data-dir=<an empty folder> --autoplay-policy=no-user-gesture-required \
        "http://127.0.0.1:5230/self-test?selftest"
    curl -s http://127.0.0.1:9334/json/list      # "title": "DONE n passed, m failed"
```

The autoplay switch lets sound start without a click; without it, run with `&click` and a driver that clicks. A run with real WebGPU in headless Chrome on Linux needs `--enable-unsafe-webgpu --enable-features=Vulkan --use-angle=vulkan`, as SoundAndPicture's MAINTAINER-README.txt notes. Start the browser with a scratch profile of its own (a game's self-test empties the game's keys in local storage), and stop the browser and the backend you started by their own process ids, never by a name search.

### Real input through ACTION lines

Some behavior can only come from the browser itself or a real user: the first click that unlocks audio, another tab coming to the front, a real key press. The page cannot fake them, but a driver connected over the debugging protocol can produce them on request. The check writes an agreed line to the console and then waits, with a limit, for the effect to be visible from inside the page. From AudioDemo's [checks_timeline.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/selftest/checks_timeline.rs):

```rust
    let ran_on_frames = engine.now() - t0;
    let status_waiting = engine.status();
    web::console_log("ACTION click");
    let started = wait_for(15.0, || engine.audio_started()).await;
    web::sleep_ms(1000.0).await;
```

The driver answers each line (`Input.dispatchMouseEvent` for a click; `Target.createTarget` and `Target.activateTarget` for another tab in front). Such a driver is a maintainer's tool kept outside the repositories. Always wait with a limit and report the failure in words rather than hang.

### What each add-in's self-test checks

| Sample (repository) | What the self-test proves | Blueprint |
| --- | --- | --- |
| AudioDemo (CodeBrix.WebPlatform.Audio) | What the browser really played, recorded from the engine's output: click onsets, timing against a reference click, seams in a steady tone, levels, streamed samples against a whole-file decode, the ranged requests the backend saw | [BLUEPRINTS-Audio-TestingAudioInThePage.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/BLUEPRINTS-Audio-TestingAudioInThePage.md) |
| BrixInvaders, GameEngineDemo, GoddessTempleDiscovery, CardsAndDiceDemo (CodeBrix.WebPlatform.GameEngine) | The whole game on the real engine: walkthroughs across a reload, an autopilot or a pinned golden game played to the end, pixels read off the WebGPU canvas, a simulated gamepad, the music and the pause duck, an exported PDF | [BLUEPRINTS-TestingGames-InPageSelfTests.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-TestingGames-InPageSelfTests.md) |
| PlotterDemo (CodeBrix.WebPlatform.Plotter) | Every registered plot renders, input claims only what it acts on, an idle plot draws nothing, exports have the right structure and pixels, animations end exactly at the still drawing, live data stays bounded | [BLUEPRINTS-Plotter-TestingPlots.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Plotter/blob/main/BLUEPRINTS-Plotter-TestingPlots.md) |
| GraphicsDemo (CodeBrix.WebPlatform.WebGpu) | A self-test page of the same shape; scenes opened at a fixed moment and camera from the address for repeatable pictures | [BLUEPRINTS-Testing-FrontendNativeAndInPage.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-FrontendNativeAndInPage.md) |
| SoundAndPicture (CodeBrix.WebPlatform) | Canvases on a shared clock, a clock's smoothness against the animation-frame timestamps, what the clocks ask the sound provider for, the first click | [BLUEPRINTS-Testing-BuildProgramAndFrontend.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md) |
| ApplicationSplitter (CodeBrix.WebPlatform) | That bundle splitting left the main file's text formatting whole, shown as `data-failed` attributes a browser check reads on every page | [BLUEPRINTS-Testing-BuildProgramAndFrontend.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md) |

The add-in pages carry the details: [Audio](add-ins/Audio.md), [GameEngine](add-ins/GameEngine.md), [Plotter](add-ins/Plotter.md) and [WebGpu](add-ins/WebGpu.md).

### What only eyes and ears can judge

A self-test measures timing, but whether the picture and the sound feel together needs a person, and the checks a person must make are written down with the sample. From SoundAndPicture's [MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/MAINTAINER-README.txt):

```text
The self-test measures the timing; these need a person (with headphones for
the positional page):

  - One timeline: the dial and the beat lamp keep time with the music's kick;
    pause stops both at once; a seek moves both; at 0.5x the music is an
    octave lower and the dial turns at half speed, at 2x an octave higher.
  - Visualizer: the bars and the disc feel locked to the music (they move on
    the kick, twice a second from 0:10), and follow a seek at once.
  - Sounds at points: each thud is heard as the ball touches the floor, each
    chime as a shape appears; after a seek back the hits come again with the
    ball.
  - Positional: the hum moves with the orange disc - from the right when it
    is to the right of the camera, louder when it is near; turning the camera
    turns the sound.
  - Before the first click: the pictures move, nothing sounds, the layout
    says audio has not started; the click starts the sound without the
    pictures jumping.
```

## Browser tests with CodeBrix.WebPlatform.PlayTest

[CodeBrix.WebPlatform.PlayTest](playtest/README.md) is the browser-testing library of the platform: user-level tests, written in C# with xUnit v3, that drive a real installed browser (Google Chrome, Microsoft Edge or Mozilla Firefox) the way a user would, and assert on what the user would see. The browser is driven directly from .NET over its own automation protocol, with no Node.js, no driver program and nothing to download. One call starts the application's backend inside the test process and hands out pages for it; locators, auto-waiting actions and retrying assertions do the rest.

The test project is an xUnit v3 program on the Microsoft.Testing.Platform runner with a project reference to the backend, the [CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.PlayTest.ApacheLicenseForever) package and SilverAssertions; reference the package from a test project only, never from the backend, the build program or an application library. The fixture starts the application once per run. From the ControlGallery sample's [GalleryFixture.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/GalleryFixture.cs) in the PlayTest repository:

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
            // The backend's own log, warnings and errors only (as in the other test project).
            ConfigureWebHost = builder => builder.ConfigureLogging(logging => logging.SetMinimumLevel(LogLevel.Warning)),
        });
    }
```

Notice what the one call does: Kestrel on a free loopback port, the backend's content root, and the browser launched on first need. The backend runs in the Production environment by default, so the tests see the strict Content-Security-Policy and the error bodies users get, and its services are available to the test, which reads and resets the backend's state through them. Every test then gets a fresh browser context and page from the shared application, and the tests of the collection run one at a time.

> [!IMPORTANT]
> PlayTest tests the built frontend the backend serves, and never builds it. Build the frontend with the application's build program before the tests run, and run the tests again after every frontend build: a new launch reads the new build.

The [PlayTest page set](playtest/README.md) is where browser testing is taught in full:

| Page | What it covers |
| --- | --- |
| [Getting started](playtest/getting-started.md) | The test project, the fixture that starts the application and a browser, a fresh page per test, headless or headed runs |
| [Locators, actions and assertions](playtest/locators-actions-and-assertions.md) | Navigation, every locator kind, actions and auto-waiting, retrying assertions |
| [Forms, input, dialogs and files](playtest/forms-input-dialogs-and-files.md) | Forms, keyboard and pointer, dialogs, uploads and downloads, popups |
| [Network, state and environment](playtest/network-state-and-environment.md) | Waiting on and intercepting requests, real-time connections, storage, viewport, color scheme, locale |
| [Canvas, audio and evidence](playtest/canvas-audio-and-evidence.md) | Canvas and WebGPU pages, audio, screenshots, failure evidence, several browsers |
| [Making pages testable](playtest/making-pages-testable.md) | Roles, names, test ids, status lines, backend state and reset hooks |

The pages a test drives are easier to test when they are built for it: every control with a native role, an accessible name and a test id, numbers a check reads given stable ids, and results written as `data-*` attributes with plain numbers. [09 - Components, forms and styling](09-components-forms-and-styling.md) builds the pages; [Making pages testable](playtest/making-pages-testable.md) says what a test needs from them.

## Checks in a real browser before calling it done

The automated tests use a fake built frontend, so a short check against the real site (the containers, or a backend started from a publish folder) catches what only the real site shows. The samples keep these checklists in their MAINTAINER-README.txt files and drive them from a small client kept outside the repository, reading page text, the console, the network log and computed styles rather than screenshots. From WorkSite's [MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/MAINTAINER-README.txt), three of its items:

```text
  - the headers: dx-hashed files Cache-Control "public, max-age=31536000,
    immutable", index.html and the pages no-cache; Content-Encoding br, or
    gzip when only gzip is asked for - /THIRD-PARTY-NOTICES.txt (text/plain;
    charset=utf-8) included;
  - THE OFFLINE FILE: with the app open on the sign-in page, put an
    app-offline.html into wwwroot/ of a backend started from a publish
    folder (create the folder): every page answers 503 with that file, and
    signing in shows "WorkSite is down for maintenance..." (the sign-in
    page's err.is_offline()); delete the file and signing in works again,
    with no restart;
  - no horizontal overflow at 360 px.
```

The rest of WorkSite's list covers pages and deep links, the not-found page, signing in with the demo account, the hubs' negotiate calls, and a console free of exceptions and Content-Security-Policy violations (the 401 answers of `/api/auth/me` and `/api/auth/refresh` before signing in are expected; anything else is a finding). For a split site, ApplicationSplitter's checklist reads the network log: the first page requests the main `.wasm`, the shared chunks its piece uses and its own route piece only; another page requests only its own piece and chunks not yet fetched; a second visit requests nothing new; and the unsplit application has one `.wasm` and no pieces. Do this against the build program's `build` or `run`, never `serve`, which does not split. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) explains what the log should show.

## Checklist

- [ ] Each library has its own test project and the API has one, all under `backend/tests/`, in a `/Tests/` folder of the solution, building as `Exe` with xUnit v3 and SilverAssertions
- [ ] A `global.json` beside the solution selects the Microsoft.Testing.Platform runner, and `dotnet test --solution <App>.slnx` runs every test project
- [ ] Mock-based unit tests live in a project of their own that references CodeBrix.TestMocks and not CodeBrix.Docker, and `xunit.v3` is on a release the TestMocks dependency accepts
- [ ] Test files are named `<ClassUnderTest>Tests.cs`, methods read as snake_case sentences, and bodies carry `//Arrange`, `//Act` and `//Assert`
- [ ] Every awaited call in a test, and in its helpers, gets `TestContext.Current.CancellationToken`, and every async assertion is awaited
- [ ] Order-sensitive results are asserted with `Equal`, sets with `BeEquivalentTo`, decimals with `Be`, floating-point values with `BeApproximately`
- [ ] JSON bodies are pinned member by member: the set of names, then each value
- [ ] Assertion helpers are marked `[CustomAssertion]`, and loops pass the item's name as the "because"
- [ ] SQL, routes, sign-in, cookies and hubs are tested for real; mocks are kept for a class's own decisions, call order, failures on cue, the clock and randomness
- [ ] Every setup and verify writes out optional arguments; `[Frozen]` is on every mock an `[AutoMockData]` test configures or verifies; strict mocks are used only for the dependency a test is about
- [ ] The backend reads "now" from one registered `TimeProvider`, made-up values come from a `Random` passed in, and a concrete dependency gets an interface only where a test needs a seam
- [ ] The API tests host the real backend with its own content root and a fake built frontend, a browser-like client with its own cookie jar, and a test clock in place of the system clock
- [ ] Every protected route is in the signed-out theory, and the request marker, cookies, rate limits and security headers each have tests
- [ ] Hub tests connect over the test server's WebSocket with an Origin header, and assert refusals as the sentence the user sees
- [ ] Database tests start a labeled, throw-away PostgreSQL container through CodeBrix.Docker, give each test class its own database, remove the container at the end of the run, and fail (never skip) when Docker is missing
- [ ] Generated zip, PDF and workbook downloads are read back, need sign-in, and hold only the user's own data
- [ ] The build program's tests map the real backend and prove its contract fully declared, and the frontend states no backend fact by hand
- [ ] The frontend's logic lives in functions that take their inputs, and `cargo test --offline` runs after the build program has materialized the frontend
- [ ] What only a browser can show is checked by an in-page self-test that reports PASS and FAIL lines and a summary in the title, and by PlayTest against the built frontend

---

**Where to go next**

- [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) - the next chapter: making the tested application smaller and faster
- [PlayTest](playtest/README.md) - browser tests of the real pages, written in C#, with no Node.js
- [CodeBrix.TestMocks](../libraries/CodeBrix.TestMocks.md) and [SilverAssertions](../libraries/SilverAssertions.md) - the whole mocking and assertion vocabulary
- [CodeBrix.Docker](../libraries/CodeBrix.Docker.md) - the containers, labels, health checks and diagnostics behind the throw-away test servers
