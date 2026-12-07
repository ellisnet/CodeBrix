<sub>[CodeBrix](../../README.md) › [Libraries](README.md) › CodeBrix.WebPlatform.Styling</sub>

# CodeBrix.WebPlatform.Styling

**CodeBrix.WebPlatform.Styling packages the prebuilt standalone Tailwind CSS program for building
CodeBrix.WebPlatform applications, so a build machine needs no Tailwind installed, and no Node.js.** The
program is one executable that turns a Tailwind input stylesheet into the generated stylesheet; each of
five per-platform packages copies it into the output folder of the project that references it, with a
tiny `TailwindTool` class that names it and finds it. A CodeBrix.WebPlatform build program gets it
without asking: the platform's host-tools package for the build machine depends on it, and the build
runs it for the frontend.

| | |
| --- | --- |
| **Repository** | [ellisnet/CodeBrix.WebPlatform.Styling](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling) |
| **Packages** | [`CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever)<br>[`CodeBrix.WebPlatform.Styling.Tailwind4.Sources`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.Sources) |
| **License** | MIT License for the five platform packages; see [License](#license) |
| **Requires** | .NET 10 or later. Each platform package depends on `CodeBrix.WebPlatform.Styling.Tailwind4.Sources` at one exact version, which NuGet brings in; nothing else |
| **Use it from** | CodeBrix.WebPlatform web applications, through the [Styling add-in](../webplatform/add-ins/Styling.md) |
| **Platforms** | Build machines: Linux x64, Linux Arm64, macOS x64 (Intel), macOS Arm64 (Apple Silicon) and Windows x64 - the only platforms the standalone Tailwind CSS program is released for |

## What it does

- Carries the standalone Tailwind CSS v4 program (`tailwindcss`, `tailwindcss.exe` on Windows) for the
  five build platforms, unchanged as released and checked against its published sha256 hashes.
- Copies the program into the referencing project's output folder as `tailwind/<rid>/`, with
  `LICENSE-Tailwind.txt`, `THIRD-PARTY-NOTICES-Tailwind.txt` and a `version.txt` beside it - nothing to
  install and nothing on PATH.
- Gives each package a small static `TailwindTool` class that names the program, its runtime identifier,
  its Tailwind release and its sha256, and finds it below an application's base folder.
- Publishes the complete source of the programs, including the LGPL-licensed source they contain, in the
  `CodeBrix.WebPlatform.Styling.Tailwind4.Sources` package, which travels with every platform package;
  its `TailwindSources` class lists the archives and their sha256 hashes.
- Uses no Node.js and no npm: the program is one executable.

## When to use it

In a CodeBrix.WebPlatform application you do not reference this package yourself. The build program's
host-tools package (`CodeBrix.WebPlatform.FrontendBuilder.<Platform>.ApacheLicenseForever`) depends on
the Styling package of its platform, and [CodeBrix.WebPlatform](CodeBrix.WebPlatform.md)'s
FrontendBuilder uses only that program - for the machine check, for the stylesheet it generates when one
is missing, and on the front of the PATH it hands `dx`. Reference a platform package directly in two
cases: a build program that names its own `dx` and `wasm-bindgen` and references no host-tools package,
and any other .NET build tool that needs the standalone program.

Reference the package of the machine the frontend is BUILT on, not of the machine the application runs
on. A Windows developer building a site that is deployed to Linux needs the WindowsX64 package.

What it does not do:

- It does not build Tailwind: the programs are the released files, unchanged.
- It does not run Tailwind for you; it ships the program and says where it is. FrontendBuilder (or your
  own code) runs it.
- It does not ship Tailwind's npm packages, plugins or a Node.js runtime.
- The `.Sources` package builds nothing; it only carries source archives, which stay in the NuGet package
  folder and are never copied into a build.
- There is no Windows Arm64, musl, FreeBSD or Android package.

## Getting started

```bash
dotnet add package CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever
```

| Build machine | NuGet package ID | Assembly and namespace |
| --- | --- | --- |
| Linux x64 | `CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever` | `CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64` |
| Linux Arm64 | `CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64.MitLicenseForever` | `CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64` |
| macOS x64 (Intel) | `CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64.MitLicenseForever` | `CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64` |
| macOS Arm64 (Apple Silicon) | `CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64.MitLicenseForever` | `CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64` |
| Windows x64 | `CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever` | `CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64` |

The package IDs and the namespaces differ: there is no package named plain
`CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64`. The source package's namespace is
`CodeBrix.WebPlatform.Styling.Tailwind4.Sources`.

Find the packaged program, make it executable, and build a stylesheet with it:

```csharp
using System;
using System.Diagnostics;
using System.IO;
using CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64;

var program = TailwindTool.GetExecutablePath();   // {AppContext.BaseDirectory}/tailwind/linux-x64/tailwindcss
if (!OperatingSystem.IsWindows())
{
    // NuGet records no file permissions: make sure the program is executable.
    File.SetUnixFileMode(program, File.GetUnixFileMode(program) | UnixFileMode.UserExecute);
}

var start = new ProcessStartInfo(program) { WorkingDirectory = "frontend" };
start.ArgumentList.Add("-i");
start.ArgumentList.Add("tailwind.css");
start.ArgumentList.Add("-o");
start.ArgumentList.Add(Path.Combine("assets", "tailwind.css"));
using var process = Process.Start(start);
process.WaitForExit();
```

Notice the permission step: NuGet records no file permissions, so on Linux and macOS the program is made
executable before it is started.

## Key concepts

### What a referencing project gets

A platform package copies its program into the output folder of the project that references it -
normally the build program - and only the first build after a restore copies it:

```text
{output folder}/tailwind/<rid>/tailwindcss        (tailwindcss.exe on Windows)
{output folder}/tailwind/<rid>/LICENSE-Tailwind.txt
{output folder}/tailwind/<rid>/THIRD-PARTY-NOTICES-Tailwind.txt
{output folder}/tailwind/<rid>/version.txt        (the Tailwind release)
```

### TailwindTool

Every platform namespace declares one static class named `TailwindTool`; when a project references more
than one platform package, qualify the name or use an alias.

| Member | What it is |
| --- | --- |
| `TailwindVersion` | The Tailwind CSS release the program comes from |
| `RuntimeIdentifier` | `"linux-x64"`, `"linux-arm64"`, `"osx-x64"`, `"osx-arm64"` or `"win-x64"` |
| `ToolsFolderName` | `"tailwind"` |
| `ExecutableFileName` | `"tailwindcss"` (`"tailwindcss.exe"` in the WindowsX64 package) |
| `ReleaseFileName`, `ReleaseUrl` | The release file's name and where it was downloaded from |
| `Sha256` | The program's sha256, lower-case hex |
| `GetToolDirectory()` / `GetToolDirectory(string)` | `{base}/tailwind/<rid>`, below `AppContext.BaseDirectory` or the folder given |
| `GetExecutablePath()` / `GetExecutablePath(string)` | The program's full path; the file exists when the package was referenced and the build copied it |

The string overloads throw `ArgumentException` for a null or blank argument.

### The program's command line

The program is the standalone Tailwind CSS command line. The usual call, run in the frontend folder, is
`tailwindcss -i <input stylesheet> -o <output stylesheet> [--minify] [--watch]`, and `tailwindcss --help`
prints the release and every option.

### The source package

`CodeBrix.WebPlatform.Styling.Tailwind4.Sources` carries the source of the programs as zip archives under
`sources/v<version>/`, with a `SOURCES-README.txt` that says exactly what each archive holds and how it was
made. Every platform package depends on it at one exact version, so wherever a program is downloaded its
source comes with it. `TailwindSources.All` lists the archives as `SourceArchive` records, each with its
`FileName`, `Sha256`, `Repository` and `Revision`; `TailwindSources.PackageFolder` is the folder inside the
package that holds them.

## Examples

Running the packaged program from a build program, failing clearly when the package is not referenced:

```csharp
using System;
using System.Diagnostics;
using System.IO;
using CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64;

var program = TailwindTool.GetExecutablePath();
if (!File.Exists(program))
{
    throw new InvalidOperationException($"{program} is missing - is the package referenced?");
}

if (!OperatingSystem.IsWindows())
{
    File.SetUnixFileMode(program, File.GetUnixFileMode(program) | UnixFileMode.UserExecute);
}

var start = new ProcessStartInfo(program) { WorkingDirectory = "frontend", UseShellExecute = false };
start.ArgumentList.Add("-i");
start.ArgumentList.Add("tailwind.css");
start.ArgumentList.Add("-o");
start.ArgumentList.Add(Path.Combine("assets", "tailwind.css"));
using var process = Process.Start(start);
process.WaitForExit();
Console.WriteLine(process.ExitCode == 0 ? "stylesheet written" : "tailwindcss failed");
```

Putting the program first on PATH for another tool that looks for `tailwindcss` there, such as the Dioxus
CLI:

```csharp
var start = new ProcessStartInfo("dx");
start.Environment["PATH"] = TailwindTool.GetToolDirectory() + Path.PathSeparator
                            + Environment.GetEnvironmentVariable("PATH");
```

Checking that the copied program is the packaged one:

```csharp
using System.IO;
using System.Security.Cryptography;
using CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64;

using var stream = File.OpenRead(TailwindTool.GetExecutablePath());
var ok = Convert.ToHexStringLower(SHA256.HashData(stream)) == TailwindTool.Sha256;
```

Choosing the package by the runtime identifier of the .NET SDK doing the build, for a build program that
is built on several kinds of machine:

```xml
<ItemGroup Condition="'$(NETCoreSdkRuntimeIdentifier)' == 'linux-x64'">
  <PackageReference Include="CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever" />
</ItemGroup>
<ItemGroup Condition="'$(NETCoreSdkRuntimeIdentifier)' == 'win-x64'">
  <PackageReference Include="CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever" />
</ItemGroup>
```

Reference only the packages of the build machines you use: each one copies a full program into the output
folder.

## Using it in a CodeBrix.WebPlatform application

The application writes its own `tailwind.css` in the frontend folder; the generated stylesheet is
`assets/generated/tailwind.css`, which the frontend names as `asset!("/assets/generated/tailwind.css")`.
Both paths are fixed. `MaterializeAsync` runs the packaged program by its full path when the generated
stylesheet is missing (switch that off with `GenerateMissingStylesheet = false`), and `dx` is started with
the program's folder first on PATH, so it builds the stylesheet with the packaged program during a build
or a hot-reload session. There is no options path and no fallback to a Tailwind installed on the machine;
without the program, the machine check, `BuildAsync` and `ServeAsync` name the package to add.

| Subject | Where |
| --- | --- |
| The add-in in an application: how the build uses it, the tool API, options | [Styling add-in](../webplatform/add-ins/Styling.md) |
| Writing `tailwind.css`, theme tokens, fonts, light and dark, a shared theme | [Components, forms and styling](../webplatform/09-components-forms-and-styling.md) |
| How the packaged Tailwind arrives with the build program and its machine check | [Project architecture and the build program](../webplatform/03-project-architecture-and-the-build-program.md) |
| The recipes | [BLUEPRINTS-StylingAndTheming.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md) and [BLUEPRINTS-ProjectLayoutAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md) in the CodeBrix.WebPlatform repository |

## Pitfalls

- Referencing the package of the machine the application RUNS on instead of the machine the frontend is
  BUILT on.
- Running the program without making it executable first on Linux or macOS. NuGet records no file
  permissions; set `UserExecute` before starting it.
- Looking for the program next to the assembly in the NuGet cache. Use `TailwindTool.GetExecutablePath()`:
  the build copies the program into the output folder, below `tailwind/<rid>/`.
- Expecting `tailwindcss` on PATH. The packages put nothing on PATH; put
  `TailwindTool.GetToolDirectory()` first on the PATH of the process that needs it.
- Installing Tailwind - the npm package or the standalone program - for a CodeBrix.WebPlatform build. The
  platform never uses one installed on the machine.
- Setting `tailwind_input` or `tailwind_output` in a platform frontend's `Dioxus.toml`: the build refuses
  the setting. Naming the generated stylesheet `asset!("/assets/tailwind.css")` instead of
  `asset!("/assets/generated/tailwind.css")`.
- Deleting `THIRD-PARTY-NOTICES-Tailwind.txt` or `LICENSE-Tailwind.txt` from a distribution of the
  program: the licenses of the code inside it require the notices to travel with it.
- Starting the program once per change: `tailwindcss --watch` keeps one process running and rebuilds on
  change.

## Samples and tools in the repository

This repository ships no sample applications; every sample application of the CodeBrix.WebPlatform
family is styled with this package, through the platform's build, and its recipes live in the
CodeBrix.WebPlatform repository's blueprint files, which
[BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/BLUEPRINTS-Index.md)
names.

| Name | What it demonstrates | Where |
| --- | --- | --- |
| Test project | Every `TailwindTool` constant and method for all five packages, finding, preparing and running the program, what a referencing project gets in its output folder, and the source archives | [`tests/CodeBrix.WebPlatform.Styling.Tests`](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/tree/main/tests/CodeBrix.WebPlatform.Styling.Tests) |
| Source zip tool | A .NET 10 file-based program that makes one deterministic source zip; it made the source archives and is not part of any package | [`tools/source-zips`](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/tree/main/tools/source-zips) |
| Reference material | The release's file list and checksums, and the committed source archives the `.Sources` package carries | [`info`](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/tree/main/info) |

## Documentation and source

| Document | Where |
| --- | --- |
| Overview (README) | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/README.md) |
| Complete API guide for every package (ships inside the packages too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/AGENT-README.txt) |
| Where the recipes are | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/BLUEPRINTS-Index.md) |
| Non-package content in the repository | [EXTRAS-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/EXTRAS-README.txt) |
| Map of every document in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/README-INDEX.txt) |
| Tests (worked examples of every API) | [tests/CodeBrix.WebPlatform.Styling.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/tree/main/tests/CodeBrix.WebPlatform.Styling.Tests) |

XML documentation ships alongside each assembly.

## License

The five platform packages are licensed under the MIT License, named in their package IDs
(`.MitLicenseForever`). The program they carry contains code under other licenses too, listed in
`THIRD-PARTY-NOTICES-Tailwind.txt` beside the program, and the `CodeBrix.WebPlatform.Styling.Tailwind4.Sources`
package carries the source archives under their own licenses, summarized in its license file,
`SOURCES-LICENSES.txt`. For the provenance and licensing of open source code included in this library, see
[THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/THIRD-PARTY-NOTICES.txt)
in the repository.

---

**Where to go next**

- [Styling add-in](../webplatform/add-ins/Styling.md) - how a CodeBrix.WebPlatform build uses the packaged Tailwind
- [CodeBrix.WebPlatform](CodeBrix.WebPlatform.md) - the platform whose build program runs it
- [Library catalog](README.md) - every CodeBrix library by topic
- [ellisnet/CodeBrix.WebPlatform.Styling on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling) - source and tests
