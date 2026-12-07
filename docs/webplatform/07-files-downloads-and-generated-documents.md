<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Files, downloads and generated documents</sub>

# Files, downloads and generated documents

**By the end of this chapter you will be able to put files on a page as assets, serve the backend's own files by name with the right content type, entity tag and caching, let the frontend read a long file in parts, declare file sources that need no controller, and build CSV, zip, PDF and Excel files on the backend from one user's data - then download them from the page and test what they contain.** The backend is C# on ASP.NET Core, so documents are generated there with the CodeBrix family's own libraries: [CodeBrix.Compression](../libraries/CodeBrix.Compression.md) for zip archives, [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) and its document-creation companion for PDF, and [FreePPlus](../libraries/FreePPlus.md) for Excel workbooks.

The samples come from the sample applications of the CodeBrix.WebPlatform repository - [WorkSite](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/WorkSite) and [SoundAndPicture](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/SoundAndPicture) - and from the [GoddessTempleDiscovery](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GoddessTempleDiscovery) sample of the CodeBrix.WebPlatform.GameEngine repository, whose Field Journal is a complete PDF built on the backend. Where a sample is a pattern - a technique no application in the repositories contains - the text says so; most of the zip, PDF and workbook builders below are patterns, written against WorkSite's data in [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md).

## The four kinds of file

An application handles files in four ways, and each has one right tool.

