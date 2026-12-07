<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Components, forms and styling</sub>

# Components, forms and styling

**By the end of this chapter you will be able to build the screens of a CodeBrix.WebPlatform frontend in Rust: reusable components with props and slots, responsive page frames with a skip link, loading, empty and error states, notices and dialogs, forms whose fields are tied to their labels and errors, lists with filters, a pager and per-row actions, and the styling of all of it with the packaged Tailwind - your own typeface and theme included.** Every recipe is taken from a working sample application, with the file it came from linked so you can read the rest of it.

The platform deliberately supplies no interface components: forms, dialogs, toasts and icons are the application's own. That is less work than it sounds, because a component in Dioxus is a small Rust function, and the samples' components are short enough to copy and adapt. Everything is styled with Tailwind utility classes written in the Rust source, by a Tailwind program that arrives in a NuGet package - nothing is installed on the build machine, and no Node.js is involved, ever. JavaScript stays out of the frontend: the components, the dialogs and the charts below are Rust and markup, with no script of their own.

This chapter builds on [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md), which introduces components, props, signals and resources. Read that first if `use_signal` and `rsx!` are new to you.

## Components and props

A component is a Rust function marked `#[component]` that returns an `Element`. Its parameters are its **props**: what the parent passes in, written as `Name { prop: value, ... }` in the parent's `rsx!`. The props a sample component takes fall into a few kinds, and knowing them is most of knowing how to write a component.

| Prop | Written as | What the caller passes |
| --- | --- | --- |
| A required value | `title: String` | `title: "Clients"` |
| An optional value | `description: Option<String>` | The value, or nothing at all |
| A value with a default | `#[props(default)] class: String` or `#[props(default = "size-5".to_string())] class: String` | The value, or nothing for the default |
| The markup inside the component | `children: Element` | Elements written between the braces, rendered with `{children}` |
| A second block of markup | `actions: Option<Element>` or `footer: Element` | `actions: rsx! { ... }` |
| Something to call back | `onretry: EventHandler<()>` or `onclick: EventHandler<MouseEvent>` | A closure: `onretry: move \|_\| clients.restart()` |
| A value the component writes | `value: Signal<String>` | The parent's own signal, which the component writes directly |

Dioxus compares props to decide whether to draw a component again, so every prop type implements `PartialEq`. An `EventHandler` is a `Copy` handle, so it passes straight through a list component to its rows.

### Keep the page pieces and class lists in one ui module

