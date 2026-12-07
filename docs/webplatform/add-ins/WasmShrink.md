<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › WasmShrink</sub>

# WasmShrink

**The WebAssembly size optimizer for CodeBrix.WebPlatform: the `wasm-opt` program for every supported build machine, in one NuGet package with a small .NET library that finds the copy for the current machine, makes it runnable and runs it - so a build shrinks the WebAssembly it produces without anything being installed.** A platform application gets it without asking: the FrontendBuilder package depends on it, and every release build of a platform frontend is shrunk by it. This page covers how the program reaches the build, exactly when a build is and is not shrunk, where shrinking sits among the build's steps and why nothing may shrink the files afterwards, and the package's own API for a program that shrinks a file of its own.

| | |
| --- | --- |
| **Package** | [`CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever) |
| **Adds** | The `wasm-opt` program for every supported build platform, copied beside the referencing program as `wasm-opt/<rid>/`; the static class `WasmShrinkTool`, with `WasmShrinkOptions`, `WasmShrinkLevel`, `WasmShrinkResult` and `WasmShrinkException` |
| **Requires** | .NET 10 or later. A build machine that is one of linux-x64, linux-arm64, win-x64, osx-arm64 or osx-x64; on Linux, a distribution that uses the GNU C library (Debian-based distributions, for example). No installed wasm-opt, no Node.js, no other tool |
| **Used by** | The program that builds an application, on the machine that builds it. It is not referenced by a backend, is not deployed with the built web application, and has no purpose at run time |

## What it is

WasmShrink is a BUILD-TIME package. It holds the `wasm-opt` WebAssembly optimizer for each supported build platform, and a .NET 10 library - one static class, `WasmShrinkTool` - that finds the copy for the current machine, makes it runnable, and runs it. The package has no dependencies other than .NET, and nothing in it uses, needs or talks to Node.js.

There are two ways to use it:

| Way | How |
| --- | --- |
| Let another build tool do the shrinking | That tool looks `wasm-opt` up on PATH, so start it with `WasmShrinkTool.PrependToPath()` as its PATH. This is what the platform's FrontendBuilder does for dx |
| Shrink a file yourself | `WasmShrinkTool.ShrinkAsync(input, output)` |

When a project that references the package is built, the package copies the programs into the project's output folder:

```text
<output folder>/wasm-opt/<runtime identifier>/wasm-opt        (.exe on Windows)
<output folder>/wasm-opt/<runtime identifier>/LICENSE-*.txt
```

All platforms are copied, so the output can be moved to another supported machine. The copy also happens when the package arrives through another package that depends on it - which is how a platform build program gets it. `WasmShrinkTool` looks in that folder, beside the running application; you never pass it a path. It deliberately never runs the program from the NuGet package folder, so an application behaves the same whatever the machine's package cache holds.

## Add it to your application

A platform application does nothing: the build program's reference to the FrontendBuilder brings WasmShrink with it. Every sample's build program project file says so in the comment above that reference, as in [samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/SoundAndPicture.BuildFrontend.csproj](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/SoundAndPicture.BuildFrontend.csproj):

```xml
    <!--
      CodeBrix.WebPlatform.FrontendBuilder brings Core, BackendMapper, WasmShrink (wasm-opt), CodeBrix.LibGit2 and
      CodeBrix.RustTools with it, and copies the platform's crates beside this program (frontend-crates/).
    -->
```

No sample references WasmShrink directly or calls `WasmShrinkTool`. The build program needs no other package for the frontend toolchain: [Tailwind](Styling.md) comes through the host-tools package's Styling dependency, and wasm-opt through WasmShrink. The WorkSite sample's maintainer notes put it plainly, from [samples/WorkSite/MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/MAINTAINER-README.txt):

```text
SHRINKING THE WEBASSEMBLY
=========================
The release build of the frontend is shrunk by wasm-opt. NOTHING IS INSTALLED
FOR THAT: the program comes from the CodeBrix.WebPlatform.WasmShrink package,
which the platform's FrontendBuilder library depends on; everything about it
is the platform library's behaviour (see the root AGENT-README.txt,
SHRINKING). WorkSite leaves wasm-opt's level at dx's default (level "z", the
smallest file); [web.wasm_opt] in frontend/Dioxus.toml would change it. The
platform's Shrink option can also leave a release build unshrunk (dx then
skips wasm-opt); WorkSite does not use it.
```

A program of your own that shrinks a file outside the platform's build references the package directly:

```bash
dotnet add package CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever
```

```csharp
using CodeBrix.WebPlatform.WasmShrink;
```

That one namespace holds every public type. Note that the package ID and the namespace differ - there is no package named plain `CodeBrix.WebPlatform.WasmShrink`.

> [!WARNING]
> Never reference the WasmShrink package from the backend or from any project that is deployed. It is a build-time package, referenced only by the program that builds.

## How the platform's build uses it

### The program on dx's PATH

The release build of a platform frontend is shrunk BY dx, the Dioxus build tool, which runs `wasm-opt` itself. The FrontendBuilder starts dx with this PATH, in this order:

1. the packaged Tailwind's folder (`tailwind/<rid>/` beside the build program);
2. the packaged wasm-opt's folder (when the WasmShrink package has one for this machine);
3. wasm-bindgen's folder;
4. the existing PATH.

It also gives dx a data folder of its own, the application's `<frontend>/target/dx-home`, as `DX_HOME`. dx looks in its own data folder BEFORE PATH, and a wasm-opt some other dx once downloaded there would otherwise be used instead. Only dx's process gets this environment; the build program's own environment is not changed.

### The check

The build program's `check` command - `CheckPrerequisitesAsync` - reports where wasm-opt comes from as its `WasmOpt` item, a `WasmOptSource`:

| `WasmOpt` | Meaning |
| --- | --- |
| `Package` | The WasmShrink package's program - normal |
| `Installed` | The package has no program for this machine, and one on PATH is used - a Note |
| `Missing` | No wasm-opt at all |

`BuildAsync` runs the same check itself and refuses before anything starts when something it needs is missing - wasm-opt only when the build will shrink, which a split build always does. Its message starts "The build cannot start: ..." and lists each missing item with the check's own advice. A `check` command lets the developer ask first, as in the ApplicationSplitter sample's [build/ApplicationSplitter.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs):

```csharp
                case "check":
                    var report = await frontend.CheckPrerequisitesAsync(stop.Token);
                    foreach (var item in report.Items)
                    {
                        Console.WriteLine($"  {item.Kind,-12} {item.Status,-8} {item.Message}");
                    }

                    return report.Items.All(i => i.Status != CodeBrix.WebPlatform.FrontendBuilder.Prerequisites.PrerequisiteStatus.Missing) ? 0 : 1;