| Kind | Example | How it reaches the browser | Section |
|---|---|---|---|
| Assets the frontend bundles | The stylesheet, the page icon, screenshots, the page's fonts | `asset!()` in the Rust code; the build copies them into the site | [Assets the frontend bundles](#assets-the-frontend-bundles) |
| The backend's own files, by name | Sound effects, a music track, model files | A `[WireFile]` action of a controller | [File answers](#file-answers-wirefile-actions) |
| A named set of files with no controller | An add-in's artwork, a game's sounds | One `[assembly: WireFileSource]` line | [File sources](#file-sources) |
| Documents built per request | A CSV export, a zip, a PDF report, a workbook | A `[WireFile]` action that answers one user's data with `no-store` | [Documents built on the backend](#documents-built-on-the-backend) |

```mermaid
flowchart LR
  A[Frontend assets] --> S[The built site]
  D[Files on disk or embedded] --> W["[WireFile] action"]
  D --> F["[assembly: WireFileSource]"]
  B[One user's rows] --> G[CSV, zip, PDF, xlsx builder]
  G --> W
  W --> C["Generated _url, _bytes, _stream"]
  F --> M["Generated file_sources module"]
  C --> P[The page]
  M --> P
  S --> P
```

## Assets the frontend bundles

### The stylesheet, the icon and the meta tags

Each file the frontend needs is an `Asset` constant made with `asset!()`, which the build copies into the site - normally with a hash in its name - and turns into its served address. The root component places them in the document head. From WorkSite's [`main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
/// The stylesheet the platform generates with Tailwind (build output, in assets/generated/).
const TAILWIND_CSS: Asset = asset!("/assets/generated/tailwind.css");
/// Served without a hash suffix, at the fixed path `/assets/favicon.svg` that `index.html` also
/// links, so the browser finds the icon before the app has started.
const FAVICON: Asset = asset!("/assets/favicon.svg", AssetOptions::builder().with_hash_suffix(false));
```

```rust
    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        document::Link { rel: "icon", r#type: "image/svg+xml", href: FAVICON }
        document::Meta { name: "description", content: "WorkSite: record the hours you work for clients and projects, and see where your time goes." }
        document::Meta { name: "theme-color", content: "#4f46e5" }
```

The stylesheet is build output the application names and never edits. The favicon is asked for without a hash suffix because `index.html` also links it at a fixed address. Do not set the page title with `document::Title`: the shared crate's `browser::set_title` is the call that works under the platform's Content-Security-Policy.

### Pictures as hashed assets

A hashed asset name can be cached by the browser for as long as it likes, because a changed file gets a new name. WorkSite's marketing pages declare each screenshot as an asset and pass it to a frame component as a string. From [`common.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/common.rs) and [`home.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/home.rs):

```rust
pub const SHOT_DASHBOARD: Asset = asset!("/assets/screenshots/dashboard.png");
pub const SHOT_TIME: Asset = asset!("/assets/screenshots/time.png");
pub const SHOT_CLIENTS: Asset = asset!("/assets/screenshots/clients.png");
pub const SHOT_REPORTS: Asset = asset!("/assets/screenshots/reports.png");
pub const SHOT_MOBILE: Asset = asset!("/assets/screenshots/mobile.png");
```

```rust
                div { class: "mx-auto mt-14 max-w-5xl sm:mt-16",
                    BrowserShot {
                        src: SHOT_DASHBOARD.to_string(),
                        alt: "The WorkSite dashboard: hours today, this week and this month, a bar chart of the last 14 days, top projects and recent entries.",
                        eager: true,
                    }
                }
```

The frame component sets a fixed aspect-ratio box, `width` and `height` attributes, `loading` lazy (eager for the first image) and `decoding="async"`, so the layout does not jump while the image loads. Write meaningful `alt` text: it is the only description a screen-reader user gets.

### The page's fonts

An application may supply and use fonts of its own; this is intended and supported. The CodeBrix.WebPlatform packages ship no font, and the platform's libraries use only fonts that ship in a CodeBrix.* NuGet package. The usual route, from the core AGENT-README's FONTS section, is a folder asset - which keeps its files' names - with each font's license file beside it:

```rust
    #[used]
    static FONTS: Asset = asset!("/assets/fonts", AssetOptions::folder());
```

The `@font-face` rule in the frontend's `tailwind.css` then names the font at its fixed, absolute address (`/assets/fonts/Roboto.ttf` in the AGENT-README's example). The backend serves it as `font/ttf` with `Cache-Control: no-cache`, so the browser keeps it and revalidates it on each page load. A pattern in [BLUEPRINTS-FilesAndFileSources.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-FilesAndFileSources.md) preloads the faces every page sets text in, and a several-application site can serve one font folder from its root application for all of them. Chapter [09 - Components, forms and styling](09-components-forms-and-styling.md) covers the theme side.

## File answers: [WireFile] actions

### Declare an action that answers a file

An action that answers a file rather than JSON is a GET marked `[WireFile]`. It needs no `[ProducesResponseType]` and reads no body; it validates its route and query values like any action, so a bad request still gets the standard error body. The build writes three functions for it into the controller's module of the generated `api.rs`:

| Function | What it does |
|---|---|
| `<name>_url(args)` | The address, for an image's `src`, a link, or `browser::navigate` |
| `<name>_bytes(args)` | The whole file as `Vec<u8>`, fetched with the cache mode "no-cache" |
| `<name>_stream(args)` | The body in pieces as it arrives, as a `ByteStream` |

With `[WireFile(CanSeek = true)]` it gets two more: `<name>_range`, which answers a `FilePart` (the bytes, where they start and the whole file's size), and `<name>_stream_from`, the body from a byte offset. No other action of the controller may be named with those suffixes; the mapper reports the clash. Chapter [05 - Endpoint kinds](05-endpoint-kinds.md) places file actions among every other kind of action.

### Serve the backend's own file from disk, with an entity tag

The SoundAndPicture sample serves short sound files by name. The action looks the name up in an injected library and answers the file from disk with its own content type and a strong entity tag - never a byte array built per request - or a 404 whose message lists the names that do exist. From [`EffectsController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Api/Controllers/EffectsController.cs):

```csharp
[ApiController]
[AllowAnonymous]
[Route("api/effects")]
public sealed class EffectsController : ControllerBase
{
    private readonly SoundLibrary library;

    /// <summary>Creates the controller.</summary>
    /// <param name="library">The sound files (one for the backend).</param>
    public EffectsController(SoundLibrary library)
    {
        this.library = library;
    }

    /// <summary>A short sound by its file name (such as "hit.flac").</summary>
    /// <param name="file">The file name.</param>
    /// <returns>The file from disk (audio/flac) with its entity tag, or 404 with the standard problem body.</returns>
    [HttpGet("{file}")]
    [WireFile]
    public IActionResult Effect(string file)
    {
        SoundFile sound = library.GetEffect(file);
        if (sound == null) return new ApiProblemResult(ApiProblems.NotFound("There is no sound named '" + file + "'. The sounds are: " + string.Join(", ", library.EffectNames) + "."));
        return PhysicalFile(sound.Path, sound.ContentType, null, new EntityTagHeaderValue(sound.ETag));
    }
}
```

`[AllowAnonymous]` (or an authorization attribute) belongs on every controller: the platform's rules ask every address to say who may call it. Serve sound as its own type (`audio/flac`, `audio/ogg`), not `application/octet-stream`.

### Keep the files in an assets library copied beside the backend

The files themselves live in a plain class library whose project file marks its folder `CopyToOutputDirectory` and `CopyToPublishDirectory`. Every project that references it - the backend and its tests - gets the files in its own output folder, and a published backend carries them. From [`SoundAndPicture.Assets.csproj`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Assets/SoundAndPicture.Assets.csproj):

```xml
  <ItemGroup>
    <!--
      The sample's sound files (made for the sample with ffmpeg; Sounds/SOUND-FILES.txt says how), copied as they are
      into the output folder of every project that references this one (the backend, the tests) and into a published
      backend, below Sounds/. SoundLibrary finds them there, and the backend serves them as FILES from disk (a physical
      file answer, never a byte array built per request). Sounds/effects/ holds the short sounds the frontend loads
      whole, Sounds/tracks/ the Ogg/Vorbis file it streams.
    -->
    <None Include="Sounds\**\*" CopyToOutputDirectory="PreserveNewest" CopyToPublishDirectory="PreserveNewest" />
  </ItemGroup>
```

The library indexes the files once, at start-up, by lower-case file name, and computes each file's strong entity tag - the quoted hex SHA-256 of its bytes - when the description is made; the bytes stay on disk. From [`SoundFile.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Assets/SoundFile.cs):

```csharp
    public SoundFile(string name, string path, string contentType)
    {
        ArgumentNullException.ThrowIfNull(name);
        ArgumentNullException.ThrowIfNull(path);
        ArgumentNullException.ThrowIfNull(contentType);
        Name = name;
        Path = path;
        ContentType = contentType;
        using FileStream stream = File.OpenRead(path);
        Length = stream.Length;
        ETag = "\"" + Convert.ToHexStringLower(SHA256.HashData(stream)) + "\"";
    }
```

Looking a name up in a dictionary of files found at start-up means a name such as `../tracks/music.ogg` is not there at all: no path is ever built from the request. The library is registered once as a singleton (`builder.Services.AddSingleton<SoundLibrary>();`), so every member must be safe to call from several threads at once.

### Let the frontend read a long file in parts

A long file the frontend seeks in - a music track an audio engine streams - is served by an action marked `[WireFile(CanSeek = true)]`. The platform's result filter turns on range processing for the file result, so the action does nothing itself for ranges. From [`TracksController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Api/Controllers/TracksController.cs):

```csharp
    /// <summary>A track by its file name (such as "music.ogg"), readable in parts.</summary>
    /// <param name="file">The file name.</param>
    /// <returns>The file from disk (audio/ogg) with its entity tag (206 for a range request), or 404 with the standard problem body.</returns>
    [HttpGet("{file}")]
    [WireFile(CanSeek = true)]
    public IActionResult Track(string file)
    {
        SoundFile track = library.GetTrack(file);
        if (track == null) return new ApiProblemResult(ApiProblems.NotFound("There is no track named '" + file + "'. The tracks are: " + string.Join(", ", library.TrackNames) + "."));
        return PhysicalFile(track.Path, track.ContentType, null, new EntityTagHeaderValue(track.ETag));
    }
```

What the generator writes for it, adapted from SoundAndPicture's generated `api.rs` as shown in [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```rust
/// `SoundAndPicture.Api.Controllers.TracksController`
pub mod tracks {
    use super::*;

    /// The address of `GET /api/tracks/{file}` (open to everyone), a file for the browser to fetch.
    pub fn track_url(file: &str) -> String {
        format!("/api/tracks/{}", encode(file))
    }

    /// `GET /api/tracks/{file}` (open to everyone), the file read as bytes.
    pub async fn track_bytes(file: &str) -> ApiResult<Vec<u8>> {
        client::send_bytes(Method::GET, &format!("/api/tracks/{}", encode(file)), None, Auth::Public).await
    }

    /// `GET /api/tracks/{file}` (open to everyone), the file's body in pieces as they arrive.
    pub async fn track_stream(file: &str) -> ApiResult<client::ByteStream> {
        client::send_stream(Method::GET, &format!("/api/tracks/{}", encode(file)), None, Auth::Public).await
    }

    /// `GET /api/tracks/{file}` (open to everyone), a part of the file, with where it sits and the size of the whole file.
    pub async fn track_range(file: &str, range: client::ByteRange) -> ApiResult<client::FilePart> {
        client::send_range(Method::GET, &format!("/api/tracks/{}", encode(file)), None, Auth::Public, range).await
    }

    /// `GET /api/tracks/{file}` (open to everyone), the file's body in pieces from a byte offset to its end.
    pub async fn track_stream_from(file: &str, offset: u64) -> ApiResult<client::ByteStream> {
        client::send_stream_from(Method::GET, &format!("/api/tracks/{}", encode(file)), None, Auth::Public, offset).await
    }
}
```

> [!IMPORTANT]
> A `CanSeek` action must return a file result whose content can be read from any position: `PhysicalFile`, `File(bytes, ...)`, or `File(stream, ...)` with a seekable stream. A body the action writes to `Response.Body` itself, or an `IResult`, gets no ranges.

### Ranges, entity tags and caching

The core AGENT-README's FILES WHOSE PARTS MAY BE REQUESTED section says exactly what a `CanSeek` action answers. It is ASP.NET Core's own range handling, switched on by the platform:

| Request | Answer |
|---|---|
| No `Range` header | 200 with the whole file; every answer carries `Accept-Ranges: bytes` |
| `bytes=0-99`, `bytes=4000-4999`, `bytes=9000-`, `bytes=-500` | 206 Partial Content with those bytes and `Content-Range: bytes <first>-<last>/<size>` |
| A range that runs past the end | 206, cut at the end |
| A range that starts at or past the end | 416 with `Content-Range: bytes */<size>` and, below `/api`, the standard problem body (`validation_failed`) |
| `If-Range` with the file's ETag | The part while the ETag matches; the whole file (200) when it does not |

An action with `[WireFile]` alone ignores a `Range` header and answers the whole file with 200.

Entity tags do two jobs. They let the browser keep a file and revalidate it: the generated `<name>_bytes` fetches with the cache mode "no-cache", so with an ETag an unchanged file costs a 304 instead of a download. And they let the frontend tell that a file changed between two of its parts - the platform's own client sends no `If-Range`, but hands the frontend each part's ETag. Give the result an ETag whenever the file can change while a frontend reads it in parts.

> [!WARNING]
> `PhysicalFile(path, type)` alone sends `Last-Modified` but no entity tag. Pass an `EntityTagHeaderValue` that changes with the file's content - a version number, or a hash computed once as `SoundFile` does.

The `Cache-Control` header is the action's own choice, and three values cover the cases in this chapter:

| Value | When |
|---|---|
| `public, no-cache` | Public files that may change: the browser keeps them and asks each time whether they changed |
| `private, no-cache` | What the platform's file sources answer for a source that needs sign-in |
| `no-store` | Any answer built from one user's private data: no cache on the way keeps a copy |

A data file the backend converts once is served the same way. In a pattern from [BLUEPRINTS-FilesAndFileSources.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-FilesAndFileSources.md), a checked JSON path file becomes a compact little-endian binary answer with a strong ETag computed once from the bytes:

```csharp
[HttpGet("paths/{name}.bin")]
[WireFile]
public IActionResult Path(string name)
{
    (byte[] bytes, string etag) = library.Paths.GetBytes(name);
    if (bytes == null) return new ApiProblemResult(ApiProblems.NotFound("There is no path named '" + name + "'."));
    Response.Headers.CacheControl = "public, no-cache";
    return File(bytes, "application/octet-stream", null, new EntityTagHeaderValue(etag));
}
```

Handing the file's ETag (and its last-change time, where known) to `File(..)` gives the 304 answers for free.

## File sources

A file source is a named set of files that the backend serves to its frontend without a controller of its own, and that the generated frontend code fetches by file name. A source is any class that implements Core's `IFileSource`; the platform knows that interface and nothing about any particular source, so the class may come from an add-in package or from the backend itself. The GameEngine repository's samples serve their game files this way: BrixInvaders and GameEngineDemo from files on disk, each with its last write time, and GoddessTempleDiscovery from embedded files.

### Declare one with one line

One line on the backend assembly is both the declaration and the registration, and it says who may call the source. From the core AGENT-README's FILE SOURCES section:

```csharp
    // WireDeclarations.cs of the backend (no namespace):
    [assembly: WireFileSource(typeof(CardArtFileSource), FileSourceAccess.AllowAnonymous)]
    [assembly: WireFileSource(typeof(ReportFiles), FileSourceAccess.Authorize,
        Name = "reports", Policy = "staff")]
```

| Part | Rule |
|---|---|
| Access | `FileSourceAccess.AllowAnonymous` (anyone) or `FileSourceAccess.Authorize` (a signed-in user, or one that satisfies the named `Policy`) |
| Name | `Name`, or the type's name made into one: a trailing `FileSource` (else `Source`) dropped, words joined with hyphens, lower case - `CardArtFileSource` is `card-art` |
| Name rules | Lower-case letters, digits and hyphens, a letter first, no hyphen last, at most 40 characters, unique in the backend; a few names that would clash with Rust are reserved |
| Type | May live in any assembly the backend references |
| The same type twice | Allowed under different names; each line makes an instance of its own |

A source that needs sign-in counts for the platform's sign-in rules: the backend then declares its request marker and its `[WireSessionRefresh]` action, and the pipeline runs `UseAuthentication()` and `UseAuthorization()` after `UsePlatformBackend()`.

### Write a source

The type must be a class - not abstract, not generic - that implements `IFileSource` and has a public constructor without parameters. The backend makes one instance at start-up and uses it from several requests at once, so every member must be thread-safe. The AGENT-README's example:

```csharp
    public sealed class CardArtFileSource : IFileSource
    {
        private readonly Dictionary<string, (FileSourceFile File, byte[] Bytes)> _files = new();

        public CardArtFileSource()
        {
            // read the embedded resources once; for each file:
            //     _files[name] = (new FileSourceFile(name, "image/svg+xml", bytes.Length,
            //         FileSourceFile.ETagFromContent(bytes)), bytes);
        }

        public IReadOnlyList<FileSourceFile> ListFiles()
            => _files.Values.Select(f => f.File).ToList();

        public FileSourceFile FindFile(string name)
            => name != null && _files.TryGetValue(name, out var f) ? f.File : null;

        public ValueTask<Stream> OpenReadAsync(string name, CancellationToken cancellationToken)
            => new(name != null && _files.TryGetValue(name, out var f)
                ? new MemoryStream(f.Bytes, writable: false) : null);
    }
```

The contract is strict, because every file of every source answers range requests:

- Each file's name, content type, `Length` and ETag are known before it is opened; `FileSourceFile` checks them when it is made.
- `OpenReadAsync` gives a readable, seekable stream of exactly `Length` bytes, at its start - a `MemoryStream`, a `FileStream` and an embedded resource's stream all are. A stream that cannot seek, or has another length, is answered 500 and logged naming the source and the file.
- Each file has a strong ETag that changes whenever its content does; `FileSourceFile.ETagFromContent(bytes)` makes one from the bytes.
- An optional `lastModified` is answered as `Last-Modified` and in the list as `lastModified`.
- File names are `/`-separated segments, compared exactly (`A.png` and `a.png` are two files).

A source that needs a setting, such as a folder, takes it in a class of its own whose constructor without parameters passes it on: `public sealed class MyArt : FolderArt { public MyArt() : base("art") { } }`.

### What the backend serves

Once a source is declared, the Backend package serves it - on by default - and answers GET and HEAD:

| Address | Answer |
|---|---|
| `/api/file-sources/<name>` | The list of files as JSON: name, content type, length, ETag and, when known, last-modified |
| `/api/file-sources/<name>/<file name>` | The file, with its content type, ETag, `Last-Modified` when known, `Content-Length` and `Accept-Ranges` |

Conditional requests are answered (`If-None-Match` and `If-Modified-Since` with 304, a failing `If-Match` or `If-Unmodified-Since` with 412), and ranges are answered for every file as a `CanSeek` action answers them. Answers carry `Cache-Control: no-cache`, or `private, no-cache` for a source that needs sign-in - not an option; serve a source your own way for anything else. A file the source does not have is 404 `not_found` ("There is no such file."); not signed in is 401 with an empty body; a user the policy refuses is 403 `forbidden`.

### The generated client

The build writes `src/generated/file_sources.rs`, one module per source named after it in snake case, with the functions of a `CanSeek` action, each taking the file's name in the source. From the core AGENT-README:

```rust
    use crate::generated::file_sources::{card_art, FileSourceEntry};
    use codebrix_webplatform::api::client::{ByteRange, ByteStream, FilePart};

    card_art::NAME                              // "card-art"
    card_art::PATH                              // "/api/file-sources/card-art"
    card_art::url(name: &str) -> String         // the address, for an image's
                                                // src or browser::navigate
    card_art::list().await -> ApiResult<Vec<FileSourceEntry>>
    card_art::bytes(name: &str).await -> ApiResult<Vec<u8>>
    card_art::stream(name: &str).await -> ApiResult<ByteStream>
    card_art::range(name: &str, range: ByteRange).await -> ApiResult<FilePart>
    card_art::stream_from(name: &str, offset: u64).await -> ApiResult<ByteStream>
```

They go through the shared client like the `[WireFile]` functions: the session refresh and retry for a source that needs sign-in, and an error answer as an `ApiError` (`err.is_not_found()` for a file the source does not have).

### Restrict a source, serve one your own way, or switch serving off

Three patterns in [BLUEPRINTS-FilesAndFileSources.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-FilesAndFileSources.md) cover the variations; every file source of the applications in the repository is open to everyone.

A source for signed-in users only, one for a policy, and one open to everyone:

```csharp
//The file sources: one line each, which is also the registration. The type's name gives the source's
//name (RateCardsFileSource is rate-cards) unless the line names it.
[assembly: WireFileSource(typeof(WorkSite.Api.FileSources.RateCardsFileSource), FileSourceAccess.Authorize)]
[assembly: WireFileSource(typeof(WorkSite.Api.FileSources.PayrollFileSource), FileSourceAccess.Authorize,
    Name = "payroll", Policy = WorkSite.Api.Auth.WorkSitePolicies.Staff)]
[assembly: WireFileSource(typeof(WorkSite.Api.FileSources.SitePhotosFileSource), FileSourceAccess.AllowAnonymous)]
```

One source served your own way - here with a longer cache lifetime than the platform's `no-cache` - is excluded from the platform's serving and found through the `FileSourceRegistry` service by a `[WireFile]` action of your own:

```csharp
        services.AddPlatformBackend(options =>
        {
            // ...
            //site-photos is served by SitePhotosController, with a longer cache lifetime.
            options.ExcludedFileSources.Add(SitePhotosFileSource.Name);
        });
```

```csharp
    [HttpGet("{name}")]
    [WireFile]
    public async Task<IActionResult> Photo(string name, CancellationToken cancellationToken)
    {
        var file = _photos.FindFile(name);
        var stream = file == null ? null : await _photos.OpenReadAsync(name, cancellationToken);
        if (stream == null)
        {
            return ItemNotFound();
        }

        Response.Headers.CacheControl = "public, max-age=86400";
        return File(stream, file.ContentType, file.LastModified, new EntityTagHeaderValue(file.ETag));
    }
```

The generator cannot see run-time options, so `file_sources.rs` still has a module for the excluded source, and its calls answer 404; call the action's own generated functions instead. An `ExcludedFileSources` entry that names no declared source makes `UsePlatformBackend` throw. To stop serving every source at once - for a test host, say - set `PlatformBackendOptions.ServeFileSources = false`; every source is still made and in the registry.

## Compressing answers

Built frontend files are compressed once, when the frontend is built, and served as compressed copies - on by default. Anything the backend generates may hold a user's data, so compressing it as it is sent is the developer's decision, and off by default. The `CompressResponses` option of `AddPlatformBackend` has three values:

| Value | What is compressed as it is sent |
|---|---|
| `ResponseCompression.None` (the default) | Nothing |
| `ResponseCompression.FileAnswers` | The answers of `[WireFile]` actions whose type is in `CompressedFileTypes` (text, XML and SVG, JSON, `application/octet-stream`, WASM, TTF and OTF fonts, and a few model formats) |
| `ResponseCompression.FileAnswersAndJson` | The above, and the JSON answers of every action |

Never compressed: types not in the set (images, archives, PDF, WOFF and WOFF2, audio, video), every answer of a `CanSeek` action, every hub endpoint, and a file source's range, HEAD and error answers. A compressed whole-file answer of a file source carries a weak ETag, so a later `If-Range` never matches it.

> [!WARNING]
> Read THE RISK in the core AGENT-README's COMPRESSION section before switching compression on. Compressing, over HTTPS, an answer that holds a secret together with text an attacker controls can leak the secret one character at a time. Switch it on only for answers that hold no secret, or no text anyone else can put into them. Do not add `AddResponseCompression` or `UseResponseCompression` of your own as well.

No sample uses `FileAnswersAndJson`. The GameEngine repository's samples switch on `FileAnswers` for their public game files; WorkSite keeps the default.

## Documents built on the backend

Files built per request from one user's data - an export, a printable report, several files in one archive - are `[WireFile]` actions like any other file answer. What makes them their own subject is the libraries that build them, the fonts they are set in, and the headers that keep one user's data private.

### The libraries and the fonts in the backend project

The document libraries are ordinary NuGet references of the API project:

| Library | Package | For |
|---|---|---|
| [CodeBrix.Compression](../libraries/CodeBrix.Compression.md) | `CodeBrix.Compression.MitLicenseForever` | Zip archives |
| [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) | `CodeBrix.PdfDocuments.MitLicenseForever` | PDF drawn at exact coordinates; existing PDFs |
| [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) (document creation) | `CodeBrix.PdfDocCreate.MitLicenseForever` | PDF laid out from a document model |
| [FreePPlus](../libraries/FreePPlus.md) | `FreePPlus.LgplLicenseForever` | Excel workbooks |

The document-creation package renders through CodeBrix.PdfDocuments, which brings CodeBrix.Compression with it; naming all the ones the code uses keeps them visible. The fonts the documents use travel inside the assembly, so a PDF never depends on the fonts the server or its container image has installed. The pattern below, from [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md), embeds the faces under fixed resource names and copies the license file to the output beside the assembly:

```xml
<ItemGroup>
  <!--
    The typeface of the generated documents travels inside the assembly, so a PDF or a
    workbook never depends on what fonts the server (or its container image) has
    installed. The licence file goes with the fonts.
  -->
  <EmbeddedResource Include="Fonts\Roboto-Regular.ttf" LogicalName="WorkSite.Api.Fonts.Roboto-Regular.ttf" />
  <EmbeddedResource Include="Fonts\Roboto-Bold.ttf" LogicalName="WorkSite.Api.Fonts.Roboto-Bold.ttf" />
  <None Include="Fonts\OFL.txt" CopyToOutputDirectory="PreserveNewest" CopyToPublishDirectory="PreserveNewest" />
</ItemGroup>
```

The `LogicalName` fixes the resource name the code asks for; without it the name is built from the root namespace and folder, and changes when the folder is renamed. The typeface is the application's own choice - here the font the frontend sets its text in - and any font whose license lets you ship it works the same way. Record the fonts and the libraries in the application's own notices file.

### Fonts for documents: the application supplies them

A document should look the same on a developer's desktop and in a slim container, and a request for a family the application did not plan for should fail at once, where a test catches it. In this pattern, a static class owns the family name, reads the faces from the embedded resources, and holds one font resolver that knows only that family:

```csharp
public static class ReportFonts
{
    /// <summary>The family name documents ask for.</summary>
    public const string Family = "Roboto";

    private const string RegularFace = "Roboto-Regular";
    private const string BoldFace = "Roboto-Bold";

    private static readonly Lazy<ImagingFonts.FontFamily> MeasuringFamily = new(LoadMeasuringFamily);

    /// <summary>The resolver every PDF of this application uses. Assigned once, by <see cref="Use"/>.</summary>
    public static IFontResolver Resolver { get; } = new EmbeddedOnlyResolver();

    /// <summary>
    /// Makes the embedded family the only one PDF documents can use. Call before the first
    /// document is built; calling again is harmless (the library ignores the same resolver
    /// being set twice).
    /// </summary>
    public static void Use() => GlobalFontSettings.FontResolver = Resolver;
    // ...
    public static byte[] ReadFace(string faceName)
    {
        var name = "WorkSite.Api.Fonts." + faceName + ".ttf";
        using var stream = typeof(ReportFonts).Assembly.GetManifestResourceStream(name)
            ?? throw new InvalidOperationException($"The font resource '{name}' is not embedded in the assembly.");
        using var copy = new MemoryStream();
        stream.CopyTo(copy);
        return copy.ToArray();
    }
    // ...
    private sealed class EmbeddedOnlyResolver : IFontResolver
    {
        private readonly Dictionary<string, byte[]> _faces = new(StringComparer.Ordinal);

        public string DefaultFontName => Family;

        public FontResolverInfo ResolveTypeface(string familyName, bool isBold, bool isItalic)
        {
            if (!string.Equals(familyName, Family, StringComparison.OrdinalIgnoreCase))
            {
                throw new InvalidOperationException(
                    $"A document asked for the font family '{familyName}'. Generated documents use only '{Family}', which the application embeds.");
            }

            // There is no italic face: the library slants the upright one.
            return new FontResolverInfo(isBold ? BoldFace : RegularFace, mustSimulateBold: false, mustSimulateItalic: isItalic);
        }

        public byte[] GetFont(string faceName)
        {
            lock (_faces)
            {
                if (!_faces.TryGetValue(faceName, out var bytes))
                {
                    bytes = ReadFace(faceName);
                    _faces[faceName] = bytes;
                }

                return bytes;
            }
        }
    }
}
```

`Use()` is called at start-up, before anything can create a PDF font, and again at the top of each builder, so a builder used outside the host - a unit test - has it too. Assigning the same instance again is ignored by the library; assigning a different resolver after a font has been used throws. The setting is process-wide: one resolver serves every PDF of the process, and the document-creation package resolves its fonts through the same setting.

```csharp
public static IServiceCollection AddWorkSite(this IServiceCollection services)
{
    //Generated PDFs use only the embedded fonts; set before anything can create a PDF font.
    ReportFonts.Use();
    // ...
}
```

Every font used is embedded in the PDF as a subset of the glyphs used. With no italic face, `mustSimulateItalic` asks the library to slant the upright one; embed an italic face when the designed one matters.

### A CSV export, end to end

A CSV is the simplest document a backend can generate, and WorkSite's export shows the whole path every other document follows: a writer, a `[WireFile]` action, the generated address, and a button.

**The writer.** A static class owns the column list, the download's file name and the writer. Text a spreadsheet would run as a formula gets an apostrophe in front; a field holding a comma, quote or line break is quoted with its quotes doubled; numbers and dates use the invariant culture; lines end with CRLF. From [`CsvExport.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Infrastructure/CsvExport.cs):

