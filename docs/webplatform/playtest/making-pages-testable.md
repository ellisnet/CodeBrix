<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › [PlayTest](README.md) › Making pages testable</sub>

# Making pages testable

**This page is the other side of browser testing: what the frontend and the backend of a CodeBrix.WebPlatform application do so that CodeBrix.WebPlatform.PlayTest tests are short and never flaky.** Every control gets a native role, an accessible name and a test id; every page sets its title, one level-1 heading and a description; pages write what happened into a status line and an event log, and publish the state a test waits for as text or attributes. The backend keeps everything it remembers in one service a test can read and clear, and a few pages and endpoints exist to exercise the tests on purpose. Build pages this way from the start, and no test ever needs a CSS selector, a fixed delay or a peek into the WebAssembly.

Everything here comes from the ControlGallery sample in the [CodeBrix.WebPlatform.PlayTest repository](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery): a normal CodeBrix.WebPlatform application - an ASP.NET Core backend, its build program and a Rust (Dioxus) frontend compiled to WebAssembly, under the platform's strict Content-Security-Policy, with no JavaScript of its own - whose every page was built for the tests that drive it. The page code is Rust; the backend and test code is C#.

## Why it matters

The frontend runs inside the browser, so a test cannot read its model objects from C#. What a test CAN read is what the browser shows and reports - roles, names, text, attributes - and the backend's own services. So the page publishes what a test needs, in the same place a person looking at the page would see it:

| A test needs to know | The page or backend publishes |
| --- | --- |
| Which control to press | A native role and an accessible name, and a `data-testid` |
| Which page it is on | The browser title, one `h1`, a description |
| That an action happened | One sentence in a status line, and an entry in an event log |
| Who is signed in | A header line, on every page |
| That a slow page is complete | A read-out per part, and a "done" element |
| That a canvas has drawn | `data-state="ready"` and other attributes on the canvas element |
| That a feature fell back | A fallback element with its own test id and `data-state` |
| That audio runs | The audio context's state as text |
| What the backend stored | One state service a test reads and clears |

## Names, roles and test ids

### Give every control a native role, an accessible name and a test id

A test that finds a button by its role and visible name reads like what a user does, and survives restyling; a `data-testid` is the fallback for what has no useful name - a read-out line, a card, a log. Use the native element (`button`, `input`, `select`, `table`, `dialog`) so the browser gives it its role, give anything without visible text an `aria-label`, and give everything a `data-testid` attribute, written in Dioxus as the quoted attribute name `"data-testid"`.

The names section of the gallery's Locators page shows the cases a test meets: exact and substring names, a name that differs only in case, a name full of white space, an icon button named by `aria-label`, and a toggle whose state is `aria-pressed`. From [locators.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/locators.rs):

```rust
            Section { title: "Names: exact and substring", id: "names-section",
                div { class: "flex flex-wrap gap-2",
                    button { class: BUTTON, "data-testid": "save-exact", onclick: click("Save"), "Save" }
                    button { class: BUTTON, "data-testid": "save-as", onclick: click("Save as"), "Save as" }
                    button { class: BUTTON, "data-testid": "save-lower", onclick: click("save"), "save" }
                    button { class: BUTTON, "data-testid": "spaced-name", onclick: click("Extra spaces"), "   Extra    spaces   " }
                    button { class: BUTTON, "data-testid": "icon-button", "aria-label": "Close panel", onclick: click("Close panel"), "X" }
                    button {
                        class: if bold() { "rounded-md bg-sky-900 px-3 py-1 text-sm font-bold text-white" } else { BUTTON },
                        "data-testid": "bold-toggle",
                        "aria-pressed": if bold() { "true" } else { "false" },
                        onclick: move |_| {
                            let on = !bold();
                            bold.set(on);
                            note(log, format!("Bold: {on}"));
                        },
                        "Bold"
                    }
                }
            }
```

A test then finds the toggle by its role, its name and its pressed state, from [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    public async Task GetByRole_pressed_finds_a_toggle_button_by_its_state()
    {
        await Page.GotoAsync("/locators");
        var bold = Page.GetByRole(AriaRole.Button, new() { Name = "Bold" });
        await Expect(bold).ToHaveAttributeAsync("aria-pressed", "false");

        await bold.ClickAsync();

        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Bold", Pressed = true })).ToBeVisibleAsync();
        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Bold", Pressed = false })).ToHaveCountAsync(0);
        await Expect(Status).ToHaveTextAsync("Bold: true");
    }
```

### How names and test ids are matched

Knowing how PlayTest matches tells you how to name controls:

- **Names match as a case-insensitive substring with white space collapsed**, unless the test asks for `Exact = true`. So "Save", "Save as" and "save" all match `Name = "Save"`. Give controls names that differ by more than case when a test should tell them apart without `Exact`.
- **Accessible names, descriptions and roles are the BROWSER's own.** `GetByLabel` also matches `aria-label` and `aria-labelledby`.
- **An element with an `aria-label` but no role is not announced.** Give such elements a role - see [Publish a canvas's state on the canvas element](#publish-a-canvass-state-on-the-canvas-element).
- **`GetByTestId` is exact.** The attribute is `data-testid` unless `playTest.Selectors.SetTestIdAttribute("data-test")` changes it for locators created afterwards. Keep test ids stable and descriptive: they are a contract with the tests, like the visible text.
- **Role queries leave hidden elements out** unless a test asks for `IncludeHidden = true`.

Names and roles serve tests and assistive technology alike; test ids serve the elements that have neither. [Locators, actions and assertions](locators-actions-and-assertions.md) covers every locator kind from the test's side.

### Keep shadow roots open

Encapsulated markup - a widget whose styles and ids do not leak - lives in a shadow root. Only an OPEN shadow root lets a browser test's locators reach inside: the `GetBy...` locators find elements there, and a CSS selector matches in the document and inside each open shadow root, though one selector cannot cross a shadow boundary - chained locators can (`page.Locator("#host").Locator("button")`). Closed shadow roots are never reached. The gallery makes an open one from Rust when the host appears:

```rust
            Section { title: "Shadow root", id: "shadow-section",
                p { "An open shadow root, made from Rust through web-sys when the host appears; its button writes to the log." }
                div {
                    id: "shadow-host",
                    "data-testid": "shadow-host",
                    onmounted: move |_| attach_shadow(log),
                }
            }
        }
    }
}

/// Gives the host an open shadow root holding a button and a line of text, and makes the button write to the log.
fn attach_shadow(log: Log) {
    let Some(host) = web::element::<web_sys::Element>("shadow-host") else {
        return;
    };
    if host.shadow_root().is_some() {
        return;
    }
    let Ok(root) = host.attach_shadow(&web_sys::ShadowRootInit::new(web_sys::ShadowRootMode::Open)) else {
        return;
    };
    let document = web::document();
    let Ok(button) = document.create_element("button") else {
        return;
    };
    button.set_text_content(Some("Shadow button"));
    let _ = button.set_attribute("data-testid", "shadow-button");
    let Ok(text) = document.create_element("span") else {
        return;
    };
    text.set_text_content(Some(" Text inside the shadow root"));
    let _ = text.set_attribute("data-testid", "shadow-text");
    let _ = root.append_child(&button);
    let _ = root.append_child(&text);
    let app = web::InApp::capture();
    let handler = Closure::<dyn Fn()>::new(move || app.run(|| note(log, "Clicked: Shadow button")));
    let _ = button.add_event_listener_with_callback("click", handler.as_ref().unchecked_ref());
    // The button lives as long as the page; so does its handler.
    handler.forget();
}
```

Test ids set with `set_attribute` inside the root work like any other.

## Frame every page

Tests, and screen-reader users, need to know which page they are on. A predictable browser title "&lt;Page&gt; - &lt;Site&gt;", a single `h1` and a one-sentence description make "the page opened" a one-line assertion. One `Page` component in the gallery's [ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/ui.rs) takes the title, the description and the children:

```rust
/// The site's name, the end of every page's title.
pub const SITE_NAME: &str = "Control Gallery";

