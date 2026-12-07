<sub>[CodeBrix](../../README.md) › [Libraries](README.md) › CodeBrix.WebPlatform.WasmShrink</sub>

# CodeBrix.WebPlatform.WasmShrink

**CodeBrix.WebPlatform.WasmShrink is the WebAssembly size optimizer of the CodeBrix.WebPlatform web
application platform.** The package carries the `wasm-opt` program for every supported build platform,
together with a small .NET library, one static class named `WasmShrinkTool`, that finds the copy for the
current machine, makes it runnable and runs it - so a build shrinks the WebAssembly it produces without
anything being installed. It is a build-time package: every CodeBrix.WebPlatform build program already
has it through the platform's FrontendBuilder, and any other .NET build program can reference it to
shrink a `.wasm` file itself.

| | |
| --- | --- |
| **Repository** | [ellisnet/CodeBrix.WebPlatform.WasmShrink](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink) |
| **Packages** | [`CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever) |
| **License** | Apache License 2.0; see [License](#license) |
| **Requires** | .NET 10 or later; no dependencies other than .NET. On Linux, a distribution that uses the GNU C library (Debian-based distributions, for example); musl-based distributions are not supported. No installed `wasm-opt`, no Node.js, no other tool |
| **Use it from** | CodeBrix.WebPlatform web applications, through the [WasmShrink add-in](../webplatform/add-ins/WasmShrink.md) |
| **Platforms** | Build machines: Linux x64 and ARM64, Windows x64, macOS on Apple Silicon and Intel (`linux-x64`, `linux-arm64`, `win-x64`, `osx-arm64`, `osx-x64`) |

## What it does

- Shrinks a WebAssembly file with one call, choosing between the smallest file and the fastest code.
- Keeps or removes debug information, so a development build can still show readable failures.
- Runs the optimizer with any arguments of your own and returns its exit code and output.
- Hands another build tool the optimizer: a folder holding only that program, ready to be placed on
  `PATH`.
- Copies the program for every supported platform beside the application that references it, so nothing
  is installed and the output can be moved to another supported machine.
- Uses no Node.js: nothing in it uses, needs or talks to it.

## When to use it

In a CodeBrix.WebPlatform application you do not reference this package yourself:
[CodeBrix.WebPlatform](CodeBrix.WebPlatform.md)'s FrontendBuilder depends on it, the program is copied
beside the build program, and a Release build of the frontend is shrunk with it. Reference it directly
from a build program of your own that needs to shrink a WebAssembly file, or that starts another build
tool which looks `wasm-opt` up on `PATH`.

It belongs in the program that builds, on the machine that builds. It is not referenced by a backend, is
not deployed with the built web application and has no purpose at run time.

What it does not do:

- It does not compile anything to WebAssembly, and it does not produce the JavaScript glue a browser
  needs. It optimizes an existing file.
- It does not compress files for HTTP (gzip, Brotli). That is a separate step, and in a CodeBrix.WebPlatform
  build the platform does it.
- It ships `wasm-opt` only, not other programs.
- It does not install anything, change `PATH` or touch environment variables.
- It does not run in the browser or on the web server.
- It does not support Linux on RISC-V, Windows on ARM64, musl-based Linux, Android or iOS as build
  machines.

## Getting started

```bash
dotnet add package CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever
```

The package ID carries the license suffix; the assembly and its one namespace do not. There is no package
named plain `CodeBrix.WebPlatform.WasmShrink`, and every public type is in one namespace:

```csharp
using CodeBrix.WebPlatform.WasmShrink;
```

Shrink a file in place with the defaults - the smallest file, debug information removed:

```csharp
using CodeBrix.WebPlatform.WasmShrink;

await WasmShrinkTool.ShrinkAsync("app.wasm", "app.wasm");
```

There is no path to the program anywhere in that call: `WasmShrinkTool` looks for it beside the running
application, where the package copied it when the project was built.

## Key concepts

### The program beside the application

When the referencing project is built, the package copies the programs into its output folder, all
platforms at once - also when the package arrives through another package that depends on it:

```text
<output folder>/wasm-opt/<runtime identifier>/wasm-opt        (.exe on Windows)
<output folder>/wasm-opt/<runtime identifier>/LICENSE-*.txt
```

### WasmShrinkTool

| Member | What it does |
| --- | --- |
| `ToolName` | `"wasm-opt"`, the program's name without an extension |
| `SupportedRuntimeIdentifiers` | The five build platforms |
| `CurrentRuntimeIdentifier` | The current machine, such as `"linux-x64"`, reported even when unsupported |
| `IsSupportedPlatform` | Whether the current machine is one of the five |
| `IsAvailable` | A supported platform AND the program is present; never throws |
| `ExecutableFileName` | `"wasm-opt.exe"` on Windows, `"wasm-opt"` elsewhere |
| `GetExecutablePath()` | The program's full path, given the execute permission first on Linux and macOS |
| `GetToolDirectory()` | The folder holding only the program and its license texts, safe to put on `PATH` |
| `GetToolDirectory(string runtimeIdentifier)` | Another supported platform's folder, for copying that program into a build container |
| `PrependToPath(string existingPath = null)` | A `PATH` value with the tool folder first; changes no environment |
| `RunAsync(arguments, workingDirectory, cancellationToken)` | Runs the program with exactly those arguments; a non-zero exit code is returned, not thrown |
| `GetVersionAsync()` | The program's version line |
| `ShrinkAsync(inputPath, outputPath, options, cancellationToken)` | Shrinks a binary `.wasm` or text `.wat` input into a binary output; input and output may be the same path |

### Options and levels

`WasmShrinkOptions` has three members: `Level` (a `WasmShrinkLevel`, default `Oz`), `KeepDebugInfo`
(default false: `--strip-debug`; true: `--debuginfo`, which keeps function names) and
`AdditionalArguments`, extra arguments placed after those. The command line `ShrinkAsync` builds is
`<input> <level switch> <--strip-debug | --debuginfo> <additional...> -o <output>`.

| Level | Optimizes for |
| --- | --- |
| `O0` | No optimization passes |
| `O1` | Quick and light |
| `O2` | Most optimizations, speed |
| `O3` | More thorough, speed |
| `O4` | Most thorough, speed |
| `Os` | Smaller file |
| `Oz` | Smallest file (the default) |

### Results and errors

`RunAsync` returns a `WasmShrinkResult` with `ExitCode`, `StandardOutput`, `StandardError` (where the
optimizer reports errors) and `Succeeded`; it does not throw on a failed run. `ShrinkAsync` and
`GetVersionAsync` throw `WasmShrinkException` when the program reports a failure, with its error output in
the message. `WasmShrinkException` is also thrown when the platform is not supported, the program is not
beside the application, it cannot be made executable or it cannot be started. `ShrinkAsync` throws
`FileNotFoundException` for a missing input and `ArgumentException` for an empty path.

## Examples

Choosing what to optimize for: the fastest code, function names kept, one extra feature switch.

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

Shrinking only for a release build, and reporting the sizes:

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

Handing the optimizer to another build tool through `PATH`:

```csharp
using System.Diagnostics;
using CodeBrix.WebPlatform.WasmShrink;

var startInfo = new ProcessStartInfo("my-build-tool") { UseShellExecute = false };
startInfo.ArgumentList.Add("build");
startInfo.Environment["PATH"] = WasmShrinkTool.PrependToPath();
using var process = Process.Start(startInfo);
await process.WaitForExitAsync();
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

<details>
<summary>A minimum console program that shrinks one file</summary>

`shrink.csproj`:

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

`Program.cs`:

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

</details>

## Using it in a CodeBrix.WebPlatform application

The platform's build decides when a frontend is shrunk, through the build program's `Shrink` option:

| `Shrink` | Effect |
| --- | --- |
| `null` (the default) | A Release build is shrunk, a Debug build is not |
| `true` | A Debug build is shrunk too |
| `false` | A Release build is not shrunk either, and no `wasm-opt` is needed |

A Release build is shrunk by `dx` itself, because `dx` names the files after their content AFTER
shrinking; shrinking later would leave names that do not match. When `wasm-opt` fails, `BuildAsync` fails
the build rather than keeping the unshrunk file. How hard the optimizer works is set in the frontend's
`Dioxus.toml` (`[web.wasm_opt]`; level `"z"`, the smallest file, when unset). An application built with
code splitting is ALWAYS shrunk - the main file and every piece, in a Debug build too.

| Subject | Where |
| --- | --- |
| The add-in in an application: when a build is shrunk, the tool API, options | [WasmShrink add-in](../webplatform/add-ins/WasmShrink.md) |
| Release builds, the size report, budgets and compression | [Building, shrinking and deploying](../webplatform/14-building-shrinking-and-deploying.md) |
| Split applications, always shrunk, and measuring them | [Splitting for size and speed](../webplatform/13-splitting-for-size-and-speed.md) |
| The recipes | [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md), [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md) and [BLUEPRINTS-ProjectLayoutAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md) in the CodeBrix.WebPlatform repository |

## Pitfalls

- "wasm-opt ... was not found at ...": the `wasm-opt` folder is copied when the REFERENCING project is
  built. Rebuild it, and when you copy your build program somewhere else, copy the `wasm-opt` folder with
  it. A platform the package does not include gives the same message.
- Referencing the package from the backend or the web application. It is a build-time package; reference
  it only from the program that builds.
- Passing one string with several arguments (`"-Oz --strip-debug"`). Each argument is its own item in the
  list.
- Expecting `RunAsync` to throw on failure. It returns the exit code; check `Succeeded`. `ShrinkAsync` is
  the one that throws.
- A module that uses a WebAssembly feature the optimizer has not been told about fails validation. Add the
  matching `--enable-...` switch through `AdditionalArguments`.
- Removing debug information (the default) also removes function names. Set `KeepDebugInfo = true` when
  readable browser stack traces matter.
- A read-only application folder on Linux or macOS: the first call must be able to give the program the
  execute permission. Build into a writable folder, or set the permission yourself (`chmod +x`).
- Publishing the build program as a single file: the `wasm-opt` folder still has to sit beside the
  published program.
- Another `wasm-opt` elsewhere on `PATH` is a different copy. Put this package's folder FIRST, as
  `PrependToPath` does, so it is the one used.
- Shrinking after a file name has been derived from the file's content (a hash in the name for browser
  caching) leaves a name that does not match the contents. Shrink first.