```csharp
/// <summary>
/// Writes the time export as RFC 4180 CSV: a header row, CRLF line ends, fields quoted when they
/// hold a comma, quote or line break. Text that a spreadsheet would run as a formula (starting
/// with = + - @ or a tab) is prefixed with an apostrophe.
/// </summary>
public static class CsvExport
{
    /// <summary>The header row's columns.</summary>
    public static readonly string[] Columns = ["Date", "Client", "Project", "Hours", "Billable", "Rate", "Amount", "Description"];

    /// <summary>The download's file name.</summary>
    /// <param name="from">The first date of the export.</param>
    /// <param name="to">The last date of the export.</param>
    /// <returns>The file name.</returns>
    public static string FileName(DateOnly from, DateOnly to)
        => $"worksite-time-{from:yyyy-MM-dd}-to-{to:yyyy-MM-dd}.csv";

    /// <summary>Builds the CSV text.</summary>
    /// <param name="rows">The rows, in output order.</param>
    /// <returns>The CSV.</returns>
    public static string Build(IReadOnlyList<ExportRow> rows)
    {
        var builder = new StringBuilder();
        builder.Append(string.Join(",", Columns)).Append("\r\n");
        foreach (var row in rows)
        {
            builder.Append(row.WorkDate.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture)).Append(',')
                .Append(Text(row.ClientName)).Append(',')
                .Append(Text(row.ProjectName)).Append(',')
                .Append(Number(row.Hours)).Append(',')
                .Append(row.IsBillable ? "Yes" : "No").Append(',')
                .Append(row.HourlyRate.HasValue ? Number(row.HourlyRate.Value) : string.Empty).Append(',')
                .Append(row.Amount.HasValue ? Number(row.Amount.Value) : string.Empty).Append(',')
                .Append(Text(row.Description)).Append("\r\n");
        }

        return builder.ToString();
    }

    /// <summary>A text field, made safe for spreadsheets and quoted when needed.</summary>
    /// <param name="value">The text.</param>
    /// <returns>The field.</returns>
    internal static string Text(string value)
    {
        var text = value ?? string.Empty;
        if (text.Length > 0 && (text[0] is '=' or '+' or '-' or '@' or '\t' or '\r'))
        {
            text = "'" + text;
        }

        return text.IndexOfAny([',', '"', '\r', '\n']) >= 0
            ? "\"" + text.Replace("\"", "\"\"", StringComparison.Ordinal) + "\""
            : text;
    }

    private static string Number(decimal value) => value.ToString("0.00", CultureInfo.InvariantCulture);
}
```

