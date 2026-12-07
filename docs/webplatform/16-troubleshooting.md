<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Troubleshooting</sub>

# Troubleshooting

**By the end of this chapter you will be able to take a symptom - a build program that stops with a message, cargo reporting "no matching package", a hub that answers 403, a canvas that stands still, a page with no sound, a plot with no text - and name its cause and its fix without guessing.** It is organized by what you see, grouped by area: the build and its tools, the backend and the contract, the generated client, hubs, the frontend at run time, styling, splitting, files, the GPU, audio, games, charts and tests.

Every entry comes from the pitfalls the packages' own `AGENT-README.txt` files record and from the "Watch for" notes of the blueprint recipes. Each row names the cause, the fix, and the chapter or add-in page that explains the subject in full. If your symptom is not here, the next place to look is the `AGENT-README.txt` of the package involved, which ships inside the package too.

## Start here: read the message

The platform's failures are written to be acted on. A build step that fails throws a `FrontendBuildException` whose message says what to do; a contract gap in the backend carries BackendMapper's exception, listing every problem at once, as its inner exception. A start-up check that fails names the attribute or option to set. Three habits find most problems fast:

- **Read the whole message, and the inner exception.** Materialize fails listing every gap in the backend's contract, not only the first.
- **Print what each crate bundle brought.** `MaterializeAsync` returns a result whose `CrateBundles` holds, per registered bundle, the crates it added (`AddedCrates`) and the ones the platform or an earlier bundle already had (`SharedCrates`). It is the first thing to look at when a crate is missing or a clash is reported.
- **Run the build program's `check` command first.** It reports each prerequisite - Rust, Tailwind, wasm-opt, dx and wasm-bindgen, the libgit2 library - and never throws for something missing. `BuildAsync` and `ServeAsync` run the same check themselves and refuse to start.

## The build and its tools

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| "dx and wasm-bindgen were not found. Add the CodeBrix.WebPlatform.FrontendBuilder.&lt;Platform&gt;.ApacheLicenseForever package ..." | The build program has no host-tools package for the machine it was built on | Add the package the message names and rebuild the build program; it copies the programs beside it | [03](03-project-architecture-and-the-build-program.md) |
| "dx does not start without libgit2 ..." or "dx and the libgit2 library disagree on the library version ..." | The libgit2 native file is not beside the build program, or the FrontendBuilder and host-tools packages are of different releases | Restore and build the build program again (never copy it without its `runtimes/` folder); use the same version for both packages | [03](03-project-architecture-and-the-build-program.md) |
| "error while loading shared libraries: libgit2-..." when starting dx by hand | dx needs libgit2 on its loader path | Let the build program start dx, or follow "DX NEEDS libgit2, STARTING dx YOURSELF" in the platform's `AGENT-README.txt` | [03](03-project-architecture-and-the-build-program.md) |
| cargo or the editor fails on a fresh clone; nothing compiles | `MaterializeAsync` has not run, so `src/generated`, `platform/codebrix-webplatform`, `platform/vendor`, `.cargo/config.toml` and the Tailwind stylesheet do not exist | Run the build program's `generate` command once, then `cargo check` | [02](02-your-first-web-application.md) |
| cargo: "no matching package named `x` found" for an add-in's crate | The add-in package is referenced but its `Register()` call is missing, or runs after `MaterializeAsync` | Make the one registration call in the build program before `MaterializeAsync` | [15](15-graphics-animation-games-sound-and-charts.md) |
| `FileNotFoundException` naming an add-in's crate archive (for example `webgpu-crates/webgpu-crates.zip`) | The package is referenced from the backend or another project; the archive is copied beside the program that references it | Reference the add-in package from the build program | [15](15-graphics-animation-games-sound-and-charts.md) |
| cargo: "no matching package named `x` found" for a crate the frontend added | The build program uses `CrateMode.PlatformCratesOnly`, where the frontend may name only the platform's and the registered bundles' crates | Set `CrateMode = CrateMode.ApplicationAddsCrates` and materialize again | [03](03-project-architecture-and-the-build-program.md) |
| The same message in `CrateMode.ApplicationAddsCrates` | The crate was added to `Cargo.toml` after the build program last ran | Run the build program again (materialize, build or serve); a running serve fetches it by itself when `Cargo.toml` is saved | [03](03-project-architecture-and-the-build-program.md) |
| "The frontend '...' asks, through its own crates, for versions of crates that the platform or a registered crate bundle provides in other versions ..." | A crate the application added needs another version of a provided crate (wgpu, glam, web-sys, lewton ...) | Ask for a version the provided one satisfies, take a release of the named crate that accepts it, or use platform and package releases that carry the version needed | [03](03-project-architecture-and-the-build-program.md) |
| "The frontend '...' names crates that come from neither crates.io nor a path crate of its own" | A git dependency, or one on another registry | Copy the crate's source into a path crate of the application's own | [03](03-project-architecture-and-the-build-program.md) |
| "The registered crate bundles cannot be combined with the platform's crates ..." | Two packages (or a package and the platform) bring different versions of one crate, or different content for one version; nothing was written | Use releases of those packages built against the same platform release, or leave one out | [03](03-project-architecture-and-the-build-program.md) |
| NuGet reports a version conflict when an add-in is added | Every add-in pins `CodeBrix.WebPlatform.Core` exactly | Use the CodeBrix.WebPlatform packages of the version the add-in pins | [15](15-graphics-animation-games-sound-and-charts.md) |
| An add-in's crate is refused when the frontend names it, or names one it carries, at another version | The vendor folder holds only the bundle's version, and the strict rule refuses another | Name the version the bundle carries; reach `wgpu`, `glam`, `kurbo` and `peniko` through the crates' re-exports | [WebGpu](add-ins/WebGpu.md) |
| "WARNING: The Cargo.lock of the frontend '...' names versions of crates that the platform's crates and the registered crate bundles ..." | A package upgrade moved a crate, and the lock file has no platform marker line, so it is the developer's | Run the exact `cargo update --offline -p <crate>` command the message names in that frontend folder, or put the marker line back as the third line and materialize again | [03](03-project-architecture-and-the-build-program.md) |
| The Cargo.lock marker line stopped working | It was moved, or comments were put above cargo's header; cargo keeps only a comment on the third line | Never move the marker line; remove it only to manage the file yourself | [03](03-project-architecture-and-the-build-program.md) |
| A new add-in package at an unchanged crate version seems to run old code | cargo by itself never rebuilds a vendored crate at a name and version it has compiled | Build through the build program: a crate whose content changed is compiled again, and `MaterializeResult.RecompiledCrates` names it | [03](03-project-architecture-and-the-build-program.md) |
| `MaterializeAsync` refuses the frontend's `.cargo/config.toml` | The platform owns that file and refuses one it did not write | Put settings of your own in a `.cargo/config.toml` in a folder above the frontend | [03](03-project-architecture-and-the-build-program.md) |
| `MaterializeAsync` refuses to write over files | `FrontendDirectory` points at a folder whose `src/generated` or `platform/codebrix-webplatform` holds other projects' output | Point it at the frontend's own folder; both folders belong to the build | [03](03-project-architecture-and-the-build-program.md) |
| A newer browser interface is missing, and `--cfg=web_sys_unstable_apis` breaks the platform | The switch replaces stable forms the platform and its packages rely on | Remove it and switch on the web-sys cargo feature; the platform's web-sys already has every declaration that only adds | [08](08-the-frontend-structure-routing-and-state.md) |
| "wasm-opt ... was not found at ..." | The wasm-opt folder is copied when the referencing project is built, and the program was copied or published without it | Rebuild the build program; copy the wasm-opt folder with it | [WasmShrink](add-ins/WasmShrink.md) |
| A file built with wasm-opt fails validation | The module uses a WebAssembly feature the optimizer was not told about | Add the matching `--enable-...` switch through `AdditionalArguments` | [WasmShrink](add-ins/WasmShrink.md) |
| Browser stack traces show no function names | Removing debug information (the default) also removes function names | Set `KeepDebugInfo = true` while readable stack traces matter | [WasmShrink](add-ins/WasmShrink.md) |
| `BuildAsync` writes to the wrong place | Its folder argument was `wwwroot` or `frontend-built` | Pass the backend project's folder (`backend/MyApp.Api`); the library appends `frontend-built` itself | [14](14-building-shrinking-and-deploying.md) |
| A new frontend build is not served | The backend reads the frontend manifest once, at start-up; after a `build`, a `--no-build` start uses the old copy | Restart the backend, and build the backend again after building the frontend | [14](14-building-shrinking-and-deploying.md) |
| `using CodeBrix.WebPlatform.Audio.ApacheLicenseForever;` does not compile | Package IDs carry a license suffix; namespaces do not | `using CodeBrix.WebPlatform.Audio;` (and likewise for every package) | [01](01-what-is-codebrix-webplatform.md) |
| `ServeFeatures` has no effect, or hot reload stays off | A feature named there must exist in the frontend's `Cargo.toml`; `serve` passes exactly the listed features | Add the `devtools` feature to `Cargo.toml` and list it in `ServeFeatures`; never enable it for a build that ships | [03](03-project-architecture-and-the-build-program.md) |