- Shrinking a large file at `Oz` or `O4` takes noticeable time: do it for release builds, and skip it (or
  use `O1`) while developing. The program uses several processor cores by itself, so running many copies
  at once gains little.

## Samples and tools in the repository

This repository ships no sample applications: the `wasm-opt` it provides reaches an application through
the platform's build, which shrinks the WebAssembly of every sample application of the
CodeBrix.WebPlatform family. Its recipes live in the CodeBrix.WebPlatform repository's blueprint files,
which [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/BLUEPRINTS-Index.md)
names.

| Name | What it demonstrates | Where |
| --- | --- | --- |
| Test project | Shrinking a file, levels, debug information and error handling; the command line built from `WasmShrinkOptions`; platform detection and where the program is looked for | [`tests/CodeBrix.WebPlatform.WasmShrink.Tests`](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/tree/main/tests/CodeBrix.WebPlatform.WasmShrink.Tests) |
| The native build tooling | Everything needed to rebuild the `wasm-opt` programs from the repository alone: the vendored source, the build scripts and container definitions for each platform, and the build records | [`tools/binaryen-native-tools`](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/tree/main/tools/binaryen-native-tools) |
| The built programs | The finished `wasm-opt` programs, committed; the program and its license texts are what the package carries | [`native_libraries`](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/tree/main/native_libraries) |