/// Adds an entry to a page's log (and so to its status line).
pub fn note(log: Log, text: impl Into<String>) {
    let mut log = log;
    let mut entries = log.write();
    entries.push(text.into());
    let excess = entries.len().saturating_sub(LOG_LIMIT);
    entries.drain(..excess);
}

/// A page: sets the browser's title to "<title> - Control Gallery", shows the title as the page's heading and the
/// description under it, then the page's content.
#[component]
pub fn Page(title: String, description: String, children: Element) -> Element {
    // CSP-safe: document.title through the platform's binding, never Dioxus's document::Title (a script).
    codebrix_webplatform::browser::set_title(&format!("{title} - {SITE_NAME}"));
    rsx! {
        h1 { class: "text-2xl font-semibold", "data-testid": "page-heading", "{title}" }
        p { class: "mt-1 max-w-3xl text-sm text-slate-600 dark:text-slate-400", "data-testid": "page-description", "{description}" }
        div { class: "mt-4 space-y-4", {children} }
    }
}

/// A titled group of controls.
#[component]
pub fn Section(title: String, #[props(default)] id: String, children: Element) -> Element {
    rsx! {
        section { class: "rounded-lg border border-slate-300 p-4 dark:border-slate-700", "data-testid": "{id}",
            h2 { class: "text-base font-semibold", "{title}" }
            div { class: "mt-2 space-y-2", {children} }
        }
    }
}
```

The title is set through the platform's `codebrix_webplatform::browser::set_title`, never Dioxus's `document::Title`, which runs a script the platform's Content-Security-Policy refuses. `set_title` only writes when the title changes, so calling it on every render is cheap. A page uses the component as its outer element:

```rust
/// The popups page.
#[component]
pub fn Popups() -> Element {
    let log: Log = use_signal(Vec::new);
    rsx! {
        Page {
            title: "Popups",
            description: "A link and a button that each open the target page in a new tab; the target page says which one opened it.",
            StatusLog { name: "popups", log }
            Section { title: "New tabs", id: "popup-section",
```

With every page framed the same way, one theory checks them all, from [NavigationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/NavigationTests.cs):

```csharp
    [Theory]
    [InlineData("/locators", "Locators")]
    [InlineData("/actions", "Actions")]
    [InlineData("/forms", "Forms")]
    [InlineData("/input", "Keyboard and pointer")]
    [InlineData("/dialogs", "Dialogs and menus")]
    [InlineData("/files", "Files")]
    [InlineData("/clipboard", "Clipboard")]
    [InlineData("/network", "Network")]
    [InlineData("/state", "Sign-in and storage")]
    [InlineData("/environment", "Environment")]
    [InlineData("/popups", "Popups")]
    [InlineData("/canvas", "Canvas")]
    [InlineData("/audio", "Audio")]
    public async Task Every_page_has_its_title_heading_and_description(string path, string title)
    {
        await Page.GotoAsync(path);

        await Expect(Page).ToHaveTitleAsync(title + " - Control Gallery");
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Level = 1 })).ToHaveTextAsync(title);
        await Expect(Id("page-description")).Not.ToBeEmptyAsync();
        await Expect(Page.GetByRole(AriaRole.Navigation, new() { Name = "Main" }).GetByRole(AriaRole.Link, new() { Name = title, Exact = true }))
            .ToContainClassAsync("font-semibold");
    }
```

Keep exactly ONE `h1` per page: `GetByRole(Heading, Level = 1)` is strict, and fails at once when two match.

## One table drives the navigation

A site with many pages, a navigation that links to each and a home page that lists them stays consistent when the route, the label, the test id and a summary live in one table. The navigation, the home page and the page titles then never disagree, and every link has a predictable test id. From [routes.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/routes.rs):

```rust
/// One entry of the navigation: the page, its label (also the page's title) and the link's test id, and a sentence on
/// what the page shows (the home page lists them).
pub struct NavEntry {
    /// The page.
    pub route: Route,
    /// The link's label, which is also the page's title.
    pub label: &'static str,
    /// The link's test id.
    pub id: &'static str,
    /// What the page shows.
    pub summary: &'static str,
}

/// The navigation: every page a visitor opens from the layout, with its label and test id.
pub fn navigation() -> Vec<(Route, &'static str, &'static str)> {
    pages().into_iter().map(|p| (p.route, p.label, p.id)).collect()
}

/// Every page of the navigation with its summary.
pub fn pages() -> Vec<NavEntry> {
    let entry = |route, label, id, summary| NavEntry { route, label, id, summary };
    vec![
        entry(Route::Home {}, "Home", "nav-home", "What the gallery is, and a link to every page."),
        entry(Route::Locators {}, "Locators", "nav-locators", "Buttons, text, labels, pictures, lists and a table: every way of finding an element."),
        entry(Route::Actions {}, "Actions", "nav-actions", "Click, double-click, right-click, hover and focus, and controls that are ready only after a moment."),
        entry(Route::Forms {}, "Forms", "nav-forms", "Every kind of form control, a form that posts to the backend, and an events field."),
        entry(Route::InputPage {}, "Keyboard and pointer", "nav-input", "Key chords, pointer positions, the wheel, scrolling and two kinds of drag and drop."),
        entry(Route::Dialogs {}, "Dialogs and menus", "nav-dialogs", "The browser's own dialogs, a modal dialog, a menu and tabs."),
        entry(Route::Files {}, "Files", "nav-files", "Choosing and uploading files, a file chooser opened from code, and downloads."),
        entry(Route::Clipboard {}, "Clipboard", "nav-clipboard", "Copy and paste through the clipboard and with the keyboard."),
        entry(Route::Network {}, "Network", "nav-network", "Calls to the backend that succeed, fail or take a while, a WebSocket, a live chat and the console."),
        entry(Route::StatePage {}, "Sign-in and storage", "nav-state", "Signing in and out, a preference kept in the browser, and cookies."),
        entry(Route::Environment {}, "Environment", "nav-environment", "What the page sees of the browser: size, orientation, colour scheme, language, time zone, permissions."),
        entry(Route::Popups {}, "Popups", "nav-popups", "A link and a button that open another page in a new tab."),
        entry(Route::Canvas {}, "Canvas", "nav-canvas", "A picture drawn with WebGPU, and the same picture on a 2D canvas."),
        entry(Route::Audio {}, "Audio", "nav-audio", "A tone played with the browser's own audio."),
        entry(Route::SlowPage {}, "Slow page", "nav-slow", "A page that waits for the backend before it is complete."),
        entry(Route::Redirect {}, "Redirect", "nav-redirect", "A page that sends the browser on to another address by itself."),
    ]
}
```

The layout renders the navigation as a `nav` named "Main", with a `Link` per entry carrying its test id and an `active_class` that bolds the current page, from [layout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/layout.rs):

```rust
            div { class: "mx-auto max-w-7xl px-4 py-4 landscape:grid landscape:grid-cols-[12rem_1fr] landscape:gap-8",
                nav { class: "portrait:mb-4 portrait:border-b portrait:border-slate-300 portrait:pb-3 dark:portrait:border-slate-700", "aria-label": "Main", "data-testid": "main-nav",
                    ul { class: "flex flex-wrap gap-x-4 gap-y-1 text-sm landscape:flex-col landscape:flex-nowrap",
                        for (route, label, id) in navigation() {
                            li { key: "{id}",
                                Link {
                                    to: route,
                                    class: "text-slate-700 underline-offset-2 hover:underline dark:text-slate-300",
                                    active_class: "font-semibold text-sky-800 dark:text-sky-300",
                                    "data-testid": id,
                                    "{label}"
                                }
                            }
                        }
                    }
                }
                main { class: "min-w-0", "data-testid": "page-content", Outlet::<Route> {} }
```

The home page lists the same entries, with the test id prefixed `home-`, from [home.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/home.rs):

```rust
            ul { "data-testid": "home-pages", "aria-label": "Pages", class: "space-y-1",
                for page in pages().into_iter().skip(1) {
                    li { key: "{page.id}",
                        Link { to: page.route, class: LINK, "data-testid": "home-{page.id}", "{page.label}" }
                        span { class: "text-sm text-slate-600 dark:text-slate-400", " - {page.summary}" }
                    }
                }
            }
```

Two details pay off in the tests. The label is also the page's title, so a test finds the link by the same name it then expects in the `h1` - and checks that the current link carries `font-semibold` from `active_class`. And `aria-label: "Main"` on the `nav` gives tests `GetByRole(AriaRole.Navigation, new() { Name = "Main" })`, which scopes link lookups away from same-named links in the page. The layout itself switches between a column and a row of links with Tailwind's `landscape:` and `portrait:` variants alone; [08 - The frontend: structure, routing and state](../08-the-frontend-structure-routing-and-state.md) covers routes and layouts.

## Write down what happened

### A status line and an event log

Many actions leave nothing else on the page a test could assert: a double-click, a focus, a held key, a dialog that closed. A status line showing the newest event and a log of every event let a person watch the page, and let a test assert with the retrying `Expect` instead of peeking into the WebAssembly. Each page owns a `Log` signal, calls `note(log, "...")` from its handlers, and renders `StatusLog { name, log }`:

```rust
/// What a page has seen, newest last; the status line shows the newest entry.
pub type Log = Signal<Vec<String>>;

/// The most entries a log keeps (the oldest go first).
const LOG_LIMIT: usize = 300;
```

```rust
/// A page's status line (`role="status"`, test id `<name>-status`, the newest entry) and its log (a list named
/// "Event log", test id `<name>-log`, every entry oldest first, each item with test id `<name>-log-entry`). Both have
/// FIXED heights (the log scrolls), so that writing to them never moves the controls below.
#[component]
pub fn StatusLog(name: String, log: Log) -> Element {
    let entries = log();
    let last = entries.last().cloned().unwrap_or_default();
    rsx! {
        div { class: "rounded-lg bg-slate-100 p-3 text-sm dark:bg-slate-900",
            p { role: "status", "data-testid": "{name}-status", "aria-live": "polite", class: "h-6 truncate font-mono", "{last}" }
            ol { "data-testid": "{name}-log", "aria-label": "Event log", class: "mt-2 h-32 overflow-y-auto font-mono text-xs",
                for (index, entry) in entries.iter().enumerate() {
                    li { key: "{index}", "data-testid": "{name}-log-entry", "{entry}" }
                }
            }
        }
    }
}
```

A page wires it up with one signal and one element, from [actions.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/actions.rs):

```rust
    rsx! {
        Page {
            title: "Actions",
            description: "Mouse actions and focus, controls that become ready after a moment, a counter, and buttons that must be scrolled to.",
            StatusLog { name: "actions", log }

            Section { title: "Mouse actions", id: "mouse-section",
                div { class: "flex flex-wrap items-center gap-2",
                    button { class: BUTTON, "data-testid": "click-button", onclick: move |_| note(log, "Clicked: Click me"), "Click me" }
```

The test class reads both through their test ids, and every action has one thing to assert, from [ActionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ActionTests.cs):

```csharp
    private ILocator Status => Id("actions-status");

    private ILocator Log => Id("actions-log");
```

```csharp
    public async Task ClickAsync_waits_for_a_button_that_is_enabled_later()
    {
        await Page.GotoAsync("/actions");
        var later = Page.GetByRole(AriaRole.Button, new() { Name = "Enabled later" });
        await Expect(later).ToBeDisabledAsync();

        await later.ClickAsync();

        await Expect(later).ToBeEnabledAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Enabled later");
    }
```

The rules that make this work:

- **Write one fixed, readable sentence per event** ("Clicked: Save", "Confirm result: true"). Tests assert the exact text, so changing a sentence changes the tests.
- **The status line gives every action one thing to assert** (`ToHaveTextAsync`); the log keeps the history for `ToContainTextAsync`.
- **Fixed heights matter.** Every action waits for its element to be STABLE; a layout that shifts as messages arrive makes the next click wait, or land on the wrong control.
- **The log keeps the newest 300 entries.** A page that logged every pointer move would flood it - see the next section.

### Count pointer moves in a read-out

Continuous pointer movement fires dozens of events. Logging each would push out the events a test cares about; a counter and the last position are enough to prove that movement arrived and where it ended. One closure factory builds the handler for each pointer event kind: `pointermove` increments a `moves` signal and sets `last_move`, and every other kind writes a log line, from [input.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/input.rs):

```rust
    let pointer = move |kind: &'static str| {
        move |e: PointerEvent| {
            if let Some(event) = e.data().downcast::<web_sys::PointerEvent>() {
                let line = format!("{kind} {},{} button={} buttons={} type={}", event.offset_x(), event.offset_y(), event.button(), event.buttons(), event.pointer_type());
                if kind == "pointermove" {
                    let (mut moves, mut last_move) = (moves, last_move);
                    moves += 1;
                    last_move.set(format!("{},{} buttons={}", event.offset_x(), event.offset_y(), event.buttons()));
                } else {
                    note(log, line);
                }
            }
        }
    };
```

```rust
            Section { title: "Pointer", id: "pointer-section",
                div {
                    role: "img",
                    "aria-label": "Pointer area",
                    "data-testid": "pointer-area",
                    class: "h-48 w-full touch-none select-none rounded bg-sky-100 dark:bg-sky-950",
                    onpointerdown: pointer("pointerdown"),
                    onpointerup: pointer("pointerup"),
                    onpointermove: pointer("pointermove"),
                    onclick: move |e| {
                        if let Some(event) = e.data().downcast::<web_sys::MouseEvent>() {
                            note(log, format!("click {},{} button={} detail={}{}", event.offset_x(), event.offset_y(), event.button(), event.detail(), modifiers(event)));
                        }
                    },
                    ondoubleclick: move |_| note(log, "dblclick"),
                    oncontextmenu: move |e| {
                        e.prevent_default();
                        note(log, "contextmenu");
                    },
                }
                p { class: READOUT, "data-testid": "pointer-moves", "Moves: {moves}" }
                p { class: READOUT, "data-testid": "pointer-last-move", "Last move: {last_move}" }
            }
```

`offset_x` and `offset_y` are relative to the target element, so a test that clicks at a position inside the area asserts the same numbers - [Forms, input, dialogs and files](forms-input-dialogs-and-files.md#the-mouse-at-exact-positions) shows those tests. `touch-none select-none` stop the browser from scrolling or selecting text while the pointer is dragged.

## Publish the state a test waits for

### Show who is signed in

Sign-in is a precondition for many tests. A header line that always says who is signed in gives every test one assertion for "the sign-in took effect", on any page. The gallery keeps the user in a global signal, from [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/main.rs):

```rust
/// The signed-in user as the pages know it (None: nobody, or not known yet).
pub static SIGNED_IN: GlobalSignal<Option<SignedInUser>> = Signal::global(|| None);
```

and the layout's header renders it under the test id `header-user`, from [layout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/layout.rs):

```rust
pub fn SiteLayout() -> Element {
    let user = SIGNED_IN();
    rsx! {
        div { class: "min-h-dvh",
            header { class: "border-b border-slate-300 bg-slate-100 dark:border-slate-700 dark:bg-slate-900",
                div { class: "mx-auto flex max-w-7xl items-center justify-between px-4 py-3",
                    span { class: "text-lg font-semibold text-sky-800 dark:text-sky-300", "data-testid": "site-name", "{SITE_NAME}" }
                    span { class: "text-sm", "data-testid": "header-user",
                        match user {
                            Some(user) => rsx! { "Signed in as {user.display_name}" },
                            None => rsx! { "Not signed in" },
                        }
                    }
                }
            }
```

The test step every class reuses signs in through the form and finishes on that visible change, from [GallerySteps.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/GallerySteps.cs):

```csharp
    /// <summary>Signs a demonstration user in on the "Sign-in and storage" page, as a visitor would.</summary>
    /// <param name="page">The page to sign in on (it is taken to /state).</param>
    /// <param name="userName">alice or bob.</param>
    /// <returns>The sign-in, finished when the page shows the user.</returns>
    public static async Task SignInAsync(IPage page, string userName)
    {
        await page.GotoAsync("/state");
        var form = page.GetByRole(AriaRole.Form, new() { Name = "Sign in" });
        await form.GetByLabel("User name").FillAsync(userName);
        await form.GetByLabel("Password").FillAsync(userName + "-password");
        await form.GetByRole(AriaRole.Button, new() { Name = "Sign in" }).ClickAsync();
        await Assertions.Expect(page.GetByTestId("signed-in-as")).ToHaveTextAsync("Signed in as " + userName);
    }
}
```

The step finishes on what the page SHOWS, not on the request: the retrying `Expect` waits for the user's name, which is what the next step depends on. [Network, state and environment](network-state-and-environment.md#sign-in-and-what-the-browser-keeps) shows the sign-in tests.

### Show a page's loading as text, and say when everything is in

A page that loads data and a resource from the backend must not be asserted half-way, and a test should not wait on load states either: a CodeBrix.WebPlatform page renders AFTER the browser's `load` event, once the WebAssembly runs. A read-out for each part and a final "done" element give the test one thing to wait for. The gallery's slow page starts the data request in `use_hook`, tracks the picture with the image's `onload` and `onerror`, and renders `slow-done` only when both are in, from [navigation.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/navigation.rs):

```rust
/// The slow page.
#[component]
pub fn SlowPage() -> Element {
    let log: Log = use_signal(Vec::new);
    let mut data = use_signal(|| "loading".to_string());
    let mut picture = use_signal(|| "loading".to_string());
    use_hook(move || {
        spawn(async move {
            match network::slow(Some(SLOW_MS)).await {
                Ok(answer) => {
                    data.set(format!("loaded after {} ms", answer.delay_ms));
                    note(log, "Slow data loaded");
                }
                Err(error) => data.set(format!("error: {}", error.message())),
            }
        });
    });
    let both = data().starts_with("loaded") && picture() == "loaded";
    rsx! {
        Page {
            title: "Slow page",
            description: "Data and a picture the backend answers only after a moment and a half; the page says when both are in.",
            StatusLog { name: "slow", log }
            p { class: READOUT, "data-testid": "slow-data", "Data: {data}" }
            img {
                src: network::slow_picture_url(Some(SLOW_MS)),
                alt: "A picture the backend answers late",
                width: "64",
                height: "64",
                "data-testid": "slow-picture",
                onload: move |_| {
                    picture.set("loaded".to_string());
                    note(log, "Slow picture loaded");
                },
                onerror: move |_| picture.set("failed".to_string()),
            }
            p { class: READOUT, "data-testid": "slow-picture-state", "Picture: {picture}" }
            if both {
                p { class: "font-semibold", "data-testid": "slow-done", "Slow page loaded" }
            }
        }
    }
}
```

The picture's address comes from the generated client: the backend action is marked `[WireFile]`, so the generator makes a URL function (`network::slow_picture_url`) with its query parameter. From [NetworkController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/backend/ControlGallery.Api/Controllers/NetworkController.cs):

```csharp
    /// <summary>The gallery's picture (an SVG), answered after a delay: the resource the slow page waits for.</summary>
    /// <param name="ms">The delay in milliseconds (clamped to 0..<see cref="MaximumDelayMs"/>).</param>
    /// <param name="cancellationToken">Ends the wait when the browser gives up.</param>
    /// <returns>200 image/svg+xml, never stored.</returns>
    [HttpGet("slow-picture.svg")]
    [WireFile]
    public async Task<IActionResult> SlowPicture([FromQuery] int ms = 1500, CancellationToken cancellationToken = default)
    {
        await Task.Delay(Math.Clamp(ms, 0, MaximumDelayMs), cancellationToken);
        Response.Headers.CacheControl = "no-store";
        return File(Encoding.UTF8.GetBytes(GalleryPicture.Svg), "image/svg+xml");
    }
```

The test waits for the one element, then checks each part:

```csharp
    public async Task Slow_page_is_complete_once_the_backend_has_answered()
    {
        await Page.GotoAsync("/slow");

        await Expect(Id("slow-done")).ToBeVisibleAsync(new() { Timeout = 15000 });
        await Expect(Id("slow-data")).ToHaveTextAsync("Data: loaded after 1500 ms");
        await Expect(Id("slow-picture-state")).ToHaveTextAsync("Picture: loaded");
        await Expect(Page.GetByAltText("A picture the backend answers late")).ToBeVisibleAsync();
    }
```

Notice `onerror`: it sets "failed", so a broken resource ends the wait with a readable state instead of a time-out. [05 - Endpoint kinds](../05-endpoint-kinds.md) covers file answers and their generated URL functions.

### Say on a new tab who opened it

A test of a link with `target="_blank"` or of `window.open` must know that the new page is the right one and how it was opened. A target page that prints the query it was opened with, and whether it has an opener, makes that a text assertion. Both openers add `?from=...`; the target reads it with the platform's `opened_query_value` (the router drops the query from the address) and checks `window.opener()`, from [popups.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/popups.rs):

```rust
/// The page the popups open: it says who opened it.
#[component]
pub fn PopupTarget() -> Element {
    let from = codebrix_webplatform::browser::opened_query_value("from").unwrap_or_else(|| "nobody".to_string());
    let has_opener = web::window().opener().map(|o| !o.is_null() && !o.is_undefined()).unwrap_or(false);
    rsx! {
        Page {
            title: "Popup target",
            description: "The page the popups page opens in a new tab.",
            p { "data-testid": "popup-target-marker", "This is the popup target page." }
            p { class: READOUT, "data-testid": "popup-opened-by", "Opened by: {from}" }
            p { class: READOUT, "data-testid": "popup-has-opener", "Has opener: {has_opener}" }
        }
    }
}
```

A link with `target="_blank"` gives the new page no opener in current browsers, so the test asserts "Has opener: false"; `window.open` keeps it. The opening page logs "window.open: blocked" when `window.open` returns no window, so a popup blocker shows up in the status line. The tests are in [Forms, input, dialogs and files](forms-input-dialogs-and-files.md#popups-and-new-tabs).

### Publish a canvas's state on the canvas element

A WebGPU canvas, a game or a plot draws pixels a test cannot read as text, and the state behind them lives in the WebAssembly. Writing the few facts a test needs as attributes on the canvas element lets the test wait for them with the retrying `Expect`, and check the picture separately with `PixelStats`. The gallery's canvas renderer sets:

| Attribute | When | Meaning |
| --- | --- | --- |
| `data-frame-count` | Every frame | Frames drawn so far |
| `role="img"` | First frame | Makes the canvas's label its accessible name |
| `data-state="ready"` | First frame | The picture is there |
| `data-adapter` | First frame | The GPU adapter's name |
| `data-testid` | First frame | `webgpu-canvas` |
| `data-surface` | Every frame | The drawing surface's size, such as `320x180` |

The renderer's code and the test that waits for it are in [Canvas, audio and evidence](canvas-audio-and-evidence.md#publish-the-canvass-state-then-wait-for-it). Three rules carry over to any canvas:

- **These are the application's own attributes.** The canvas host sets none of them, so the names are yours to choose and document.
- **Add `role="img"` yourself.** The canvas host gives a decorative canvas an `aria-label` but no role, and an element with a label and no role is not announced.
- **Write the per-frame attribute cheaply**, with one `set_attribute`; set the others only once. The gallery's 2D canvas sets `data-state="ready"` after drawing.

### Give a fallback a test id and a data-state too

Whether a browser offers WebGPU depends on the browser and the machine - Firefox has none, and Chrome can be started with it off. A test that accepts either outcome needs both outcomes to be findable, with the same attribute to tell them apart. The gallery's `WebGpuBoundary` renders its `fallback` when WebGPU is unavailable: a `role="status"` message with test id `webgpu-fallback` and `data-state="unavailable"`, mirroring the canvas's `data-state="ready"`, including the library's advice text. From [canvas.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/canvas.rs):

```rust
            Section { title: "WebGPU", id: "webgpu-section",
                WebGpuBoundary {
                    fallback: |reason: GpuUnavailable| rsx! {
                        div {
                            role: "status",
                            "data-testid": "webgpu-fallback",
                            "data-state": "unavailable",
                            class: "rounded bg-amber-100 p-3 text-sm text-amber-900 dark:bg-amber-950 dark:text-amber-200",
                            "WebGPU is not available in this browser ({reason.advice()}), so the WebGPU picture is not drawn."
                        }
                    },
                    ShapesCanvas {}
                }
            }
```

PlayTest can start Chrome and Edge with the GPU switched off (`PlayTestOptions.WebGpu = PlayTestWebGpu.Unavailable`) so a test sees the fallback on purpose; that option holds for the application's whole life, so the fallback test gets an application of its own. The [WebGpu add-in](../add-ins/WebGpu.md) page covers `WebGpuBoundary` and the no-WebGPU path.

### Show an audio context's state as text

A test cannot assert that sound sounds right, but it can assert that an audio context runs. Showing the context's state as the browser reports it, and whether the tone plays, gives a test - and a person checking a muted machine - something to read. The gallery's Audio page keeps `state` and `playing` signals, updates `state` from the context's `statechange` handler (run inside the Dioxus runtime through `InApp`), and can start without a click when opened as `/audio?autostart`, from [audio.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/audio.rs):

```rust
#[component]
pub fn Audio() -> Element {
    let log: Log = use_signal(Vec::new);
    let state = use_signal(|| "none".to_string());
    let playing = use_signal(|| false);
    let tone = use_hook(|| Rc::new(RefCell::new(Tone::default())));
    let app = use_hook(web::InApp::capture);
    let autostart = use_hook(|| codebrix_webplatform::browser::opened_query_value("autostart").is_some());
    use_hook({
        let (tone, app) = (tone.clone(), app.clone());
        move || {
            if autostart {
                note(log, "Autostart requested");
                play(&tone, &app, log, state, playing);
            }
        }
    });
```

```rust
                p { class: READOUT, "data-testid": "audio-state", "Audio context: {state}" }
                p { class: READOUT, "data-testid": "tone-playing", "Tone playing: {playing}" }
```

A browser that requires a user gesture leaves the context "suspended"; the browsers PlayTest launches let sound start without one (`app.Audio.StartsWithoutUserGesture`). PlayTest can also observe the context from outside the page on Chrome and Edge, with `app.Audio.WaitForRunningAsync(page)` - see [Canvas, audio and evidence](canvas-audio-and-evidence.md#sound). The same read-outs suit a page that plays through the [Audio add-in](../add-ins/Audio.md).

## Pages and endpoints that exercise the tests on purpose

### Controls that are ready only after a moment

Real pages have buttons that enable after a load, appear late, slide in, or sit under a spinner overlay. A page with each case on a known timer is how you prove - and show - that a test's actions wait for an element to be actionable instead of failing or clicking the wrong thing. The gallery flips signals for enabled, appeared and covered from one task that sleeps a second when the page is shown, from [actions.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/actions.rs):

```rust
/// How long the waiting cases wait, in milliseconds.
pub const WAIT_MS: u32 = 1000;

/// The actions page.
#[component]
pub fn Actions() -> Element {
    let log: Log = use_signal(Vec::new);
    let mut tooltip = use_signal(|| false);
    let mut enabled = use_signal(|| false);
    let mut appeared = use_signal(|| false);
    let mut covered = use_signal(|| true);
    let mut count = use_signal(|| 0u32);
    use_hook(move || {
        spawn(async move {
            web::sleep(WAIT_MS).await;
            enabled.set(true);
            appeared.set(true);
            covered.set(false);
            note(log, "Timers done");
        });
    });
```

```rust
            Section { title: "Ready after a moment", id: "waiting-section",
                div { class: "flex flex-wrap items-center gap-2",
                    button {
                        class: BUTTON,
                        disabled: !enabled(),
                        "data-testid": "enabled-later",
                        onclick: move |_| note(log, "Clicked: Enabled later"),
                        "Enabled later"
                    }
                    if appeared() {
                        button { class: BUTTON, "data-testid": "appears-later", onclick: move |_| note(log, "Clicked: Appeared later"), "Appeared later" }
                    }
                }
                div { class: "h-12",
                    button {
                        class: "{BUTTON} gallery-slide",
                        "data-testid": "moving-button",
                        onclick: move |_| note(log, "Clicked: Moving target"),
                        "Moving target"
                    }
                }
                div { class: "relative inline-block",
                    button { class: BUTTON, "data-testid": "covered-button", onclick: move |_| note(log, "Clicked: Covered button"), "Covered button" }
                    if covered() {
                        div {
                            class: "absolute -inset-2 flex items-center justify-center bg-amber-300 text-xs text-slate-900",
                            "data-testid": "overlay",
                            onclick: move |_| note(log, "Clicked: Overlay"),
                            "Overlay"
                        }
                    }
                }
            }
```

The moving button slides by a CSS keyframe rule in the application's `tailwind.css`, because inline styles are refused by the Content-Security-Policy:

```css
/* The actions page's moving button: slides right for one second, then stays where it stopped. */
@keyframes gallery-slide {
  from { transform: translateX(0); }
  to { transform: translateX(240px); }
}

.gallery-slide {
  animation: gallery-slide 1s ease-in-out forwards;
}
```

The test does nothing special: the click waits until the button is enabled, present, still and uncovered, and the overlay's own logged click handler proves it was never hit:

```csharp
    public async Task ClickAsync_waits_until_nothing_covers_the_button()
    {
        await Page.GotoAsync("/actions");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Covered button" }).ClickAsync();

        await Expect(Status).ToHaveTextAsync("Clicked: Covered button");
        await Expect(Log).Not.ToContainTextAsync("Clicked: Overlay");
        await Expect(Id("overlay")).ToHaveCountAsync(0);
    }
```

Start such timers when the page is shown, not when the application starts, so the wait is the same however the test arrived.

### Answer slowly, with a failure or with known headers, on purpose

What a page does with the network is part of what it does: the "waiting..." state, the message for a 500 and a 404, the headers a response carries. Endpoints that do exactly one of these, every time, let a test assert the page's handling with no route stubbing, and let a person see it. The gallery's `NetworkController` has a fast JSON answer with a call counter, an echo, a delay taken from the query string (clamped, and canceled when the browser gives up), a 500 and a 404 with the platform's problem body, and an answer with distinctive headers:

```csharp
    /// <summary>The longest delay the delayed endpoints wait, in milliseconds.</summary>
    public const int MaximumDelayMs = 30000;

    /// <summary>The title of the 500 answer of <see cref="Fail"/>.</summary>
    public const string FailTitle = "The call failed on purpose.";

    /// <summary>The title of the 404 answer of <see cref="Missing"/>.</summary>
    public const string MissingTitle = "There is nothing at this address.";

    private readonly GalleryState state;

    /// <summary>Creates the controller.</summary>
    /// <param name="state">The backend's state.</param>
    public NetworkController(GalleryState state)
    {
        this.state = state;
    }

    /// <summary>A fast JSON answer.</summary>
    /// <returns>200 with the message "fast" and the call count.</returns>
    [HttpGet("fast")]
    [ProducesResponseType(typeof(FastAnswer), StatusCodes.Status200OK)]
    public IActionResult Fast()
    {
        Response.Headers.CacheControl = "no-store";
        return Ok(new FastAnswer { Message = "fast", Count = state.NextFast() });
    }

    /// <summary>Echoes the text it is sent.</summary>
    /// <param name="request">The text.</param>
    /// <returns>200 with the same text, its length and the echo count.</returns>
    [HttpPost("echo")]
    [ProducesResponseType(typeof(EchoAnswer), StatusCodes.Status200OK)]
    public IActionResult Echo([FromBody] EchoRequest request)
    {
        var text = request?.Text ?? "";
        var count = state.NoteEcho(text);
        return Ok(new EchoAnswer { Text = text, Length = text.Length, Count = count });
    }

    /// <summary>Answers after a delay.</summary>
    /// <param name="ms">The delay in milliseconds (clamped to 0..<see cref="MaximumDelayMs"/>).</param>
    /// <param name="cancellationToken">Ends the wait when the browser gives up.</param>
    /// <returns>200 with the delay used.</returns>
    [HttpGet("slow")]
    [ProducesResponseType(typeof(SlowAnswer), StatusCodes.Status200OK)]
    public async Task<IActionResult> Slow([FromQuery] int ms = 1000, CancellationToken cancellationToken = default)
    {
        var delay = Math.Clamp(ms, 0, MaximumDelayMs);
        await Task.Delay(delay, cancellationToken);
        return Ok(new SlowAnswer { DelayMs = delay });
    }

    /// <summary>Always fails with 500 and the standard problem body (code server_error).</summary>
    /// <remarks>
    /// The 204 declaration is never sent: the backend mapper needs every action to declare a success answer, and a
    /// 204 with no body gives the generated client a function that returns nothing on success.
    /// </remarks>
    /// <returns>500.</returns>
    [HttpGet("fail")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    public IActionResult Fail()
        => new ApiProblemResult(new ApiProblem
        {
            Title = FailTitle,
            Status = StatusCodes.Status500InternalServerError,
            Code = ApiProblemCodes.ServerError,
        });

    /// <summary>Always answers 404 with the standard problem body (code not_found).</summary>
    /// <remarks>
    /// The 204 declaration is never sent: the backend mapper needs every action to declare a success answer (see
    /// <see cref="Fail"/>).
    /// </remarks>
    /// <returns>404.</returns>
    [HttpGet("missing")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    public IActionResult Missing() => new ApiProblemResult(ApiProblems.NotFound(MissingTitle));

    /// <summary>
    /// An answer with distinctive headers: <c>X-Gallery-Demo: headers</c>, <c>X-Gallery-Request-Id: n</c>
    /// (the call count) and <c>Cache-Control: no-store</c>.
    /// </summary>
    /// <returns>200 with the header names and the request id.</returns>
    [HttpGet("headers")]
    [ProducesResponseType(typeof(HeadersAnswer), StatusCodes.Status200OK)]
    public IActionResult Headers()
    {
        var id = state.NextHeaders();
        Response.Headers["X-Gallery-Demo"] = "headers";
        Response.Headers["X-Gallery-Request-Id"] = id.ToString(CultureInfo.InvariantCulture);
        Response.Headers.CacheControl = "no-store";
        return Ok(new HeadersAnswer
        {
            HeaderNames = new List<string> { "X-Gallery-Demo", "X-Gallery-Request-Id", "Cache-Control" },
            RequestId = id,
        });
    }
```

- **Clamp a delay a caller can choose**, and take the `CancellationToken`, so a closed page does not keep the server waiting.
- **`Cache-Control: no-store`** on answers whose content changes per call keeps a counter honest across reloads.
- **An error status is a response, not a failed request**: in PlayTest, `RequestFailed` is only for network errors and aborts.

The tests that call these endpoints are in [Network, state and environment](network-state-and-environment.md#watching-calls-to-the-backend); the problem body and the success-answer rule of the backend mapper are in [04 - The backend contract and the generated client](../04-the-backend-contract-and-the-generated-client.md).

### Echo what the backend received

A form or an upload goes through serialization on its way to the backend. An answer that echoes what arrived - each field as text, each file's size and hash - lets ONE assertion prove the whole path, and shows a person what was sent. The gallery's `FormsController.Submit` keeps the post in the state service and answers a receipt with every field as text under its camelCase name, from [FormsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/backend/ControlGallery.Api/Controllers/FormsController.cs):

```csharp
    /// <summary>Receives the form.</summary>
    /// <param name="submission">Every control of the form.</param>
    /// <returns>200 with the receipt; 400 validation_failed (field fullName) when the full name is blank.</returns>
    [HttpPost("submit")]
    [ProducesResponseType(typeof(FormReceipt), StatusCodes.Status200OK)]
    public IActionResult Submit([FromBody] FormSubmission submission)
    {
        if (submission == null || string.IsNullOrWhiteSpace(submission.FullName))
        {
            return new ApiProblemResult(ApiProblems.Validation("fullName", FullNameRequired));
        }

        var number = state.NoteFormPost(submission);
        var fields = new Dictionary<string, string>
        {
            ["fullName"] = submission.FullName ?? "",
            ["email"] = submission.Email ?? "",
            ["quantity"] = submission.Quantity ?? "",
            ["comments"] = submission.Comments ?? "",
            ["subscribe"] = submission.Subscribe ? "true" : "false",
            ["plan"] = submission.Plan ?? "",
            ["country"] = submission.Country ?? "",
            ["toppings"] = string.Join(",", submission.Toppings ?? new List<string>()),
            ["volume"] = submission.Volume.ToString(CultureInfo.InvariantCulture),
            ["date"] = submission.Date ?? "",
            ["time"] = submission.Time ?? "",
            ["colour"] = submission.Colour ?? "",
        };
        return Ok(new FormReceipt
        {
            Number = number,
            Summary = "Received #" + number.ToString(CultureInfo.InvariantCulture) + " from " + submission.FullName.Trim(),
            Fields = fields,
        });
    }
```

The page posts through the generated client, sorts the fields and shows them in `form-result`, from [forms.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/forms.rs):

```rust
        spawn(async move {
            match forms::submit(&submission).await {
                Ok(receipt) => {
                    let mut fields: Vec<String> = receipt.fields.iter().map(|(k, v)| format!("{k}={v}")).collect();
                    fields.sort();
                    result.set(format!("{} | {}", receipt.summary, fields.join("; ")));
                    note(log, format!("submit: {}", receipt.summary));
                }
                Err(error) => {
                    result.set(format!("error: {}", error.message()));
                    note(log, format!("submit: error {}", error.message()));
                }
            }
        });
```

Uploads are echoed the same way: `FilesController.Upload` answers the name, size and lower-case SHA-256 of each file, which the page shows in its `uploaded-*` read-outs, from [FilesController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/backend/ControlGallery.Api/Controllers/FilesController.cs):

```csharp
    /// <summary>Receives the files chosen in one input and answers what it saw of each.</summary>
    /// <param name="request">The files.</param>
    /// <returns>200 with name, size and SHA-256 per file; 400 when no file was sent.</returns>
    [HttpPost("upload")]
    [RequestSizeLimit(64 * 1024 * 1024)]
    [ProducesResponseType(typeof(UploadReceipt), StatusCodes.Status200OK)]
    public IActionResult Upload([FromBody] UploadRequest request)
    {
        if (request?.Files == null || request.Files.Count == 0)
        {
            return new ApiProblemResult(ApiProblems.Validation("files", "Choose at least one file."));
        }

        var received = new List<ReceivedFile>();
        foreach (var file in request.Files)
        {
            var bytes = file?.Content ?? Array.Empty<byte>();
            received.Add(new ReceivedFile
            {
                Name = file?.Name ?? "",
                Size = bytes.LongLength,
                Sha256 = Convert.ToHexStringLower(SHA256.HashData(bytes)),
            });
        }

        state.NoteUploads(received);
        return Ok(new UploadReceipt { Input = request.Input ?? "", Files = received });
    }
```

Sort the echoed fields before showing them: a dictionary's order is not a contract, and the test asserts one exact line. Format numbers with the invariant culture on the backend, so the echo never depends on the server's locale. The tests that read these echoes are [Submitting a form](forms-input-dialogs-and-files.md#submitting-a-form-and-checking-what-the-backend-received) and [Uploads](forms-input-dialogs-and-files.md#uploads).

## A backend a test can read and reset

### One singleton for everything the backend remembers

A browser test should check the backend's side too - the form post arrived, the user is counted as signed in, the upload was hashed - and every test must start from a clean backend. The frontend's model lives in the browser and cannot be read from C#, but the backend's can. The gallery keeps everything its controllers and hub remember in one `GalleryState` class, behind one lock, with a `Reset()` that forgets everything and a `Snapshot()` copy for an HTTP answer. From [GalleryState.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/backend/ControlGallery.Api/State/GalleryState.cs):

```csharp
/// <summary>
/// Everything the backend remembers, in one singleton service, so that a test that runs the backend inside its own
/// process can read it (and prepare it) through the backend's services, and a test against a running backend can
/// read it with <c>GET /api/test/state</c> and clear it with <c>POST /api/test/reset</c>. Every member is safe to use
/// from several requests at once. Nothing here survives a restart.
/// </summary>
public sealed class GalleryState
{
    private readonly object gate = new object();
    private readonly List<string> signIns = new List<string>();
    private readonly HashSet<string> signedIn = new HashSet<string>();
    private readonly List<ReceivedFile> uploads = new List<ReceivedFile>();
    private readonly List<FormSubmission> formPosts = new List<FormSubmission>();
    private readonly List<ChatMessage> chatMessages = new List<ChatMessage>();
    private readonly List<string> echoTexts = new List<string>();
    private readonly List<string> webSocketMessages = new List<string>();
    private int fastCount;
    private int headersCount;

    /// <summary>The user names of every successful sign-in, oldest first (a name appears once per sign-in).</summary>
    public IReadOnlyList<string> SignIns
    {
        get { lock (gate) { return signIns.ToList(); } }
    }
```

```csharp
    /// <summary>
    /// Forgets everything: sign-ins, uploads, form posts, chat and WebSocket messages, echo texts and the counters.
    /// A browser's session cookie stays valid (the cookie carries the session), but the user no longer appears in
    /// <see cref="SignedInUsers"/>.
    /// </summary>
    public void Reset()
    {
        lock (gate)
        {
            signIns.Clear();
            signedIn.Clear();
            uploads.Clear();
            formPosts.Clear();
            chatMessages.Clear();
            echoTexts.Clear();
            webSocketMessages.Clear();
            fastCount = 0;
            headersCount = 0;
        }
    }

    /// <summary>A copy of everything, for <c>GET /api/test/state</c>.</summary>
    /// <returns>The copy.</returns>
    public GalleryStateSnapshot Snapshot()
    {
        lock (gate)
        {
            return new GalleryStateSnapshot
            {
                SignIns = signIns.ToList(),
                SignedInUsers = signedIn.OrderBy(n => n, StringComparer.Ordinal).ToList(),
                Uploads = uploads.ToList(),
                FormPosts = formPosts.ToList(),
                ChatMessages = chatMessages.ToList(),
                EchoTexts = echoTexts.ToList(),
                WebSocketMessages = webSocketMessages.ToList(),
                FastCount = fastCount,
                HeadersCount = headersCount,
            };
        }
    }
}
```

It is registered once in the backend's `Program.cs`, and the controllers and the hub take it by constructor injection:

```csharp
        // Everything the backend remembers, for the pages and for tests (one instance).
        builder.Services.AddSingleton<GalleryState>();
```

Because PlayTest hosts the backend inside the test process, `app.Services` is the backend's own service provider. The test fixture reads and clears the state directly through it, from [GalleryFixture.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/ControlGallery.PlayTests/GalleryFixture.cs):

```csharp
    /// <summary>Clears what the backend remembers, directly through its state service.</summary>
    /// <returns>The reset.</returns>
    public Task ResetAsync()
    {
        Application.Services.GetRequiredService<GalleryState>().Reset();
        return Task.CompletedTask;
    }

    /// <summary>What the backend remembers, read directly from its state service, as JSON (camel-case names).</summary>
    /// <returns>The state.</returns>
    public Task<JsonElement> BackendStateAsync()
    {
        var snapshot = Application.Services.GetRequiredService<GalleryState>().Snapshot();
        return Task.FromResult(JsonSerializer.SerializeToElement(snapshot, JsonSerializerOptions.Web));
    }
```

The test base class calls `ResetAsync()` before every test - [Getting started](getting-started.md) shows it - so a test asserts the page and the backend together:

```csharp
    public async Task Submitting_without_a_name_shows_the_required_field_message()
    {
        await Page.GotoAsync("/forms");
        var fullName = Page.GetByLabel("Full name");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Submit" }).ClickAsync();

        await Expect(Page.GetByRole(AriaRole.Alert)).ToHaveTextAsync("Enter your full name.");
        await Expect(fullName).ToHaveAttributeAsync("aria-invalid", "true");
        await Expect(fullName).ToHaveAccessibleErrorMessageAsync("Enter your full name.");
        await Expect(fullName).ToHaveAccessibleDescriptionAsync("Enter your full name.");
        await Expect(Id("form-result")).ToBeEmptyAsync();
        (await BackendStateAsync()).GetProperty("formPosts").GetArrayLength().Should().Be(0);
    }
```

Every getter returns a copy taken under the lock, so a test that reads while a request is still being handled never sees a list change under it. Nothing survives a restart, and `Reset` does not invalidate a browser's session cookie: the cookie carries the session, so a user cleared from `SignedInUsers` is still signed in for that browser.

### Wait for state a request is still writing

When the page's request may still be on its way, read the backend with the application's `WaitForAsync` rather than once. It polls a probe until a predicate holds (10 seconds by default) and fails with "Timed out after N ms waiting for &lt;description&gt;. Last observed value: &lt;value&gt;". From the package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt):

```csharp
        var saved = await app.WaitForAsync(
            () => app.Services.GetRequiredService<OrderStore>().Count,
            count => count == 1, description: "the order to be stored");
```

### Replace a service for the whole run

A backend service that makes tests unpredictable - a clock, an outside call - can be replaced for the whole run. `PlayTestOptions.ConfigureServices` runs after the application's own registrations, from the same AGENT-README.txt:

```csharp
        new PlayTestOptions
        {
            ConfigureServices = services =>                // RemoveAll: using
            {                                              // Microsoft.Extensions.DependencyInjection.Extensions
                services.RemoveAll<IClock>();
                services.AddSingleton<IClock>(new FixedClock());
            },
        }
```

The in-process backend runs in the Production environment by default, so the test sees the strict Content-Security-Policy, headers and error bodies users get; `PlayTestOptions.EnvironmentName = "Development"` changes that.

### State and reset endpoints for a backend in another process

A test may run against a backend it does not host: one started as a program of its own with `PlayTestApplication.LaunchProcessAsync`, or a running site reached with `PlayTestApplication.AttachAsync(url)`. There `app.Services` is not available, so two small HTTP hooks let the test clear and read the same state. The gallery's `TestHooksController` serves `GET /api/test/state` (the snapshot, never cached) and `POST /api/test/reset` (204), from [TestHooksController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/backend/ControlGallery.Api/Controllers/TestHooksController.cs):

```csharp
/// <summary>
/// The test hooks for a test that does not run the backend in its own process: read the backend's state, and clear
/// it between tests. Not part of the generated frontend code ([WireIgnore]): the pages never call it. The POST needs
/// the request marker like every state-changing request: <c>X-Requested-With: ControlGallery</c>.
/// </summary>
/// <remarks>
/// These hooks are open to anyone in every environment ([AllowAnonymous], no environment check) because this sample
/// is a test target and its state is test data only. A real application must gate such endpoints: map them only in
/// a test environment, or put them behind authorization, so that nobody can read or clear its real data.
/// </remarks>
[ApiController]
[AllowAnonymous]
[WireIgnore]
[Route("api/test")]
public sealed class TestHooksController : ControllerBase
{
    private readonly GalleryState state;

    /// <summary>Creates the controller.</summary>
    /// <param name="state">The backend's state.</param>
    public TestHooksController(GalleryState state)
    {
        this.state = state;
    }

    /// <summary>Everything the backend remembers.</summary>
    /// <returns>200 with a copy of <see cref="GalleryState"/>.</returns>
    [HttpGet("state")]
    [ProducesResponseType(typeof(GalleryStateSnapshot), StatusCodes.Status200OK)]
    public IActionResult GetState()
    {
        Response.Headers.CacheControl = "no-store";
        return Ok(state.Snapshot());
    }

    /// <summary>Forgets everything the backend remembers (<see cref="GalleryState.Reset"/>).</summary>
    /// <returns>204.</returns>
    [HttpPost("reset")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    public IActionResult Reset()
    {
        state.Reset();
        return NoContent();
    }
}
```

A fixture for such a backend calls the hooks with a plain `HttpClient`: a POST to `api/test/reset` carrying the `X-Requested-With: ControlGallery` header, and a GET of `api/test/state` parsed as JSON. PlayTest itself has no HTTP-only API client; `HttpClient` serves for calling a backend directly.

> [!WARNING]
> The sample serves these hooks to anyone, in every environment, because its state is test data. In an application with real data, keep such hooks out of production: register them only in a test environment, or require authorization. [11 - Security and sign-in](../11-security-and-sign-in.md) covers authorization on actions.

`[WireIgnore]` keeps the controller out of the generated frontend code, so the pages never call it. The POST still needs the request marker header - the value of the backend's `[assembly: WireRequestMarker]` - like every state-changing request, or it is refused before it reaches the controller.

### Fixed demonstration users

Tests sign in as named users, and two users are needed to test what one sees of the other, such as a live chat. Fixed users with documented passwords make every test reproducible with no set-up call. The gallery's `GalleryUsers` class holds the names, passwords and display names, with `Check` for the sign-in action and `Find` for the session answers, from [GalleryUsers.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/backend/ControlGallery.Api/State/GalleryUsers.cs):

```csharp
/// <summary>
/// The fixed test users of the site. They are not secrets: the passwords are documented in MAINTAINER-README.txt
/// so that tests can sign in.
/// </summary>
public static class GalleryUsers
{
    /// <summary>The first test user's name.</summary>
    public const string Alice = "alice";

    /// <summary>The first test user's password.</summary>
    public const string AlicePassword = "alice-password";

    /// <summary>The second test user's name.</summary>
    public const string Bob = "bob";

    /// <summary>The second test user's password.</summary>
    public const string BobPassword = "bob-password";

    private static readonly Dictionary<string, (string Password, string DisplayName)> Users =
        new Dictionary<string, (string Password, string DisplayName)>(StringComparer.Ordinal)
        {
            [Alice] = (AlicePassword, "Alice Example"),
            [Bob] = (BobPassword, "Bob Example"),
        };

    /// <summary>Checks a user name and password (both exact, case-sensitive).</summary>
    /// <param name="userName">The user name.</param>
    /// <param name="password">The password.</param>
    /// <returns>The user when both match; otherwise null.</returns>
    public static SignedInUser Check(string userName, string password)
    {
        if (userName == null || password == null || !Users.TryGetValue(userName, out var user) || user.Password != password)
        {
            return null;
        }

        return new SignedInUser { UserName = userName, DisplayName = user.DisplayName };
    }

    /// <summary>The user of a known name.</summary>
    /// <param name="userName">The user name.</param>
    /// <returns>The user, or null when there is no such test user.</returns>
    public static SignedInUser Find(string userName)
    {
        if (userName == null || !Users.TryGetValue(userName, out var user))
        {
            return null;
        }

        return new SignedInUser { UserName = userName, DisplayName = user.DisplayName };
    }
```

Use such a class only for a sample or test backend; a real application checks credentials against its own store. For a real backend under test, replace the user store at the service boundary with `ConfigureServices`, as above.

## Checklist

- [ ] Every control is a native element or carries an ARIA role, has an accessible name, and has a `data-testid`
- [ ] Controls a test must tell apart have names that differ by more than case
- [ ] Shadow roots that tests reach into are open
- [ ] Every page sets its browser title through `set_title`, shows exactly one `h1`, and has a description
- [ ] The navigation, its test ids and the home page come from one table, inside a named `nav`
- [ ] Every page with actions writes one fixed sentence per event into a status line and an event log of fixed height
- [ ] Continuous events are counted in a read-out, not logged one by one
- [ ] Who is signed in is shown on every page
- [ ] A slow page shows each part's state as text and a "done" element when everything is in, and a failed resource ends in a readable state
- [ ] A canvas publishes `role="img"`, `data-state="ready"` and its other facts as attributes, and a fallback has its own test id and `data-state`
- [ ] Audio state is shown as text
- [ ] The backend keeps what it remembers in one singleton with `Reset()` and `Snapshot()`, and echoes what it received in a fixed order
- [ ] Test hooks for an out-of-process backend are kept out of production

---

**Where to go next**

- [Locators, actions and assertions](locators-actions-and-assertions.md) - the test side of every name, role and test id on this page
- [Network, state and environment](network-state-and-environment.md) - the tests that call the endpoints and read the backend state shown here
- [BLUEPRINTS-PlayTest-MakingPagesTestable.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-MakingPagesTestable.md) - every recipe of this page, with the files they came from
- [12 - Testing your web application](../12-testing-your-web-application.md) - backend, build-program and in-page tests beside the browser tests