```

WorkSite checks before every build, because `MaterializeAsync` (which builds the backend) is slower than the check. From [samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs):

```csharp
    public async Task BuildAsync(CancellationToken cancellationToken = default)
    {
        Require((await Frontend.CheckPrerequisitesAsync(cancellationToken).ConfigureAwait(false)).Problems);
        await GenerateAsync(cancellationToken).ConfigureAwait(false);
```

Notice that the check never throws for something missing: it reports, and the build program decides. The report's `WasmOpt` property carries the source.

### When a build is shrunk and when it is not

Whether wasm-opt ran depends on the configuration, on splitting and on the `Shrink` option of the build options, and each application of a several-application build is decided on its own.

| Build | `Shrink` unset (every sample) | `Shrink = true` | `Shrink = false` |
| --- | --- | --- | --- |
| Release, not split | Shrunk by dx | Shrunk by dx | NOT shrunk: dx is told to skip wasm-opt |
| Debug, not split | Not shrunk | Shrunk: each `.wasm` of the output, after dx | Not shrunk |
| Split (`WasmSplit`), Release or Debug | Always shrunk, main file and every piece | Always shrunk | Always shrunk: `Shrink` is ignored |
| `serve` (hot reload) | Never shrunk: one unshrunk WebAssembly file | Never shrunk | Never shrunk |

A Debug build shrunk with `Shrink = true` is safe because debug file names are not content-hashed. With `Shrink = false`, the platform sets the environment variable `DX_SKIP_WASM_OPT` (which the platform's dx reads), dx prints "Skipping wasm-opt at the caller's request", and no wasm-opt is needed. The platform sets that variable to `"1"` for an unsplit Release build with `Shrink = false` and to `"0"` otherwise, so a value in your own environment never decides it.

`FrontendBuildResult.Shrunk` says what happened: true for Release (unset or true) and for Debug with true; false for Debug (unset or false) and for Release with false - unless dx did not confirm the skip, in which case it is true. When nothing was shrunk, the "wasm-opt failed" check does not apply and no wasm-opt is needed.

The ApplicationSplitter sample shows the rules side by side: three applications, one split, one explicitly not, one left unset. From [build/ApplicationSplitter.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs):

```csharp
    /// <summary>
    /// The sample's frontend applications. The first has no name, so it is served at the site
    /// root; "sales" and "admin" are served below their names. "sales" is built with bundle
    /// splitting and "admin" is not. Every application's Cargo.toml declares the <c>devtools</c>
    /// feature, which <c>serve</c> switches on for hot reload.
    /// </summary>
    /// <param name="root">The sample's folder.</param>
    /// <param name="output">Where progress is written.</param>
    /// <returns>The options for the platform's FrontendBuilder.</returns>
    public static PlatformFrontendOptions CreateOptions(string root, TextWriter output)
    {
        var options = new PlatformFrontendOptions
        {
            BackendProjectPath = BackendProject(root),
            CrateMode = CrateMode.PlatformCratesOnly,
            ServeFeatures = { "devtools" },
            Output = output,
        };
        options.Applications.Add(new FrontendApplicationOptions { FrontendDirectory = Path.Combine(root, "frontends", "home") });
        options.Applications.Add(new FrontendApplicationOptions { Name = "sales", FrontendDirectory = Path.Combine(root, "frontends", "sales"), WasmSplit = true });
        options.Applications.Add(new FrontendApplicationOptions { Name = "admin", FrontendDirectory = Path.Combine(root, "frontends", "admin"), WasmSplit = false });
        return options;
    }
```

Notice that no `Shrink` appears. A `build --debug` of this sample leaves `home` and `admin` unshrunk and still shrinks `sales`, because a split build always is. The configuration itself comes from the command line in every single-file build program, as in [samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs):

```csharp
        var configuration = args.Contains("--debug") ? FrontendConfiguration.Debug : FrontendConfiguration.Release;
```

### How hard wasm-opt works, and when it fails

How hard wasm-opt works is dx's setting: the `[web.wasm_opt]` section of the frontend's `Dioxus.toml`. When it is unset, dx uses level "z", the smallest file. No sample's `Dioxus.toml` has it.

dx keeps going when wasm-opt fails: it logs "wasm-opt failed" and keeps the unshrunk file. `BuildAsync` reads dx's output and FAILS the build in that case, so a site is never shipped unshrunk by accident.

### Where shrinking sits in the order of the build's steps

In one `BuildAsync`, per application, dx:

1. compiles (for a split build it switches on link-time optimization and debug information for the compile by itself);
2. cuts the pieces (for a `WasmSplit` application);
3. runs wasm-opt on the main file and EVERY piece;
4. names each file after its content (`-dxh<hash>`), and writes the site.

Then the platform copies the site into the backend project's `frontend-built/` folder and writes the `.br` and `.gz` copies of every compressible file (a Release build). The build program's own files - its notices - come next, through `WriteBuiltFile`, and the size measurements last.

The shrinking is dx's job, in the middle of the build, for one reason. WasmShrink's own AGENT-README states it:

```text
  - Shrink BEFORE a file name is derived from the file's content (a hash in
    the name for browser caching). Shrinking afterwards leaves a name that no
    longer matches the contents.