**The action.** A `[WireFile]` GET under `[Authorize]`, with its filters as query values. It validates them like any action (a 400 is still the standard error body), loads the signed-in user's rows, sets `Content-Disposition: attachment` with the file name and `Cache-Control: no-store`, and returns the text with its content type. From [`ReportsController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ReportsController.cs):

```csharp
    /// <summary>Every entry in a date range as a CSV download.</summary>
    /// <param name="from">The first work date, inclusive; the first of the current month when absent.</param>
    /// <param name="to">The last work date, inclusive; the end of the current month when absent.</param>
    /// <param name="clientId">Only this client's entries.</param>
    /// <param name="projectId">Only this project's entries.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>
    /// 200 <c>text/csv</c> as an attachment, with <c>Cache-Control: no-store</c> (one user's records are never kept in
    /// a cache); 400 for invalid parameters.
    /// </returns>
    [HttpGet("export.csv")]
    [WireFile]
    public async Task<IActionResult> Export([FromQuery] DateOnly? from, [FromQuery] DateOnly? to,
        [FromQuery] Guid? clientId, [FromQuery] Guid? projectId, CancellationToken cancellationToken)
    {
        var errors = new ValidationErrors();
        var (start, end) = Range(errors, from, to);
        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        var rows = await _reports.GetExportRowsAsync(CurrentUserId, start, end, clientId, projectId, cancellationToken);
        Response.Headers.ContentDisposition = $"attachment; filename=\"{CsvExport.FileName(start, end)}\"";
        Response.Headers.CacheControl = "no-store";
        return Content(CsvExport.Build(rows), "text/csv; charset=utf-8");
    }
```

With plain `[WireFile]` the answer may be any result, here `Content(...)`.

