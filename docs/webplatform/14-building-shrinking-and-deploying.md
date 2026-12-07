<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Building, shrinking and deploying</sub>

# Building, shrinking and deploying

**By the end of this chapter you will be able to make a release build of a CodeBrix.WebPlatform application, know exactly when its WebAssembly is shrunk and why nothing may touch the files afterwards, read the size report and hold every download to a budget in a test, serve the right notices with the site - and take a fresh clone to a site answering over HTTPS in Docker containers, with a PostgreSQL database, in one command of the build program.** The first half follows a frontend from the compiler to the visitor's browser: the release profile, shrinking with the WasmShrink add-in, the order of the build's steps, the size report, download budgets, compression, caching and the notices file. The second half deploys the WorkSite sample in containers, step by step: the settings file with generated secrets, the certificate, the image, the Compose file service by service, health waits, logs, upgrading, and running without containers at all.

[03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) covers the build program itself - its project file, its options and its check, materialize, build and serve steps. This chapter is about what a build produces and how it reaches a server.

## Release and Debug builds

Every sample build program takes its configuration from the command line: Release by default, Debug with `--debug`. This is the line, from [samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs):

```csharp
        var configuration = args.Contains("--debug") ? FrontendConfiguration.Debug : FrontendConfiguration.Release;
```

The two configurations differ in more than the compiler's settings, and the difference matters every time you read a size:

| | Release (the default) | Debug |
| --- | --- | --- |
| dx's arguments | `build --platform web --release --debug-symbols false` | `build --platform web` |
| Shrunk by wasm-opt | Yes | No - unless the application is split, which is always shrunk |
| Files named after their content | Yes (`-dxh<hash>`) | No |
| Brotli and gzip copies | Yes, for every compressible file | None |
| What it is for | Shipping, and every size you measure | A quick local build |

WorkSite builds Release only. While you work on one frontend application of several, the AGENT-README's advice is to build only that one, in Debug, unsplit - and to compare sizes only between Release builds.

### The release profile

The release build ships to visitors, so the WebAssembly should be as small as the compiler can make it, and it must still pass through wasm-bindgen. Every platform frontend carries the same profile; this is from [samples/SoundAndPicture/frontend/Cargo.toml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/Cargo.toml):

```toml
[profile.release]
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
# No `strip`: wasm-bindgen needs the custom sections the linker writes; wasm-opt shrinks the file afterwards.
```

Notice four settings and one absence. Optimize for size, link-time optimization, one code-generation unit, abort on panic - and no `strip`, because wasm-bindgen needs the custom sections the linker writes; the platform's shrinking step removes what is not needed afterwards. `panic = "abort"` means a panic ends the application, so a sample's panic hook writes the message to the console first ([08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md)). The only `strip` setting the platform ever suggests is `strip = "debuginfo"`, for a profiling build of an unsplit application (below).

## Shrinking with the WasmShrink add-in

A release build is shrunk by wasm-opt, the WebAssembly optimizer. Nothing is installed for that: the program arrives with [CodeBrix.WebPlatform.WasmShrink](add-ins/WasmShrink.md), which the FrontendBuilder package depends on. The WasmShrink package copies wasm-opt for every supported build platform beside the build program (`wasm-opt/<rid>/wasm-opt`); the FrontendBuilder puts that folder on dx's PATH, and dx runs wasm-opt itself during the build.

> [!IMPORTANT]
> Do not add the WasmShrink package to the backend or to any project that is deployed. It is a build-time package, referenced only by the program that builds - and a platform build program gets it through FrontendBuilder, so no sample references it or calls `WasmShrinkTool` at all. Do not install a wasm-opt of your own for the platform's build either: the FrontendBuilder gives dx its own data folder as `DX_HOME`, so a wasm-opt some other dx once downloaded is never used, and puts the packaged one on PATH ahead of an installed one.

WasmShrink carries wasm-opt for the five build platforms the platform builds on: Linux x64 and ARM64, Windows x64, macOS on Apple Silicon and Intel. Linux there means a distribution that uses the GNU C library (Debian-based distributions, for example); a musl-based distribution is not supported. The build program's `check` command reports where wasm-opt comes from as its `WasmOpt` item:

| `WasmOpt` | Meaning |
| --- | --- |
| `Package` | The WasmShrink package's program - normal |
| `Installed` | The package has no program for this machine; one on PATH is used. A note, not a problem |
| `Missing` | Nothing to run. `BuildAsync` refuses to start a build that will shrink |

### When a build is shrunk, and when it is not

Whether wasm-opt runs depends on the configuration, on the `Shrink` option and on splitting. The samples rely entirely on the defaults.

| Application | `Shrink` | Release build | Debug build |
| --- | --- | --- | --- |
| Not split | null (the default) | Shrunk | Not shrunk |
| Not split | `true` | Shrunk | Shrunk too, each `.wasm` after dx (safe, because debug file names are not content-hashed) |
| Not split | `false` | Not shrunk: dx is told to skip wasm-opt and prints "Skipping wasm-opt at the caller's request" | Not shrunk |
| Split (`WasmSplit`) | ignored | Always shrunk: the main file and every piece | Always shrunk too |

`FrontendBuildResult.Shrunk` tells what happened. Each application of a several-application build is decided on its own - the ApplicationSplitter sample's three applications show it side by side, with `sales` split (and so shrunk even in Debug) and `admin` not. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) covers splitting itself.

How hard wasm-opt works is dx's setting: `[web.wasm_opt]` in the frontend's `Dioxus.toml`. Unset, it is level "z", the smallest file; no sample sets it. When dx's wasm-opt fails, dx keeps the unshrunk file and logs "wasm-opt failed" - and `BuildAsync` reads that and FAILS the build, so a site is never shipped unshrunk by accident.

### Why the build shrinks before it names

A Release build names each `.wasm`, `.js` and `.css` file after its content, so the browser can keep it for a year. That is why the shrinking is dx's job and happens in the middle of the build. WasmShrink's own rule, from its AGENT-README, is the reason:

```text
  - Shrink BEFORE a file name is derived from the file's content (a hash in
    the name for browser caching). Shrinking afterwards leaves a name that no
    longer matches the contents.
```

In one `BuildAsync`, per application, the order is: dx compiles (for a split build it switches on link-time optimization and debug information itself), cuts the pieces, runs wasm-opt on the main file and every piece, names each file after its content, and writes the site. Then the platform copies it into `frontend-built/` and writes the Brotli and gzip copies. Then the build program adds its own files with `WriteBuiltFile`, and last of all prints its measurements.

```mermaid
flowchart LR
    Mat[Materialize]
    Compile[dx compiles]
    Split[Split into pieces]
    Shrink[wasm-opt shrinks]
    Name[Name after content]
    Compress[Brotli and gzip copies]
    Own[WriteBuiltFile: notices]
    Measure[Size table]
    Mat --> Compile --> Split --> Shrink --> Name --> Compress --> Own --> Measure
```

As a build program method, the order looks like this. It is a pattern from [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md) - illustrative; no application in the repository contains it, though the ApplicationSplitter sample's own `BuildAsync` makes the same two build calls:

```csharp
private static async Task BuildAsync(PlatformFrontend frontend, string root, string only, FrontendConfiguration configuration, CancellationToken cancellationToken)
{
    // 1. materialize
    await frontend.MaterializeAsync(cancellationToken);
    // 2. build: compile, split, shrink, compress (all of it inside BuildAsync)
    var backend = Path.GetDirectoryName(BackendProject(root));
    var built = only == null
        ? await frontend.BuildAsync(configuration, backend, cancellationToken)
        : await frontend.BuildAsync(only.Length == 0 ? null : only, configuration, backend, cancellationToken);
    // 3. the build program's own files, with their compressed copies
    frontend.WriteBuiltFile(backend, "THIRD-PARTY-NOTICES.txt", Notices(root), configuration, cancellationToken);
    // 4. what a visitor downloads
    foreach (var application in built.Applications)
    {
        SizeTable.Write(application, Console.Out);
    }
}
```

Notice that step 2 is one call: compile, split, shrink, name and compress all happen inside `BuildAsync`. `only` is null for every application, `""` for the root one, or a name.

> [!WARNING]
> Never run `WasmShrinkTool.ShrinkAsync`, or any wasm-opt or compressor, over the files in `frontend-built/` afterwards. The file names would stop matching the contents, and the `.br` and `.gz` copies would be of the old bytes. Browsers that cached the old name would keep the old file for a year.

### Shrinking a file the platform does not build

`WasmShrinkTool` is for a WebAssembly file that does not come out of the platform's build - another tool's output, say. Its README shows the one call:

```csharp
using CodeBrix.WebPlatform.WasmShrink;

await WasmShrinkTool.ShrinkAsync("app.wasm", "app.wasm");
```

Notice that input and output may be the same path. With no options the call produces the smallest file and removes debug information; `WasmShrinkOptions` chooses the level, keeps function names, or adds arguments of your own, and `WasmShrinkTool.IsAvailable` lets a program skip shrinking rather than fail on a machine without a program. No sample does this. The [WasmShrink add-in page](add-ins/WasmShrink.md) has the whole API, including `PrependToPath` for handing wasm-opt to another tool.

### Checking for wasm-opt before a split build

A split build cannot skip wasm-opt. On a new machine, the build program should say what is missing before minutes of compiling, not after. A `check` command lets the developer ask first; this is the ApplicationSplitter sample's, from [samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs):

```csharp
                case "check":
                    var report = await frontend.CheckPrerequisitesAsync(stop.Token);
                    foreach (var item in report.Items)
                    {
                        Console.WriteLine($"  {item.Kind,-12} {item.Status,-8} {item.Message}");
                    }

                    return report.Items.All(i => i.Status != CodeBrix.WebPlatform.FrontendBuilder.Prerequisites.PrerequisiteStatus.Missing) ? 0 : 1;
```

Notice the exit code: anything `Missing` makes `check` fail. `BuildAsync` runs the same check itself and refuses before anything starts - for wasm-opt, only when the build will shrink, which a split build always does.

## The size report

After every build, `BuildAsync` reads the WebAssembly files of each application's site - in .NET, with no program run - and writes one line per file to the options' `Output`: the main file and, for a split build, every shared chunk and every piece, with its size, the sizes of its `.br` and `.gz` copies, and its code and data. Every sample sets `Output = Console.Out`, so those lines are part of every build's output. The same numbers are in each application's `FrontendBuildResult.Sizes`, with this shape (from the AGENT-README):