## Documentation and source

| Document | Where |
| --- | --- |
| Overview (README) | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/README.md) |
| Complete API guide (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/AGENT-README.txt) |
| Where the recipes are | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/BLUEPRINTS-Index.md) |
| Non-package content in the repository | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/EXTRAS-README.txt) |
| Map of every document in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/README-INDEX.txt) |
| Tests (worked examples of every API) | [tests/CodeBrix.WebPlatform.WasmShrink.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/tree/main/tests/CodeBrix.WebPlatform.WasmShrink.Tests) |

XML documentation ships alongside the assembly.

## License

CodeBrix.WebPlatform.WasmShrink is licensed under the Apache License 2.0, and the license is also named in
the package ID (`CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever`). For the provenance and licensing of
open source code included in this library, see
[THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/THIRD-PARTY-NOTICES.txt)
in the repository.

---

**Where to go next**

- [WasmShrink add-in](../webplatform/add-ins/WasmShrink.md) - how a CodeBrix.WebPlatform build shrinks its WebAssembly
- [Building, shrinking and deploying](../webplatform/14-building-shrinking-and-deploying.md) - release builds, size and deployment
- [Library catalog](README.md) - every CodeBrix library by topic
- [ellisnet/CodeBrix.WebPlatform.WasmShrink on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink) - source and tests