The upgrade command, as the message gives it, runs in the frontend's folder after materializing:

```bash
cargo update --offline -p some-crate
```

`BuildAsync` and `ServeAsync` refuse to start dx with the same message until the lock file is in step. cargo's own words for the same thing are "failed to select a version for the requirement ... (locked to ...)".

## The backend and the contract

BackendMapper reads the compiled backend and reports every gap in the contract when the frontend is materialized. These are its messages and the start-up checks of the Backend package.

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| "the reference type String is neither [WireRequired] nor [WireOptional]" | A reference-type member has no nullability declaration | Put `[WireRequired]` on the contract class (or hub or client interface) and `[WireOptional]` on the members that may be null | [04](04-the-backend-contract-and-the-generated-client.md) |
| "the success answer is not declared" | The action returns `IActionResult` and says nothing about its answer | Add `[ProducesResponseType(typeof(T), StatusCodes.Status200OK)]` (or `Status204NoContent` with no body), or return `ActionResult<T>` | [04](04-the-backend-contract-and-the-generated-client.md) |
| "neither the action nor its controller says who may call it" | No `[Authorize]` or `[AllowAnonymous]`; a fallback policy in `Program.cs` does not count | Add one of the two attributes | [11](11-security-and-sign-in.md) |
| "a [WireFile] action must answer GET ..." or "a [WireFile] action cannot read a body." | The browser fetches a file by address | Make two actions: one that takes the body and answers an identifier, and a `[WireFile]` GET for that identifier | [07](07-files-downloads-and-generated-documents.md) |
| "the generated function '..._url' ... would have the same name as one generated for another action of this controller" | A `[WireFile]` action named X also takes `x_url`, `x_bytes` and `x_stream` (with `CanSeek`, `x_range` and `x_stream_from`) | Rename one of the two actions | [05](05-endpoint-kinds.md) |
| A catch-all controller or a health probe breaks the mapping | It answers with something other than the platform's error body | Mark it `[WireIgnore]` (keep `[AllowAnonymous]` on a probe); the Backend package already answers unknown `/api` addresses | [04](04-the-backend-contract-and-the-generated-client.md) |
| The generated code silently disagrees with the backend's JSON | The JSON naming policy was changed, or `JsonStringEnumConverter` registered globally; the mapper cannot see either | Leave the policy alone; put the converter attribute on the enum type | [05](05-endpoint-kinds.md) |
| BackendMapper fails to load the backend | `AssemblyPath` points at an assembly without its dependencies (an `obj/` folder, a lone copied dll) | Point it at the build or publish output | [03](03-project-architecture-and-the-build-program.md) |
| BackendMapper is a dependency of the backend | It is a build-time library | Reference it from the build program only | [03](03-project-architecture-and-the-build-program.md) |
| Start-up: "... declares none. Add [assembly: WireRequestMarker(...)]" | The Backend package's `X-Requested-With` check is on and no request marker is declared | Declare one (even when nothing needs sign-in), set `BackendAssembly` when it is declared on another assembly, or set `RequireRequestMarker = false` | [11](11-security-and-sign-in.md) |
| "actions or hubs of the backend need sign-in, but no action is marked [WireSessionRefresh]" or "... does not declare the value it demands in X-Requested-With" | A backend with sign-in must declare both | Mark the refresh action `[WireSessionRefresh]` and declare the request marker | [11](11-security-and-sign-in.md) |
| A controller wins over a served file at the same address | The pipeline is in the wrong order, or there is no `app.UseRouting()` of your own after `UsePlatformBackend` | Build; `UseHsts`; `UsePlatformBackend`; `UseRouting`; rate limiter; authentication; authorization; controllers and hubs | [04](04-the-backend-contract-and-the-generated-client.md) |
| A HEAD request to an API action answers 404 | MVC's `[HttpGet]` does not answer HEAD, and the unknown-API answer takes it | Expected; send GET | [05](05-endpoint-kinds.md) |
| The site sends no Content-Security-Policy | The platform sends the one you give and none by default | Set `ContentSecurityPolicy` in the backend options | [11](11-security-and-sign-in.md) |
| `FrontendManifestException` at start-up, or no frontend is served | `codebrix-frontends.toml` was edited, committed or deleted; it is build output | Build the frontend again; never edit or commit the file | [14](14-building-shrinking-and-deploying.md) |
| An application name is refused | "app", "api" and "assets" are reserved, and capitals are refused, not lowered | Choose a lower-case name; give the site-root application no name at all | [13](13-splitting-for-size-and-speed.md) |
| `BuildAsync` refuses a default application | Its built site has a top-level folder or file named like another application | Rename one of them | [13](13-splitting-for-size-and-speed.md) |
| A 401 is read as a problem with a message instead of "not signed in" | A 401 that means "not signed in" or "the session has ended" must have an empty body | Answer such a 401 with no body; keep a body only for an error the user must read (a wrong password) | [11](11-security-and-sign-in.md) |
| A validation message does not appear beside its field | The error body's field names are the camelCase JSON names | Name fields as the JSON does (`contactEmail`), on both sides | [04](04-the-backend-contract-and-the-generated-client.md) |

