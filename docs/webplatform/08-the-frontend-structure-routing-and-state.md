<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › The frontend: structure, routing and state</sub>

# The frontend: structure, routing and state

**By the end of this chapter you will be able to write a CodeBrix.WebPlatform frontend application from its first line: a `main.rs` that sets the platform up before any request, a router with layouts, a not-found page, guarded pages and links between applications, state kept in signals, context and global signals, data loaded from the backend with every state rendered, and the few places where Rust reaches the browser directly.** Every recipe is taken from a working sample application, with the file it came from linked so you can read the rest of it.

A CodeBrix.WebPlatform frontend is written in Rust with Dioxus and compiled to WebAssembly. Keeping JavaScript out of the frontend is a goal of the framework: the only JavaScript in the page is the glue the Rust toolchain generates to connect WebAssembly to the browser, and nothing in the platform uses, installs or talks to Node.js. When a frontend needs something from the browser, it reaches it from Rust, through the platform's shared crate or the browser bindings (`web-sys`, `js-sys`, `wasm-bindgen`), never through script of its own and never through script generated from text at run time.

The platform supplies the REST client, the SignalR client and the browser helpers every frontend needs. It deliberately supplies no interface components (forms, dialogs, toasts, icons) and no session handling: those belong to the application. This chapter shows how the samples write the structure and the state; [09 - Components, forms and styling](09-components-forms-and-styling.md) shows the screens.

## The words you will meet

A C# developer new to Rust in the browser meets a handful of framework ideas over and over. Each is introduced properly where it first appears below; this table is the map.

| Term | What it is |
| --- | --- |
| Component | A Rust function marked `#[component]` that returns an `Element`; its parameters are its props, and its markup is written in the `rsx!` macro |
| Props | The values a parent passes to a component; Dioxus compares them to decide whether to draw the component again, so a prop type implements `PartialEq` |
| Hook | A `use_...` call inside a component; it is made in the same order on every render and keeps its value between renders |
| Signal | A value a component reads and writes (`use_signal`); reading it while rendering subscribes the component, so a change draws it again |
| Global signal | A signal declared once with `Signal::global`, which any component or function can read and write |
| Memo | A value worked out from signals (`use_memo`), recomputed when they change |
| Effect | Code that runs after a render and again when the signals it read change (`use_effect`) |
| Resource | An asynchronous call held by a component (`use_resource`), run again when the signals it reads change |
| Context | A value provided once (`use_context_provider`) and read by any component below the provider (`use_context`) |
| Route enum | One Rust enum deriving `Routable`: each variant is a page, its attributes give the address and the layout |
| Task | Asynchronous work started with `spawn`, owned by the component that started it |

## How a frontend is organized