```

> [!IMPORTANT]
> Never run `WasmShrinkTool.ShrinkAsync`, or any wasm-opt, over the files in `frontend-built/` afterwards. dx has already named the files after their shrunk content: the names would stop matching the contents, and the `.br` and `.gz` copies would be of the old bytes. `WasmShrinkTool` is for a WebAssembly file the platform does not build.

[14 - Building, shrinking and deploying](../14-building-shrinking-and-deploying.md) follows these steps through a release build, with the size report and download budgets, and [13 - Splitting for size and speed](../13-splitting-for-size-and-speed.md) covers the split builds that are always shrunk.

### The release profile that comes before it

The compiler does the first part of the work. Every platform frontend's `Cargo.toml` carries a release profile tuned for a small file, and leaves out `strip` on purpose. From [samples/SoundAndPicture/frontend/Cargo.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/Cargo.toml):

```toml
[profile.release]
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
# No `strip`: wasm-bindgen needs the custom sections the linker writes; wasm-opt shrinks the file afterwards.
```

The shipped files of a split build carry no debug or name sections. A profiling build that keeps function names - `KeepFunctionNames = true`, which also adds a per-crate size breakdown to the size report - is for measuring only; never ship it.

## The tool's own API

Everything below is for a program of your own: one that shrinks a WebAssembly file the platform does not build, hands wasm-opt to another tool, or copies it into a build container. No sample application does this; the [WasmShrink AGENT-README](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/AGENT-README.txt) documents it in its CORE API REFERENCE and COMPLETE EXAMPLES sections.

### WasmShrinkTool

| Member | What it does |
| --- | --- |
| `const string ToolName` | `"wasm-opt"`, the program's name without a file extension |
| `SupportedRuntimeIdentifiers` | The five platforms: linux-x64, linux-arm64, win-x64, osx-arm64, osx-x64 |
| `CurrentRuntimeIdentifier` | The current machine, for example `"linux-x64"`. Reported even when unsupported (`"linux-musl-x64"`, `"win-arm64"`) |
| `IsSupportedPlatform` | `CurrentRuntimeIdentifier` is one of `SupportedRuntimeIdentifiers` |
| `IsAvailable` | A supported platform AND the program is present beside the application. Never throws; check it first when you want to skip shrinking instead of failing |
| `ExecutableFileName` | `"wasm-opt.exe"` on Windows, `"wasm-opt"` elsewhere |
| `GetExecutablePath()` | The full path of the program for this machine. On Linux and macOS it first gives the file the execute permission if it lacks it. Throws `WasmShrinkException` |
| `GetToolDirectory()` | The folder holding the program. It contains only that program and its license texts, so it is safe to put on PATH. Throws `WasmShrinkException` |
| `GetToolDirectory(string runtimeIdentifier)` | The same for ANOTHER supported platform - for copying the Linux program into a build container started from Windows or macOS. On Windows the execute permission cannot be set; set it after copying the file |
| `PrependToPath(string existingPath = null)` | `GetToolDirectory()` + the platform's PATH separator + `existingPath` (the current process's PATH when null). Returns a value; it changes no environment. Throws `WasmShrinkException` |
| `RunAsync(arguments, workingDirectory, cancellationToken)` | Runs the program with exactly those arguments, one per item, no quoting. A non-zero exit code is RETURNED in the result, not thrown. Cancelling stops the program and throws `OperationCanceledException` |
| `GetVersionAsync(cancellationToken)` | The program's version line. Throws `WasmShrinkException` on failure |
| `ShrinkAsync(inputPath, outputPath, options, cancellationToken)` | Shrinks a WebAssembly file (below) |

`ShrinkAsync` takes a binary `.wasm` or a text `.wat` file and writes a binary one; input and output may be the same path. With null options it produces the smallest file and removes debug information. It THROWS `WasmShrinkException` when the program reports a failure (the message carries its error output), `FileNotFoundException` when the input is missing, and `ArgumentException` for an empty path. Its full signature:

```csharp
  static Task<WasmShrinkResult> ShrinkAsync(
      string inputPath,
      string outputPath,
      WasmShrinkOptions options = null,
      CancellationToken cancellationToken = default)