**The generated address.** More than two query values become one generated query struct (adapted from WorkSite's generated `api.rs`, as shown in [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md)):

```rust
    /// The query-string values of [`export`].
    #[derive(Clone, Debug, Default, PartialEq)]
    pub struct ExportQuery {
        pub from: Option<Date>,
        pub to: Option<Date>,
        pub client_id: Option<String>,
        pub project_id: Option<String>,
    }
    // ...
    /// The address of `GET /api/reports/export.csv` (needs sign-in), a file for the browser to fetch.
    pub fn export_url(query: &ExportQuery) -> String {
        let query_string = QueryString::new().push_opt("from", query.from).push_opt("to", query.to).push_opt("clientId", query.client_id.as_ref()).push_opt("projectId", query.project_id.as_ref()).build();
        format!("/api/reports/export.csv{}", query_string)
    }
```

The page builds the address from its filter. From [`ext.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/api/ext.rs):

```rust
    /// The same-origin link the browser follows to download the CSV (cookies go with it).
    pub fn export_href(&self) -> String {
        reports::export_url(&ExportQuery {
            from: Some(self.from),
            to: Some(self.to),
            client_id: self.client_id.clone(),
            project_id: self.project_id.clone(),
        })
    }
```

**The button.** The browser downloads the file itself - a navigation, carrying the session cookie. But a plain link cannot renew an expired session the way the REST client does, so the button first makes one cheap generated call that can, then hands the address to the browser. From [`reports.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/reports.rs):

```rust
                        onclick: move |_| {
                            if downloading() {
                                return;
                            }
                            let href = href.clone();
                            downloading.set(true);
                            // A plain link cannot renew an expired session, so make sure the session is
                            // fresh first (the client refreshes on 401), then let the browser fetch the file.
                            spawn(async move {
                                let fresh = api::auth::me().await;
                                downloading.set(false);
                                match fresh {
                                    Ok(_) => browser::navigate(&href),
                                    Err(ApiError::Unauthorized) => {}
                                    Err(err) => toast::error(err.message()),
                                }
                            });
                        },
```

`browser::navigate(path)` is the shared crate's helper for handing a `[WireFile]` address to the browser. Because the answer is an attachment, the browser saves the file and the page stays where it is. `ApiError::Unauthorized` means the session has ended and the session hook has already shown its notice, so nothing more is shown; any other error becomes a toast. When the filter is invalid, the sample replaces the button with a disabled-looking `span` carrying `aria-disabled`.

### The response headers for one user's private data

Every download made of one user's data answers `Cache-Control: no-store`, set before the body starts, so no cache on the way keeps a copy; the Backend package sets no global `no-store` on `/api` answers, so the action does it. The platform's security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options`, `Referrer-Policy`, the Content-Security-Policy) are added to every answer by the Backend package. With several downloads, a small helper keeps the rule in one place; this pattern is from [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md):

```csharp
/// <summary>
/// The headers of a download that holds one user's own data: never stored by the browser or any
/// cache on the way (<c>Cache-Control: no-store</c>), and saved as a file under the given name.
/// </summary>
public static class PrivateDownload
{
    /// <summary>The Cache-Control value of every private download.</summary>
    public const string CacheControl = "no-store";

    /// <summary>Marks the response as not to be stored anywhere.</summary>
    /// <param name="response">The response, before its body starts.</param>
    public static void NoStore(HttpResponse response) => response.Headers.CacheControl = CacheControl;

    /// <summary>
    /// Sets the headers of a download whose body the action writes itself: the media type,
    /// <c>Content-Disposition: attachment</c> with the file name (plain and UTF-8 forms, as
    /// <c>File(bytes, type, name)</c> sends it) and <c>Cache-Control: no-store</c>.
    /// </summary>
    /// <param name="response">The response, before its body starts.</param>
    /// <param name="contentType">The media type.</param>
    /// <param name="fileName">The name the browser saves the file under.</param>
    public static void Attachment(HttpResponse response, string contentType, string fileName)
    {
        var disposition = new ContentDispositionHeaderValue("attachment");
        disposition.SetHttpFileName(fileName);
        response.ContentType = contentType;
        response.Headers.ContentDisposition = disposition.ToString();
        NoStore(response);
    }
}
```

| Header | Value | Set by |
|---|---|---|
| `Content-Type` | The document's media type | The `File(...)` or `Content(...)` result, or `Attachment` |
| `Content-Disposition` | `attachment` with the file name | `File(bytes, type, fileName)`, or `Attachment` for a body the action writes |
| `Cache-Control` | `no-store` | The action, before the body starts |

| Document | Media type |
|---|---|
| CSV | `text/csv; charset=utf-8` |
| Zip | `application/zip` |
| PDF | `application/pdf` |
| Workbook | `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` |

### Zip archives with CodeBrix.Compression

**In memory, with a known length.** When the archive is small enough to hold in memory, build it into a `MemoryStream`; the answer then carries a `Content-Length` and the action returns an ordinary `File(...)` result. This pattern puts the CSV export and a plain-text summary into one archive:

```csharp
/// <summary>Builds the whole archive in memory.</summary>
/// <param name="summary">The report's totals.</param>
/// <param name="rows">The time entries.</param>
/// <param name="createdAt">The time stamp the entries carry.</param>
/// <returns>The archive's bytes.</returns>
public static byte[] Build(ReportSummary summary, IReadOnlyList<ExportRow> rows, DateTime createdAt)
{
    using var buffer = new MemoryStream();
    using (var zip = new ZipOutputStream(buffer))
    {
        zip.IsStreamOwner = false;
        zip.SetLevel(6);
        var names = EntryNames(summary.From, summary.To);
        Add(zip, names[0], CsvExport.Build(rows), createdAt);
        Add(zip, names[1], SummaryText(summary), createdAt);
        zip.Finish();
    }

    return buffer.ToArray();
}
```

```csharp
private static void Add(ZipOutputStream zip, string name, string text, DateTime createdAt)
{
    zip.PutNextEntry(new ZipEntry(name) { DateTime = createdAt });
    var bytes = Encoding.UTF8.GetBytes(text);
    zip.Write(bytes, 0, bytes.Length);
    zip.CloseEntry();
}
```

```csharp
var (summary, rows) = await LoadAsync(start, end, clientId, projectId, cancellationToken);
var bytes = ReportArchive.Build(summary, rows, DateTime.UtcNow);
PrivateDownload.NoStore(Response);
return File(bytes, ReportArchive.ContentType, ReportArchive.FileName(start, end));
```

`IsStreamOwner = false` keeps the memory stream open when the zip stream is disposed, so its bytes can be read afterwards. Call `CloseEntry()` after every entry and `Finish()` before the bytes are read, so the central directory is written. `SetLevel` takes 0 (store) to 9; the library's own advice is 5 or 6 for a balance, and 0 for content that is compressed already, such as a PDF or an .xlsx put into an archive.

**Entry names.** Names are relative, `/`-separated paths; a name ending in a folder path puts the entry in that folder with no separate folder entry. A new `ZipEntry` is marked as having a UTF-8 name, so names outside ASCII survive. Setting every entry's `DateTime` from one value makes them all carry the same time:

```csharp
/// <summary>The names of the entries, in archive order.</summary>
/// <param name="from">The first date of the report.</param>
/// <param name="to">The last date of the report.</param>
/// <returns>The entry names, "/"-separated and relative.</returns>
public static string[] EntryNames(DateOnly from, DateOnly to)
{
    var folder = $"worksite-report-{from:yyyy-MM-dd}-to-{to:yyyy-MM-dd}/";
    return [folder + CsvExport.FileName(from, to), folder + "summary.txt"];
}
```

> [!WARNING]
> The zip stream's default name transform turns `\` into `/`, drops a path root and leading or trailing slashes, and joins doubled slashes - but it does not remove `..`. Build entry names from your own values, never from user input taken as a path.

**Streamed into the response.** When the archive can be large, write it into the response body entry by entry, and the browser starts receiving it at once. ASP.NET Core refuses synchronous writes to a response body, so use the library's asynchronous calls only - `PutNextEntryAsync`, `WriteAsync`, `CloseEntryAsync`, `FinishAsync` - and an `await using`:

```csharp
public static async Task WriteAsync(Stream output, ReportSummary summary, IReadOnlyList<ExportRow> rows,
    DateTime createdAt, CancellationToken cancellationToken)
{
    await using var zip = new ZipOutputStream(output);
    zip.IsStreamOwner = false;
    zip.SetLevel(6);
    var names = EntryNames(summary.From, summary.To);
    await AddAsync(zip, names[0], CsvExport.Build(rows), createdAt, cancellationToken);
    await AddAsync(zip, names[1], SummaryText(summary), createdAt, cancellationToken);
    await zip.FinishAsync(cancellationToken);
}
```

```csharp
private static async Task AddAsync(ZipOutputStream zip, string name, string text, DateTime createdAt,
    CancellationToken cancellationToken)
{
    await zip.PutNextEntryAsync(new ZipEntry(name) { DateTime = createdAt }, cancellationToken);
    var bytes = Encoding.UTF8.GetBytes(text);
    await zip.WriteAsync(bytes, cancellationToken);
    await zip.CloseEntryAsync(cancellationToken);
}
```

```csharp
[HttpGet("export-streamed.zip")]
[WireFile]
public async Task<IActionResult> StreamedZip([FromQuery] DateOnly? from, [FromQuery] DateOnly? to,
    [FromQuery] Guid? clientId, [FromQuery] Guid? projectId, CancellationToken cancellationToken)
{
    var errors = new ValidationErrors();
    var (start, end) = Range(errors, from, to);
    if (errors.HasErrors)
    {
        return Invalid(errors);
    }

    // Everything that can fail with an error answer happens before the first byte is sent.
    var (summary, rows) = await LoadAsync(start, end, clientId, projectId, cancellationToken);
    PrivateDownload.Attachment(Response, ReportArchive.ContentType, ReportArchive.FileName(start, end));
    await ReportArchive.WriteAsync(Response.Body, summary, rows, DateTime.UtcNow, cancellationToken);
    return new EmptyResult();
}
```

The action returns `EmptyResult` because the body is already written. Three things follow from streaming:

- `IsStreamOwner = false` matters even more here: without it, disposing the zip stream disposes the response body.
- The answer has no `Content-Length`, so the browser shows no total for the download.
- Once the first byte is sent, a failure cannot become a problem body. Load first, then set the headers, then write.

On a stream that cannot seek, the library cannot go back and patch each entry's header, so it writes the sizes after the data; the archive reads the same. A body the action writes itself gets no ranges, so a streamed archive is `[WireFile]` alone, never `CanSeek`.

### PDFs: choose between the two libraries

The [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) repository offers two layers, and the choice is about who decides where things go.

| | CodeBrix.PdfDocuments | Its document-creation companion |
|---|---|---|
| Package | `CodeBrix.PdfDocuments.MitLicenseForever` | `CodeBrix.PdfDocCreate.MitLicenseForever` |
| Model | A `PdfDocument`, an `XGraphics` per page | A `Document` of sections, paragraphs, styles, tables, headers and footers |
| Layout | You place every string and line at exact coordinates; no automatic pagination or text flow | Laid out and paginated for you; page-number fields; bookmarks from headings |
| Pick it for | A fixed layout (forms, labels, a timesheet of same-height rows), bar codes, work on existing PDFs (open, merge, encrypt, stamp, fill form fields) | A document whose length is not known in advance (reports, invoices, letters) |
| Does not | Break lines or pages for you | Draw bar codes or anything at exact coordinates |

They combine: after `RenderDocument()`, `renderer.PdfDocument` is the CodeBrix.PdfDocuments object, for security, extra annotations or merging. Both use the same font resolution, so the one embedded-only resolver above serves both. The two builders' last steps side by side, as patterns:

```csharp
using var output = new MemoryStream();
document.Save(output);
return output.ToArray();
```

```csharp
var renderer = new PdfDocumentRenderer(unicode: true) { Document = Compose(summary, rows, owner) };
renderer.RenderDocument();
using var output = new MemoryStream();
renderer.Save(output, closeStream: false);
return output.ToArray();
```

### Exact drawing with CodeBrix.PdfDocuments

A timesheet whose rows all have the same height can compute where its pages break. In this pattern the column table is data, the heads are drawn on a shaded band at the top of every page, and each row is drawn into rectangles with an `XStringFormat` that aligns it:

```csharp
/// <summary>Entry rows that fit on one page below the column heads.</summary>
public const int RowsPerPage = 32;

private const double Margin = 40;
private const double RowHeight = 18;
private const double TableTop = 110;

// Left edge and width of each column; the last two are right-aligned.
private static readonly (string Head, double X, double Width)[] Columns =
[
    ("Date", Margin, 70),
    ("Client", Margin + 70, 105),
    ("Project", Margin + 175, 105),
    ("Description", Margin + 280, 135),
    ("Hours", Margin + 415, 50),
    ("Amount", Margin + 465, 50),
];

/// <summary>The number of pages a timesheet of this many rows takes (at least one).</summary>
/// <param name="rowCount">The number of entries.</param>
/// <returns>The page count.</returns>
public static int PageCount(int rowCount) => Math.Max(1, (rowCount + RowsPerPage - 1) / RowsPerPage);
```

```csharp
    public static byte[] Build(IReadOnlyList<ExportRow> rows, DateOnly from, DateOnly to, string owner)
    {
        ReportFonts.Use();
        var title = new XFont(ReportFonts.Family, 16, XFontStyle.Bold);
        var head = new XFont(ReportFonts.Family, 9, XFontStyle.Bold);
        var body = new XFont(ReportFonts.Family, 9);
        var right = new XStringFormat { Alignment = XStringAlignment.Far, LineAlignment = XLineAlignment.Center };
        var left = new XStringFormat { Alignment = XStringAlignment.Near, LineAlignment = XLineAlignment.Center };

        using var document = new PdfDocument();
        document.Info.Title = $"Timesheet {from:yyyy-MM-dd} to {to:yyyy-MM-dd}";
        document.Info.Author = owner;
        document.Info.Creator = "WorkSite";

        var pageCount = PageCount(rows.Count);
        var totalHours = 0m;
        var totalAmount = 0m;
        for (var pageIndex = 0; pageIndex < pageCount; pageIndex++)
        {
            var page = document.AddPage();
            page.Size = PageSize.A4;
            using var gfx = XGraphics.FromPdfPage(page);

            gfx.DrawString("Timesheet", title, XBrushes.Black, new XPoint(Margin, 60));
            gfx.DrawString($"{owner} · {from:yyyy-MM-dd} to {to:yyyy-MM-dd}", body, XBrushes.DimGray, new XPoint(Margin, 80));

            // The column heads, on a shaded band, on every page.
            var y = TableTop;
            gfx.DrawRectangle(XBrushes.Gainsboro, new XRect(Margin, y, page.Width - 2 * Margin, RowHeight));
            foreach (var (text, x, width) in Columns)
            {
                var format = text is "Hours" or "Amount" ? right : left;
                gfx.DrawString(text, head, XBrushes.Black, new XRect(x + 3, y, width - 6, RowHeight), format);
            }

            y += RowHeight;
            // ... the rows of this page and, on the last page, the totals line
        }
        // ... the footers (next recipe)

        using var output = new MemoryStream();
        document.Save(output);
        return output.ToArray();
    }
```

Coordinates are points (72 per inch) from the top left; A4 is 595 points wide, so the column widths add up to the width inside 40-point margins. `DrawString` with a point places the baseline there; with a rectangle and an `XStringFormat`, the text is aligned inside the rectangle.

A footer that names the total page count is drawn after the drawing loop, by opening each page again with `XGraphicsPdfPageOptions.Append`, which draws over what is already there:

```csharp
// The page count is known only now: go back over the pages and add the footers.
for (var pageIndex = 0; pageIndex < document.PageCount; pageIndex++)
{
    var page = document.Pages[pageIndex];
    using var gfx = XGraphics.FromPdfPage(page, XGraphicsPdfPageOptions.Append);
    gfx.DrawString($"Page {pageIndex + 1} of {document.PageCount}", body, XBrushes.DimGray,
        new XRect(Margin, page.Height - 40, page.Width - 2 * Margin, 14), XStringFormats.Center);
}
```

`Prepend` would draw under the content and `Replace` would discard it. Text that must stay on one line in a fixed-width column is shortened with an ellipsis, measured in the font it is drawn in:

```csharp
internal static string Fit(XGraphics gfx, string text, XFont font, double width)
{
    if (string.IsNullOrEmpty(text) || gfx.MeasureString(text, font).Width <= width)
    {
        return text ?? string.Empty;
    }

    var length = text.Length;
    while (length > 0 && gfx.MeasureString(text[..length] + "…", font).Width > width)
    {
        length--;
    }

    return text[..length] + "…";
}
```

The ellipsis must be a glyph of the embedded font. When rows can differ in height, measure each one and break the page yourself - or use the document-creation package, which does it for you.

### Flowed layout with the document-creation package

A report whose length is not known in advance - paragraphs, headings, tables that run over several pages - is built as a `Document` model and laid out once by a `PdfDocumentRenderer`. Styles come first: the built-in `Normal` style names the family once and every other style derives from it. A `Section` carries the page setup and the primary header and footer; the footer uses page and page-count fields. This is a pattern from [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md):

```csharp
public static Document Compose(ReportSummary summary, IReadOnlyList<ExportRow> rows, string owner)
{
    var document = new Document();
    document.Info.Title = $"Time report {summary.From:yyyy-MM-dd} to {summary.To:yyyy-MM-dd}";
    document.Info.Author = owner;
    DefineStyles(document);

    var section = document.AddSection();
    section.PageSetup.PageFormat = PageFormat.A4;
    section.PageSetup.TopMargin = Unit.FromCentimeter(2.5);
    section.PageSetup.BottomMargin = Unit.FromCentimeter(2.5);
    section.PageSetup.LeftMargin = Unit.FromCentimeter(2);
    section.PageSetup.RightMargin = Unit.FromCentimeter(2);

    var header = section.Headers.Primary.AddParagraph();
    header.AddText($"WorkSite · {owner}");
    header.Format.Alignment = ParagraphAlignment.Right;

    var footer = section.Footers.Primary.AddParagraph();
    footer.AddText("Page ");
    footer.AddPageField();
    footer.AddText(" of ");
    footer.AddNumPagesField();
    footer.Format.Alignment = ParagraphAlignment.Center;

    section.AddParagraph("Time report", StyleNames.Heading1);
    section.AddParagraph($"{summary.From:yyyy-MM-dd} to {summary.To:yyyy-MM-dd} · {summary.EntryCount} entries");

    section.AddParagraph("Totals by client", StyleNames.Heading2);
    AddTotals(section, summary);

    section.AddParagraph("Entries", StyleNames.Heading2);
    AddEntries(section, rows);
    return document;
}
```

```csharp
private static void DefineStyles(Document document)
{
    // Every style derives from Normal, so the family is named once.
    var normal = document.Styles[StyleNames.Normal];
    normal.Font.Name = ReportFonts.Family;
    normal.Font.Size = 10;

    var heading1 = document.Styles[StyleNames.Heading1];
    heading1.Font.Size = 18;
    heading1.Font.Bold = true;
    heading1.ParagraphFormat.SpaceAfter = Unit.FromPoint(4);

    var heading2 = document.Styles[StyleNames.Heading2];
    heading2.Font.Size = 13;
    heading2.Font.Bold = true;
    heading2.ParagraphFormat.SpaceBefore = Unit.FromPoint(14);
    heading2.ParagraphFormat.SpaceAfter = Unit.FromPoint(6);
    heading2.ParagraphFormat.KeepWithNext = true;

    document.Styles[StyleNames.Header].Font.Size = 8;
    document.Styles[StyleNames.Header].Font.Color = Colors.DimGray;
    document.Styles[StyleNames.Footer].Font.Size = 8;
    document.Styles[StyleNames.Footer].Font.Color = Colors.DimGray;

    var tableText = document.AddStyle(TableText, StyleNames.Normal);
    tableText.Font.Size = 9;

    var figure = document.AddStyle(Figure, TableText);
    figure.ParagraphFormat.Alignment = ParagraphAlignment.Right;
}
```

```csharp
public static byte[] Build(ReportSummary summary, IReadOnlyList<ExportRow> rows, string owner)
{
    ReportFonts.Use();
    var renderer = new PdfDocumentRenderer(unicode: true) { Document = Compose(summary, rows, owner) };
    renderer.RenderDocument();
    using var output = new MemoryStream();
    renderer.Save(output, closeStream: false);
    return output.ToArray();
}
```

Headings in `Heading1` and `Heading2` become PDF bookmarks by themselves, through their outline levels: read back, this PDF's outline is "Time report" with "Totals by client" and "Entries" under it. `new PdfDocumentRenderer(unicode: true)` is needed for text outside Windows-1252.

Tables continue across pages, repeating their head row. Each column has a width and a style of its own; the head row is marked `HeadingFormat = true`, so it repeats at the top of every page the table continues onto:

```csharp
    private static Table NewTable(Section section, params (double WidthCm, string Style)[] columns)
    {
        var table = section.AddTable();
        table.Borders.Bottom.Width = Unit.FromPoint(0.5);
        table.Borders.Bottom.Color = Colors.LightGray;
        table.TopPadding = Unit.FromPoint(2);
        table.BottomPadding = Unit.FromPoint(2);
        foreach (var (width, style) in columns)
        {
            var column = table.AddColumn(Unit.FromCentimeter(width));
            column.Style = style;
        }

        return table;
    }

    private static void HeadRow(Table table, params string[] cells)
    {
        var row = Row(table, cells);
        row.HeadingFormat = true;
        row.Format.Font.Bold = true;
        row.Shading.Color = Colors.Gainsboro;
    }

    private static Row Row(Table table, params string[] cells)
    {
        var row = table.AddRow();
        for (var i = 0; i < cells.Length; i++)
        {
            row.Cells[i].AddParagraph(cells[i] ?? string.Empty);
        }

        return row;
    }
```

The pitfalls the library's own documentation records:

- Never `AddStyle` a built-in name: it replaces the style with an orphan and loses the heading's outline level. Fetch built-in styles and change them.
- The default page is A4 with 2.5 cm margins, not US Letter; say what you want.
- A bare number in a `Unit` property is points; use `Unit.FromCentimeter` and its siblings.
- Render a `Document` once; build a new one per request.
- Column widths add up to the width inside the margins (17 cm on A4 with 2 cm side margins); a column with no width is 2.5 cm. Every cell is a document object, so a very wide table is costly.

### Excel workbooks with FreePPlus

A workbook is what to give a user who will work on the data: real dates, numbers and true/false values instead of text, several sheets, and totals that recalculate. With [FreePPlus](../libraries/FreePPlus.md) (namespace `OfficeOpenXml`), an `ExcelPackage` holds the workbook; each sheet is `Worksheets.Add(name)`, and values are assigned cell by cell, 1-based. These are patterns from [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md).

```csharp
/// <summary>The media type of an .xlsx file.</summary>
public const string ContentType = "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet";

/// <summary>The Entries sheet's columns.</summary>
public static readonly string[] EntryColumns = ["Date", "Client", "Project", "Hours", "Billable", "Rate", "Amount", "Description"];

private const string Money = "#,##0.00";
private const string Hours = "0.00";
private const string Date = "yyyy-mm-dd";
```

```csharp
public static async Task<byte[]> BuildAsync(ReportSummary summary, IReadOnlyList<ExportRow> rows, string owner,
    CancellationToken cancellationToken)
{
    using var package = new ExcelPackage();
    package.Workbook.Properties.Title = $"Time report {summary.From:yyyy-MM-dd} to {summary.To:yyyy-MM-dd}";
    package.Workbook.Properties.Author = owner;

    // Column auto-fit measures text with the application's own embedded font.
    package.AutoFitFontResolver = ReportFonts.MeasuringFont;

    AddSummary(package.Workbook.Worksheets.Add("Summary"), summary);
    AddEntries(package.Workbook.Worksheets.Add("Entries"), rows);

    using var output = new MemoryStream();
    cancellationToken.ThrowIfCancellationRequested();
    await package.SaveAsAsync(output);
    return output.ToArray();
}
```

**Typed cells.** A `DateTime` with a date number format is a date in Excel; `decimal` and `bool` values become numbers and booleans; a null leaves the cell empty. Number formats are set per range, never cell by cell:

```csharp
Head(sheet, 1, EntryColumns);
var r = 2;
foreach (var row in rows)
{
    sheet.Cells[r, 1].Value = ToDate(row.WorkDate);
    sheet.Cells[r, 2].Value = row.ClientName;
    sheet.Cells[r, 3].Value = row.ProjectName;
    sheet.Cells[r, 4].Value = row.Hours;
    sheet.Cells[r, 5].Value = row.IsBillable;
    sheet.Cells[r, 6].Value = row.HourlyRate;
    sheet.Cells[r, 7].Value = row.Amount;
    sheet.Cells[r, 8].Value = row.Description;
    r++;
}

var last = Math.Max(2, r - 1);
sheet.Cells[2, 1, last, 1].Style.Numberformat.Format = Date;
sheet.Cells[2, 4, last, 4].Style.Numberformat.Format = Hours;
sheet.Cells[2, 6, last, 7].Style.Numberformat.Format = Money;
```

```csharp
// Excel has no date-only type: a date is a DateTime at midnight with a date number format.
private static DateTime ToDate(DateOnly date) => date.ToDateTime(TimeOnly.MinValue);
```

Number format codes are Excel's own, with lower-case `mm` for months in a date.

**Styles, a frozen head row and filter buttons.** Write the titles, then style the head range once; `View.FreezePanes(2, 1)` freezes row 1, and `AutoFilter = true` on the head-plus-data range adds Excel's filter buttons:

```csharp
private static void Head(ExcelWorksheet sheet, int row, params string[] titles)
{
    for (var c = 0; c < titles.Length; c++)
    {
        sheet.Cells[row, c + 1].Value = titles[c];
    }

    var range = sheet.Cells[row, 1, row, titles.Length];
    range.Style.Font.Bold = true;
    range.Style.Font.Color.SetColor(255, 255, 255, 255);
    range.Style.Fill.PatternType = ExcelFillStyle.Solid;
    range.Style.Fill.BackgroundColor.SetColor(255, 67, 56, 202);
    range.Style.Border.Bottom.Style = ExcelBorderStyle.Thin;
}
```

```csharp
sheet.View.FreezePanes(2, 1);
sheet.Cells[1, 1, last, EntryColumns.Length].AutoFilter = true;
```

Colors are set with `SetColor(alpha, red, green, blue)`.

**Column widths.** Fixed columns take `sheet.Column(n).Width` in Excel's character units; measured columns take `AutoFit(min, max)` after the data is in. FreePPlus measures text with real font metrics, and the package's `AutoFitFontResolver` hands it the application's embedded font, so widths are measured in the face the application chose, on every server:

```csharp
sheet.Column(1).Width = 12;
sheet.Column(4).Width = 9;
sheet.Column(5).Width = 10;
sheet.Column(6).Width = 10;
sheet.Column(7).Width = 12;

// Text columns fit their content, within limits, measured with the embedded font.
sheet.Column(2).AutoFit(12, 40);
sheet.Column(3).AutoFit(12, 40);
sheet.Column(8).AutoFit(20, 60);
```

Auto-fit only the columns that need it: it is the most expensive routine in a typical report. The resolver is per package, is not saved into the workbook, and changes only measuring.

**Formulas.** Totals the user can trust after editing a row are formulas, not numbers computed on the server. Assign `Formula` without a leading `=`; Excel calculates when it opens the file:

```csharp
// The totals are formulas, so they stay right when someone edits a row in Excel.
var first = head + 1;
var last = Math.Max(first, r - 1);
sheet.Cells[r, 1].Value = "Total";
sheet.Cells[r, 2].Formula = $"SUM(B{first}:B{last})";
sheet.Cells[r, 3].Formula = $"SUM(C{first}:C{last})";
sheet.Cells[r, 4].Formula = $"SUM(D{first}:D{last})";
sheet.Cells[r, 5].Formula = $"SUM(E{first}:E{last})";
sheet.Cells[r, 1, r, 5].Style.Font.Bold = true;
sheet.Cells[r, 1, r, 5].Style.Border.Top.Style = ExcelBorderStyle.Thin;

sheet.Cells[first, 2, r, 3].Style.Numberformat.Format = Hours;
sheet.Cells[first, 4, r, 4].Style.Numberformat.Format = Money;
```

Code that needs a formula's value - a test - calls `Calculate()` on the sheet; only the built-in functions FreePPlus lists are computable that way, and any other function is still written to the file for Excel to calculate.

> [!TIP]
> Text users typed is safe in a workbook as it is. A string assigned to `Value` is stored as text and never evaluated; only the `Formula` property makes a formula. So `=SUM(A1)` typed as a description reads back as that text - no apostrophe prefix needed, unlike the CSV. Never build a `Formula` string from user text.

The workbook action ends like every other document:

```csharp
var bytes = await ReportWorkbook.BuildAsync(summary, rows, await OwnerAsync(cancellationToken), cancellationToken);
PrivateDownload.NoStore(Response);
return File(bytes, ReportWorkbook.ContentType, ReportWorkbook.FileName(start, end));
```

## The Field Journal: a PDF from a record the page sends

WorkSite's documents are built from data the backend already has. The Field Journal of the Goddess Temple Discovery game is the other case: the data lives only in the browser - a finished game - and the user wants a document of it, built on the server where the fonts and the libraries are. It is a designed, newspaper-like PDF drawn by hand with CodeBrix.PdfDocuments, and the [GoddessTempleDiscovery](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GoddessTempleDiscovery) sample of the CodeBrix.WebPlatform.GameEngine repository carries all of it. Every step is in depth in that repository's [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md).

```mermaid
flowchart LR
  G[The game in the browser] --> R[journal_record: a self-sufficient record]
  R --> W[to_wire: the generated contract types]
  W -->|POST /api/journal| V[Validate against limits]
  V --> B[JournalPdfBuilder]
  B --> S[JournalShelf: kept for a while]
  S -->|ticket| T[The page]
  T -->|browser::navigate to download_url| D["GET /api/journal/{id}/pdf"]
```

### Two requests, because a file action reads no body

A `[WireFile]` action answers GET and reads no body, so the path takes two requests. The page posts the record to an ordinary action, which checks it, builds the PDF, keeps it, and answers a ticket; the page then hands the browser the download address of a `[WireFile]` action. The controller, whole, from [`JournalController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Api/Controllers/JournalController.cs):

