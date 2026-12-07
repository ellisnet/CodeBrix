<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Splitting for size and speed</sub>

# Splitting for size and speed

**This chapter shows how to make a CodeBrix.WebPlatform frontend smaller and faster to start by downloading less: by cutting one site into several frontend applications behind one backend, and by cutting one application into a main file and pieces the browser downloads the first time they are needed.** By the end of it you will be able to decide where to cut, declare the cut in the build program and in the frontend's own Rust, keep a heavy engine out of the first download, show honest loading states, and prove with a size report, a size table and budget tests that each visitor downloads only what they use.

The two techniques are independent and combine. A site can be several applications, any of which is split into pieces; an application can be split while its neighbors stay one file. Everything below is decided per application, in the one build program.

| Tool | What it cuts | What a visitor downloads | Moving between the parts |
| --- | --- | --- | --- |
| Several frontend applications | One site into separate Dioxus applications, each its own crate and WebAssembly, behind one backend | Only the application they open | A full page load |
| Code splitting (lazy loading) | One application into a main file, shared chunks and pieces | The main file, then each piece the first time it is needed | The router, with no page load |

## Why size matters for a WebAssembly frontend

A platform frontend is a Rust application compiled to WebAssembly. Before the first page appears, the browser downloads the application's main WebAssembly file, the generated JavaScript glue beside it and the stylesheet, then the application makes its one set-up call and its first requests. Everything the main file holds is downloaded by every visitor on every first visit, whether or not they open the page that uses it.

Three things follow from that, and the rest of the chapter is built on them:

- **The main file is the price of the first page.** Code reached from the root component or the layout is in the main file, and every first visit pays for it.
- **Code nobody opens should not be in the first download.** A visitor to the sales pages should not download the administration console, and a visitor who only reads should not download a GPU engine.
- **A returning visitor should download nothing again.** Every file of a Release build carries a hash of its content in its name and is cached for good; only `index.html` is asked for again (see [Caching across applications](#caching-across-applications)).

Shrinking and compression make each file smaller; splitting decides which files a visitor needs at all. Both matter, and they run in a fixed order inside the build (see [The order of the build steps](#the-order-of-the-build-steps-split-shrink-compress)).

## What makes a frontend large

A frontend's WebAssembly holds its own crate's code and the code of the crates its `Cargo.toml` names that its code reaches. Naming a crate does not by itself put the crate's code in the main file: only code the main file reaches is linked there. The causes of a large file, as the sources record them:

| Cause | Where it comes from | What to do |
| --- | --- | --- |
| A GPU engine | wgpu and the WebGpu add-in's crates (the canvas host, the Graphics and Animation crates) are by far the largest part of an application that draws with them | Keep every WebGPU crate behind one lazily loaded piece; check for WebGPU before downloading it |
| An engine made in `App` or used by the layout | The samples make their audio engine or game host in `App`, which keeps it in the main file whatever is split | Make the engine in the pages, or the split function, that use it |
| Text in plots | The Plotter's text adds the Animation crate's text engine to the WebAssembly; every plot has text, so a plotting frontend always carries it | Put the plots, not single charts, behind the split point |
| Code several applications use | In separate applications the platform's crate, the generated client, shared crates and dioxus are compiled into each of them | Accept it as the price of the split, and keep each main file small |
| Code several pieces use | In a split application such code goes once into a shared chunk | Tune the shared chunks when a first page downloads code it does not use |
| A heavy dependency in a shared crate | Whatever a shared path crate depends on, every application compiles in | Keep the shared crate's dependencies to what every application already has |
| Compiled-in content | A font or a table of content data compiled into the frontend | Fetch large content from the backend, or keep it with the one page that uses it |
| A profiling build | `KeepFunctionNames = true` keeps function names; unsplit, it keeps the standard library's debug information too | Never ship one |
| An unshrunk or uncompressed build | A Debug build is neither shrunk (unless split) nor compressed | Measure Release builds only |

> [!TIP]
> Before you cut anything, build once in Release and read the size report the build writes (see [Part three](#part-three---measuring)). Measure each application before and after a split; the samples' own advice is to decide from numbers, not impressions.

## What comes first: the release profile, shrinking and compression

Every platform frontend uses the same release profile, and every build program leaves shrinking and compression at their defaults. The profile, from [SoundAndPicture's frontend `Cargo.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/Cargo.toml):

```toml
[profile.release]
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
# No `strip`: wasm-bindgen needs the custom sections the linker writes; wasm-opt shrinks the file afterwards.
```

Notice the comment: no `strip`, because wasm-bindgen needs the sections the linker writes. A Release build is shrunk by `wasm-opt`, which arrives with the build program's packages through the [WasmShrink add-in](add-ins/WasmShrink.md), and every compressible file gets Brotli and gzip copies that the backend serves in its place. [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) covers those steps in full. This chapter is about the decision they cannot make for you: which code a visitor downloads at all.

## What the ApplicationSplitter sample shows, and what is a pattern

Everything in this chapter is either in a sample application or is a pattern the blueprints describe with invented content. The [ApplicationSplitter sample](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/ApplicationSplitter) is deliberately small and proves two features: three frontend applications behind one backend - `home` at the site root, `sales` below `/sales` and `admin` below `/admin` - and code splitting in `sales` only.

| Technique | Where it is |
| --- | --- |
| Several applications declared in one build program, served from the build's manifest | ApplicationSplitter (and GraphicsDemo in the WebGpu repository, with two named applications) |
| Base paths from the build program, the favicon link per application, building one application alone | ApplicationSplitter |
| A landing page at the root, plain anchors between applications | ApplicationSplitter |
| One generated client and one vendor folder for every application | ApplicationSplitter |
| Code splitting with a piece per route, the three hand forms, a loading panel in the layout | ApplicationSplitter, `sales` |
| A formatting self-check of the split build, a browser checklist | ApplicationSplitter, `sales` and its maintainer file |
| Sign-in carried across applications | WorkSite shows the halves with one application; no sample has sign-in and several applications at once |
| A shared Rust crate of components, shared theme and fonts, links that know which application they belong to | Patterns |
| Deciding which add-in crates each application compiles in; an engine behind a door module; one piece per content item; a still-picture catalog; the WebGPU check before downloading; pre-loading | Patterns |
| A size table, download budgets in a test, source tests, a `--no-split` switch, a test that keeps engine packages out of the backend | Patterns |

Only one application among the family's samples is split, and it uses no add-in. A split application with an add-in engine behind a split point is described by the AGENT-README and by patterns, which this chapter introduces as patterns. The full recipe sets are [BLUEPRINTS-SplittingIntoSeveralApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md), [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md) and [BLUEPRINTS-LazyLoadingStatesAndPreloading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md).

## Choosing: a decision table

Read down the left column for the sentence that describes your application, and do what the right column says. The sections after the table explain each move.

| If your application... | Then... |
| --- | --- |
| Serves visitors who want different things - a public site, a working application, an administration console - each with its own look | Cut it into several frontend applications behind one backend, where a full page load between them is natural |
| Has many pages, or a few heavy ones, that share one shell and move with the router | Split that application: `WasmSplit = true` and the `wasm-split` feature, and every route becomes a piece |
| Needs the same large code on every page (one game, an engine every page draws with) | Leave it one file; splitting gains little and costs requests and a build that always runs `wasm-opt` |
| Has one or two pages that draw with an engine and many ordinary forms and tables | Split it, and put the engine behind one door module made by the pages that use it, never in `App` |
| Has a rarely visited page - diagnostics, about, settings, not found | Give it a route of its own; nobody downloads it until it is opened |
| Has a part of a busy page that many visitors never open - a details panel, an editor | Load it with a `LazyLoader` |
| Runs a heavy calculation only when asked | Put it in a private `#[wasm_split]` async function behind a public one |
| Shows a card only on request | Make it a `#[component(lazy)]`, remembering that all lazy components share one piece |
| Shows a set of items, each with a large body of its own code | Use one parametrised route and a lazy loader per item, fetched beside the engine |
| Shows a set of items whose differences are only data | One page template; a route per item buys nothing but readable addresses |
| Decorates text pages with small GPU pictures | Keep every WebGPU crate in one lazily loaded piece, and ask whether the browser has WebGPU before downloading it |
| Lists items that play on another page | Show the list as still pictures, so the first page downloads no GPU code |
| Has several applications that share components, a palette or drawings | Keep them in a local path crate whose dependencies every application already has |
| Has several applications that set text in the same faces | Serve one copy of the fonts from the root application, at a fixed address |
| Downloads, on a first page, a shared chunk full of code it does not use | Tune `SharedChunkThreshold` and `SharedChunkLimit` |
| Has a file you cannot explain the size of | Make a profiling build with `KeepFunctionNames = true` and read the code by crate |
| Must stay small as it grows | Hold each application's downloads to budgets in a test |
| Is being worked on day to day | Work unsplit under `serve` or a Debug build; check the pieces in a split Release build |

## Part one - several frontend applications behind one backend

A platform application has ONE backend and ONE OR MORE frontend applications. Each frontend application is a separate Dioxus application: its own Rust crate, in its own folder, with its own `Cargo.toml`, `Cargo.lock`, `Dioxus.toml` and pages. They all share the backend, the generated client code (written into every one of them), the platform's crates and the crate bundles, and the one build program and build. A developer who wants different backends makes separate platform applications.

```mermaid
flowchart LR
    Build[Build program] --> Built[frontend-built folder and manifest]
    Built --> Backend[One backend]
    Backend --> Home[home at the site root]
    Backend --> Sales[sales below its name, split]
    Backend --> Admin[admin below its name, one file]
    Backend --> Api[The API and hubs, shared]
```

The build program lists the applications; the build writes each into the backend project's `frontend-built/` folder with a manifest; the backend serves what the manifest names. The names exist in one place, the build program.

### Deciding where to cut

Cut where the visitors differ and where the add-in crates differ. Ask two questions of each group of pages: who opens them, and what do they draw with. Pages a different kind of visitor opens, with a different look, and with a full page load between them that feels natural - a landing site, a working application, a console - are separate applications. Pages that share one shell and move with the router stay one application, and are candidates for code splitting instead.

Every crate a frontend names can end up in a download, so each application should name only the add-in crates it really draws with. Each frontend crate's `Cargo.toml` is then the list of what that application may compile in, with a comment on each heavy dependency saying where it is used. A pattern from [BLUEPRINTS-SplittingIntoSeveralApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#decide-which-heavy-add-in-crates-each-application-compiles-in), for a site of three applications - a content site, a 3D scene application and an animation studio:

```toml
# frontends/park/Cargo.toml - the scene application
[dependencies]
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
example-shared = { path = "../shared" }
dioxus = { version = "...", default-features = false, features = ["minimal", "web", "router", "document", "mounted", "asset", "wasm-split"] }
# The WebGPU context, the canvas host and the maths (re-exports wgpu and glam).
codebrix-webgpu = "..."
# The graphics library: used only by the scene piece (src/scene.rs).
codebrix-webgpu-graphics = "..."
# (No animation crate: this application draws no 2D animation.)
```

The content site names all three GPU crates, and says in its `Cargo.toml` that they are used only by one lazily loaded piece:

```toml
# frontends/site/Cargo.toml - the content site
[dependencies]
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
example-shared = { path = "../shared" }
dioxus = { version = "...", default-features = false, features = ["minimal", "web", "router", "document", "mounted", "asset", "wasm-split"] }
# Used ONLY by the one lazily loaded piece in src/lazy/: the main file, the route
# pieces and the shared chunk carry no wgpu.
codebrix-webgpu = "..."
codebrix-webgpu-graphics = "..."
codebrix-webgpu-animation = "..."
```

In the pattern's build program, every crate bundle any application needs is registered, and the crate mode stays strict:

```csharp
// The bundles every application needs, registered before anything is materialized.
GraphicsCrates.Register();
AnimationCrates.Register();

var options = new PlatformFrontendOptions
{
    BackendProjectPath = BackendProject(root),
    CrateMode = CrateMode.PlatformCratesOnly,   // nothing beyond the vendored set
    Output = output,
};
options.Applications.Add(new FrontendApplicationOptions { FrontendDirectory = Path.Combine(root, "frontends", "site"), WasmSplit = true });
options.Applications.Add(new FrontendApplicationOptions { Name = "park", FrontendDirectory = Path.Combine(root, "frontends", "park"), WasmSplit = true });
options.Applications.Add(new FrontendApplicationOptions { Name = "studio", FrontendDirectory = Path.Combine(root, "frontends", "studio"), WasmSplit = true });
```

Three things to notice. Registering a bundle is global and costs nothing for an application that does not name its crates: registration only makes the crates available, and your code's use puts them in a file. With `CrateMode.PlatformCratesOnly`, a crate that is not in the vendor folder is cargo's "no matching package", so an application cannot quietly grow a dependency nobody decided on. And the comment in `Cargo.toml` is the promise; the size table and the budget tests in [Part three](#part-three---measuring) are how it is kept. The `"..."` stands for the versions; each application's own project files are the source of truth for them.

### What a split into applications saves and what it costs

The ApplicationSplitter landing page states the trade in its own words, from [`frontends/home/src/pages/home.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/home/src/pages/home.rs):

```rust
            p { class: "mt-3 max-w-2xl text-slate-700", "Each is its own codebase with its own look; moving between them is a full page load." }
```

| A split into applications saves | It costs |
| --- | --- |
| Each application's WebAssembly holds only its own crate's code and the crates its `Cargo.toml` names; a visitor to one never downloads another's | Moving between applications is a full page load: each starts from nothing - its WebAssembly, its set-up call, its own requests - and what one held in memory is gone in the other |
| Each application's stylesheet holds only the classes its own source uses, because Tailwind looks for class names in that frontend's folder | Code both applications use - the platform's crate, the generated client, shared crates, dioxus - is compiled into both; in a split application it would go once into a shared chunk |
| Each application is built, cached and replaced on its own: a build of one replaces only its part of `frontend-built/`, and its hashed files keep their names while it is unchanged | One more crate to keep: its own `Cargo.toml`, committed `Cargo.lock`, `Dioxus.toml`, `index.html`, `tailwind.css` and `src/` |
| No experimental tool is involved: separate applications are ordinary builds, while dx itself calls `--wasm-split` experimental | Shared code of your own needs a local path crate |

What the applications do share is the API (`/api`) and the session cookie, so a sign-in in one is sent by the others too. Code splitting never happens under `serve` and always runs `wasm-opt`; a separate application has neither special case.

### Keep each application a crate of its own

Each frontend folder is a separate Rust crate with its own package name, `Cargo.toml`, committed `Cargo.lock`, `Dioxus.toml` and `src/`. In ApplicationSplitter each application has its own look, its own icons and its own components, and shares nothing but the backend, the generated client and the platform's crates; the repetition between them (a page title, an icon component, a clock pill in each) is intended. The admin application's dependencies, adapted from [`frontends/admin/Cargo.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#keep-each-frontend-application-a-crate-of-its-own) (the version elided):

```toml
[dependencies]
# The platform's shared crate (the one set-up call, REST transport, SignalR client), written
# into `platform/` by the build program; the generated client code (src/generated) uses it.
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "...", default-features = false, features = ["minimal", "web", "router", "document", "mounted", "asset"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
web-sys = { version = "0.3", features = ["Document", "Element", "HtmlElement", "Location", "Window"] }
```

Notice what is missing: `"wasm-split"`. Only the application that is split turns that feature on. Each crate also names only the web-sys features its own code uses - `sales` adds `Performance` for its timing; `home` and `admin` do not.

### Declaring the applications in the build program

The build program fills `PlatformFrontendOptions.Applications` with one `FrontendApplicationOptions` per frontend crate folder, first one first. The entry without a `Name` is the default application, served at the site root (its internal name is `app`); the others are served below their names. Everything else in the options - backend project, crate mode, output - is shared by all of them, and `WasmSplit` is decided per application. From [ApplicationSplitter's build program](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs):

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

The folders on disk are one Dioxus crate each, side by side: `frontends/home`, `frontends/sales` and `frontends/admin`. `FrontendDirectory` and `ApplicationName` on the options themselves stay unset when `Applications` is used. `ServeFeatures = { "devtools" }` is shared by every application: `serve` builds each with its `devtools` feature for hot reload, and `build` and `run` never enable it.

The rules a name must follow:

- A name is lowercase letters, digits and hyphens; it starts with a letter, does not end with a hyphen and is at most `FrontendApplication.MaximumNameLength` characters. `FrontendApplication.DescribeNameProblem(name)` says what is wrong with a name, or null.
- `api` and `assets` are the platform's, and no application may be named `app`.
- Capitals are refused, not lowered: the name is the address and the folder, exactly.
- At most one application has no name, and no two applications may share a frontend folder. The `PlatformFrontend` constructor throws `ArgumentException` saying which rule was broken.

> [!IMPORTANT]
> A null `WasmSplit` on a later application takes the FIRST application's setting, not "off" (the first application's null takes the options' `WasmSplit`, else off). In a list where the first application is split, write `WasmSplit = false` on every application that must stay one file. Writing it explicitly, as ApplicationSplitter does for `admin`, makes the decision visible to the next reader.

### Base paths and how each application is served

The backend names no application. The frontend build writes every built application into the backend project's `frontend-built/` folder - the root application at the top, each named one in a sub-folder of its name - and a manifest, `codebrix-frontends.toml`, beside them. `app.UsePlatformBackend()` reads that manifest once at start-up and serves what it names. From [ApplicationSplitter's backend `Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Program.cs):

```csharp
        var app = builder.Build();

        // Second call: the security headers, the request-marker and hub-origin checks, and the
        // frontend applications. It reads the manifest the frontend build wrote into
        // frontend-built/ (in the project folder, the content root) and serves what was built:
        // the application without a name at the site root, "sales" below /sales and "admin"
        // below /admin. This backend lists no application anywhere.
        app.UsePlatformBackend();

        app.UseRouting();
        app.MapControllers();
```

The backend's own routing, controllers and hubs come after the call. For GET and HEAD, the backend answers:

| Address | Answer |
| --- | --- |
| A file of `frontend-built/` or `wwwroot/` | The file, with its content type and cache header |
| `/` and every address that is not a file, not below a named application and not below `/api` | The default application's `index.html` |
| `/sales`, `/sales/` and every address below it that is not a file | `frontend-built/sales/index.html` |
| `/` when every application has a name | An `index.html` at the top of `wwwroot/`, else 404 |
| Anything below `/api` that nothing answers | 404 with the platform's problem body, never an `index.html` |
| The manifest, the built folder's `.gitignore`, a `.br` or `.gz` copy asked for by its own name | 404 |

Each named application learns its base path from the build program, which passes the name to dx as `--base-path <name>` when it builds or serves it. `Dioxus.toml` therefore sets only the dx application name and the page title - never a base path. From [`frontends/admin/Dioxus.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/Dioxus.toml):

```toml
# Settings for `dx` (the Dioxus build tool). Only the page title is set here (it fills
# `{app_title}` in index.html). The application's base path is NOT set here: the build program
# gives dx the application's name, so the name is written in one place only.
[application]
name = "splitter-admin"

[web.app]
title = "Admin"
```

Inside the application, routes are written from its own root, so `#[route("/")]` is `https://host/admin/`. From [`frontends/admin/src/routes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/routes.rs):

```rust
/// The pages, in the order of the navigation.
#[derive(Clone, Debug, PartialEq, Routable)]
#[rustfmt::skip]
pub enum Route {
    #[layout(AdminShell)]
        #[route("/")]
        Users {},
        #[route("/audit")]
        Audit {},
        #[route("/system")]
        System {},
        #[route("/settings")]
        Settings {},
        #[route("/:..segments")]
        NotFound { segments: UnknownPath },
}
```

A catch-all route inside a named application sees the segments AFTER the name; the admin not-found page puts the prefix back when it shows the address. Moving an application to another address is a one-line change in the build program - plus the two hand-written addresses that follow.

> [!WARNING]
> Restart the backend after every frontend build. It reads the manifest once, when it starts; a backend left running serves the previous build's applications. A published backend carries `frontend-built/` (without its `.gitignore`) into the published folder; start it with that folder as the current directory, its content root.

### The favicon and the other hand-written addresses

`index.html` is not rewritten for the base path, so a hand-written address in it must carry the name itself. The browser asks for the site icon before the WebAssembly has started, so `index.html` names it at a fixed address. From [`frontends/sales/index.html`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/index.html):

```html
<!DOCTYPE html>
<html lang="en" class="scheme-light bg-gray-50">
    <head>
        <title>{app_title}</title>
        <meta content="text/html;charset=utf-8" http-equiv="Content-Type">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta charset="UTF-8">
        <!-- The address starts with this application's name, as the build program gives it to dx. -->
        <link rel="icon" type="image/x-icon" href="/sales/assets/favicon.ico">
    </head>
    <body class="min-h-dvh bg-gray-50 font-sans text-gray-900 antialiased">
        <div id="main"></div>
    </body>
</html>
```

The Rust side declares the icon as an asset without a hash suffix, so dx copies it to that fixed path. From [`frontends/sales/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/main.rs):

```rust
/// The stylesheet the platform generates with Tailwind (build output, in assets/generated/).
const TAILWIND_CSS: Asset = asset!("/assets/generated/tailwind.css");
/// The site icon (the CodeBrix icon as an .ico file). Served without a hash suffix, at the fixed
/// path `index.html` also links, so the browser finds it before the application has started.
const FAVICON: Asset = asset!("/assets/favicon.ico", AssetOptions::builder().with_hash_suffix(false));
```

The root application links `href="/assets/favicon.ico"` and `admin` links `/admin/assets/favicon.ico`. If an application is renamed in the build program, this address and the anchors that lead to the application are the hand-written places that must follow it.

### The page at the site root

The root application - the one with no name - is an ordinary Dioxus application with its own pages. In ApplicationSplitter it is a landing page whose calls to action are plain anchors into the other applications. From [`frontends/home/src/pages/home.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/home/src/pages/home.rs):

```rust
                    div { class: "mt-10 flex flex-wrap gap-3",
                        a { href: "/sales", class: BTN_PRIMARY,
                            "Open Sales"
                            Icon { name: IconName::ArrowRight, class: "size-4" }
                        }
                        a { href: "/admin", class: BTN_SECONDARY,
                            "Open Admin"
                            Icon { name: IconName::ArrowRight, class: "size-4" }
                        }
                    }
```

It shares nothing with the others but the backend: it too makes the set-up call and shows the clock hub.

When every application has a name, nothing of the platform's is at `/`. GraphicsDemo, in the WebGpu repository, takes that route: both its applications are named, and the root answers the backend's own `wwwroot/index.html`, a hand-written page that links to them. From [GraphicsDemo's build program](https://github.com/ellisnet/CodeBrix.WebPlatform.WebGpu/blob/main/samples/GraphicsDemo/build/GraphicsDemo.BuildFrontend/Program.cs):

```csharp
    /// <summary>
    /// The sample's frontend applications. Both have a name, so nothing of the platform's is at
    /// the site root: "/" answers the backend's own wwwroot/index.html, which links to them.
    /// "graphics" is served below /graphics and "animation" below /animation; neither is built
    /// with bundle splitting.
    /// </summary>
```

A plain HTML page in `wwwroot/` downloads no WebAssembly at all, which makes it the lightest possible front door. `wwwroot/` is the developer's folder; the build never writes there.

### Links and navigation between applications

Each application is its own WebAssembly with its own router, so moving between them is a full page load: use an ordinary `a { href: ... }`, never the router's `Link`, which only knows its own application's `Route` enum. Links inside an application stay `Link { to: Route::... }`. The landing page's navigation mixes both, from [`frontends/home/src/layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/home/src/layout.rs):

```rust
                        nav { class: "flex flex-wrap items-center gap-1", "aria-label": "Site",
                            Link { to: Route::Home {}, class: if route == (Route::Home {}) { NAV_ACTIVE } else { NAV }, "Overview" }
                            Link { to: Route::HowItWorks {}, class: if route == (Route::HowItWorks {}) { NAV_ACTIVE } else { NAV }, "How it works" }
                            span { class: "mx-1 hidden h-5 w-px bg-slate-200 sm:block", "aria-hidden": "true" }
                            a { href: "/sales", class: NAV, "Sales" }
                            a { href: "/admin", class: NAV, "Admin" }
                        }
```

The first two entries are router links inside `home`; the last two are full page loads into other applications. A named application leads back to the root with a plain anchor to `/` (the "All applications" link in the `sales` and `admin` layouts).

When links come from content or from shared components, the code that renders a link does not know whether its address belongs to the current application (go through the router, no download) or to another one (a full page load into another WebAssembly). A wrong guess either breaks the router or reloads the page for nothing. A pattern from [BLUEPRINTS-SplittingIntoSeveralApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#name-the-other-applications-addresses-once-and-route-links-by-their-prefix) names the base paths once in a shared crate and makes the choice explicit:

```rust
// In the shared crate.
pub mod addresses {
    pub const SITE: &str = "/";
    pub const PARK: &str = "/park";
    pub const STUDIO: &str = "/studio";
}

#[derive(Clone, Debug, PartialEq)]
pub struct NavLink {
    pub label: String,
    pub href: String,
    /// True only for an address of the CURRENT application's router.
    pub internal: bool,
}

impl NavLink {
    pub fn internal(label: &str, href: &str) -> NavLink {
        NavLink { label: label.to_string(), href: href.to_string(), internal: true }
    }

    pub fn external(label: &str, href: &str) -> NavLink {
        NavLink { label: label.to_string(), href: href.to_string(), internal: false }
    }
}
```

For content-driven addresses, the current application decides with one function, and one `Go` component renders the right kind of link (the same pattern):

```rust
// In the site (served at "/"): every other application's base path is "other".
pub fn is_internal(href: &str) -> bool {
    let other = |base: &str| href == base || href.starts_with(&format!("{base}/"));
    href.starts_with('/') && !other(shared::components::addresses::PARK) && !other(shared::components::addresses::STUDIO)
}

#[component]
pub fn Go(#[props(into)] href: String, #[props(into, default)] class: String, children: Element) -> Element {
    if is_internal(&href) {
        rsx! { Link { to: href, class, {children} } }
    } else {
        rsx! { a { href: "{href}", class, {children} } }
    }
}
```

Notice the subtlety the pattern records: in a named application (`/park`) the router's addresses are relative to its base path, so its own home is `/` through `Link`, while the root site's home is `NavLink::external("...", "/")` - the same text, a different meaning. A plain anchor into another application downloads that application's main file; there is no way to share a loaded piece across applications. That is the price of the split, and the reason to keep each application's main file small. A shared navigation bar that marks the current page without knowing any application's `Route` enum is in [BLUEPRINTS-RoutingAndNavigation.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RoutingAndNavigation.md#mark-the-current-page-in-a-navigation-shared-by-several-applications); [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) covers routing inside one application.

### Sign-in and state across applications

The API and the session cookie are the same for every application, so the cookie a sign-in sets in one application is sent by the others too. What each application SHOWS about the session is its own code: after the full page load it starts from nothing and asks the backend who is signed in. No sample has sign-in and several applications at once; WorkSite, with one application, shows both halves, and they hold unchanged for several.

The backend scopes its cookies to API paths, which every application's requests share whatever page address the application is served at. From [WorkSite's `AuthCookies.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Auth/AuthCookies.cs):

```csharp
    /// <summary>The path of the access cookie.</summary>
    public const string AccessPath = "/api";

    /// <summary>The path of the refresh cookie.</summary>
    public const string RefreshPath = "/api/auth";
```

Each application's root component makes the set-up call, which carries the session refresh, and asks once who is signed in. From [WorkSite's `frontend/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
    // The platform's REST and SignalR clients, set up for this backend (its request marker and
    // session refresh are generated from it) with what WorkSite does when a session is renewed
    // or ends. On the first render, before any request.
    use_hook(|| generated::configure_platform(session::update_user, session::session_ended));
    use_hook(platform::prepare_document);
    // Ask once who is signed in; nothing else renders until the answer arrives.
    use_future(|| async { session::load().await });
```

Every application of a split site with sign-in needs this start-up question and its own session state. Keep the hubs under `/api` too (the platform's `/api/hubs`), because a browser sends a cookie only to the paths it is scoped to. A sign-out in one application does not reach another open in another tab until that one next asks the backend; WorkSite tells its open pages through a session hub. [11 - Security and sign-in](11-security-and-sign-in.md) covers sessions in full.

Any other state follows the same rule: memory does not survive the move. A static value in the frontend resets on a full page load, which is a new visit for the application being entered. State that must carry over lives on the backend, behind the shared API, or in the address.

### Sharing the generated client

Every application of the site calls the same backend. `MaterializeAsync` builds the backend and writes the client code generated from it into `src/generated/` of EVERY frontend - the same code in each. An application that does not call an endpoint leaves its function unused; the generated module allows dead code. Each application makes the one set-up call, `generated::configure_platform`, in its root component's first render. From [`frontends/admin/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/main.rs):

```rust
#[component]
fn App() -> Element {
    // The platform's REST and SignalR clients, set up for this backend, on the first render.
    use_hook(generated::configure_platform);
    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        document::Link { rel: "icon", r#type: "image/x-icon", href: FAVICON }
        Router::<Route> {}
    }
}
```

The crates are shared too. With `Applications` in use, `MaterializeAsync` writes the platform's crates ONCE, into `platform/vendor` of the FIRST application's folder, and writes into every frontend a `.cargo/config.toml` that points cargo at that one folder and switches the network off. The configuration the build writes into `frontends/admin`, adapted from [the generated file](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#share-one-vendor-folder-of-crates-between-all-frontend-applications) (build output, shown so you can read what cargo is told):

```toml
# Written by CodeBrix.WebPlatform.FrontendBuilder when the frontend is materialized.
# Build output: never edit it and do not commit it; it is rewritten from the build program's
# options (PlatformFrontendOptions.CrateMode) every time.
# ...
[source.crates-io]
replace-with = "codebrix-webplatform-crates"

[source.codebrix-webplatform-crates]
directory = "../home/platform/vendor"

[net]
offline = true

# The platform's shared crate by NAME: a path crate of the application's own that names
# codebrix-webplatform or codebrix-webplatform-types by version gets this frontend's own copy, the
# crate the frontend compiles in, so that their types are the same.
[patch.crates-io]
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
codebrix-webplatform-types = { path = "platform/codebrix-webplatform/types" }
```

Each frontend still has its own committed `Cargo.lock`, its own `target/` and its own copy of the platform's shared crate in `platform/codebrix-webplatform/`; only the vendored crates are shared. Reordering the applications moves the vendor folder to the new first one. On a fresh clone the frontends do not compile, with cargo or dx, until `generate` (or a build) has written `src/generated/`, `platform/` and `.cargo/`; after that, plain `cargo check --target wasm32-unknown-unknown --offline` works in each frontend folder. [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) covers the generated client itself.

### A shared Rust crate of components

ApplicationSplitter's three applications share no code of their own by design. When your applications DO share code - components, a palette, geometry, drawings - copying it into each frontend drifts. Keep it in a local path crate of your own beside the frontends, which each names in its `Cargo.toml`. The layout, from the pattern in [BLUEPRINTS-SplittingIntoSeveralApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#keep-the-code-several-frontends-share-in-a-local-path-crate):

```text
frontends/
    shared/      Cargo.toml, src/lib.rs, theme.css     the application's own crate
    site/        Cargo.toml: example-shared = { path = "../shared" }
    park/        Cargo.toml: example-shared = { path = "../shared" }
    studio/      Cargo.toml: example-shared = { path = "../shared" }
```

The shared crate's own `Cargo.toml` (the same pattern) names dioxus with only the features the shared code uses:

```toml
[package]
name = "example-shared"
version = "0.1.0"
edition = "2021"
publish = false

# A local path crate of the application's own. It is compiled inside each frontend, where the
# frontend's .cargo/config.toml points cargo at the vendored crates; its dependencies are named
# as the frontends name them, at the platform's versions.

[lib]
path = "src/lib.rs"

[dependencies]
dioxus = { version = "...", default-features = false, features = ["minimal", "router"] }
web-sys = { version = "...", features = ["Document", "Element", "Window"] }

[dev-dependencies]
serde_json = "1"
```

At the crate root each frontend brings it in under one short name, so every module reads `crate::shared::...`:

```rust
// frontends/park/src/main.rs
mod layout;
mod pages;
mod routes;

use dioxus::prelude::*;
// The application's shared path crate, under the name its paths use: crate::shared::...
use example_shared as shared;
```

The build program does nothing special for it: nothing is copied, and the shared folder is not one of the applications. Cargo compiles it inside each frontend, against that frontend's vendored crates. That has a consequence for size that matters more than any other in Part one: **whatever the shared crate depends on, every application compiles in.** A heavy dependency there would undo the split.

What may live in the shared crate:

- Pure data and maths: a palette, geometry, timing.
- Drawings built as data.
- Dioxus components that use only `dioxus` and the web-sys features the crate names itself.

What stays out: code that needs a crate only one frontend carries - a GPU library, the generated client. Anything that draws with WebGPU stays in the frontend that loads it lazily.

A shared component that needs something only some applications have takes it as a prop. The pattern for a timer, from [BLUEPRINTS-SplittingIntoSeveralApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#hand-the-platforms-timer-into-a-shared-component-instead-of-naming-the-platform-crate), wraps a function pointer so the shared crate names no platform crate:

```rust
// shared/src/components/slideshow.rs
use std::future::Future;
use std::pin::Pin;

use dioxus::prelude::*;

/// The timer the component waits with: a function that resolves after so many milliseconds
/// (the frontend passes `Sleep(|ms| Box::pin(codebrix_webplatform::browser::sleep_ms(ms)))`).
/// Two are always equal: it is one timer.
#[derive(Clone, Copy)]
pub struct Sleep(pub fn(i32) -> Pin<Box<dyn Future<Output = ()>>>);

impl PartialEq for Sleep {
    fn eq(&self, _other: &Sleep) -> bool {
        true
    }
}
```

Each frontend passes `Sleep(|ms| Box::pin(codebrix_webplatform::browser::sleep_ms(ms)))`. A non-capturing closure coerces to the `fn` pointer type; a capturing one does not compile, which is the point - the timer has no state. The alternative [the AGENT-README](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt) documents, under SHARING RUST CODE BETWEEN FRONTENDS, is to name the platform's crate in the shared crate BY NAME, never by path:

```toml
        # shared/Cargo.toml
        [dependencies]
        codebrix-webplatform = "*"
```

The cargo configuration each frontend gets patches that name to the frontend's own copy, so the build holds one such crate and its types are the same in the path crate and in the frontend. The platform's crate is in every frontend anyway, so naming it costs nothing extra. Pass a function when the shared crate needs one call; name the crate when it needs its types.

The shared crate can also give every application the same frame. Each application keeps its own short layout - the layout is part of the application's main file and is never split - built from shared parts. The pattern from [BLUEPRINTS-SplittingIntoSeveralApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#frame-every-applications-pages-with-the-shared-bar-loading-mark-and-footer):

```rust
#[component]
pub fn StudioLayout() -> Element {
    use_hook(prepare_document);
    let route: Route = use_route();
    let current = route.to_string();
    rsx! {
        div { class: "flex min-h-dvh flex-col",
            NavBar { home: NavLink::external("Home", "/"), links: links(), tone: Tone::Dark, current }
            main { id: "content", class: "flex-1",
                SuspenseBoundary {
                    fallback: |_| rsx! { LoadingMark { class: "min-h-[60vh] text-accent-soft" } },
                    Outlet::<Route> {}
                }
            }
            Footer {}
        }
    }
}
```

Notice the home link: external in a named application (it leads to the root application's `/`), internal in the root application itself. With code splitting, shared-crate code that several pieces use goes once into a shared chunk like any other shared code. Unit tests in the shared crate run natively; `cargo` run in the shared folder alone has no vendored configuration, so check it through a frontend.

### Shared styles and fonts

Each frontend has its own Tailwind input and its own generated stylesheet, holding only the classes that frontend uses. To make several applications look like one site, write the theme tokens once, in `frontends/shared/theme.css`, and import it - never copy it - into every frontend's `tailwind.css`. A pattern from [BLUEPRINTS-StylingAndTheming.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md#import-one-theme-file-into-every-frontends-tailwind-input):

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

The `@source` line for the shared crate is not optional. The shared folder is outside the frontend folder, so Tailwind would not find the shared components' class names without it, and a component whose classes Tailwind never sees renders unstyled in that frontend only.

Fonts are the other shared download. If each of three applications carried its own copy, a visitor moving between them would download the fonts three times, under three addresses. In the pattern, only the root application holds the font files, as a FOLDER asset that keeps its file names and is served without a hash at the fixed address `/assets/fonts/`; the shared stylesheet's `@font-face` rules name those fixed URLs, so every application's stylesheet points at the one copy. The root application's `main.rs`, from the pattern in [BLUEPRINTS-SplittingIntoSeveralApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#serve-one-copy-of-the-fonts-for-every-application):

```rust
// The root application's main.rs.
const FONTS: Asset = asset!("/assets/fonts", AssetOptions::folder());

#[component]
fn App() -> Element {
    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        // Fonts are fetched in CORS mode, hence crossorigin.
        document::Link { rel: "preload", href: format!("{FONTS}/display/Display.ttf"), r#as: "font", r#type: "font/ttf", crossorigin: "anonymous" }
        document::Link { rel: "preload", href: format!("{FONTS}/text/Text.ttf"), r#as: "font", r#type: "font/ttf", crossorigin: "anonymous" }
        Router::<Route> {}
    }
}
```

A named application preloads the same faces by their literal address:

```rust
// A named application's main.rs: the root application's copy, by its fixed address.
document::Link { rel: "preload", href: "/assets/fonts/display/Display.ttf", r#as: "font", r#type: "font/ttf", crossorigin: "anonymous" }
document::Link { rel: "preload", href: "/assets/fonts/text/Text.ttf", r#as: "font", r#type: "font/ttf", crossorigin: "anonymous" }
```

And the shared theme names the same address:

```css
/* The shared theme every application's tailwind.css imports. */
@font-face {
  font-family: "Display";
  src: url("/assets/fonts/display/Display.ttf") format("truetype");
  font-display: swap;
}
```

Preload only the faces the first paint uses; the others arrive when CSS asks for them. Static-file serving gives the folder entity-tag and last-modified caching and the build's Brotli copies with no backend code. The fonts are the application's own: an application may supply and use its own fonts, and keeps each font's license file beside it. [09 - Components, forms and styling](09-components-forms-and-styling.md) covers the theme and fonts in depth.

### Building or serving one application alone

A full build of three applications takes a while. While you work on one, rebuild only that one and leave the others' built output where it is. `PlatformFrontend.BuildAsync(configuration, backendDirectory, token)` builds every application; `BuildAsync(name, configuration, backendDirectory, token)` builds one (`app`, null or `""` for the root application) and replaces only its part of `frontend-built/`. From [ApplicationSplitter's build program](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs):

```csharp
    private static async Task BuildAsync(PlatformFrontend frontend, string root, string name, FrontendConfiguration configuration, CancellationToken cancellationToken)
    {
        await frontend.MaterializeAsync(cancellationToken);
        var backendDirectory = Path.GetDirectoryName(BackendProject(root));
        var built = name == null
            ? await frontend.BuildAsync(configuration, backendDirectory, cancellationToken)
            : await frontend.BuildAsync(name, configuration, backendDirectory, cancellationToken);
        // After EVERY build: a full build (and one of the root application) removes the files it
        // did not write itself. WriteBuiltFile gives it compressed copies, as the build gives its own.
        frontend.WriteBuiltFile(backendDirectory, "THIRD-PARTY-NOTICES.txt", PlatformCrates.ReadNotices(), configuration, cancellationToken);
        foreach (var application in built.Applications)
        {
            Console.WriteLine($"  {application.ApplicationName,-6} {application.BuiltFileCount,3} files in {application.BuiltApplicationDirectory}"
                + (application.WasmSplit ? " (bundle splitting)" : string.Empty));
        }
    }

    /// <summary>The application name after the command, if there is one (options start with '-').</summary>
    private static string Name(string[] args) => args.Skip(1).FirstOrDefault(a => !a.StartsWith('-'));
```

The sample's commands, run from `samples/ApplicationSplitter`:

```bash
dotnet run --project build/ApplicationSplitter.BuildFrontend -- check
dotnet run --project build/ApplicationSplitter.BuildFrontend -- generate
dotnet run --project build/ApplicationSplitter.BuildFrontend -- build [name]
dotnet run --project build/ApplicationSplitter.BuildFrontend -- run
dotnet run --project build/ApplicationSplitter.BuildFrontend -- serve [name]
```

What to remember when you build one application:

- `MaterializeAsync` comes first: neither `BuildAsync` nor `ServeAsync` runs it by itself.
- Building one application writes the manifest for ALL registered applications; another application's missing output is not an error at build time, and the backend reports what it finds.
- A file the build program writes into `frontend-built/` itself, such as the notices, is removed by a full build and by a build of the root application: write it after every build.
- In the shared-fonts pattern the fonts exist only once the root application is built: a build of one named application alone, served on its own, finds no fonts.

`serve [name]` runs `dx serve` with hot reload for ONE application - no name for the root application - at `http://localhost:8080`, below its base path. The frontend's API calls need the backend running. ApplicationSplitter gives `sales` a development proxy in its `Dioxus.toml`, as [its maintainer file](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/MAINTAINER-README.txt) shows, so that under `serve sales` dx passes every request below `/api` to the backend at the port `run` uses:

```toml
    [[web.proxy]]
    backend = "http://localhost:5210/api"
```

Start the backend in Development in a second terminal for that. Through the proxy the browser's Origin is the dx server's, which the backend's hub check refuses unless it is listed; the sample lists it in `PlatformBackendOptions.AdditionalHubOrigins` in Development only. [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) covers the build program's commands in full.

### Testing a several-application site

Three kinds of check keep a several-application site honest.

**A test that keeps engine packages out of the backend.** The engine add-ins ship as NuGet packages that the build program references for their crate bundles. Only the frontends draw with them; the backend serves model files as files. A pattern from [BLUEPRINTS-SplittingIntoSeveralApplications.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-SplittingIntoSeveralApplications.md#keep-the-engine-packages-out-of-the-backend-with-a-test) walks the `backend/` and `tests/` folders and refuses any project reference or `using` line that names the engine packages' namespace:

```csharp
public class NoEngineInTheBackendTests
{
    private static readonly Regex Engine = new Regex(@"CodeBrix\.WebPlatform\.WebGpu", RegexOptions.CultureInvariant);

    [Fact]
    public void No_backend_or_test_project_references_an_engine_package()
    {
        //Arrange
        var offenders = new List<string>();

        //Act
        foreach (var file in Files("*.csproj"))
        {
            var references = File.ReadAllLines(file).Where(l => l.Contains("<PackageReference", StringComparison.Ordinal) || l.Contains("<ProjectReference", StringComparison.Ordinal));
            if (Engine.IsMatch(string.Join("\n", references))) offenders.Add(file);
        }

        //Assert
        offenders.Should().BeEmpty("the backend serves model files and needs no engine code");
    }

    private static IEnumerable<string> Files(string pattern)
    {
        foreach (var top in new[] { "backend", "tests" })
        {
            foreach (var file in Directory.EnumerateFiles(ApplicationFolder.Path(top), pattern, SearchOption.AllDirectories))
            {
                var separator = Path.DirectorySeparatorChar.ToString();
                if (file.Contains(separator + "bin" + separator, StringComparison.Ordinal) || file.Contains(separator + "obj" + separator, StringComparison.Ordinal)) continue;
                yield return file;
            }
        }
    }
}
```

The build program, which is the one project that must reference the engine packages, lives under `build/` and is not walked. `ApplicationFolder.Path` is a small helper of the test project that finds the solution file above the test's own folder; the full pattern also checks `using` lines and skips its own file.

**Download budgets per application**, in [Part three](#download-budgets-in-a-test), fail the build's tests when an application's main file or largest piece grows past a budget you chose.

**A browser checklist.** ApplicationSplitter has no test projects; what it proves is checked by building it and looking at it in a browser. Its maintainer file lists what to check after `run`, and it is a good model for any several-application site:

- Each application loads at its address (`/`, `/sales`, `/admin`) with its own pages, and a deep link typed directly loads that page.
- The links between applications load the other application.
- REST calls work from every application, and the POST carries the `X-Requested-With` marker.
- The console shows no errors and no Content-Security-Policy violations, in every application.
- In the split application the network log shows the main `.wasm`, the shared chunks a piece uses and that piece only; in the unsplit application there is one `.wasm` and no pieces.
- `/codebrix-frontends.toml` and `/.gitignore` answer 404, and an unknown `/api` address answers 404 with the platform's problem body.
- A published backend, started from its publish folder, serves every application as `run` does.

The sample drives that checklist by hand; [CodeBrix.WebPlatform.PlayTest](playtest/README.md) turns the same checks into browser tests written in C# with xUnit. [12 - Testing your web application](12-testing-your-web-application.md) covers both, and [BLUEPRINTS-Testing-BuildProgramAndFrontend.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md#check-a-several-application-site-in-a-browser) has the full checklist.

### Caching across applications

Every `.wasm`, `.js` and `.css` file of a Release build carries a hash of its content in its name (`name-dxh<hash>.ext`), so the backend serves it as immutable; each `index.html` is served `no-cache`, so the browser asks each time and gets the new names after a new build. Separate applications make this work in your favor:

- Each application is built, cached and replaced on its own. A build of `admin` leaves the hashed files of `home` and `sales` untouched, so a returning visitor to those applications downloads nothing new.
- An unchanged application built again IN THE SAME FOLDER gets the same file names and the same bytes, split or not.
- A build of the same source in another folder gives other names, because the compiled code carries the absolute paths of the frontend's folder and its crates. Build a deployed site in one fixed folder.
- One copy of the fonts at a fixed address is cached once for every application.

A first visit to each application still downloads that application's main file; nothing loaded in one application is reused by another. [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) covers the cache headers, compression and reproducible builds.

## Part two - code splitting and lazy loading inside one application

Bundle splitting (lazy loading) cuts an application's WebAssembly into a main file and PIECES that the browser downloads when they are first needed, so a visitor does not download the code of pages they never open. It is dx's `--wasm-split`, which dx itself calls experimental, and it is decided per frontend application.

### How code splitting works

With splitting on, every route of the application's `Routable` enum becomes a piece of its own, loaded when the route is first shown. Code and data that several pieces use, and that the main file does not hold, go once into a SHARED CHUNK, which the browser fetches once per page load before the first piece that needs it.

```mermaid
flowchart TB
    Main[Main file: App, the layout, the set-up call] --> Chunk[Shared chunks: code several pieces use]
    Chunk --> Route1[Route piece: Overview]
    Chunk --> Route2[Route piece: Orders]
    Route2 --> Hand[Hand-split piece: order details]
    Main --> Route3[Route piece: Diagnostics]
```

What a visitor's browser fetches:

| Visit | Downloads |
| --- | --- |
| The first page | The main file, the shared chunks its piece uses, and its own piece |
| A page opened later | Its own piece, and only the chunks not fetched yet |
| A second visit to a page | Nothing |
| A deep link | The main file, the chunks of the page it opens, and its piece |
| A part split by hand | Its piece, the first time it is used |

dx names the files after what they hold, and adds its content hash (`-dxh<hash>`) to every name:

| File | Holds |
| --- | --- |
| The main `.wasm` | `App`, the layout and everything they reach |
| `module_<n>_route<Name>...wasm` | One route's page and what only it uses |
| `module_<n>_<piece>...wasm` | A hand-split piece, named from its `extern` or `#[wasm_split]` name (`module_<n>_forecast`) |
| `module_<n>_lazy_<Component>...wasm` | The lazy components' piece, followed by the component's name |
| `chunk_<n>_split...wasm` | A shared chunk; `chunk_0_split...wasm` is the common chunk |
| `__wasm_split...js` | The loader of the pieces, a generated JavaScript file beside the main script |

The loader script is toolchain glue like the rest of the generated JavaScript; your application writes none. The pieces are fetched from `/<base path>/assets/...`, so splitting works for a named application as well as for the one at the site root. The Content-Security-Policy is unchanged: the pieces are WebAssembly from the same site, compiled under the `'wasm-unsafe-eval'` the site needs anyway.

### Turning it on

Switching it on takes two things, and both are needed: the frontend's `Cargo.toml` turns on the `wasm-split` feature of dioxus, and the build program sets `WasmSplit = true` for that application. The `sales` dependencies, adapted from [`frontends/sales/Cargo.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#switch-bundle-splitting-on-for-one-frontend-application) (the version elided):

```toml
[dependencies]
# The platform's shared crate (the one set-up call, REST transport, SignalR client), written
# into `platform/` by the build program; the generated client code (src/generated) uses it.
codebrix-webplatform = { path = "platform/codebrix-webplatform" }
dioxus = { version = "...", default-features = false, features = ["minimal", "web", "router", "document", "mounted", "asset", "wasm-split"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
web-sys = { version = "0.3", features = ["Document", "Element", "HtmlElement", "Location", "Performance", "Window"] }
```

And the two lines of the build program, from [ApplicationSplitter's build program](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/build/ApplicationSplitter.BuildFrontend/Program.cs):

```csharp
        options.Applications.Add(new FrontendApplicationOptions { Name = "sales", FrontendDirectory = Path.Combine(root, "frontends", "sales"), WasmSplit = true });
        options.Applications.Add(new FrontendApplicationOptions { Name = "admin", FrontendDirectory = Path.Combine(root, "frontends", "admin"), WasmSplit = false });
```

A build program with one application sets the option on the options themselves, `options.WasmSplit = true`. The build then runs dx with `--wasm-split`. The router needs dioxus's `router` feature for per-route pieces; a frontend without a router - the game samples, for example - has no route pieces to gain, and only the hand forms would apply.

An application that is not split must NOT turn the feature on. [ApplicationSplitter's maintainer file](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/MAINTAINER-README.txt) states it as a rule:

```text
  - PLATFORM CRATES ONLY (CrateMode.PlatformCratesOnly, offline), and no
    crate beyond those each Cargo.toml names. Only sales switches on the
    wasm-split feature of dioxus; home and admin must not.
```

Each crate's `Cargo.toml` must agree with what its build program says about it. The unsplit `admin` layout also has no `SuspenseBoundary` around its outlet and its routes module needs no lint allowance: both belong to the split application only.

What changes in the build when an application is split:

- A split build ALWAYS runs `wasm-opt`, on the main file and every piece, in a Debug build too. `Shrink` is ignored for it, a `wasm-opt` must be available, and `FrontendBuildResult.Shrunk` is true.
- dx switches on link-time optimization and debug information for the compile by itself; the shipped files carry no debug or name sections.
- A split build fails when the dx program does not report its shared chunks: the FrontendBuilder package and the host-tools package of the machine ship together, at the same version.

### A piece per route

With the feature on, the router macro wraps EVERY route of the `Routable` enum in a lazy loader: the page's component and everything only it uses becomes a piece. The layout is never split. The macro generates a function and a loader per route named in camel case, which the compiler reports as `non_snake_case` once per route; an `allow` on the enum does not reach them, so the enum lives in a module of its own that allows the lint for the whole module. From [`frontends/sales/src/routes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/routes.rs):

```rust
//! Every page of the sales application, all inside the one layout (`SalesShell`).
//!
//! THE BUNDLE SPLITTING. dioxus's `wasm-split` feature is on (Cargo.toml) and the build runs
//! `dx build --wasm-split`, so the router macro wraps EVERY route below in a lazy loader: the
//! page's component, and everything only it uses, becomes a piece of WebAssembly of its own
//! (`module_*.wasm`) that the browser downloads when the route is first shown. The layout is not
//! split: it stays on screen, and its `SuspenseBoundary` shows a loading panel while a piece
//! arrives. A second visit to a page needs no download.
//!
//! For each split route the router macro generates a function and a loader static named after
//! the route's variant in camel case (for example `routeOverview...`), which the compiler
//! reports as `non_snake_case`, once per route. The names are the macro's, not ours, and the
//! derive's output is a separate item that an `allow` on the enum does not reach, so the lint is
//! allowed for this module, which holds the enum and nothing else.
#![allow(non_snake_case)]

use dioxus::prelude::*;

use crate::layout::SalesShell;
use crate::pages::customers::Customers;
use crate::pages::diagnostics::Diagnostics;
use crate::pages::live::Live;
use crate::pages::new_quote::NewQuote;
use crate::pages::not_found::{NotFound, UnknownPath};
use crate::pages::orders::Orders;
use crate::pages::overview::Overview;
use crate::pages::reports::Reports;

/// The pages, in the order of the navigation.
#[derive(Clone, Debug, PartialEq, Routable)]
#[rustfmt::skip]
pub enum Route {
    #[layout(SalesShell)]
        #[route("/")]
        Overview {},
        #[route("/orders?:query")]
        Orders { query: String },
        #[route("/customers")]
        Customers {},
        #[route("/quotes/new")]
        NewQuote {},
        #[route("/reports")]
        Reports {},
        #[route("/live")]
        Live {},
        #[route("/diagnostics")]
        Diagnostics {},
        #[route("/:..segments")]
        NotFound { segments: UnknownPath },
}
```

Nothing else is needed to make a page its own download. That makes a route the cheapest place for a rarely visited page - a diagnostics page, an about page, settings, the not-found page: nobody downloads it until it is opened, and a deep link to it still works. The sales Diagnostics page says so in its module comment and keeps its own probes there because they belong in a piece.

Two shapes for a set of similar items decide what each page downloads:

| Shape | Each page downloads | Right when |
| --- | --- | --- |
| One route per item (`/ride/first`, `/ride/second`) | Its own small piece; the template and the engine behind it stay shared | The set is fixed and each page carries code of its own; write each route's component as a one-line call of a shared page template |
| One parametrised route (`/film/:id`) plus a hand-made loader per item | One piece for the page code; each item's own code is a lazily loaded piece chosen by id at run time | The pages are the same code and only the item's content code differs |
| One parametrised route without per-item loaders | One piece holding every item's code | Rarely; a page that should be its own download needs its own route |

When every item page is the same template and the differences are data from the backend, a route per item buys nothing but readable addresses. PlotterDemo serves its gallery pages from one route (`/gallery/<slug>`) and a registry, which would be one piece in a split build. Each extra route is one more request on its first visit, a small one.

### What must stay in the main file

The router never splits a layout, and `App` is not a route: both are in the main file, with everything they use. Everything the layout reaches is downloaded by EVERY visit. The sales application puts there exactly what every page needs at once - the set-up call, the self-check that must run before any piece arrives, the header with its search and its live clock, and the `SuspenseBoundary` that shows the loading panel. From [`frontends/sales/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/main.rs):

```rust
#[component]
fn App() -> Element {
    // The platform's REST and SignalR clients, set up for this backend, on the first render.
    use_hook(generated::configure_platform);
    // The formatting self-check, run once before any piece of the application is downloaded.
    use_hook(|| selfcheck::at_start().len());
    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        document::Link { rel: "icon", r#type: "image/x-icon", href: FAVICON }
        Router::<Route> {}
    }
}
```

Each component the layout uses says in its module comment that it is part of the main file. From [`frontends/sales/src/components/search.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/search.rs):

```rust
//! The order search in the header: type a customer's name and press Enter to open the orders
//! page filtered by it (the text travels in the address, `/sales/orders?query=...`).
//!
//! It is part of the layout, so of the main WebAssembly file, and is on every page.
```

The rules for the main file:

- **Keep the layout light.** Do not let it reach page-only code; a component the layout renders conditionally is still the layout's code.
- **The set-up call belongs in `App`.** `generated::configure_platform` must run before any REST or hub call; in `App` it has run before any page's piece can make a call.
- **Shared clients are already paid for.** The Live page is a piece of its own, but the generated hub client it uses is already in the main file, because the header's clock pill uses it.
- **Checks of the split build itself run in the main file** (see [What breaks when an application is split](#what-breaks-when-an-application-is-split)).
- **Say which modules are in the main file**, as these module comments do. It keeps the next reader from moving a heavy import into the layout.

> [!IMPORTANT]
> An engine made in `App` or used by the layout is part of the main file; a route or a hand split cannot take it out. Several samples make their one engine in `App` for every page to share - AudioDemo makes its audio engine there, GameEngineDemo one audio engine for the page, SoundAndPicture one audio engine except when the start page is the graphics-only page. Splitting those applications would keep the engine in the main file unless that changed. To split an engine out, it has to be made by the pages, or the split function, that use it.

What keeps an engine in the main file, from [AudioDemo's `main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.Audio/blob/main/samples/AudioDemo/frontend/src/main.rs):

```rust
#[component]
fn App() -> Element {
    // The platform's REST client, set up for this backend, on the first render.
    use_hook(generated::configure_platform);
    let made = use_hook(|| AudioEngine::new(engine_options()).map_err(|e| e.to_string()));
```

That is the right shape for an application whose every page plays sound, and AudioDemo is built unsplit. It is the wrong shape for an application where one page of many plays sound.

### Splitting by hand: three forms

A rarely used PART of a busy page cannot be a route. Split it by hand with one of the three lower-level forms in `dioxus::wasm_split`. ApplicationSplitter's `sales` uses each of them once:

| Form | What it splits | How the page waits | In the sample |
| --- | --- | --- | --- |
| `wasm_split::lazy_loader!` and a `LazyLoader` static | A function of exactly one argument, and everything only it uses | `load().await` in a `use_resource`, then `call(arg)` | The order details panel, piece `order_details` |
| `#[wasm_split::wasm_split(<piece>)]` | An `async` function's body | The first call awaits the download, then runs | The revenue forecast, piece `forecast` |
| `#[component(lazy)]` | A component's body | The component suspends until its piece arrives | The account insights card, piece `lazy` |

In a build without splitting these are ordinary code that is already loaded, so the same frontend works split and unsplit.

### A panel behind a LazyLoader

A static made with `wasm_split::lazy_loader!(extern "<piece>" fn f(arg: A) -> R)` stands for the function `f`; in a split build `f` and everything only it uses go into the piece named in the `extern`. A slot component awaits `LOADER.load()` in a `use_resource`, shows a loading state until then, and calls `LOADER.call(arg)`. From [`frontends/sales/src/lazy/order_details.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/lazy/order_details.rs):

```rust
/// The lazily loaded panel function. `extern "order_details"` names the piece it goes into.
static ORDER_DETAILS: wasm_split::LazyLoader<Order, Element> =
    wasm_split::lazy_loader!(extern "order_details" fn order_details_panel(order: Order) -> Element);

/// Where the panel goes: a loading state until the piece has arrived, then the panel itself.
#[component]
pub fn OrderDetailsSlot(order: Order) -> Element {
    // `load()` downloads the piece the first time and is ready at once after that.
    let loaded = use_resource(|| async { ORDER_DETAILS.load().await });
    match loaded() {
        None => rsx! {
            div { id: "details-loading", class: "{CARD} flex items-center gap-3 px-6 py-10 text-sm text-gray-700", role: "status",
                Spinner { class: "size-5 text-emerald-700" }
                "Downloading the details panel\u{2026}"
            }
        },
        Some(true) => match ORDER_DETAILS.call(order) {
            Ok(panel) => panel,
            Err(e) => rsx! { LoadFailed { message: e.to_string() } },
        },
        Some(false) => rsx! { LoadFailed { message: "The details panel could not be downloaded." } },
    }
}
```

The function the loader stands for only hands over to a component, so that the component's hooks belong to a scope of their own (the same file):

```rust
/// The function the loader stands for. It only hands over to the component, so that the
/// component's hooks belong to a scope of their own.
fn order_details_panel(order: Order) -> Element {
    rsx! { OrderDetails { order } }
}
```

The Orders page renders `OrderDetailsSlot { key: "{order.number}", order }`, keyed by the order so a new order gets a fresh slot. Three rules to keep:

- `lazy_loader!` takes a function of EXACTLY ONE argument: pass several values as a tuple or a struct, and none as `()`. A function of no argument, or of two or more, does not compile.
- The macro names `wasm_split` by that path. A module with `use dioxus::prelude::*;` has it; a module without it needs `use dioxus::wasm_split;`, or it fails with "cannot find module or crate `wasm_split`".
- The download starts when `load()` is first AWAITED. `call()` before the piece has arrived answers `Err(FailedToLoad)`, which is why the slot calls it only after `load()` has answered.

The `Some(false)` and `Err` arms look like failure handling, but they do not run when the download fails - see [When a piece fails to download](#when-a-piece-fails-to-download). A lazy loader inside a lazily loaded piece works: dx cuts it into a piece of its own.

### A heavy calculation behind #[wasm_split]

`#[wasm_split::wasm_split(<piece>)]` on an `async` function turns it into a small stub; the body and everything only it uses go into the named piece, downloaded on the first call. Because the attribute drops the function's `pub` in the WebAssembly build, the split function stays private and a public `async` function beside it calls it. From [`frontends/sales/src/lazy/forecast.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/lazy/forecast.rs):

```rust
/// Simulates `runs` possible next years from the last twelve months and summarises them. The
/// first call downloads the `forecast` piece.
pub async fn forecast(runs: u32, seed: u64) -> Forecast {
    run_forecast(runs, seed).await
}

/// The split function itself. (The attribute drops a function's `pub` in the WebAssembly build,
/// so the page calls the public `forecast` above, which stays in the page's own code.)
#[wasm_split::wasm_split(forecast)]
async fn run_forecast(runs: u32, seed: u64) -> Forecast {
    simulate(runs, seed)
}
```

The module imports the macro by path, `use dioxus::wasm_split;`, since it has no prelude import. The caller awaits `forecast` like any async function; the first call waits longer. `#[wasm_split]` takes async functions only. Code reached through ONE lazily loaded piece is not shared, so it stays in that piece and nobody else downloads it - the reason to keep a large dependency behind a single split function.

### A card as a lazy component

`#[component(lazy)]` moves the component's body into a piece. The component suspends until the piece has arrived, so the page wraps it in a `SuspenseBoundary` of its own with a small fallback: only that card waits, not the page. From [`frontends/sales/src/pages/customers.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/customers.rs):

```rust
                            if show_insights() {
                                // A boundary of its own: only this card waits for the piece.
                                SuspenseBoundary {
                                    fallback: |_| rsx! {
                                        div { class: "flex items-center gap-3 px-6 py-8 text-sm text-gray-700", role: "status",
                                            Spinner { class: "size-5 text-emerald-700" }
                                            "Downloading the insights\u{2026}"
                                        }
                                    },
                                    AccountInsights { customers: everyone }
                                }
                            }
```

The component itself is declared `#[component(lazy)] pub fn AccountInsights(customers: Vec<Customer>) -> Element` in [`lazy/insights.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/lazy/insights.rs). Every lazy component of an application shares the one piece called `lazy`, so the first lazy component shown brings the code of every other lazy component with it. Use this form for one card, or for a few small cards that are usually opened together; use a `LazyLoader` for a part that must be a download of its own.

### Grouping the hand-split code

A split application mixes the router's automatic pieces with a few parts split by hand. A reader should find every hand-made split point, and the form each uses, in one place. From [`frontends/sales/src/lazy/mod.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/lazy/mod.rs):

```rust
//! The code split off BY HAND, beside the per-route pieces the router makes. Each of the three
//! lower-level ways Dioxus offers is used once, in a module of its own:
//!
//! - `order_details`: `wasm_split::lazy_loader!` and a `LazyLoader` static, for a panel loaded
//!   on demand (`.load().await`, then `.call(..)`);
//! - `forecast`: `#[wasm_split(forecast)]` on an async function whose code is its own piece,
//!   downloaded the first time the function is called;
//! - `insights`: `#[component(lazy)]`, a component whose body is its own piece and which
//!   suspends until that piece has arrived.
//!
//! In a build without bundle splitting these are ordinary code (the loaders are already loaded).

pub mod forecast;
pub mod insights;
pub mod order_details;
```

Pages import from `crate::lazy::...`, so a search for `crate::lazy` finds every page that reaches a split point.

### Where shared code lands

Nothing in the source decides where a constant or a helper lands; it follows from which pieces reach it. A route piece holds the page's component and everything only it uses. Code and data that several pieces use, and that the main file does not hold, go once into a shared chunk. Code the layout or `App` uses is in the main file and is never moved to a chunk.

The sales application keeps its made-up figures in one module, [`src/data.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/data.rs). Its product catalog is used by three pieces - the overview page, the new-quote page and the hand-split order details panel - and its twelve months of revenue by the overview page and the `forecast` piece. Both therefore travel in shared chunks, fetched once before the first piece that needs them.

The shared code is grouped by the exact set of pieces that use it. A group of at least `SharedChunkThreshold` bytes becomes a chunk of its own, which only those pieces fetch; a smaller group goes into the chunk of a larger group that all of its pieces use too, or else into the common chunk, `chunk_0_split...wasm`, which every piece that uses any of it fetches. There are at most `SharedChunkLimit` chunks. Both are options of `PlatformFrontendOptions` and of each `FrontendApplicationOptions` - the application's value, else the options', else the default. Adapted from [the AGENT-README](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#tune-the-shared-chunks-when-a-first-visit-downloads-too-much):

```text
    options.Applications.Add(new FrontendApplicationOptions
        { Name = "sales", FrontendDirectory = "frontends/sales",
          WasmSplit = true,
          SharedChunkThreshold = ...,         // bytes; default
                                              // DefaultSharedChunkThreshold
          SharedChunkLimit = ... });          // default
                                              // DefaultSharedChunkLimit
```

How the two options move what a first page downloads:

- `SharedChunkLimit = 1` gives ONE chunk with all the shared code: every first page then also downloads what any two pieces share.
- A lower threshold gives first pages less to download and makes more, smaller files. Each extra chunk is one more request and costs a little compression, so a page that needs several chunks can download slightly more than with one.
- The threshold counts code and data BEFORE optimization; compare chunk sizes in the size report with that in mind before you tune it.
- Large code that only SOME pages need - a crate bundle's engine, for example - stays out of the other pages' downloads when its group is above the threshold.

No sample sets these options; ApplicationSplitter uses the defaults. How many chunks a build makes depends on the platform version and the threshold, so read the build's report rather than counting files once and relying on it.

### What belongs behind a split point

The AGENT-README's rule for engines, from [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt), CODE SPLITTING:

```text
  * Large code that only SOME pages need - a crate bundle's engine, for
    example - stays out of the other pages' downloads when its group is
    above the threshold. Keeping it behind ONE lazily loaded piece of its
    own (one #[wasm_split] function or one lazy_loader!) that those pages
    call still helps: code reached through a single piece is not shared,
    so it stays in that piece and nobody else downloads it.
```

Applied to the kinds of code an application carries:

| Code | Where it belongs | Why and how |
| --- | --- | --- |
| A GPU engine (wgpu, the WebGpu add-in's crates, the Graphics or Animation crate, your scene code) | Behind ONE lazy loader, in one door module | It is by far the largest part of an application that draws; ask whether the browser has WebGPU before downloading it |
| The audio engine | Made by the pages, or the split function, that play sound; behind one loader when only some pages play | An engine made in `App` stays in the main file |
| A game | Its own application, or one piece behind a loader on the page that hosts it | A game page needs the whole engine; splitting the game itself gains little |
| A chart library (the Plotter) | Behind the split point as a whole: the plots, not single charts | Every plot has text, and text brings the Animation crate's text engine |
| A rarely visited page | A route of its own | Nobody downloads it until it is opened |
| A large table of data used by one page | That page's module, so it travels in that page's piece | Data several pieces use goes to a shared chunk; data the layout uses is in the main file |
| A large table page (many rows, filters) | Its own route | Its rendering code is then that route's piece |
| A part few visitors open on a busy page | A `LazyLoader` or a lazy component | It cannot be a route |
| The layout, `App`, the set-up call, anything live on every page | The main file | Every page needs it at once |

An add-in's crates come into the frontend through the build program's crate-bundle registration - `GameEngineCrates.Register()`, `AudioCrates.Register()`, `PlotterCrates.Register()`, `GraphicsCrates.Register()` in the samples. Registration only makes them available; your code's use puts them in a file. The add-in pages - [WebGpu](add-ins/WebGpu.md), [Graphics3D](add-ins/Graphics3D.md), [Animation](add-ins/Animation.md), [GameEngine](add-ins/GameEngine.md), [Audio](add-ins/Audio.md) and [Plotter](add-ins/Plotter.md) - cover each engine, and [15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) covers combining them.

### The door module: keeping an engine out of the first download

The most useful single technique in this chapter is a DOOR module: one module that holds the only reference to the engine. Everything that uses the engine is reachable only from the function its loader stands for, so dx cuts the engine into ONE lazily loaded piece, downloaded once with the first page that needs it. The page code that decides what to show never names an engine type; it hands the door plain values and signals.

The pattern, from [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#put-the-whole-gpu-player-behind-one-lazy-loader), is a frontend whose pages are mostly text and pictures, where one kind of page plays an animation through WebGPU:

```rust
//! The loader of the engine piece. Everything that uses WebGPU is reachable only
//! from the function the loader below stands for, so dx cuts it into ONE
//! lazily loaded piece ("player_engine"). The page hands the engine plain
//! values and two signals; it never names an engine type.

use dioxus::prelude::*;

use crate::variant::Variant;

/// One item on its page.
#[derive(Clone, PartialEq)]
pub struct PlayRequest {
    /// The item (its address segment).
    pub item: String,
    /// The player's words.
    pub words: PlayerWords,
    /// The canvas's description for assistive technology.
    pub label: String,
    /// The variant on screen, written by the engine.
    pub shown: Signal<Variant>,
    /// How far loading has come, written by the engine.
    pub load: Signal<LoadStage>,
}

/// The loader of the engine piece.
static ENGINE: wasm_split::LazyLoader<PlayRequest, Element> =
    wasm_split::lazy_loader!(extern "player_engine" fn engine_view(request: PlayRequest) -> Element);

/// The function the loader stands for (in the engine piece).
fn engine_view(request: PlayRequest) -> Element {
    crate::engine::show(request)
}

/// The player on its page: an empty frame of the player's shape until the
/// engine piece has arrived, then what the engine draws.
#[component]
pub fn LazyEngine(request: PlayRequest, #[props(into, default)] class: String) -> Element {
    // Start this item's own piece downloading NOW, beside the engine (see the
    // next recipe).
    {
        let item = request.item.clone();
        use_hook(move || crate::item_loaders::prefetch(item));
    }
    let loaded = use_resource(|| async { ENGINE.load().await });
    match loaded() {
        Some(true) => match ENGINE.call(request) {
            Ok(element) => element,
            Err(_) => rsx! { div { class: "{class}" } },
        },
        // Until the piece has arrived (and for good if it never downloads):
        // the empty frame of the player's shape.
        _ => rsx! { div { class: "{class}" } },
    }
}
```

A page builds the request and renders the door's component; it imports nothing from `crate::engine` (the same pattern):

```rust
LazyEngine {
    request: PlayRequest { item: item.id.clone(), words: player_words(&text), label, shown, load },
    class: "aspect-video w-full",
}
```

What makes the door work:

- **One request struct.** `lazy_loader!` takes exactly one argument, so everything the engine needs travels in `PlayRequest`: plain values for what to show, and `Signal`s the engine writes back - which version is on screen, how far loading has come - so the page can react to the engine without knowing its types.
- **No stray imports.** Keep every `use crate::engine::...` out of the page modules. One stray import of an engine type makes that code reachable from the page's piece, and dx then puts it in a shared chunk or the main file.
- **A frame of the final shape.** The empty frame must have the player's final shape (an `aspect-video w-full` box), so the page does not move when the engine arrives.
- **Shared code is still shared.** Code that both the engine piece and another piece reach - text shaping, path geometry used by scene builders and the renderer - is counted as shared and lands in a shared chunk. Check the build's size table.

The same rule covers a mostly textual site that adds a few GPU pictures - a turning 3D centerpiece, small animated ornaments. Every line that names `codebrix_webgpu`, `codebrix_webgpu_graphics` or `codebrix_webgpu_animation` lives in one module folder, `lazy/`, reached only through one `LazyLoader<GpuView, Element>`. The pattern from [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#keep-every-webgpu-crate-in-one-lazily-loaded-piece):

```rust
//! src/lazy/mod.rs - the one lazily loaded WebGPU piece.
pub mod centrepiece;
pub mod animated_drawing;
pub mod ornaments;

use dioxus::prelude::*;

/// What a page shows of the WebGPU piece (plain data and signals only).
#[derive(Clone, PartialEq)]
pub enum GpuView {
    Centrepiece { shown: Signal<bool> },
    Ornaments(Ornaments),
    AnimatedDrawing { finished: Signal<bool> },
}

static GPU: wasm_split::LazyLoader<GpuView, Element> =
    wasm_split::lazy_loader!(extern "site_gpu" fn gpu_view(view: GpuView) -> Element);

fn gpu_view(view: GpuView) -> Element {
    match view {
        GpuView::Centrepiece { shown } => rsx! { centrepiece::Centrepiece { shown } },
        GpuView::Ornaments(ornaments) => rsx! { ornaments::OrnamentStage { ornaments } },
        GpuView::AnimatedDrawing { finished } => rsx! { animated_drawing::AnimatedDrawing { finished } },
    }
}
```

The enum carries only plain data and signals, so the code outside the piece names no GPU type. Inside the piece, each component starts with the WebGpu add-in's `WebGpuBoundary`, so the GPU device is asked for only inside the piece. An application whose scene pages each show one full scene window follows the same rule with a `SceneView` enum and a waiting box of the window's height; that variation is [in the blueprint file](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#put-every-webgpu-crate-behind-one-lazy-piece-that-all-scene-pages-share).

> [!TIP]
> Guard the door from the source side too. A native test that reads the light page's source and fails if it names the engine module catches the common mistake - one stray import - cheaply (see [Guarding the split from the source side](#guarding-the-split-from-the-source-side)).

### One piece per large content item

The player is shared, but each item it plays - a film, a scene, a level - may carry a large body of its own code, its scene builder. Putting every builder into the engine piece makes the first item cost all of them. The pattern puts each item's code in a piece of its own, downloaded only for that item's page and IN PARALLEL with the engine rather than after it. From [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#give-every-item-a-lazily-loaded-piece-of-its-own-and-fetch-it-beside-the-player):

```rust
//! The loaders of the item pieces: one lazy loader per item. An item's builder
//! is reachable ONLY through its loader here, so dx cuts each into a piece of
//! its own. Keep the list in step with the catalogue's list of items that play.

use dioxus::wasm_split;

use crate::engine::scene::{BuildFilmSet, ItemScene};
use crate::engine::items::{self, first_item, second_item};

/// What an item's piece is given.
pub struct BuildOrder {
    pub film_set: BuildFilmSet,
    pub variants: usize,
}

/// What an item's piece returns.
pub type Built = Result<ItemScene, String>;

type ItemLoader = wasm_split::LazyLoader<BuildOrder, Built>;

static FIRST_ITEM: ItemLoader = wasm_split::lazy_loader!(extern "item_first" fn first_item_scene(order: BuildOrder) -> Built);
static SECOND_ITEM: ItemLoader = wasm_split::lazy_loader!(extern "item_second" fn second_item_scene(order: BuildOrder) -> Built);

// The functions the loaders stand for, each in its item's piece.
fn first_item_scene(order: BuildOrder) -> Built {
    items::scene(first_item::FirstItem::new(), order)
}

fn second_item_scene(order: BuildOrder) -> Built {
    items::scene(second_item::SecondItem::new(), order)
}

/// The loader of an item's piece (None: the item has no scene yet).
fn loader(item: &str) -> Option<&'static ItemLoader> {
    match item {
        "first-item" => Some(&FIRST_ITEM),
        "second-item" => Some(&SECOND_ITEM),
        _ => None,
    }
}

/// Downloads the item's piece (once per page life). False when the browser
/// has no WebGPU (nothing is downloaded then) or the item has no piece; a
/// download that fails never answers.
pub async fn load(item: String) -> bool {
    match loader(&item) {
        Some(lazy) if crate::gpu_probe::has_webgpu().await => lazy.load().await,
        _ => false,
    }
}

/// Starts downloading the item's piece beside the engine piece.
pub fn prefetch(item: String) {
    dioxus::prelude::spawn(async move {
        load(item).await;
    });
}

/// Has the item's piece build the item (after `load`).
pub fn build(item: &str, order: BuildOrder) -> Built {
    let lazy = loader(item).ok_or_else(|| format!("There is no scene for '{item}'."))?;
    lazy.call(order).map_err(|e| format!("The item's piece is not here: {e}"))?
}
```

Each loader stands for a small function that calls the item's builder and returns the BUILT data, not an `Element`. The builder entry point is generic over the item type, so each item's piece gets its own copy and nothing item-specific leaks into the shared engine. Nothing else may name an item's module: the item's page names only the loader module. A new item needs four edits - its module, its loader static, its function, its `match` arm - plus its id in the catalog's list; a test that reads the loader module and the catalog keeps them in step. The `extern` name becomes part of the piece's file name (`module_<n>_item_first...wasm`), so the size table names each item's piece.

The list page of such an application should download no GPU code at all. The pattern renders the catalog as plain markup with one still picture per item, served by a backend file action, and loads the engine only when the visitor opens an item - see [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md). Give each `<img>` its `width` and `height` to reserve its space, and `loading="lazy"` so rows far down the page do not load at once.

### Checking for WebGPU before downloading GPU code

The GPU piece is the largest download of the application; a browser that cannot use it should never fetch it. Before any GPU piece is loaded, the page asks `codebrix_webplatform::browser::has_webgpu_adapter()` - `navigator.gpu` exists AND `requestAdapter()` gives an adapter - through reflection, so the question itself pulls in no WebGPU bindings. The answer is kept for the page's life. A pattern from [BLUEPRINTS-LazyLoadingStatesAndPreloading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md#ask-whether-the-browser-has-webgpu-before-downloading-a-gpu-piece):

```rust
use std::cell::Cell;

thread_local! {
    static HAS_WEBGPU: Cell<Option<bool>> = const { Cell::new(None) };
}

/// Asked once per page life.
pub async fn has_webgpu() -> bool {
    if let Some(known) = HAS_WEBGPU.with(Cell::get) {
        return known;
    }
    let answer = codebrix_webplatform::browser::has_webgpu_adapter().await;
    HAS_WEBGPU.with(|known| known.set(Some(answer)));
    answer
}

static GPU: wasm_split::LazyLoader<GpuView, Element> =
    wasm_split::lazy_loader!(extern "site_gpu" fn gpu_view(view: GpuView) -> Element);

/// `view`, once the piece has arrived; nothing until then, and nothing at all
/// (the piece is never downloaded) where the browser has no WebGPU.
#[component]
pub fn GpuPiece(view: GpuView) -> Element {
    let arrived = use_resource(|| async { has_webgpu().await && GPU.load().await });
    match arrived() {
        Some(true) => GPU.call(view).unwrap_or_else(|_| rsx! {}),
        _ => rsx! {},
    }
}
```

Notice the `&&`: where the browser has no WebGPU, `GPU.load()` is never awaited, so the piece is never downloaded. A page that offers a fallback reads the same answer and shows still pictures instead of the engine. Four things the pattern records:

- `navigator.gpu` alone does not tell: a browser can have it and still give no adapter.
- Even with an adapter the device request can fail. Inside the piece the engine still uses `WebGpuBoundary` (or `GpuContext::request`) and reports "no GPU" back through a signal, so the page can switch to the stills.
- Asking for an adapter takes a moment; render the frame's final shape while the answer is unknown.
- The WebGpu add-in's AGENT-README warns against probing before `GpuContext::request`, because the browser is then asked for an adapter twice. Here the probe is the price of not downloading the piece: ask it once per page life, as the cache does.

Reduced motion is the other reason to download nothing: a page that respects the visitor's reduced-motion setting never asks for an animated piece, and its still picture is then the whole design.

### Loading states and placeholders

A route's piece, or a lazy component, SUSPENDS while it downloads. Put a `SuspenseBoundary` around the `Outlet` inside the layout, so that the layout stays on screen and a loading panel fills only the page area. From [`frontends/sales/src/layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/layout.rs):

```rust
            main { id: "content", tabindex: "-1", class: "flex-1 focus:outline-none",
                div { class: "mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8",
                    // While the piece of the page being opened downloads, this boundary shows the
                    // loading panel; the header above never goes away.
                    SuspenseBoundary {
                        fallback: |_| rsx! { PageLoading {} },
                        Outlet::<Route> {}
                    }
                }
            }
```

The loading panel says what is happening and holds the page's shape with skeletons. From [`frontends/sales/src/components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/ui.rs):

```rust
/// What the page area shows while a page's piece of WebAssembly is being downloaded: the
/// layout's `SuspenseBoundary` falls back to this.
#[component]
pub fn PageLoading() -> Element {
    rsx! {
        div { id: "loading", class: "space-y-6", role: "status", "aria-live": "polite",
            div { class: "flex items-center gap-3 text-sm font-medium text-emerald-800",
                Spinner { class: "size-5" }
                "Loading this page\u{2026}"
            }
            div { class: "grid gap-4 sm:grid-cols-2 lg:grid-cols-4", "aria-hidden": "true",
                StatSkeleton {}
                StatSkeleton {}
                StatSkeleton {}
                StatSkeleton {}
            }
            div { class: "{CARD} h-64 animate-pulse", "aria-hidden": "true" }
        }
    }
}
```

A boundary around the whole `Router` also works, but then the layout goes away while a page loads. Add the boundary only where something can suspend; the unsplit `admin` application has none.

The other loading states, each with its recipe:

| Situation | Loading state | Source |
| --- | --- | --- |
| A button whose first press downloads a `#[wasm_split]` piece | Disable the button and show a `role: "status"` line ("Downloading and running the simulation...") while a state signal is `Running`; return at once from a second press | ApplicationSplitter, `sales/src/pages/reports.rs` |
| A part that is the page's content | The suspending form: the layout's boundary shows its loading mark | [Pattern](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#put-the-section-renderer-every-page-uses-behind-one-lazy-loader-the-layout-preloads) |
| An optional part - a decoration, an animated picture | Nothing at all until the piece arrives; no `suspend()`, no boundary | [Pattern](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md#render-an-optional-lazily-loaded-part-that-never-holds-the-page-back) |
| A large part in the middle of a page | A box of the part's final height, with a loading mark or, under a page overlay, empty | [Pattern](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md#hold-the-pieces-place-at-its-final-size-while-it-downloads) |
| A content page with a GPU canvas behind its title | A still picture first; the canvas asked for only after the text has rendered, while in view, and not under reduced motion | [Pattern](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md#keep-the-first-paint-fast-on-a-page-that-later-mounts-a-gpu-canvas) |
| A loading animation that must not flash | An overlay that becomes visible only after a delay set in the stylesheet, in full once per visit | [Pattern](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md#show-the-loading-overlay-only-after-a-short-delay-and-in-full-only-once-per-visit) |

The optional form is short enough to show whole. A pattern from [BLUEPRINTS-LazyLoadingStatesAndPreloading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md#render-an-optional-lazily-loaded-part-that-never-holds-the-page-back):

```rust
/// A part drawn by the parts piece that the page never waits for: nothing until that piece
/// has arrived, then the part.
#[component]
pub fn OptionalPart(block: Block) -> Element {
    let loader = use_resource(|| async { PARTS.load().await });
    match loader() {
        Some(true) => PARTS.call(block).unwrap_or_else(|_| rsx! {}),
        _ => rsx! {},
    }
}
```

Use the suspending form for anything that is the page's content and this form for everything else. Mixing them up either flashes the loading mark for an ornament or lets a page appear without its text. Whatever the form, hold the part's place at its final size: keep the waiting box and the engine's window on one constant, or, when the constant must live inside the piece, repeat it outside and say so in a comment.

### Starting a download early

A piece downloaded only when it is wanted arrives late; a piece in the first download costs everyone. Between the two, start the download early. The rule that makes it possible, from the AGENT-README: a `LazyLoader`'s download, with the shared chunks it needs, starts when its `load()` is first AWAITED, not when `load()` is called; every later `load()` waits for that same download, or answers at once when it is done. So a page that expects to need a piece soon can start it early - `spawn(async { PANEL.load().await; })` when it opens - and the later `load()` is ready at once.

Routes, lazy components and `#[wasm_split]` functions have no loader to call: their piece downloads when it is first shown or first called. That is a reason to put an engine behind a `LazyLoader` rather than a lazy component.

Four ways to start early, all patterns from [BLUEPRINTS-LazyLoadingStatesAndPreloading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md):

| When | How |
| --- | --- |
| A renderer every page draws with | The layout calls `preload()` once, which starts `PARTS.load()` in a task, so the renderer downloads beside the first route's piece instead of after it |
| An engine and the item it plays | The door's component starts the item's download in a `use_hook` before it awaits the engine; inside the engine, the GPU request, the fonts and the item's `load()` run at once |
| When the first page settles | A few seconds after the visit's first page renders, call the piece's `prefetch()` - only on the first page, and only where the browser can use it |
| When an element comes into view, or the pointer reaches it | A one-pixel marker with `onvisible`, or `onmouseenter`, asks for the piece; every trigger goes through the same `load()`, so the piece downloads once |

The layout's preload, from the pattern in [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#put-the-section-renderer-every-page-uses-behind-one-lazy-loader-the-layout-preloads):

```rust
/// Starts downloading the parts piece (the layout calls it once).
pub fn preload() {
    spawn(async {
        PARTS.load().await;
    });
}

/// One part of a page, drawn by the parts piece. Suspends until that piece has arrived.
#[component]
pub fn Part(block: Block) -> Element {
    let loader = use_resource(|| async { PARTS.load().await });
    if let Ok(view) = PARTS.call(block) {
        return view;
    }
    loader.suspend()?;
    rsx! {}
}
```

`Part` tries `PARTS.call(block)` first: once the piece is there it renders at once, with no frame of suspense on later pages; before that, `call()` answers `Err(FailedToLoad)` and the component suspends. The layout calls `use_hook(parts::preload)`. Code several route pieces use would otherwise go into a shared chunk fetched before the first piece that needs it; the hand-made piece adds what the chunk does not give - the layout starts it at once, in parallel with the first route's piece, and the size table names it.

Gate every early download on everything that would keep the part off - no WebGPU, reduced motion, a switch that turns effects off - or it downloads code that will never run. Once the GPU engine has arrived, keep its GPU context for the page's life, so moving to the next item inside the application asks the browser for nothing ([the pattern](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LazyLoadingStatesAndPreloading.md#keep-the-gpu-context-for-the-pages-life-so-the-next-item-asks-for-nothing)).

### When a piece fails to download

Know what the framework does before you design an error message, because a message that waits for the failure is never shown.

> [!WARNING]
> A piece that does not download - the connection fails, or the file is not on the server - is not loaded for the rest of that page load, and NO ERROR REACHES THE APPLICATION'S CODE. The browser's console shows "Failed to load wasm-split module", and whatever waits for the piece waits for good: a route or a `#[component(lazy)]` stays on its `SuspenseBoundary` fallback, a `LazyLoader`'s `load()` never completes (it does not answer `false`), and a `#[wasm_split]` function's call never returns. The pages already loaded keep working. There is no retry of a piece within one page load: only a reload of the page tries again.

What that means for each place a visitor can wait:

| Where | What the visitor sees when the piece never arrives |
| --- | --- |
| A route's piece | The layout's loading panel, for good |
| A lazy component | Its own boundary's fallback, for good |
| A `LazyLoader` slot | Its loading state ("Downloading the details panel..."), for good |
| A `#[wasm_split]` button | The running state and a disabled button, until the page is reloaded |
| A door module with an empty frame | The empty frame; an engine's loading overlay stays on its first stage |
| An optional part, or a prefetch | Nothing; the part never appears, and a part that needs the piece later waits on its placeholder |

So the waiting state IS what the visitor sees. Make it a calm, honest placeholder of the part's final size, with a `role: "status"` line that says what is happening, rather than a spinner that suggests something will happen by itself.

The sales order details slot has failure arms (`Some(false)`, and `Err` from `call()`) that render this component. They do not run when the download fails - `load()` never answers - and `call()` runs only after `load()` has answered `true`, so it does not fail either. The component shows the message the sample would give, from [`lazy/order_details.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/lazy/order_details.rs):

```rust
#[component]
fn LoadFailed(message: String) -> Element {
    rsx! {
        div { class: "{CARD} flex items-start gap-3 px-6 py-6 text-sm text-red-800", role: "alert",
            Icon { name: IconName::Alert, class: "size-5 text-red-700" }
            p { "{message} Reload the page to try again." }
        }
    }
}
```

`Err(FailedToLoad)` from `call()` is the only error a `LazyLoader` gives, and it means "not here yet", not "the download failed". A page that wants to say more than its waiting state has to run its own time-out; the framework gives it nothing to wait on, and no sample does this. If you add one, its message should say what the visitor can do: reload the page.

### What breaks when an application is split

Before you turn splitting on, or when a split build behaves differently from `serve`, check this list. It is the one the sample's comments, its self-check and the AGENT-README record.

- **Formatting in the main file.** The splitter can take out of the main file a `format!` template the linker stored as the tail of a piece's constant; formatting then gives an empty string, and the REST client, which builds addresses with such a template, fails. ApplicationSplitter proves in the page that this did not happen (below).
- **The lint per route.** One `non_snake_case` warning per route; allow it in a module that holds the `Routable` enum and nothing else.
- **`#[wasm_split]`** takes async functions only and drops `pub`: keep it private behind a public function.
- **`lazy_loader!`** takes exactly one argument and names `wasm_split` by path.
- **All lazy components share one piece**, `lazy`: the first one shown brings the code of every other.
- **File names move** with a change of a source file's length, and a build in another folder names everything differently.
- **Tool versions.** The FrontendBuilder package and the host-tools package of the machine ship together, at the same version.
- **`wasm-opt` is required**, in Debug too.
- **No splitting under `serve`**: loading states and download failures are only seen in a built site.
- **A piece that does not download** is never reported to the code.

What does NOT break: the Content-Security-Policy, a named application's base path, and the generated hub and REST clients.

The formatting self-check runs probes in the main file, before any piece has arrived, and shows the count of failures in the footer, which is never split. From [`frontends/sales/src/selfcheck.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/selfcheck.rs):

```rust
/// Runs the probes of the main file now. The values go through `black_box` so that the compiler
/// formats them when the application runs, not when it is built.
#[inline(never)]
pub fn run() -> Vec<Probe> {
    let a = black_box(String::from("ab"));
    let b = black_box("/cd");
    let c = black_box("ef");
    let n = black_box(42_i32);
    let mut pushed = a.clone();
    pushed.push_str(b);
    vec![
        // The form the platform's REST client builds every address with (origin, then path).
        Probe { expression: r#"format!("{}{}", a, b)"#, expected: "ab/cd", actual: format!("{}{}", a, b) },
        Probe { expression: r#"format!("{}", a)"#, expected: "ab", actual: format!("{}", a) },
        Probe { expression: r#"format!("{}{}{}", a, b, c)"#, expected: "ab/cdef", actual: format!("{}{}{}", a, b, c) },
        Probe { expression: r#"format!("{}|{}", a, b)"#, expected: "ab|/cd", actual: format!("{}|{}", a, b) },
        Probe { expression: r#"format!("{} {}", a, b)"#, expected: "ab /cd", actual: format!("{} {}", a, b) },
        Probe { expression: "n.to_string()", expected: "42", actual: n.to_string() },
        // No template at all: the comparison that must always hold.
        Probe { expression: "a.clone() + push_str(b)", expected: "ab/cd", actual: pushed },
    ]
}

static AT_START: OnceLock<Vec<Probe>> = OnceLock::new();

/// What the probes gave the first time this was called. `App` calls it on its first render, so
/// that is the state of the main file before any piece has been downloaded.
pub fn at_start() -> &'static [Probe] {
    AT_START.get_or_init(run)
}
```

The probes must run in the MAIN file - called from `App` and the layout, never only from a page, because a page is a piece. The footer writes the result as a `data-failed` attribute a browser check can read on every page, and the Diagnostics page runs the probes again beside probes of its own whose templates end like the main file's. [BLUEPRINTS-Testing-BuildProgramAndFrontend.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md#prove-in-the-page-that-splitting-left-the-main-files-text-formatting-whole) has the whole check.

## Part three - measuring

Splitting is only as good as its measurements. The build reports what it wrote; a few patterns of your own turn that report into a table you read on every build and budgets a test enforces.

### The size report

After every build, `BuildAsync` reads the WebAssembly files of each application's site - in .NET; no program is run - and writes one line per file to the options' `Output`: the main file and, for a build with splitting, every shared chunk and every piece, with its size, the sizes of its `.br` and `.gz` copies where they were written, and its code and data. `result.Sizes` holds the same. From [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt), THE SIZE REPORT AND FUNCTION NAMES:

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

How to read it for a split application:

- `Kind` tells the main file, the shared chunks and the pieces apart. The main file is what EVERY first visit downloads; a first visit to a page adds the chunks its piece uses and the piece itself.
- `BrotliBytes` is what a browser that accepts Brotli downloads for the file. Read budgets from it, not from the raw size.
- `CodeBytes` and `DataBytes` separate compiled code from constants; data that several pieces use is moved like code.
- A breakdown BY CRATE needs function names, which a shipped file does not carry (see [Finding which crates make a file large](#finding-which-crates-make-a-file-large)).

Every sample build program sets `Output = Console.Out` (or its own writer), so the lines appear in the build's output; no sample reads `Sizes` in code. Each `FrontendBuildResult` also carries `WasmSplit` and, for a split build, `SharedChunks` - the number of shared chunks dx made. ApplicationSplitter prints one line per application with its file count, its folder and "(bundle splitting)" for the split one, so a misconfigured feature or option is noticed at once (the `BuildAsync` method shown in [Building or serving one application alone](#building-or-serving-one-application-alone)).

### A size table per build

The size report covers the `.wasm` files. What a visitor's browser fetches also includes the scripts and the stylesheet. `BuildAsync` returns a result per application whose `Compression.Files` lists every file of that application's built site with its size and the sizes of its `.br` and `.gz` copies. A pattern from [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md#print-a-size-table-of-every-script-stylesheet-and-webassembly-file-after-each-build) prints it as a table - the main `.wasm` first, then the pieces, the shared chunks, the scripts, the stylesheets, each group largest first:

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

The build program calls `SizeTable.Write(application, Console.Out)` for each application, last. `Compression` is null when the build was given no backend project folder, and the table is then skipped. A piece's file name carries the name given in its `extern` or its route, so the table says which split point each file is - and a change that moves an engine into the main file, or doubles a piece, shows up at once. Use the size report's crate breakdown to find WHAT made a piece large, and this table to see THAT it did.

### Finding which crates make a file large

When the report shows a piece or the main file larger than expected, make one PROFILING build with `KeepFunctionNames = true` on the options. dx is then started with `--keep-names` (and, for a release build, `--debug-symbols true`), `wasm-opt` keeps the names, and the size report adds a "code by crate:" line under each file. A function counts for the crate that DEFINES it: generic code instantiated for your types is reported under the crate it is written in. The same build makes a browser's CPU profile show Rust function names.

Never ship such a build. A split build is the better one to profile, because its files carry the names only; an UNSPLIT build with names also keeps the standard library's debug information, which makes the main file much larger. To keep the names without it, the frontend's `Cargo.toml` can set `strip = "debuginfo"` in `[profile.release]`; it is the only `strip` setting the AGENT-README mentions.

### Download budgets in a test

The size table shows the numbers, but nobody reads it on every build. A test that fails when an application's main file, its largest piece, its shared chunk or a key page's first download grows past a budget you chose on purpose does read it. A pattern from [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md#hold-each-applications-downloads-to-budgets-in-a-test), in the build program's test project, reads the backend project's `frontend-built/` folder as the last build left it (the line with its example figure trimmed):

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

    [Fact]
    public void The_light_page_first_download_stays_within_its_budget()
    {
        //Arrange
        var wasm = Directory.EnumerateFiles(Assets("studio"), "*.wasm").ToList();

        //Act
        var page = wasm.Where(f => Path.GetFileName(f).Contains("_routeIndex", StringComparison.Ordinal)).ToList();
        var first = wasm.Where(f => !IsPiece(f) || IsChunk(f)).Concat(page).ToList();

        //Assert
        page.Should().HaveCount(1, "the page is one route piece");
        first.Should().NotContain(f => Path.GetFileName(f).Contains("engine_view", StringComparison.Ordinal));
        first.Sum(Downloaded).Should().BeLessThanOrEqualTo(LightPageFirst);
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

Four kinds of budget, each a theory or a fact: the main file of each application; the largest piece of each application, asserting on the way that it is split at all; the shared chunk, for an application whose engine and content pieces share a large library; and the first download of a light page - main file, shared chunks and that page's route piece - which must not include an engine piece. Set each budget a little above the measured size, take the figures from your own size table, and keep a comment beside the constants saying what they cover so the next reset knows what moved.

What to know when you run them:

- The test measures whatever the LAST build left: run it after a Release build of every application. A Debug or unsplit build fails the "is split" assertion, which is the point.
- A route piece's file name contains `_route<Name>` and a hand-made piece's the name of its loader's function (`engine_view` for `fn engine_view`), so a test can find a page's piece and refuse an engine piece by name.
- Code that changes length renames most pieces; match on the stable part of the name, never on the hash.
- A test that finds no built site skips rather than fails, so the suite still passes on a fresh clone; the budgets bite where a build has run.

### Guarding the split from the source side

The budgets prove what is in each file after a build. Two plain tests that read the frontend's source files as text catch the common mistakes before a build: the light page names none of the loader modules, the lazy component or the engine module; and the loader table has a line for every item in the catalog. A pattern from [BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md#guard-the-light-page-and-the-loader-table-with-source-tests):

```csharp
[Fact]
public void The_light_page_never_names_the_engine_or_an_item_piece()
{
    //Arrange
    string page = File.ReadAllText(Studio("pages", "index.rs"));

    //Act
    var named = new[] { "engine_loader", "film_loaders", "LazyEngine", "crate::engine" }.Where(name => page.Contains(name, StringComparison.Ordinal)).ToList();

    //Assert
    named.Should().BeEmpty("the page shows still pictures and downloads no engine code");
}
```

A source test checks names, not reachability: it catches the common mistake cheaply, and the budget test on the built files is the proof. Keep the names the test looks for distinctive, so it cannot pass by accident. To see what a real browser asks for - for example, that a browser without WebGPU requests no GPU piece at all - drive the built site with [CodeBrix.WebPlatform.PlayTest](playtest/README.md) and list the `.wasm` requests ([the pattern](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md#check-in-a-browser-which-pieces-a-page-downloads-with-and-without-webgpu)). Wait long enough for an idle prefetch to have happened; a check that ends at the first paint proves less than it seems.

### The order of the build steps: split, shrink, compress

A split, shrunk, compressed site has a fixed order of steps, and doing one by hand in the wrong place leaves files whose names do not match their content, files without compressed copies, or a size table that leaves something out. Inside one `BuildAsync`, per application, dx compiles, cuts the pieces, runs `wasm-opt` on the main file and EVERY piece, names each file after its content (`-dxh<hash>`) and writes the site; then the platform copies it into `frontend-built/` and writes the `.br` and `.gz` copies; the backend serves the copies with the long-lived cache header.

The build program's own order around that, as a pattern from [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md#order-the-build-materialize-split-and-shrink-compress-add-your-files-then-measure):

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

The WasmShrink add-in states the rule that fixes the order, from [its AGENT-README](https://github.com/ellisnet/CodeBrix.WebPlatform.WasmShrink/blob/main/AGENT-README.txt):

```text
  - Shrink BEFORE a file name is derived from the file's content (a hash in
    the name for browser caching). Shrinking afterwards leaves a name that no
    longer matches the contents.
```

That is why the platform leaves shrinking to dx. Never run `wasm-opt`, `WasmShrinkTool.ShrinkAsync` or a compressor yourself over the files in `frontend-built/`: the names would not match the contents and the `.br` and `.gz` copies would be of the old bytes. Compression is the build's last step and needs a backend project folder. How hard `wasm-opt` works is dx's `[web.wasm_opt]` setting in the frontend's `Dioxus.toml`, the smallest file when unset; no sample sets it. Before a split build on a new machine, run the build program's `check` command: a split build cannot skip `wasm-opt`, and `BuildAsync` refuses to start when it will shrink and `wasm-opt` is missing. [The WasmShrink add-in page](add-ins/WasmShrink.md) and [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) cover shrinking and compression in full.

### Working unsplit, building split

Day-to-day work on a split application wants hot reload for the pages, and a real split build only when you check the pieces. `serve` never splits: every split point is then ordinary code that is already loaded, so the same source runs both ways. From [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt), CODE SPLITTING:

```text
  * In a build without splitting (ServeAsync, or WasmSplit off, Debug or
    Release) all of this is ordinary code that is already loaded: dx writes
    a stand-in loader (__wasm_split.js) that reports every split point as
    loaded and calls the main module's own copy of each piece, so the same
    frontend works split and unsplit. A split Debug build works too.
```

The AGENT-README's advice for a quick loop: while working on one frontend application, build only that one (`BuildAsync(name, ...)`), in Debug, unsplit. "Unsplit" while working means `serve`, or `WasmSplit` set off for the moment: a split Debug build still runs `wasm-opt` on the main file and every piece, which takes time. `serve` does not compress either. Loading states and the failure paths of split points cannot be seen under `serve`, because nothing is downloaded; check them in a split build with the browser's network panel.

To compare an application split and unsplit without editing code, a pattern puts a switch on the build program's command line. From [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md#switch-bundle-splitting-off-from-the-build-programs-command-line-to-compare-sizes):

```csharp
public static PlatformFrontendOptions CreateOptions(string root, TextWriter output, bool split = true)
{
    PlatformFrontendOptions options = new PlatformFrontendOptions
    {
        BackendProjectPath = BackendProject(root),
        CrateMode = CrateMode.PlatformCratesOnly,
        Output = output,
    };
    options.Applications.Add(new FrontendApplicationOptions { FrontendDirectory = Path.Combine(root, "frontends", "site"), WasmSplit = split });
    options.Applications.Add(new FrontendApplicationOptions { Name = "park", FrontendDirectory = Path.Combine(root, "frontends", "park"), WasmSplit = split });
    options.Applications.Add(new FrontendApplicationOptions { Name = "studio", FrontendDirectory = Path.Combine(root, "frontends", "studio"), WasmSplit = split });
    return options;
}
```

```csharp
PlatformFrontend frontend = new PlatformFrontend(CreateOptions(root, Console.Out, !args.Contains("--no-split")));
FrontendConfiguration configuration = args.Contains("--debug") ? FrontendConfiguration.Debug : FrontendConfiguration.Release;
```

The frontends' Cargo feature stays on, so the split points are ordinary code in the unsplit build, and the size table shows one `.wasm` per application instead of a main file, pieces and chunks. What ships is split: `--no-split` is for measuring and development only, and the budget tests' "is split" assertion makes a forgotten `--no-split` build fail them. A split build is always shrunk and an unsplit Debug build is not, so compare Release with Release.

### Measuring before and after a split

Decide from numbers. The comparison the blueprints recommend:

1. Before the split: a Release `build` of the one application. Keep its size lines - the main file and its Brotli size, what a browser that accepts Brotli downloads.
2. After the split: a Release `build` of every application. Keep each application's lines.
3. For each kind of visitor, add up what THEIR application's first page downloads: the main file, plus, for a split application, the shared chunks and the piece of the page they open. Compare with step 1.
4. In the browser, the network panel shows the same per application: the first page requests the main `.wasm`, its chunks and its own piece; a later page its own piece and new chunks; a second visit nothing; an unsplit application one `.wasm` and no pieces.

Then set the budgets from what you measured, so the next change that grows a download fails a test instead of reaching a visitor.

## Checklist

- [ ] Each application of the site names only the add-in crates it draws with, with a comment on each heavy dependency, and the build program keeps `CrateMode.PlatformCratesOnly`
- [ ] The applications are listed once, in the build program; the backend calls `app.UsePlatformBackend()` and names no application
- [ ] No `Dioxus.toml` sets a base path; `index.html` favicon links and the anchors between applications carry each application's name
- [ ] Links between applications are plain anchors; links inside one are the router's `Link`
- [ ] Every application makes the set-up call in `App`, and, with sign-in, asks the backend who is signed in at start-up
- [ ] A shared path crate depends only on what every application already has, and every frontend's `tailwind.css` has an `@source` line for it
- [ ] Shared fonts are served once, from the root application, at a fixed address
- [ ] `WasmSplit = false` is written on every application that must stay one file when an earlier one is split
- [ ] A split application turns on dioxus's `wasm-split` feature; an unsplit one does not
- [ ] The `Routable` enum of a split application lives in a module of its own with `#![allow(non_snake_case)]`
- [ ] `App` and the layout reach nothing page-only, and no engine is made in `App` of a split application
- [ ] Each engine is behind one door module that the pages reach only through plain values and signals
- [ ] GPU pieces are downloaded only after `has_webgpu_adapter()` says yes, and not under reduced motion
- [ ] The layout wraps its `Outlet` in a `SuspenseBoundary` with a loading panel; every lazy part holds its final size
- [ ] Every waiting state is an honest placeholder, because a piece that fails to download is never reported and only a reload tries again
- [ ] The formatting self-check runs in the main file and shows its result in the layout
- [ ] The build prints a size table per application, and budget tests hold the main file, the largest piece and the light page's first download
- [ ] Nothing shrinks, renames or compresses the built files after `BuildAsync`
- [ ] Sizes are compared Release with Release, and what ships is a split build in one fixed folder

---

**Where to go next**

- [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) - the next chapter: release builds, compression, the notices file and deployment
- [WasmShrink](add-ins/WasmShrink.md) - the `wasm-opt` program behind every shrunk build, and when to call it yourself
- [15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) - the engines this chapter keeps behind lazy loading
- [The ApplicationSplitter sample on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/ApplicationSplitter) - three applications behind one backend, one of them split