```

### WasmShrinkOptions and WasmShrinkLevel

| `WasmShrinkOptions` member | Default | Meaning |
| --- | --- | --- |
| `WasmShrinkLevel Level` | `WasmShrinkLevel.Oz` | How hard to optimize, and for what |
| `bool KeepDebugInfo` | `false` | `false` passes `--strip-debug`; `true` passes `--debuginfo`, which keeps function names |
| `IList<string> AdditionalArguments` | empty | Extra wasm-opt arguments, placed after the ones above |

The command line `ShrinkAsync` builds is:

```text
<input> <level switch> <--strip-debug | --debuginfo> <additional...> -o <output>
```

| `WasmShrinkLevel` | Meaning |
| --- | --- |
| `O0` | No optimization passes |
| `O1` | Quick and light |
| `O2` | Most optimizations, for speed |
| `O3` | More thorough, for speed |
| `O4` | Most thorough, for speed |
| `Os` | Smaller file |
| `Oz` | Smallest file (the default) |

### WasmShrinkResult and WasmShrinkException

`WasmShrinkResult` carries `ExitCode` (zero means success), `StandardOutput` and `StandardError` (never null; wasm-opt reports errors on standard error) and `Succeeded` (`ExitCode == 0`).

`WasmShrinkException` derives from `Exception` and is thrown when:

- the current platform is not supported (the message lists the supported ones);
- the program for this platform is not beside the application - the `wasm-opt` folder was not copied; rebuild the referencing project;
- the file could not be made executable (a read-only folder);
- the program could not be started;
- `ShrinkAsync` or `GetVersionAsync` saw the program exit with a non-zero code.

### Examples

These are the WasmShrink AGENT-README's complete examples. Shrinking in place, with the defaults, is one call:

```csharp
using CodeBrix.WebPlatform.WasmShrink;