```text
        public sealed class FrontendSizeReport   // ...FrontendBuilder.Sizes
        {
            IReadOnlyList<WasmFileSize> Files;   // main, shared chunks, pieces,
                                                 // other .wasm files
            long Bytes; long BrotliBytes;        // all files (a file without
                                                 // a .br copy counts itself)
            bool HasFunctionNames;
        }
        public sealed class WasmFileSize
        {
            string Path;                         // in the site: assets/...
            WasmFileKind Kind;                   // Main, Piece, SharedChunk,
                                                 // Other
            long Bytes; long? BrotliBytes, GzipBytes;
            long CodeBytes, DataBytes; int FunctionCount;
            bool HasFunctionNames;
            IReadOnlyList<WasmCrateSize> Crates; // largest first; empty
                                                 // without names
        }
        public sealed class WasmCrateSize { string Crate; long CodeBytes;
                                            int FunctionCount; }
```

How to read it:

- `Kind` tells the main file, the shared chunks and the pieces apart. The main file is what EVERY first visit downloads; a first visit to a page of a split application adds the shared chunks its piece uses and the piece itself.
- `BrotliBytes` is what a browser that accepts Brotli downloads for the file. Read sizes from it, not from the raw size. A file without a `.br` copy counts its own size in the totals.
- `CodeBytes` and `DataBytes` separate compiled code from constants.
- A breakdown BY CRATE needs function names, which a shipped file does not carry - see the next section.

The build also writes one compression line per application: how many files it compressed, their size before and after, and the time it took.

### A profiling build that names the crates

When the report shows a file larger than expected and you need to know which crate the code comes from - or a browser CPU profile shows `wasm-function[N]` and you want Rust names - set `KeepFunctionNames = true` on the options. That makes a PROFILING build: dx is started with `--keep-names` (and, for a release build, `--debug-symbols true`), wasm-opt keeps the names, and the size report adds a "code by crate:" line under each file.

> [!WARNING]
> Never ship a build made with `KeepFunctionNames = true`. In an application built WITHOUT splitting it also keeps the debug information the compiled standard library carries, which makes the main file much larger; set `strip = "debuginfo"` in the frontend's `[profile.release]` to keep the names without it. A split build's files carry the names only, which makes a split build the better one to profile.

A function counts for the crate that DEFINES it, so generic code instantiated for your types is reported under the crate it is written in. Use the crate breakdown to find WHAT made a piece large, and the size table below to see THAT it did.

### A size table of everything a visitor downloads

The size report covers the `.wasm` files. A small table of every script, stylesheet and WebAssembly file, raw and compressed, shows the rest of what a visitor's browser fetches - so a change that moves an engine into the main file, or doubles a piece, shows up at once. `BuildAsync` returns a result per application whose `Compression.Files` lists every file of that application's site with its size and the sizes of the copies the build wrote. This is a pattern from [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md) - illustrative; no sample contains it:

```csharp
public static class SizeTable
{
    public static void Write(FrontendBuildResult application, TextWriter output)
    {
        ArgumentNullException.ThrowIfNull(application);
        ArgumentNullException.ThrowIfNull(output);
        if (application.Compression == null) return;
        var files = application.Compression.Files
            .Where(f => f.Path.EndsWith(".wasm", StringComparison.Ordinal) || f.Path.EndsWith(".js", StringComparison.Ordinal) || f.Path.EndsWith(".css", StringComparison.Ordinal))
            .OrderBy(f => Kind(f.Path))
            .ThenByDescending(f => f.OriginalBytes)
            .ToList();
        output.WriteLine();
        output.WriteLine($"  {application.ApplicationName} ({(application.WasmSplit ? "split" : "not split")}):");
        output.WriteLine($"    {"file",-64} {"raw",10} {"br",10} {"gz",10}");
        foreach (var file in files)
        {
            output.WriteLine($"    {file.Path,-64} {file.OriginalBytes,10:N0} {Format(file.BrotliBytes),10} {Format(file.GzipBytes),10}");
        }

        output.WriteLine($"    {"all files (" + application.Compression.Files.Count + ")",-64} {application.Compression.OriginalBytes,10:N0} {application.Compression.BrotliBytes,10:N0} {application.Compression.GzipBytes,10:N0}");
    }

    /// The main .wasm first, then the pieces, the chunks, the scripts, the stylesheets.
    private static int Kind(string path)
    {
        var name = Path.GetFileName(path);
        if (name.EndsWith(".wasm", StringComparison.Ordinal))
        {
            return name.StartsWith("module_", StringComparison.Ordinal) ? 1 : name.StartsWith("chunk_", StringComparison.Ordinal) ? 2 : 0;
        }

        return name.EndsWith(".js", StringComparison.Ordinal) ? 3 : 4;
    }

    private static string Format(long? bytes) => bytes.HasValue ? bytes.Value.ToString("N0") : "-";
}
```

Notice two things. `Compression` is null when the build was given no backend project folder, and the table is then skipped. And the file names carry meaning: a piece is `module_*`, a shared chunk `chunk_*`, and a piece's name carries the name of its split point, so the table says which page each file is.

### Holding each application's downloads to budgets

The size table shows the numbers, but nobody reads it on every build. A test that fails when an application's main file, its largest piece, its shared chunk or a key page's first download grows past a budget you chose on purpose catches growth the day it happens. The test reads the backend project's `frontend-built/` folder as the last build left it, and skips when nothing has been built there. This is a pattern from [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md), with invented application names - illustrative; no sample contains it:

```csharp
public class DownloadBudgetTests
{
    /// Per application (its folder below frontend-built/; "" for the root one): the
    /// main file's budget and the largest piece's, in Brotli bytes.
    private static readonly Dictionary<string, (long Main, long Piece)> Budgets = new Dictionary<string, (long Main, long Piece)>(StringComparer.Ordinal)
    {
        [""] = (MainSite, PieceSite),
        ["park"] = (MainPark, PiecePark),
        ["studio"] = (MainStudio, PieceStudio),
    };

    /// Applications whose shared chunk has a budget of its own.
    private static readonly Dictionary<string, long> ChunkBudgets = new Dictionary<string, long>(StringComparer.Ordinal)
    {
        ["studio"] = ChunkStudio,
    };

    // Set a few per cent above the sizes the size table showed; reset them when a
    // change moves a size on purpose.
    private const long MainSite = 250_000; // an example figure: take yours from the size table
    // ... one constant per budget

    private static string BuiltFrontend => ApplicationFolder.Path("backend", "MyApp.Api", "frontend-built");

    public static TheoryData<string> Applications => new TheoryData<string>(Budgets.Keys);

    [Theory]
    [MemberData(nameof(Applications))]
    public void The_main_file_stays_within_its_budget(string application)
    {
        //Arrange
        var assets = Assets(application);

        //Act
        var main = Directory.EnumerateFiles(assets, "*.wasm").Where(f => !IsPiece(f)).ToList();

        //Assert
        main.Should().HaveCount(1, "the application has one main .wasm file");
        Downloaded(main[0]).Should().BeLessThanOrEqualTo(Budgets[application].Main);
    }

    [Theory]
    [MemberData(nameof(Applications))]
    public void The_application_is_split_and_its_largest_piece_stays_within_its_budget(string application)
    {
        //Arrange
        var assets = Assets(application);

        //Act
        var pieces = Directory.EnumerateFiles(assets, "*.wasm").Where(IsPiece).Where(p => !(ChunkBudgets.ContainsKey(application) && IsChunk(p))).ToList();

        //Assert
        pieces.Should().NotBeEmpty("the application is built with bundle splitting");
        pieces.Max(Downloaded).Should().BeLessThanOrEqualTo(Budgets[application].Piece);
    }

    private static string Assets(string application)
    {
        if (!File.Exists(Path.Combine(BuiltFrontend, "codebrix-frontends.toml"))) Assert.Skip("The frontends have not been built into frontend-built/.");
        var assets = Path.Combine(BuiltFrontend, application, "assets");
        Directory.Exists(assets).Should().BeTrue(assets + " exists");
        return assets;
    }

    private static bool IsPiece(string path)
    {
        var name = Path.GetFileName(path);
        return name.StartsWith("module_", StringComparison.Ordinal) || name.StartsWith("chunk_", StringComparison.Ordinal);
    }

    private static bool IsChunk(string path) => Path.GetFileName(path).StartsWith("chunk_", StringComparison.Ordinal);

    /// What a browser that takes Brotli downloads: the .br copy, or the file itself.
    private static long Downloaded(string path) => File.Exists(path + ".br") ? new FileInfo(path + ".br").Length : new FileInfo(path).Length;
}
```

Notice where the numbers come from: a budget is a constant a little above the size the size table showed, with a comment saying what it covers, and a change that moves a size ON PURPOSE resets it. The `250_000` is the pattern's example figure, not a size anyone measured. Four kinds of budget are worth having: the main file of each application, the largest piece of each split application, the shared chunk where an engine and content pieces share a large library, and the first download of a light page - main file plus shared chunks plus that page's route piece, which must not include an engine piece.

Run the budget tests after a Release build of every application: a Debug build is not compressed and a build with splitting switched off fails the "is split" assertion, which is the point. Match file names on their stable part, never on the hash, because code that changes length renames most pieces. Because the test skips when it finds no built site, the suite still passes on a fresh clone; the budgets bite only where a build has run. [12 - Testing your web application](12-testing-your-web-application.md) covers the build program's test project these tests live in.

To compare an application before and after a split - add up, for each kind of visitor, what their first page downloads - follow [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md), which uses the same report.

## Compression

The built frontend files are the same for every visitor and hold no secrets, so the platform compresses them ONCE, when the frontend is built, and the backend serves the compressed copies. That is on by default. Anything the backend GENERATES may hold a user's data, so compressing it as it is sent is your decision, and off by default. Three options govern the whole thing:

```csharp
    options.CompressOutput = FrontendCompression.BrotliAndGzip;
        // the build program's PlatformFrontendOptions (default null:
        // BrotliAndGzip for a Release build, None for a Debug build)
    options.ServePrecompressedFiles = true;
        // AddPlatformBackend's PlatformBackendOptions (the default)
    options.CompressResponses = ResponseCompression.FileAnswers;
        // AddPlatformBackend's PlatformBackendOptions (default None)
```