Every page repeats a heading, titled panels, rows of controls and the same button styles. The samples put the small components and the class lists in one module. This is [SoundAndPicture's `ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/ui.rs):

```rust
/// A page's title and what it shows.
#[component]
pub fn PageHead(title: String, children: Element) -> Element {
    rsx! {
        h1 { class: "text-2xl font-semibold text-white", "{title}" }
        div { class: "mt-2 max-w-3xl space-y-2 text-sm text-slate-300", {children} }
    }
}

/// A titled group of controls and read-outs.
#[component]
pub fn Panel(title: String, children: Element) -> Element {
    rsx! {
        section { class: "mt-4 rounded-lg bg-slate-900 p-4 ring-1 ring-white/10",
            h2 { class: "text-base font-semibold text-white", "{title}" }
            div { class: "mt-2 space-y-1", {children} }
        }
    }
}
```

```rust
/// The class of a button.
pub const BUTTON: &str = "rounded-md bg-sky-700 px-3 py-1 text-sm text-white hover:bg-sky-600 disabled:bg-slate-600";

/// The class of a quieter button.
pub const BUTTON_QUIET: &str = "rounded-md bg-slate-800 px-3 py-1 text-sm text-slate-100 ring-1 ring-white/10 hover:bg-slate-700";

/// The class of a line of numbers.
pub const READOUT: &str = "font-mono text-xs text-slate-300";

/// The class of a canvas: a size from the page's CSS (the surface follows the displayed size).
pub const CANVAS: &str = "aspect-video w-full touch-none select-none rounded-lg ring-1 ring-white/10 focus-visible:outline-2 focus-visible:outline-sky-400";

/// A row of controls.
#[component]
pub fn Row(children: Element) -> Element {
    rsx! { div { class: "flex flex-wrap items-center gap-2", {children} } }
}
```

Notice that the class lists are `pub const` strings written out in full. That is not only tidiness: it is what lets Tailwind find every class name when it scans the source, as [Class names the scanner can see](#class-names-the-scanner-can-see) explains. A page then writes `Panel { title: "Transport", Row { button { class: BUTTON, ... } } }`.

### A card with an optional heading and an actions slot

Most blocks of a page are cards with a title, a line of description and controls at the right of the heading; some have none of these. The sales application's `Card` takes optional props and an optional block of markup. From [its `components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/ui.rs):

```rust
/// A white card with an optional heading row.
#[component]
pub fn Card(
    title: Option<String>,
    description: Option<String>,
    #[props(default)] class: String,
    /// Controls shown at the right of the heading row.
    actions: Option<Element>,
    children: Element,
) -> Element {
    rsx! {
        section { class: "{CARD} {class}",
            if title.is_some() || actions.is_some() {
                div { class: "flex flex-wrap items-start justify-between gap-3 border-b border-gray-100 px-4 py-4 sm:px-6",
                    div { class: "min-w-0",
                        if let Some(title) = title {
                            h2 { class: "text-base font-semibold text-gray-900", "{title}" }
                        }
                        if let Some(description) = description {
                            p { class: "mt-0.5 text-sm text-gray-600", "{description}" }
                        }
                    }
                    if let Some(actions) = actions {
                        div { class: "flex flex-wrap items-center gap-2", {actions} }
                    }
                }
            }
            {children}
        }
    }
}
```

A caller fills the slot with `rsx!`, as [the sales `pages/overview.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/overview.rs) does: `Card { title: "Latest orders", description: "...", actions: rsx! { Link { ... "View all orders" } }, ... }`.

Notice `if let Some(title) = title` inside `rsx!`: it renders the heading only when the caller gave one, and names the value inside. The heading row itself is drawn only when there is a title or actions, so a bare card has no empty strip. And `class: "{CARD} {class}"` adds the caller's classes to the card's own constant.

### A page header, an error alert and badges

Signed-in pages share a title row with actions on the right, forms share an error box, and lists show small labels. WorkSite keeps them in [its `components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/ui.rs):

```rust
/// An error message above a form.
#[component]
pub fn FormAlert(message: String) -> Element {
    rsx! {
        div {
            class: "flex gap-3 rounded-lg bg-red-50 px-4 py-3 text-sm text-red-800 ring-1 ring-red-200 ring-inset",
            role: "alert",
            Icon { name: IconName::Alert, class: "mt-0.5 size-5 text-red-500" }
            p { "{message}" }
        }
    }
}

/// The title row of an app page, with optional actions on the right.
#[component]
pub fn PageHeader(title: String, description: Option<String>, children: Element) -> Element {
    rsx! {
        div { class: "flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between",
            div { class: "min-w-0",
                h1 { class: "text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl", "{title}" }
                if let Some(description) = description {
                    p { class: "mt-1 text-sm text-slate-500", "{description}" }
                }
            }
            div { class: "flex shrink-0 flex-wrap items-center gap-2", {children} }
        }
    }
}

/// A client's name in a badge of the client's colour.
#[component]
pub fn ClientBadge(name: String, color: String) -> Element {
    rsx! {
        span {
            class: "{colors::badge_classes(&color)} inline-flex max-w-full items-center gap-1.5 truncate rounded-md px-2 py-0.5 text-xs font-medium ring-1 ring-inset",
            ColorDot { color: color.clone() }
            span { class: "truncate", "{name}" }
        }
    }
}
```

Notice `role: "alert"` on the form's error box: a screen reader announces it as soon as it appears. And notice where the badge's colors come from - `colors::badge_classes(&color)`, a function that returns complete class lists, never a class name built from the color's name. [Map data values to whole class names](#map-data-values-to-whole-class-names) shows it.

A status that comes from the backend as a generated enum maps to a badge the same way, its colors chosen in one `match`. From the sales `components/ui.rs`:

```rust
/// An order's status as a coloured badge.
#[component]
pub fn StatusBadge(status: OrderStatus) -> Element {
    let class = match status {
        OrderStatus::Pending => "bg-amber-50 text-amber-800 ring-amber-600/30",
        OrderStatus::Paid => "bg-sky-50 text-sky-800 ring-sky-600/30",
        OrderStatus::Shipped => "bg-emerald-50 text-emerald-800 ring-emerald-600/30",
        OrderStatus::Cancelled => "bg-gray-100 text-gray-700 ring-gray-500/30",
    };
    rsx! {
        span { class: "inline-flex items-center gap-1.5 rounded-full px-2.5 py-0.5 text-xs font-medium ring-1 ring-inset {class}",
            span { class: "size-1.5 rounded-full bg-current", "aria-hidden": "true" }
            "{status}"
        }
    }
}
```

Notice that the badge shows the enum's text as well as its color, so meaning never rests on color alone, and that Rust's `match` must cover every variant: a status added on the backend is a compile error here until it has its colors.

### Markup passed as a prop

A repeated layout whose one varying part is arbitrary markup declares a prop of type `Element` besides `children`. WorkSite's tour page, from [its `pages/public/tour.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/tour.rs):

```rust
#[component]
fn TourStop(number: u32, title: String, text: String, figure: Element, caption: String) -> Element {
    rsx! {
        section { class: "grid items-center gap-8 lg:grid-cols-[1fr_1.8fr] lg:gap-12",
            div {
                span { class: "flex size-9 items-center justify-center rounded-full bg-indigo-600 text-sm font-bold text-white", "{number}" }
                h2 { class: "mt-4 text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl", "{title}" }
                p { class: "mt-4 text-base leading-7 text-slate-600", "{text}" }
            }
            figure {
                {figure}
                figcaption { class: "mt-4 text-center text-sm text-slate-500", "{caption}" }
            }
        }
    }
}
```

The caller fills `figure` with `rsx! { PhoneShot { ... } }`, exactly as it would fill `actions` on the card above.

### Icons and the logo as inline SVG

The samples need a few dozen line icons, sized and colored by the surrounding text, with no icon font, no image files and no extra requests. One `Icon` component draws the 24 x 24 SVG frame and asks a private function for the paths. From [WorkSite's `components/icons.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/icons.rs):

```rust
/// Renders an icon. `class` sets its size and colour, for example `"size-5 text-slate-400"`.
#[component]
pub fn Icon(name: IconName, #[props(default = "size-5".to_string())] class: String) -> Element {
    rsx! {
        svg {
            class: "{class} shrink-0",
            view_box: "0 0 24 24",
            fill: "none",
            stroke: "currentColor",
            "stroke-width": "1.75",
            "stroke-linecap": "round",
            "stroke-linejoin": "round",
            "aria-hidden": "true",
            "focusable": "false",
            {icon_body(name)}
        }
    }
}

fn icon_body(name: IconName) -> Element {
    match name {
        IconName::Dashboard => rsx! {
            rect { x: "3", y: "3", width: "7", height: "9", rx: "1.5" }
            rect { x: "14", y: "3", width: "7", height: "5", rx: "1.5" }
            rect { x: "14", y: "12", width: "7", height: "9", rx: "1.5" }
            rect { x: "3", y: "16", width: "7", height: "5", rx: "1.5" }
        },
        IconName::Clock => rsx! {
            circle { cx: "12", cy: "12", r: "9" }
            path { d: "M12 7v5l3.5 2" }
        },
```

Notice `stroke: "currentColor"`: the icon takes the text color, so `class: "size-5 text-slate-400"` sizes and colors it. SVG elements are written in `rsx!` exactly like HTML ones. Icons are decorative (`aria-hidden`, `focusable="false"`): the button or link around an icon carries the accessible name, as in `"aria-label": "Sign out"`. When every icon is one path, ApplicationSplitter's [home `components/icons.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/home/src/components/icons.rs) looks up a path string by name instead, with one `path { d: path_of(name) }` inside the same frame.

The logo is the same idea with Tailwind's `fill-*` and `stroke-*` classes on its shapes instead of color attributes, so it follows the theme, scales with a size class and costs no request: [WorkSite's `components/logo.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/logo.rs) draws its mark as an `svg` with `rect { ..., class: "fill-indigo-600" }` and pairs it with the word mark in a second component.

## Page frames and accessibility

A page frame is a layout component: the route enum wraps pages in it, and it renders `Outlet::<Route> {}` where the page goes ([08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md#pages-and-the-router) covers the routes).

### The signed-in frame: sidebar, top bar and tab bar

The signed-in part of WorkSite works on phones and large screens: a fixed sidebar from the `lg` width up, and a bottom tab bar below it. One list of navigation items drives both. From [WorkSite's `layouts/app_shell.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/layouts/app_shell.rs):

```rust
struct NavItem {
    route: Route,
    label: &'static str,
    short: &'static str,
    icon: IconName,
}

fn nav_items() -> [NavItem; 6] {
    [
        NavItem { route: Route::Dashboard {}, label: "Dashboard", short: "Home", icon: IconName::Dashboard },
        NavItem { route: Route::TimeLog {}, label: "Time", short: "Time", icon: IconName::Clock },
        NavItem { route: Route::Clients {}, label: "Clients", short: "Clients", icon: IconName::Building },
        NavItem { route: Route::Projects {}, label: "Projects", short: "Projects", icon: IconName::Folder },
        NavItem { route: Route::Reports {}, label: "Reports", short: "Reports", icon: IconName::Chart },
        NavItem { route: Route::Account {}, label: "Account", short: "Account", icon: IconName::User },
    ]
}

const SIDE_LINK: &str = "group flex min-h-10 items-center gap-3 rounded-lg px-3 py-2 text-sm font-medium text-slate-600 transition-colors hover:bg-slate-100 hover:text-slate-900 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600";
const SIDE_LINK_ACTIVE: &str = "group flex min-h-10 items-center gap-3 rounded-lg bg-indigo-50 px-3 py-2 text-sm font-semibold text-indigo-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600";
const TAB_LINK: &str = "flex min-h-14 flex-col items-center justify-center gap-1 text-[11px] font-medium text-slate-500 hover:text-slate-800 focus-visible:outline-2 focus-visible:outline-offset-[-4px] focus-visible:outline-indigo-600";
const TAB_LINK_ACTIVE: &str = "flex min-h-14 flex-col items-center justify-center gap-1 text-[11px] font-semibold text-indigo-700 focus-visible:outline-2 focus-visible:outline-offset-[-4px] focus-visible:outline-indigo-600";
```

The frame, `SignedInShell`, is mounted only while someone is signed in, so the hubs it holds connect only then. It opens with a skip link, then an `aside` sidebar (`hidden ... lg:fixed lg:flex lg:w-64`) that loops over `nav_items()` with `SIDE_LINK` or `SIDE_LINK_ACTIVE`, then the page and the tab bar:

```rust
            main { id: "app-content", class: "lg:pl-64", tabindex: "-1",
                div { class: "mx-auto max-w-6xl px-4 pt-6 pb-28 sm:px-6 lg:px-8 lg:pt-10 lg:pb-12",
                    Outlet::<Route> {}
                }
            }
            // Bottom tab bar (phones and tablets). Account is reached from the top bar.
            nav {
                class: "fixed inset-x-0 bottom-0 z-30 border-t border-slate-200 bg-white/95 pb-[env(safe-area-inset-bottom)] backdrop-blur lg:hidden",
                "aria-label": "App",
                div { class: "mx-auto grid max-w-lg grid-cols-5",
                    for item in nav_items().into_iter().take(5) {
                        Link {
                            key: "{item.label}",
                            class: if route == item.route { TAB_LINK_ACTIVE } else { TAB_LINK },
                            to: item.route.clone(),
                            Icon {
                                name: item.icon,
                                class: if route == item.route { "size-6 text-indigo-600" } else { "size-6 text-slate-400" },
                            }
                            "{item.short}"
                        }
                    }
                }
            }
```

Notice that the responsive behavior is all classes: `hidden ... lg:flex` shows the sidebar only on large screens, `lg:hidden` hides the tab bar there. The tab bar adds `pb-[env(safe-area-inset-bottom)]` for phones with a home indicator, and the content gets bottom padding (`pb-28`) so the bar never covers it. `min-h-10` and `min-h-14` give every link a comfortable touch target. ApplicationSplitter's admin console does the same with a sidebar on large screens and a scrolling row of tabs on small ones, from one `nav_items()` list, in [its `layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/layout.rs).

### The public frame with a phone menu

The marketing side of WorkSite has a top navigation with sign-in on the right, a menu button on phones, and a footer. The menu is one signal. From [WorkSite's `layouts/public.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/layouts/public.rs), trimmed to the menu:

```rust
#[component]
pub fn PublicLayout() -> Element {
    let route = use_route::<Route>();
    let mut menu_open = use_signal(|| false);
    let signed_in = matches!(*SESSION.read(), Session::SignedIn(_));
    // ...
                        button {
                            r#type: "button",
                            class: "{BTN_ICON} md:hidden",
                            "aria-expanded": if menu_open() { "true" } else { "false" },
                            "aria-controls": "mobile-menu",
                            "aria-label": if menu_open() { "Close menu" } else { "Open menu" },
                            onclick: move |_| menu_open.toggle(),
                            Icon { name: if menu_open() { IconName::Close } else { IconName::Menu }, class: "size-6" }
                        }
                    }
                }
                if menu_open() {
                    div { id: "mobile-menu", class: "border-t border-slate-200 bg-white px-4 pt-2 pb-4 shadow-lg md:hidden",
```

Notice the accessibility attributes: the toggle carries `aria-expanded`, `aria-controls` naming the menu's id, and a label that says what pressing it will do. Each phone menu link closes the menu in its `onclick`. The footer of the same layout links the site's third-party notices file with a plain anchor, `a { href: "/THIRD-PARTY-NOTICES.txt" }`, because the file is served by the site, not a route of the frontend.

### A skip link and a focusable main region

Keyboard and screen-reader users should be able to jump past the header and navigation straight to the page content. The first element of every layout is an anchor to the content, visually hidden until focused; the page area is a `main` that can take the focus. From [ApplicationSplitter's admin `layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/layout.rs):

```rust
            a {
                href: "#content",
                class: "sr-only focus:not-sr-only focus:fixed focus:top-3 focus:left-3 focus:z-50 focus:rounded-md focus:bg-cyan-400 focus:px-4 focus:py-2 focus:text-sm focus:font-semibold focus:text-zinc-950",
                "Skip to content"
            }
```

```rust
                main { id: "content", tabindex: "-1", class: "focus:outline-none",
                    div { class: "mx-auto max-w-6xl px-4 py-8 sm:px-6 lg:px-8", Outlet::<Route> {} }
                }
```

Notice `tabindex: "-1"`: it lets `main` take the focus when the link is followed, without adding it to the tab order. A plain `href: "#content"` anchor stays on the page; it is not a route. WorkSite does the same in both of its frames, with an id per frame (`#app-content`, `#main-content`).

## Loading, empty and error states

Every section that loads data has the same four states: waiting, nothing there, failed, and the data. [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md#loading-data-from-the-backend) shows the `match` that chooses between them; these are the components each arm renders, from [WorkSite's `components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/ui.rs):

```rust
/// A centred spinner with a caption, for a section that is waiting for data.
#[component]
pub fn LoadingState(#[props(default = "Loading\u{2026}".to_string())] label: String) -> Element {
    rsx! {
        div {
            class: "flex flex-col items-center justify-center gap-3 px-6 py-14 text-sm text-slate-500",
            role: "status",
            "aria-live": "polite",
            Spinner { class: "size-6 text-indigo-600" }
            span { "{label}" }
        }
    }
}

/// Grey placeholder blocks shaped like a list, shown while a list loads.
#[component]
pub fn SkeletonRows(#[props(default = 4)] rows: usize) -> Element {
    rsx! {
        div { class: "divide-y divide-slate-100", role: "status", "aria-label": "Loading",
            for i in 0..rows {
                div { key: "{i}", class: "flex items-center gap-4 px-4 py-4 sm:px-6",
                    div { class: "size-9 shrink-0 animate-pulse rounded-full bg-slate-100" }
                    div { class: "flex-1 space-y-2",
                        div { class: "h-3 w-2/5 animate-pulse rounded bg-slate-100" }
                        div { class: "h-3 w-1/4 animate-pulse rounded bg-slate-100" }
                    }
                    div { class: "h-3 w-12 animate-pulse rounded bg-slate-100" }
                }
            }
        }
    }
}

/// Shown when a list has nothing in it. `children` is an optional call to action.
#[component]
pub fn EmptyState(icon: IconName, title: String, message: String, children: Element) -> Element {
    rsx! {
        div { class: "flex flex-col items-center px-6 py-14 text-center",
            div { class: "flex size-12 items-center justify-center rounded-full bg-indigo-50 text-indigo-600",
                Icon { name: icon, class: "size-6" }
            }
            h3 { class: "mt-4 text-base font-semibold text-slate-900", "{title}" }
            p { class: "mt-1 max-w-sm text-sm text-slate-500", "{message}" }
            div { class: "mt-6 flex flex-wrap justify-center gap-3", {children} }
        }
    }
}

/// Shown when loading failed, with a retry button.
#[component]
pub fn ErrorState(message: String, onretry: EventHandler<()>) -> Element {
    rsx! {
        div { class: "flex flex-col items-center px-6 py-14 text-center", role: "alert",
            div { class: "flex size-12 items-center justify-center rounded-full bg-red-50 text-red-600",
                Icon { name: IconName::Alert, class: "size-6" }
            }
            h3 { class: "mt-4 text-base font-semibold text-slate-900", "Could not load this" }
            p { class: "mt-1 max-w-sm text-sm text-slate-500", "{message}" }
            button {
                r#type: "button",
                class: "{BTN_SECONDARY} mt-6",
                onclick: move |_| onretry.call(()),
                "Try again"
            }
        }
    }
}
```

Notice the live roles. The loading state is a polite `status` region, so a screen reader mentions it without interrupting; the error is an `alert`. `ErrorState` takes an `EventHandler<()>` and calls it with `onretry.call(())` - the page passes `move |_| clients.restart()`, so "Try again" runs the resource again. The message is the `ApiError`'s `message()`, a sentence fit to show whatever failed. The spinner beside them is an SVG with Tailwind's `animate-spin` class.

### Notices in a live region

Short notices - "Saved", "Could not save" - live in a global list any code can push to ([08](08-the-frontend-structure-routing-and-state.md#state-that-belongs-to-the-whole-application) shows the list). The root component renders `Toaster {}` once, outside the router, so a notice survives a page change. From [WorkSite's `components/toaster.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/toaster.rs):

```rust
//! Renders the toast notices from `state::toast` in a polite live region.

use codebrix_webplatform::browser;
use dioxus::prelude::*;

use crate::components::icons::{Icon, IconName};
use crate::state::toast::{self, Toast, ToastKind, TOASTS};

/// How long a notice stays before it goes by itself.
const TOAST_MS: i32 = 5000;

#[component]
pub fn Toaster() -> Element {
    let toasts = TOASTS.read().clone();
    rsx! {
        div {
            class: "pointer-events-none fixed inset-x-0 top-0 z-[60] flex flex-col items-center gap-2 px-4 pt-4 sm:items-end sm:px-6 sm:pt-6",
            "aria-live": "polite",
            "aria-atomic": "false",
            for item in toasts {
                ToastItem { key: "{item.id}", toast: item.clone() }
            }
        }
    }
}

#[component]
fn ToastItem(toast: Toast) -> Element {
    let id = toast.id;
    use_hook(move || {
        spawn(async move {
            browser::sleep_ms(TOAST_MS).await;
            toast::dismiss(id);
        })
    });
    let (icon, icon_class, role) = match toast.kind {
        ToastKind::Success => (IconName::Check, "size-5 text-emerald-600", "status"),
        ToastKind::Error => (IconName::Alert, "size-5 text-red-600", "alert"),
        ToastKind::Info => (IconName::Info, "size-5 text-indigo-600", "status"),
        ToastKind::Warning => (IconName::Alert, "size-5 text-amber-600", "status"),
    };
```

Notice three things. The region is `pointer-events-none`, so it never blocks a click on the page beneath, and each toast turns pointer events back on for itself. Each toast spawns, in `use_hook`, a task that sleeps with the shared crate's `browser::sleep_ms` and then dismisses it - the task belongs to the toast, so it ends if the toast is dismissed first. And an error toast takes `role="alert"`, the others `role="status"`.

A page that wants one line under its header instead - quiet for a confirmation, urgent for an error - uses one `Notice` component whose `error` flag switches its id, its classes, its icon and its `role` between `"status"` and `"alert"`; the page keeps the notice as `Option<(String, bool)>` in a signal. It is in [ApplicationSplitter's admin `components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/components/ui.rs).

## Dialogs

### A modal that closes on Escape, the backdrop and its close button

Forms for adding and editing, and confirmations, open in a modal: a bottom sheet on phones and a centered dialog on larger screens. From [WorkSite's `components/modal.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/modal.rs):

```rust
/// A modal dialog. Escape, the close button and a click on the backdrop all call `onclose`.
/// The page behind does not scroll while it is open. The content moves focus into the dialog
/// (form fields with `autofocus`, the confirmation dialog's Cancel button).
#[component]
pub fn Modal(
    title: String,
    description: Option<String>,
    onclose: EventHandler<()>,
    children: Element,
    #[props(default)] wide: bool,
) -> Element {
    use_hook(|| platform::set_scroll_lock(true));
    use_drop(|| platform::set_scroll_lock(false));
    rsx! {
        div {
            class: "fixed inset-0 z-50 flex items-end justify-center sm:items-center sm:p-6",
            onkeydown: move |e: KeyboardEvent| {
                if e.key() == Key::Escape {
                    e.stop_propagation();
                    onclose.call(());
                }
            },
            div {
                class: "absolute inset-0 bg-slate-900/50 backdrop-blur-[2px]",
                "aria-hidden": "true",
                onclick: move |_| onclose.call(()),
            }
            div {
                class: if wide { "relative flex max-h-[92dvh] w-full flex-col overflow-hidden rounded-t-2xl bg-white shadow-2xl ring-1 ring-slate-900/5 focus:outline-none sm:max-w-2xl sm:rounded-2xl" } else { "relative flex max-h-[92dvh] w-full flex-col overflow-hidden rounded-t-2xl bg-white shadow-2xl ring-1 ring-slate-900/5 focus:outline-none sm:max-w-lg sm:rounded-2xl" },
                role: "dialog",
                "aria-modal": "true",
                "aria-labelledby": "modal-title",
                tabindex: "-1",
                div { class: "flex items-start justify-between gap-4 border-b border-slate-100 px-5 py-4 sm:px-6",
                    div { class: "min-w-0",
                        h2 { id: "modal-title", class: "text-lg font-semibold text-slate-900", "{title}" }
                        if let Some(description) = description {
                            p { class: "mt-0.5 text-sm text-slate-500", "{description}" }
                        }
                    }
                    button {
                        r#type: "button",
                        class: "{BTN_ICON} -mt-1 -mr-2",
                        "aria-label": "Close",
                        onclick: move |_| onclose.call(()),
                        Icon { name: IconName::Close }
                    }
                }
                div { class: "overflow-y-auto px-5 py-5 pb-[max(1.25rem,env(safe-area-inset-bottom))] sm:px-6", {children} }
            }
        }
    }
}
```

Notice that the modal never closes itself: Escape, the backdrop and the close button all call the page's `onclose`, and the page decides (a confirmation refuses while it is busy). `use_hook` and `use_drop` lock the page's scrolling for exactly as long as the dialog is mounted, through the browser call shown in [08](08-the-frontend-structure-routing-and-state.md#the-scroll-lock-behind-a-dialog). The dialog is `role="dialog"` with `aria-modal` and `aria-labelledby` pointing at its title. Only one modal is open at a time in WorkSite, so the fixed id `modal-title` is enough; a focus trap inside a dialog is a topic no sample shows.

### Ask before deleting, and offer a softer action

A destructive action needs a confirmation, the server may refuse it with a reason worth showing (a 409 "Archive it instead."), and a softer action should then be one click away. `ConfirmDialog` wraps `Modal`, from the same `modal.rs`:

```rust
/// Asks before something is deleted. Shows the server's answer (for example the 409 "Archive it
/// instead.") when the action fails.
#[component]
pub fn ConfirmDialog(
    title: String,
    message: String,
    confirm_label: String,
    busy: bool,
    error: Option<String>,
    onconfirm: EventHandler<()>,
    oncancel: EventHandler<()>,
    /// An extra action offered when the action failed, such as "Archive instead".
    alternative_label: Option<String>,
    onalternative: Option<EventHandler<()>>,
) -> Element {
    rsx! {
        Modal { title: title.clone(), onclose: move |_| if !busy { oncancel.call(()) },
            div { class: "space-y-4",
                div { class: "flex gap-4",
                    div { class: "flex size-10 shrink-0 items-center justify-center rounded-full bg-red-50 text-red-600",
                        Icon { name: IconName::Trash, class: "size-5" }
                    }
                    p { class: "pt-2 text-sm text-slate-600", "{message}" }
                }
                if let Some(error) = error {
                    FormAlert { message: error }
                }
                div { class: "flex flex-col-reverse gap-2 pt-2 sm:flex-row sm:justify-end",
                    button {
                        r#type: "button",
                        class: BTN_SECONDARY,
                        disabled: busy,
                        onmounted: move |e: MountedEvent| async move {
                            let _ = e.set_focus(true).await;
                        },
                        onclick: move |_| oncancel.call(()),
                        "Cancel"
                    }
                    if let (Some(label), Some(handler)) = (alternative_label, onalternative) {
                        button {
                            r#type: "button",
                            class: BTN_SECONDARY,
                            disabled: busy,
                            onclick: move |_| handler.call(()),
                            Icon { name: IconName::Archive, class: "size-4" }
                            "{label}"
                        }
                    }
                    button {
                        r#type: "button",
                        class: BTN_DANGER,
                        disabled: busy,
                        "aria-busy": if busy { "true" } else { "false" },
                        onclick: move |_| onconfirm.call(()),
                        if busy {
                            Spinner {}
                        }
                        "{confirm_label}"
                    }
                }
            }
        }
    }
}
```

Notice `onmounted`: when the Cancel button is mounted, its handler moves the focus to it, so Enter never deletes by accident. `onmounted` needs the `mounted` feature of `dioxus` in the frontend's `Cargo.toml`. The extra button appears only when both `alternative_label` and `onalternative` are given, which is a single `if let` on a pair. [Lists, filters and dashboards](#lists-filters-and-dashboards) shows the page that fills them.

## Forms

A form in a CodeBrix.WebPlatform frontend is plain HTML elements in `rsx!`, one signal per field, a submit handler that checks the values and calls the generated client, and the backend's validation messages put back under the right fields. The samples tie every field to its label, hint and error so a screen reader announces them together.

### Fields tied to their label, hint and error

WorkSite's field components take an `id`, a `label` and a `Signal` of the value, plus an optional `error` and `hint`. A private helper picks the id of the describing element. From [WorkSite's `components/form.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/form.rs):

```rust
//! Labelled form fields. Each ties its label to its input, shows a hint or an error under it,
//! and marks itself `aria-invalid` with the message as its description when there is an error.

use dioxus::prelude::*;

use crate::components::icons::{Icon, IconName};
use crate::components::ui::{INPUT, INPUT_INVALID, LABEL};
use crate::util::colors;

/// The id of the element that describes field `id` (its error or its hint).
fn described_by(id: &str, error: &Option<String>, hint: &Option<String>) -> Option<String> {
    if error.is_some() {
        Some(format!("{id}-error"))
    } else if hint.is_some() {
        Some(format!("{id}-hint"))
    } else {
        None
    }
}

#[component]
fn FieldFooter(id: String, error: Option<String>, hint: Option<String>) -> Element {
    rsx! {
        if let Some(error) = error {
            p { id: "{id}-error", class: "mt-1.5 flex items-start gap-1.5 text-sm text-red-600",
                Icon { name: IconName::Alert, class: "mt-0.5 size-4" }
                span { "{error}" }
            }
        } else if let Some(hint) = hint {
            p { id: "{id}-hint", class: "mt-1.5 text-sm text-slate-500", "{hint}" }
        }
    }
}

/// A single-line text input.
#[component]
pub fn TextField(
    id: String,
    label: String,
    value: Signal<String>,
    #[props(default = "text".to_string())] input_type: String,
    error: Option<String>,
    hint: Option<String>,
    autocomplete: Option<String>,
    placeholder: Option<String>,
    inputmode: Option<String>,
    #[props(default)] required: bool,
    #[props(default)] disabled: bool,
    #[props(default)] autofocus: bool,
    /// Text after the label, such as "(optional)".
    label_note: Option<String>,
) -> Element {
    let mut value = value;
    let describedby = described_by(&id, &error, &hint);
    let invalid = error.is_some();
    let input_class = if invalid { INPUT_INVALID } else { INPUT };
    rsx! {
        div {
            label { r#for: "{id}", class: LABEL,
                "{label}"
                if let Some(note) = label_note {
                    span { class: "ml-1 font-normal text-slate-400", "{note}" }
                }
            }
            input {
                id: "{id}",
                name: "{id}",
                r#type: "{input_type}",
                class: input_class,
                value: "{value}",
                autocomplete,
                placeholder,
                inputmode,
                required,
                disabled,
                "aria-invalid": if invalid { "true" } else { "false" },
                "aria-describedby": describedby,
                onmounted: move |e: MountedEvent| async move {
                    if autofocus {
                        let _ = e.set_focus(true).await;
                    }
                },
                oninput: move |e: FormEvent| value.set(e.value()),
            }
            FieldFooter { id: id.clone(), error, hint }
        }
    }
}
```

Notice four things that make the form accessible with no extra work at each call site:

- `label { r#for: "{id}" }` ties the label to the input, so clicking the label focuses the field and a screen reader reads the label with it.
- `aria-describedby` points at the error when there is one and at the hint otherwise. An attribute given an `Option` is left out entirely when it is `None`.
- `aria-invalid` and the invalid class list switch together, from the one `error` prop.
- `autofocus` is done in `onmounted` with `set_focus(true)` rather than the HTML attribute, so the focus moves when a modal's content mounts.

The `value` prop is a `Signal<String>` owned by the page. The field only writes to it, on every `oninput`; the page reads all its signals when it submits. The same file holds `PasswordField`, `TextArea`, `SelectField` and `CheckboxField` in the same shape.

### Check a form on submit

A form should check what was typed when it is submitted, mark the fields that are wrong, and let a screen reader announce each message with its field. The sales application's quote form keeps the problems in one struct produced by a plain function. From [its `pages/new_quote.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/new_quote.rs):

```rust
/// What is wrong with the form, per field.
#[derive(Clone, Debug, Default, PartialEq)]
struct Problems {
    customer: Option<String>,
    email: Option<String>,
    lines: Option<String>,
}

impl Problems {
    fn any(&self) -> bool {
        self.customer.is_some() || self.email.is_some() || self.lines.is_some()
    }
}

fn check(customer: &str, email: &str, quantities: &[u32]) -> Problems {
    Problems {
        customer: customer.is_empty().then(|| "Choose the customer the quote is for.".to_string()),
        email: if email.trim().is_empty() {
            Some("Enter the address the quote is sent to.".to_string())
        } else if !email.contains('@') || email.trim().ends_with('@') {
            Some("Enter an e-mail address such as name@example.com.".to_string())
        } else {
            None
        },
        lines: quantities.iter().all(|q| *q == 0).then(|| "Give at least one product a quantity.".to_string()),
    }
}
```

```rust
    let submit = move |e: FormEvent| {
        e.prevent_default();
        let found = check(&customer(), &email(), &quantities.read());
        let failed = found.any();
        problems.set(found);
        if failed {
            saved.set(None);
        } else {
            saved.set(Some(format!("Q-{}-0142", browser::today().year)));
        }
    };
```

```rust
                            div {
                                label { r#for: "quote-email", class: LABEL, "Send to" }
                                input {
                                    id: "quote-email",
                                    r#type: "email",
                                    autocomplete: "email",
                                    class: if p.email.is_some() { INPUT_INVALID } else { INPUT },
                                    placeholder: "name@example.com",
                                    "aria-invalid": if p.email.is_some() { "true" } else { "false" },
                                    "aria-describedby": p.email.as_ref().map(|_| "quote-email-error"),
                                    value: "{email}",
                                    oninput: move |e| email.set(e.value()),
                                }
                                FieldError { id: "quote-email-error", message: p.email.clone() }
                            }
```

Notice that `check` is a pure function, so a native test covers it, and that the form element is `novalidate` - the page's own messages, not the browser's. `e.prevent_default()` stops the browser submitting the form itself. The sample's form sends nothing; a real one calls a generated POST where the sample sets `saved`, which the next recipe shows.

### Put the backend's messages under the right fields

The backend validates too, and its answer is the platform's standard problem body with a message per field. The generated client turns it into an `ApiError`, whose `field(name)` gives the first message for one field and whose `form_message(known_fields)` gives the title plus the messages for any field the form does not show. WorkSite's change-password form uses both. From [its `pages/app/account.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/account.rs):

```rust
const PASSWORD_FIELDS: [&str; 2] = ["currentPassword", "newPassword"];

#[component]
fn PasswordSection(username: String) -> Element {
    let mut current = use_signal(String::new);
    let mut new_password = use_signal(String::new);
    let mut confirm = use_signal(String::new);
    let mut busy = use_signal(|| false);
    let mut form_error = use_signal(|| None::<String>);
    let mut errors = use_signal(|| [None::<String>, None, None]);

    let submit = move |e: FormEvent| {
        e.prevent_default();
        if busy() {
            return;
        }
        let checks = [
            if current().is_empty() { Some("Enter your current password.".to_string()) } else { None },
            validate::password(&new_password()).err(),
            validate::password_confirmation(&new_password(), &confirm()).err(),
        ];
        let ok = checks.iter().all(Option::is_none);
        errors.set(checks);
        form_error.set(None);
        if !ok {
            return;
        }
        let body = ChangePasswordRequest { current_password: current(), new_password: new_password() };
        busy.set(true);
        spawn(async move {
            let result = api::auth::change_password(&body).await;
            busy.set(false);
            match result {
                Ok(()) => {
                    toast::success("Password changed. Your other sessions have been signed out.");
                    current.set(String::new());
                    new_password.set(String::new());
                    confirm.set(String::new());
                    errors.set([None, None, None]);
                }
                Err(err) => {
                    let mut next = [None, None, None];
                    for (slot, field) in next.iter_mut().zip(PASSWORD_FIELDS) {
                        *slot = err.field(field);
                    }
                    errors.set(next);
                    form_error.set(Some(err.form_message(&PASSWORD_FIELDS)));
                }
            }
        });
    };

    let err = errors();
    rsx! {
        Section { title: "Password", description: "Changing your password signs you out everywhere else.",
            form { class: "space-y-5", novalidate: true, onsubmit: submit,
                // Tells password managers which account the new password belongs to.
                input {
                    r#type: "text",
                    name: "username",
                    class: "hidden",
                    autocomplete: "username",
                    value: "{username}",
                    readonly: true,
                    tabindex: "-1",
                    "aria-hidden": "true",
                }
                if let Some(message) = form_error() {
                    FormAlert { message }
                }
                PasswordField { id: "current-password", label: "Current password", value: current, error: err[0].clone() }
                div { class: "grid gap-5 sm:grid-cols-2",
                    PasswordField { id: "new-password", label: "New password", value: new_password, autocomplete: "new-password", error: err[1].clone(), hint: "At least 6 characters." }
                    PasswordField { id: "confirm-new-password", label: "Confirm new password", value: confirm, autocomplete: "new-password", error: err[2].clone() }
                }
```

This is the shape of every form that talks to the backend:

1. A busy flag stops a second submit while the first is in flight.
2. The local checks run first, and all their messages are shown at once.
3. The request body is the generated request type, built only from checked values.
4. `spawn` sends the generated call from the handler. A task spawned in an event handler belongs to the component.
5. On success, a toast and a cleared form; on failure, `err.field(...)` for each field the form shows, and `err.form_message(...)` for the alert above the form.

Notice the field names in `PASSWORD_FIELDS`: they are the camelCase names on the wire, the names the backend's problem body uses. Notice too the hidden, read-only `username` input with `autocomplete="username"`, taken out of the tab order and hidden from assistive technology: it tells a password manager which account the new password belongs to, while the new-password fields say `autocomplete: "new-password"`.

The `PasswordField` the form uses, in the same `form.rs` as `TextField`, switches its input's `r#type` between `"password"` and `"text"` with a local `visible` signal. Its show-and-hide button sits inside the field, carries `aria-pressed` and a label that says what pressing it will do ("Show password" or "Hide password"), and swaps its icon. Its `autocomplete` defaults to `current-password`; the register page passes `new-password`.

[04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) covers validation end to end, from the backend's attributes to the problem body these forms read.

### Selects and check boxes

Choices from a list and on/off settings write into signals the same way. `SelectField` marks the option equal to the signal's value as `selected`, writes the new value on `onchange`, then calls an optional handler so the page can react. From WorkSite's `form.rs`:

```rust
/// One `<option>`: value and visible text.
#[derive(Clone, Debug, PartialEq)]
pub struct SelectOption {
    pub value: String,
    pub label: String,
}

impl SelectOption {
    pub fn new(value: impl Into<String>, label: impl Into<String>) -> Self {
        SelectOption {
            value: value.into(),
            label: label.into(),
        }
    }
}

/// A `<select>`. `on_change` runs after the value signal is updated.
#[component]
pub fn SelectField(
    id: String,
    label: String,
    value: Signal<String>,
    options: Vec<SelectOption>,
    error: Option<String>,
    hint: Option<String>,
    #[props(default)] disabled: bool,
    #[props(default)] hide_label: bool,
    on_change: Option<EventHandler<String>>,
) -> Element {
    let mut value = value;
    let describedby = described_by(&id, &error, &hint);
    let invalid = error.is_some();
    let input_class = if invalid { INPUT_INVALID } else { INPUT };
    let current = value();
    rsx! {
        div {
            label {
                r#for: "{id}",
                class: if hide_label { "sr-only" } else { LABEL },
                "{label}"
            }
            select {
                id: "{id}",
                name: "{id}",
                class: "{input_class} cursor-pointer pr-8",
                disabled,
                "aria-invalid": if invalid { "true" } else { "false" },
                "aria-describedby": describedby,
                onchange: move |e: FormEvent| {
                    let next = e.value();
                    value.set(next.clone());
                    if let Some(handler) = on_change {
                        handler.call(next);
                    }
                },
                for option in options {
                    option {
                        key: "{option.value}",
                        value: "{option.value}",
                        selected: option.value == current,
                        "{option.label}"
                    }
                }
            }
            FieldFooter { id: id.clone(), error, hint }
        }
    }
}
```

`CheckboxField`, beside it, does the same for a `Signal<bool>`: its input is `r#type: "checkbox"` with `checked: checked()`, and its `onchange` writes `e.checked()` into the signal, with an optional description tied to the box by `aria-describedby`.

Notice `hide_label`, which keeps the label for screen readers only (`sr-only`) in a compact filter bar, and `on_change`, which lets a page reset a dependent field or the page number when a choice changes. A long list of projects grouped by client renders an `optgroup` per client in the same `select`, as [WorkSite's `pages/app/entry_form.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/entry_form.rs) does from a pure `group_by_client` function.

### Radio choices, a color picker, a segmented control and a switch

Four more controls round out the set, each an ordinary HTML element with the right roles.

A set of radio choices is a `fieldset` with an `sr-only` legend, and one `label` per value wrapping a radio `input` that shares a `name`; the label's classes show which is chosen. In [ApplicationSplitter's admin `pages/settings.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/settings.rs) each radio's handler is `onchange: move |_| { retention.set(value.to_string()); saved.set(false); }` - every change also clears the "saved" notice, so it never describes values that have since changed.

A color picker is the same radio group with the inputs visually hidden. Each swatch is a `label` holding a radio input marked `peer sr-only` and a colored `span` that draws the selection ring; the focus outline is drawn on the swatch with `peer-focus-visible:`. From WorkSite's `form.rs`:

```rust
/// The client colour picker: a radio group of swatches.
#[component]
pub fn ColorPicker(id: String, label: String, value: Signal<String>) -> Element {
    let mut value = value;
    let current = value();
    rsx! {
        fieldset {
            legend { class: LABEL, "{label}" }
            div { class: "flex flex-wrap gap-2", role: "radiogroup",
                for color in colors::CLIENT_COLORS {
                    label {
                        key: "{color}",
                        class: "relative flex size-10 cursor-pointer items-center justify-center rounded-full",
                        title: colors::color_label(color),
                        input {
                            r#type: "radio",
                            name: "{id}",
                            value: color,
                            class: "peer sr-only",
                            checked: current == color,
                            onchange: move |_| value.set(color.to_string()),
                        }
                        span {
                            class: "{colors::dot_class(color)} {swatch_ring(color, current == color)} flex size-8 items-center justify-center rounded-full ring-2 ring-offset-2 ring-offset-white peer-focus-visible:outline-2 peer-focus-visible:outline-offset-4 peer-focus-visible:outline-indigo-600",
                            if current == color {
                                Icon { name: IconName::Check, class: "size-4 text-white" }
                            }
                        }
                        span { class: "sr-only", "{colors::color_label(color)}" }
                    }
                }
            }
        }
    }
}
```

Notice that because the real inputs are radio buttons, the picker is keyboard-accessible like any radio group with no keyboard code of its own, and the color's name is both the swatch's `title` and its hidden text.

A small set of exclusive views shown as one row of buttons is a segmented control: a container with `role="radiogroup"` labeled by a visible caption, and each option a `button` with `role="radio"` and `aria-checked`. From [WorkSite's `pages/app/reports.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/reports.rs):

```rust
                div {
                    p { id: "group-by-label", class: "mb-1.5 text-sm font-medium text-slate-700", "Group by" }
                    div { class: "flex w-full gap-1 overflow-x-auto rounded-lg bg-slate-100 p-1 sm:inline-flex sm:w-auto", role: "radiogroup", "aria-labelledby": "group-by-label",
                        for option in GroupBy::ALL {
                            button {
                                key: "{option.key()}",
                                r#type: "button",
                                role: "radio",
                                "aria-checked": if group_by() == option { "true" } else { "false" },
                                class: if group_by() == option { SEGMENT_ACTIVE } else { SEGMENT },
                                onclick: move |_| group_by.set(option),
                                "{option.label()}"
                            }
                        }
                    }
                }
```

And an on/off control that calls the server is the admin console's `Switch`, in its [`components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/components/ui.rs): a `button` with `role: "switch"`, `aria-checked`, an `aria-label` naming what it does, `disabled` while busy (with a wait cursor), and a visible word - "Enabled" or "Disabled" - beside the knob, so the state is not shown by color alone. The knob's two positions are two complete class lists chosen with `if on { ... } else { ... }`.

### One form for "new" and "edit"

One form component serves both, taking `Option<Item>`: `None` for a new item, `Some(item)` to edit one. Each field's signal starts from the item's value or a default. From [WorkSite's `pages/app/clients.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/clients.rs):

```rust
const FIELDS: [&str; 5] = ["name", "contactName", "contactEmail", "notes", "color"];

#[component]
fn ClientForm(client: Option<Client>, onsaved: EventHandler<Client>, oncancel: EventHandler<()>) -> Element {
    let existing = client.clone();
    let start = client.clone();
    let name = use_signal(|| start.as_ref().map(|c| c.name.clone()).unwrap_or_default());
    let start = client.clone();
    let contact_name = use_signal(|| start.as_ref().map(|c| c.contact_name.clone()).unwrap_or_default());
    let start = client.clone();
    let contact_email = use_signal(|| start.as_ref().map(|c| c.contact_email.clone()).unwrap_or_default());
    let start = client.clone();
    let notes = use_signal(|| start.as_ref().map(|c| c.notes.clone()).unwrap_or_default());
    let start = client.clone();
    let color = use_signal(|| {
        start
            .as_ref()
            .map(|c| colors::normalise(&c.color).to_string())
            .unwrap_or_else(|| colors::DEFAULT_CLIENT_COLOR.to_string())
    });
    let mut busy = use_signal(|| false);
    let mut form_error = use_signal(|| None::<String>);
    let mut errors = use_signal(|| [None::<String>, None, None, None, None]);
```

Notice the repeated `let start = client.clone();`. Each initializer closure moves what it captures, so each needs its own copy of the item. A value the form constrains (the color) is normalized on the way in, and the form keeps a clone of the item, `existing`, so the request it sends can carry what the form does not show.

> [!WARNING]
> A `use_signal` initializer runs once, on the first render. When the page shows the edit form for one item and then another, give the form a `key` - `ClientForm { key: "{client.id}", ... }` - so Dioxus starts it afresh; without one, it may reuse the component and keep the first item's values.

The same form can appear in a modal on one page and inline on another, possibly twice on one page. WorkSite's time entry form takes a `compact` prop (an inline layout that clears itself after each save), an `id_prefix` so element ids stay unique, and an optional `oncancel` (no Cancel button inline). Its submit handler, from [`entry_form.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/entry_form.rs):

```rust
    let submit = move |e: FormEvent| {
        e.prevent_default();
        if busy() {
            return;
        }
        let project_check = if project_id().is_empty() { Some("Choose a project.".to_string()) } else { None };
        let date = validate::work_date(&work_date(), today);
        let parsed_hours = validate::parse_hours(&hours());
        let description_check = validate::optional(&description(), validate::DESCRIPTION_MAX).err();
        errors.set([
            project_check.clone(),
            date.clone().err(),
            parsed_hours.clone().err(),
            description_check.clone(),
        ]);
        form_error.set(None);
        let (Ok(date), Ok(parsed_hours), None, None) = (date, parsed_hours, project_check, description_check) else {
            return;
        };
        let body = TimeEntryRequest {
            project_id: project_id(),
            work_date: date,
            hours: parsed_hours,
            description: description().trim().to_string(),
            is_billable: billable(),
        };
        let entry_id = entry_id.clone();
        busy.set(true);
        spawn(async move {
            let result = match &entry_id {
                Some(id) => api::time_entries::update(id, &body).await,
                None => api::time_entries::create(&body).await,
            };
```

Notice `let (Ok(date), Ok(parsed_hours), None, None) = (...) else { return; };`. Rust's `let ... else` destructures every check at once and returns if any failed, so the request is built only from checked values - the parsed date and hours, not the text that was typed. One handler sends `update` or `create` depending on whether an item was given. The rest of the task has the same shape as the password form's; in the compact layout it clears the fields after a save, and `form_message(&FIELDS[..4])` names only the fields the form shows, so an error on `isBillable` goes to the alert.

### Form pages

Two small frames finish the form side. The sign-in and register pages share one centered card with a logo, a title, a subtitle and a line underneath, passed in as an `Element` prop named `footer` ([WorkSite's `pages/public/auth_frame.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/auth_frame.rs)). And the account page lays several independent forms out as titled sections, each its own component with its own signals and busy flag. From `account.rs`:

```rust
/// A titled card with a description column on wide screens.
#[component]
fn Section(title: String, description: String, children: Element) -> Element {
    rsx! {
        section { class: "{CARD} grid gap-6 p-5 sm:p-6 lg:grid-cols-3 lg:gap-10",
            div {
                h2 { class: "text-base font-semibold text-slate-900", "{title}" }
                p { class: "mt-1 text-sm text-slate-500", "{description}" }
            }
            div { class: "min-w-0 lg:col-span-2", {children} }
        }
    }
}
```

## Lists, filters and dashboards

Pages that show many items of one kind are built from the components above, plus a few list-specific pieces. The list's data loading - `use_resource`, a filter memo that can refuse, the page number reset on a filter change, the old results kept dimmed - is in [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md#loading-data-from-the-backend).

### A shared date-range filter

Several pages filter by "This week", "Last month" and so on, plus a custom range with two date inputs. `DateRangeFilter` takes the page's signals and today's date. From [WorkSite's `components/filters.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/filters.rs):

```rust
/// A date-range choice: a preset menu, plus two date inputs when "Custom range" is chosen.
/// Choosing a preset fills `from` / `to` with its dates so switching to custom starts from them.
#[component]
pub fn DateRangeFilter(
    id: String,
    preset: Signal<RangePreset>,
    from: Signal<String>,
    to: Signal<String>,
    today: Date,
    /// Whether "All time" is offered (the time list has it, reports need a range).
    #[props(default)]
    allow_all_time: bool,
    error: Option<String>,
) -> Element {
    let mut preset = preset;
    let mut from = from;
    let mut to = to;
    let mut preset_key = use_signal(|| preset.peek().key().to_string());
    // Keep the menu in step if the preset is changed from outside.
    use_effect(move || {
        let key = preset().key().to_string();
        if *preset_key.peek() != key {
            preset_key.set(key);
        }
    });
    let options: Vec<SelectOption> = RangePreset::ALL
        .iter()
        .filter(|p| allow_all_time || **p != RangePreset::AllTime)
        .map(|p| SelectOption::new(p.key(), p.label()))
        .collect();
    let custom = preset() == RangePreset::Custom;
    let invalid = error.is_some();
    rsx! {
        div { class: "contents",
            SelectField {
                id: "{id}-preset",
                label: "Dates",
                value: preset_key,
                options,
                on_change: move |key: String| {
                    if let Some(next) = RangePreset::from_key(&key) {
                        if let Some((start, end)) = next.range(today) {
                            from.set(start.to_iso());
                            to.set(end.to_iso());
                        }
                        preset.set(next);
                    }
                },
            }
            if custom {
                div {
                    label { r#for: "{id}-from", class: LABEL, "From" }
                    input {
                        id: "{id}-from",
                        r#type: "date",
                        class: if invalid { INPUT_INVALID } else { INPUT },
                        value: "{from}",
                        max: "{to}",
                        "aria-invalid": if invalid { "true" } else { "false" },
                        "aria-describedby": if invalid { Some(format!("{id}-range-error")) } else { None },
                        oninput: move |e: FormEvent| from.set(e.value()),
                    }
                }
                // ... the "To" input, the same with `min: "{from}"`
                if let Some(error) = error {
                    p { id: "{id}-range-error", class: "col-span-full -mt-2 text-sm text-red-600", role: "alert", "{error}" }
                }
            }
        }
    }
}
```

Notice `class: "contents"`: the wrapper takes no box of its own, so the filter's parts become cells of the page's own filter grid. Choosing a preset writes its dates into `from` and `to`, so switching to "Custom range" starts from them; the two date inputs limit each other with `min` and `max`. The `preset.peek()` in the initializer reads without subscribing, and the effect then follows `preset()`. The presets themselves are the `RangePreset` enum in [08](08-the-frontend-structure-routing-and-state.md#dates-from-the-browser-worked-out-in-pure-functions).

A filter whose choices narrow with another builds its options while rendering, from the other's signal, and the other's `on_change` clears it so an impossible choice is never left selected. In [WorkSite's `time.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/time.rs) the project options are filtered by `client_id()`, and the client select carries `on_change: move |_| project_id.set(String::new())`. Archived items stay in the filter lists, marked "(archived)", so old entries remain findable.

### A pager

A list the backend returns a page at a time gets a shared pager that works out "Showing 26-50 of 120" and calls back with the new page number. From the same `filters.rs`:

```rust
/// Previous / next page buttons with "Showing 26-50 of 120".
#[component]
pub fn Pager(page: i64, page_count: i64, total: i64, page_size: i64, onpage: EventHandler<i64>) -> Element {
    let first = if total == 0 { 0 } else { (page - 1) * page_size + 1 };
    let last = (page * page_size).min(total);
    rsx! {
        nav { class: "flex items-center justify-between gap-3 border-t border-slate-200 px-4 py-3 sm:px-6", "aria-label": "Pages",
            p { class: "text-sm text-slate-600",
                "Showing "
                span { class: "font-medium text-slate-900", "{first}\u{2013}{last}" }
                " of "
                span { class: "font-medium text-slate-900", "{total}" }
            }
            div { class: "flex gap-2",
                button {
                    r#type: "button",
                    class: "{BTN_SECONDARY} px-3",
                    disabled: page <= 1,
                    "aria-label": "Previous page",
                    onclick: move |_| onpage.call(page - 1),
                    Icon { name: IconName::ChevronLeft, class: "size-4" }
                    span { class: "hidden sm:inline", "Previous" }
                }
                button {
                    r#type: "button",
                    class: "{BTN_SECONDARY} px-3",
                    disabled: page >= page_count,
                    "aria-label": "Next page",
                    onclick: move |_| onpage.call(page + 1),
                    span { class: "hidden sm:inline", "Next" }
                    Icon { name: IconName::ChevronRight, class: "size-4" }
                }
            }
        }
    }
}
```

Notice that the buttons keep their accessible names when the words are hidden on phones. The page count comes from helpers the application adds to the generated paging types, covered in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md).

### Cards on phones, a table on wider screens

A list with several columns reads well as a table on a desktop and as cards on a phone. WorkSite's entry list renders both and lets classes choose: a `ul` with `md:hidden` and a table inside `hidden md:block`. From `time.rs`:

```rust
        // Phones: stacked cards.
        ul { class: "divide-y divide-slate-100 md:hidden",
            for entry in entries.iter() {
                li { key: "{entry.id}", class: "px-4 py-4",
                    // ... the date, project, client badge, hours and description
                    div { class: "mt-2 flex items-center justify-between gap-2",
                        BillablePill { billable: entry.is_billable }
                        div { class: "flex",
                            {
                                let edit = entry.clone();
                                let remove = entry.clone();
                                rsx! {
                                    button { r#type: "button", class: BTN_GHOST, onclick: move |_| onedit.call(edit.clone()),
                                        Icon { name: IconName::Pencil, class: "size-4" }
                                        "Edit"
                                    }
                                    button { r#type: "button", class: BTN_ICON_DANGER, "aria-label": "Delete entry", onclick: move |_| ondelete.call(remove.clone()),
                                        Icon { name: IconName::Trash, class: "size-5" }
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
        // Wider screens: a table.
        div { class: "hidden overflow-x-auto md:block",
            table { class: "min-w-full text-left text-sm",
                thead { class: "bg-slate-50 text-xs font-semibold tracking-wide text-slate-500 uppercase",
                    tr {
                        th { scope: "col", class: "py-3 pr-3 pl-6 font-semibold", "Date" }
                        th { scope: "col", class: "px-3 py-3 font-semibold", "Project" }
                        th { scope: "col", class: "px-3 py-3 font-semibold", "Description" }
                        th { scope: "col", class: "px-3 py-3 text-right font-semibold", "Hours" }
                        th { scope: "col", class: "px-3 py-3 font-semibold", span { class: "sr-only", "Billable" } }
                        th { scope: "col", class: "py-3 pr-6 pl-3 text-right", span { class: "sr-only", "Actions" } }
                    }
                }
```

Notice the block in braces inside `rsx!`: it clones the entry into `edit` and `remove` so each button's closure owns its own copy. The table has `scope="col"` headers, with visually hidden header text for the columns that hold only a pill or buttons.

### Row actions with a busy marker on one row

Edit, archive and delete buttons appear in both the phone cards and the desktop table, and should behave identically, so the projects page shares one `RowActions` component between them. From [WorkSite's `pages/app/projects.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/projects.rs):

```rust
#[component]
fn RowActions(
    project: Project,
    busy: bool,
    onedit: EventHandler<Project>,
    onarchive: EventHandler<(Project, bool)>,
    ondelete: EventHandler<Project>,
) -> Element {
    let edit = project.clone();
    let archive = project.clone();
    let remove = project.clone();
    rsx! {
        div { class: "inline-flex",
            button { r#type: "button", class: BTN_ICON, "aria-label": "Edit {project.name}", title: "Edit", onclick: move |_| onedit.call(edit.clone()),
                Icon { name: IconName::Pencil, class: "size-5" }
            }
            button {
                r#type: "button",
                class: BTN_ICON,
                disabled: busy,
                "aria-label": if project.is_archived { format!("Unarchive {}", project.name) } else { format!("Archive {}", project.name) },
                title: if project.is_archived { "Unarchive" } else { "Archive" },
                onclick: move |_| onarchive.call((archive.clone(), !archive.is_archived)),
                if busy {
                    Spinner { class: "size-5" }
                } else if project.is_archived {
                    Icon { name: IconName::Unarchive, class: "size-5" }
                } else {
                    Icon { name: IconName::Archive, class: "size-5" }
                }
            }
            button { r#type: "button", class: BTN_ICON_DANGER, "aria-label": "Delete {project.name}", title: "Delete", onclick: move |_| ondelete.call(remove.clone()),
                Icon { name: IconName::Trash, class: "size-5" }
            }
        }
    }
}
```

Notice that every icon button names the item in its `aria-label` ("Archive Acme"), so a list of identical icons is still navigable by a screen reader. The busy marker comes from the page: one `busy_id: Signal<Option<String>>` holds the id being worked on, and each row gets `busy: busy_id() == Some(item.id.clone())`. The handler that sets it, `set_archived` in [WorkSite's `clients.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/clients.rs), returns at once if anything is busy, sets the id, spawns the generated update call, clears the id, then shows a toast and restarts the list's resource - or shows the error as a toast. The action shows a spinner on that row only and blocks a second click while it runs. An empty list whose cause is a missing prerequisite - no projects because there is no client yet - shows an `EmptyState` with a `Link` to the page that fixes it, rather than a "New" button that cannot work.

### Dialogs driven by one enum

A list page opens one of several dialogs, each for a particular item, and only one may be open at a time. One signal holding a private enum does it. From `clients.rs`:

```rust
#[derive(Clone, Debug, PartialEq)]
enum Dialog {
    None,
    Add,
    Edit(Client),
    Delete(Client),
}
```

```rust
        match dialog() {
            Dialog::None => rsx! {},
            Dialog::Add => rsx! {
                Modal { title: "New client", onclose: move |_| dialog.set(Dialog::None),
                    ClientForm {
                        client: None,
                        onsaved: move |_| {
                            dialog.set(Dialog::None);
                            clients.restart();
                        },
                        oncancel: move |_| dialog.set(Dialog::None),
                    }
                }
            },
            Dialog::Edit(client) => rsx! {
                Modal { title: "Edit client", onclose: move |_| dialog.set(Dialog::None),
                    ClientForm {
                        key: "{client.id}",
                        client: client.clone(),
                        onsaved: move |_| {
                            dialog.set(Dialog::None);
                            clients.restart();
                        },
                        oncancel: move |_| dialog.set(Dialog::None),
                    }
                }
            },
```

The delete case renders the `ConfirmDialog` with `busy: deleting()` and `error: delete_error()`, and passes `alternative_label: if can_archive { Some("Archive instead".to_string()) } else { None }`, where `can_archive` is true once the server has refused and the client is not archived yet; its `onalternative` closes the dialog and archives the client. The message explains up front when a delete cannot work ("A client with projects cannot be deleted; archive it instead").

Notice that an enum variant carries the item, so "the dialog is open" and "for which item" can never disagree, and that the edit form is keyed by the item's id. The delete handler keeps the server's message (`err.message()`) in `delete_error`, which the dialog shows above its buttons.

### A dashboard and a trend

WorkSite's dashboard is one `use_resource` for the backend's summary (passing the browser's `today`, so "today" is the user's day), one for the projects its quick-add form offers, a greeting from the session's first name and the shared crate's `browser::local_hour()`, and the compact entry form, which restarts the summary when it saves. Its headline figures compare this week with last without dividing by zero: `format::percent_change` returns `None` when the previous value is zero, and the stat card in [WorkSite's `pages/app/dashboard.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/dashboard.rs) matches on the result with guards - `Some(pct) if pct > 0`, `Some(pct) if pct < 0`, `Some(_)` and `None` - each arm rendering its own icon, color and sentence, so "nothing to compare with" is a case of its own.

## Charts drawn in markup

For real charts - axes, series, legends, live data, export - use the [Plotter add-in](add-ins/Plotter.md). For a small chart inside a page, the samples draw it in markup, under a Content-Security-Policy that refuses inline `style` attributes, in one of two ways:

- **SVG attributes.** HTML flex columns carry the layout; inside each column a stretched SVG (`preserveAspectRatio="none"`) draws the bar with numeric attributes such as `height: "{total}"`, which the policy allows. Gridlines use `vector-effect: non-scaling-stroke` so they stay one pixel wide. [WorkSite's `components/charts.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/charts.rs) draws its column chart this way.
- **Stepped classes.** A value is rounded to one of twenty-one steps of five percent, and each step is a complete class literal in an array, so Tailwind generates all of them. From [ApplicationSplitter's sales `components/charts.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/charts.rs):

```rust
const WIDTHS: [&str; 21] = [
    "w-[0%]", "w-[5%]", "w-[10%]", "w-[15%]", "w-[20%]", "w-[25%]", "w-[30%]", "w-[35%]", "w-[40%]", "w-[45%]",
    "w-[50%]", "w-[55%]", "w-[60%]", "w-[65%]", "w-[70%]", "w-[75%]", "w-[80%]", "w-[85%]", "w-[90%]", "w-[95%]",
    "w-[100%]",
];

fn step(percent: u32) -> usize {
    ((percent.min(100) + 2) / 5) as usize
}
```

```rust
/// A horizontal bar showing a share, in percent, with an accessible meter role.
#[component]
pub fn Meter(percent: u32, label: String, #[props(default = "bg-emerald-600".to_string())] bar: String) -> Element {
    let shown = percent.min(100);
    let width = width_class(shown);
    rsx! {
        div {
            class: "h-2 w-full overflow-hidden rounded-full bg-gray-100",
            role: "meter",
            "aria-valuemin": "0",
            "aria-valuemax": "100",
            "aria-valuenow": "{shown}",
            "aria-label": "{label}",
            div { class: "h-full rounded-full {bar} {width}" }
        }
    }
}
```

Notice `role="meter"` with the `aria-value*` attributes, which tell a screen reader the value the bar only shows. A chart hidden from assistive technology gives its numbers another way - a screen-reader-only caption or a table beside it.

## Display formatting and accessibility

### Formatting in pure functions

Hours, money, percentages, initials and a greeting appear all over the interface and must be formatted the same way. WorkSite keeps them in plain Rust with no browser or Dioxus dependency, so they are tested natively. From [its `util/format.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/format.rs):

```rust
/// "Good morning" / "Good afternoon" / "Good evening" for a local hour 0-23.
pub fn greeting(hour: u32) -> &'static str {
    match hour {
        5..=11 => "Good morning",
        12..=17 => "Good afternoon",
        _ => "Good evening",
    }
}
```

Notice that `greeting` takes the hour rather than reading the clock: the page passes `browser::local_hour()`, and the test passes any hour it likes.

### A spoken form for a ticking value

A clock-style value (`0:04:09`) updated every second should be heard as "4 minutes, 9 seconds", not digits and colons. WorkSite's timer has two pure functions, one for each form, and the element carries `role: "timer"` with an `aria-label` built from the spoken one. From [its `live/timer.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/timer.rs):

```rust
/// Elapsed time as `h:mm:ss`, such as `0:04:09` or `12:30:00`.
pub fn format_elapsed(seconds: i32) -> String {
    let seconds = seconds.max(0);
    format!("{}:{:02}:{:02}", seconds / 3600, seconds / 60 % 60, seconds % 60)
}

/// The same in words, for screen readers: "1 hour, 4 minutes, 9 seconds".
pub fn spoken_elapsed(seconds: i32) -> String {
    let seconds = seconds.max(0);
    let (h, m, s) = (seconds / 3600, seconds / 60 % 60, seconds % 60);
    let mut parts = Vec::new();
    if h > 0 {
        parts.push(format::count(i64::from(h), "hour", "hours"));
    }
    if m > 0 || h > 0 {
        parts.push(format::count(i64::from(m), "minute", "minutes"));
    }
    parts.push(format::count(i64::from(s), "second", "seconds"));
    parts.join(", ")
}
```

```rust
                        p {
                            class: "text-3xl font-bold tracking-tight text-slate-900 tabular-nums",
                            role: "timer",
                            "aria-label": "Elapsed: {spoken_elapsed(state.elapsed_seconds)}",
                            "{format_elapsed(state.elapsed_seconds)}"
                        }
```

### Motion and reduced motion

A visitor who asks for reduced motion should see none of it - not slower movement, none. There are two halves. In the classes, every transition and animation gets its Tailwind `motion-reduce:` counterpart, so hovers and loading marks stand still. In Rust, code that would start something animated asks the browser once. Both are patterns from the [components blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ComponentsAndForms.md):

```rust
/// True when the visitor asked for reduced motion.
pub fn reduced_motion() -> bool {
    web_sys::window().and_then(|w| w.match_media("(prefers-reduced-motion: reduce)").ok().flatten()).is_some_and(|m| m.matches())
}

#[component]
fn AnimatedOverlay() -> Element {
    let still = use_hook(reduced_motion);
    if still {
        return rsx! {};
    }
    // ... the sentinel and the GpuPiece
    rsx! {}
}
```

```rust
rsx! {
    span { class: "transition-colors duration-500 group-hover:text-accent motion-reduce:transition-none", "{title}" }
    p { class: "animate-fade-up motion-reduce:animate-none", "{message}" }
}
```

Notice that the component returns early before it asks for its animated part, so a lazily loaded GPU piece is never even downloaded for a visitor who asked for stillness. `match_media` is the browser's `matchMedia`, reached through `web-sys`; it needs the `MediaQueryList` feature. Reading the preference once per component life is enough for a page; the browser-interop blueprint shows the same answer read through a hidden probe element instead.

## Styling with the packaged Tailwind

Every CodeBrix.WebPlatform frontend is styled with Tailwind utility classes written in its Rust components. The standalone Tailwind program comes from the [Styling add-in](add-ins/Styling.md) - the [CodeBrix.WebPlatform.Styling](../libraries/CodeBrix.WebPlatform.Styling.md) packages - which the build program's host-tools package brings with it. A fresh build machine needs only .NET and Rust: no Node.js, no npm, no Tailwind on the `PATH`. The FrontendBuilder finds the packaged program beside the build program, checks it, and runs it; a Tailwind installed on the machine is never used.

> [!WARNING]
> Do not install Tailwind - neither the npm package nor the standalone program - for a CodeBrix.WebPlatform application. The platform brings its own, and nothing here uses Node.js. A build program that references no host-tools package (it names its own dx and wasm-bindgen) must reference the Styling package of its build machine itself.

### What the build does with tailwind.css

Each frontend folder has two fixed files. `tailwind.css` is your input, committed with the source. `assets/generated/tailwind.css` is the generated stylesheet, build output that ignores itself in git. The input for most frontends is two lines, as in [SoundAndPicture's `tailwind.css`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/tailwind.css):

```css
@import "tailwindcss";
@source "./src/**/*.rs";
```

`@source` tells Tailwind to read the Rust sources for class names; it generates exactly the classes it finds there. The root component names the generated file as an asset, from [WorkSite's `main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
/// The stylesheet the platform generates with Tailwind (build output, in assets/generated/).
const TAILWIND_CSS: Asset = asset!("/assets/generated/tailwind.css");
```

The build program's `generate` step writes the generated stylesheet once when it is missing, so `cargo check` works on a fresh clone; the Dioxus build tool rewrites it on every build, with the packaged program first on its `PATH`. `Dioxus.toml` stays free of any Tailwind setting, as [WorkSite's](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/Dioxus.toml) does:

```toml
# Settings for `dx` (the Dioxus build tool). Only the page title is set here (it fills
# `{app_title}` in index.html); everything else keeps dx's defaults.
[application]
name = "WorkSite"

[web.app]
title = "WorkSite"
```

| Symptom | Cause |
| --- | --- |
| "Asset at /assets/generated/tailwind.css doesn't exist" from cargo after `generate` | The packaged Tailwind is not beside the build program, or it failed; the materialize result's `StylesheetMessage` says which. Reference the machine's host-tools package, rebuild the build program, generate again |
| The build refuses to start, naming `tailwind_input` or `tailwind_output` | The platform owns the Tailwind paths. Remove the setting from `Dioxus.toml` |
| The stylesheet is not found at run time | The asset path is `/assets/generated/tailwind.css`, never `/assets/tailwind.css` |
| A class has no effect | Its name does not appear whole in the Rust source; see the next section |

### How the stylesheet reaches the page

Every sample backend sends a Content-Security-Policy with `style-src 'self'`: stylesheets from the site itself only, and no inline styles - no `style` attributes, no `<style>` elements. This is the policy in [SoundAndPicture's backend `Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Api/Program.cs):

```csharp
    /// <summary>
    /// The Content-Security-Policy every answer carries. Scripts, styles and connections come from this site only;
    /// <c>'wasm-unsafe-eval'</c> is what lets a browser compile WebAssembly. WebGPU and Web Audio need nothing more:
    /// the frontend draws and plays from its own WebAssembly, with no script of its own.
    /// </summary>
    public const string ContentSecurityPolicy =
        "default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self'; img-src 'self' data:; "
        + "connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'";
```

The generated Tailwind stylesheet is a file of the built site, linked by `document::Stylesheet`, so it is allowed. Under this policy the samples keep to classes. Anything a class cannot say goes into `tailwind.css` (a `@keyframes` rule, for one); a size that varies with data is an SVG attribute or one of a set of literal classes; and a value that must change continuously is set at run time through the element's style object from Rust, never a `style` attribute. A stylesheet or a font from another site (a CDN) is refused: bring the file into the site. [11 - Security and sign-in](11-security-and-sign-in.md) covers the policy itself.

### Class names the scanner can see

Tailwind reads the source files as text and generates a class only when the complete name appears somewhere. A name assembled at run time - `format!("w-[{}%]", n)` or `format!("bg-{colour}-600")` - is never generated, and the element silently goes unstyled. Keep whole class names in the source, in one of a few shapes:

| Shape | Example |
| --- | --- |
| A named constant per look | `pub const BUTTON: &str = "rounded-md bg-sky-700 ...";` |
| Both arms of a condition complete | `if hidden() { "invisible absolute inset-0 ..." } else { "absolute inset-0 ..." }` |
| A `match` returning complete lists | `OrderStatus::Paid => "bg-sky-50 text-sky-800 ring-sky-600/30"` |
| A helper that takes a complete token from its caller | `lit(beat_lit, "bg-indigo-600")` |
| A fixed table that a value is snapped to | `const WIDTHS: [&str; 21] = ["w-[0%]", "w-[5%]", ...]` |

Interpolation is fine when what is interpolated is itself a complete class list defined as a literal (`class: "{BTN_SECONDARY} mt-6"`); it is wrong when the pieces are fragments of one class name. WorkSite's shared look shows the first shape at full strength, from [its `components/ui.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/ui.rs):

```rust
//! The shared look: button and field class lists, and small building blocks (spinner, loading /
//! empty / error states, page header, badges). Class lists are complete literals so Tailwind
//! finds every name.

use codebrix_webplatform::browser;
use dioxus::prelude::*;

use crate::components::icons::{Icon, IconName};
use crate::util::colors;

pub const BTN_PRIMARY: &str = "inline-flex min-h-10 cursor-pointer items-center justify-center gap-2 rounded-lg bg-indigo-600 px-4 py-2 text-sm font-semibold text-white shadow-sm transition-colors hover:bg-indigo-500 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600 disabled:cursor-not-allowed disabled:opacity-60";
pub const BTN_SECONDARY: &str = "inline-flex min-h-10 cursor-pointer items-center justify-center gap-2 rounded-lg bg-white px-4 py-2 text-sm font-semibold text-slate-700 shadow-sm ring-1 ring-slate-300 ring-inset transition-colors hover:bg-slate-50 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600 disabled:cursor-not-allowed disabled:opacity-60";
pub const BTN_DANGER: &str = "inline-flex min-h-10 cursor-pointer items-center justify-center gap-2 rounded-lg bg-red-600 px-4 py-2 text-sm font-semibold text-white shadow-sm transition-colors hover:bg-red-500 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-600 disabled:cursor-not-allowed disabled:opacity-60";
pub const BTN_GHOST: &str = "inline-flex min-h-10 cursor-pointer items-center justify-center gap-2 rounded-lg px-3 py-2 text-sm font-medium text-slate-600 transition-colors hover:bg-slate-100 hover:text-slate-900 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600 disabled:cursor-not-allowed disabled:opacity-60";
pub const BTN_ICON: &str = "inline-flex size-10 shrink-0 cursor-pointer items-center justify-center rounded-lg text-slate-500 transition-colors hover:bg-slate-100 hover:text-slate-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600 disabled:cursor-not-allowed disabled:opacity-50";
pub const BTN_ICON_DANGER: &str = "inline-flex size-10 shrink-0 cursor-pointer items-center justify-center rounded-lg text-slate-500 transition-colors hover:bg-red-50 hover:text-red-600 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-600 disabled:cursor-not-allowed disabled:opacity-50";

pub const INPUT: &str = "block min-h-10 w-full rounded-lg border-0 bg-white px-3 py-2 text-base text-slate-900 shadow-sm ring-1 ring-slate-300 ring-inset placeholder:text-slate-400 focus:ring-2 focus:ring-indigo-600 focus:outline-none focus:ring-inset disabled:cursor-not-allowed disabled:bg-slate-50 disabled:text-slate-500 sm:text-sm";
pub const INPUT_INVALID: &str = "block min-h-10 w-full rounded-lg border-0 bg-white px-3 py-2 text-base text-slate-900 shadow-sm ring-1 ring-red-400 ring-inset placeholder:text-slate-400 focus:ring-2 focus:ring-red-600 focus:outline-none focus:ring-inset disabled:cursor-not-allowed disabled:bg-slate-50 disabled:text-slate-500 sm:text-sm";
pub const LABEL: &str = "mb-1.5 block text-sm font-medium text-slate-700";
pub const CARD: &str = "rounded-xl border border-slate-200 bg-white shadow-sm";
pub const LINK: &str = "rounded font-semibold text-indigo-600 underline-offset-4 hover:text-indigo-500 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600";
```

Notice three habits. A variant (`INPUT_INVALID`) is a second complete constant, not a string built at run time. Every control has a visible `focus-visible:outline` and a `disabled:` style; keep both when you add a variant. And the module's first doc comment says why the lists are written out in full, so the next developer does not "simplify" them into a `format!`.

### Map data values to whole class names

A value from the backend - a client's color name - decides the color of badges, dots, chart bars and the picker's ring, and Tailwind must still generate every class. WorkSite lists the color names the API accepts and has one function per use returning a complete `&'static str`. From [its `util/colors.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/colors.rs):

```rust
//! The client colours from the API contract and the Tailwind classes for each. Every class is
//! written out in full so Tailwind's scanner finds it; never build these names at run time.

/// The colour names the API accepts, in the order the picker shows them.
pub const CLIENT_COLORS: [&str; 10] = [
    "slate", "red", "orange", "amber", "green", "teal", "sky", "indigo", "violet", "pink",
];

/// The colour a new client starts with.
pub const DEFAULT_CLIENT_COLOR: &str = "indigo";

pub fn color_label(color: &str) -> &'static str {
    match color {
        "red" => "Red",
        "orange" => "Orange",
        "amber" => "Amber",
        "green" => "Green",
        "teal" => "Teal",
        "sky" => "Sky",
        "indigo" => "Indigo",
        "violet" => "Violet",
        "pink" => "Pink",
        _ => "Slate",
    }
}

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

Notice the fallback arm (`_ =>`), which gives an unknown name the slate classes. The same file has `dot_class`, `fill_class` and `selected_ring_class` in the same shape, `normalise` (an unknown name becomes the default), and a native test, `every_contract_colour_has_its_own_classes`, which walks every contract color and checks that each function returns classes of that color. Adding a color to the contract means adding a line to every `match`; the test catches the one you forget.

## Fonts

> [!IMPORTANT]
> An application may supply and use its own fonts: that is intended and supported, and any font whose license lets you ship it works. The libraries are held to a different rule - the CodeBrix libraries use only fonts that ship in a CodeBrix.* NuGet package. The CodeBrix.WebPlatform packages themselves ship no font. The packaged Tailwind passes your `@font-face` rule through unchanged; the [Styling add-in](add-ins/Styling.md) page covers the program itself.

### Serve your typeface from a fixed-name asset folder

The application carries the font file and its license file itself. WorkSite sets its text in Roboto, the font of the [CodeBrix.Platform.Fonts.Roboto](../libraries/CodeBrix.Platform.Fonts.Roboto.md) package, with both files in `frontend/assets/fonts/` (`Roboto.ttf` and `OFL.txt`). `main.rs` declares the folder as an asset. From [WorkSite's `main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs):

```rust
/// WorkSite's typeface (Roboto, with its licence file beside it). A FOLDER asset: dx copies the
/// folder into the site under its own name and never adds a hash to the names in it, so the
/// stylesheet's `@font-face` can name the fixed address `/assets/fonts/Roboto.ttf`. Nothing in the
/// Rust code reads it, so `#[used]` keeps it in the build (dx finds the assets it copies in the
/// compiled program).
#[used]
static FONTS: Asset = asset!("/assets/fonts", AssetOptions::folder());
```

The rule goes in the frontend's `tailwind.css`, from [WorkSite's `tailwind.css`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/tailwind.css):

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

Notice why each piece is there:

- The **folder** is the asset, not the `.ttf`. An `asset!()` of the file itself would get a hashed name the stylesheet cannot know; a folder asset, and the names in it, keep their names.
- `#[used]` keeps the static in the build, because nothing in the Rust code reads it.
- The `url()` is **absolute**. The generated stylesheet is served from another folder under a hashed name, so a relative address would not reach the fonts. A frontend served under a name puts its name in front: `/sales/assets/fonts/...`.
- `@theme` sets Tailwind's own `--font-sans` variable, so every `font-sans` text picks the face up with no class change anywhere in the Rust. `@theme` is also where color and spacing tokens go.
- No `font-src` is needed in the Content-Security-Policy: `default-src 'self'` allows a font from the site itself. A font from another site is not allowed.

The backend serves the font with Content-Type `font/ttf` (`font/otf` for `.otf`), the build's compressed copies to a browser that accepts them, and `Cache-Control: no-cache`, so the browser keeps the font and revalidates it on each page load. The license file beside it is served the same way. The alternative is a `[WireFile]` backend action that answers the font's bytes, with an `@font-face` url naming its address; the core AGENT-README.txt's FONTS section describes both.

Keep the font's license file beside the font file wherever it goes - in the assets folder it is copied and served with it - and record the font in the application's own notices.

## Light, dark and narrow screens

### A fixed theme for each application

The applications of one site may look different on purpose - a light landing page, a light working application, an always-dark console - and none of them follows the browser's light or dark setting. `index.html` puts the base classes on `<html>` and `<body>` so the page has the right colors before the WebAssembly starts, and the layout's first render puts the same classes there again from Rust. From [ApplicationSplitter's admin `index.html`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/index.html):

```html
<html lang="en" class="scheme-dark bg-zinc-950">
```

From [the admin `layout.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/layout.rs):

```rust
/// Puts the dark base colours on `<html>` and `<body>` (index.html carries the same classes, so
/// the page is dark before the application starts). `scheme-dark` makes the browser draw its
/// own controls - scroll bars, the lists of a select - dark as well, whatever the visitor's
/// setting.
fn prepare_document() {
    if let Some(document) = web_sys::window().and_then(|w| w.document()) {
        if let Some(html) = document.document_element() {
            html.set_class_name("scheme-dark bg-zinc-950");
        }
        if let Some(body) = document.body() {
            body.set_class_name("min-h-dvh bg-zinc-950 font-sans text-zinc-100 antialiased");
        }
    }
}
```

```rust
#[component]
pub fn AdminShell() -> Element {
    use_hook(prepare_document);
    let route = use_route::<Route>();
```

Notice `scheme-dark`: it makes the browser draw its own controls - scroll bars, the lists of a select - in the dark scheme too. The dark application uses only dark palette classes and no `dark:` variant anywhere, so its look does not change with the visitor's setting; the light applications do the same with `scheme-light`. The `web-sys` features `Document`, `Element`, `HtmlElement` and `Window` are named in the crate's `Cargo.toml` for these calls. A visitor's own light and dark switch is a topic no sample shows.

### Keep wide tables inside their card

On a phone a wide table must scroll inside its card instead of widening the page. The grid declares `grid-cols-1` at the narrow size, and each table sits in a box with `overflow-x-auto`. From [ApplicationSplitter's sales `pages/overview.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/overview.rs) and [`orders.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/orders.rs):

```rust
            // `grid-cols-1` (one column of minmax(0, 1fr)) holds the cards to the page's width on
            // a narrow screen; without it the column grows to the widest content and the page
            // scrolls sideways. Wide content scrolls inside its own card instead.
            div { class: "grid grid-cols-1 gap-6 lg:grid-cols-3",
```

```rust
                                    // `relative` makes this box the containing block of the
                                    // absolutely placed `sr-only` "Actions" heading: without it
                                    // that heading escapes the scrolling box and widens the page.
                                    div { class: "relative overflow-x-auto",
```

Notice the second comment: a visually hidden heading is absolutely placed, so its scrolling box must be `relative` or the heading escapes and widens the page. The sample's own checklist asks for no horizontal overflow at a narrow width and at desktop widths.

## A shared theme for several applications

Several frontend applications can look like one site, with the design written once. The styling blueprint's last section is a method for it, in patterns (no application in the repository contains them). Each piece is worth knowing; [BLUEPRINTS-StylingAndTheming.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md) has them in full.

### One theme file imported by every frontend

The tokens live in one file, `frontends/shared/theme.css`, next to the shared crate. Each frontend's `tailwind.css` imports Tailwind, then that file, and adds a second `@source` line for the shared crate's Rust, as this pattern shows:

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

Notice the second `@source`: the shared folder is outside the frontend folder, so without it Tailwind would never see the shared components' class names, and they would render unstyled in that frontend only. The file is imported, never copied, and each frontend's build still writes its own stylesheet holding only the classes that frontend and the shared crate use. The font files a theme's `@font-face` rules name belong to the application, served from the root application's assets folder as above.

### Only the theme's colors and fonts

A design system that must not be bypassed resets Tailwind's own namespaces inside `@theme`, so a stray `bg-gray-100` or `font-sans` from habit produces nothing and a mistake shows on screen at once:

```css
@theme {
  /* Only these colours exist. */
  --color-*: initial;

  /* Ground */
  --color-surface: #e4eef8;
  --color-surface-deep: #ccdcec;
  --color-surface-dark: #0a1830;
  --color-text: #16243a;
  /* Accents */
  --color-accent: #2f6f8f;
  --color-accent-soft: #9cc0d0;
  --color-highlight: #d4a72c;

  /* Only these families exist. */
  --font-*: initial;
  --font-display: "Example Display", serif;
  --font-text: "Example Text", sans-serif;
  --font-mono: "Example Mono", monospace;
  --default-font-family: var(--font-text);
  --default-mono-font-family: var(--font-mono);
}
```

Components then use the token classes only (`bg-surface`, `text-text/65`, `border-accent/35`, `font-display`), with Tailwind's opacity modifier for the lighter steps instead of more colors. Reset only the namespaces you replace; spacing and breakpoints keep their defaults unless you reset them too.

### A fluid type scale and named type styles

The theme declares `--text-<name>` sizes with `clamp()`, each with its line height and tracking, plus layout tokens; `@utility` composes each type style from them, so the Rust writes `type-display-l` rather than five classes repeated everywhere. A trimmed excerpt of the pattern:

```css
@theme {
  /* The type scale (fluid). Each size carries its line height and tracking. */
  --text-display-l: clamp(2.25rem, 7vw, 6rem);
  --text-display-l--line-height: 1.05;
  --text-display-l--letter-spacing: -0.025em;
  --text-label: 0.75rem;
  --text-label--line-height: 1.3;
  --text-label--letter-spacing: 0.2em;

  /* The page frame: content width, side margins, vertical rhythm. */
  --container-page: 80rem;
  --container-measure: 40rem;
  --spacing-gutter: clamp(1rem, 4vw, 4rem);
  --spacing-section: clamp(4rem, 10vw, 10rem);
}

@utility type-display-l {
  font-family: var(--font-display);
  font-weight: 600;
  font-size: var(--text-display-l);
  line-height: var(--text-display-l--line-height);
  letter-spacing: var(--text-display-l--letter-spacing);
}
```

```rust
rsx! {
    section { class: "mx-auto max-w-page px-gutter pb-section",
        p { class: "type-label text-accent", "Chapter one" }
        h2 { class: "type-display-l mt-8 max-w-measure", "A heading" }
    }
}
```

Notice that `max-w-page`, `px-gutter` and `pb-section` come from the `--container-*` and `--spacing-*` tokens - the token name is the class part - and that a `@utility` reading a token keeps one source of truth: change the token and every type style follows.

### Motion, base defaults, the palette in Rust and a specimen page

The rest of the method, in brief:

- **Motion in the theme.** One easing token (`--ease-soft`, used as `ease-soft`), animation tokens (`--animate-fade-up`) with their `@keyframes` inside `@theme`, and every movement class paired with a `motion-reduce:` class that removes it. Keyframes written inside `@theme` are emitted only when an `animate-*` class that uses them appears in the sources.
- **Page-wide defaults in the base layer.** An `@layer base` block styles `html`, `::selection`, `:focus-visible` and inline `code` from the tokens, including `font-synthesis: none`, so the browser never fakes a bold or an italic the font files do not carry.
- **The palette in Rust for GPU code.** WebGPU takes linear color while the theme holds sRGB hex, so a `palette` module in the shared crate carries each color once with its token name, hex, sRGB and linear channels, and a test keeps it equal to the theme. Passing the hex's sRGB values as if linear gives a color visibly lighter than the page around it.
- **A specimen page.** One route, linked from nowhere, renders the palette as swatches, the type scale, the faces and every shared component on both grounds, in the real browser with the real stylesheet. "Linked from nowhere" is not private: the route is served like any other.
- **Shared components take a tone.** A small `Tone` enum (`Light`, `Dark`) is a prop of every shared component, mapped to complete class lists in one `match`, so a component never inspects the page or the route to guess its ground; a shared navigation bar takes every word as a prop, so each application passes its own.
- **Rules the stylesheet cannot enforce, written down.** A short design document names the shapes, the use of each color group, motion durations and the reduced-motion rule, and the imagery policy (no inline `style`, because of the Content-Security-Policy), and points at the theme for every number. Fonts stay the application's own choice.

## Pitfalls

- Building a class name at run time (`format!("bg-{color}-500")`): Tailwind never generates it, and the element goes unstyled with no error. Write every name out in full.
- A shared crate outside the frontend folder with no `@source` line for it: its components render unstyled in that frontend only.
- A `style` attribute or a `<style>` element: the Content-Security-Policy refuses it. Use a class, an SVG attribute, a rule in `tailwind.css`, or the element's style object from Rust.
- Installing Tailwind, or setting `tailwind_input` or `tailwind_output` in `Dioxus.toml`: the platform brings its own program and owns the paths.
- A font named with an `asset!()` of the `.ttf` itself, or with a relative `url()`: the stylesheet cannot reach it. Declare the folder as an asset and write the address absolute, with the application's name in front for a named application.
- A font or stylesheet from another site: the policy refuses it. Bring the file into the site, with its license file beside it.
- An edit form without a `key`: switching items keeps the first item's values, because a `use_signal` initializer runs once.
- A form that lets the browser validate: add `novalidate` and show the page's own messages, tied to their fields with `aria-describedby`.
- Field names in `err.field(...)` written in C# casing: the problem body uses the camelCase names on the wire.
- An icon-only button with no `aria-label`, or a list of identical icon buttons whose labels do not name the item.
- `onmounted` without the `mounted` feature of `dioxus`, or `document::Stylesheet` without the `document` feature: both are named in the frontend's `Cargo.toml`.
- A closed overlay hidden with opacity alone: its links stay focusable. Add `invisible` (`visibility: hidden`), which also takes them out of the tab order.
- An animation class with no `motion-reduce:` counterpart; a drawn SVG path whose `motion-reduce:animate-none` leaves it at its starting dash offset (invisible) needs `motion-reduce:[stroke-dashoffset:0]` too.

## Every recipe and the file that shows it

| Recipe | Where to read it |
| --- | --- |
| Page pieces and class lists in one ui module | [SoundAndPicture ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/frontend/src/ui.rs) |
| A card with an optional heading and an actions slot | [ApplicationSplitter sales components/ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/ui.rs) |
| Page header, form alert, badges, loading, empty and error states | [WorkSite components/ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/ui.rs) |
| Markup passed as a prop | [WorkSite tour.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/tour.rs) |
| Icons as inline SVG | [WorkSite icons.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/icons.rs) and [ApplicationSplitter home icons.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/home/src/components/icons.rs) |
| The logo as inline SVG | [WorkSite logo.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/logo.rs) |
| The signed-in frame: sidebar and tab bar | [WorkSite app_shell.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/layouts/app_shell.rs) |
| The public frame with a phone menu | [WorkSite public.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/layouts/public.rs) |
| A console frame, a skip link, a fixed dark theme | [ApplicationSplitter admin layout.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/layout.rs) |
| Notices in a live region | [WorkSite toaster.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/toaster.rs) |
| A one-line notice and an on/off switch | [ApplicationSplitter admin components/ui.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/components/ui.rs) |
| A modal and a confirmation dialog | [WorkSite modal.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/modal.rs) |
| Fields tied to label, hint and error; selects, check boxes, a color picker | [WorkSite form.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/form.rs) |
| A form checked on submit | [ApplicationSplitter sales new_quote.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/new_quote.rs) |
| The backend's messages under the fields; a change-password form; settings sections | [WorkSite account.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/account.rs) |
| Radio choices and a "saved" notice that clears itself | [ApplicationSplitter admin settings.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/settings.rs) |
| A segmented control | [WorkSite reports.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/reports.rs) |
| One form for new and edit; dialogs from one enum; archive instead | [WorkSite clients.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/clients.rs) |
| One form inline and in a dialog; options grouped with optgroup | [WorkSite entry_form.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/entry_form.rs) |
| Sign-in and register in one shared card | [WorkSite auth_frame.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/auth_frame.rs) |
| A date-range filter and a pager | [WorkSite filters.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/filters.rs) |
| Filters that narrow each other; cards on phones and a table on wider screens | [WorkSite time.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/time.rs) |
| Shared row actions; an empty list that points at its prerequisite | [WorkSite projects.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/projects.rs) |
| A dashboard and a trend without dividing by zero | [WorkSite dashboard.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/dashboard.rs) |
| Charts with SVG attributes | [WorkSite charts.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/components/charts.rs) |
| Charts with stepped classes, and a meter | [ApplicationSplitter sales charts.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/charts.rs) |
| Formatting in pure functions | [WorkSite format.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/format.rs) |
| A spoken form for a ticking value | [WorkSite timer.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/timer.rs) |
| Data values mapped to whole class names | [WorkSite colors.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/util/colors.rs) |
| The application's own typeface | [WorkSite tailwind.css](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/tailwind.css) and [main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/main.rs) |
| Wide tables inside their card | [ApplicationSplitter sales overview.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/overview.rs) |
| The rest, including every pattern | [BLUEPRINTS-ComponentsAndForms.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ComponentsAndForms.md), [BLUEPRINTS-ListsFiltersAndDashboards.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ListsFiltersAndDashboards.md), [BLUEPRINTS-StylingAndTheming.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-StylingAndTheming.md) |

## Checklist

- [ ] The application's components and class lists live in a `components` or `ui` module, every class list written out in full
- [ ] Every layout starts with a skip link and renders the page in a `main` with an id and `tabindex: "-1"`
- [ ] Every section that loads data renders loading, empty and error states, the error with a retry
- [ ] Notices render once, outside the router, in a polite live region; errors take `role="alert"`
- [ ] Modals close on Escape, the backdrop and a close button, lock the page's scrolling while mounted, and are labeled by their title
- [ ] Every field has a label tied with `for`, and `aria-invalid` and `aria-describedby` that follow its error and hint
- [ ] Forms are `novalidate`, check locally on submit, send only checked values, and put the backend's messages back with `field` and `form_message`
- [ ] Edit forms are keyed by the item's id; one enum signal decides which dialog is open
- [ ] Icon buttons carry an `aria-label` that names the item; nothing is shown by color alone
- [ ] Every movement class has a `motion-reduce:` counterpart
- [ ] `tailwind.css` imports Tailwind and names the Rust sources (and any shared crate) with `@source`; `main.rs` names `/assets/generated/tailwind.css`
- [ ] No `style` attribute, no `<style>` element, and no stylesheet or font from another site
- [ ] Tailwind is not installed on the build machine, and `Dioxus.toml` carries no Tailwind setting
- [ ] The application's fonts sit in a folder asset with their license files beside them, named by an absolute `url()`, and are recorded in the application's notices

---

**Where to go next**

- [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) - the next chapter: the backend behind the API these screens call
- [Styling add-in](add-ins/Styling.md) - the packaged Tailwind program, how the build runs it, and its options
- [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) - the routes, signals and resources these components sit in
- [Making pages testable](playtest/making-pages-testable.md) - roles, names and test ids that let a browser test drive these screens