await WasmShrinkTool.ShrinkAsync("app.wasm", "app.wasm");
```

Shrinking only for a release build keeps the names, and the time, in a development build:

```csharp
using CodeBrix.WebPlatform.WasmShrink;

static async Task ShrinkAsync(string wasmPath, bool release, CancellationToken cancellationToken)
{
    if (!release)
    {
        return;   // shrinking takes time and removes names; skip it while developing
    }

    var before = new FileInfo(wasmPath).Length;
    await WasmShrinkTool.ShrinkAsync(wasmPath, wasmPath, cancellationToken: cancellationToken);
    var after = new FileInfo(wasmPath).Length;
    Console.WriteLine($"{wasmPath}: {before} -> {after} bytes");
}
```

Choosing what to optimize for, from the repository's README.md - the fastest code, with function names kept for readable failures:

```csharp
using CodeBrix.WebPlatform.WasmShrink;

var options = new WasmShrinkOptions
{
    Level = WasmShrinkLevel.O3,   // fastest code; the default, Oz, gives the smallest file
    KeepDebugInfo = true,         // keep function names for readable failures
};
options.AdditionalArguments.Add("--enable-bulk-memory");

await WasmShrinkTool.ShrinkAsync("app.wasm", "app.min.wasm", options);
```

A module that uses newer WebAssembly features needs the matching `--enable-...` switches, or it fails validation:

```csharp
using CodeBrix.WebPlatform.WasmShrink;

var options = new WasmShrinkOptions();
options.AdditionalArguments.Add("--enable-bulk-memory");
options.AdditionalArguments.Add("--enable-reference-types");
await WasmShrinkTool.ShrinkAsync("app.wasm", "app.min.wasm", options);
```

Handing the optimizer to another build tool through PATH - the same thing the FrontendBuilder does for dx:

```csharp
using System.Diagnostics;
using CodeBrix.WebPlatform.WasmShrink;

var startInfo = new ProcessStartInfo("my-build-tool") { UseShellExecute = false };
startInfo.ArgumentList.Add("build");
startInfo.Environment["PATH"] = WasmShrinkTool.PrependToPath();
using var process = Process.Start(startInfo);
await process.WaitForExitAsync();
```

Running it with your own arguments and inspecting the result - `RunAsync` returns the exit code rather than throwing:

```csharp
using CodeBrix.WebPlatform.WasmShrink;

var result = await WasmShrinkTool.RunAsync(new[] { "app.wasm", "--metrics" });
Console.WriteLine(result.Succeeded ? result.StandardOutput : result.StandardError);
```

Degrading gracefully where the program is not available:

```csharp
using CodeBrix.WebPlatform.WasmShrink;