Those lines are from the AGENT-README's section COMPRESSION: THE BUILT FILES AND THE BACKEND'S ANSWERS. Notice which program each option belongs to: the first is the build program's, the other two are the backend's.

### What the build writes

After it has filled `frontend-built/`, `BuildAsync` writes beside every file whose extension is in `CompressibleExtensions` - by default the code, text, shader, model and TrueType/OpenType font formats (`.wasm`, `.js`, `.css`, `.html`, `.json`, `.svg`, `.wgsl`, `.gltf`, `.glb`, `.bin`, `.hdr`, `.ttf`, `.otf` and the like) - a `<name>.br` copy (Brotli at its strongest) and a `<name>.gz` copy (gzip at its smallest size), each ONLY when it is smaller than the file. Formats that are compressed already - PNG, JPEG, WebP, WOFF2, audio, video, archives - are not in the defaults and gain nothing. Add an extension in the build program:

```csharp
        options.CompressibleExtensions.Add(".dat");
```

The copies are deterministic (the same file gives the same bytes on every machine), never outlive their files, and are build output like the rest of `frontend-built/`. Your own files in `wwwroot/` are never given copies. `ServeAsync` compresses nothing, and neither does a build without a backend project folder. Brotli at its strongest takes noticeable time on a large `.wasm` - that is why a Debug build is not compressed unless you set `CompressOutput`.

### How the backend serves them

With `ServePrecompressedFiles` on (the default), a GET or HEAD of a built file that has a copy is answered with the copy the request's `Accept-Encoding` prefers - Brotli before gzip at equal weight - with `Content-Encoding`, the FILE's own `Content-Type`, the copy's own `ETag`, the file's `Cache-Control`, and `Vary: Accept-Encoding`. A request with a `Range` header gets the file itself. A copy is never served under its own name: `/x.wasm.br` answers 404. The frontend needs nothing for any of it - the browser decompresses.

### Compressing the backend's own answers

`CompressResponses` is off by default and stays off unless you have read the risk. `FileAnswers` compresses the answers of `[WireFile]` actions only; `FileAnswersAndJson` adds the JSON answers of every action.

> [!WARNING]
> Compressing, over HTTPS, an answer that holds a SECRET together with TEXT AN ATTACKER CONTROLS can leak the secret: an attacker who can make the victim's browser send requests and can see the sizes of the encrypted answers changes the text he controls and watches the answer shrink when his guess matches part of the secret. Switch `CompressResponses` on only for answers that hold no secret, or no text anyone else can put into them - a public download, an export made only of the signed-in user's own data. Never let an answer that carries a token, a CSRF value or one user's data be compressed together with text from the request or from another user. The built frontend files carry no such risk.

Do not add ASP.NET Core's `AddResponseCompression` or `UseResponseCompression` of your own as well; `UsePlatformBackend` sets up the response-compression middleware with these rules. [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) covers `[WireFile]` actions.

### Behind a proxy that compresses

A site behind a reverse proxy or a CDN that compresses turns the platform's compression off with the three options:

```csharp
      options.CompressOutput = FrontendCompression.None;     // build program
      options.ServePrecompressedFiles = false;               // backend
      options.CompressResponses = ResponseCompression.None;  // backend
```

A proxy that passes `Content-Encoding` through unchanged can keep the copies instead. The hashed file names and their cache header stay either way, and the proxy's own compression of the backend's answers carries the same risk as above.

## Caching and stable file names

Every built `.wasm`, `.js` and `.css` file of a Release build carries its content hash in its name - `<stem>-dxh<hex>` then the extension - so the backend serves it as immutable for a year. Each `index.html` is served `no-cache`, so the browser asks each time and gets the new names after a new build. The backend's defaults:

| Option | Default | Applies to |
| --- | --- | --- |
| `HashedFileCacheControl` | `public, max-age=31536000, immutable` | A built file whose name carries dx's content hash |
| `UnhashedFileCacheControl` | `no-cache` | Every other file: each application's `index.html` (by its address or through its fallback), `/THIRD-PARTY-NOTICES.txt`, and every `wwwroot/` file whatever its name |

The FILE NAME decides. wasm-bindgen's snippets carry their hash in the folder's name, not the file's, so they get the unhashed value and are revalidated on each page load. A compressed copy and its 304 carry its file's value.

A returning visitor's browser reuses what it already has only if an unchanged application produces the same names and bytes again. Nothing has to be called for that: the build is reproducible as long as you build in the SAME folder each time.

- A copy of the same source in another folder gives other names, because the compiled code carries absolute paths. Build a deployed site in one fixed folder.
- A change that makes a source file longer or shorter can rename every piece and the main `.wasm` of a split application; expect it to be downloaded again after such a change.
- What a clean build deletes: each frontend's `target/`, `platform/`, `.cargo/`, `src/generated/` and `assets/generated/`, and the backend's `frontend-built/`.

The ApplicationSplitter sample's maintainer file gives the check: build from clean twice and compare every file's SHA-256, then change one string of one page without changing its length and see that only that page's piece, the split loader, the main script, their compressed copies and `index.html` change.

## The notices file of a built site

The compiled WebAssembly contains third-party code - the platform's crates and the shared crate's SignalR client - and the site usually ships a Tailwind-generated stylesheet and a font. The notices for all of it are served by the site itself, at `/THIRD-PARTY-NOTICES.txt`. Three sources make up that file:

| Part | Who records it | How the build program gets it |
| --- | --- | --- |
| The application's own notices | You, by hand, in `THIRD-PARTY-NOTICES.txt` at the application root | Reads the file |
| The platform's crates | The platform, in the notices file the FrontendBuilder package carries | `PlatformCrates.ReadNotices()` |
| Each registered crate bundle's crates | The package that brings the bundle | `WebGpuCrates.ReadNotices()`, `GraphicsCrates.ReadNotices()`, `AudioCrates.ReadNotices()` and the like |

### The application's own notices

The application's own file records only what is the application's beyond the platform: the stylesheet tool and its generated output, fonts it ships, the NuGet packages its projects reference, and the container images its Docker files name. WorkSite's says so at the top; this excerpt is from [samples/WorkSite/THIRD-PARTY-NOTICES.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/THIRD-PARTY-NOTICES.txt):

```text
What the CodeBrix.WebPlatform platform compiles into the application - its
shared Rust crate and the Rust crates it provides, every one of which the
WorkSite frontend builds from - is recorded by the platform, in the notices
file the CodeBrix.WebPlatform.FrontendBuilder package carries
(THIRD-PARTY-NOTICES-PlatformCrates.txt, generated in the repository at
src/CodeBrix.WebPlatform.FrontendBuilder/Rust/notices). WorkSite adds no Rust
crate of its own, so this file records only what is WorkSite's beyond the
platform. It is written by hand.

The site serves this file followed by the platform's notices, as one file at
/THIRD-PARTY-NOTICES.txt (WorkSite's build program writes it beside the
built site, in the backend project's frontend-built folder), because the
compiled application contains third-party code. It is shipped inside the
WorkSite container image.
```

Notice the last sentence: publishing carries the file into the container image along with the site. Edit the file in the change that adds, removes or relicenses a component. The stylesheet tool and the stylesheet it generates get an entry: WorkSite records Tailwind - the program the [Styling add-in](add-ins/Styling.md) packages - and its generated stylesheet in its own file. A font the site serves gets its own entry, and its license file sits beside it in the assets folder and is served beside it. dx and wasm-bindgen are build tools, not part of the site; their license files travel beside them in the build program's `frontend-tools` folder.

### Writing the combined file after every build

After every build, the build program joins the parts and writes the result into `frontend-built/` with `WriteBuiltFile`, which also writes the `.br` and `.gz` copies a build would. This is WorkSite's, from [samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs):

```csharp
        var built = await Frontend.BuildAsync(FrontendConfiguration.Release, _paths.ApiProjectDirectory, cancellationToken).ConfigureAwait(false);
        // After every build (a full build removes the files it did not write itself); written
        // with its compressed copies, as the build writes its own files.
        Frontend.WriteBuiltFile(_paths.ApiProjectDirectory, BuilderPaths.BuiltNoticesFileName,
            CombineNotices(File.ReadAllText(_paths.Layout.NoticesFile), PlatformCrates.ReadNotices()), FrontendConfiguration.Release, cancellationToken);
```

```csharp
    /// <summary>
    /// The notices file the site serves: WorkSite's own notices, then the platform's (everything
    /// the platform compiles into the WebAssembly file).
    /// </summary>
    /// <param name="workSiteNotices">WorkSite's own notices.</param>
    /// <param name="platformNotices">The platform's notices (<see cref="PlatformCrates.ReadNotices"/>).</param>
    public static string CombineNotices(string workSiteNotices, string platformNotices)
        => (workSiteNotices ?? string.Empty).TrimEnd() + "\n\n\n" + (platformNotices ?? string.Empty);
```

Notice three rules in those few lines. Write it after EVERY build: a full build, and a build of the root application, remove everything in `frontend-built/` they did not write, this file and its copies included. Pass the build's configuration, so the copies match what the build makes (Debug: none). And never write it into `wwwroot/`, which holds your own files. The build refuses to start when WorkSite's own notices file is missing.

`PlatformCrates.ReadNotices` covers the platform's crates only. An application that registers crate bundles joins each bundle's notices too. This is SoundAndPicture's, from [samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/build/SoundAndPicture.BuildFrontend/Program.cs):

```csharp
    private static async Task BuildAsync(PlatformFrontend frontend, string root, FrontendConfiguration configuration, CancellationToken cancellationToken)
    {
        await MaterializeAsync(frontend, cancellationToken);
        var backendDirectory = Path.GetDirectoryName(BackendProject(root));
        var built = await frontend.BuildAsync(configuration, backendDirectory, cancellationToken);
        frontend.WriteBuiltFile(backendDirectory, "THIRD-PARTY-NOTICES.txt",
            PlatformCrates.ReadNotices() + "\n\n\n" + WebGpuCrates.ReadNotices() + "\n\n\n" + GraphicsCrates.ReadNotices() + "\n\n\n" + AudioCrates.ReadNotices(),
            configuration, cancellationToken);
        Console.WriteLine($"  built {built.BuiltFileCount} files into {built.BuiltApplicationDirectory}");
        foreach (var warning in built.CompilerWarnings)
        {
            Console.WriteLine("  COMPILER WARNING: " + warning);
        }
    }
```