A frontend is a Rust crate in its own folder, with its own `Cargo.toml`. [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) covers the folder layout, the `Cargo.toml`, `Dioxus.toml` and `index.html`, and what the build writes. Inside `src/`, the WorkSite sample keeps one module per role, declared at the top of [its `main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
//! The WorkSite web frontend: a single-page application written in Rust with Dioxus, compiled
//! to WebAssembly, styled with Tailwind CSS, talking to the .NET backend over REST (the client
//! code generated in `generated`) and SignalR (the platform's client, with the features in `live`).

mod api;
mod components;
mod generated;
mod layouts;
mod live;
mod pages;
mod platform;
mod routes;
mod state;
mod util;
```

Notice the `//!` comment at the top: the family's convention is one such comment on every module saying what it is. The roles are worth copying as they are.

| Module | What it holds |
| --- | --- |
| `api` | The doorway to the generated REST contract, plus the application's helpers |
| `generated` | The client code the build generates from the backend (build output) |
| `components` | Reusable interface pieces |
| `layouts` | The frames pages render in |
| `pages` | One module per page, split into `public` and `app` |
| `live` | What the application does with the SignalR hubs |
| `state` | Application-wide signals |
| `util` | Pure helpers with no browser or framework dependency |
| `platform` | The few browser calls that are the application's own |
| `routes` | The route enum |

The split that matters most is `util`. Everything in it is plain Rust, so `cargo test` runs it on the build machine with no browser:

```rust
//! Pure helpers with no browser or framework dependency. Everything here is unit-tested on the
//! host with `cargo test`.

pub mod colors;
pub mod dates;
pub mod format;
pub mod query;
pub mod report;
pub mod validate;
```

That listing is [WorkSite's `util/mod.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/mod.rs). Notice the rule it implies: anything that decides something goes into a pure function there, or into a plain function inside its feature module, and the components stay thin. [12 - Testing your web application](12-testing-your-web-application.md) shows the native tests that rule makes possible.

## main.rs and the one set-up call

Every frontend starts the same way: a `main` that launches one root component, and a root component that sets the platform up, links the stylesheet and the icon, and renders the router.

### The smallest main.rs

This is the start of the sales application in [ApplicationSplitter's `frontends/sales/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/main.rs), complete:

```rust
//! The sales application of the ApplicationSplitter sample, served below /sales and built with
//! bundle splitting: each page's code is a piece of WebAssembly the browser downloads when the
//! page is first opened (see `routes`), and smaller pieces are split off by hand (see `lazy`).
//! A light theme: white cards on a pale grey page, with emerald as the one accent colour.

mod components;
mod data;
mod format;
mod generated;
mod layout;
mod lazy;
mod pages;
mod routes;
mod selfcheck;

use dioxus::prelude::*;

use crate::routes::Route;

/// The stylesheet the platform generates with Tailwind (build output, in assets/generated/).
const TAILWIND_CSS: Asset = asset!("/assets/generated/tailwind.css");
/// The site icon (the CodeBrix icon as an .ico file). Served without a hash suffix, at the fixed
/// path `index.html` also links, so the browser finds it before the application has started.
const FAVICON: Asset = asset!("/assets/favicon.ico", AssetOptions::builder().with_hash_suffix(false));

fn main() {
    dioxus::launch(App);
}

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

Read it from the bottom up, because each line introduces a framework idea:

- `#[component] fn App() -> Element` declares a **component**: a function that returns markup. Its markup is written in `rsx!`, where `name { ... }` is an element or another component, `key: value` sets an attribute or a prop, and a string literal is text.
- `use_hook(...)` is a **hook**. Its closure runs once, on the component's first render, and its result is kept for the life of the component. That is what makes it the right place for one-time set-up.
- `asset!(...)` names a file the build copies into the site; the constant is its address. The stylesheet is the build's generated Tailwind file, always at `/assets/generated/tailwind.css`.
- `document::Stylesheet` and `document::Link` put a `<link>` element into the page's head, from Rust.
- `Router::<Route> {}` renders whichever page the address names, from the route enum in `routes.rs`.
- `dioxus::launch(App)` starts the application with `App` as its root.

The icon is declared without a hash suffix so its address is the fixed one `index.html` also links, which lets the browser find it before the WebAssembly has started.

### The set-up call and what the backend declares

The REST client and the SignalR client must know the backend's request marker, and where an expired session is renewed, before the first request goes out. The application never types either value. The backend declares them (`[assembly: WireRequestMarker]` and `[WireSessionRefresh]`, covered in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md)), and the build generates a `configure_platform` function that carries them. The root component calls it in a hook, before anything else.

A frontend with sign-in hands that call two functions of its own: what to do when a session is renewed, and what to do when it ends. This is the root component of [WorkSite's `main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
fn main() {
    dioxus::launch(App);
}

#[component]
fn App() -> Element {
    // The platform's REST and SignalR clients, set up for this backend (its request marker and
    // session refresh are generated from it) with what WorkSite does when a session is renewed
    // or ends. On the first render, before any request.
    use_hook(|| generated::configure_platform(session::update_user, session::session_ended));
    use_hook(platform::prepare_document);
    // Ask once who is signed in; nothing else renders until the answer arrives.
    use_future(|| async { session::load().await });
    let loading = use_memo(|| *SESSION.read() == Session::Loading);

    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        document::Link { rel: "icon", r#type: "image/svg+xml", href: FAVICON }
        document::Meta { name: "description", content: "WorkSite: record the hours you work for clients and projects, and see where your time goes." }
        document::Meta { name: "theme-color", content: "#4f46e5" }
        if loading() {
            StartupSplash {}
        } else {
            Router::<Route> {}
        }
        Toaster {}
    }
}
```

Notice three things. The set-up call comes first, then a second hook that prepares the document (shown under [Reaching the browser from Rust](#reaching-the-browser-from-rust)). `use_future` starts an asynchronous task when the component first renders. And `use_memo` derives a value from a signal - here, whether the session is still loading - so the markup can hold the router back until the server has answered; the splash itself is shown below. `if` inside `rsx!` renders one branch or the other.

The generated function itself is build output in `src/generated/mod.rs`. The [application-structure blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-AppStructureAndStartup.md) shows it, adapted from WorkSite's generated file, so you can see what the call does:

```rust
/// The value the backend demands in `X-Requested-With` on every request that changes state
/// (its `[assembly: WireRequestMarker]`).
pub const REQUEST_MARKER: &str = "WorkSite";

/// Where an expired session is renewed: `WorkSite.Api.Controllers.AuthController.Refresh` (`[WireSessionRefresh]`).
pub const SESSION_REFRESH_PATH: &str = "/api/auth/refresh";

pub fn configure_platform(on_session_refreshed: impl Fn(UserResponse) + 'static, on_session_ended: impl Fn() + 'static) {
    codebrix_webplatform::configure(PlatformConfig {
        request_marker: Some(REQUEST_MARKER.to_string()),
        session_refresh_path: Some(SESSION_REFRESH_PATH.to_string()),
        on_session_refreshed: Some(codebrix_webplatform::setup::json_hook(on_session_refreshed)),
        on_session_ended: Some(Rc::new(on_session_ended)),
    });
}
```

Notice that the generated function fills in what the backend declares and forwards the application's two hooks to the shared crate's one set-up call, `codebrix_webplatform::configure`. The shared crate's AGENT-README.txt gives that call's shape:

```rust
    codebrix_webplatform::configure(config: PlatformConfig)
    pub struct PlatformConfig {          // codebrix_webplatform (Default)
        pub request_marker: Option<String>,        // X-Requested-With value
        pub session_refresh_path: Option<String>,  // None: no sign-in
        pub on_session_refreshed: Option<Rc<dyn Fn(&str)>>,  // the answer's body
        pub on_session_ended: Option<Rc<dyn Fn()>>,
    }
    pub fn setup::json_hook<T: DeserializeOwned>(hook: impl Fn(T) + 'static)
        -> Rc<dyn Fn(&str)>   // decodes the answer as T; anything else is ignored
```

One value sets up both clients. The REST client sends the marker on every request that changes state, renews an expired session at the refresh path and calls the two hooks. The SignalR client renews an expired session for a hub that needs sign-in through the same shared refresh, so REST calls and hubs never refresh at the same time, and sends the marker with every negotiate request.

> [!TIP]
> Make the set-up call in a `use_hook` of the root component, on the first render and before any request. The crate learns the application's Dioxus runtime there, and both hooks then run inside it, so they may write global signals. Calling it again replaces everything set before. Never call the lower-level `api::client::configure`, `signalr::configure` or `signalr::set_negotiate_headers` yourself: the generated `configure_platform` does all three from what the backend declares.

A frontend with no sign-in passes no hooks. Its generated function takes no arguments, which is why the sales application above writes `use_hook(generated::configure_platform)`.

### What happens when a session cannot be renewed

When a request that needs sign-in is answered 401, the REST client makes one refresh call, shared by every request waiting on it, and retries once. The outcome decides whether the application's `on_session_ended` hook runs.

| The refresh answer | What happens |
| --- | --- |
| A success | The session is renewed: `on_session_refreshed` is handed the answer and the request is retried once |
| A 4xx other than 408 and 429, or no refresh path | The session is gone: `on_session_ended` is called and the request fails with `Unauthorized` |
| A retry that is 401 again after a renewed session | The same: `on_session_ended` is called and the request fails with `Unauthorized` |
| No answer, a 5xx (503 while the site is offline), 408 or 429 | Not settled: the session is left alone, `on_session_ended` is not called, and the request fails with that error so the user can try again |

Session handling - what is stored, what is shown when a session ends - is the application's own code. The platform only calls the hooks. [State that belongs to the whole application](#state-that-belongs-to-the-whole-application) shows the hooks WorkSite hands over.

### Report a panic and keep the start address

Two more things belong at the very start of `main`, before Dioxus launches. This is [SoundAndPicture's `main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/main.rs):

```rust
/// The stylesheet the platform generates with Tailwind (build output, in assets/generated/).
const TAILWIND_CSS: Asset = asset!("/assets/generated/tailwind.css");
/// The site icon (the CodeBrix icon as an .ico file). Served without a hash suffix, at the fixed path `index.html`
/// also links, so the browser finds it before the application has started.
const FAVICON: Asset = asset!("/assets/favicon.ico", AssetOptions::builder().with_hash_suffix(false));

/// The page a start without the audio engine is made for (the application then makes no engine at all).
pub const GRAPHICS_ONLY_PATH: &str = "/graphics-only";

fn main() {
    // A panic's message goes to the console (as an error), so that a run without a screen can read it back.
    std::panic::set_hook(Box::new(|info| web::console_error(&format!("panicked: {info}"))));
    web::keep_start_address();
    dioxus::launch(App);
}
```

Notice why both lines are there. The release profile sets `panic = "abort"`, which ends the application on a panic, so the hook is the only trace a run without a screen (a browser test, a headless self-test) gets. And `keep_start_address()` must run before `dioxus::launch`: when the router starts it rewrites the address to its route's own form and drops a query string the route does not declare. [Query strings and the start address](#query-strings-and-the-start-address) shows the function.

### Decide something once, from the address

SoundAndPicture has one page that must run with no audio engine at all, to show that the pictures work alone. That decision has to be made once, at start-up, before anything registers with the shared timeline. The same `main.rs` makes it in the root component:

```rust
#[component]
fn App() -> Element {
    // The platform's REST client, set up for this backend, on the first render.
    use_hook(generated::configure_platform);
    // A start at the graphics-only page makes no engine: nothing is registered with the shared timeline, and the
    // canvas clock runs on frame time as it does in an application without sound.
    let made = use_hook(|| Site::new(web::start_path().trim_end_matches('/') != GRAPHICS_ONLY_PATH));
    let (site, problem) = made.clone();
    use_context_provider(|| site.clone());
    use_hook(|| {
        spawn(site.clone().run_frames());
        spawn(site.clone().load());
    });
    rsx! {
        document::Stylesheet { href: TAILWIND_CSS }
        document::Link { rel: "icon", r#type: "image/x-icon", href: FAVICON }
        if let Some(problem) = problem {
            p { class: "bg-red-950 px-4 py-2 text-sm text-red-200", "This browser offers no audio ({problem}); the pictures run on frame time." }
        }
        Router::<Route> {}
    }
```

Notice `use_context_provider`, the first appearance of **context**: it makes the `Site` value available to every component below the root, which reads it with `use_context` (shown under [Context](#context-one-shared-object-for-many-pages)). Notice too that a browser with no audio is not fatal: the page shows one line and carries on. Because the decision is made once, reaching that page from inside the application cannot remove the engine; its navigation entry is a full page load, shown under [Links](#links-within-and-between-applications).

### Hold the router back until the session is known

Public pages and signed-in pages render differently depending on who is signed in. Rendering the router before the server has answered would flash the wrong state, or send a signed-in user to the sign-in page. WorkSite renders a neutral splash instead of the router until the answer arrives; the root component above chooses between them, and the splash is in the same [`main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
/// The neutral screen shown until `GET /api/auth/me` answers.
#[component]
fn StartupSplash() -> Element {
    rsx! {
        div {
            class: "flex min-h-dvh flex-col items-center justify-center gap-5 bg-slate-50",
            role: "status",
            "aria-live": "polite",
            LogoMark { class: "size-12" }
            div { class: "flex items-center gap-2 text-sm text-slate-500",
                Spinner { class: "size-4 text-indigo-600" }
                "Loading WorkSite\u{2026}"
            }
        }
    }
}
```

The answer that ends the splash comes from [WorkSite's `state/session.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/session.rs):

```rust
/// Asks the server who is signed in (once, at startup).
pub async fn load() {
    match api::auth::me().await {
        Ok(user) => set(Session::SignedIn(user)),
        Err(_) => set(Session::SignedOut),
    }
}
```

Notice that any error from `me()` - a 401 for nobody signed in, but also a network failure - is read as "signed out", so the splash never stays up forever. The splash is a `role="status"` live region, so a screen reader announces it.

## Pages and the router

Every frontend application has one **route enum**: a Rust `enum` whose variants are the pages. It derives `Routable`, each variant carries a `#[route("...")]` attribute with its address, and `#[layout(...)]` wraps a group of routes in a layout component. The router reads the address, picks the variant, and renders the component of the same name inside its layouts.

### One layout around every page

When every page shares the same header and only the body changes, one layout wraps every route. This is [SoundAndPicture's `routes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/routes.rs):

```rust
/// The pages.
#[derive(Clone, Debug, PartialEq, Routable)]
#[rustfmt::skip]
pub enum Route {
    #[layout(SiteLayout)]
        #[route("/")]
        Timeline {},
        #[route("/visualizer")]
        Visualizer {},
        #[route("/hits")]
        Hits {},
        #[route("/positional")]
        Positional {},
        #[route("/graphics-only")]
        GraphicsOnly {},
        #[route("/self-test")]
        SelfTest {},
}
```

The layout is an ordinary component that renders `Outlet::<Route> {}` where the page goes, as [its `layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/layout.rs) does:

```rust
            main { class: "mx-auto max-w-5xl px-4 py-6", Outlet::<Route> {} }
```

Notice `#[rustfmt::skip]`: it keeps the indentation that shows which routes the layout holds, which the formatter would otherwise flatten. Each variant names a component - `Timeline {}` renders the `Timeline` component - so a page is a component like any other.

### Two layouts, a query parameter and a catch-all

A larger site has public pages in one frame and signed-in pages in another, a query parameter on one route, and a friendly page for any address nobody declared. This is [WorkSite's `routes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/routes.rs):

```rust
/// `SignIn::next` is where to go after signing in (only `/app...` paths are honoured).
#[derive(Clone, Debug, PartialEq, Routable)]
#[rustfmt::skip]
pub enum Route {
    #[layout(PublicLayout)]
        #[route("/")]
        Home {},
        #[route("/features")]
        Features {},
        #[route("/tour")]
        Tour {},
        #[route("/about")]
        About {},
        #[route("/sign-in?:next")]
        SignIn { next: String },
        #[route("/register")]
        Register {},
        #[route("/:..segments")]
        NotFound { segments: UnknownPath },
    #[end_layout]
    #[layout(AppShell)]
        #[route("/app")]
        Dashboard {},
        #[route("/app/time")]
        TimeLog {},
        #[route("/app/clients")]
        Clients {},
        #[route("/app/projects")]
        Projects {},
        #[route("/app/reports")]
        Reports {},
        #[route("/app/account")]
        Account {},
}
```

Four details carry the design:

- `#[layout(...)]` and `#[end_layout]` bracket a group of routes, so the public pages render inside `PublicLayout` and the signed-in pages inside `AppShell`.
- `?:next` takes a query parameter into the field `next`, which becomes a prop of the `SignIn` component.
- `/:..segments` catches every address no other route matches. It sits inside the public layout, so a mistyped `/app/...` address also gets the public frame.
- A route that declares no query loses the query string the page was opened with when the router starts. `SignIn` declares `next` so it keeps it.

### A not-found page that shows what was typed

The backend answers every address below an application with that application's `index.html`, so a deep link to an unknown page reaches the router rather than a server 404. The catch-all route's field is a type of your own rather than `Vec<String>`, as in [ApplicationSplitter's `pages/not_found.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/not_found.rs):

```rust
/// The segments of a path that no other route matches. A type of its own (rather than
/// `Vec<String>`) so that reading it can fail, which keeps the router's generated code free of
/// unreachable branches.
#[derive(Clone, Debug, Default, PartialEq)]
pub struct UnknownPath(pub Vec<String>);

impl UnknownPath {
    /// The path as it was typed, such as `/no/such/page`.
    pub fn display(&self) -> String {
        format!("/{}", self.0.join("/"))
    }
}

impl<'a> IntoIterator for &'a UnknownPath {
    type Item = &'a String;
    type IntoIter = std::slice::Iter<'a, String>;

    fn into_iter(self) -> Self::IntoIter {
        self.0.iter()
    }
}

impl FromRouteSegments for UnknownPath {
    type Err = String;

    fn from_route_segments(segments: &[&str]) -> Result<Self, Self::Err> {
        if segments.iter().any(|s| s.chars().any(char::is_control)) {
            return Err("The path contains control characters.".to_string());
        }
        Ok(UnknownPath(segments.iter().map(|s| s.to_string()).collect()))
    }
}
```

Notice the two traits. `FromRouteSegments` (imported from `dioxus::router::routable`) reads the segments and may fail - here on control characters. `IntoIterator for &UnknownPath` lets the router write the segments back into the address. An `impl` block is how Rust attaches methods and trait implementations to a type.

The page receives the typed value as a prop. This is [WorkSite's `pages/public/not_found.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/not_found.rs), complete:

```rust
//! Any path no route matches.

use dioxus::prelude::*;

use crate::components::ui::{PageTitle, BTN_PRIMARY, BTN_SECONDARY};
use crate::routes::{Route, UnknownPath};

#[component]
pub fn NotFound(segments: UnknownPath) -> Element {
    let path = segments.display();
    rsx! {
        PageTitle { title: "Page not found" }
        section { class: "mx-auto flex max-w-xl flex-col items-center px-4 py-24 text-center sm:py-32",
            p { class: "text-sm font-semibold text-indigo-600", "404" }
            h1 { class: "mt-3 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl", "Page not found" }
            p { class: "mt-4 text-base leading-7 break-all text-slate-600",
                "There is no page at "
                code { class: "rounded bg-slate-100 px-1.5 py-0.5 font-mono text-sm text-slate-800", "{path}" }
                "."
            }
            div { class: "mt-8 flex flex-col gap-3 sm:flex-row",
                Link { to: Route::Home {}, class: BTN_PRIMARY, "Go to the home page" }
                Link { to: Route::Dashboard {}, class: BTN_SECONDARY, "Open the app" }
            }
        }
    }
}
```

Notice `"{path}"`: text in `rsx!` interpolates Rust values by name, the way a format string does. And notice `Link { to: Route::Home {} }` - a link names its target as a route variant, so a renamed or removed page is a compile error, not a broken link.

In a named application the page adds the application's prefix back, as the sales application does with `"/sales{segments.display()}"`. In the root application the catch-all only sees addresses outside the named applications.

### The not-found page for content the backend does not have

A route such as `/item/:id` accepts any well-formed id, but only the backend knows which ids exist. An unknown id should show the same not-found page as an unknown address, not a generic error line. This is a pattern from the [routing blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RoutingAndNavigation.md) (no sample application contains it):

```rust
#[component]
pub fn ItemPage(id: ItemSlug) -> Element {
    let item = {
        let id = id.0.clone();
        use_resource(use_reactive!(|id| async move { api::item_content::item(&id).await }))
    };
    let labels = use_resource(api::item_content::labels);
    let state = (item.read().clone(), labels.read().clone());
    match state {
        (Some(Ok(item)), Some(Ok(labels))) => rsx! { ItemBody { item, labels } },
        (Some(Err(error)), _) if error.status() == Some(404) => rsx! {
            NotFound { segments: UnknownPath(vec!["item".to_string(), id.0.clone()]) }
        },
        (Some(Err(error)), _) | (_, Some(Err(error))) => rsx! { p { role: "alert", "{error.message()}" } },
        _ => rsx! { LoadingMark {} },
    }
}
```

Notice `use_reactive!`: a prop is a plain value, not a signal, so a resource that should follow it says so. Moving from one item's page to another is the same component with a new prop, and the resource fetches again. `error.is_not_found()` is the same test as `status() == Some(404)`, and the backend should answer an unknown id with the platform's problem body and status 404, not 200 with an empty object. Resources are covered properly under [Loading data from the backend](#loading-data-from-the-backend).

### Links within and between applications

Inside one application, navigation goes through the router's `Link`: the WebAssembly stays loaded and only the page changes. Anything else is a plain anchor and a full page load.

| Target | Write | Why |
| --- | --- | --- |
| A page of this application | `Link { to: Route::Clients {} }` | The router changes the page without reloading |
| A page of this application whose route needs a field you have no value for | `Link { to: "/sign-in" }` | `Link` also takes a string address |
| Another frontend application of the same site | `a { href: "/sales" }` | Each application is its own WebAssembly with its own router |
| A page that must start the application afresh | `a { href: "{route}" }` | What the application made at start-up depends on the address it started at |
| A section of the same page | `a { href: "#features" }` | It moves within the page; it is not a route |
| A file the site serves, such as `/THIRD-PARTY-NOTICES.txt` | `a { href: ... }` | It is not a route of the frontend |
| Code that must navigate | `navigator().push(...)` or `navigator().replace(...)` | `replace` keeps Back from returning to the page that redirected |

Moving between the applications of one site, from [ApplicationSplitter's home `layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/home/src/layout.rs):

```rust
                    div { class: "order-last flex w-full items-center justify-between gap-2 sm:order-none sm:w-auto",
                        nav { class: "flex flex-wrap items-center gap-1", "aria-label": "Site",
                            Link { to: Route::Home {}, class: if route == (Route::Home {}) { NAV_ACTIVE } else { NAV }, "Overview" }
                            Link { to: Route::HowItWorks {}, class: if route == (Route::HowItWorks {}) { NAV_ACTIVE } else { NAV }, "How it works" }
                            span { class: "mx-1 hidden h-5 w-px bg-slate-200 sm:block", "aria-hidden": "true" }
                            a { href: "/sales", class: NAV, "Sales" }
                            a { href: "/admin", class: NAV, "Admin" }
                        }
                    }
```

Notice the two kinds side by side: `Link` for the home application's own pages, `a` for the sales and admin applications. The router's `Link` only knows its own application's route enum. The API at `/api` and the session cookie are shared by every application; what each application shows about a session is its own code. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) covers sites of several applications in full.

A page that must start the application afresh is the other case. SoundAndPicture builds its navigation from a list of routes, and when the application was started without its engine, every entry becomes a plain anchor so following it starts the application again. From [its `layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/layout.rs):

```rust
/// The navigation entries: route and label (the graphics-only page is a full page load: see its own page).
fn entries() -> Vec<(Route, &'static str)> {
    vec![
        (Route::Timeline {}, "One timeline"),
        (Route::Visualizer {}, "Visualizer"),
        (Route::Hits {}, "Sounds at points"),
        (Route::Positional {}, "Positional"),
        (Route::SelfTest {}, "Self-test"),
    ]
}
```

```rust
                nav { class: "mx-auto flex max-w-5xl flex-wrap gap-x-4 gap-y-1 px-4 py-3 text-sm",
                    span { class: "font-semibold text-sky-300", "SoundAndPicture" }
                    for (route, label) in entries() {
                        if has_engine {
                            Link { to: route, class: "text-slate-300 hover:text-sky-300", active_class: "font-semibold text-sky-300", "{label}" }
                        } else {
                            // Started at the graphics-only page (no engine): a full page load, so that the application
                            // starts again with its engine.
                            a { href: "{route}", class: "text-slate-300 hover:text-sky-300", "{label}" }
                        }
                    }
                    // A full page load: the application then starts without an engine.
                    a { href: GRAPHICS_ONLY_PATH, class: "text-slate-300 hover:text-sky-300", "Graphics only" }
                }
```

Notice `for` inside `rsx!`, which repeats markup for each item, and `"{route}"`, which works because a `Routable` enum displays as its path. `active_class` on a `Link` is added while that link's route is the current one.

When a link component lives in a crate several applications share, it cannot know which application it is in. The routing blueprint's pattern gives the link value an `internal` flag, set by `NavLink::internal(label, href)` and `NavLink::external(label, href)`, and renders `Link` or `a` from it. The router's `Link` takes a string address there, so the shared crate needs no application's route enum. An internal address is relative to the current application's base path - `"/"` inside an application named `park` is `/park/` - while an external one is a full address from the site root.

### Mark the current page

`use_route::<Route>()` returns the current route, which a layout compares with each navigation item. A route with a query field never compares equal to the tab's own value (`Orders { query }` against `Orders { query: "" }`), so the sales layout compares only which variant it is. From [its `layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/layout.rs):

```rust
/// Whether two routes are the same page, whatever their query (the orders page carries the
/// search text in its address).
fn same_page(a: &Route, b: &Route) -> bool {
    std::mem::discriminant(a) == std::mem::discriminant(b)
}
```

```rust
                nav { class: "mx-auto max-w-7xl px-1 sm:px-3 lg:px-5", "aria-label": "Sales",
                    div { class: "-mb-px flex overflow-x-auto",
                        for item in nav_items() {
                            Link {
                                key: "{item.label}",
                                to: item.route.clone(),
                                class: if same_page(&route, &item.route) { TAB_ACTIVE } else { TAB },
                                Icon { name: item.icon, class: if same_page(&route, &item.route) { "size-4 text-emerald-700" } else { "size-4 text-gray-500" } }
                                "{item.label}"
                            }
                        }
                    }
                }
```

Notice `key: "{item.label}"` on each repeated element. A **key** tells Dioxus which item is which across renders, so a list that changes keeps each element attached to its own item. Give every element that a `for` loop produces a key that is unique and stable.

### Guard the signed-in pages

A visitor who opens `/app/reports` while signed out, or whose session ends while they are there, should land on the sign-in page and come back to the same page afterwards. The guard is the signed-in layout itself. This is the start of [WorkSite's `layouts/app_shell.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/layouts/app_shell.rs):

```rust
#[component]
pub fn AppShell() -> Element {
    // When the session is gone (never signed in, or it ended), go to sign-in and come back.
    use_effect(move || {
        if *SESSION.read() == Session::SignedOut {
            let here = history().current_route();
            if here.starts_with("/app") {
                navigator().replace(sign_in_path(&here));
            }
        }
    });

    match &*SESSION.read() {
        Session::SignedIn(user) => rsx! { SignedInShell { user: user.clone() } },
        _ => rsx! {
            div { class: "flex min-h-dvh items-center justify-center bg-slate-50", role: "status",
                Spinner { class: "size-6 text-indigo-600" }
                span { class: "sr-only", "Opening the sign-in page" }
            }
        },
    }
}
```

This is the first **effect**. `use_effect` runs its closure after the component renders, and again whenever a signal it read changes - here the session signal - so the redirect happens both when the page opens signed out and when the session ends later. Notice that until the redirect happens the layout shows only a spinner, so no signed-in page ever renders for nobody, and that the signed-in frame is a separate component mounted only while someone is signed in. `navigator().replace` rather than `push` means Back does not return to the page that bounced.

The return path is accepted only when it points inside `/app`, from [WorkSite's `util/query.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/query.rs):

```rust
//! The sign-in page's return path. (Query strings for API calls are built by the platform's
//! shared crate.) Pure logic.

use codebrix_webplatform::query::encode;

/// Accepts a return path only when it points inside the signed-in app (`/app` or `/app/...`),
/// so the sign-in page cannot be used to send someone to another site.
pub fn safe_next(next: &str) -> Option<String> {
    let next = next.trim();
    let inside_app = next == "/app" || next.starts_with("/app/");
    let suspicious = next.contains("//")
        || next.contains('\\')
        || next.contains("..")
        || next.contains('?')
        || next.contains('#')
        || next.chars().any(char::is_control);
    if inside_app && !suspicious {
        Some(next.to_string())
    } else {
        None
    }
}

/// The sign-in page, remembering where to return after signing in.
pub fn sign_in_path(next: &str) -> String {
    match safe_next(next) {
        Some(next) => format!("/sign-in?next={}", encode(&next)),
        None => "/sign-in".to_string(),
    }
}
```

Notice that this is pure logic in `util`, so its tests run natively and list the attacks it refuses. The frontend guard is only half of it: the backend refuses `/api` calls without a session regardless. [11 - Security and sign-in](11-security-and-sign-in.md) covers the backend half, the sign-in page that reads `next`, and signing out.

A frontend guard decides what the visitor sees; it protects nothing on its own. The backend refuses `/api` calls without a session regardless, because every action and hub that needs sign-in carries `[Authorize]` there.

### Query strings and the start address

There are two ways to carry a value in the address, and they solve different problems.

A route that declares a query field keeps a search in the address, so it can be shared and reloaded. The sales application's header search form pushes a route with the typed text, from [its `components/search.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/search.rs):

```rust
#[component]
pub fn HeaderSearch() -> Element {
    let mut text = use_signal(String::new);
    rsx! {
        form {
            class: "relative hidden lg:block",
            role: "search",
            onsubmit: move |e: FormEvent| {
                e.prevent_default();
                navigator().push(Route::Orders { query: text().trim().to_string() });
            },
```

The orders page, declared as `#[route("/orders?:query")]`, starts its own search signal from the prop and follows later changes. From [its `pages/orders.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/orders.rs):

```rust
#[component]
pub fn Orders(query: String) -> Element {
    let mut orders = use_resource(|| async { sales::orders().await });
    let mut status = use_signal(|| None::<OrderStatus>);
    // Starts with the text from the address (the header's search), and follows it when the
    // header searches again while this page is open.
    let mut search = use_signal(|| query.clone());
    use_effect(use_reactive!(|query| search.set(query)));
    let mut selected = use_signal(|| None::<Order>);
```

Notice the event handler: `onsubmit: move |e: FormEvent| { ... }` is a Rust closure, and `move` gives it its own copies of the signals it uses (a signal is a cheap `Copy` handle, so the copy and the original are the same signal). `e.prevent_default()` stops the browser's own form submission. And `use_signal(|| query.clone())` runs its closure only on the first render: the effect with `use_reactive!` is what makes the page follow a new search while it is open. Links to the page without a search pass `query: String::new()`.

The other way is a switch read from the address the page was opened at (`?selftest`, a start path) on any page, without declaring a query on every route. When the router starts it replaces the address with its route's own form, so the value must be kept first. When only the query string is needed, the shared crate keeps it for you, as its AGENT-README.txt shows:

```rust
          fn main() {
              codebrix_webplatform::browser::capture_opened_query();
              dioxus::launch(App);
          }
```

`opened_query()` and `opened_query_value(name)` then read it anywhere. SoundAndPicture keeps its own copy because it also needs the start path, which the shared crate does not keep. From [its `web.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/web.rs):

```rust
thread_local! {
    static START: std::cell::OnceCell<(String, String)> = const { std::cell::OnceCell::new() };
}

/// Keeps the page's path and query string as they were when the application started (call it first thing in main:
/// the router rewrites the address to its route, which drops the query string).
pub fn keep_start_address() {
    START.with(|s| {
        s.get_or_init(|| {
            let location = window().location();
            (location.pathname().unwrap_or_default(), location.search().unwrap_or_default())
        });
    });
}

/// The page's path at start-up (such as "/graphics-only").
pub fn start_path() -> String {
    keep_start_address();
    START.with(|s| s.get().map(|(path, _)| path.clone()).unwrap_or_default())
}

/// The value of `name` in the page's query string at start-up, decoded ("" for a name given without a value); None
/// when it is absent.
pub fn query_value(name: &str) -> Option<String> {
    keep_start_address();
    let search = START.with(|s| s.get().map(|(_, query)| query.clone()).unwrap_or_default());
    codebrix_webplatform::query::value(&search, name)
}

/// True when the query string names `name`.
pub fn query_flag(name: &str) -> bool {
    query_value(name).is_some()
}
```

Notice `thread_local!` and `OnceCell`: a value set once, the first time it is asked for, and kept for the life of the page. The readers call `keep_start_address()` too, so they work whenever they are first called, and they always read the kept copy, never the live address. `window().location()` is the browser's own `location` object, reached from Rust through `web-sys`. `codebrix_webplatform::query::{parse, value}` read any query string; `value(query, name)` returns `Some("")` for a name without a value.

A switch that takes a list (`?trial=fast,keep`) is best parsed by a pure function of the kept string, which a native test can cover. Switches that change cost or behavior are for viewing and measuring: keep them off the visible interface.

### Content-driven routes

The routing blueprint's later recipes come from content-driven sites, where the backend decides what exists. They are patterns, and each is worth knowing by name so you can find it when you need it in [BLUEPRINTS-RoutingAndNavigation.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RoutingAndNavigation.md):

- One `Missing` component draws the not-found page in the site's own words, rendered both by the catch-all route and by every page whose content call returned an error.
- A fixed set of similar pages (one per item, each with its own scene) is one route per item rather than a parameterized `/item/:id`, so that with bundle splitting each route is its own small piece; each route's component is one line that renders the generic page with its id.
- The next and previous pages of a list the backend sends come from a second `use_resource` that does not suspend, so the page shows without the way on until the list arrives.
- A layout that reacts once to each page turn uses `use_effect(use_reactive!(...))` on the current route's address, with a generation number that lets the previous page's timer end itself.

## State

A frontend keeps state in four places, and choosing the right one is most of the design.

| Where | Use it for | Example in this chapter |
| --- | --- | --- |
| A local signal (`use_signal`) | What one component and its children need | A form field, a "menu open" flag, the page number |
| A global signal (`Signal::global`) | What any component or function must read and write, including code outside the component tree | Who is signed in; the list of notices |
| Context (`use_context_provider`) | A long-lived object many pages share, made once | An engine, a clock and their signals; the site's shared content |
| A plain shared cell (`Rc<RefCell<T>>`) | Data a non-reactive part (a canvas layer) writes every frame and the page reads | What a canvas saw this frame |

### Local signals

`use_signal(|| initial)` gives a component a **signal**: a value it owns, created on the first render. Calling the signal as a function (`text()`) reads it and subscribes the component, so writing it (`text.set(...)`, or `*text.write() = ...`) draws every reader again. `peek()` reads without subscribing. A signal is a `Copy` handle, so closures and child components can each hold it, and a child that is handed a `Signal` writes the parent's value directly.

One signal can hold a whole row of values. The sales application's quote form keeps every quantity in one `Signal<Vec<u32>>` and totals them at the top of the component, so every keystroke re-renders the summary. From [its `pages/new_quote.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/new_quote.rs):

```rust
    let subtotal: i64 = PRODUCTS.iter().zip(quantities.read().iter()).map(|(p, q)| p.unit_price * *q as i64).sum();
    let reduction = subtotal * discount() as i64 / 100;
    let total = subtotal - reduction;
    let line_count = quantities.read().iter().filter(|q| **q > 0).count();
```

```rust
                                        input {
                                            id: "qty-{product.sku}",
                                            r#type: "number",
                                            min: "0",
                                            max: "999",
                                            inputmode: "numeric",
                                            class: "block min-h-10 w-24 rounded-lg border-0 px-3 py-2 text-right text-base text-gray-900 tabular-nums ring-1 ring-gray-300 ring-inset focus:ring-2 focus:ring-emerald-700 focus:outline-none focus:ring-inset sm:text-sm",
                                            value: "{quantities.read()[i]}",
                                            oninput: move |e| {
                                                let q = e.value().trim().parse::<u32>().unwrap_or(0).min(999);
                                                quantities.write()[i] = q;
                                            },
                                        }
```

Notice that nothing stores the totals: they are worked out while rendering, from the one signal, so they can never disagree with it. `r#type` is how Rust spells an attribute named with a Rust keyword. `oninput` fires on every keystroke, and `e.value()` is the field's text.

### State that belongs to the whole application

Who is signed in lives in one **global signal**: declared once, at module level, readable and writable from any component or plain function. The REST client's hook and a hub handler must be able to sign the page out, every component must be able to read the current user, and the hubs that need sign-in must connect only while someone is signed in. This is [WorkSite's `state/session.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/session.rs):

```rust
//! Who is signed in. Held in one global signal so the REST client and the session hub can sign
//! the user out when a session ends, and every component can read the current user. Every change
//! of who is signed in is passed on to the SignalR client, so the hubs that need sign-in connect
//! only while someone is signed in.

use codebrix_webplatform::signalr;
use dioxus::dioxus_core::spawn_forever;
use dioxus::prelude::*;

use crate::api;
use crate::api::models::{SessionEndReason, UserResponse};
use crate::state::toast;

#[derive(Clone, Debug, PartialEq)]
pub enum Session {
    /// `GET /api/auth/me` has not answered yet.
    Loading,
    SignedOut,
    SignedIn(UserResponse),
}

pub static SESSION: GlobalSignal<Session> = Signal::global(|| Session::Loading);

/// The notice shown when a session ends because the REST client could not renew it.
const EXPIRED_NOTICE: &str = "Your session has ended. Sign in again to continue.";

/// What the SignalR client must be told when the session goes from `before` to `after`.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum HubSession {
    Started,
    Ended,
}

fn hub_session_change(before: &Session, after: &Session) -> Option<HubSession> {
    match (before, after) {
        (Session::SignedIn(_), Session::SignedIn(_)) => None,
        (_, Session::SignedIn(_)) => Some(HubSession::Started),
        (Session::SignedOut, Session::SignedOut) => None,
        (_, Session::SignedOut) => Some(HubSession::Ended),
        (_, Session::Loading) => None,
    }
}

/// Replaces the session and tells the SignalR client when sign-in starts or ends.
fn set(next: Session) {
    let change = hub_session_change(&SESSION.peek(), &next);
    if *SESSION.peek() != next {
        *SESSION.write() = next;
    }
    match change {
        Some(HubSession::Started) => signalr::session_started(),
        Some(HubSession::Ended) => signalr::session_ended(),
        None => {}
    }
}

/// The signed-in user, if any.
pub fn current_user() -> Option<UserResponse> {
    match &*SESSION.read() {
        Session::SignedIn(user) => Some(user.clone()),
        _ => None,
    }
}
```

Notice how much of the design is in the types. A Rust `enum` variant can carry data (`SignedIn(UserResponse)`), so "signed in" and "the user" can never disagree. Every change goes through one private `set`, which writes the signal only when the value differs and then tells the SignalR client, so no caller can forget the hubs. The decision itself is a pure function, `hub_session_change`, so a native test covers it. And `set` reads with `peek()`: it is called from hooks and handlers, not while rendering, and must not subscribe anything.

The two hooks the root component handed to `configure_platform` are in the same file:

```rust
pub fn signed_in(user: UserResponse) {
    set(Session::SignedIn(user));
}

/// Replaces the stored user after a profile change or a session refresh (the platform's clients
/// call it with the refresh answer; see `main.rs`).
pub fn update_user(user: UserResponse) {
    let signed_in = matches!(*SESSION.peek(), Session::SignedIn(_));
    if signed_in {
        set(Session::SignedIn(user));
    }
}
```

```rust
/// Signs this page out at once with `notice` (only if someone was signed in). The app shell then
/// goes to the sign-in page, which returns to where the user was.
fn end(notice: &str) {
    let was_signed_in = matches!(*SESSION.peek(), Session::SignedIn(_));
    if was_signed_in {
        toast::info(notice);
    }
    set(Session::SignedOut);
}

/// Called by the REST client when a request is still 401 after one refresh.
pub fn session_ended() {
    end(EXPIRED_NOTICE);
}
```

Notice that `update_user` does nothing when nobody is signed in, so a late refresh answer cannot sign a page back in, and that a profile change (`SignedIn` to `SignedIn`) leaves the hub connections up. `end` only changes state; the guard in the signed-in layout does the navigation.

Reading a global signal while rendering subscribes the reader like any other signal. WorkSite's public home page shows a different call to action to a visitor who is already signed in, from [its `pages/public/home.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/home.rs):

```rust
#[component]
pub fn Home() -> Element {
    let signed_in = matches!(*SESSION.read(), Session::SignedIn(_));
    rsx! {
        PageTitle { title: "Time tracking for client work" }
        // ...
                    div { class: "mt-9 flex flex-col items-stretch justify-center gap-3 sm:flex-row sm:items-center",
                        if signed_in {
                            Link { to: Route::Dashboard {}, class: HERO_PRIMARY,
                                "Open your dashboard"
                                Icon { name: IconName::ArrowRight, class: "size-4" }
                            }
                        } else {
                            Link { to: Route::Register {}, class: HERO_PRIMARY,
                                "Create an account"
                                Icon { name: IconName::ArrowRight, class: "size-4" }
                            }
                        }
                        Link { to: Route::Tour {}, class: HERO_SECONDARY, "Take the tour" }
                    }
```

Notice that there is no event to subscribe to and nothing to unsubscribe: the page re-renders when the session changes because it read the signal while rendering.

Short notices ("Saved", "Could not save") are the other global list. Any code - a page, a hub handler, the session hook above - pushes to it without passing anything around. This is [WorkSite's `state/toast.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/toast.rs):

```rust
//! Short notices shown in the corner of the screen after an action succeeds or fails.

use std::cell::Cell;

use dioxus::prelude::*;

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum ToastKind {
    Success,
    Error,
    Info,
    /// Something to look at, though nothing failed (a notification from the server).
    Warning,
}

#[derive(Clone, Debug, PartialEq)]
pub struct Toast {
    pub id: u64,
    pub kind: ToastKind,
    pub message: String,
}

pub static TOASTS: GlobalSignal<Vec<Toast>> = Signal::global(Vec::new);

thread_local! {
    static NEXT_ID: Cell<u64> = const { Cell::new(1) };
}

/// The most notices on screen at once; older ones give way.
const MAX_VISIBLE: usize = 4;

/// Shows a notice of any kind.
pub fn show(kind: ToastKind, message: impl Into<String>) {
    let id = NEXT_ID.with(|next| {
        let id = next.get();
        next.set(id + 1);
        id
    });
    let mut toasts = TOASTS.write();
    toasts.push(Toast {
        id,
        kind,
        message: message.into(),
    });
    let excess = toasts.len().saturating_sub(MAX_VISIBLE);
    toasts.drain(..excess);
}

pub fn success(message: impl Into<String>) {
    show(ToastKind::Success, message);
}

pub fn error(message: impl Into<String>) {
    show(ToastKind::Error, message);
}

pub fn info(message: impl Into<String>) {
    show(ToastKind::Info, message);
}

pub fn dismiss(id: u64) {
    TOASTS.write().retain(|t| t.id != id);
}
```

Notice the cap: the oldest notices give way when more than four are on screen. The `Toaster` component that renders the list is in [09 - Components, forms and styling](09-components-forms-and-styling.md#loading-empty-and-error-states).

### Context: one shared object for many pages

When several pages and the layout need the same long-lived things - an audio engine, a canvas clock, some signals - and background tasks must run for as long as the application does, make one cheap handle of them in the root component and provide it through **context**. This is [SoundAndPicture's `site.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/site.rs):

```rust
/// The page's shared state (a cheap handle: the signals and the engine are shared).
#[derive(Clone)]
pub struct Site {
    /// The one engine; None when the application started at the graphics-only page.
    pub engine: Option<AudioEngine>,
    /// The ONE canvas clock of every canvas of the application; with an engine it controls the shared timeline (its
    /// pause, resume, seek and speed are the transport of picture and sound together).
    pub clock: CanvasClock,
    /// Counts the frames: a component that reads it is drawn again every frame.
    pub frame: Signal<u64>,
    /// The short sounds.
    pub sounds: Signal<SoundsState>,
    /// The music stream while the music is on.
    pub music: Signal<Option<OggStream>>,
    /// The engine's events so far, newest last (a short history, as text).
    pub events: Signal<Vec<String>>,
    /// Every engine event with the timeline time it was seen at (the self-test reads it).
    pub log: Rc<RefCell<Vec<(f64, EngineEvent)>>>,
}
```

```rust
/// The page's shared state.
pub fn use_site() -> Site {
    use_context::<Site>()
}
```

The root component (shown earlier under [Decide something once, from the address](#decide-something-once-from-the-address)) makes it once with `use_hook`, provides it with `use_context_provider`, and spawns the two background tasks inside another `use_hook`. Any component below reads it with one line: `let site = use_site();`.

> [!TIP]
> `spawn` inside `use_hook` runs once for the component's life. Spawning in the component body would start a new task on every render. A task belongs to the component that spawned it and ends when that component unmounts; `spawn_forever` starts a root task that outlives the page, for work such as telling the server about a sign-out after the page has changed.

A layout can provide context too, and it may provide a **resource** rather than a value. The state blueprint's pattern for a content site fetches the site's shared frame (navigation, footer, loading lines) once per visit in the layout and hands the resource itself to every page; the [state blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StateAndDataFlow.md) gives the helper:

```rust
use codebrix_webplatform::api::ApiResult;
use dioxus::prelude::*;

use crate::generated::models::SiteContent;

/// The site's frame as the layout asked for it.
pub type SiteResource = Resource<ApiResult<SiteContent>>;

/// The frame every page shares, once the backend has answered (None until then).
pub fn use_site() -> Option<SiteContent> {
    let site: SiteResource = use_context();
    let value = site.read();
    match &*value {
        Some(Ok(content)) => Some(content.clone()),
        _ => None,
    }
}
```

Notice why the resource and not its value: a page that reads it through `use_site()` re-renders when it resolves. Until the answer comes, the layout draws an empty header of the bar's height, so nothing jumps when the words arrive.

### State a canvas or a lazily loaded piece shares

Some state changes every frame without being a signal: a clock's time, an engine's status. SoundAndPicture's frame loop increments one `frame: Signal<u64>` per animation frame, and a read-out panel subscribes to it by reading it, from [its `pages/timeline.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/pages/timeline.rs):

```rust
/// The read-out of the shared timeline at the clock's last frame, and of the engine.
#[component]
pub fn TimelineReadout() -> Element {
    let site = use_site();
    let _ = (site.frame)();
    let clock = site.clock.clone();
    let line = match clock.timeline() {
        Some(t) => format!("timeline {:.3} s, state {:?}, following {}, controlling {}", t.time, t.state, t.following, t.controlling),
        None => "no frame timeline (no clock provider registered)".to_string(),
    };
```

Notice `let _ = (site.frame)();`: the read is a bare statement whose value is thrown away, made only to subscribe. Only components that read the counter render every frame, so keep their work small; the canvases themselves are driven by the canvas host, not by Dioxus renders.

A canvas layer that writes something every frame for its page to show shares a plain `Rc<RefCell<T>>` made once with `use_hook`. Props must implement `PartialEq`, so SoundAndPicture wraps the cell in a type that compares by pointer, from [its `pages/hits.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/pages/hits.rs):

```rust
/// What a canvas saw: the events whose point its frames crossed, with the frame number they were crossed in.
#[derive(Clone, Default)]
pub struct Crossings(pub Rc<RefCell<Vec<(String, u64)>>>);
```

```rust
impl PartialEq for Crossings {
    fn eq(&self, other: &Self) -> bool {
        Rc::ptr_eq(&self.0, &other.0)
    }
}
```

Notice that the same shared cell is the same prop, and that the cell itself is not reactive: the page reads it on its every-frame render. Keep a bound on any list a layer appends to every frame.

The state blueprint's last recipes cover state that crosses into a lazily loaded piece of WebAssembly, where only plain data and signals can cross: a `Copy` struct of signals the page and the piece both hold, loading stages that only move forward (an `advance` function that reads with `peek()` and never goes back), and one-shot commands sent as counters rather than flags the render loop would have to reset. They are patterns; [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) and [15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) use them, and [BLUEPRINTS-StateAndDataFlow.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StateAndDataFlow.md) has them in full.

## Loading data from the backend

Pages load their data through the generated client - one Rust `async fn` per backend action, covered in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) - held in a **resource**. `use_resource(closure)` runs the closure's asynchronous call when the component first renders, and again whenever a signal read in the closure changes. `resource.read()` is `None` while the call is in flight and `Some(result)` once it has answered; `resource.restart()` runs it again.

### Render all four states

A page that loads a list must show a placeholder while waiting, the error with a retry, an empty state with a call to action, and the data. This is [WorkSite's `pages/app/clients.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/clients.rs):

```rust
#[component]
pub fn Clients() -> Element {
    let mut show_archived = use_signal(|| false);
    let mut dialog = use_signal(|| Dialog::None);
    let mut busy_id = use_signal(|| None::<String>);
    let mut deleting = use_signal(|| false);
    let mut delete_error = use_signal(|| None::<String>);
    // Loads again when clients, their projects or their hours change elsewhere.
    let changes = use_change_stamp(CLIENTS_WITH_TOTALS);
    let mut clients = use_resource(move || {
        let _ = changes();
        let archived = show_archived();
        async move { api::clients::list(Some(archived)).await }
    });
```

```rust
            match &*clients.read() {
                None => rsx! { div { class: CARD, SkeletonRows { rows: 4 } } },
                Some(Err(err)) => rsx! {
                    div { class: CARD, ErrorState { message: err.message(), onretry: move |_| clients.restart() } }
                },
                Some(Ok(list)) if list.is_empty() => rsx! {
                    div { class: CARD,
                        EmptyState {
                            icon: IconName::Building,
                            title: if show_archived() { "No clients yet" } else { "No active clients" },
                            message: "Add the first client you work for. You can then create projects for it and record time.",
                            button { r#type: "button", class: BTN_PRIMARY, onclick: move |_| dialog.set(Dialog::Add),
                                Icon { name: IconName::Plus, class: "size-4" }
                                "New client"
                            }
                        }
                    }
                },
                Some(Ok(list)) => rsx! {
                    ul { class: "grid gap-4 sm:grid-cols-2 xl:grid-cols-3",
                        for client in list.iter().cloned() {
                            ClientCard {
                                key: "{client.id}",
                                client: client.clone(),
                                busy: busy_id() == Some(client.id.clone()),
                                onedit: move |c| dialog.set(Dialog::Edit(c)),
                                onarchive: move |(c, archived)| set_archived(c, archived),
                                ondelete: move |c| {
                                    delete_error.set(None);
                                    dialog.set(Dialog::Delete(c));
                                },
                            }
                        }
                    }
                },
            }
```

Notice where the signals are read: inside the resource's closure, before the `async` block, so the resource tracks them. Ticking "show archived" changes `show_archived`, and the list loads again with no code that says so. `changes()` is a change stamp that a hub message bumps when another user edits a client, which [06 - Live updates with SignalR](06-live-updates-with-signalr.md) covers. And the `match` on `&*clients.read()` makes all four states explicit - Rust insists every case is handled.

> [!WARNING]
> Read signals inside the resource's closure, not inside its `async` block. A signal first read inside the `async` block is not tracked, and the resource silently stops following it.

The error is an `ApiError` from the shared crate, and it is built to be shown. Its methods, as the AGENT-README gives them:

| Member | What it gives |
| --- | --- |
| `message()` | A sentence fit to show, always - whatever failed (a server problem, the network, the site offline) |
| `status()` | The HTTP status, when there was one |
| `code()` | The problem's code: `"network"` for `Network`, `"not_sent"` for `NotSent` |
| `is_not_found()` | Whether the answer was 404 |
| `is_offline()` | Whether the site is offline for maintenance (code `"offline"`) |
| `field(name)` | The first message for one field of a form |
| `form_message(known_fields)` | The title, plus the messages for fields the form does not show |
| `cause()` | The transport's text for `Network` and `NotSent`, for the developer's log - not fit to show |

`field` and `form_message` are what a form uses to put the backend's validation messages under the right fields; [09 - Components, forms and styling](09-components-forms-and-styling.md#forms) shows them in use.

### Build the request in a memo that can refuse

A list that depends on several filter controls, some of which can be invalid (a custom range with the start after the end), should neither send a bad request nor show stale results as current. WorkSite's time log builds the request in a **memo** - `use_memo`, a value worked out from signals and recomputed when they change - that returns either the request or the sentence saying why it cannot be sent. From [its `pages/app/time.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/time.rs):

```rust
    // The filter as the API sees it, or the reason it cannot be sent.
    let filter = use_memo(move || -> Result<ListQuery, String> {
        let (range_from, range_to) = match preset() {
            RangePreset::AllTime => (None, None),
            RangePreset::Custom => {
                let (f, t) = validate::date_range(&from(), &to())?;
                (Some(f), Some(t))
            }
            other => {
                let (f, t) = other.range(today).unwrap_or((today, today));
                (Some(f), Some(t))
            }
        };
        let some = |s: String| if s.is_empty() { None } else { Some(s) };
        Ok(ListQuery {
            from: range_from,
            to: range_to,
            client_id: some(client_id()),
            project_id: some(project_id()),
            billable: match billable().as_str() {
                "true" => Some(true),
                "false" => Some(false),
                _ => None,
            },
            page: None,
            page_size: None,
        })
    });
```

```rust
    let mut entries = use_resource(move || {
        let _ = entry_changes();
        let request = filter().map(|f| f.paged(page(), PAGE_SIZE));
        async move {
            match request {
                Ok(request) => Some(api::time_entries::list(&request).await),
                Err(_) => None,
            }
        }
    });
```

```rust
                match &*entries.read() {
                    None => rsx! {
                        ResultsHeader { range_text: range_text.clone(), count: None, hours: None }
                        SkeletonRows { rows: 6 }
                    },
                    Some(None) => rsx! {
                        ResultsHeader { range_text: range_text.clone(), count: None, hours: None }
                        p { class: "px-6 py-12 text-center text-sm text-slate-500", "Fix the date range to see entries." }
                    },
                    Some(Some(Err(err))) => rsx! {
                        ErrorState { message: err.message(), onretry: move |_| entries.restart() }
                    },
```

Notice `?` inside the memo: in Rust it returns the error early, so an invalid custom range turns the whole memo into `Err` with the validator's sentence. `ListQuery` is the generated query type, so the request is typed end to end. The resource sends nothing for an `Err`, and the markup has a case for that.

Two more small effects make the list feel right. Any change to the filters goes back to the first page, reading the page with `peek()` so the effect does not also run on every page change:

```rust
    // Any change to the filters goes back to the first page.
    use_effect(move || {
        let _ = filter();
        if *page.peek() != 1 {
            page.set(1);
        }
    });
```

And paging or filtering does not flash a skeleton every time: while a resource runs again, `read()` still holds the previous value, so the old results stay on screen, dimmed:

```rust
    // While new results load, the old ones stay in view, dimmed.
    let refreshing = *entries.state().read() == UseResourceState::Pending && entries.read().is_some();
    let fade = if refreshing { "opacity-60" } else { "opacity-100" };
```

```rust
            section {
                class: "{CARD} {fade} transition-opacity",
                "aria-labelledby": "results-heading",
                "aria-busy": if refreshing { "true" } else { "false" },
```

Notice `aria-busy`: a screen reader is told the section is updating, as well as the eye.

### Suspend until the data arrives

A content page that holds layout rather than copy asks the backend for its words by slug, and should show the layout's loading mark while they travel - the same mark that shows while a lazily loaded page downloads. The state blueprint's pattern wraps the generated call in one helper:

```rust
use codebrix_webplatform::api::ApiError;
use dioxus::prelude::*;

use crate::generated::models::{ContentPage, ContentSection, SectionKind};

/// A page's words by its slug. Suspends (the layout shows the loading mark) until they arrive.
pub fn use_page(slug: String) -> Result<Result<ContentPage, ApiError>, RenderError> {
    let page = use_resource(use_reactive!(|(slug,)| async move { crate::generated::api::content::page(&slug).await }));
    let value = page.suspend()?;
    let result = value.read().clone();
    Ok(result)
}

/// Takes the first section of a kind out of a page's sections.
pub fn take_first(sections: &mut Vec<ContentSection>, kind: SectionKind) -> Option<ContentSection> {
    let index = sections.iter().position(|s| s.kind == kind)?;
    Some(sections.remove(index))
}
```

```rust
#[component]
pub fn EntryPage(slug: Slug) -> Element {
    let Ok(page) = use_page(format!("entries/{slug}"))? else {
        return rsx! { Missing {} };
    };
    let mut sections = page.sections.clone();
    let opening = match take_first(&mut sections, SectionKind::Figure) {
        Some(figure) => Opening::Figure(figure),
        None => Opening::Heading,
    };
    rsx! {
        TitleOf { page: page.clone() }
        Part { block: Block::Opening { page: page.clone(), opening } }
        Part { block: Block::Sections { sections, hint: Hint::Standard } }
    }
}
```

`suspend()?` hands the component's waiting to the nearest `SuspenseBoundary` above it, which renders its `fallback` until every suspended child is ready. The layout puts the boundary around its `Outlet`, as the pattern's layout does:

```rust
            main { id: "content", class: "flex-1", tabindex: "-1",
                SuspenseBoundary {
                    fallback: move |_| rsx! { LoadingMark { label: loading_label.clone() } },
                    Outlet::<Route> {}
                }
            }
```

Notice that `suspend()?` must come before anything that depends on the value. Hooks after it still run in the same order on every render, because the early return happens only while suspended. A second list the page needs at once can suspend the same way: `let entries = use_resource(api::entries::list).suspend()?;`.

A split application needs a `SuspenseBoundary` around its `Router` or its layout's `Outlet` regardless: without one, a page whose piece is downloading has no loading state to show. [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) covers it.

### Dates from the browser, worked out in pure functions

Filters and forms default to "this month" or "today" in the visitor's own time zone. The page reads the local date once, through the shared crate, and computes ranges with pure functions from it. The start of WorkSite's `TimeLog`, from the same `time.rs`:

```rust
#[component]
pub fn TimeLog() -> Element {
    let today = use_hook(browser::today);
    let (start, end) = RangePreset::ThisMonth.range(today).unwrap_or((today, today));

    let preset = use_signal(|| RangePreset::ThisMonth);
    let from = use_signal(|| start.to_iso());
    let to = use_signal(|| end.to_iso());
    let client_id = use_signal(String::new);
    let mut project_id = use_signal(String::new);
    let billable = use_signal(String::new);
    let mut page = use_signal(|| 1i32);
```

The presets are a `Copy` enum that the menu, the filter and the request all share, from [WorkSite's `util/dates.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/dates.rs), trimmed:

```rust
//! The date ranges the time log and the reports page offer. The calendar date itself, its
//! arithmetic and its formatting come from the platform's shared crate. Pure logic: compiles and
//! is tested on the host.

use codebrix_webplatform::dates::Date;

/// The date-range choices offered by the time list and the reports page.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum RangePreset {
    Today,
    ThisWeek,
    LastWeek,
    ThisMonth,
    LastMonth,
    Last30Days,
    ThisYear,
    AllTime,
    Custom,
}

impl RangePreset {
    /// Every preset, in the order a menu shows them.
    pub const ALL: [RangePreset; 9] = [
        RangePreset::Today,
        RangePreset::ThisWeek,
        RangePreset::LastWeek,
        RangePreset::ThisMonth,
        RangePreset::LastMonth,
        RangePreset::Last30Days,
        RangePreset::ThisYear,
        RangePreset::AllTime,
        RangePreset::Custom,
    ];

    pub fn from_key(key: &str) -> Option<RangePreset> {
        RangePreset::ALL.iter().copied().find(|p| p.key() == key)
    }

    /// The inclusive range for `today`. `None` for `AllTime` (no limit) and `Custom` (the caller
    /// holds the dates).
    pub fn range(self, today: Date) -> Option<(Date, Date)> {
        match self {
            RangePreset::Today => Some((today, today)),
            RangePreset::ThisWeek => {
                let start = today.start_of_week();
                Some((start, start.add_days(6)))
            }
            RangePreset::LastWeek => {
                let start = today.start_of_week().add_days(-7);
                Some((start, start.add_days(6)))
            }
            RangePreset::ThisMonth => Some((today.start_of_month(), today.end_of_month())),
            RangePreset::LastMonth => {
                let last = today.start_of_month().add_months(-1);
                Some((last, last.end_of_month()))
            }
            RangePreset::Last30Days => Some((today.add_days(-29), today)),
            RangePreset::ThisYear => Some((
                today.start_of_year(),
                Date {
                    month: 12,
                    day: 31,
                    ..today
                },
            )),
            RangePreset::AllTime | RangePreset::Custom => None,
        }
    }
}
```

Notice that the calendar arithmetic is the shared crate's `Date` - a calendar date with no time or zone, the default Rust type of a .NET `DateOnly`, with `start_of_week` (Monday), `add_months`, `end_of_month` and friends - so the enum holds only the application's choices, and a native test checks every preset against a fixed date. The same file's `key` and `label` functions (left out here) give each preset its select value and its menu text.

## Reaching the browser from Rust

The shared crate already reaches the browser for what every platform page needs, through `web-sys` and `js-sys` with no JavaScript. Its `codebrix_webplatform::browser` module, as the AGENT-README gives it:

```rust
      pub fn set_title(title: &str)      // document.title, only when it changes
      pub fn origin() -> String          // window.location.origin
      pub fn today() -> Date             // the local calendar date
      pub fn local_hour() -> u32         // the local hour, 0-23
      pub fn local_time(instant: &str) -> String
                                         // "14:05" for an ISO-8601 instant in
                                         // the local zone; "" when not one
      pub fn navigate(path: &str)        // what to hand a [WireFile] address to
      pub async fn sleep_ms(ms: i32)
      pub async fn has_webgpu_adapter() -> bool
                                         // navigator.gpu exists AND
                                         // requestAdapter() gives an adapter
                                         // (a browser can have the first and
                                         // not the second); through js-sys,
                                         // so no WebGPU bindings are pulled in
      pub fn capture_opened_query()      // keep location.search; FIRST in main
      pub fn opened_query() -> String    // "?view=north&stats", or ""
      pub fn opened_query_value(name: &str) -> Option<String>
```

An application's own browser module then holds only what is its own. WorkSite's is [`platform.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/platform.rs), and its opening comment states the rule:

```rust
//! The browser facilities only this application needs, reached through the `web-sys` Rust
//! bindings: WorkSite's own classes on the document, and the scroll lock behind its dialogs. The
//! general ones (origin, page title, local date and clock, navigation, sleeping) are in the
//! platform's shared crate, `codebrix_webplatform::browser`. No JavaScript is written by this app,
//! and none is generated from text at run time.

fn document() -> Option<web_sys::Document> {
    web_sys::window()?.document()
}

/// Puts the page language on `<html>` and the base colours on `<body>` (the generated
/// `index.html` has neither).
pub fn prepare_document() {
    if let Some(document) = document() {
        if let Some(html) = document.document_element() {
            let _ = html.set_attribute("lang", "en");
            let _ = html.set_attribute("class", "h-full scroll-smooth bg-slate-50");
        }
        if let Some(body) = document.body() {
            body.set_class_name("h-full bg-slate-50 text-slate-900 antialiased");
        }
    }
}
```

Notice the shape of every `web-sys` call: the browser's own objects and methods (`window`, `document`, `documentElement`, `setAttribute`) with Rust names. Every call returns an `Option` or a `Result`, and these are ignored on purpose - a missing element should not panic the page. The root component calls `prepare_document` once, through `use_hook(platform::prepare_document)`.

> [!IMPORTANT]
> Every `web-sys` type you use must be switched on as a feature in the frontend's `Cargo.toml`. WorkSite names `"Document", "DomTokenList", "Element", "HtmlElement", "Location", "Window"`; the shared crate switches on what its own code needs, so a frontend names only the ones its code uses. Do not set `--cfg=web_sys_unstable_apis` to reach a newer browser interface, and do not declare `wasm-bindgen` bindings of your own for an interface `web-sys` has: the platform's `web-sys` already carries every declaration that only adds, so switch on its feature instead.

### The page title

Each page sets the browser tab's title from its own markup, through one small component. From [WorkSite's `components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/ui.rs):

```rust
/// Sets the browser tab title (through the platform's `browser::set_title`, which the site's
/// Content-Security-Policy allows). A component so each page can declare its title in its markup.
#[component]
pub fn PageTitle(title: String) -> Element {
    browser::set_title(&format!("{title} \u{00b7} WorkSite"));
    rsx! {}
}
```

Every page then starts its markup with `PageTitle { title: "Clients" }`, as the not-found page above does.

> [!WARNING]
> Do not set the title with Dioxus's `document::Title`. It sets the title by running script text, which the platform's Content-Security-Policy forbids: the browser refuses it, logs a violation, and the title never changes. `browser::set_title` writes `document.title` directly, and only when it changes.

### The scroll lock behind a dialog

A modal should stop the page behind it from scrolling. One function in the same `platform.rs` toggles Tailwind's `overflow-hidden` class on `<body>`:

```rust
/// Stops the page behind a dialog from scrolling while the dialog is open.
pub fn set_scroll_lock(locked: bool) {
    if let Some(body) = document().and_then(|d| d.body()) {
        let _ = body.class_list().toggle_with_force("overflow-hidden", locked);
    }
}
```

The modal component turns it on when it mounts and off when it unmounts, from [WorkSite's `components/modal.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/modal.rs):

```rust
    use_hook(|| platform::set_scroll_lock(true));
    use_drop(|| platform::set_scroll_lock(false));
```

Notice the pairing. `use_hook` runs on the first render and `use_drop` runs when the component is removed, so the lock can never outlive the dialog, whichever way it closes. `DomTokenList` is the `web-sys` feature this needs.

### Frames and timers, with no JavaScript

Asynchronous Rust code - a frame loop, a self-test step - sometimes waits for the browser's next animation frame or sleeps a number of milliseconds. The browser offers both as callbacks; SoundAndPicture wraps each in a `js_sys::Promise` and awaits it. From [its `web.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/web.rs):

```rust
/// The page's window.
pub fn window() -> web_sys::Window {
    web_sys::window().expect("the frontend runs in a page")
}

/// performance.now(), in milliseconds.
pub fn now_ms() -> f64 {
    window().performance().map_or(0.0, |p| p.now())
}

/// Waits for the next animation frame and gives its timestamp (milliseconds, the performance.now() scale). While the
/// page is hidden the browser draws no frames, so this waits until it is visible again.
pub async fn next_frame() -> f64 {
    let promise = js_sys::Promise::new(&mut |resolve, _reject| {
        let _ = window().request_animation_frame(&resolve);
    });
    JsFuture::from(promise).await.ok().and_then(|v| v.as_f64()).unwrap_or_else(now_ms)
}

/// Waits `milliseconds` (a timer; it runs while the page is hidden, at the browser's slower pace).
pub async fn sleep_ms(milliseconds: f64) {
    let promise = js_sys::Promise::new(&mut |resolve, _reject| {
        let _ = window().set_timeout_with_callback_and_timeout_and_arguments_0(&resolve, milliseconds.max(0.0) as i32);
    });
    let _ = JsFuture::from(promise).await;
}
```

Notice the trick: the promise's own `resolve` function is handed to the browser as the callback, so the browser calls back into Rust's future with no script of yours in between. The animation-frame timestamp is on the `performance.now()` scale, which is the scale the audio engine and the canvas host expect. For a plain timer the shared crate offers `codebrix_webplatform::browser::sleep_ms(ms: i32)`, the same promise-wrapped `setTimeout`, ready-made; the features used here are `Window` and `Performance`.

### Report to a run with no screen

A self-test or diagnostic run in a headless browser reports through what the driver can read without running script in the page: the console and the title. The same `web.rs`:

```rust
/// Writes a line to the browser's console.
pub fn console_log(text: &str) {
    web_sys::console::log_1(&JsValue::from_str(text));
}

/// Writes an error line to the browser's console.
pub fn console_error(text: &str) {
    web_sys::console::error_1(&JsValue::from_str(text));
}

/// Sets the page's title (the browser's debugging endpoint reports it).
pub fn set_title(text: &str) {
    codebrix_webplatform::browser::set_title(text);
}
```

Notice that the panic hook in `main` writes through `console_error`, so a panic reaches the same reader. A self-test can also note the size of the application's WebAssembly memory, from [SoundAndPicture's `selftest/mod.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/selftest/mod.rs):

```rust
/// The size of the application's WebAssembly memory, in megabytes.
pub fn wasm_memory_mb() -> f64 {
    use wasm_bindgen::JsCast;
    wasm_bindgen::memory().dyn_into::<js_sys::WebAssembly::Memory>().map_or(f64::NAN, |m| m.buffer().unchecked_into::<js_sys::ArrayBuffer>().byte_length() as f64 / 1_048_576.0)
}
```

[12 - Testing your web application](12-testing-your-web-application.md) builds in-page self-tests on these helpers.

### Start work when an element comes into view

Something should start when a part of the page has come well into view - an animation over a figure - without any JavaScript of your own. Dioxus's own `onvisible` event, the browser's IntersectionObserver, does it on a one-pixel sentinel placed below the part. This is a pattern from the [browser-interop blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BrowserInterop.md):

```rust
#[component]
fn ComesIntoView(children: Element) -> Element {
    let mut seen = use_signal(|| false);
    rsx! {
        div { class: "relative",
            {children}
            // A sentinel a fifth of the window below the part's bottom edge: the part is
            // well in view when it enters.
            span {
                class: "pointer-events-none absolute left-1/2 top-[calc(100%+20vh)] size-px",
                "aria-hidden": "true",
                onvisible: move |event: VisibleEvent| {
                    if event.is_intersecting().unwrap_or(false) && !*seen.peek() {
                        seen.set(true);
                    }
                },
            }
            if seen() {
                AnimatedPart {}
            }
        }
    }
}
```

Notice `children: Element`: a component that takes the markup placed inside it, rendered with `{children}`. The handler checks with `peek()` before it writes, so it writes only on a change, and the sentinel takes no space and no input (`size-px`, `pointer-events-none`, `aria-hidden`). `is_intersecting()` returns a `Result`; decide what an error means for you.

### More of the browser, in the blueprint

The browser-interop blueprint carries three more techniques, each in Rust with `web-sys`, each written to respect a Content-Security-Policy that allows no inline style:

- Reading the visitor's reduced-motion preference through a hidden probe element styled with Tailwind's `motion-reduce:` variant; [09 - Components, forms and styling](09-components-forms-and-styling.md#motion-and-reduced-motion) shows the `matchMedia` form too.
- Reading where page elements are each frame (`get_bounding_client_rect`, a `Range` over a heading's text) so a fixed full-window canvas can draw beside them, without writing anything to the page.
- Showing a WebGPU canvas full screen at the resolution it already draws at: every style is set through the element's style object, never a `style` attribute, and full screen is asked for only from a click or a key, because the browser requires a user gesture.

[15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) uses them with the GPU add-ins.

## Pitfalls

- Calling the generated `configure_platform` anywhere but a `use_hook` of the root component. The clients must be set up on the first render, before any request, and the crate learns the application's Dioxus runtime there - which is what lets the session hooks write global signals.
- Typing the request marker or the refresh path into the frontend. The backend declares them, and the generated `configure_platform` carries them.
- Forgetting `signalr::session_ended()` and `signalr::session_started()` when the user signs out and in: hubs that need sign-in keep trying with a session that is gone. Route every change of the session through one function that tells the client.
- Reading a signal inside a resource's `async` block instead of its closure: the resource stops following it.
- Calling `spawn` in a component body: a new task starts on every render. Spawn inside `use_hook`, or from an event handler.
- Rendering the router before the session is known: the wrong frame flashes, or a signed-in user is sent to sign-in.
- Linking to another frontend application with the router's `Link`. Moving between applications is a full page load: use `a { href: "/sales" }`.
- Reading a query string after the router has started: a route that declares no query has already dropped it. Keep the start address first thing in `main`.
- A `use_signal` initializer that reads a prop: it runs once. Follow a changing prop with `use_effect(use_reactive!(...))`, or give the component a `key` so it starts again.
- Setting the page title with `document::Title`: the Content-Security-Policy refuses it. Use `browser::set_title`.
- Using a `web-sys` type whose feature is not switched on in `Cargo.toml`: the build fails. Name the feature; never declare bindings of your own.
- Running `cargo` or an editor on a fresh clone before the build program has materialized the frontend once: `src/generated` and the shared crate do not exist yet, so nothing compiles.

## Every recipe and the file that shows it

| Recipe | Where to read it |
| --- | --- |
| A small `main.rs` with the stylesheet, icon and router | [ApplicationSplitter sales main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/main.rs) |
| The set-up call with session hooks, and a splash until the session is known | [WorkSite main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs) |
| A panic hook, the start address, and a decision made once at start-up | [SoundAndPicture main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/main.rs) |
| Frontend modules by role | [WorkSite main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs) |
| One layout around every page | [SoundAndPicture routes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/routes.rs) |
| Two layouts, a query parameter and a catch-all | [WorkSite routes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/routes.rs) |
| A typed catch-all segment | [ApplicationSplitter sales not_found.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/not_found.rs) |
| A not-found page that shows what was typed | [WorkSite not_found.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/not_found.rs) |
| Links between applications | [ApplicationSplitter home layout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/home/src/layout.rs) |
| A full page load where the application must start afresh | [SoundAndPicture layout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/layout.rs) |
| The active tab whatever the route's query | [ApplicationSplitter sales layout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/layout.rs) |
| A search carried in the address | [ApplicationSplitter sales search.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/search.rs) and [orders.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/orders.rs) |
| The guard on the signed-in pages | [WorkSite app_shell.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/layouts/app_shell.rs) |
| A safe return path after sign-in | [WorkSite util/query.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/query.rs) |
| The start address kept before the router rewrites it | [SoundAndPicture web.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/web.rs) |
| Who is signed in, in one global signal | [WorkSite state/session.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/session.rs) |
| Notices in a global list with a cap | [WorkSite state/toast.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/toast.rs) |
| A row of values in one signal, totaled while rendering | [ApplicationSplitter sales new_quote.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/new_quote.rs) |
| One shared object through context, with its loops started once | [SoundAndPicture site.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/site.rs) |
| A read-out redrawn every frame | [SoundAndPicture timeline.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/pages/timeline.rs) |
| Data shared between a canvas layer and its page | [SoundAndPicture hits.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/pages/hits.rs) |
| A list loaded with `use_resource`, every state rendered | [WorkSite clients.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/clients.rs) |
| A request built in a memo that can refuse; old results kept dimmed | [WorkSite time.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/time.rs) |
| Date-range presets as an enum | [WorkSite util/dates.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/dates.rs) |
| The application's own browser calls | [WorkSite platform.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/platform.rs) |
| The page title component | [WorkSite components/ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/ui.rs) |
| Frames, timers and console lines from Rust | [SoundAndPicture web.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/web.rs) |
| The rest, including every pattern | [BLUEPRINTS-AppStructureAndStartup.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-AppStructureAndStartup.md), [BLUEPRINTS-RoutingAndNavigation.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RoutingAndNavigation.md), [BLUEPRINTS-StateAndDataFlow.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StateAndDataFlow.md), [BLUEPRINTS-BrowserInterop.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BrowserInterop.md) |

## Checklist

- [ ] Every module opens with a `//!` comment saying what it is, and pure logic lives in a `util` module with native tests
- [ ] `main` installs a panic hook that writes to the console and keeps the start address (or calls `capture_opened_query`) before `dioxus::launch`
- [ ] The root component calls the generated `configure_platform` in its first `use_hook`, handing it the application's session hooks when the backend has sign-in
- [ ] The root component links the generated stylesheet at `/assets/generated/tailwind.css` and the icon without a hash suffix
- [ ] The router is held back behind a splash until the server has said who is signed in
- [ ] The route enum ends with a typed catch-all, and an unknown id from the backend shows the same not-found page
- [ ] Links inside an application use `Link`; links to other applications, files and pages that must start afresh are plain anchors
- [ ] The signed-in layout redirects a signed-out visitor with `navigator().replace`, renders nothing signed-in until then, and accepts only a safe return path
- [ ] Who is signed in lives in one global signal, every change goes through one function, and that function tells the SignalR client
- [ ] Every page that loads data renders loading, error with a retry, empty and full
- [ ] Resources read their signals in the closure, not the `async` block; tasks are spawned from `use_hook` or handlers, never the component body
- [ ] Each page sets its title through `browser::set_title`, never `document::Title`
- [ ] Every `web-sys` type the application uses is switched on as a feature in its `Cargo.toml`, and no JavaScript of its own is written

---

**Where to go next**

- [09 - Components, forms and styling](09-components-forms-and-styling.md) - the next chapter: the screens these pages are made of, and the packaged Tailwind that styles them
- [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) - the generated calls every resource here holds
- [06 - Live updates with SignalR](06-live-updates-with-signalr.md) - the hubs the session signal connects and the change stamps that reload a list
- [The CodeBrix.WebPlatform repository](https://github.com/ellisnet/CodeBrix.WebPlatform) - the sample applications every recipe here comes from