if (WasmShrinkTool.IsAvailable)
{
    await WasmShrinkTool.ShrinkAsync(path, path);
}
else
{
    Console.WriteLine($"wasm-opt is not available for {WasmShrinkTool.CurrentRuntimeIdentifier}; the file is left as it is.");
}
```

### The smallest program that uses it

A command-line shrinker, from the AGENT-README's MINIMUM VIABLE PROJECT TEMPLATE. The project file, `shrink.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever" />
  </ItemGroup>
</Project>
```

And `Program.cs`:

```csharp
using System;
using System.IO;
using CodeBrix.WebPlatform.WasmShrink;

if (args.Length != 2)
{
    Console.Error.WriteLine("usage: shrink <input.wasm> <output.wasm>");
    return 2;
}

try
{
    await WasmShrinkTool.ShrinkAsync(args[0], args[1]);
    Console.WriteLine($"{new FileInfo(args[0]).Length} -> {new FileInfo(args[1]).Length} bytes");
    return 0;
}
catch (WasmShrinkException exception)
{
    Console.Error.WriteLine(exception.Message);
    return 1;
}
```

Notice that only `WasmShrinkException` is caught: it covers the platform, the missing program and a failure the program reports.

## Options no sample sets

Every sample relies on the defaults. These are the documented choices no sample application makes, each with where it is documented:

| Option | What it does | Documented in |
| --- | --- | --- |
| `Shrink = true` | Shrinks a Debug build too, after dx, each `.wasm` | CodeBrix.WebPlatform AGENT-README, SHRINKING |
| `Shrink = false` | Leaves a Release build unshrunk (not a split one); dx skips wasm-opt and no wasm-opt is needed | CodeBrix.WebPlatform AGENT-README, SHRINKING |
| `[web.wasm_opt]` in the frontend's `Dioxus.toml` | How hard dx's wasm-opt works; level "z", the smallest file, when unset | CodeBrix.WebPlatform AGENT-README, SHRINKING |
| `KeepFunctionNames = true` | A profiling build whose WebAssembly keeps its function names; never ship it | CodeBrix.WebPlatform AGENT-README, THE SIZE REPORT AND FUNCTION NAMES |
| `WasmShrinkTool.ShrinkAsync` with `WasmShrinkOptions` | Shrinking a file outside dx, with `Level`, `KeepDebugInfo` and `AdditionalArguments`, `IsAvailable` checked first | WasmShrink AGENT-README, CORE API REFERENCE and COMPLETE EXAMPLES |
| `RunAsync`, `PrependToPath` | Arguments of your own; handing wasm-opt to another tool | WasmShrink AGENT-README, CORE API REFERENCE and COMPLETE EXAMPLES |
| `GetToolDirectory(runtimeIdentifier)` | Copying another platform's program into a build container | WasmShrink AGENT-README, CORE API REFERENCE |

## Performance

- Shrinking a large file at `Oz` or `O4` takes noticeable time. Do it for release builds; skip it, or use `O1`, while developing - which is exactly what the platform's default does.
- The program uses several processor cores by itself; running many copies at once on one machine gains little.
- Shrinking in place (input equal to output) avoids a second copy on disk.

## Pitfalls

- **"wasm-opt ... was not found at ...".** The `wasm-opt` folder is copied when the REFERENCING project is built. Rebuild it. If you copy your build program somewhere else, copy the `wasm-opt` folder with it.
- **Referencing the package from the backend or the web application.** It is a build-time package; reference it only from the program that builds.
- **Shrinking the built site afterwards.** The content-hashed names would stop matching and the compressed copies would be stale. The platform leaves shrinking to dx for this reason.
- **Expecting `Shrink = false` to leave a split application unshrunk.** A split application is always shrunk, and a wasm-opt must be available.
- **Installing a wasm-opt of your own for the platform's build.** The FrontendBuilder never needs one, gives dx its own `DX_HOME` and puts the packaged program first on PATH. An installed wasm-opt elsewhere on PATH is a different copy.
- **Passing one string with several arguments** (`"-Oz --strip-debug"`). Each argument is its own item in the list.
- **Expecting `RunAsync` to throw on failure.** It returns the exit code; check `Succeeded`. `ShrinkAsync` is the one that throws.
- **A module that uses a WebAssembly feature the optimizer has not been told about** fails validation. Add the matching `--enable-...` switch through `AdditionalArguments`.
- **Removing debug information (the default) also removes function names.** Set `KeepDebugInfo = true` when readable browser stack traces matter.
- **A read-only application folder on Linux or macOS.** The first call must be able to give the program the execute permission. Build into a writable folder, or set the permission yourself (`chmod +x`).
- **Publishing the build program as a single file.** The `wasm-opt` folder still has to sit beside the published program.
- **Reading sizes from `serve`.** Hot reload serves one unshrunk WebAssembly file; use `build` to see sizes.

## What it does not do

- It does not compile anything to WebAssembly, and it does not produce the JavaScript glue a browser needs. It optimizes an existing file.
- It does not compress files for HTTP (gzip, Brotli). That is a separate step: the platform's build writes the compressed copies after dx has finished.
- It ships only `wasm-opt`, no other program.
- It does not install anything, change PATH, or touch environment variables.
- It does not run in the browser or on the web server.
- It does not support Linux on RISC-V, Windows on ARM64, musl-based Linux, Android or iOS as build machines.

## Related

- [14 - Building, shrinking and deploying](../14-building-shrinking-and-deploying.md) - release builds, shrinking in the order of the build's steps, the size report, budgets, compression and deployment
- [13 - Splitting for size and speed](../13-splitting-for-size-and-speed.md) - split applications, whose main file and every piece are always shrunk, and measuring the result
- [03 - Project architecture and the build program](../03-project-architecture-and-the-build-program.md) - the build program, its options and the check, generate, build and serve steps
- [Styling](Styling.md) - the other build add-in: the packaged Tailwind, which reaches the build the same way
- [CodeBrix.WebPlatform.WasmShrink](../../libraries/CodeBrix.WebPlatform.WasmShrink.md) - the repository's library page
- [ApplicationSplitter](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/ApplicationSplitter) in CodeBrix.WebPlatform - three applications side by side: one split and always shrunk, one explicitly not split, one left at the default

## Documentation and source

The WasmShrink repository has no sample application of its own: the platform's build shrinks the WebAssembly of every sample application of the CodeBrix.WebPlatform family with it, and its recipes live in the CodeBrix.WebPlatform repository's blueprint files.

| Document | Where |
| --- | --- |
| Overview | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/README.md) |
| Complete API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/AGENT-README.txt) |
| Map of every README in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/README-INDEX.txt) |
| Pointer to the recipes | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/BLUEPRINTS-Index.md) |
| The shrinking recipes | [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md) - the release profile, when a build is and is not shrunk, the order of the build steps, the size report, download budgets and compression |
| Split builds | [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md) - splitting an application into pieces, which are always shrunk |
| How the program arrives with the build program | [BLUEPRINTS-ProjectLayoutAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md) |
| The options no sample sets | [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) |
| How the FrontendBuilder uses the program | [CodeBrix.WebPlatform AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt) - SHRINKING, STEP 1 and STEP 3 |
| Runnable usage | [WasmShrinkToolTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/tests/CodeBrix.WebPlatform.WasmShrink.Tests/WasmShrinkToolTests.cs) (shrinking a file, levels, debug information, error handling), [ArgumentBuilderTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/tests/CodeBrix.WebPlatform.WasmShrink.Tests/ArgumentBuilderTests.cs) (the command line built from `WasmShrinkOptions`), [ToolLocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/tests/CodeBrix.WebPlatform.WasmShrink.Tests/ToolLocatorTests.cs) (platform detection and where the program is looked for) |
| Package | [`CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever) |

The package is Apache-2.0, and the license texts of everything compiled into `wasm-opt` sit beside each copy of the program as `LICENSE-*.txt`. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [14 - Building, shrinking and deploying](../14-building-shrinking-and-deploying.md) - the release build this package shrinks, from compiler to server
- [13 - Splitting for size and speed](../13-splitting-for-size-and-speed.md) - making an application smaller and faster beyond shrinking
- [The repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink) - source, tests and the package documentation