Notice that the configuration from the command line is passed through to `WriteBuiltFile`, and that the build program also prints the Rust compiler's warnings: the sample's rule is zero warnings from the .NET build, `cargo check` and the dx build. Crates an application adds of its own are the application's to record. `WriteBuiltFile` refuses a path inside a registered named application's folder, a file the root application's site holds, a `.gitignore`, a `.br` or `.gz` name and the manifest's name. The file is served with `Cache-Control: no-cache`.

### Linking the notices from the site

Visitors should be able to read the notices. WorkSite links them from its footer and its about page with a plain `a` element - a full-page request, not a router `Link`. This is from [samples/WorkSite/frontend/src/pages/public/about.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/about.rs):

```rust
            section { class: "flex flex-col gap-4 rounded-2xl bg-slate-50 p-6 ring-1 ring-slate-200 sm:flex-row sm:items-center sm:p-8",
                div { class: "flex size-11 shrink-0 items-center justify-center rounded-xl bg-white text-indigo-600 ring-1 ring-slate-200",
                    Icon { name: IconName::Layers, class: "size-6" }
                }
                div {
                    h2 { class: "text-base font-semibold text-slate-900", "Open-source components" }
                    p { class: "mt-1 text-sm leading-6 text-slate-600",
                        "WorkSite is built on open-source libraries. Their licences and notices are listed in "
                        a { href: "/THIRD-PARTY-NOTICES.txt", class: LINK, "the third-party notices" }
                        "."
                    }
                }
            }
```

Notice the `a { href: ... }`: the file is not a route of the application, so the router must not handle the link.

## Deploying in Docker containers

The WorkSite sample deploys as two containers started together with Docker Compose: the ASP.NET Core backend, which also serves the built frontend, in one, and PostgreSQL in the other. One command of the build program takes a fresh clone to a site answering on `https://localhost:<port>/`, and another stops it. The rest of this chapter takes that deployment apart, step by step; every file quoted is in [samples/WorkSite](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/WorkSite), and the recipes with all their notes are in [BLUEPRINTS-DockerDeployment.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DockerDeployment.md).

```mermaid
flowchart LR
    BP[Build program: run]
    Built[frontend-built in the backend project]
    Pub[artifacts/publish]
    Img[Web image]
    Web[web container: backend and site]
    Db[db container: PostgreSQL]
    Vol[Database volume]
    BP -->|builds the frontend into| Built
    Built -->|dotnet publish carries along| Pub
    Pub -->|build context| Img
    Img --> Web
    Web -->|private network| Db
    Db --> Vol
```

### What you need

The build program checks each of these and says what is missing; it installs nothing.

| Prerequisite | Why |
| --- | --- |
| .NET 10 SDK | The backend, the build program and `dotnet publish` |
| Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for | The frontend build |
| Docker with Compose (Docker Engine on Linux, Docker Desktop on Windows and macOS) | The containers |
| The ASP.NET Core HTTPS development certificate, trusted by your browsers | The site's HTTPS; trust it once with `dotnet dev-certs https --trust` |

### One command from a clone to a running site

From the sample folder, three commands are all a person running the deployment needs. WorkSite's maintainer file states the flow:

```text
From samples/WorkSite:

    dotnet run --project build/WorkSite.BuildFrontend -- check
    dotnet run --project build/WorkSite.BuildFrontend -- run
    dotnet run --project build/WorkSite.BuildFrontend -- stop

`check` reports each prerequisite and where dx, wasm-bindgen, Tailwind,
wasm-opt and the libgit2 library dx needs to start come from (the packages);
it starts dx once to prove it starts. `run` creates .env with random secrets
if it is missing, exports the development certificate for the web container if that
has not been done, checks the prerequisites, materializes the frontend
(builds the backend, generates the frontend's client code from it, writes
the platform's shared crate and crates and the cargo configuration), builds
the frontend into the backend project's frontend-built/ with the notices,
publishes the backend (which carries frontend-built/ along), builds the web
image, starts the two containers, waits for the site
to answer and prints its address. `stop` removes the containers and keeps the
database volume. Nothing ever deletes the database volume by itself; to start
from an empty database, remove the `worksite_worksite-db` volume with Docker
yourself.
```

That excerpt is from [samples/WorkSite/MAINTAINER-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/MAINTAINER-README.txt). In order, `run` does eight things:

1. checks that Docker with Compose is installed and the engine answers;
2. creates `.env` from `.env.example` with random secrets when it is missing;
3. exports the ASP.NET Core development certificate to a `.pfx` outside the repository when it is missing, and refuses an expired one;
4. builds the frontend into the backend project's `frontend-built/` (skipped with `--skip-build`);
5. runs `dotnet publish` on the backend into an EMPTY `artifacts/publish`, which carries `frontend-built/` along;
6. runs `docker compose up --build --detach` with the sample's own Compose file and `.env`: Compose builds the web image from the publish folder, starts PostgreSQL, waits for its health check, then starts the web container;
7. the backend, on its own start, creates the application database, applies the schema scripts and seeds the demo account;
8. the build program polls `/api/health` over HTTPS, trusting exactly the exported certificate, and prints the address - or the web container's last log lines on failure.

This is the `run` command itself, from [samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs):

```csharp
    /// <summary>
    /// <c>run</c>: builds everything, starts the two containers, waits for the site and prints
    /// its address. Creates <c>.env</c> and exports the certificate first when they are missing.
    /// </summary>
    /// <param name="skipBuild">Use what is already in the backend project's frontend-built
    /// folder instead of rebuilding the frontend.</param>
    /// <param name="cancellationToken">Stops the run.</param>
    /// <returns>The site's address.</returns>
    /// <exception cref="BuilderException">Something is missing or a step failed.</exception>
    public async Task<string> RunAsync(bool skipBuild = false, CancellationToken cancellationToken = default)
    {
        Require(await _prerequisites.CheckContainersAsync(cancellationToken).ConfigureAwait(false));
        CreateEnvFile();
        var settings = LoadSettings(requireCertificateFile: false);
        if (!File.Exists(settings["WORKSITE_CERT_FILE"]))
        {
            await _certificate.ExportAsync(settings["WORKSITE_CERT_FILE"], settings["WORKSITE_CERT_PASSWORD"], cancellationToken).ConfigureAwait(false);
            _runner.Say($"Exported the HTTPS development certificate to {settings["WORKSITE_CERT_FILE"]}");
        }

        var (thumbprint, subject, notAfter) = DevCertificateStep.Inspect(settings["WORKSITE_CERT_FILE"], settings["WORKSITE_CERT_PASSWORD"]);
        if (notAfter < DateTime.Now)
        {
            throw new BuilderException($"The HTTPS development certificate ({subject}) expired on {notAfter:yyyy-MM-dd}. Renew it with `dotnet dev-certs https --clean`, `dotnet dev-certs https --trust`, then `WorkSite.BuildFrontend cert`.");
        }

        if (!skipBuild)
        {
            await BuildAsync(cancellationToken).ConfigureAwait(false);
        }

        await _containers.PublishBackendAsync(cancellationToken).ConfigureAwait(false);
        await _containers.UpAsync(cancellationToken).ConfigureAwait(false);
        var port = int.TryParse(settings.GetValueOrDefault("WORKSITE_HTTPS_PORT"), NumberStyles.None, CultureInfo.InvariantCulture, out var parsed) ? parsed : 8443;
        _runner.Say("Waiting for the site to answer ...");
        if (!await ContainerStep.WaitUntilHealthyAsync(port, thumbprint, TimeSpan.FromSeconds(90), cancellationToken).ConfigureAwait(false))
        {
            throw new BuilderException("The containers started but the site did not answer. The web container's last log lines:" + Environment.NewLine
                + ToolRunner.Tail(await _containers.WebLogsAsync(cancellationToken: cancellationToken).ConfigureAwait(false), 40));
        }

        var address = $"https://localhost:{port}/";
        _runner.Say(string.Empty);
        _runner.Say($"WorkSite is running: {address}");
        if (string.Equals(settings.GetValueOrDefault("WORKSITE_DEMO_ENABLED"), "true", StringComparison.OrdinalIgnoreCase))
        {
            _runner.Say($"Demo account: username '{settings.GetValueOrDefault("WORKSITE_DEMO_USERNAME", "demo")}', password in {_paths.EnvFile} (WORKSITE_DEMO_PASSWORD).");
        }

        _runner.Say("Stop it with `WorkSite.BuildFrontend stop` (the database is kept).");
        return address;
    }
```

Notice that every step is a .NET call. The sample's rule is NO SHELL SCRIPTS, which is why the deployment works the same on Windows, macOS and Linux. Notice too the order: frontend build, then publish, then image. A publish that runs before the frontend build ships the previous site.

`stop` checks Docker again and needs `.env`, because Compose reads it for the `${...}` values even when it only removes the containers:

```csharp
    public async Task StopAsync(CancellationToken cancellationToken = default)
    {
        Require(await _prerequisites.CheckContainersAsync(cancellationToken).ConfigureAwait(false));
        if (!File.Exists(_paths.EnvFile))
        {
            throw new BuilderException($"{_paths.EnvFile} does not exist, so there is nothing of ours to stop.");
        }

        await _containers.DownAsync(cancellationToken).ConfigureAwait(false);
        _runner.Say("The WorkSite containers are stopped and removed. The database volume was kept.");
    }
```

Notice the last message: the containers go, the data stays. The demo account's password is in `.env` (`WORKSITE_DEMO_PASSWORD`); the demo data is created once, when the database is first set up.

> [!TIP]
> Once `run` has prepared the publish folder, plain Docker Compose works too, from the sample folder and naming both files: `docker compose --file docker/compose.yaml --env-file .env up --build --detach`. Always name `--env-file .env`: the settings file is in the sample folder, not beside the Compose file in `docker/`.

### Check for Docker and Compose first

A deployment command should fail in the first second with a sentence the user can act on, not halfway through with a Compose error. Two probes, neither of which changes anything, do it. This is from [samples/WorkSite/build/WorkSite.BuildFrontend/Steps/Prerequisites.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Steps/Prerequisites.cs):