```csharp
/// <summary>
/// THE FIELD JOURNAL. The frontend sends the game's record (the rules crate's <c>JournalRecord</c> in the form of
/// <see cref="FieldJournalRecord"/>) to <c>POST api/journal</c>; the backend checks it, builds the PDF and answers a
/// <see cref="FieldJournalTicket"/>; the frontend then hands the browser the download address,
/// <c>GET api/journal/{id}/pdf</c> (the generated <c>journal::download_url(&amp;ticket.id)</c>), which answers the
/// PDF as an attachment named "Goddess Temple Discovery - Field Journal yyyy-MM-dd.pdf". Anyone may call both: the
/// sample has no sign-in.
/// </summary>
[ApiController]
[AllowAnonymous]
[Route("api/journal")]
public sealed class JournalController : ControllerBase
{
    private readonly JournalShelf _shelf;

    /// <summary>Creates the controller.</summary>
    /// <param name="shelf">The built journals (one for the backend).</param>
    public JournalController(JournalShelf shelf)
    {
        _shelf = shelf;
    }

    /// <summary>Builds the Field Journal of a record.</summary>
    /// <param name="record">The record, as the frontend made it from the rules crate's.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>The ticket for the download, or 400 validation_failed with a message per field.</returns>
    [HttpPost]
    [RequestSizeLimit(FieldJournalLimits.MaximumRequestBytes)]
    [ProducesResponseType(typeof(FieldJournalTicket), StatusCodes.Status200OK)]
    public IActionResult Build([FromBody] FieldJournalRecord record, CancellationToken cancellationToken)
    {
        var problems = FieldJournalValidator.Validate(record);
        if (problems.Count > 0)
        {
            return new ApiProblemResult(ApiProblems.Validation(problems.ToDictionary(p => p.Key, p => p.Value, StringComparer.Ordinal)));
        }

        var (id, pdf) = _shelf.Build(record, cancellationToken);
        return Ok(new FieldJournalTicket
        {
            Id = id,
            FileName = pdf.FileName,
            PageCount = pdf.PageCount,
            Length = pdf.Bytes.LongLength,
            KeptForSeconds = (int)JournalShelf.KeptFor.TotalSeconds,
        });
    }

    /// <summary>A built Field Journal, as a download.</summary>
    /// <param name="id">The ticket's id.</param>
    /// <returns>The PDF (application/pdf, an attachment), or 404 not_found when it is not (or no longer) kept.</returns>
    [HttpGet("{id}/pdf")]
    [WireFile]
    public IActionResult Download(string id)
    {
        var pdf = _shelf.Find(id);
        if (pdf == null)
        {
            return new ApiProblemResult(ApiProblems.NotFound("There is no such Field Journal (it is kept for a short while only): export it again."));
        }

        Response.Headers.CacheControl = "no-store";
        return File(pdf.Bytes, "application/pdf", pdf.FileName);
    }
}
```

