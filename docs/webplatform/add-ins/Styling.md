<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › Styling</sub>

# Styling

**The packaged Tailwind: the standalone Tailwind CSS program as NuGet packages, one per build machine, so a machine that builds a CodeBrix.WebPlatform frontend needs no Tailwind installed and no Node.js.** Every platform frontend is styled with Tailwind utility classes written in its Rust components. The build turns the frontend's own `tailwind.css` into one generated stylesheet that holds exactly the classes the Rust source uses - and the program that does it arrives with the build program's packages, is found by the platform's build library, and is run by it. This page covers how the program reaches the build, what the build does with `tailwind.css`, how to write that file and the class names in Rust so the scanner sees them, and the packages' own small API for a build program that runs the program itself.

| | |
| --- | --- |
| **Packages** | `CodeBrix.WebPlatform.Styling.Tailwind4.<Platform>.MitLicenseForever` for the five build machines (LinuxX64, LinuxArm64, MacOSX64, MacOSArm64, WindowsX64), and [`CodeBrix.WebPlatform.Styling.Tailwind4.Sources`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.Sources), which every platform package depends on |
| **Adds** | The standalone Tailwind program, copied beside the build program as `tailwind/<rid>/tailwindcss` (`tailwindcss.exe` on Windows); one static class, `TailwindTool`, per platform package; `TailwindSources` and `SourceArchive` in the `.Sources` package |
| **Requires** | .NET 10 or later. A build machine that is one of the five platforms the standalone program is released for: Linux x64 and Arm64, macOS x64 (Intel) and Arm64 (Apple Silicon), Windows x64 |
| **Used by** | The build program only. Nothing from these packages is part of the built site, the backend or the deployed application |

## What it is

The standalone Tailwind CSS program is one executable that turns a Tailwind input stylesheet into the generated stylesheet, with no Node.js or npm. The Styling packages carry that program exactly as Tailwind Labs releases it: the release files are downloaded when the packages are built and checked against their published sha256 hashes. A platform package copies its program into the output folder of the project that references it - normally the build program that calls `CodeBrix.WebPlatform.FrontendBuilder` - and puts nothing on PATH.

| Build machine | Package ID | Assembly and namespace |
| --- | --- | --- |
| Linux x64 | [`CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever) | `CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64` |
| Linux Arm64 | [`CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64.MitLicenseForever) | `CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64` |
| macOS x64 (Intel) | [`CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64.MitLicenseForever) | `CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64` |
| macOS Arm64 (Apple Silicon) | [`CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64.MitLicenseForever) | `CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64` |
| Windows x64 | [`CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever) | `CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64` |

These five are the only platforms the standalone program is released for: there is no Windows Arm64, musl, FreeBSD or Android package. The package IDs and the namespaces differ - there is no package named plain `CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64`.

A platform package puts four files beside the referencing project's output:

```text
{output folder}/tailwind/<rid>/tailwindcss        (tailwindcss.exe on Windows)
{output folder}/tailwind/<rid>/LICENSE-Tailwind.txt
{output folder}/tailwind/<rid>/THIRD-PARTY-NOTICES-Tailwind.txt
{output folder}/tailwind/<rid>/version.txt        (the Tailwind release)
```

The `.Sources` package carries the source of the programs as zip archives under `sources/v<version>/`: the complete source of the programs, including the LGPL-licensed source they contain. Nothing from it is copied into a build; the archives stay in the NuGet package folder. It is there because the source has to travel with the program, which is why every platform package depends on it at one exact version.

## Add it to your application

A platform application never references a Styling package itself. The build program references the FrontendBuilder and the **host-tools package** of the machine it is built on, and each host-tools package depends on the Styling package of the same platform. Nothing in the build program names Tailwind: the FrontendBuilder finds the program beside the build program, checks it and runs it.

| Host-tools package (the build program references it) | Brings |
| --- | --- |
| [`CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever) | dx, wasm-bindgen and `CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever` |
| [`CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.LinuxArm64.ApacheLicenseForever) | dx, wasm-bindgen and the LinuxArm64 Styling package |
| [`CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.WindowsX64.ApacheLicenseForever) | dx, wasm-bindgen and the WindowsX64 Styling package |
| [`CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSArm64.ApacheLicenseForever) | dx, wasm-bindgen and the MacOSArm64 Styling package |
| [`CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.FrontendBuilder.MacOSX64.ApacheLicenseForever) | dx, wasm-bindgen and the MacOSX64 Styling package |