```csharp
    /// <summary>
    /// Checks what running the containers needs: Docker with Compose, and a running engine.
    /// </summary>
    /// <param name="cancellationToken">Cancels the probes.</param>
    /// <returns>The problems found; empty when everything is in place.</returns>
    public async Task<IReadOnlyList<string>> CheckContainersAsync(CancellationToken cancellationToken = default)
    {
        var problems = new List<string>();
        var compose = await _runner.RunAsync("docker", new[] { "compose", "version" }, echo: false, cancellationToken: cancellationToken).ConfigureAwait(false);
        if (compose.NotFound)
        {
            problems.Add("docker was not found. Install Docker (Docker Engine on Linux, Docker Desktop on Windows and macOS).");
        }
        else if (!compose.Succeeded)
        {
            problems.Add("`docker compose` is not available. Install the Docker Compose plugin.");
        }
        else
        {
            var info = await _runner.RunAsync("docker", new[] { "info", "--format", "{{.ServerVersion}}" }, echo: false, cancellationToken: cancellationToken).ConfigureAwait(false);
            if (!info.Succeeded)
            {
                problems.Add("The Docker engine is not running, or this user may not use it.");
            }
        }

        return problems;
    }
```

Notice why there are two probes: `docker compose version` proves the CLI and its Compose plugin are there, but not that the engine runs; `docker info` proves that. "The engine is not running, or this user may not use it" covers the Linux case of a user outside the `docker` group. And `NotFound` (not on PATH) is told apart from "ran but failed", so the message says "install Docker" or "install the Compose plugin" correctly.

### The settings file, with generated secrets

The containers need passwords and a signing key, and none of them may be in the repository. A committed `.env.example` documents every setting with no values; the build program makes the real `.env` - which git ignores - with random secrets on first run, so a new developer has nothing to fill in. This is the example, from [samples/WorkSite/.env.example](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/.env.example):

```bash
# Settings for the two WorkSite containers. Copy to `.env` (git ignores it) and fill in, or let
# `WorkSite.BuildFrontend env` (samples/WorkSite/build) create `.env` with random secrets.
# Never commit real values.

# Password of the PostgreSQL user the application connects as.
WORKSITE_DB_PASSWORD=

# Key that signs the sign-in tokens. At least 32 random characters.
WORKSITE_JWT_SIGNING_KEY=

# The HTTPS development certificate (`dotnet dev-certs https`), exported as a .pfx file by
# `WorkSite.BuildFrontend cert`: the file's full path on this machine, and the password protecting it.
WORKSITE_CERT_FILE=
WORKSITE_CERT_PASSWORD=

# The port the site listens on: https://localhost:<port>
WORKSITE_HTTPS_PORT=8443

# Demo account with sample clients, projects and hours, created when the database is first set up.
WORKSITE_DEMO_ENABLED=true
WORKSITE_DEMO_USERNAME=demo
WORKSITE_DEMO_PASSWORD=
```

The build program copies the example line by line: an empty value gets a random secret, its length chosen by key; the certificate path gets its default outside the repository; everything else is kept. This is from [samples/WorkSite/build/WorkSite.BuildFrontend/EnvFile.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/EnvFile.cs):

```csharp
    public static string CreateFromExample(string exampleText, string certificateFile)
    {
        var builder = new StringBuilder();
        foreach (var raw in (exampleText ?? string.Empty).Replace("\r\n", "\n", StringComparison.Ordinal).TrimEnd('\n').Split('\n'))
        {
            var line = raw.TrimEnd();
            var equals = line.IndexOf('=', StringComparison.Ordinal);
            if (line.Length > 0 && line[0] != '#' && equals > 0 && line.Substring(equals + 1).Trim().Length == 0)
            {
                var key = line.Substring(0, equals).Trim();
                var value = key switch
                {
                    "WORKSITE_CERT_FILE" => certificateFile,
                    "WORKSITE_JWT_SIGNING_KEY" => RandomSecret(48),
                    "WORKSITE_DEMO_PASSWORD" => RandomSecret(12),
                    _ when key.EndsWith("_PASSWORD", StringComparison.Ordinal) => RandomSecret(24),
                    _ => string.Empty,
                };
                line = key + "=" + value;
            }

            builder.Append(line).Append('\n');
        }

        return builder.ToString();
    }

    /// <summary>
    /// Creates a random secret of letters and digits (no characters that need quoting in a
    /// <c>.env</c> file, a connection string or a shell).
    /// </summary>
    /// <param name="length">The number of characters.</param>
    public static string RandomSecret(int length)
    {
        const string alphabet = "ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789";
        return RandomNumberGenerator.GetString(alphabet, length);
    }
```

Notice two choices in `RandomSecret`. The alphabet leaves out look-alike characters and anything that would need quoting in a `.env` file, a connection string or a shell. And `RandomNumberGenerator.GetString` is the cryptographic generator - never use `Random` for secrets.

The command that writes the file never changes an existing one, from [Builder.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Builder.cs):

```csharp
    public bool CreateEnvFile()
    {
        if (File.Exists(_paths.EnvFile))
        {
            _runner.Say($"{_paths.EnvFile} already exists; it was not changed.");
            return false;
        }

        File.WriteAllText(_paths.EnvFile, EnvFile.CreateFromExample(File.ReadAllText(_paths.EnvExampleFile), BuilderPaths.DefaultCertificateFile));
        _runner.Say($"Created {_paths.EnvFile} with random secrets (git ignores this file). The demo account's password is in it.");
        return true;
    }
```