## The generated client

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| "The server sent an answer this page could not read" (`ApiError::Decode`) | A member declared `[WireRequired]` arrived as null | Never send null there, or declare the member `[WireOptional]` | [04](04-the-backend-contract-and-the-generated-client.md) |
| The frontend does not compile after a contract change | The generated client was not rewritten yet | Run the build program's `generate` (or any build), then fix what the Rust compiler reports | [04](04-the-backend-contract-and-the-generated-client.md) |
| Edits to a generated file or the extracted platform crate vanish | Both are rewritten on the next build | Change the backend, the type map or a template instead | [04](04-the-backend-contract-and-the-generated-client.md) |
| `WriteTo` refuses the whole generated folder | Hand-written Rust was put there; the folder must hold only files with the generated marker | Move your code out of the generated folder | [04](04-the-backend-contract-and-the-generated-client.md) |
| A `decimal` value is not exact in the frontend | The default mapping is `f64` | Map it to a type of your own where exactness matters (THE decimal CAVEAT in the platform's `AGENT-README.txt`) | [05](05-endpoint-kinds.md) |
| `<name>_bytes` holds a large file in memory | It reads the whole answer before it returns | Use `<name>_stream` (the body in pieces), or hand `<name>_url` to the browser | [07](07-files-downloads-and-generated-documents.md) |
| `<name>_range` does not exist | Only a `[WireFile(CanSeek = true)]` action gets `<name>_range` and `<name>_stream_from` | Declare the action with `CanSeek = true` and return a `FileResult` over bytes, a file or a seekable stream | [07](07-files-downloads-and-generated-documents.md) |
| REST calls or hubs misbehave after hand-made set-up calls | `api::client::configure`, `signalr::configure` and `signalr::set_negotiate_headers` were called by hand | Make the one generated `configure_platform` call; it does all three from what the backend declares | [08](08-the-frontend-structure-routing-and-state.md) |
| The request marker or refresh path drifts between frontend and backend | It was typed into the frontend | Declare it in the backend only; the generated `configure_platform` carries it | [11](11-security-and-sign-in.md) |
| A `match` on `ApiError::Network` or `HubError::NotConnected` does not compile | Both carry a cause | Match with `{ .. }` (`ApiError::Network { .. }`); never decide anything on the cause's text | [04](04-the-backend-contract-and-the-generated-client.md) |
| `refresh_session()` answers `Refused` at once in a native test | Without the one set-up call it has nothing to call | Run it inside the running application, or expect `Refused` in such a test | [12](12-testing-your-web-application.md) |

## Hubs

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| Every connection to a hub that needs sign-in is refused with 401 | The hub is served outside the session cookie's path, so the browser never sends the cookie | Map every hub below `/api/hubs` | [06](06-live-updates-with-signalr.md) |
| Hubs answer 403 `forbidden_origin` under `ServeAsync` with a `[[web.proxy]]` | The page's Origin is the dx dev server's | Add the dev server's origin to `AdditionalHubOrigins`, in Development only; never switch `RequireHubOrigin` off | [06](06-live-updates-with-signalr.md) |
| A hub mapped elsewhere has no Origin check and no session | The Backend package checks Origin only below `/api/hubs`, and the cookie is scoped to `/api` | Map it below `/api/hubs`, at `WireHubAttribute.GetPath(typeof(...))` | [06](06-live-updates-with-signalr.md) |
| A hub connection never closes | A hub type or `HubConnection` is captured inside one of its own handlers | Capture a `std::rc::Weak` instead | [06](06-live-updates-with-signalr.md) |
| Hubs that need sign-in keep trying with a session that is gone | `signalr::session_ended()` / `session_started()` were not called at sign-out and sign-in | Call them when the user signs out and in | [06](06-live-updates-with-signalr.md) |
| A hub method's null answer fails with `HubError::Decode` | The return value is required by default | Mark the return `[WireOptional]` | [06](06-live-updates-with-signalr.md) |
| A message sent from the backend never reaches the generated client | An untyped `Clients.All.SendAsync("name", ...)` is a string at run time, invisible to the mapper | Use typed hubs (`Hub<TClient>`) with a declared client interface | [06](06-live-updates-with-signalr.md) |
| A hub `send` fails while `invoke` works | `invoke` waits while the connection is being made; `send` fails at once unless connected | Use the generated methods, or call `send` only once connected | [06](06-live-updates-with-signalr.md) |
| A hub call fails with `Closed` | The call may have reached the hub | For something not safe to repeat, say so instead of retrying | [06](06-live-updates-with-signalr.md) |
| A user-facing hub error shows a generic message | Only a `HubException`'s own message reaches `HubError::message()` | Throw `HubException` with a sentence meant for the user | [06](06-live-updates-with-signalr.md) |
| A Dioxus runtime guard around hub handlers changes nothing | The SignalR client already runs every handler inside the application's runtime | Leave it out | [06](06-live-updates-with-signalr.md) |

## The frontend at run time

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| The page title never changes | Dioxus's `document::Title` runs a script the platform's Content-Security-Policy refuses | Use `codebrix_webplatform::browser::set_title` | [08](08-the-frontend-structure-routing-and-state.md) |
| A link to another frontend application does nothing useful | The router's navigation is for the application's own routes | Use a plain anchor: `a { href: "/sales" }` | [13](13-splitting-for-size-and-speed.md) |
| An inline `style` attribute is ignored | The site's Content-Security-Policy forbids inline styles | Use classes; set a value that varies at run time through the element's style object | [09](09-components-forms-and-styling.md) |
| A stylesheet or font from another site is refused | `default-src 'self'` allows only the site's own files | Bring the file into the site | [11](11-security-and-sign-in.md) |
| REST calls and hubs fail under `serve` | They need a running backend, and the dev server passes `/api` on only with a `[[web.proxy]]` table | Add the proxy table to the frontend's `Dioxus.toml` and run the backend | [03](03-project-architecture-and-the-build-program.md) |
| `serve` shows uncompressed files and no split pieces | dx answers the browser itself; it never compresses or splits | Build with `build` and look at the site the backend serves | [14](14-building-shrinking-and-deploying.md) |
| An old page or a stray `index.html` is served | An old built site sits in `wwwroot/`; the built frontend still wins, and the start-up warning names every clashing address | Delete the `wwwroot/` copies | [14](14-building-shrinking-and-deploying.md) |
| A file edited in `frontend-built/` shows the old content | Its `.br` and `.gz` copies still hold the old content, and they are what browsers get | Change the frontend and build again, or put your own file in `wwwroot/` with `FilePrecedence = WebRootWins` | [14](14-building-shrinking-and-deploying.md) |
| A link to `x.wasm.br` answers 404 | A compressed copy is never served under its own name | Ask for `x.wasm`; the backend picks the copy | [14](14-building-shrinking-and-deploying.md) |
| The opened query string is empty | `codebrix_webplatform::browser::capture_opened_query()` was not the first call in `main`, or the page was reached by a link inside the application | Make it the first call; a page reached by an internal link starts plainly | [08](08-the-frontend-structure-routing-and-state.md) |
| A new layer or model is made on every render | It was made in the component body | Make it in `use_hook` | [08](08-the-frontend-structure-routing-and-state.md) |

## Styling

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| cargo: "Asset at /assets/generated/tailwind.css doesn't exist" after materializing | The packaged Tailwind is not beside the build program, or it failed; `StylesheetMessage` says which | Reference the machine's host-tools package, build the build program, and materialize again | [Styling](add-ins/Styling.md) |
| The stylesheet is not found | It was named `asset!("/assets/tailwind.css")` | `asset!("/assets/generated/tailwind.css")` | [09](09-components-forms-and-styling.md) |
| Build commands refuse `Dioxus.toml` ("... so that setting cannot be used: remove it from the file") | `tailwind_input` or `tailwind_output` is set; the platform's Tailwind paths are fixed | Remove the setting | [09](09-components-forms-and-styling.md) |
| A class has no style | It was assembled at run time (`format!("bg-{color}-500")`), so Tailwind never saw it | Write every class name whole in the Rust source, as constants or exhaustive matches | [09](09-components-forms-and-styling.md) |
| A shared component renders unstyled in one frontend only | That frontend's `@source` glob does not reach the shared crate's files | Widen the `@source` line of its `tailwind.css` | [09](09-components-forms-and-styling.md) |
| Tailwind was installed with npm, or as a standalone program, and is not used | The platform brings its own Tailwind in the host-tools package's Styling dependency and never uses one on the machine | Nothing needs installing; no Node.js is involved | [Styling](add-ins/Styling.md) |
| The build machine has no Tailwind package | The package of the machine the site runs on was referenced, not the machine that builds it | Reference the package of the build machine (a Windows developer deploying to Linux needs the Windows x64 package) | [Styling](add-ins/Styling.md) |
| The Tailwind program does not start on Linux or macOS | NuGet records no file permissions | Set the execute permission before starting it; get its path from `TailwindTool.GetExecutablePath()` | [Styling](add-ins/Styling.md) |
| The application's font does not load in a named application | A relative `url()` in the stylesheet does not reach the fonts | Write the `url()` absolute, with the application's name in front (`/sales/assets/fonts/...`) | [09](09-components-forms-and-styling.md) |
| A drawn path vanishes under reduced motion | `motion-reduce:animate-none` leaves it at its starting dash offset | Add `motion-reduce:[stroke-dashoffset:0]` | [09](09-components-forms-and-styling.md) |
| A canvas color is lighter than the same color on the page | sRGB values were passed as if linear; the canvas clears with linear, premultiplied color | Keep linear values for GPU code beside the theme tokens | [09](09-components-forms-and-styling.md) |

## Splitting

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| The build is one file although splitting is on | `WasmSplit = true` without the `wasm-split` feature of dioxus in `Cargo.toml`, or the other way round, or nothing marked for splitting | Set both | [13](13-splitting-for-size-and-speed.md) |
| One `non_snake_case` warning per route | The router macro's generated names | Allow the lint in the module that holds the `Routable` enum and nothing else | [13](13-splitting-for-size-and-speed.md) |
| A page whose piece is downloading shows nothing | No `SuspenseBoundary` around the Router or the layout's Outlet | Add one, with a loading state | [13](13-splitting-for-size-and-speed.md) |
| A part waits for good; the console shows "Failed to load wasm-split module" | A piece that does not download is never reported to the code; `load()` never answers | Design the waiting state as what the visitor may see; only a reload tries again; run a time-out of your own if needed | [13](13-splitting-for-size-and-speed.md) |
| REST calls fail only in the split build | The splitter took a `format!` template the client uses out of the main file | Prove it in the page with a self-check of the main file's formatting | [13](13-splitting-for-size-and-speed.md) |
| "cannot find module or crate `wasm_split`" | `lazy_loader!` names `wasm_split` by path | Add `use dioxus::wasm_split;` in a module without the dioxus prelude | [13](13-splitting-for-size-and-speed.md) |
| A `lazy_loader!` does not compile | It takes a function of exactly one argument | Pass several values as a tuple or a struct, and none as `()` | [13](13-splitting-for-size-and-speed.md) |
| A split build fails because dx does not report its shared chunks | The FrontendBuilder and the host-tools package are of different versions | Use the same version for both | [13](13-splitting-for-size-and-speed.md) |
| The first lazy component downloads the code of every other | All `#[component(lazy)]` components share one piece | Put large parts behind a `LazyLoader` of their own | [13](13-splitting-for-size-and-speed.md) |
| A page pulls the engine into its own piece | A page module calls an engine function directly | Name the engine only in the loader's function; pass plain data | [15](15-graphics-animation-games-sound-and-charts.md) |

## Files

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| A file source answers 500, and the log says the stream "breaks the IFileSource contract" | `OpenReadAsync` gave a stream that is not readable and seekable, or not of the listed length | Fix the source: a `MemoryStream` over the bytes, or a `FileStream` | [07](07-files-downloads-and-generated-documents.md) |
| Start-up: "The file sources the backend X declares ([assembly: WireFileSource]) cannot be used: ..." | The type on a line is not a class implementing `IFileSource` with a public parameterless constructor, its constructor throws, or the name breaks a rule or is used twice | Do what each line of the message says; give the source a `Name` of its own when needed | [07](07-files-downloads-and-generated-documents.md) |
| "[assembly: WireFileSource]: the type named on the line cannot be read" | The source type's assembly is not beside the backend assembly | Point `AssemblyPath` at the backend's build output, or name the assembly in `BackendMapOptions.ReferencePaths` | [07](07-files-downloads-and-generated-documents.md) |
| A file-source file answers 404 | Names are compared exactly (`A.png` is not `a.png`) | Use the generated `url(name)` / `bytes(name)` rather than building the address by hand | [07](07-files-downloads-and-generated-documents.md) |
| The generated file-source functions answer 404 | `ServeFileSources` was switched off, or the source is in `ExcludedFileSources` | Serve those addresses yourself, or call your own action's generated functions | [07](07-files-downloads-and-generated-documents.md) |
| A second file source from the same type is missing | Two exactly alike `[assembly: WireFileSource]` lines: the compiler keeps one | Give the two sources two names | [07](07-files-downloads-and-generated-documents.md) |
| BackendMapper reports a controller routed below `/api/file-sources` | Those addresses are the platform's | Give the action another route | [07](07-files-downloads-and-generated-documents.md) |
| A download is not compressed with `CompressResponses = FileAnswers` | `FileAnswers` compresses the answers of `[WireFile]` actions only (and never PNG, ZIP, PDF, WOFF2 or a `CanSeek` answer) | Mark the action `[WireFile]`, or let a proxy compress it | [14](14-building-shrinking-and-deploying.md) |
| JSON answers are not compressed | `FileAnswers` does not compress JSON, on purpose | Use `FileAnswersAndJson` after reading THE RISK; never add `UseResponseCompression` of your own on top | [14](14-building-shrinking-and-deploying.md) |
| One user's file stays in the browser's cache | A `<name>_bytes` answer may be stored | Answer one user's data with `Cache-Control: no-store`; answer a public file with an ETag | [07](07-files-downloads-and-generated-documents.md) |
| A generated download breaks off with half a file | A streamed file cannot turn into an error answer once its first byte is sent | Load the data before the headers are set; answer a bad request with the error body | [07](07-files-downloads-and-generated-documents.md) |
| The same model or sound file is requested every time a scene opens | The client reads a file answer with the fetch cache mode "no-cache": the browser revalidates on each request | Keep the bytes for the life of the page | [Graphics3D](add-ins/Graphics3D.md) |

## The GPU

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| `use_gpu()` panics | The component is not inside a `WebGpuBoundary` (the boundary's own component cannot read it, only its children) | Put the component inside the boundary | [15](15-graphics-animation-games-sound-and-charts.md) |
| Content that needs WebGPU still appears, broken, where it is missing | It sits beside a `WebGpuBoundary` instead of inside it | Move it inside; only the children are left out | [WebGpu](add-ins/WebGpu.md) |
| `set_page_gpu_options` has no effect | It was called below the first `WebGpuBoundary`, or after one appeared | Call it at the top of the root component, in `use_hook` | [WebGpu](add-ins/WebGpu.md) |
| The browser is asked for an adapter twice | `wgpu::util::is_browser_webgpu_supported()` was probed before `GpuContext::request()` | Let the one request's error be the answer (a deliberate probe before downloading a GPU piece is the one exception) | [WebGpu](add-ins/WebGpu.md) |
| A layer wipes the layers below it | It clears (`LoadOp::Clear`, or a render pass begun with a clear color) | Pass `None`: the host clears; layers load | [WebGpu](add-ins/WebGpu.md) |
| Colors are too light or edges are wrong | Color was sRGB-encoded in a shader, or not premultiplied | Write linear, premultiplied color; the view encodes | [WebGpu](add-ins/WebGpu.md) |
| A frontend's own `wgpu` line fails to build | It needs native-backend crates the bundle does not carry | Add `default-features = false` | [WebGpu](add-ins/WebGpu.md) |
| "`graphics_frame` does not live long enough" | A block ends with `if let` / `match` on a `RenderPass` as its last expression | End it with a semicolon, or bind the pass with `let` | [WebGpu](add-ins/WebGpu.md) |
| An error is not there right after the call that caused it | The browser hands an uncaptured error over when the device next does work, a frame or so later | Await `validate(..)` where the verdict is needed at once | [WebGpu](add-ins/WebGpu.md) |
| Errors stop reaching some readers | An uncaptured-error handler or device-lost callback was installed directly; WebGPU keeps one of each per device | Subscribe instead: `gpu.subscribe_errors()`, or a `GraphicsContext`'s `take_errors()` | [WebGpu](add-ins/WebGpu.md) |
| A console warning for every uncaptured WebGPU error | Chrome also writes each one to the console, handler or not | Expected; the subscriptions still receive it | [WebGpu](add-ins/WebGpu.md) |
| A factory call "succeeded" but nothing draws | Factories return the object; the error is queued | Read `take_errors()`, or await `validate` / `build_checked` / `try_create_shader` | [WebGpu](add-ins/WebGpu.md) |
| 3D drawn into a canvas frame has no depth | The canvas host has no depth texture | Keep a `CanvasFrameTarget` and begin with `begin_canvas_frame_on`, or pass a depth texture of your own; clear depth with `Some(1.0)` | [Graphics3D](add-ins/Graphics3D.md) |
| Translucent parts with only sky behind them disappear | The skybox was drawn after all the models | `end_opaque`, then the skybox, then `end_blended` | [Graphics3D](add-ins/Graphics3D.md) |
| `material_mut` or `set_material_texture` returns an error | The model already has an instance, a clone or a draw | Change materials right after loading | [Graphics3D](add-ins/Graphics3D.md) |
| `set_pipeline` panics with a mismatch | A pipeline of your own is kept for one target format on a target whose multisampling a control switches | Keep one pipeline per `pass.target().formats()`, built with `.with_sample_count(..)` | [Graphics3D](add-ins/Graphics3D.md) |
| The bloom halo vanishes at 4 samples | Bloom ran before the target's last scene pass | Bloom after the last scene pass, then tone map | [Graphics3D](add-ins/Graphics3D.md) |
| The water surface does not draw | It reads the scene behind it, which only an offscreen target allows | Draw the scene into a `HeadlessRenderTarget` with `Depth32Float` depth | [Graphics3D](add-ins/Graphics3D.md) |
| A page opened at `?t=12` does not show second 12's pose | `update_to`'s first call only records the time | Use `update_to_since_zero` (or `update_all_to_since_zero`) | [Graphics3D](add-ins/Graphics3D.md) |
| `load_model` refuses a `.glb` or `.gltf` file | It reads the package's model-data format only | Read glTF with `GltfDocument::parse` and a `GltfModelSet` | [Graphics3D](add-ins/Graphics3D.md) |
| Shared textures are decoded and uploaded several times | One `GltfModelSet` per model | Keep one set per scene, with the same base address for `external_files` and `add` | [Graphics3D](add-ins/Graphics3D.md) |
| Model data written in .NET is refused by the crate | Writer and reader are of different major format versions | Use the same release of the Graphics package on both sides | [Graphics3D](add-ins/Graphics3D.md) |
| Occlusion queries are refused | The browser backend drops a pass's occlusion query set, and the whole frame would fail | Leave them out | [Graphics3D](add-ins/Graphics3D.md) |
| GPU timings are missing in some browsers | Not every browser or adapter grants `TIMESTAMP_QUERY` | Ask for it as an optional feature, check `has_feature`, show CPU numbers only where it is missing | [Graphics3D](add-ins/Graphics3D.md) |
| A frame fails while reading back a buffer | A copy into a buffer that is being mapped | Check `map_state() == BufferMapState::Unmapped` first | [Graphics3D](add-ins/Graphics3D.md) |
| Sprites are the wrong size on a high-density screen | The batch works in device pixels | Begin with `Affine2::from_scale(Vec2::splat(frame.info.surface_ratio()))` to draw in CSS pixels | [WebGpu](add-ins/WebGpu.md) |
| A full-window canvas on a very large screen draws at the wrong scale | Its surface was made smaller than the device's largest texture allows | Scale by `frame.info.surface_ratio()`, not `pixel_ratio` | [WebGpu](add-ins/WebGpu.md) |
| Mouse look stands still under pointer lock | `dx` and `dy` come from positions, which stand still under a lock | Read `movement_x` and `movement_y`, and lock the canvas itself | [WebGpu](add-ins/WebGpu.md) |
| A key handler around the canvas blocks typing elsewhere | Key presses were stopped on an element around the canvas | Claim keys from a layer (`claims_key`, `KeyClaims`); the canvas does it only while focused | [WebGpu](add-ins/WebGpu.md) |
| A canceled pointer counts as a click | A canceled pointer arrives as `PointerUp` with `cancelled: true` | End the drag, but count no click or tap | [WebGpu](add-ins/WebGpu.md) |
| Code that builds `CanvasInput`, `FrameInfo` or an options struct stops compiling after an update | The types gain fields | Use `..` in patterns and `..Default::default()` in literals | [WebGpu](add-ins/WebGpu.md) |
| An animation does not pause with the canvas | A layer reads a clock of its own (a performance timer, a frame counter) | Set the session's time from `frame.info.time`; `frame.info.timestamp_ms` is never paused or scaled | [Animation](add-ins/Animation.md) |
| A picture-target layer shows the previous frame | `AnimationLayer::to_picture` is listed above the layers that read it | List it below them | [Animation](add-ins/Animation.md) |
| Only part of an SVG symbol shows | It has no width, height or viewBox and is drawn around (0, 0) | Set `shape.source = svg.natural_source()` | [Animation](add-ins/Animation.md) |
| A checkpointed stroke set never draws from its cache | Something that changes every frame is drawn below it | Draw changing things above the painting | [Animation](add-ins/Animation.md) |
| Frames slow down with many blended groups | Each group with a mix blend mode copies the target below it | Use mix blend modes on a few groups, not hundreds | [Animation](add-ins/Animation.md) |
| Text made before its font is registered fails | The crates use only fonts registered from bytes; there is no system font and no fallback font | Register the application's fonts first; supplying your own fonts is intended and supported | [Animation](add-ins/Animation.md) |
| A headless browser loses the WebGPU device at once | It was started without the switches WebGPU needs | Run it with the switches the SoundAndPicture sample's MAINTAINER-README.txt gives (A RUN WITHOUT A SCREEN); a layer that checks `lost_reason()` reports the loss | [PlayTest canvas pages](playtest/canvas-audio-and-evidence.md) |

## Audio

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| No sound before the first click, tap or key | Browsers allow audio only after a user action; the engine reports `NotStarted` and keeps the timeline on frame time | Expected; say so on the page and offer a button that calls `engine.start()` | [15](15-graphics-animation-games-sound-and-charts.md) |
| A canvas stands still once an audio engine exists | Its clock follows the shared timeline, which has not started or is interrupted | Start the sound from a user action, or `set_follows_timeline(false)` on a clock that must run on frame time | [15](15-graphics-animation-games-sound-and-charts.md) |
| A one-off sound queued before the click never plays | Its time had passed when audio started (a `SoundDropped` event) | Expected by the late-start policy; place loops and streams on the timeline instead | [Audio](add-ins/Audio.md) |
| A stream is silent | Its request loop never answers; an `OggStream` plays only what it is handed | Answer every `FetchRange` and `StreamFrom` from the backend | [Audio](add-ins/Audio.md) |
| A replay after a seek is never answered | The request loop was left when the track ended | Keep the loop until `next_requests()` gives `None`; `stop()` or `close()` the stream when done | [Audio](add-ins/Audio.md) |
| The whole file downloads again at every seek and loop | The stream was switched to open-ended reads | Leave a seekable file on its default bounded reads | [Audio](add-ins/Audio.md) |
| A streamed track fails, or a file change mixes two files | The track is a byte array built per request, without an ETag, or `application/octet-stream` | A `[WireFile(CanSeek = true)]` action returning the file as `audio/ogg` with an ETag | [Audio](add-ins/Audio.md) |
| An effect starts late, or a loop has a gap | MP3 encoder padding | FLAC for effects, Ogg/Vorbis for long tracks | [Audio](add-ins/Audio.md) |
| A positioned sound does not move | The file is stereo; the panner places one point | Use mono files for positioned sounds | [Audio](add-ins/Audio.md) |
| Everything is updated twice a frame | The engine is driven from two loops (`tick()` and `run_frame_loop()`) | One loop: `tick()` from the application's frame loop, or `run_frame_loop()` when it has none | [Audio](add-ins/Audio.md) |
| A raw stream keeps playing after `finish_input()` | That call only says no more samples are coming | `stop(at)` or `close()` to silence it | [Audio](add-ins/Audio.md) |
| A stream plays on after its page is left | The page lost the stream's handle | Stop what a page started when it is left; find it with `playing()`, or `stop_all()` | [Audio](add-ins/Audio.md) |
| The picture trails (or leads) the sound by a steady amount on one device | The reported output delay or the display path | `set_application_offset` (late by 80 ms: +0.080), best set by the user against a click track | [Audio](add-ins/Audio.md) |
| A sound's computed position is wrong | A start "now" is scheduled the schedule lead later | Read `sound_position(id)`, or `sound_timing(id)`'s `start_time` | [Audio](add-ins/Audio.md) |
| A fade-in is over before the stream is heard | The fade ran from "now" while the bytes were still on the way | `fade_in_at_start(seconds)` | [Audio](add-ins/Audio.md) |
| Pausing music leaves a gap on resume | It was stopped and played again, which reopens the stream | `OggStream::pause(at)` / `resume(at)`, or `pause_sound` / `resume_sound` | [Audio](add-ins/Audio.md) |
| Sounds keep cutting out | `seek()` is called every frame; each real seek stops the sounds that sound | Follow `now()` / `time_at_frame()`; seek only to jump | [Audio](add-ins/Audio.md) |
| The engine reports an interruption you did not cause | `audio_context()` was suspended, resumed or closed directly | Use the engine's `pause()` and `resume()` | [Audio](add-ins/Audio.md) |
| Cued sounds keep playing after a seek | A seek neither starts the sounds of points it jumps over nor stops those already playing | Call `stop_cued_sounds()` after the seek if they must stop | [15](15-graphics-animation-games-sound-and-charts.md) |
| Speed applies twice | Several clocks were made the controller; only the newest controls, and the others' speed applies on top | Make exactly one clock the controller | [15](15-graphics-animation-games-sound-and-charts.md) |

## Games

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| Nothing is drawn and the game's sounds stop | The `GameHost` was dropped while its canvas showed it; the layer holds it weakly | Make it with `use_hook`, or keep it in application state | [GameEngine](add-ins/GameEngine.md) |
| The game canvas is empty | The canvas has no size; the surface follows its displayed size | Give `canvas_class` a CSS size | [GameEngine](add-ins/GameEngine.md) |
| Only a key starts the game | The start gate's hit region is not drawn on the opening screen | Draw the region, with that id, every waiting frame | [GameEngine](add-ins/GameEngine.md) |
| No sound or gamepad before the game starts | Neither starts before the first click, tap or key, and a gamepad press cannot start them | Expected; start the game from a click, tap or key | [GameEngine](add-ins/GameEngine.md) |
| Fullscreen, pointer lock or a link from a gamepad press is refused | The browser needs a click, tap or key | Ask from a click or key; `on_page_request_refused` / `on_link_refused` tell the game | [GameEngine](add-ins/GameEngine.md) |
| Actions read stale input or lose edges | `map.update(&mut engine.input, step.delta_seconds)` is not called first in every fixed step, or is called twice | Call it once, first, in every fixed step | [GameEngine](add-ins/GameEngine.md) |
| An input event counts twice | The per-frame input lists are read in both `on_fixed_update` and `on_frame` | Read input where the rule runs, or use the action map | [GameEngine](add-ins/GameEngine.md) |
| Collisions, timer ticks or music events go missing | The engine's queues are bounded and were not drained | Drain `take_contacts()`, `take_ticks()`, `take_events()` and the rest every step or frame | [GameEngine](add-ins/GameEngine.md) |
| A respawned sprite stops at the first wall | The sweep treats the jump as a fast move | Call `collisions.forget_motion(ColliderOwner::Sprite(id))` after placing it | [GameEngine](add-ins/GameEngine.md) |
| A sprite does not collide | Its collision type is `None`, the default | `set_collision_type(TileCollisionType::Blocking)`, or a frame whose region carries one | [GameEngine](add-ins/GameEngine.md) |
| Music advances twice while paused | `music.update` is called in `on_paused_frame`; the engine already runs the music director | Remove the call; duck or pause the music instead | [GameEngine](add-ins/GameEngine.md) |
| Timers run on the opening screen | `run_world_while_waiting` is true by default | Start time-limited things in `on_started`, or set the flag false | [GameEngine](add-ins/GameEngine.md) |
| Text is not drawn and one warning is logged | Text was drawn before its font was added | Add fonts first; show the canvas after the font is in | [GameEngine](add-ins/GameEngine.md) |
| A text box is placed wrong, or `text()` does not wrap | A box's point is its top-left corner; only `text_box` wraps | Place boxes by their corner; use `text_box` for wrapping | [GameEngine](add-ins/GameEngine.md) |
| `host.with_engine` or `with_game` answers `None` | It was called inside a `Game` callback, while the host is busy | Use the `&mut Engine` the callback has | [GameEngine](add-ins/GameEngine.md) |
| The game's own layers are covered | Layers under the engine's while `clear_color` is opaque | `clear_color = Color::TRANSPARENT` | [GameEngine](add-ins/GameEngine.md) |
| The music stays quiet | A `push_duck` handle was not released | Release it, or `clear_ducks()` | [GameEngine](add-ins/GameEngine.md) |
| A compressed Tiled layer is refused as a format error | Its data does not come to exactly its cells, or a zstd window is larger than the layer allows | Re-save the map in Tiled | [GameEngine](add-ins/GameEngine.md) |
| A replay differs from the original | Gameplay used an unseeded random number generator | Use a seeded generator of the game's own and keep its state in the save | [GameEngine](add-ins/GameEngine.md) |
| A `match` on an engine enum stops compiling after an update | The engine's enums are `non_exhaustive` | Add a `_` arm; treat `ButtonCancelled` as a cancel | [GameEngine](add-ins/GameEngine.md) |
| A deal stops after its first card | The table holds its steps until its events are taken | Drain `table.take_events()` every frame, or set `hold_steps_until_events_taken = false` | [CardsAndDice](add-ins/CardsAndDice.md) |
| Every card shows the placeholder | The artwork store's GPU layer is missing | Put `artwork.gpu_layer()` under the engine's layer (`GameCanvas`'s `under`) | [CardsAndDice](add-ins/CardsAndDice.md) |
| Card artwork answers 404 | Wrong case, a leading "/" or the resource prefix in the name, or the `[assembly: WireFileSource(...)]` line is not on the backend assembly | Use the catalog keys exactly ("playing/traditional/AS.svg"); put the line on the backend assembly | [CardsAndDice](add-ins/CardsAndDice.md) |
| Dice labels are not drawn | No label font; there is no system font | Set `table.label_font` to a font key the game added | [CardsAndDice](add-ins/CardsAndDice.md) |
| Preparing card keys fails with "not loaded" | Their documents were not loaded | Load first, then prepare | [CardsAndDice](add-ins/CardsAndDice.md) |
| A drag is not canceled while paused | `cards.update` is called only from `on_frame` | Call it once per frame from `on_paused_frame` too, never from `on_fixed_update` | [CardsAndDice](add-ins/CardsAndDice.md) |

## Charts

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| The plot has no text | No font is registered yet, or a family name is not registered; `get_last_plot_error()` says so | Register fonts from bytes before the plot shows, or invalidate after registering | [Plotter](add-ins/Plotter.md) |
| Bold titles are drawn regular | No "&lt;family&gt; Bold" is registered | Register the bold face as "&lt;family&gt; Bold", or give a resolver | [Plotter](add-ins/Plotter.md) |
| A change to the model shows nothing | There is no change notification | `invalidate_plot(true)` for data, `false` for the look, after every change | [15](15-graphics-animation-games-sound-and-charts.md) |
| A panic that says "the shared plot model is borrowed" | A closure that runs inside the model called `read`, `update` or `borrow` on its own `SharedPlotModel` | Use `try_read` / `try_update` there, or capture what it needs by value | [Plotter](add-ins/Plotter.md) |
| The view resets on every render | The model is built in the component body | `let model = use_hook(\|\| SharedPlotModel::new(build()))` | [Plotter](add-ins/Plotter.md) |
| A component with a `SharedPlotModel` property "does not update" | Handles are equal by identity | Call `invalidate_plot` after a change; hand a new handle only to show another model | [Plotter](add-ins/Plotter.md) |
| The plot is invisible | `PlotCanvas` fills the element its `class` sizes, and that has no height | Give the class a height (`h-96`, `h-[500px]`) | [Plotter](add-ins/Plotter.md) |
| An axis struct literal does not compile | The common members are one level down | `LinearAxis::new(AxisPosition::Left)`, or nest `AxisCommon { .. }` | [Plotter](add-ins/Plotter.md) |
| `actual_minimum()` or `plot_area()` is NaN or empty | They are read before an update or render | `model.update(true)` first (and render for geometry) | [Plotter](add-ins/Plotter.md) |
| A bar series reports an update error | A `BarSeries`' X axis is the value axis and its Y axis the category axis | Put the category axis at the bottom for columns, on the left for bars | [Plotter](add-ins/Plotter.md) |
| Polar points land in the wrong place | They are `DataPoint(x = magnitude, y = angle)` | Swap the values | [Plotter](add-ins/Plotter.md) |
| Math text shows a literal caret | The braces are required | `x^{2}`, not `x^2` | [Plotter](add-ins/Plotter.md) |
| Dates plot far off the axis | A `DateTimeAxis` plots day numbers, not Unix seconds | `DateTimeAxis::to_double` / `to_double_utc` / `create_data_point` | [Plotter](add-ins/Plotter.md) |
| A label format is refused and the label falls back | The format cannot be translated ("C2", "D", "X", an unclosed quote) | Use a translatable format, or a `label_formatter` closure | [Plotter](add-ins/Plotter.md) |
| Hit-testing finds nothing | The model was never rendered | Render (the plot layer does) before hit-testing | [Plotter](add-ins/Plotter.md) |
| The plot steals the wheel in a long page | It claims the wheel over the plot area | `leave_wheel_to_page` (Ctrl and the wheel then zoom) | [Plotter](add-ins/Plotter.md) |
| A `PlotLayer` on a canvas of your own never redraws | The canvas idles and nobody asked for a frame | `layer.attach(&layers)`, and take the canvas's properties from `layer.canvas_settings()` | [Plotter](add-ins/Plotter.md) |
| `export_png` fails | It runs outside a `WebGpuBoundary`, where there is no context | Put the exporting component inside a boundary | [Plotter](add-ins/Plotter.md) |
| An SVG export has no text | `SvgExporter`'s `text_measurer` is `None` | Give it the plot's `FontTextMeasurer` | [Plotter](add-ins/Plotter.md) |
| Eased pan and zoom do nothing | The page paused its own canvas clock; an eased command waits until it moves | Resume or step the clock, or turn `eased_view` off while paused | [Plotter](add-ins/Plotter.md) |
| Animations of a model shown twice end at once | Two views drive one model's clock | Give each view its own `AnimationViewId` and `advance_animation_clock` | [Plotter](add-ins/Plotter.md) |
| Values on a logarithmic axis are missing | Values at or below zero cannot be shown and are left out | Expected: only values above zero can be shown on a logarithmic axis | [Plotter](add-ins/Plotter.md) |
| A live plot keeps streaming after its page's clock is paused | A paused canvas clock does not stop a hub stream | Stop the stream: cancel its task, which tells the backend to stop | [15](15-graphics-animation-games-sound-and-charts.md) |

## Tests

| What you see | Cause | Fix | Read |
| --- | --- | --- | --- |
| A browser test fails because no browser is installed | A missing browser fails by default | `WhenMissing = MissingBrowser.Skip`, or `--missing-browser skip` | [PlayTest](playtest/README.md) |
| The test program does not know the PlayTest switches | `UseMicrosoftTestingPlatformRunner` is missing from the test project | Add it | [PlayTest getting started](playtest/getting-started.md) |
| A test with `[PlayTestBrowser]` fails with a message | It is on a plain `[Fact]` or `[Theory]` | Use `[PlayTestFact]` / `[PlayTestTheory]` | [PlayTest getting started](playtest/getting-started.md) |
| The launch fails with the frontend-built message | The frontend was not built | Build it (or use `EnsureFrontendBuilt`), and relaunch after a rebuild | [PlayTest getting started](playtest/getting-started.md) |
| The backend under test behaves like production | It runs in Production unless `EnvironmentName` says otherwise | Set `EnvironmentName` | [PlayTest getting started](playtest/getting-started.md) |
| A selector with "text=", "xpath=", "&gt;&gt;" or ":has-text" is refused | Selector strings are CSS only | Use the `GetBy...` locators | [PlayTest locators](playtest/locators-actions-and-assertions.md) |
| An action fails at once on a locator | It matches several elements, and strict mode refuses | Use `First` / `Nth`, or narrow the locator | [PlayTest locators](playtest/locators-actions-and-assertions.md) |
| A test asserts before the page has rendered | The page renders after the load state | Assert with `Expect`, which retries | [PlayTest locators](playtest/locators-actions-and-assertions.md) |
| An action times out after a dialog | A dialog handler never answers | Answer in the handler, or register none (dialogs are then dismissed) | [PlayTest forms and dialogs](playtest/forms-input-dialogs-and-files.md) |
| Clipboard tests interfere with each other | One browser has one clipboard | Do not run them in parallel on one browser | [PlayTest forms and dialogs](playtest/forms-input-dialogs-and-files.md) |
| `app.WebGpu` is empty | It was read before the case's browser launched | Open a page first, or await `app.GetWebGpuAsync(browser)` | [PlayTest canvas pages](playtest/canvas-audio-and-evidence.md) |
| Screenshot comparisons fail on another machine | Pixel-exact comparison with pictures from another machine or run | Assert statistically with `PixelStats` | [PlayTest canvas pages](playtest/canvas-audio-and-evidence.md) |
| An audio test fails on one machine only | It asserts an exact audio sample rate | Do not assert the sample rate | [PlayTest canvas pages](playtest/canvas-audio-and-evidence.md) |
| A test passes in Chrome and fails in Firefox | Firefox lacks a capability the test needs | Name Chrome and Edge in `[PlayTestBrowser]` for that test | [PlayTest canvas pages](playtest/canvas-audio-and-evidence.md) |
| Layout assertions assume another window size | The default viewport is 1920 x 1080 (1080 x 1920 in portrait) | Assert against that viewport, or set your own | [PlayTest network and environment](playtest/network-state-and-environment.md) |
| CI reports success with nothing tested | "Zero tests ran" with exit code 0 | Treat zero tests as a failure in CI | [PlayTest](playtest/README.md) |
| A hub test talks to the "offline" stand-in | The test connected before `FakeHub::install` | Install the fake first; installing closes and forgets an existing connection | [12](12-testing-your-web-application.md) |
| PlayTest is a dependency of the application | The package was referenced from an application or backend project | Reference it from test projects only | [PlayTest](playtest/README.md) |

## Checklist

- [ ] The build program's `check` passes on every machine that builds the frontend
- [ ] Every add-in is referenced from the build program, registered before `MaterializeAsync`, and pins the same platform version as the FrontendBuilder
- [ ] The frontend's `Cargo.lock` is committed with its marker line on the third line, and nothing the build writes is committed
- [ ] The backend's contract materializes with no gaps: every reference type declares nullability, every action declares its success answer and who may call it
- [ ] The pipeline runs `UsePlatformBackend` before your own `UseRouting`, authentication and authorization
- [ ] Every hub is mapped below `/api/hubs`; the dev server's origin is listed in `AdditionalHubOrigins` in Development only
- [ ] Every class name appears whole in the Rust source, and the stylesheet is `asset!("/assets/generated/tailwind.css")`
- [ ] A split application has a `SuspenseBoundary` and calm waiting states that may be what the visitor sees
- [ ] Every component that calls `use_gpu()` is inside a `WebGpuBoundary`, and layers load rather than clear
- [ ] There is one audio engine per page, driven from one loop, and one clock controls the timeline
- [ ] Game hosts and plot models are made in `use_hook`, and every canvas has a CSS size
- [ ] CI treats "Zero tests ran" as a failure

---

**Where to go next**

- [17 - Reference applications](17-reference-applications.md) - the next chapter: complete applications to compare yours against
- [15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) - the add-ins most of the GPU, audio, game and chart entries come from
- [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) - crate bundles, crate modes and the build's own folders
- [CodeBrix.WebPlatform on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - the `AGENT-README.txt` whose pitfalls list this chapter condenses