A build program that is built on more than one kind of machine names all five, each only on its own platform, so it restores everywhere and downloads only the programs of the machine it runs on. The CodeBrix.WebPlatform AGENT-README gives the item group for one platform:

```xml
<ItemGroup Condition="$([MSBuild]::IsOSPlatform('Linux')) And
    '$([System.Runtime.InteropServices.RuntimeInformation]::ProcessArchitecture)' == 'X64'">
  <PackageReference Include="CodeBrix.WebPlatform.FrontendBuilder.LinuxX64.ApacheLicenseForever" />
</ItemGroup>
```

The same group follows with `'Linux'` / `'Arm64'` for LinuxArm64, `'Windows'` / `'X64'` for WindowsX64, `'OSX'` / `'Arm64'` for MacOSArm64 and `'OSX'` / `'X64'` for MacOSX64. Use the same version for FrontendBuilder and the host-tools package; they are published together. Every sample build program in the [CodeBrix.WebPlatform repository](https://github.com/ellisnet/CodeBrix.WebPlatform) carries these five conditional groups, and none of them references a Styling package itself.

That is the whole set-up. What a developer installs to build a platform application is the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for - no Tailwind, no Node.js, no npm. This is the sample's own documentation of it, from [samples/ApplicationSplitter/MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/MAINTAINER-README.txt), adapted:

```text
What must be installed (the build program checks and tells you; it installs
nothing): the .NET ... SDK; Rust (rustup) at the platform's minimum version
or later with the WebAssembly target (`rustup target add
wasm32-unknown-unknown`). No C compiler, and no Tailwind: dx and
wasm-bindgen come prebuilt in the host-tools package, and the standalone
Tailwind program in its Styling package dependency.
```

> [!IMPORTANT]
> Reference the host-tools package of the machine that BUILDS the frontend, not of the server the site is deployed to. A Windows developer building a site that is deployed to Linux needs the WindowsX64 package.

## Using it

### What the build does with the program

The FrontendBuilder uses ONLY the packaged program. There is no options path for Tailwind and no fallback to a Tailwind installed on the machine; a Tailwind on PATH is never looked at. On Linux and macOS the program is given the execute permission if it lacks it, because a NuGet package records no file permissions.

| Build program command | Library call | What happens with Tailwind |
| --- | --- | --- |
| `check` | `CheckPrerequisitesAsync` | Reports a `Tailwind` item: the packaged program is beside the build program and answers `--help` with its version. When it is missing, the item names the package to add |
| `generate` | `MaterializeAsync` | Runs the program once, by its full path, when the generated stylesheet is missing |
| `build`, `serve` | `BuildAsync`, `ServeAsync` | Start dx with `tailwind/<rid>/` FIRST on PATH, so the `tailwindcss` dx runs is always the packaged one. They refuse to start, with a message beginning "The build cannot start: ..." (or "dx serve cannot start: ..."), when the packaged program is missing or does not start |

That refusal is deliberate: a build program without the packaged Tailwind gets one clear sentence that names the missing package, not dx's "Failed to hash asset .../assets/generated/tailwind.css" - and never a build that quietly keeps an old generated stylesheet. [03 - Project architecture and the build program](../03-project-architecture-and-the-build-program.md) covers the four commands and the check in full.

The FrontendBuilder names the packaged program with one class of its own, in `CodeBrix.WebPlatform.FrontendBuilder.Tools`:

```csharp
public sealed class PackagedTailwind   // CodeBrix.WebPlatform.FrontendBuilder.Tools
{
    public const string FolderName = "tailwind";
    public const string ProgramName = "tailwindcss";   // .exe on Windows
    public static string GetPackageId(string runtimeIdentifier);
        // for "linux-x64":
        // "CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever";
        // null for a machine the platform does not build on
    public string Path, Directory, RuntimeIdentifier;
}
```

The prerequisite report exposes what it found as `PrerequisiteReport.Tailwind` (a `PackagedTailwind`, null when the program was not found or did not start) and `PrerequisiteReport.TailwindVersion`.

### The two fixed files: tailwind.css and the generated stylesheet

Every frontend folder that uses Tailwind has two files at fixed paths, and neither path is an option:

| File | What it is |
| --- | --- |
| `<frontend>/tailwind.css` | The developer's input stylesheet. Committed. When it does not exist, the frontend does not use Tailwind |
| `<frontend>/assets/generated/tailwind.css` | The generated stylesheet. Build output: `assets/generated/` carries its own `.gitignore`, written by Materialize, Build and Serve, so the application needs no ignore rule for it |

The two moments the program runs are different on purpose. During a build, dx rewrites the generated stylesheet every time, with the packaged program first on its PATH. `MaterializeAsync` writes it only when it is MISSING, by running `tailwindcss -i <input> -o <output>` in the frontend folder, so that plain `cargo check` works on a fresh clone; an existing stylesheet is never touched by Materialize. The step costs nothing on every later Materialize.

The root component names the generated file as an asset. This is the line from [samples/WorkSite/frontend/src/main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
/// The stylesheet the platform generates with Tailwind (build output, in assets/generated/).
const TAILWIND_CSS: Asset = asset!("/assets/generated/tailwind.css");
```

Notice the path: `/assets/generated/tailwind.css`, never `/assets/tailwind.css`. The sample's maintainer notes explain why a fresh clone depends on Materialize, from [samples/WorkSite/MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/MAINTAINER-README.txt):

```text
A FRESH CLONE: the frontend does not compile, with cargo or with dx, until
`generate` has written src/generated, platform/ and .cargo/ - and the
Tailwind stylesheet main.rs names (assets/generated/tailwind.css), which the
platform's Materialize writes with the packaged Tailwind when it is missing.
```

The frontend's `Dioxus.toml` stays free of any Tailwind setting. WorkSite's sets only the page title, from [samples/WorkSite/frontend/Dioxus.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/Dioxus.toml):

```toml
# Settings for `dx` (the Dioxus build tool). Only the page title is set here (it fills
# `{app_title}` in index.html); everything else keeps dx's defaults.
[application]
name = "WorkSite"

[web.app]
title = "WorkSite"
```

Setting `tailwind_input` or `tailwind_output` in `Dioxus.toml` to anything else makes `MaterializeAsync` fail first, with nothing written, and makes `BuildAsync` and `ServeAsync` fail before dx starts ("... so that setting cannot be used: remove it from the file"). Do not set either at all.

### What Materialize reports about the stylesheet

When the packaged program is not beside the build program, or it fails, Materialize does NOT fail. The result says what happened, and the message is also written to the options' `Output`. Three members of `MaterializeResult` carry it:

| Member | Meaning |
| --- | --- |
| `Stylesheet` | A `StylesheetOutcome` (below) |
| `StylesheetMessage` | A sentence fit to show |
| `StylesheetMissing` | The stylesheet is missing and was not generated: cargo fails on the `asset!()` until a build has run |

The outcomes, from the CodeBrix.WebPlatform AGENT-README (the enum lives in `CodeBrix.WebPlatform.FrontendBuilder.Stylesheet`):

```csharp
public enum StylesheetOutcome   // CodeBrix.WebPlatform.FrontendBuilder.Stylesheet
{
    Generated,                   // it was missing; Tailwind wrote it
    AlreadyPresent,              // left alone
    NotApplicable,               // no input stylesheet: no Tailwind here
    SwitchedOff,                 // GenerateMissingStylesheet = false
    SkippedTailwindNotAvailable, // missing: no packaged Tailwind beside the program
    SkippedTailwindFailed,       // missing: Tailwind ran and failed
}
```

`SkippedTailwindNotAvailable` is the outcome behind "Asset at /assets/generated/tailwind.css doesn't exist" from cargo after `generate`. The fix: reference the machine's host-tools package (it brings the Styling package), build the build program, and materialize again.

### Writing tailwind.css

The smallest input stylesheet is two lines: import Tailwind, and name the Rust sources the class names live in. This is the whole file of the SoundAndPicture sample, from [samples/SoundAndPicture/frontend/tailwind.css](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/tailwind.css):

```css
@import "tailwindcss";
@source "./src/**/*.rs";
```

The `@source` line is what makes Tailwind read the Rust files. Tailwind looks for class names in every file of the frontend folder that a `.gitignore` does not exclude, and every folder the build writes (`target/`, `assets/generated/`) carries its own `.gitignore` - so Tailwind never reads class names out of build output, and no ignore rule of the application's is needed.

Anything a class cannot say goes into `tailwind.css` as plain CSS, which Tailwind passes through unchanged. WorkSite gives itself its own typeface that way: a `@font-face` rule with a fixed absolute address, and an `@theme` block that sets Tailwind's `--font-sans` variable, so every `font-sans` text picks the face up. From [samples/WorkSite/frontend/tailwind.css](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/tailwind.css):

```css
@import "tailwindcss";
@source "./src/**/*.rs";

/* WorkSite's typeface: Roboto, the variable font (every weight from 100 to 900 in one file), from
   assets/fonts/. That folder is copied into the site under its own name, without dx's hash
   (main.rs declares it as a folder asset), so this address is fixed. The font comes from this
   site, which the Content-Security-Policy allows (no font-src: default-src 'self' covers it). */
@font-face {
  font-family: "Roboto";
  src: url("/assets/fonts/Roboto.ttf") format("truetype");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

@theme {
  --font-sans: "Roboto", sans-serif;
}
```

An application may supply and use its own fonts - that is intended and supported. It carries each font file and its license file itself, side by side in an assets folder; the libraries themselves use only fonts that ship in a CodeBrix.* NuGet package. `@theme` is also where color, spacing and type-scale tokens go, `@utility` names a composed style, and `@import` of a local file shares one theme between several frontends - all of it the syntax of the Tailwind the Styling packages carry, run by the build, never a Tailwind installed on the machine. [09 - Components, forms and styling](../09-components-forms-and-styling.md) teaches theme tokens, fonts, light and dark looks and a shared design system in full.

### A stylesheet several frontends share

A frontend's `tailwind.css` sees only its own folder. A shared crate of Rust code outside the frontend folder needs an `@source` line of its own, the path relative to `tailwind.css`, or the shared components' class names are never generated. The CodeBrix.WebPlatform AGENT-README gives the shape:

```css
@import "tailwindcss";
@source "../shared/src";
```

The blueprints show the pattern for a whole set of frontends that also share one theme file. This is a pattern - no application in the repository contains it - from [BLUEPRINTS-StylingAndTheming.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md) ("Import one theme file into every frontend's Tailwind input"):

```css
/* frontends/park/tailwind.css (the same four lines in every frontend) */
/* The Tailwind INPUT of this frontend. The theme is the ONE master shared by the frontends,
   imported from frontends/shared/theme.css. Class names are read from this frontend's Rust and
   from the shared path crate (outside this folder, hence its @source line). The generated
   stylesheet is assets/generated/tailwind.css, written by the build. */
@import "tailwindcss";
@import "../shared/theme.css";
@source "./src/**/*.rs";
@source "../shared/src/**/*.rs";
```

Notice that each frontend still gets its own `assets/generated/tailwind.css`, holding only the classes that frontend and the shared crate use. The theme file is imported, never copied. [13 - Splitting for size and speed](../13-splitting-for-size-and-speed.md) covers several frontend applications behind one backend.

### Class names the scanner can see

This is the one rule every component follows. Tailwind reads the source files as text and generates a class only when its complete name appears somewhere. A name assembled at run time - `format!("w-[{}%]", n)`, `format!("bg-{colour}-600")` - is never generated, and the element silently goes unstyled.

Keep whole class names in the source, in one of a few shapes. The first is a named constant per look, as in the ControlGallery sample's [samples/ControlGallery/frontend/src/ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/ui.rs) in the CodeBrix.WebPlatform.PlayTest repository:

```rust
/// The class of a button.
pub const BUTTON: &str = "rounded-md bg-sky-700 px-3 py-1 text-sm text-white hover:bg-sky-600 disabled:bg-slate-400";

/// The class of a text input.
pub const INPUT: &str = "rounded border border-slate-400 bg-white px-2 py-1 text-sm text-slate-900 dark:bg-slate-800 dark:text-slate-100";

/// The class of a read-out line.
pub const READOUT: &str = "font-mono text-sm";

/// The class of a link in a page's text.
pub const LINK: &str = "text-sky-800 underline dark:text-sky-300";
```

The second is a condition whose arms are both complete lists, from the GraphicsDemo sample's [samples/GraphicsDemo/frontends/graphics/src/page_scene.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/frontends/graphics/src/page_scene.rs) in the CodeBrix.WebPlatform.WebGpu repository:

```rust
    let canvas_class = if hidden() { "invisible absolute inset-0 block h-full w-full touch-none select-none" } else { "absolute inset-0 block h-full w-full touch-none select-none" };
```

The third maps a value from data to classes with an exhaustive match that returns whole names, with a fallback for an unknown value. From WorkSite's [samples/WorkSite/frontend/src/util/colors.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/colors.rs):

```rust
//! The client colours from the API contract and the Tailwind classes for each. Every class is
//! written out in full so Tailwind's scanner finds it; never build these names at run time.

/// Background, text and ring classes for a client badge.
pub fn badge_classes(color: &str) -> &'static str {
    match color {
        "red" => "bg-red-50 text-red-700 ring-red-600/20",
        "orange" => "bg-orange-50 text-orange-700 ring-orange-600/20",
        "amber" => "bg-amber-50 text-amber-800 ring-amber-600/25",
        "green" => "bg-green-50 text-green-700 ring-green-600/20",
        "teal" => "bg-teal-50 text-teal-700 ring-teal-600/20",
        "sky" => "bg-sky-50 text-sky-700 ring-sky-600/20",
        "indigo" => "bg-indigo-50 text-indigo-700 ring-indigo-600/20",
        "violet" => "bg-violet-50 text-violet-700 ring-violet-600/20",
        "pink" => "bg-pink-50 text-pink-700 ring-pink-600/20",
        _ => "bg-slate-100 text-slate-700 ring-slate-500/20",
    }
}
```

Notice the module's first comment: it tells the next developer not to "simplify" the match into a `format!`. Interpolation is fine when what is interpolated is itself a complete class list defined as a literal (`class: "{BUTTON} mt-6"`); it is wrong when the pieces are fragments of one class name. A value that varies continuously, such as a percentage, cannot have a class per value: snap it to a fixed set of whole classes, or set the one property at run time through the element's style object.

> [!TIP]
> Say it in the module's first doc comment - "Class lists are complete literals so that Tailwind finds every name" - as WorkSite and the ApplicationSplitter frontends do. A test that walks every value of a data-driven table, like WorkSite's `every_contract_colour_has_its_own_classes`, catches the value someone forgot to add.

### The stylesheet under the security policy

Every sample backend sends a Content-Security-Policy with `style-src 'self'`: stylesheets from the site itself only, and no inline styles - no `style` attributes, no `<style>` elements. The generated Tailwind stylesheet is a file of the built site, linked by `document::Stylesheet`, so it is allowed. This is the policy of the SoundAndPicture sample, from [samples/SoundAndPicture/backend/SoundAndPicture.Api/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Api/Program.cs):

```csharp
    public const string ContentSecurityPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; "
        + "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'";
```

Under this policy the styling of a page is classes and the rules in `tailwind.css`, nothing else. A stylesheet or a font from another site is refused; bring the file into the site. A font from the site itself needs nothing more, because `default-src 'self'` covers it. [11 - Security and sign-in](../11-security-and-sign-in.md) explains the whole policy.

### The stylesheet's name between builds

A Release build names the generated stylesheet after its content, so the browser can keep it. That name stays the same from build to build unless a change adds or removes a class, because Tailwind skips the build's own files. A change to Rust code that uses only classes already in the stylesheet leaves the stylesheet's name - and the visitor's cached copy - as it was.

## The tool's own API

A platform build program never calls the Styling packages' API: the FrontendBuilder does everything above. The API is for a build program of your own that runs the program directly, or that wants to check or report on it. No sample application does this; the [Styling AGENT-README](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/AGENT-README.txt) documents it in its CORE API REFERENCE and COMPLETE EXAMPLES sections.

### Referencing a Styling package directly

Reference the package of the machine the frontend is BUILT on:

```bash
dotnet add package CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever
```

A build program that is built on several kinds of machine can choose the package with an MSBuild condition on the runtime identifier of the .NET SDK doing the build. This is the Styling AGENT-README's form:

```xml
<ItemGroup Condition="'$(NETCoreSdkRuntimeIdentifier)' == 'linux-x64'">
  <PackageReference Include="CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever" />
</ItemGroup>
<ItemGroup Condition="'$(NETCoreSdkRuntimeIdentifier)' == 'win-x64'">
  <PackageReference Include="CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64.MitLicenseForever" />
</ItemGroup>
```

This direct reference is also what a platform build program needs when it names its own dx and wasm-bindgen (`DxPath` and `WasmBindgenPath` in the options) and references no host-tools package: without a host-tools package nothing else brings the Styling package. No sample does this.

The usings, one namespace per package:

```csharp
using CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64;    // TailwindTool for linux-x64
using CodeBrix.WebPlatform.Styling.Tailwind4.LinuxArm64;  // TailwindTool for linux-arm64
using CodeBrix.WebPlatform.Styling.Tailwind4.MacOSX64;    // TailwindTool for osx-x64
using CodeBrix.WebPlatform.Styling.Tailwind4.MacOSArm64;  // TailwindTool for osx-arm64
using CodeBrix.WebPlatform.Styling.Tailwind4.WindowsX64;  // TailwindTool for win-x64
using CodeBrix.WebPlatform.Styling.Tailwind4.Sources;     // TailwindSources, SourceArchive
```

Every platform namespace declares a class named `TailwindTool`. When a project references more than one platform package, qualify the name or use an alias.

### TailwindTool

`TailwindTool` is a static class, one per platform package, that names the program and finds it below an application's base folder.

| Member | What it gives |
| --- | --- |
| `TailwindVersion` | The Tailwind CSS release the program comes from (a constant) |
| `RuntimeIdentifier` | `"linux-x64"`, `"linux-arm64"`, `"osx-x64"`, `"osx-arm64"` or `"win-x64"` |
| `ToolsFolderName` | `"tailwind"` |
| `ExecutableFileName` | `"tailwindcss"` (`"tailwindcss.exe"` in the WindowsX64 package) |
| `ReleaseFileName` | The release file's name, for example `"tailwindcss-linux-x64"` |
| `ReleaseUrl` | Where the release file was downloaded from |
| `Sha256` | The program's sha256, lower-case hex |
| `GetToolDirectory(string applicationBaseDirectory)` | `{applicationBaseDirectory}/tailwind/<rid>`; throws `ArgumentException` for a null or blank argument |
| `GetToolDirectory()` | The same below `AppContext.BaseDirectory` |
| `GetExecutablePath(string applicationBaseDirectory)` | `{applicationBaseDirectory}/tailwind/<rid>/<ExecutableFileName>`; throws `ArgumentException` for a null or blank argument. The file exists when the package was referenced and the build copied it |
| `GetExecutablePath()` | The same below `AppContext.BaseDirectory` |

The program itself is the standalone Tailwind CSS command line. The usual call, run in the frontend folder:

```text
tailwindcss -i <input stylesheet> -o <output stylesheet> [--minify] [--watch]
```

`tailwindcss --help` prints the release in its first line, and every option.

### Run the packaged program from a build program

This is the complete example from the Styling AGENT-README: find the program, make it executable on Linux and macOS, and build a stylesheet in the frontend folder.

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

Notice the `SetUnixFileMode` call: NuGet records no file permissions, so the program may come out of the package without its executable bit. Notice also that the example writes to an output path of its own choosing - in a platform frontend the generated stylesheet's path is fixed at `assets/generated/tailwind.css`, and the FrontendBuilder owns it.

### Put the program first on PATH for another tool

A tool that looks for `tailwindcss` on PATH - such as the Dioxus CLI built without downloads - finds the packaged one when its folder comes first. The packages put nothing on PATH themselves.

```csharp
var start = new ProcessStartInfo("dx");
start.Environment["PATH"] = TailwindTool.GetToolDirectory() + Path.PathSeparator
                            + Environment.GetEnvironmentVariable("PATH");
```

This is exactly what the FrontendBuilder does for dx's process, so a platform build program never needs it.

### Check that the copied program is the packaged one

```csharp
using System.IO;
using System.Security.Cryptography;
using CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64;

using var stream = File.OpenRead(TailwindTool.GetExecutablePath());
var ok = Convert.ToHexStringLower(SHA256.HashData(stream)) == TailwindTool.Sha256;
```

### List the source archives

`TailwindSources`, in the `.Sources` package, lists the archives the package carries. Each is a `SourceArchive` record.

| Member of `TailwindSources` | What it gives |
| --- | --- |
| `TailwindVersion` | The Tailwind CSS release the archives are the source of |
| `PackageFolder` | The folder inside the package holding the archives and `SOURCES-README.txt` (`"sources/v" + TailwindVersion`) |
| `Tailwind`, `Bun`, `WebKit`, `TinyCC` | One `SourceArchive` each |
| `All` | The four, in that order |

`SourceArchive` carries `FileName` (the archive's file name inside `PackageFolder`), `Sha256` (lower-case hex), `Repository` (the repository the source was taken from) and `Revision` (the git tag or commit it was taken at).

```csharp
using CodeBrix.WebPlatform.Styling.Tailwind4.Sources;

foreach (var archive in TailwindSources.All)
{
    Console.WriteLine($"{TailwindSources.PackageFolder}/{archive.FileName}  {archive.Repository} @ {archive.Revision}");
}
```

The archives are not copied into a build; they stay in the NuGet package folder.

### The smallest program that uses it

A console build program for a Linux x64 build machine, from the Styling AGENT-README's MINIMUM VIABLE PROJECT TEMPLATE:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever" />
  </ItemGroup>
</Project>
```

```csharp
using System;
using CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64;

Console.WriteLine($"Tailwind {TailwindTool.TailwindVersion}: {TailwindTool.GetExecutablePath()}");
```

## Options no sample sets

Every sample relies on the defaults. These are the documented choices no sample application makes, each with where it is documented:

| Option | What it does | Documented in |
| --- | --- | --- |
| `GenerateMissingStylesheet = false` | `MaterializeAsync` does not write a missing stylesheet; the result's `Stylesheet` is `SwitchedOff` | CodeBrix.WebPlatform AGENT-README, FRONTENDBUILDER API REFERENCE: BUILDING A FRONTEND (STEP 2) |
| Running the program from your own build program | `TailwindTool.GetExecutablePath()`, `GetToolDirectory()`, the `-i`, `-o`, `--minify` and `--watch` arguments, the `TailwindTool.Sha256` check | Styling AGENT-README, CORE API REFERENCE and COMPLETE EXAMPLES |
| Listing the source archives | `TailwindSources.All` | Styling AGENT-README, CORE API REFERENCE |
| Referencing the Styling package directly | For a build program that brings its own dx and wasm-bindgen and no host-tools package | Styling AGENT-README, INSTALLATION |

The defaults are the right choice for an application: keep `GenerateMissingStylesheet` on, so a fresh clone compiles after one `generate`.

## Performance

- Each platform package is large: the program is a single executable. Reference only the packages of the build machines you use - the five conditional groups do exactly that - because referencing all five copies all five programs into the output folder.
- The program is copied with PreserveNewest, so only the first build after a restore copies it.
- `tailwindcss --watch` keeps one process running and rebuilds on change, which is much faster than starting the program for every change. A platform frontend's `serve` command already rebuilds through dx.

## Pitfalls

- **Referencing the package of the machine the application RUNS on** instead of the machine the frontend is BUILT on.
- **Installing Tailwind** - the npm package or the standalone program. The platform brings the standalone program in the host-tools package's Styling dependency and never uses one installed on the machine; nothing here uses Node.js.
- **Expecting `tailwindcss` on PATH.** The packages put nothing on PATH. In your own build program, put `TailwindTool.GetToolDirectory()` first on the PATH of the process that needs it.
- **Running the program without making it executable first** on Linux or macOS. NuGet records no file permissions; set `UserExecute` before starting it. The FrontendBuilder does this for you.
- **Looking for the program next to the assembly in the NuGet cache.** Use `TailwindTool.GetExecutablePath()`: the build copies the program into the output folder, below `tailwind/<rid>/`.
- **A class name assembled at run time** (`format!("bg-{color}-500")`). It is never generated and the element is silently unstyled. Keep whole names in the source.
- **A shared crate outside the frontend folder with no `@source` line.** Its components render unstyled in that frontend only.
- **Naming the generated stylesheet `asset!("/assets/tailwind.css")`.** It is `asset!("/assets/generated/tailwind.css")`.
- **Setting `tailwind_input` or `tailwind_output` in `Dioxus.toml`.** The paths are fixed; Materialize, Build and Serve refuse the setting. Remove it.
- **"Asset at /assets/generated/tailwind.css doesn't exist" from cargo after `generate`.** The packaged Tailwind is not beside the build program, or it failed; `StylesheetMessage` says which. Reference the machine's host-tools package, rebuild the build program, generate again.
- **Running cargo on a fresh clone before `generate`.** The frontend does not compile until Materialize has written the generated code, the crates, the cargo configuration and the stylesheet.
- **A stylesheet or font from another site.** The Content-Security-Policy refuses it; bring the file into the site.
- **Expecting a Windows Arm64, Linux musl, FreeBSD or Android package.** The standalone program is released for the five platforms above only, and those are the only machines a platform application is built on.
- **Deleting `THIRD-PARTY-NOTICES-Tailwind.txt` or `LICENSE-Tailwind.txt`** from beside the program, or from a distribution of it. The program contains code under several licenses, and those licenses require the notices to travel with it.

## What it does not do

- It does not build Tailwind: the programs are the files Tailwind Labs releases, unchanged.
- It does not run Tailwind for you. It ships the program and says where it is; `CodeBrix.WebPlatform.FrontendBuilder` (or your own code) runs it.
- It does not ship Tailwind's npm packages, plugins or a Node.js runtime.
- The `.Sources` package does not build anything; it only carries source archives.

## Related

- [09 - Components, forms and styling](../09-components-forms-and-styling.md) - the chapter that puts the packaged Tailwind to work: theme tokens, fonts, light and dark, a shared design system, and the components that use the class lists
- [03 - Project architecture and the build program](../03-project-architecture-and-the-build-program.md) - the build program, the host-tools package and the check, generate, build and serve steps that run the program
- [WasmShrink](WasmShrink.md) - the other build add-in: `wasm-opt`, which reaches the build the same way, with nothing installed
- [CodeBrix.WebPlatform.Styling](../../libraries/CodeBrix.WebPlatform.Styling.md) - the repository's library page
- [WorkSite](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/WorkSite) in CodeBrix.WebPlatform - its own typeface through `tailwind.css`, the class-list constants, and the data-to-class matches with their test
- [ApplicationSplitter](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/ApplicationSplitter) in CodeBrix.WebPlatform - three frontends, each with its own `tailwind.css` and its own fixed light or dark look
- [ControlGallery](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery) in CodeBrix.WebPlatform.PlayTest - named class constants, and a `@keyframes` rule kept in `tailwind.css`

## Documentation and source

The Styling repository has no sample application of its own: every sample application of the CodeBrix.WebPlatform family is styled with it, and its recipes live in the CodeBrix.WebPlatform repository's blueprint files.

| Document | Where |
| --- | --- |
| Overview | [README.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/README.md) |
| Complete API guide (ships inside the packages too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/AGENT-README.txt) |
| Map of every README in the repository | [README-INDEX.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/README-INDEX.txt) |
| Pointer to the recipes | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/blob/main/BLUEPRINTS-Index.md) |
| The styling recipes | [BLUEPRINTS-StylingAndTheming.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md) - writing `tailwind.css`, what the build does with it, class names the scanner can see, theme tokens, fonts, light and dark, and a theme shared by several applications |
| How the program arrives with the build program | [BLUEPRINTS-ProjectLayoutAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md) |
| The options no sample sets | [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) |
| How the FrontendBuilder uses the program | [CodeBrix.WebPlatform AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt) - THE PACKAGED TAILWIND, STEP 2 (item 8) and GIT: WHAT IS BUILD OUTPUT |
| Runnable usage | [tests/CodeBrix.WebPlatform.Styling.Tests](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling/tree/main/tests/CodeBrix.WebPlatform.Styling.Tests) - `HostProgram.cs` finds, prepares and runs the program and builds a stylesheet; `OutputFolder.cs` shows what a referencing project gets |
| Packages | [`CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.LinuxX64.MitLicenseForever) and the other four platform packages above; [`CodeBrix.WebPlatform.Styling.Tailwind4.Sources`](https://www.nuget.org/packages/CodeBrix.WebPlatform.Styling.Tailwind4.Sources) |

The packages are MIT licensed. The program they carry contains code under other licenses too, listed with every license text in `THIRD-PARTY-NOTICES-Tailwind.txt` beside the program; the `.Sources` package's license file is `SOURCES-LICENSES.txt`. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [09 - Components, forms and styling](../09-components-forms-and-styling.md) - styling a whole application with the packaged Tailwind
- [WasmShrink](WasmShrink.md) - the other build add-in, which shrinks the WebAssembly
- [The repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.Styling) - source, tests and the package documentation