Notice that `run` calls this every time and it is harmless: the first run writes the file and every later run keeps it. Name `.env` (and the build program's `artifacts/` folder) in `.gitignore`; they are the only ignore rules the application writes. The build program's tests check the secret lengths, that two runs give different secrets, and that a secret uses only letters and digits.

### The certificate

The containerized backend serves HTTPS with a certificate your browsers already trust: the ASP.NET Core development certificate. The container cannot reach the machine's certificate store, so the build program exports it to a password-protected `.pfx` file outside the repository, and Compose mounts that file. This is the export, from [samples/WorkSite/build/WorkSite.BuildFrontend/Steps/DevCertificateStep.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Steps/DevCertificateStep.cs):

```csharp
        var result = await _runner.RunAsync(
            "dotnet",
            new[] { "dev-certs", "https", "--export-path", file, "--password", password, "--format", "Pfx" },
            echo: false,
            cancellationToken: cancellationToken).ConfigureAwait(false);
        if (!result.Succeeded || !File.Exists(file))
        {
            throw new BuilderException(
                "The HTTPS development certificate could not be exported:" + Environment.NewLine + ToolRunner.Tail(result.Output, 10) + Environment.NewLine
                + "Create and trust one with: dotnet dev-certs https --trust");
        }

        if (!RuntimeInformation.IsOSPlatform(OSPlatform.Windows))
        {
            // The web container runs as an unprivileged user that is not this user, so the file
            // must be world-readable to be usable through the bind mount. The private key inside
            // is encrypted with the password.
            File.SetUnixFileMode(file, UnixFileMode.UserRead | UnixFileMode.UserWrite | UnixFileMode.GroupRead | UnixFileMode.OtherRead);
        }
```

Notice the comment on the file mode: on Linux and macOS the container's user is not you, so the file must be readable by others to be usable through the mount, and the private key inside stays encrypted with the password. The step never changes what the machine trusts; trusting is your own `dotnet dev-certs https --trust`, once.

`Inspect` opens the file and returns the SHA-256 thumbprint, subject and expiry, which `run` uses to refuse an expired certificate and to recognize the server when it waits for it:

```csharp
    public static (string Thumbprint, string Subject, DateTime NotAfter) Inspect(string file, string password)
    {
        if (string.IsNullOrWhiteSpace(file) || !File.Exists(file))
        {
            throw new BuilderException($"The certificate file '{file}' does not exist. Run `WorkSite.BuildFrontend cert`.");
        }

        try
        {
            using var certificate = X509CertificateLoader.LoadPkcs12FromFile(file, password);
            return (certificate.GetCertHashString(HashAlgorithmName.SHA256), certificate.Subject, certificate.NotAfter);
        }
        catch (CryptographicException exception)
        {
            throw new BuilderException($"The certificate file '{file}' could not be opened with the password in .env. Run `WorkSite.BuildFrontend cert` to export it again.", exception);
        }
    }
```

The default place is a folder in your home directory, outside the repository, from [BuilderPaths.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/BuilderPaths.cs):

```csharp
    /// <summary>The default place the development certificate is exported to: a folder in the
    /// user's home directory, outside the repository.</summary>
    public static string DefaultCertificateFile
        => Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.UserProfile), ".aspnet", "https", "worksite-dev.pfx");
```

Notice every failure message names the command that fixes it. When the certificate expires, `run` refuses with the three commands that renew it: `dotnet dev-certs https --clean`, `dotnet dev-certs https --trust`, then the build program's `cert`.

### The image

The image's build context is the PUBLISHED backend, not the source tree. There is ONE image stage: the .NET SDK never enters the image; `dotnet publish` runs on the build machine and the image copies its output onto the ASP.NET Core runtime image. This is the whole Dockerfile, from [samples/WorkSite/docker/Dockerfile](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/docker/Dockerfile):

```dockerfile
# The WorkSite web application: the ASP.NET Core backend, which also serves the built frontend
# (the static files in frontend-built/, which publishing carries along). The build context is the
# published application (samples/WorkSite/artifacts/publish), which `WorkSite.BuildFrontend run`
# prepares. WORKDIR is the content root, where the backend looks for frontend-built/.
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY . .
USER $APP_UID
ENTRYPOINT ["dotnet", "WorkSite.Api.dll"]
```

Notice three lines. `WORKDIR /app` makes the working folder the content root, which is where the backend looks for `frontend-built/` - a backend started from another folder than its publish folder has that other folder as its content root and serves no frontend (ASP.NET Core's usual rule). `USER $APP_UID` runs as the image's unprivileged user, which is why the exported certificate must be readable by others. And nothing in the image is secret: the connection string, signing key, certificate password and demo password reach the container only as environment variables from `.env`, and the certificate only as a read-only mount.

What goes into the image is exactly the publish folder: the backend's assemblies, `appsettings.json`, and `frontend-built/` with the site and the notices it serves. The build program publishes into an EMPTY folder, then checks that the site came along. This is from [samples/WorkSite/build/WorkSite.BuildFrontend/Steps/ContainerStep.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Steps/ContainerStep.cs):

```csharp
    public async Task PublishBackendAsync(CancellationToken cancellationToken = default)
    {
        if (Directory.Exists(_paths.PublishDirectory))
        {
            Directory.Delete(_paths.PublishDirectory, recursive: true);
        }

        _runner.Say("Publishing the backend ...");
        var result = await _runner.RunAsync(
            "dotnet",
            new[] { "publish", _paths.ApiProject, "--configuration", "Release", "--output", _paths.PublishDirectory, "--nologo", "--verbosity", "quiet" },
            _paths.Layout.Root,
            echo: false,
            cancellationToken: cancellationToken).ConfigureAwait(false);
        if (!result.Succeeded || !File.Exists(Path.Combine(_paths.PublishDirectory, "WorkSite.Api.dll")))
        {
            throw new BuilderException("Publishing the backend failed:" + Environment.NewLine + ToolRunner.Tail(result.Output, 40));
        }

        var builtFolder = CodeBrix.WebPlatform.Core.Applications.BuiltFrontend.FolderName;
        if (!File.Exists(Path.Combine(_paths.PublishDirectory, builtFolder, "index.html")))
        {
            throw new BuilderException($"The published backend has no {builtFolder}/index.html; the frontend was not built into it.");
        }
    }
```

Notice the delete at the top: `dotnet publish` does not remove stale files from an existing publish folder, so a file removed from the site would otherwise live on in the image. The backend project needs nothing in its `.csproj` for the copy of `frontend-built/`; the Backend package's build targets do it.

### The Compose file

Two services on a private network. The database publishes no port to the host, has a health check, and keeps its data in a named volume. The web service is built from the publish folder, waits for the database to be healthy, runs as Production with HTTPS from the mounted certificate, gets its settings as environment variables, and listens on localhost only. This is adapted from [samples/WorkSite/docker/compose.yaml](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/docker/compose.yaml); the blueprint elides the PostgreSQL image's tag, and the Compose file itself is the source of truth for it:

```yaml
name: worksite

services:
  db:
    image: postgres:...
    restart: unless-stopped
    environment:
      POSTGRES_USER: worksite
      POSTGRES_PASSWORD: ${WORKSITE_DB_PASSWORD:?set WORKSITE_DB_PASSWORD in .env}
      POSTGRES_DB: postgres
    volumes:
      - worksite-db:/var/lib/postgresql
    # Nothing is published to the host: only the web container, on the private network below,
    # can reach the database.
    networks: [worksite]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U worksite -d postgres"]
      interval: 3s
      timeout: 3s
      retries: 20

  web:
    image: worksite-web:local
    build:
      context: ../artifacts/publish
      dockerfile: ../../docker/Dockerfile
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ASPNETCORE_URLS: https://+:8443
      ASPNETCORE_Kestrel__Certificates__Default__Path: /https/worksite-dev.pfx
      ASPNETCORE_Kestrel__Certificates__Default__Password: ${WORKSITE_CERT_PASSWORD:?set WORKSITE_CERT_PASSWORD in .env}
      ConnectionStrings__WorkSite: Host=db;Port=5432;Database=worksite;Username=worksite;Password=${WORKSITE_DB_PASSWORD};SSL Mode=Disable
      Jwt__SigningKey: ${WORKSITE_JWT_SIGNING_KEY:?set WORKSITE_JWT_SIGNING_KEY in .env}
      Demo__Enabled: ${WORKSITE_DEMO_ENABLED:-false}
      Demo__Username: ${WORKSITE_DEMO_USERNAME:-demo}
      Demo__Password: ${WORKSITE_DEMO_PASSWORD:-}
    volumes:
      - ${WORKSITE_CERT_FILE:?set WORKSITE_CERT_FILE in .env}:/https/worksite-dev.pfx:ro
    ports:
      - "127.0.0.1:${WORKSITE_HTTPS_PORT:-8443}:8443"
    networks: [worksite]

volumes:
  worksite-db:

networks:
  worksite:
```

Notice the `${...}` forms: every value marked that way comes from `.env`. `${NAME:?message}` makes Compose refuse to start when the value is empty or missing, and `${NAME:-default}` supplies a default. The sections below take the file apart service by service.

The build program always names the Compose file and the settings file, so `docker compose` never picks up another project's, from [ContainerStep.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Steps/ContainerStep.cs):

```csharp
    public IReadOnlyList<string> ComposeArguments(params string[] command)
    {
        var arguments = new List<string> { "compose", "--file", _paths.ComposeFile, "--env-file", _paths.EnvFile };
        arguments.AddRange(command);
        return arguments;
    }
```

Notice that every Compose command of the build program - `up`, `logs`, `down` - goes through this one method.

### The db service: private, durable and health-checked

The `db` service publishes NO port. It joins a user-defined network that only the web service also joins, and the web service reaches it by its service name (`Host=db`). Its data directory is a named volume, so removing the container keeps the data. Its health check runs `pg_isready` inside the container, and Compose reads it for the web service's `depends_on`. The service, adapted from the same file:

```yaml
  db:
    image: postgres:...
    restart: unless-stopped
    environment:
      POSTGRES_USER: worksite
      POSTGRES_PASSWORD: ${WORKSITE_DB_PASSWORD:?set WORKSITE_DB_PASSWORD in .env}
      POSTGRES_DB: postgres
    volumes:
      - worksite-db:/var/lib/postgresql
    # Nothing is published to the host: only the web container, on the private network below,
    # can reach the database.
    networks: [worksite]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U worksite -d postgres"]
      interval: 3s
      timeout: 3s
      retries: 20
```

Notice `POSTGRES_DB: postgres`: the image creates only its maintenance database. The application database (`worksite`, named in the web service's connection string) is created by the backend itself on first start, from the maintenance database. [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) covers how the backend does that through [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md).

The volume and the network are declared at the end of the file:

```yaml
volumes:
  worksite-db:

networks:
  worksite:
```

Compose names the volume after the project: `name: worksite` plus `worksite-db` gives `worksite_worksite-db`, the name to remove with Docker yourself when you want to start from an empty database. Pin the PostgreSQL image's major version: the build program's tests refuse `postgres:latest`, so `run` never moves the database server under the data, and a test also keeps the promise that the `db` service has no `ports:`.

### The web service: built, waiting, configured, serving HTTPS

The web service starts only once PostgreSQL is healthy, and both services come back after a crash or a restart of the Docker engine. From the same file:

```yaml
  web:
    image: worksite-web:local
    build:
      context: ../artifacts/publish
      dockerfile: ../../docker/Dockerfile
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
```

Notice the build context: `../artifacts/publish`, relative to the Compose file in `docker/`, is the publish folder the build program prepared; the Dockerfile is named relative to that context. `restart: unless-stopped` restarts a container unless someone stopped it.

Its settings come as environment variables:

```yaml
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ASPNETCORE_URLS: https://+:8443
      ASPNETCORE_Kestrel__Certificates__Default__Path: /https/worksite-dev.pfx
      ASPNETCORE_Kestrel__Certificates__Default__Password: ${WORKSITE_CERT_PASSWORD:?set WORKSITE_CERT_PASSWORD in .env}
      ConnectionStrings__WorkSite: Host=db;Port=5432;Database=worksite;Username=worksite;Password=${WORKSITE_DB_PASSWORD};SSL Mode=Disable
      Jwt__SigningKey: ${WORKSITE_JWT_SIGNING_KEY:?set WORKSITE_JWT_SIGNING_KEY in .env}
      Demo__Enabled: ${WORKSITE_DEMO_ENABLED:-false}
      Demo__Username: ${WORKSITE_DEMO_USERNAME:-demo}
      Demo__Password: ${WORKSITE_DEMO_PASSWORD:-}
    volumes:
      - ${WORKSITE_CERT_FILE:?set WORKSITE_CERT_FILE in .env}:/https/worksite-dev.pfx:ro
    ports:
      - "127.0.0.1:${WORKSITE_HTTPS_PORT:-8443}:8443"
    networks: [worksite]
```

| Variable | What it sets |
| --- | --- |
| `ASPNETCORE_ENVIRONMENT` | Production, which turns on HSTS in the sample's pipeline (`UseHsts` runs outside Development) |
| `ASPNETCORE_URLS` | Where the server listens inside the container: always HTTPS on 8443 |
| `ASPNETCORE_Kestrel__Certificates__Default__Path` and `__Password` | The default certificate: the mounted `.pfx` and its password |
| `ConnectionStrings__WorkSite` | The PostgreSQL connection string; `configuration.GetConnectionString("WorkSite")` returns it |
| `Jwt__SigningKey` | The key that signs the sign-in tokens, bound into the `Jwt` section's class |
| `Demo__Enabled`, `Demo__Username`, `Demo__Password` | The demo account created on first setup |

Notice how the names map. ASP.NET Core reads environment variables as configuration, with `__` (two underscores) as the section separator: `ConnectionStrings__WorkSite` is `ConnectionStrings:WorkSite`, and `Jwt__SigningKey` is `Jwt:SigningKey`. `appsettings.json` in the image holds the non-secret defaults. `.env` is read by Compose for interpolation only: the web container sees only the variables listed under `environment:`.

Notice four details in the values. `ConnectionStrings__WorkSite` uses `${WORKSITE_DB_PASSWORD}` without `:?`, because the `db` service's own `:?` already refuses an empty value for the whole file. `SSL Mode=Disable` is there because the database traffic never leaves the private Compose network; a database reached over a real network needs `Require` or `VerifyFull` - the [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) AGENT-README's CONNECTION STRINGS section covers them. The certificate is mounted read-only (`:ro`). And `127.0.0.1:` on the published port keeps the site off the machine's network interfaces; a build-program test checks the prefix is there. The container always listens on 8443; the host side is `WORKSITE_HTTPS_PORT`, which is also the port `run` probes and prints.

The development certificate is for `localhost`. For a real host name you would mount a certificate for that name the same way; the sample shows only the development certificate.

### Reading the settings in the backend

The backend binds those variables into one settings class and checks them at start-up, naming each value by its environment-variable spelling, so a container that fails to start says exactly which variable to set. This is from [samples/WorkSite/backend/WorkSite.Api/Configuration/WorkSiteSettings.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Configuration/WorkSiteSettings.cs):

```csharp
    public static WorkSiteSettings Load(IConfiguration configuration)
    {
        var settings = new WorkSiteSettings
        {
            ConnectionString = configuration.GetConnectionString(ConnectionStringName),
        };
        configuration.GetSection("Jwt").Bind(settings.Jwt);
        configuration.GetSection("Auth").Bind(settings.Auth);
        configuration.GetSection("Demo").Bind(settings.Demo);
        configuration.GetSection("Security").Bind(settings.Security);
        configuration.GetSection("RateLimiting").Bind(settings.RateLimiting);
        if (string.IsNullOrWhiteSpace(settings.Security.ContentSecurityPolicy))
        {
            settings.Security.ContentSecurityPolicy = SecuritySettings.DefaultContentSecurityPolicy;
        }

        var problems = settings.Validate();
        if (problems.Count > 0)
        {
            throw new WorkSiteConfigurationException(problems);
        }

        return settings;
    }
```

The validation names what a backend started anywhere must be given:

```csharp
        if (string.IsNullOrWhiteSpace(ConnectionString))
        {
            problems.Add("ConnectionStrings__WorkSite is required: the PostgreSQL connection string, " +
                         "for example Host=db;Database=worksite;Username=worksite;Password=...");
        }

        if (string.IsNullOrWhiteSpace(Jwt.SigningKey))
        {
            problems.Add("Jwt__SigningKey is required: a random secret of at least 32 bytes used to sign access tokens.");
        }
        else if (Encoding.UTF8.GetByteCount(Jwt.SigningKey) < 32)
        {
            problems.Add("Jwt__SigningKey must be at least 32 bytes long.");
        }
```

Notice that every problem is collected before anything throws, so one start-up lists every missing setting at once - and that `Demo__Password` may be empty in Compose, in which case the backend's own check fails start-up if `Demo__Enabled` is true. [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) and [11 - Security and sign-in](11-security-and-sign-in.md) cover the settings sections the backend binds.

### A cache container beside them

The sample deploys two containers. A backend that caches through Redis adds a third: a Redis container on the same private network, started before the web container, never published to the host. These blocks are a pattern from [BLUEPRINTS-DockerDeployment.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DockerDeployment.md) - illustrative; no application in the repository contains them. The service:

```yaml
  cache:
    image: redis:alpine
    restart: unless-stopped
    # A pure cache: nothing is written to disk, and when memory runs short the least recently
    # used keys go first. Losing it costs speed, never data.
    command: ["redis-server", "--save", "", "--appendonly", "no", "--maxmemory", "128mb", "--maxmemory-policy", "allkeys-lru"]
    # Nothing is published to the host: only the web container can reach it.
    networks: [worksite]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 3s
      timeout: 3s
      retries: 20
```

The web service waits for both, and gets the cache's address and expiry:

```yaml
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
```

```yaml
      ConnectionStrings__Redis: cache:6379
      Cache__ReportMinutes: ${WORKSITE_REPORT_CACHE_MINUTES:-10}
```

And the settings file gains the expiry:

```bash
# How long a cached report lives, in minutes. Every change to a user's data clears that user's
# cached reports at once; this is only the upper bound.
WORKSITE_REPORT_CACHE_MINUTES=10
```

Notice what the cache does NOT have: a volume. A cache that survives a restart can serve data from before a change it never heard about; start empty. The Redis image has no health check of its own, so the Compose file supplies one, and the backend's `AbortOnConnectFail = false` covers a cache that restarts later. A new container image also goes into the application's own `THIRD-PARTY-NOTICES.txt`, under its container images, with its license. The backend side is in [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) and [CodeBrix.Redis](../libraries/CodeBrix.Redis.md).

### Start order and the health wait

The web container must not start - and fail its migration - while PostgreSQL is still initializing. `depends_on` with `condition: service_healthy` makes Compose wait for the `db` health check, and the build program's `up` adds `--wait-timeout 120` so Compose gives up rather than hanging. From [ContainerStep.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Steps/ContainerStep.cs):

```csharp
    /// <summary>
    /// Builds the web image and starts both containers in the background.
    /// </summary>
    /// <param name="cancellationToken">Stops docker.</param>
    /// <exception cref="BuilderException">Compose failed.</exception>
    public async Task UpAsync(CancellationToken cancellationToken = default)
    {
        _runner.Say("Building the web image and starting the containers ...");
        var result = await _runner.RunAsync("docker", ComposeArguments("up", "--build", "--detach", "--wait-timeout", "120"), _paths.Layout.Root, echo: false, cancellationToken: cancellationToken).ConfigureAwait(false);
        if (!result.Succeeded)
        {
            throw new BuilderException("`docker compose up` failed:" + Environment.NewLine + ToolRunner.Tail(result.Output, 40));
        }
    }
```

Inside the backend, the migration and seeding run BEFORE the pipeline is built, so a container that answers HTTP has a current schema. This is from [samples/WorkSite/backend/WorkSite.Api/Program.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Program.cs):

```csharp
        var builder = WebApplication.CreateBuilder(args);
        builder.Services.AddWorkSite();
        var app = builder.Build();

        try
        {
            app.Services.GetRequiredService<WorkSiteSettings>();
        }
        catch (WorkSiteConfigurationException e)
        {
            app.Logger.LogCritical("{Message}", e.Message);
            throw;
        }

        await DatabaseInitializer.InitializeAsync(app.Services, app.Lifetime.ApplicationStopping);
        app.UseWorkSite();
        await app.RunAsync();
```

Notice the order: settings first, logged as one Critical line listing every problem before the process ends; then the database; then the pipeline. When the database is not reachable at start, the migration throws, the process ends, and `restart: unless-stopped` starts it again - a restart loop visible in the web container's logs, not a half-started site.

After `compose up` returns, the backend may still be migrating. The build program waits for "the site works" - over HTTPS, through the real pipeline, with the database answering - without switching certificate validation off. The backend's `/api/health` reads the schema version from the database, so it fails while the database is unreachable. This is the action, from [samples/WorkSite/backend/WorkSite.Api/Controllers/HealthController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/HealthController.cs):

```csharp
    /// <summary>Reports whether the database answers, and its schema version.</summary>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 <c>{ status: "ok", databaseVersion }</c>; 503 when the database does not answer.</returns>
    [HttpGet]
    public async Task<IActionResult> Get(CancellationToken cancellationToken)
    {
        try
        {
            var version = await _schemaVersion.GetCurrentVersionAsync(cancellationToken);
            return Ok(new HealthResponse { Status = "ok", DatabaseVersion = version });
        }
        catch (Exception e) when (e is not OperationCanceledException)
        {
            _logger.LogError(e, "The health check could not reach the database.");
            return StatusCode(503, new HealthResponse { Status = "unavailable", DatabaseVersion = 0 });
        }
    }
```

The health action is marked `[WireIgnore]` and `[AllowAnonymous]`: no generated client, no sign-in ([04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md)). The build program polls it once a second until a deadline, with an `HttpClient` whose TLS callback accepts only a server certificate whose SHA-256 hash equals the exported certificate's thumbprint. From [ContainerStep.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Steps/ContainerStep.cs):

```csharp
    /// <summary>
    /// Waits until <c>https://localhost:&lt;port&gt;/api/health</c> answers 200. The connection
    /// is accepted only when the server presents exactly the exported development certificate
    /// (compared by SHA-256 thumbprint), so the wait does not depend on what this machine's
    /// certificate stores trust.
    /// </summary>
    /// <param name="port">The HTTPS port.</param>
    /// <param name="certificateThumbprint">The expected certificate's SHA-256 thumbprint (hex).</param>
    /// <param name="timeout">How long to keep trying.</param>
    /// <param name="cancellationToken">Stops the wait.</param>
    /// <returns>True when the site answered in time.</returns>
    public static async Task<bool> WaitUntilHealthyAsync(int port, string certificateThumbprint, TimeSpan timeout, CancellationToken cancellationToken = default)
    {
        using var handler = new SocketsHttpHandler
        {
            SslOptions = new SslClientAuthenticationOptions
            {
                RemoteCertificateValidationCallback = (_, certificate, _, _) =>
                    certificate != null && string.Equals(
                        Convert.ToHexString(SHA256.HashData(certificate.GetRawCertData())),
                        certificateThumbprint,
                        StringComparison.OrdinalIgnoreCase),
            },
        };
        using var client = new HttpClient(handler) { Timeout = TimeSpan.FromSeconds(5) };
        var deadline = DateTime.UtcNow + timeout;
        while (DateTime.UtcNow < deadline)
        {
            try
            {
                using var response = await client.GetAsync($"https://localhost:{port}/api/health", cancellationToken).ConfigureAwait(false);
                if (response.IsSuccessStatusCode)
                {
                    return true;
                }
            }
            catch (Exception exception) when (exception is HttpRequestException or TaskCanceledException && !cancellationToken.IsCancellationRequested)
            {
                // Not up yet.
            }

            await Task.Delay(TimeSpan.FromSeconds(1), cancellationToken).ConfigureAwait(false);
        }

        return false;
    }
```

Notice why the certificate is pinned by thumbprint rather than validation being switched off: only the server holding that exact certificate is accepted, and the wait works whether or not the machine trusts the certificate. Connection refusals and timeouts while the container starts are expected and swallowed; a cancellation by the user is not (the `when` filter checks the token). A 503 from the health action - "running, but the database does not answer" - is retried like any other non-success answer. The web image has no health check of its own; this wait from outside plays that part.

### Logs

The backend logs to the console; in a container that is `docker compose logs`. A deployment tool should show those lines itself when the site does not come up, which is what `run` does on a timeout. From [ContainerStep.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Steps/ContainerStep.cs):

```csharp
    /// <summary>
    /// Returns the last lines the web container logged.
    /// </summary>
    /// <param name="lines">How many lines.</param>
    /// <param name="cancellationToken">Stops docker.</param>
    public async Task<string> WebLogsAsync(int lines = 40, CancellationToken cancellationToken = default)
    {
        var result = await _runner.RunAsync("docker", ComposeArguments("logs", "--no-color", "--tail", lines.ToString(System.Globalization.CultureInfo.InvariantCulture), "web"), _paths.Layout.Root, echo: false, cancellationToken: cancellationToken).ConfigureAwait(false);
        return result.Output;
    }
```

The backend's start-up writes what it did with the database at Information level under its own category. This is from [samples/WorkSite/backend/WorkSite.Api/Startup/DatabaseInitializer.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Startup/DatabaseInitializer.cs):

```csharp
    public static async Task InitializeAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        var settings = services.GetRequiredService<WorkSiteSettings>();
        var logger = services.GetRequiredService<ILoggerFactory>().CreateLogger("WorkSite.Startup");

        var migrator = new DatabaseMigrator(settings.ConnectionString,
            services.GetRequiredService<ILoggerFactory>().CreateLogger<DatabaseMigrator>());
        var migration = await migrator.MigrateAsync(cancellationToken);
        if (migration.DatabaseCreated)
        {
            logger.LogInformation("Created database {Database}.", migrator.DatabaseName);
        }

        logger.LogInformation(
            migration.AppliedScripts.Count == 0
                ? "Database schema already current at version {Version} ({Applied} scripts applied)."
                : "Database schema now at version {Version} ({Applied} scripts applied).",
            migration.CurrentVersion, migration.AppliedScripts.Count);
```

And the PostgreSQL client's own categories (`PgSql`) are raised to Warning, so they do not drown those lines. This is the start of [appsettings.json](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/appsettings.json):

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "PgSql": "Warning"
    }
  },
```

Notice the three things a log tail then shows: whether the database was created, the schema version and how many scripts were applied, and - when the configuration is wrong - one Critical line listing every problem. To read the logs yourself, pass `--file` and `--env-file` as the build program does, so `docker compose logs` reads this application's project and not one found in the current folder.

### Upgrading a running deployment

You changed the backend, the frontend or the schema and want the running site to have the change without losing its data. Run `run` again. It rebuilds the frontend, publishes into an emptied folder, and `compose up --build` rebuilds `worksite-web:local` and recreates the web container from it; the `db` container and its volume are left as they are. The new backend's start-up applies only the schema scripts newer than the version recorded in the database, each in its own transaction, under an advisory lock. This is the heart of it, from [samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/DatabaseMigrator.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/DatabaseMigrator.cs):

```csharp
            var previous = await ReadVersionAsync(connection, cancellationToken);
            var applied = new List<MigrationScript>();
            foreach (var script in _scripts.Where(s => s.Version > previous))
            {
                await ApplyAsync(connection, script, cancellationToken);
                applied.Add(script);
            }
```

`stop` is Compose's `down`, which keeps the volume, from [ContainerStep.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/Steps/ContainerStep.cs):

```csharp
    /// <summary>
    /// Stops and removes both containers and their network. The database volume is kept, so
    /// the data is there again on the next start.
    /// </summary>
    /// <param name="cancellationToken">Stops docker.</param>
    /// <exception cref="BuilderException">Compose failed.</exception>
    public async Task DownAsync(CancellationToken cancellationToken = default)
    {
        var result = await _runner.RunAsync("docker", ComposeArguments("down"), _paths.Layout.Root, echo: false, cancellationToken: cancellationToken).ConfigureAwait(false);
        if (!result.Succeeded)
        {
            throw new BuilderException("`docker compose down` failed:" + Environment.NewLine + ToolRunner.Tail(result.Output, 20));
        }
    }
```

The rules that keep an upgrade safe:

- Schema scripts only ever ADD: a new column with a default, a new table, a new index. An upgrade that needs data moved is written as such a script too. Editing an applied script changes nothing on databases that already recorded it.
- A failing script is rolled back and stops start-up; the web container then restarts in a loop and the old schema is untouched. Fix the script and run again.
- The `db` image is pinned to one PostgreSQL major version, so `run` never moves the database server under the data. The sample has no step for moving the data to another major version.
- Nothing in the sample deletes the volume. To start from an empty database, remove `worksite_worksite-db` with Docker yourself.

[10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) covers the versioned schema and the advisory lock in full.

### Taking the site offline for maintenance

While a file named `app-offline.html` is at the top of `wwwroot/`, the backend is OFFLINE, with no restart to go offline or to come back. Every request below `/api`, hubs included, is answered 503 with the standard error body (code `offline`) and `Cache-Control: no-store`; every other request - each frontend application's pages, the built files, the fallbacks - is answered 503 with the file's content. Your other files in `wwwroot/` are served as usual, so the offline page may use its own stylesheet or images from there. Delete the file to bring the site back. In the frontend, a REST call made while offline fails with an `ApiError` whose `is_offline()` is true, and a hub keeps retrying and connects again once the file is gone. The file works with `wwwroot/` created after start-up too; WorkSite's maintainer file checks it against a backend started from a publish folder.

## Running without containers

Day-to-day backend work does not need an image. The sample offers three things that need no Compose deployment.

**Build and test the whole backend with plain dotnet.** From WorkSite's maintainer file:

```text
The backend alone builds and tests with plain dotnet:

    dotnet build WorkSite.slnx
    dotnet test --solution WorkSite.slnx

The backend tests start a throw-away PostgreSQL container through
CodeBrix.Docker and fail (they do not skip) when Docker is not available.
```

Notice the second paragraph: Docker must be running, but no `.env`, no image and no Compose file are involved. The tests start their own PostgreSQL through [CodeBrix.Docker](../libraries/CodeBrix.Docker.md); [12 - Testing your web application](12-testing-your-web-application.md) shows how.

**Start the backend from a publish folder.** A backend started from `artifacts/publish`, as `run` leaves it, serves the API and the built frontend. It needs only what the settings check lists: the connection string of any reachable PostgreSQL server and a signing key, as environment variables or configuration. It creates its own database on that server on first start. Start it from its PUBLISH folder, or with that folder as the working directory, because its content root is where it looks for `frontend-built/`; with another working folder, pass `--contentRoot <folder>`. The `db` container publishes no port, so a backend outside Compose cannot use the Compose database - point it at another PostgreSQL server.

**Serve the frontend alone with hot reload.** `serve` runs `dx serve`. Its REST calls and hubs need a backend at the same origin, and WorkSite's `Dioxus.toml` sets no proxy for `/api`, so under `serve` they fail; [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) shows the `[[web.proxy]]` table that adds one.

> [!NOTE]
> The backend project has no `Properties/launchSettings.json` and its `appsettings.json` holds no connection string, so `dotnet run` in the project folder stops at once with the configuration message until `ConnectionStrings__WorkSite` and `Jwt__SigningKey` are set. That is deliberate: no secrets in the repository.

The single-file build programs, such as SoundAndPicture's, use a simpler `run`: build, then start the backend in Release at a fixed address with `dotnet run --project <backend> --configuration Release --no-launch-profile --urls <address>`.

## Beyond the sample

The sample's deployment is a local Compose pair. These deployment topics are not shown by any sample: a production deployment with a real certificate, a reverse proxy in front, an image registry, secrets from a secret store, a health check on the web container itself, and an image built from source in a multi-stage Dockerfile; backing up and restoring the database volume, and moving to another PostgreSQL major version; and a backend that waits and tries again at start-up while the database is not reachable yet, rather than relying on Compose's start order. The repository's [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) keeps that list. What the sample does show carries over: settings as environment variables, secrets only from outside the image, the database private to its network, the schema migrated by the backend at start, and a health probe that reads the database.

Behind a reverse proxy that compresses, switch off the platform's compression with the three options above. The build program's tests guard the deployment's promises - the `db` service has no `ports:`, the web port is bound to `127.0.0.1`, the PostgreSQL image is not `latest`, the health action is not in the generated client - and [12 - Testing your web application](12-testing-your-web-application.md) shows that style of test.

## Pitfalls

- **The site in the container is the previous one.** Build the frontend before publishing the backend, and publish into an empty folder.
- **A built file was shrunk or compressed by hand.** Its name stops matching its content and its copies are stale. Leave `frontend-built/` to the build.
- **The notices file disappeared.** A full build removes it; write it with `WriteBuiltFile` after every build.
- **A profiling build was shipped.** `KeepFunctionNames = true` is for measuring only.
- **Sizes compared across configurations.** Compare Release builds; a Debug build is not compressed and not shrunk unless split.
- **Compose picked up the wrong settings.** Always pass `--file docker/compose.yaml --env-file .env` from the application folder.
- **`stop` fails.** It needs `.env`; Compose reads it even to remove the containers.
- **The web container restarts in a loop.** Read its logs: a configuration problem is one Critical line naming every variable; a failed schema script or an unreachable database is logged before the process ends.
- **The certificate cannot be read in the container.** On Linux and macOS the exported file must be readable by others; the build program's `cert` sets that.
- **The certificate expired.** Renew it with `dotnet dev-certs https --clean`, `dotnet dev-certs https --trust`, then the build program's `cert`.
- **A backend started from another folder serves no frontend.** Its content root must be the publish folder.
- **`CompressResponses` switched on for answers that mix secrets with user text.** Leave it off unless the answers hold no secret.

## Checklist

- [ ] Every size you read or budget comes from a Release build
- [ ] Each frontend's release profile optimizes for size, with link-time optimization, one code-generation unit, abort on panic and no `strip`
- [ ] Nothing shrinks, renames or compresses files in `frontend-built/` after `BuildAsync`
- [ ] The WasmShrink package is not referenced by the backend or by anything deployed
- [ ] The build program prints the size report and, where size matters, budget tests hold each application's downloads
- [ ] The application's own `THIRD-PARTY-NOTICES.txt` lists its fonts, its stylesheet tool, its packages and its container images
- [ ] The build program writes the combined notices with `WriteBuiltFile` after every build, with the build's configuration, and the site links to `/THIRD-PARTY-NOTICES.txt`
- [ ] `.env.example` is committed with no values; `.env` and `artifacts/` are ignored
- [ ] The image is built from an empty publish folder with the frontend already in it, and carries no secret
- [ ] The database publishes no port, keeps its data in a named volume, has a health check, and its image is pinned to one major version
- [ ] The web service waits for a healthy database, takes every setting as an environment variable, mounts its certificate read-only and publishes its port on `127.0.0.1` only
- [ ] The backend checks its settings and migrates the schema before it builds the pipeline
- [ ] The deployment waits for a health probe that reads the database, and shows the web container's logs when it does not answer
- [ ] Schema scripts only add, and an upgrade is a second `run` that keeps the volume

---

**Where to go next**

- [15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) - the next chapter: the add-ins that make a frontend heavy, and how to keep them in check
- [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) - splitting the applications whose sizes this chapter measures
- [WasmShrink add-in](add-ins/WasmShrink.md), [CodeBrix.Docker](../libraries/CodeBrix.Docker.md) and [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) - the shrinking tool, the container library and the database provider behind this chapter
- [The WorkSite sample on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/WorkSite) - the build program, Dockerfile and Compose file quoted above