The `File(bytes, "application/pdf", fileName)` overload with a file name is what makes the answer an attachment, so navigating to the address downloads instead of leaving the page. `Cache-Control: no-store` because the PDF is one user's data.

The page builds, then downloads. From [`journal.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/frontend/src/journal.rs) and [`panes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/frontend/src/panes.rs):

```rust
/// Builds the PDF of a game's journal on the backend: the ticket (its id, file name and page count), or the error's
/// message.
pub async fn build(engine_record: FieldJournalRecord) -> Result<FieldJournalTicket, String> {
    journal::build(&engine_record).await.map_err(|e| e.message())
}

/// The record of a game as it stands, dated today.
pub fn record_of(engine: &GameEngine) -> FieldJournalRecord {
    to_wire(&engine.journal_record(&today()))
}

/// Downloads a built journal (the browser saves the attachment; the page stays).
pub fn download(ticket: &FieldJournalTicket) {
    codebrix_webplatform::browser::navigate(&journal::download_url(&ticket.id));
}
```

```rust
/// EXPORT PDF: the record to the backend, the PDF it made downloaded.
pub fn export_journal(page: Page, ui: Ui) {
    if *ui.exporting.peek() || ui.journal.peek().is_empty() {
        return;
    }
    let Some(record) = page.game(|g, _| g.driver.session().map(|s| journal::record_of(s.engine()))).flatten() else { return };
    let (mut exporting, mut status, mut ticket_signal) = (ui.exporting, ui.journal_status, ui.last_ticket);
    exporting.set(true);
    spawn(async move {
        match journal::build(record).await {
            Ok(ticket) => {
                status.set(format!("Downloading {} ({} pages).", ticket.file_name, ticket.page_count));
                journal::download(&ticket);
                ticket_signal.set(Some(ticket));
            }
            Err(e) => status.set(format!("The journal could not be made: {e}")),
        }
        exporting.set(false);
    });
}
```

An "exporting" signal makes a second click do nothing while a build runs. The generated `journal` module offers `build`, `download_url`, `download_bytes` and `download_stream`; the sample's in-page self-test reads the PDF back with `download_bytes` to check it is a real PDF.

### Keep the built document for its download

A document built by one request and downloaded by the next should not live forever or pile up in memory. `JournalShelf`, a singleton, runs one build at a time - the PDF library's font system is shared by the whole process - stores each result under a new id with an expiry, and drops expired entries and the oldest when full. From [`JournalShelf.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Api/Journal/JournalShelf.cs):

```csharp
    public (string Id, JournalPdf Pdf) Build(FieldJournalRecord record, CancellationToken cancellationToken)
    {
        JournalPdf pdf;
        _building.Wait(cancellationToken);
        try
        {
            pdf = new JournalPdfBuilder().Build(record);
        }
        finally
        {
            _building.Release();
        }

        var id = Guid.NewGuid().ToString("N");
        lock (_gate)
        {
            var now = _now();
            foreach (var old in _kept.Where(k => k.Value.Until <= now).Select(k => k.Key).ToArray())
            {
                _kept.Remove(old);
            }

            while (_kept.Count >= MaximumKept)
            {
                _kept.Remove(_kept.OrderBy(k => k.Value.Until).First().Key);
            }

            _kept[id] = new Kept(pdf, now + KeptFor);
        }

        return (id, pdf);
    }
```

The build waits with the request's cancellation token, so a client that gives up stops waiting for an earlier build. The clock is a constructor parameter, so tests move time by hand. The shelf is memory only: a restart, or a second backend instance, loses every kept journal, and the page sees 404 and the "export it again" message.

### A self-sufficient record, declared as a contract

The backend should not need its own copy of the game's content or rules, so the page sends everything that is printed. The rules crate's `GameEngine::journal_record(date)` returns every journal entry in order with its card and the headline this game printed, the team names, the final scores once the game is over, the seed, and the date the caller gives - the rules crate has no clock, so the page passes the browser's local date as `yyyy-MM-dd`.

On the backend the record is a wire contract: plain C# classes with `[WireRequired]` on each class and `[WireOptional]` on the members that may be null, from which the build generates the matching Rust models. From [`FieldJournalPage.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Journal/Contracts/FieldJournalPage.cs):

```csharp
[WireRequired]
public sealed class FieldJournalPage
{
    /// <summary>The journal entry.</summary>
    public FieldJournalEntry Entry { get; set; }

    /// <summary>The edition this game prints, its byline filled; Season and Discovery entries only.</summary>
    [WireOptional]
    public FieldJournalHeadline Headline { get; set; }

    /// <summary>The card of a Discovery entry; Discovery entries only.</summary>
    [WireOptional]
    public FieldJournalDiscovery Discovery { get; set; }

    /// <summary>The card of a Season entry; Season entries only.</summary>
    [WireOptional]
    public FieldJournalSeason Season { get; set; }
}
```

Enums travel by name through `JsonStringEnumConverter`; an enum name the contract does not know is not read at all, so it never reaches the validator. The page fills the generated models field for field in a `to_wire` function, keeping the rules crate free of any dependency on the generated code.

### Check an untrusted record against explicit limits

The body comes from a browser and drives real work, so nothing in it is trusted, and the work and memory one request can cost are bounded. `FieldJournalLimits` names every limit, each "several times what a real game produces"; `FieldJournalValidator.Validate` walks the record and returns the problems keyed by the camelCase path of the field (`pages[3].entry.title`), the form the platform's validation answer uses. From [`FieldJournalValidator.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Journal/FieldJournalValidator.cs):

```csharp
    public static IReadOnlyDictionary<string, string[]> Validate(FieldJournalRecord record)
    {
        var check = new Checker();
        if (record == null)
        {
            check.Add("body", "The Field Journal record is missing.");
            return check.Problems;
        }

        if (record.Pages == null)
        {
            check.Add("pages", "The pages are missing.");
        }
        else if (record.Pages.Count > FieldJournalLimits.MaximumPages)
        {
            check.Add("pages", $"A Field Journal has at most {FieldJournalLimits.MaximumPages} pages.");
        }
        else
        {
            for (var i = 0; i < record.Pages.Count && !check.Full; i++)
            {
                Page(check, record.Pages[i], $"pages[{i}]");
            }
        }
```

The checker refuses control characters and unpaired surrogates in every text, holds keys to a strict form so `../secret` never reaches the art lookup, sums the characters of all text so many fields each within their own limit cannot add up to an oversized document, and stops at a maximum number of problems so a hostile record cannot make a huge error answer. The builder validates again and throws `ArgumentException` for an invalid record, so the library is safe even if a caller forgets the check.

The size of the body itself is capped for this one action with `[RequestSizeLimit(FieldJournalLimits.MaximumRequestBytes)]`, as the controller above shows. A body over the limit is refused by the web server while it is read, before the validator runs, and `UsePlatformBackend` answers that refusal below `/api` with 413 `validation_failed` ("The request is too large.") in the standard problem body - so the generated client reports it like any other error.

### Draw the document by hand

`JournalPdfBuilder.Build(record)` validates, registers the fonts, creates the document, draws a cover, a page or a flow of notices per record page, the final edition, the note on cultural heritage and history, and the sources, then saves into a `MemoryStream`. From [`JournalPdfBuilder.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Journal/JournalPdfBuilder.cs):

```csharp
        Cover(input, date);
        foreach (var page in input.Pages)
        {
            switch (page.Entry.Kind)
            {
                case FieldJournalEntryKind.Season:
                    SeasonPage(page);
                    break;
                case FieldJournalEntryKind.Discovery:
                    DiscoveryPage(page);
                    break;
                default:
                    Notice(page.Entry);
                    break;
            }
        }

        if (input.Scores.Count > 0)
        {
            FinalEdition(input.Scores);
        }

        Heritage();
        Sources(input.Pages.Select(p => p.Entry));
        _gfx?.Dispose();
        _gfx = null;

        var pages = document.PageCount;
        using var stream = new MemoryStream();
        document.Save(stream);
        return new JournalPdf(stream.ToArray(), pages, _drawn, SuggestedFileName(date));
    }
```

```csharp
    private void NewPage(bool flow)
    {
        _gfx?.Dispose();
        var page = _document.AddPage();
        page.Width = PageWidth;
        page.Height = PageHeight;
        _gfx = XGraphics.FromPdfPage(page);
        _gfx.DrawRectangle(new XSolidBrush(Paper), 0, 0, PageWidth, PageHeight);
        _gfx.DrawRectangle(new XPen(GoldDeep, 0.6), 18, 18, PageWidth - 36, PageHeight - 36);
        _gfx.DrawRectangle(new XPen(GoldDeep, 0.4), 22, 22, PageWidth - 44, PageHeight - 44);
        _flowPage = flow;
        _y = Margin;
    }
```

There is one `XGraphics` per page: the builder disposes the old one before adding a page and again at the end, because disposing finishes the page's content stream. `PageCount` is read before saving. The builder keeps per-build state in fields, so it is not safe to use from several threads at once - the shelf makes a new builder per build. Dates and numbers are formatted with `CultureInfo.InvariantCulture`, so the server's culture never changes the document.

**Fonts registered so no system font is ever used.** The sample registers its embedded faces with the PDF library's font system under family aliases no installed family has, so the document never names a real family and nothing is looked up on the server. From [`JournalFonts.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Journal/Pdf/JournalFonts.cs):

```csharp
    private static void Register(string family, IReadOnlyDictionary<string, string> faces, System.Reflection.Assembly assembly)
    {
        var resources = new List<EmbeddedResourceFontFace>();
        foreach (var (suffix, resource) in faces)
        {
            resources.Add(new EmbeddedResourceFontFace(FaceName: family + suffix, EmbeddedResourceName: resource));
        }

        var resolver = new EmbeddedFontResolver(fontFamilyName: family, fontFaceResources: resources, fontEmbeddedResourceAssembly: assembly);
        foreach (var suffix in faces.Keys)
        {
            MetaFontResolver.Instance.RegisterFontResolver(family + suffix, resolver);
        }
    }
```

Registration runs once per process behind a lock, one resolver per family registered for each of its face names (`-Regular`, `-Bold`, `-Italic`, `-BoldItalic`); a face the family lacks maps to the nearest one. The document then asks only for the aliases: `new XFont(JournalFonts.Serif, size, style)`. A second, special-purpose face is registered only when it is embedded, and the builder asks for it only then - otherwise the library would substitute a system font silently instead of failing. A line set in that face is drawn inside a `try`, so a refusal costs that line, not the document.

**Text wrapped by measuring words.** The library's `XTextFormatter` has no automatic page breaking, so the builder splits text on whitespace and adds a word while `MeasureString` stays within the width; a paragraph helper draws the lines, stops at a bottom edge or starts a new page, and returns the next free position:

```csharp
    private IReadOnlyList<string> Lines(string text, XFont font, double width)
    {
        var lines = new List<string>();
        var line = string.Empty;
        foreach (var word in (text ?? string.Empty).Split((char[])null, StringSplitOptions.RemoveEmptyEntries))
        {
            var candidate = line.Length == 0 ? word : line + " " + word;
            if (line.Length > 0 && Measure(candidate, font) > width)
            {
                lines.Add(line);
                line = word;
            }
            else
            {
                line = candidate;
            }
        }

        if (line.Length > 0)
        {
            lines.Add(line);
        }

        return lines;
    }

    private double Measure(string text, XFont font) => _gfx.MeasureString(text, font).Width;
```

A single word wider than the column is placed alone on its line rather than split. Every position is the top of the line (`XStringFormats.TopLeft`), which keeps the arithmetic of the vertical position simple. On top of this the builder sets stories in two balanced columns that continue on the next page, and headlines at the largest size that fits in two lines.

**SVG art as vector shapes.** The game's art is SVG, served to the page too, and the PDF carries it as crisp vectors with no raster graphics library on the server. The sample's `SvgToPdf` parses the SVG safely (DTD processing prohibited, no resolver), fits its view box into a rectangle, clips to it, and walks the supported elements - `path`, `rect`, `circle`, `ellipse`, `polygon`, `polyline`, `line` and `g` with transforms - saving and restoring the graphics state around each transformed element. A gradient paints as its first stop's color; text, CSS classes and clip paths are not drawn, so art meant for this path stays within the supported subset. The blueprint file has the drawing, the cropping of a picture to its drawn part, and the one path-data parser that feeds several consumers.

## Testing generated documents

A document is a contract: test the bytes, not only the status code. Chapter [12 - Testing your web application](12-testing-your-web-application.md) sets up the test projects; the recipes for documents are in [BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md).

### A CSV, line by line

WorkSite's endpoint test asserts the media type, the whole `Content-Disposition` value and the body line by line, with data chosen to hit every escaping rule: a comma inside a description, a double quote, and text a spreadsheet would run as a formula. From [`ReportsEndpointsTests.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Endpoints/ReportsEndpointsTests.cs):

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

Lines end with CRLF, and the file ends with one, so splitting gives an empty last element. A second test pins `Cache-Control: no-store`, because the Backend package sets no global `no-store` on `/api` answers and the action must keep setting it.

### Every private download, the same three checks

A test helper makes forgetting the private-download headers fail a test. A pattern from [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md):

```csharp
public static async Task<byte[]> ShouldBePrivateAttachmentAsync(this HttpResponseMessage response, string mediaType, string fileName)
{
    response.StatusCode.Should().Be(HttpStatusCode.OK);
    response.Content.Headers.ContentType.MediaType.Should().Be(mediaType);
    response.Content.Headers.ContentDisposition.DispositionType.Should().Be("attachment");
    response.Content.Headers.ContentDisposition.FileName.Should().Be(fileName);
    response.Content.Headers.ContentDisposition.FileNameStar.Should().Be(fileName);
    response.Headers.CacheControl.NoStore.Should().BeTrue();
    return await response.Content.ReadAsByteArrayAsync(TestContext.Current.CancellationToken);
}
```

Each new download action also joins the theory of routes that must answer an empty 401 when signed out, and gets one isolation test that fetches the files as a second user and proves they hold none of the first user's rows.

### Zip archives, read back

A test reads the archive back with CodeBrix.Compression's `ZipInputStream` and checks names and contents, so a change to the CSV or to the entry names is caught. A pattern:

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

`ZipFile.TestArchive(testData: true)` reads an archive and checks every entry, which is what a unit test of the builder can assert. To test the streamed writer without a server, write into a test stream that cannot seek and refuses synchronous writes, like a response body, and compare its entries with the in-memory archive's. To see the real headers of a streamed answer, send the request with `HttpCompletionOption.ResponseHeadersRead`; with `HttpClient`'s default the body is buffered first and `ContentLength` is the buffered length.

### PDFs: structure, fonts and drawn text

The PDF libraries offer no text extraction and page content is compressed, but the structure of the file catches most regressions. Check the `%PDF-` signature; open the bytes with `PdfReader.Open(stream, PdfDocumentOpenMode.Import)` and check `PageCount` and `Info`; scan the saved bytes for the `/BaseFont` entries to see which fonts are embedded (font dictionaries are not compressed). For a document from the document-creation package, render it in the test and read `renderer.PageCount` and `renderer.PdfDocument.Outlines`. A pattern helper:

```csharp
/// <summary>The font names a PDF embeds (its <c>/BaseFont</c> entries, subset tag removed).</summary>
/// <param name="pdf">The PDF's bytes.</param>
/// <returns>The distinct names.</returns>
public static List<string> PdfFontNames(byte[] pdf)
    => Regex.Matches(Encoding.Latin1.GetString(pdf), @"/BaseFont\s*/(?:[A-Z]{6}\+)?([^\s/\[\]<>()]+)")
        .Select(m => m.Groups[1].Value).Distinct().Order(StringComparer.Ordinal).ToList();
```

The Field Journal goes further: every text the builder draws goes through one helper that also records it, and the result carries the list as `DrawnText` - "for tests and for search". From [`JournalPdfBuilder.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Journal/JournalPdfBuilder.cs):

```csharp
    private void Text(string text, XFont font, XColor colour, double x, double y, XStringFormat format)
    {
        if (string.IsNullOrEmpty(text))
        {
            return;
        }

        _gfx.DrawString(text, font, new XSolidBrush(colour), x, y, format);
        _drawn.Add(text);
    }
```

Its tests build each fixture's PDF once in a static `Lazy`, check the header and trailer, reopen the bytes and compare the page count, search the drawn text, and search the raw bytes for an embedded font's subset tag. From [`JournalPdfBuilderTests.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/tests/GoddessTempleDiscovery.Journal.Tests/JournalPdfBuilderTests.cs):

```csharp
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

A "hostile but valid" test feeds what passes validation but stresses layout - a word longer than any column, text in other scripts and emoji, an unknown art key, a headline far too long for two lines, a card page without its card - and checks that a PDF still comes out. And because assertions cannot judge a layout, one test writes the whole-game PDF to a file when an environment variable names one, so a person can look at the pages:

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

### Workbooks, read back with FreePPlus

Open the answer with `new ExcelPackage(new MemoryStream(bytes))` and check sheets by name, heads, types, styles, widths and formulas: `Text` for what Excel shows, `GetValue<T>()` for typed values, `Value` for the raw stored value (a stored date reads back from `Value` as its serial number), `Style` for formats, and `Calculate()` before reading a formula's result. A pattern from [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md):

```csharp
var summary = package.Workbook.Worksheets["Summary"];
summary.Cells["A6"].Value.Should().Be("Report Co");
summary.Cells["B7"].Formula.Should().Be("SUM(B6:B6)");
summary.Calculate();
summary.Cells["B7"].GetValue<decimal>().Should().Be(6.5m);
summary.Cells["D7"].GetValue<decimal>().Should().Be(675m);
```

## Every recipe and where it is

| To do this | Read |
|---|---|
| Assets, fonts on the page, an assets library, file indexes, binary data files, file sources, compression | [BLUEPRINTS-FilesAndFileSources.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-FilesAndFileSources.md) |
| `[WireFile]` and `[WireFile(CanSeek = true)]` actions and what the generated client offers | [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md) |
| Download buttons that refresh the session first; download links from `_url` functions | [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md) |
| CSV, zip, PDF and workbook builders; document fonts | [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md) |
| `no-store` for one user's files; formula-looking text in a workbook | [BLUEPRINTS-SecurityAndAuth.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SecurityAndAuth.md) |
| A CSV a spreadsheet cannot run as a formula | [BLUEPRINTS-BackendDataAndServices.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendDataAndServices.md) |
| The Field Journal: a PDF from a record the page sends, validation, hand-drawn layout, SVG art, its tests | [GameEngine BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md) |
| Testing archives, PDFs, workbooks and private downloads | [BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md) |
| The full reference: FILE SOURCES, FILES WHOSE PARTS MAY BE REQUESTED, COMPRESSION, FONTS | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt) |

## Checklist

- [ ] Frontend files are `asset!()` constants; fonts live in a folder asset with each font's license file beside it
- [ ] The backend's own files are served from disk or from bytes made once, with their own content type and a strong entity tag - never a byte array built per request
- [ ] File names from a request are looked up in an index made at start-up, never joined into a path
- [ ] A file the frontend reads in parts is a `[WireFile(CanSeek = true)]` action returning a seekable file result with an ETag
- [ ] Every file source has a strong ETag per file, a seekable stream of exactly its length, and an access level on its declaration line
- [ ] Every download of one user's data is a `[WireFile]` action under `[Authorize]`, answers `Content-Disposition: attachment` and `Cache-Control: no-store`, and validates before the first byte is sent
- [ ] Response compression stays off unless the answers it covers hold no secret next to text someone else controls
- [ ] Document fonts are embedded in the backend assembly, and PDFs can resolve no other family
- [ ] CSV text that starts like a formula is prefixed with an apostrophe; workbook text goes into `Value`, never into `Formula`
- [ ] Zip entry names are built from the application's own values; streamed archives use only the asynchronous calls and `IsStreamOwner = false`
- [ ] The PDF library fits the job: exact drawing for fixed layouts, the document-creation package for flowed reports
- [ ] Workbook cells are typed, formats are set per range, auto-fit runs only where needed, and totals are formulas
- [ ] The page refreshes the session with one generated call before it hands a private download's address to `browser::navigate`
- [ ] Every document has a test that reads it back: lines of a CSV, entries of a zip, structure and fonts of a PDF, cells of a workbook

---

**Where to go next**

- [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) - the next chapter: the page side these downloads and file reads live in
- [05 - Endpoint kinds](05-endpoint-kinds.md) - file actions among every other kind of action the platform maps
- [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) - the PDF library and its document-creation companion, in full
- [FreePPlus](../libraries/FreePPlus.md) - every workbook feature beyond the ones a report needs
