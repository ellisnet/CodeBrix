<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Live updates with SignalR</sub>

# Live updates with SignalR

**By the end of this chapter you will be able to declare a SignalR hub in C#, call it from a Rust page through the client the build generates for it, push messages from the server to everyone, to one user's tabs, to one sign-in session or to a group, stream progress to a page and cancel it, handle every failure a hub call can have, test both ends, and keep live updates working when the backend runs as several instances.** SignalR is a first-class part of CodeBrix.WebPlatform: the backend's hubs are ordinary ASP.NET Core SignalR hubs, and the browser side is the platform's own SignalR client, written in Rust and compiled to WebAssembly, with no JavaScript.

Most samples in this chapter come from the [WorkSite](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/WorkSite) and [ApplicationSplitter](https://github.com/ellisnet/CodeBrix.WebPlatform/tree/main/samples/ApplicationSplitter) sample applications of the CodeBrix.WebPlatform repository, or from the two blueprint files that cover live updates in depth: [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md) and [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md). Where a sample is a pattern - a technique no application in the repository contains - the text says so.

## What the platform gives you

A hub is declared once, in C#, and both ends are built from that declaration. You write the hub class and an interface listing the messages it sends; the build program's mapper reads them and writes a typed Rust type for each hub into the frontend's `src/generated/hubs.rs`. A page then holds a share of the hub's connection, calls its methods as `async fn`s and follows its messages with handlers or hooks.

The repository's README.md describes the browser side as "a SignalR client for the browser (the JSON hub protocol over WebSockets, no JavaScript): one shared connection per hub with keep-alive and reconnection, sign-in that renews an expired session through the same refresh as the REST calls, streams that cancel when dropped, handlers that run inside the Dioxus runtime so they may update any signal, and a fake hub for plain `cargo test`".

```mermaid
flowchart LR
  I[Client interface: the messages] --> M[The build program's mapper]
  H[Hub class: the callable methods] --> M
  M --> G[hubs.rs: one Rust type per hub]
  G --> P[Pages: use_hub, calls, on_ and use_ hooks]
  S[Background services and notifiers] --> C[IHubContext]
  C --> H
  P <--> W[One WebSocket per hub path]
  W <--> H
```

| You write (backend) | The build writes (frontend) | You write (frontend) |
|---|---|---|
| `I<Name>Client`: one `Task` method per message | A `HubDescriptor` static per hub | A component that calls `use_hub()` |
| `<Name>Hub : Hub<I<Name>Client>` with `[WireHub]` | One `async fn` per hub method | Handlers for the messages it cares about |
| `MapHub<T>` at the path `[WireHub]` declares | `on_<message>` and `use_<message>()` per message | What the page does with a failure |
| Senders over `IHubContext<THub, TClient>` | A `HubStream<T>` function per streaming method | Native tests against the fake hub |

## The smallest hub that runs

The WorkSite sample shows the world clocks on its public pages: a hub that answers once when asked and pushes a message every second. It is the shape every other hub in this chapter elaborates.

### The client interface: what the hub sends

Every message a hub sends is a method on an interface. The interface below declares one message, `Tick`, whose argument is a contract class; it lives in the application's wire library, beside the other contract classes, from [`IClockClient.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Hubs/IClockClient.cs):

```csharp
/// <summary>What the world-clock hub sends.</summary>
[WireRequired]
public interface IClockClient
{
    /// <summary>Sent to everyone once a second.</summary>
    /// <param name="tick">The local time in each city.</param>
    /// <returns>A task that completes when the message is sent.</returns>
    Task Tick(ClockTick tick);
}
```

Each method returns `Task` and is one message; `[WireRequired]` says its arguments are never null. A message that expects an answer from the frontend (`Task<T>`) is not supported.

### The hub class: what a page can call

The hub derives from `Hub<IClockClient>`. `[WireHub]` declares the path the frontend connects to, `[AllowAnonymous]` opens it to visitors who are not signed in, and every public method is callable from the page. From [`ClockHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ClockHub.cs):

```csharp
/// <summary>
/// The world clocks on the public pages: the local time in Paris, New York and Los Angeles, sent
/// to everyone once a second by <see cref="ClockTicker"/>. Open to visitors who are not signed in.
/// </summary>
[WireHub("/api/hubs/clock")]
[AllowAnonymous]
[WireRequired]
public sealed class ClockHub : Hub<IClockClient>
{
    private readonly TimeProvider _time;

    /// <summary>Creates the hub.</summary>
    /// <param name="time">The clock.</param>
    public ClockHub(TimeProvider time)
    {
        _time = time;
    }

    /// <summary>The clocks right now, so a page can show them before the next tick arrives.</summary>
    /// <returns>The local time in each city.</returns>
    public ClockTick Now() => WorldClock.At(_time.GetUtcNow());
}
```

Notice the division of labor: the method `Now` gives a page a value at once, and the message `Tick` keeps it current. `[WireRequired]` on the hub says its return values are never null.

### Map the hub at the path it declares

The backend maps the hub at exactly the path the frontend will connect to, reading it back from the attribute so it is written once. From [`WorkSiteHubs.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/WorkSiteHubs.cs):

```csharp
    /// <summary>
    /// Maps every hub at the path its <c>[WireHub]</c> attribute declares, which is the path the
    /// generated frontend code connects to.
    /// </summary>
    /// <param name="app">The application.</param>
    /// <returns>The same application.</returns>
    public static WebApplication MapWorkSiteHubs(this WebApplication app)
    {
        app.MapHub<ClockHub>(WireHubAttribute.GetPath(typeof(ClockHub)));
```

`WireHubAttribute.GetPath` throws at start-up when the attribute is missing or the path does not start with `/`, so a hub that is mapped wrongly never reaches a browser.

### Push the message from a hosted service

Something has to send `Tick`. A `BackgroundService` takes the hub's context and the clock, and loops on a timer. From [`ClockTicker.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ClockTicker.cs):

```csharp
/// <summary>Sends the world clocks to every connection of <see cref="ClockHub"/> once a second.</summary>
public sealed class ClockTicker : BackgroundService
{
    private readonly IHubContext<ClockHub, IClockClient> _hub;
    private readonly TimeProvider _time;

    /// <summary>Creates the ticker.</summary>
    /// <param name="hub">The hub's connections.</param>
    /// <param name="time">The clock.</param>
    public ClockTicker(IHubContext<ClockHub, IClockClient> hub, TimeProvider time)
    {
        _hub = hub;
        _time = time;
    }

    /// <inheritdoc />
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1), _time);
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            await _hub.Clients.All.Tick(WorldClock.At(_time.GetUtcNow()));
        }
    }
}
```

The typed context means `Clients.All.Tick(...)` is checked by the compiler. `WaitForNextTickAsync(stoppingToken)` ends the loop when the host stops.

### What the generator writes

You never write the Rust side of a hub. The build program writes one type per hub; the block below is adapted from WorkSite's generated `hubs.rs`, abridged, as shown in [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md):

```rust
/// Where `WorkSite.Api.Hubs.ClockHub` is served, and who may connect (open to everyone).
pub static CLOCK_HUB: HubDescriptor = HubDescriptor {
    name: "ClockHub",
    path: "/api/hubs/clock",
    requires_sign_in: false,
};

fn decode_clock_hub_tick(args: &[Value]) -> Option<ClockTick> {
    arg::<ClockTick>(args, 0)
}
// ...
/// `WorkSite.Api.Hubs.ClockHub` (open to everyone). Cloning is cheap: every clone shares the one connection.
#[derive(Clone)]
pub struct ClockHub {
    connection: HubConnection,
}

impl ClockHub {
    /// Takes a share of the hub's connection, opening it when this is the first. The connection
    /// closes when the last share is dropped. Inside a component, prefer [`ClockHub::use_hub`].
    pub fn connect() -> Self {
        ClockHub { connection: signalr::connect(&CLOCK_HUB) }
    }

    /// A hook: holds the hub's connection for as long as the calling component is mounted.
    pub fn use_hub() -> Self {
        ClockHub { connection: signalr::use_hub(&CLOCK_HUB) }
    // ...
    /// Calls `Now` and waits for its answer.
    pub async fn now(&self) -> Result<ClockTick, HubError> {
        self.connection.invoke("Now", Vec::new()).await
    }

    /// Runs `handler` each time the hub sends `Tick`, until the returned subscription is dropped.
    pub fn on_tick(&self, handler: impl Fn(ClockTick) + 'static) -> Subscription {
        self.connection.on("Tick", move |args| {
            if let Some(message) = decode_clock_hub_tick(args) {
                handler(message);
            }
        })
    }

    /// A hook: the most recent `Tick` message, or `None` before the first arrives. It
    /// holds the hub's connection for as long as the calling component is mounted.
    pub fn use_tick() -> ReadSignal<Option<ClockTick>> {
        signalr::use_hub_message(&CLOCK_HUB, "Tick", decode_clock_hub_tick)
    }
}
```

Read it as a list of what you may call: `use_hub()` inside a component, `connect()` elsewhere, `now()` for the method, and `on_tick` or `use_tick()` for the message. The path and the sign-in requirement come from the attributes; nobody writes them twice.

### The page

The component takes a share of the hub, reads the latest tick, and asks for the time once so the clocks are not empty for the first second. From [`clocks.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/clocks.rs):

```rust
/// A band of three digital clocks. Holds the clock hub's connection while it is mounted.
#[component]
pub fn WorldClocks() -> Element {
    let hub = ClockHub::use_hub();
    let tick = ClockHub::use_tick();
    let mut first = use_signal(|| None::<ClockTick>);
    // The first tick can be up to a second away; ask for the time straight away.
    use_future(move || {
        let hub = hub.clone();
        async move {
            if let Ok(now) = hub.now().await {
                first.set(Some(now));
            }
        }
    });
    let latest = tick().or_else(|| first());
```

The page shows the tick if there is one, else the first answer. Because `WorldClocks` sits in the public layout, the clock hub is connected for as long as any public page is shown and closes when the user moves into the signed-in part of the site.

## The rules of declaring a hub

The AGENT-README of the core package states the rules in its DECLARING A HUB section, and the blueprints add the ones the samples learned. Keep them all; each one prevents a failure that is hard to diagnose later.

| Rule | Why |
|---|---|
| Derive from `Hub<TClient>`; `TClient` is an interface | The mapper can only describe typed hubs; `Clients.All.SendAsync("name", ...)` is a string at run time and invisible to it |
| Each interface method returns `Task` and is one message | A message that expects an answer from the frontend (`Task<T>`) is not supported |
| A hub with nothing to send still has a client interface | It may be empty; an empty interface needs no `[WireRequired]` |
| Every public method of the hub class is callable | Except overrides (`OnConnectedAsync`, ...) and `[WireIgnore]` methods |
| No overloads | SignalR does not allow them |
| Names travel as spelled in .NET | `Now`, `Tick`, `JoinAsync`; the generated Rust names are snake case |
| A method returning `IAsyncEnumerable<T>` or `ChannelReader<T>` is a stream | A `CancellationToken` parameter is skipped by the mapper |
| `[Authorize]` / `[AllowAnonymous]` on the hub class only | On a hub method they are a problem |
| Map every hub below `/api/hubs` | The cookie scope and the Origin check both depend on it |

A message class whose members are all value types needs no attribute. A message that carries reference types takes `[WireRequired]` so the generated Rust model has plain, non-optional fields.

### Serve every hub below /api/hubs

Two protections meet at that path. A browser sends a cookie only to the paths the cookie is scoped to; the session cookie is scoped to `/api`, so a hub served anywhere else would never see who is signed in. And because a browser does not apply the same-origin policy to WebSockets and sends cookies with the handshake, the Backend package checks the `Origin` header of every request below `/api/hubs` (`PlatformBackendPaths.Hubs`) - for the public hubs too. A request whose Origin is not the site's own gets 403 `forbidden_origin`.

The negotiate call that opens a connection is a POST under `/api`, so it needs the request marker header (`X-Requested-With`) like any other request that changes state; the frontend's one set-up call makes the SignalR client send it.

> [!IMPORTANT]
> A page served by the `dx serve` dev server is another origin. List that origin in `PlatformBackendOptions.AdditionalHubOrigins`, normally only in Development (ApplicationSplitter's `Program.cs` does). Never switch `RequireHubOrigin` off instead.

### Register SignalR and everything the hubs share in one call

A backend with several hubs keeps their registration in one extension method, so the services method stays a list. WorkSite's registers SignalR, the clock, the user id provider, one singleton per piece of shared hub state and per notifier, and one hosted service per hub that pushes on its own. From [`WorkSiteHubs.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/WorkSiteHubs.cs):

```csharp
/// <summary>Registers and maps the SignalR hubs.</summary>
public static class WorkSiteHubs
{
    /// <summary>
    /// Adds SignalR, the hubs' shared state and the background tasks that feed them, and the application's
    /// clock.
    /// </summary>
    /// <param name="services">The service collection.</param>
    /// <returns>The same collection.</returns>
    public static IServiceCollection AddWorkSiteHubs(this IServiceCollection services)
    {
        services.AddSignalR();
        // The one clock the hubs, the controllers and the demo seed read "now" from; the tests put a known one in its place.
        services.TryAddSingleton(TimeProvider.System);
        services.AddSingleton<IUserIdProvider, HubUserIdProvider>();
        services.AddSingleton<ActivityFeed>();
        services.AddSingleton<RunningTimers>();
        services.AddSingleton<ChangeNotifier>();
        services.AddSingleton<ProjectFeedGroups>();
        services.AddSingleton<SessionConnections>();
        services.AddSingleton<SessionNotifier>();
        services.AddHostedService<ClockTicker>();
        services.AddHostedService<ActivityTicker>();
        services.AddHostedService<TimerTicker>();
        services.AddHostedService<NotificationTicker>();
        services.AddHostedService<ProjectFeedTicker>();
        return services;
    }
```

The mapping half of the same class maps every hub, after the controllers in the pipeline:

```csharp
    public static WebApplication MapWorkSiteHubs(this WebApplication app)
    {
        app.MapHub<ClockHub>(WireHubAttribute.GetPath(typeof(ClockHub)));
        app.MapHub<ActivityHub>(WireHubAttribute.GetPath(typeof(ActivityHub)));
        app.MapHub<EstimatorHub>(WireHubAttribute.GetPath(typeof(EstimatorHub)));
        app.MapHub<TimerHub>(WireHubAttribute.GetPath(typeof(TimerHub)));
        app.MapHub<ChangesHub>(WireHubAttribute.GetPath(typeof(ChangesHub)));
        app.MapHub<NotificationsHub>(WireHubAttribute.GetPath(typeof(NotificationsHub)));
        app.MapHub<ReportProgressHub>(WireHubAttribute.GetPath(typeof(ReportProgressHub)));
        app.MapHub<ProjectFeedHub>(WireHubAttribute.GetPath(typeof(ProjectFeedHub)));
        app.MapHub<SessionHub>(WireHubAttribute.GetPath(typeof(SessionHub)));
        return app;
    }
```

Two things to notice. The shared state is in memory: timers, feed listeners and activity figures are lost when the backend restarts, which the sample accepts. And the notifiers (`ChangeNotifier`, `SessionNotifier`) are singletons over `IHubContext<THub, TClient>`, so a REST controller can send hub messages without being a hub.

> [!TIP]
> Register `TimeProvider.System` with `TryAddSingleton` and have every hub and sender take a `TimeProvider` for "now", for `PeriodicTimer` and for `Task.Delay`. A test host that registers its own clock first keeps it: WorkSite's test factory puts a clock in its place that starts at a known instant and runs at the wall clock's pace, so the server's date is known in every test while tickers still see time pass.

## The generated hub client

Every hub gets one Rust type in `src/generated/hubs.rs`, and every type offers the same members. The core AGENT-README lists them under WHAT THE GENERATED HUB TYPE OFFERS.

| Member | What it is |
|---|---|
| `XHub::use_hub()` | A hook: a share of the hub's one connection for as long as the component is mounted |
| `XHub::connect()` | A share outside a component (a test, a service object) |
| `connection()` | The shared `HubConnection` underneath |
| `state()` / `use_state()` | The `ConnectionState`; the hook is a `ReadSignal` that re-renders |
| One `async fn` per hub method | Answers `Result<T, HubError>`; a method returning `Task` answers `Result<(), HubError>` |
| One plain `fn` per streaming method | Returns a `HubStream<T>` |
| `on_<message>(handler)` | Runs the handler for every message until the returned `Subscription` is dropped |
| `use_<message>()` | A hook: the latest message as `ReadSignal<Option<T>>`, starting with the last one the shared connection has seen |
| A static per hub (`CLOCK_HUB`) | The `HubDescriptor { name, path, requires_sign_in }` |

Method arguments become typed parameters: the C# `Estimate(decimal hours, decimal rate)` becomes `estimate(&self, hours: f64, rate: f64)`, and a `Guid` becomes `&str`. A `decimal` is `f64` in the generated Rust by default; where exactness matters, map it to a type of your own (the AGENT-README's THE decimal CAVEAT).

The hooks the generated types are built on are in `codebrix_webplatform::signalr`, and you can call them directly:

| Hook | Use |
|---|---|
| `use_hub(&HUB) -> HubConnection` | Hold a connection while mounted |
| `use_connection_state(&connection) -> ReadSignal<ConnectionState>` | The state as a signal |
| `use_hub_message(&HUB, "Method", decode) -> ReadSignal<Option<T>>` | The latest message |
| `use_hub_handler(&HUB, "Method", handler)` | A handler for the component's lifetime |
| `use_subscription(\|\| subscription(s))` | Keep one `Subscription`, an array or a tuple of them while mounted |

All of them register once, on the first render.

## Connecting and reconnecting

### One connection per hub, shared

There is one connection per hub path, shared by everyone who holds a share of it. Every clone of a generated hub type and every `use_hub` is a share; a page that uses a hub the layout already holds adds no second WebSocket.

The first share opens the connection. The AGENT-README's CONNECTING paragraph gives the behavior, which is fixed:

- It negotiates at the page's own origin plus the hub's path, so the browser sends the session cookie, then opens the socket.
- It pings when it has sent nothing for 15 seconds, and counts the connection as lost when the server has been silent for 30 seconds.
- It reconnects with backoff: at once, then after 2 s, 10 s and 30 s, then every 30 s - and at once when the tab becomes visible again or the network comes back.
- The connection closes about 2 seconds after the last share is dropped.

The client also guards the session cookies. ASP.NET Core binds a hub's connection token to the user who negotiated it, so an attempt to connect never negotiates while a request that changes the cookies (sign-in, sign-out, a refresh sent through `api::client`) is in flight; it waits for it, and negotiates again when one finishes meanwhile. When the negotiate for a hub that needs sign-in answers 401, the session is renewed once through the same shared refresh the REST client uses.

> [!NOTE]
> Handlers run inside the application's Dioxus runtime, at the root scope. A message handler may read and write any signal, global signals included, with no wrapper of your own. Register handlers while rendering (in a hook) or from a Dioxus task; a task spawned inside a handler belongs to the root scope, not to the component that registered it.

### Hold the signed-in hubs in the frame

Several hubs matter on every signed-in page: data changes, notifications, the end of a session, a running timer. They should connect when the user signs in, stay connected across pages, and close on sign-out. WorkSite does this with one hook called by the signed-in frame component. From [`app_hubs.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/app_hubs.rs):

```rust
//! The hubs the signed-in app holds while its shell is mounted: changes (reload what changed
//! elsewhere), notifications (toasts), the session (sign out at once when the session ends
//! elsewhere) and the timer (see `timer`); plus the small connection indicator in the shell.

use codebrix_webplatform::signalr::{use_subscription, ConnectionState, Subscription};
use dioxus::prelude::*;

use crate::api::models::{Notification, SessionEnded, SessionEndReason};
use crate::generated::hubs::{ChangesHub, NotificationsHub, SessionHub};
use crate::live::notifications::toast_for;
use crate::live::{changes, timer};
use crate::state::{session, toast};

/// A hook for the app shell: connects the app-wide hubs for as long as the shell is mounted and
/// acts on what they send. Returns the changes hub, whose state the connection indicator shows.
pub fn use_app_hubs() -> ChangesHub {
    let changes_hub = ChangesHub::use_hub();
    let notifications = NotificationsHub::use_hub();
    let session_hub = SessionHub::use_hub();
    use_subscription(|| changes::follow(&changes_hub, changes::note));
    use_subscription(|| {
        notifications.on_notify(|notification: Notification| {
            let (kind, message) = toast_for(notification);
            toast::show(kind, message);
        })
    });
    use_subscription(|| follow_session(&session_hub, session::ended_elsewhere));
    timer::use_timer_provider();
    changes_hub
}

/// Passes the reason of every `Ended` message to `on_ended` until the subscription is dropped.
pub fn follow_session(hub: &SessionHub, on_ended: impl Fn(SessionEndReason) + 'static) -> Subscription {
    hub.on_ended(move |ended: SessionEnded| on_ended(ended.reason))
}
```

The frame that calls it is mounted only while someone is signed in. From [`app_shell.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/layouts/app_shell.rs):

```rust
/// The frame itself, mounted only while someone is signed in, so the hubs it holds connect only
/// then.
#[component]
fn SignedInShell(user: UserResponse) -> Element {
    let route = use_route::<Route>();
    let changes = use_app_hubs();
    let live = changes.use_state();
```

The frame is split into `AppShell`, which decides, and `SignedInShell`, which holds the hubs, precisely so that the hubs that need sign-in never connect for nobody.

### Tell the client when the session starts and ends

Any application with `[Authorize]` hubs tells the SignalR client when its own session state changes. `signalr::session_ended()` closes every hub that needs sign-in and keeps it closed (its calls fail with `Unauthorized`); `signalr::session_started()` reconnects those that still have shares. WorkSite calls them where it replaces the session. From [`session.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/state/session.rs):

```rust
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
```

Calling `session_ended()` as soon as the user asks to sign out, before the sign-out request is answered, is fine: a hub that connects meanwhile waits for that request. The ControlGallery sample of the PlayTest repository does exactly that, from [`state.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/state.rs):

```rust
                        onclick: move |_| {
                            codebrix_webplatform::signalr::session_ended();
                            spawn(async move {
                                let _ = auth::sign_out_user().await;
                                *SIGNED_IN.write() = None;
                                note(log, "Signed out");
                            });
```

### Show the connection's state

Users should know whether changes from other tabs are reaching the page, without being alarmed. WorkSite maps the platform's `ConnectionState` to words and a dot class in a pure function, tested natively; its `ConnectionIndicator` component renders the result as a `role: "status"` line with `aria-live: "polite"` and hidden lead-in text for screen readers. From [`app_hubs.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/app_hubs.rs):

```rust
/// The words and the dot colour of the connection indicator.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct LiveStatus {
    pub label: &'static str,
    pub dot: &'static str,
}

pub fn live_status(state: ConnectionState) -> LiveStatus {
    match state {
        ConnectionState::Connected => LiveStatus { label: "Live", dot: "bg-emerald-500" },
        ConnectionState::Connecting => LiveStatus { label: "Connecting\u{2026}", dot: "bg-amber-400 animate-pulse" },
        ConnectionState::Reconnecting => LiveStatus { label: "Reconnecting\u{2026}", dot: "bg-amber-400 animate-pulse" },
        ConnectionState::Disconnected => LiveStatus { label: "Offline", dot: "bg-slate-400" },
    }
}

```

The four states are `Disconnected`, `Connecting`, `Connected` and `Reconnecting`. Each class name is a complete literal (`"bg-amber-400 animate-pulse"`) so the packaged Tailwind generates it. The ApplicationSplitter sample puts the same idea in a pill in each application's layout ([`clock.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/components/clock.rs)), so it is live on every page while other pieces of a split application download.

### Ask again after a reconnect

A page that keeps state built from messages may have missed some while the connection was down. The connection's `on_reconnected` handler is the signal to ask again. WorkSite's timer provider counts reconnects in a signal and makes that count the only dependency of a resource that asks the hub for the current state. From [`timer.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/timer.rs):

```rust
/// A hook for the app shell: holds the timer hub while the shell is mounted, keeps the timer's
/// state up to date (asking for it on connect and after every reconnect) and offers it to the
/// pages inside.
pub fn use_timer_provider() {
    let hub = TimerHub::use_hub();
    let model = use_signal(TimerModel::default);
    let reconnects = use_signal(|| 0u32);
    use_subscription(|| {
        follow(&hub, move |update| {
            let mut model = model;
            model.write().apply(update);
        })
    });
    use_subscription(|| {
        hub.connection().on_reconnected(move || {
            let mut reconnects = reconnects;
            reconnects += 1;
        })
    });
    let fetch = hub.clone();
    use_resource(move || {
        let _ = reconnects();
        let hub = fetch.clone();
        async move {
            if let Ok(state) = hub.get().await {
                let mut model = model;
                model.write().apply(TimerUpdate::Changed(state));
            }
        }
    });
    use_context_provider(|| TimerControl { hub: hub.clone(), model });
}
```

Notice that `on_reconnected` is on the hub's connection (`hub.connection()`), not on the generated hub type. The last line offers the hub and the model to every component inside the frame through context, so the frame's timer chip and the dashboard's timer panel read the same value without opening subscriptions of their own.

> [!WARNING]
> A handler that captures the generated hub type or a `HubConnection` holds a share of the connection, which then never closes. When a handler must reach an object that owns the hub, capture a `Weak` reference instead, as the project feed below does.

## Every kind of hub member

A hub's members come in a small number of shapes, and each maps to one generated form.

| On the hub (C#) | In the generated type (Rust) | Sample |
|---|---|---|
| `public T Method(args)` or `Task<T>` | `async fn method(args) -> Result<T, HubError>` | `ClockHub.Now`, `EstimatorHub.Estimate` |
| `public Task Method(args)` | `async fn method(args) -> Result<(), HubError>` | `TimerHub.Discard`, `ProjectFeedHub.Join` |
| `[return: WireOptional]` on a method | `-> Result<Option<T>, HubError>` | A pattern |
| `Task Message(T value)` on the client interface | `on_message(Fn(T))`, `use_message() -> ReadSignal<Option<T>>` | `IClockClient.Tick` |
| `Task Message(A a, B b)` | `on_message(Fn(<Hub>MessageArgs))` | A pattern |
| `Task Message()` | `on_message(Fn(()))` | A pattern |
| `IAsyncEnumerable<T>` or `ChannelReader<T>` method | `fn method(args) -> HubStream<T>` | `ReportProgressHub.Generate` |

### A call that answers

A hub method with arguments and a return type answers over the open connection. The estimator on WorkSite's tour page takes a day's hours and a rate and answers the amounts; out-of-range input is refused with a `HubException`, whose message SignalR passes to the client. From [`EstimatorHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/EstimatorHub.cs):

```csharp
/// <summary>
/// The "try it" estimator on the tour page: the visitor's hours and rate come in, the amount goes
/// back. Open to visitors who are not signed in.
/// </summary>
[WireHub("/api/hubs/estimator")]
[AllowAnonymous]
[WireRequired]
public sealed class EstimatorHub : Hub<IEstimatorClient>
{
    /// <summary>The most hours a day has.</summary>
    public const decimal MaxHours = 24m;

    /// <summary>The highest hourly rate WorkSite accepts.</summary>
    public const decimal MaxRate = 10000m;

    /// <summary>Works out what a day's hours are worth.</summary>
    /// <param name="hours">The hours worked in a day: more than 0, at most 24.</param>
    /// <param name="rate">The hourly rate: 0 to 10,000.</param>
    /// <returns>The amounts.</returns>
    /// <exception cref="HubException">The hours or the rate are out of range; the message is fit to show.</exception>
    public Estimate Estimate(decimal hours, decimal rate)
    {
        if (hours <= 0 || hours > MaxHours)
        {
            throw new HubException("Hours must be more than 0 and at most 24.");
        }

        if (rate < 0 || rate > MaxRate)
        {
            throw new HubException("The rate must be between 0 and 10,000.");
        }

        var amount = Math.Round(hours * rate, 2, MidpointRounding.AwayFromZero);
        return new Estimate { Hours = hours, Rate = rate, Amount = amount, WeeklyAmount = amount * 5 };
    }
}
```

The hub sends nothing, so its client interface is empty - a hub always needs one. From [`IEstimatorClient.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Hubs/IEstimatorClient.cs):

```csharp
namespace WorkSite.Core.Hubs;

/// <summary>What the estimator hub sends: nothing. The frontend only calls it.</summary>
public interface IEstimatorClient
{
}
```

The generator turns the arguments into typed parameters (adapted from WorkSite's generated `hubs.rs`, as shown in [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md)):

```rust
    /// Calls `Estimate` and waits for its answer.
    pub async fn estimate(&self, hours: f64, rate: f64) -> Result<Estimate, HubError> {
        self.connection.invoke("Estimate", vec![to_arg(&hours), to_arg(&rate)]).await
    }
```

An invoke waits while the connection is being made, so a page may call a method as soon as it holds the hub. `MidpointRounding.AwayFromZero` is chosen explicitly for money.

### A call that answers nothing

A method that returns `Task` answers `Result<(), HubError>`: the page learns that it worked, or why not. WorkSite's timer hub has three per-user methods - `Start` answers the timer, `Stop` answers the time entry it recorded, `Discard` answers nothing. The generated forms, adapted from WorkSite's `hubs.rs` as shown in [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md):

```rust
    /// Calls `Stop` and waits for its answer.
    pub async fn stop(&self) -> Result<TimeEntry, HubError> {
        self.connection.invoke("Stop", Vec::new()).await
    }

    /// Calls `Discard` and waits for its answer.
    pub async fn discard(&self) -> Result<(), HubError> {
        self.connection.invoke("Discard", Vec::new()).await
    }
```

### An answer that may be null

A hub class marked `[WireRequired]` answers non-null values unless a method says otherwise. `[return: WireOptional]` makes the generated method answer `Option<T>`. This is a pattern from [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md); no sample application contains it:

```csharp
/// <summary>The last person to check in.</summary>
/// <returns>The person, or null when nobody has checked in.</returns>
[return: WireOptional]
public CrewMember LastArrival() => _board.LastArrival;
```

What the generator writes for it:

```rust
/// Calls `LastArrival` and waits for its answer.
pub async fn last_arrival(&self) -> Result<Option<CrewMember>, HubError> {
    self.connection.invoke("LastArrival", Vec::new()).await
}
```

Without the marker the generated type is `CrewMember`, and a null answer fails with `HubError::Decode`. The marker also works on a single parameter: `[WireRequired]` or `[WireOptional]` on the parameter wins over the method's and the class's.

### A message with one argument

The one-argument message is the form every sample application uses. The generated type delivers that argument to `on_<message>` and keeps the latest in `use_<message>()`. Use the hook when the page shows the latest value; use a subscription only when it needs every message - to count them, or keep a list. The ApplicationSplitter sample's Live page does both. From [`live.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/live.rs):

```rust
#[component]
pub fn Live() -> Element {
    let hub = ClockHub::use_hub();
    let state = hub.use_state();
    let tick = ClockHub::use_tick();
    let received = use_signal(|| 0u64);
    let recent = use_signal(Vec::<ServerClock>::new);
    let mut answer = use_signal(|| None::<String>);

    // Every Tick while this page is open: count it and keep the last six.
    let listener = hub.clone();
    use_subscription(move || {
        listener.on_tick(move |clock| {
            // A signal is Copy: a local copy may be written from this `Fn` handler.
            let (mut received, mut recent) = (received, recent);
            received += 1;
            let mut list = recent.write();
            list.insert(0, clock);
            list.truncate(6);
        })
    });

    let ask = {
        let hub = hub.clone();
        move |_| {
            let hub = hub.clone();
            async move {
                answer.set(Some(match hub.now().await {
                    Ok(clock) => format!("The server answered {} UTC.", clock.utc_time),
                    Err(e) => e.message(),
                }));
            }
        }
    };
```

The handler is an `Fn`, so it writes through local copies of the signals; signals are `Copy`. The subscription lives exactly as long as the component.

### Messages with several arguments, or with none

A message that is naturally two values (who arrived, and the headcount now), or a bare signal (the board was cleared), does not need a wrapper class. The client interface's method takes the arguments as they are; the generator writes a `<Hub><Message>Args` struct for several arguments and hands `()` for none. This is a pattern from [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md):

```csharp
/// <summary>What the site board hub sends.</summary>
[WireRequired]
public interface ISiteBoardClient
{
    /// <summary>Someone checked in on site (sent to everyone but the caller).</summary>
    /// <param name="name">Who arrived.</param>
    /// <param name="headcount">How many people are on site now.</param>
    /// <returns>A task that completes when sent.</returns>
    Task CheckedIn(string name, int headcount);

    /// <summary>The board was cleared at the end of the day (sent to everyone).</summary>
    /// <returns>A task that completes when sent.</returns>
    Task BoardCleared();
}
```

The hub's methods send them. `Clients.Others` reaches every connection but the caller's, who has the method's answer instead; `Clients.All` reaches the caller too:

```csharp
public async Task<int> CheckIn(string name)
{
    var text = (name ?? string.Empty).Trim();
    if (text.Length == 0 || text.Length > 80)
    {
        throw new HubException("Enter the name of the person arriving (at most 80 characters).");
    }

    var headcount = _board.CheckIn(new CrewMember { Name = text, ArrivedAt = _time.GetUtcNow() });
    await Clients.Others.CheckedIn(text, headcount);
    return headcount;
}

// ...

public async Task Clear()
{
    _board.Clear();
    await Clients.All.BoardCleared();
}
```

What the generator writes in `hubs.rs`:

```rust
/// The arguments of the `CheckedIn` message of `SiteBoardHub`.
#[derive(Clone, Debug, PartialEq)]
pub struct SiteBoardHubCheckedInArgs {
    pub name: String,
    pub headcount: i32,
}
// ...
    pub fn on_checked_in(&self, handler: impl Fn(SiteBoardHubCheckedInArgs) + 'static) -> Subscription {
    // ...
    pub fn on_board_cleared(&self, handler: impl Fn(()) + 'static) -> Subscription {
```

The page keeps its decisions in a plain type and registers both handlers while mounted; `use_subscription` accepts a tuple of subscriptions:

```rust
impl Board {
    /// Someone else checked in.
    pub fn checked_in(&mut self, message: SiteBoardHubCheckedInArgs) {
        self.arrivals.push(message.name);
        self.headcount = message.headcount;
    }

    /// The board was cleared.
    pub fn cleared(&mut self) {
        *self = Board::default();
    }
}

/// The board, kept up to date while the component is mounted.
#[component]
pub fn SiteBoardPanel() -> Element {
    let hub = SiteBoardHub::use_hub();
    let board = use_signal(Board::default);
    use_subscription(|| {
        (
            hub.on_checked_in(move |message| {
                let mut board = board;
                board.write().checked_in(message);
            }),
            hub.on_board_cleared(move |()| {
                let mut board = board;
                board.write().cleared();
            }),
        )
    });
    let board = board.read();
    rsx! {
        section { "aria-label": "Site board",
            p { "On site: {board.headcount}" }
            ul { for name in board.arrivals.iter() { li { "{name}" } } }
        }
    }
}
```

The caller of `CheckIn` does not get its own `CheckedIn`; a page that wants every arrival in one list adds its own from the method's answer. `use_board_cleared()` is a `ReadSignal<Option<()>>`: it says only that a clear has happened, not how many. Arguments are decoded by position, and a message whose arguments do not decode is dropped, not delivered.

### Messages the server sends on its own

Most messages are not answers to anything: the server has something to say. The sender is a hosted service that takes `IHubContext<THub, TClient>`. Three timing shapes cover what the samples need.

**On a fixed beat.** The clock ticker above. ApplicationSplitter's version ([`ClockTicker.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Hubs/ClockTicker.cs)) keeps its message factory a public static method, `Read(now, tick)`, so the hub's own `Now` method builds the same message.

**At irregular intervals, from shared state the hub can also read.** A singleton holds WorkSite's home-page activity figures behind a lock and offers a snapshot (`Current`) and a step (`Advance`); the hub's method answers the snapshot, and a hosted service waits a random interval, advances the figures and sends them. From [`ActivityTicker.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ActivityTicker.cs) and [`ActivityHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ActivityHub.cs):

```csharp
    /// <inheritdoc />
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await Task.Delay(TimeSpan.FromMilliseconds(Random.Shared.Next(1500, 5000)), _time, stoppingToken);
            await _hub.Clients.All.Stats(_feed.Advance());
        }
    }
```

```csharp
    /// <summary>The figures right now, so a page can show them before the next change arrives.</summary>
    /// <returns>The current figures.</returns>
    public ActivityStats Current() => _feed.Current;
```

**To every signed-in connection.** An empty `[Authorize]` hub, sent to through `Clients.All`: since only signed-in connections can connect, `All` is every signed-in connection. From [`NotificationsHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/NotificationsHub.cs):

```csharp
/// <summary>
/// Reminders for the signed-in user, shown as toasts. They are made up and sent at irregular
/// intervals by <see cref="NotificationTicker"/>; the frontend calls nothing here. Needs sign-in.
/// </summary>
[WireHub("/api/hubs/notifications")]
[Authorize]
public sealed class NotificationsHub : Hub<INotificationsClient>
{
}
```

The page side turns each notification into a toast with a pure mapping from the generated enum to the application's own toast kind ([`notifications.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/notifications.rs)); the handler is the one registered in `use_app_hubs` above. Each notification carries its own id even when its text repeats.

### Streams from the hub to the page

Long server work can report its progress item by item. A hub method returning `IAsyncEnumerable<T>` with a `CancellationToken` parameter is a stream. Check the arguments in the public method, before the stream starts, so a refusal comes back as a `HubException`; produce the items in a private async iterator whose token is marked `[EnumeratorCancellation]`. From [`ReportProgressHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ReportProgressHub.cs):

```csharp
/// <summary>
/// Report generation progress: the frontend asks for a report and reads a stream of progress
/// steps over a few seconds. The work is made up; cancelling the stream stops it. Needs sign-in.
/// </summary>
[WireHub("/api/hubs/report-progress")]
[Authorize]
[WireRequired]
public sealed class ReportProgressHub : Hub<IReportProgressClient>
{
    private static readonly string[] Stages =
    [
        "Collecting time entries", "Collecting time entries", "Grouping by client", "Grouping by project",
        "Adding up hours", "Adding up amounts", "Checking totals", "Laying out the pages", "Writing the file", "Done",
    ];

    private readonly TimeProvider _time;

    /// <summary>Creates the hub.</summary>
    /// <param name="time">The clock.</param>
    public ReportProgressHub(TimeProvider time)
    {
        _time = time;
    }

    /// <summary>Generates a report for a date range, streaming its progress.</summary>
    /// <param name="from">The first day of the report.</param>
    /// <param name="to">The last day of the report.</param>
    /// <param name="cancellationToken">Cancelled when the frontend drops the stream.</param>
    /// <returns>Ten steps, about 400 ms apart, the last one complete.</returns>
    /// <exception cref="HubException">The range ends before it starts.</exception>
    public IAsyncEnumerable<ReportProgress> Generate(DateOnly from, DateOnly to, CancellationToken cancellationToken)
    {
        if (to < from)
        {
            throw new HubException("The end date must be on or after the start date.");
        }

        return Steps(cancellationToken);
    }

    private async IAsyncEnumerable<ReportProgress> Steps([EnumeratorCancellation] CancellationToken cancellationToken)
    {
        for (var i = 0; i < Stages.Length; i++)
        {
            await Task.Delay(TimeSpan.FromMilliseconds(400), _time, cancellationToken);
            yield return new ReportProgress
            {
                Percent = (i + 1) * 100 / Stages.Length,
                Stage = Stages[i],
                IsComplete = i == Stages.Length - 1,
            };
        }
    }
}
```

The hub sends no messages, so `IReportProgressClient` is an empty interface. The item class lives in the wire library like any message ([`ReportProgress.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Hubs/ReportProgress.cs)): `Percent`, `Stage` and `IsComplete`.

The generated function is a plain `fn`, not an `async fn`, and the mapper skips the `CancellationToken` parameter (adapted from WorkSite's generated `hubs.rs`, as shown in [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md)):

```rust
    /// Calls `Generate` and reads the items it streams back. Dropping the stream cancels it.
    pub fn generate(&self, from: Date, to: Date) -> HubStream<ReportProgress> {
        self.connection.stream("Generate", vec![to_arg(&from), to_arg(&to)])
    }
```

`HubStream<T>` follows three rules from the AGENT-README. Nothing is sent until it is first polled. `stream.next().await` gives `Some(Ok(item))` per item, a failure once as `Some(Err(error))`, then `None` - and a `HubException` thrown before the first item arrives as that failure. Dropping the stream before its end cancels it on the server, which cancels the method's token.

On the page, a plain state type folds each item into the next state, and an async function reads the stream to its end. From [`report_progress.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/report_progress.rs):

```rust
/// Where a report run is.
#[derive(Clone, Debug, PartialEq)]
pub enum ReportRun {
    Idle,
    Running { percent: i32, stage: String },
    Finished,
    Failed(String),
    Cancelled,
}

impl ReportRun {
    /// A run that has just been asked for.
    pub fn started() -> ReportRun {
        ReportRun::Running { percent: 0, stage: "Starting\u{2026}".to_string() }
    }

    /// The run after the stream's next item; `None` is the end of the stream.
    pub fn next(self, item: Option<Result<ReportProgress, HubError>>) -> ReportRun {
        match (self, item) {
            (_, Some(Ok(progress))) if progress.is_complete => ReportRun::Finished,
            (_, Some(Ok(progress))) => ReportRun::Running { percent: progress.percent.clamp(0, 100), stage: progress.stage },
            (_, Some(Err(error))) => ReportRun::Failed(error.message()),
            (ReportRun::Running { .. }, None) => {
                ReportRun::Failed("The server stopped before the report was finished. Try again.".to_string())
            }
            (run, None) => run,
        }
    }

    pub fn is_running(&self) -> bool {
        matches!(self, ReportRun::Running { .. })
    }
}

/// Reads `stream` to its end, passing each new state to `on_update`, and returns the last.
pub async fn follow(mut stream: HubStream<ReportProgress>, mut on_update: impl FnMut(&ReportRun)) -> ReportRun {
    let mut run = ReportRun::started();
    loop {
        run = run.next(stream.next().await);
        on_update(&run);
        if !run.is_running() {
            return run;
        }
    }
}
```

The component spawns the follow and keeps the task. Cancel calls `task.cancel()`, which drops the stream with the task - and dropping the stream tells the server to stop:

```rust
/// The "Generate report" card. `range` is the report's period, or `None` while the filters are
/// not valid. Holds the progress hub's connection while it is mounted.
#[component]
pub fn ReportGenerator(range: Option<(Date, Date)>) -> Element {
    let hub = ReportProgressHub::use_hub();
    let mut run = use_signal(|| ReportRun::Idle);
    let mut task = use_signal(|| None::<Task>);

    let generate = move |_| {
        let Some((from, to)) = range else {
            return;
        };
        if run.peek().is_running() {
            return;
        }
        run.set(ReportRun::started());
        let stream = hub.generate(from, to);
        task.set(Some(spawn(async move {
            follow(stream, |next| run.set(next.clone())).await;
            task.set(None);
        })));
    };
    let cancel = move |_| {
        if let Some(running) = task.take() {
            // Dropping the stream (with the task) tells the server to stop.
            running.cancel();
            run.set(ReportRun::Cancelled);
        }
    };
```

Notice that the state type, not the component, decides what an early end means: a stream that ends while a run is still `Running` becomes a failure with a sentence the user can act on. The page shows the percent in a native `progress` element, styled with Tailwind arbitrary variants for the browser-specific pseudo-elements rather than an inline style.

### Streams written with a ChannelReader

When items come from a loop of their own - a timer, a reader of another stream - a channel between producer and hub is the natural shape. A hub method returning `ChannelReader<T>` is a stream exactly like one returning `IAsyncEnumerable<T>`: the generated function returns `HubStream<T>`, and dropping it cancels the token. This is a pattern from [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md):

```csharp
public ChannelReader<BoardReading> Readings(int count, CancellationToken cancellationToken)
{
    if (count < 1 || count > 20)
    {
        throw new HubException("Ask for 1 to 20 readings.");
    }

    var channel = Channel.CreateBounded<BoardReading>(new BoundedChannelOptions(4) { SingleReader = true, SingleWriter = true });
    _ = WriteReadingsAsync(channel.Writer, count, cancellationToken);
    return channel.Reader;
}

private async Task WriteReadingsAsync(ChannelWriter<BoardReading> writer, int count, CancellationToken cancellationToken)
{
    Exception failure = null;
    try
    {
        for (var i = 1; i <= count; i++)
        {
            if (i > 1)
            {
                await Task.Delay(ReadingInterval, _time, cancellationToken);
            }

            await writer.WriteAsync(new BoardReading { Sequence = i, Headcount = _board.Headcount, At = _time.GetUtcNow() },
                cancellationToken);
        }
    }
    catch (OperationCanceledException)
    {
        //The frontend dropped the stream: stop quietly.
    }
    catch (Exception e)
    {
        failure = e;
    }

    writer.TryComplete(failure);
}
```

The page reads it with the same loop as any stream:

```rust
/// Follows the headcount for `count` readings, handing each to `on_reading`. Dropping the future
/// (the component unmounts) drops the stream, which cancels it on the server.
pub async fn follow_headcount(hub: &SiteBoardHub, count: i32, mut on_reading: impl FnMut(BoardReading)) -> Result<(), HubError> {
    let mut readings = hub.readings(count);
    while let Some(reading) = readings.next().await {
        on_reading(reading?);
    }
    Ok(())
}
```

Complete the channel with the failure, or the stream never ends. A bounded channel makes a slow reader slow the writer down, which is what you want.

### Streams from the page to the hub

Streams run in one direction: from the hub to the page. The core AGENT-README states that a stream FROM the frontend TO the hub is not supported, and neither is a message that expects an answer from the frontend. A page sends data to a hub as the arguments of a call.

### Below the generated type: send, on and last_message

The generated type covers what almost every page needs. For the rest, `connection()` gives the shared `HubConnection`: `send(method, args)` sends without waiting for an answer and fails at once unless connected; `on(method, |args| ..)` registers a handler that gets the raw arguments (read with `arg::<T>(args, index)`); and `last_message(method)` gives the arguments of the latest such message, for a panel that opens late. A pattern from [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md):

```rust
/// Clears the board without waiting for the hub to answer: `send` fails at once unless the
/// connection is up, and never says whether the hub did it (the `BoardCleared` message does).
pub fn clear_without_waiting(hub: &SiteBoardHub) -> Result<(), HubError> {
    hub.connection().send("Clear", Vec::new())
}

/// Runs `handler` with the name of everyone who checks in, read straight from the message's
/// arguments by position.
pub fn on_arrival_name(hub: &SiteBoardHub, handler: impl Fn(String) + 'static) -> Subscription {
    hub.connection().on("CheckedIn", move |args| {
        if let Some(name) = arg::<String>(args, 0) {
            handler(name);
        }
    })
}

/// The most recent `CheckedIn` the connection has seen, read when a panel opens late.
pub fn latest_arrival(hub: &SiteBoardHub) -> Option<(String, i32)> {
    let args = hub.connection().last_message("CheckedIn")?;
    Some((arg::<String>(&args, 0)?, arg::<i32>(&args, 1)?))
}
```

Method names are strings here, so a rename on the backend is not caught by the compiler as it is for the generated methods. Method names match without regard to case; arguments are built with `to_arg(&value)`. A `Subscription` unregisters its handler when dropped; `forget()` keeps it for the life of the connection.

## Calling hub methods from a page

### Call from a form, and show the server's own sentence

A request-and-answer over a live connection follows the shape of a form: check locally that the text fields hold numbers, so nonsense never reaches the server, and let the server check the range and answer out-of-range values with a sentence. From [`estimator.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/estimator.rs):

```rust
/// Reads a number typed by a person (`7.5`, ` 7,5 `), or `None`.
pub fn parse_number(text: &str) -> Option<f64> {
    let value: f64 = text.trim().replace(',', ".").parse().ok()?;
    value.is_finite().then_some(value)
}

/// Checks that both fields hold numbers (the server checks their range) and asks the hub.
/// The error is a sentence fit to show.
pub async fn estimate(hub: &EstimatorHub, hours: &str, rate: &str) -> Result<Estimate, String> {
    let Some(hours) = parse_number(hours) else {
        return Err("Enter the hours as a number, such as 7.5.".to_string());
    };
    let Some(rate) = parse_number(rate) else {
        return Err("Enter the hourly rate as a number, such as 90.".to_string());
    };
    hub.estimate(hours, rate).await.map_err(|error| error.message())
}
```

The `Estimator` component's submit handler prevents the default, returns early while a call is in flight, sets a busy flag and spawns the call; the button shows a spinner and `aria-busy` while it waits. The form carries `novalidate: true`, so the browser's own validation bubbles give way to the server's sentence, shown in an `aria-live` region.

## Errors

### Refuse with a HubException

Throw `HubException` for anything meant for the user, and write its message as a sentence: the generated method's `HubError::message()` is then the exception's own message. Any other exception reaches the client as a generic error, which is what you want for defects. The estimator and timer hubs above refuse this way, and so does every group and stream method in this chapter.

### Every HubError, handled on its own

A generated call answers `Result<T, HubError>`. `message()` (and `Display`) is always a sentence fit to show; `cause()` gives the cause of the last failed connection attempt, for the developer and never part of `message()`.

| Variant | Meaning |
|---|---|
| `NotConnected { cause }` | No live connection and none could be made; `cause` is what went wrong in the last attempt (`None` when none has failed yet) |
| `NotSent { cause }` | The attempt could not even be made (its request could not be built, or the WebSocket could not be opened): a defect of the page or its set-up |
| `Unauthorized` | The hub needs sign-in and the shared session refresh was refused |
| `Network` | The transport failed |
| `Server(text)` | The hub said no; for a `HubException`, its own sentence |
| `Decode` | The answer did not decode into the expected type |
| `Cancelled` | The connection was closed on purpose (the page is going away) |
| `Closed` | The connection dropped before the answer came; the call may or may not have happened |

A page that reacts to each one differently matches them all, as in this pattern from [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md):

```rust
/// A hub failure as the page shows it, and its cause for the developer's log (never shown).
pub fn describe(error: &HubError) -> (String, Option<String>) {
    match error {
        // No connection, and the attempts to make one failed: the cause says why (a refused
        // socket, "negotiate answered 503" while the site is offline).
        HubError::NotConnected { cause } => (error.message(), cause.clone()),
        // The attempt could not even be made: a defect of the page or its set-up.
        HubError::NotSent { cause } => (error.message(), Some(cause.clone())),
        // The session is gone: the page offers to sign in again.
        HubError::Unauthorized => ("Your session has ended. Sign in again to use the site board.".to_string(), None),
        // The hub said no: its HubException's own sentence.
        HubError::Server(_) => (error.message(), None),
        // The connection was closed on purpose (the page is going away): nothing to say.
        HubError::Cancelled => (String::new(), None),
        // The connection dropped before the answer came: the call may or may not have happened.
        HubError::Closed => ("The connection dropped. Check the board before checking in again.".to_string(), None),
        HubError::Network | HubError::Decode => (error.message(), None),
    }
}
```

Match `NotConnected` and `NotSent` with their fields or with `{ .. }`; `Network` and `Decode` are bare.

> [!WARNING]
> A call that fails with `Closed` may have reached the hub. For an action that is not safe to repeat, such as a check-in, say so to the user instead of retrying automatically.

A hub that needs sign-in answers `Unauthorized` only after the shared session refresh was refused. A refresh that merely failed (no answer, a 5xx such as 503 while the site is offline, 408 or 429) leaves the connection retrying with the usual backoff, and its calls fail with `NotConnected` or `NotSent` carrying the refresh's cause - never `Unauthorized`.

## Groups

A SignalR group is a named set of connections the server can send to. Use one when a page subscribes to the feed of a record it shows - and make sure it can only subscribe to its own.

### Join and leave with an ownership check

WorkSite's project feed hub looks the project up with the caller's user id and refuses with a `HubException` when it is not theirs, then adds the connection to the project's group and records it in a singleton. From [`ProjectFeedHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ProjectFeedHub.cs):

```csharp
    /// <summary>Starts sending this connection a project's activity.</summary>
    /// <param name="projectId">One of the user's projects.</param>
    /// <returns>A task that completes when the connection has joined.</returns>
    /// <exception cref="HubException">The project is not the user's.</exception>
    public async Task Join(Guid projectId)
    {
        var project = await _projects.GetAsync(Context.User.GetUserId(), projectId, Context.ConnectionAborted);
        if (project == null)
        {
            throw new HubException("Choose one of your projects.");
        }

        await Groups.AddToGroupAsync(Context.ConnectionId, ProjectFeedGroups.GroupOf(projectId), Context.ConnectionAborted);
        _groups.Join(Context.ConnectionId, projectId, project.Name);
    }

    /// <summary>Stops sending this connection a project's activity. Does nothing if it had not joined.</summary>
    /// <param name="projectId">The project.</param>
    /// <returns>A task that completes when the connection has left.</returns>
    public async Task Leave(Guid projectId)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, ProjectFeedGroups.GroupOf(projectId), Context.ConnectionAborted);
        _groups.Leave(Context.ConnectionId, projectId);
    }

    /// <inheritdoc />
    public override Task OnDisconnectedAsync(Exception exception)
    {
        _groups.Disconnected(Context.ConnectionId);
        return base.OnDisconnectedAsync(exception);
    }
```

`Context.ConnectionAborted` is the cancellation token for repository work inside a hub method. The generated `join` and `leave` take the project id as `&str` and answer `Result<(), HubError>`.

The singleton exists because SignalR groups cannot tell you which groups have members. Its group-name helper is the one place a group's name is built, used by the hub and the sender alike; its `Listened()` method answers the projects that have at least one listener. From [`ProjectFeedGroups.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ProjectFeedGroups.cs):

```csharp
    /// <summary>The SignalR group of a project's feed.</summary>
    /// <param name="projectId">The project.</param>
    /// <returns>The group name.</returns>
    public static string GroupOf(Guid projectId) => "project:" + projectId.ToString("N");
```

Clean the bookkeeping in `OnDisconnectedAsync`, or a closed tab keeps a feed "listened" forever.

### Send only to the groups that have listeners

The sender asks the bookkeeping which projects have listeners and sends one message to each project's group, doing no work for groups nobody listens to. From [`ProjectFeedTicker.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ProjectFeedTicker.cs):

```csharp
    /// <inheritdoc />
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await Task.Delay(TimeSpan.FromMilliseconds(Random.Shared.Next(3000, 8000)), _time, stoppingToken);
            foreach (var (projectId, projectName) in _groups.Listened())
            {
                await _hub.Clients.Group(ProjectFeedGroups.GroupOf(projectId))
                    .Activity(Invent(projectId, projectName, Random.Shared, _time.GetUtcNow()));
            }
        }
    }
```

### Follow the list on screen, and join again after a reconnect

The server forgets a connection's groups when the connection is lost, so the page must join again after every reconnect. WorkSite's feed object owns the hub and the set of joined ids; `show(ids)` plans the difference with a pure function, records the wanted set first so a second call meanwhile plans from there, leaves what went, joins what is new, and forgets any join that failed. From [`project_feed.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/project_feed.rs):

```rust
/// Which feeds to join and which to leave to go from `joined` to `wanted`.
pub fn plan(joined: &BTreeSet<String>, wanted: &BTreeSet<String>) -> (Vec<String>, Vec<String>) {
    let join = wanted.difference(joined).cloned().collect();
    let leave = joined.difference(wanted).cloned().collect();
    (join, leave)
}
```

```rust
    /// Joins the feeds of `shown` that are not joined yet and leaves the joined ones that are not
    /// shown any more. Returns the first error from a join (that feed counts as not joined).
    pub async fn show(&self, shown: &[String]) -> Result<(), HubError> {
        let wanted: BTreeSet<String> = shown.iter().cloned().collect();
        // Recorded before the calls go out, so that a second `show` meanwhile plans from here.
        let (join, leave) = plan(&self.joined.replace(wanted.clone()), &wanted);
        for id in leave {
            // Leaving a feed that is already gone does no harm, so its outcome does not matter.
            let _ = self.hub.leave(&id).await;
        }
        let mut first_error = None;
        for id in join {
            if let Err(error) = self.hub.join(&id).await {
                self.joined.borrow_mut().remove(&id);
                first_error.get_or_insert(error);
            }
        }
        first_error.map_or(Ok(()), Err)
    }

    /// After a reconnect: the server has forgotten every join, so the next `show` joins them all.
    pub fn forget_joins(&self) {
        self.joined.borrow_mut().clear();
    }
```

The component wires the reconnect through a weak reference, and lets an effect that reads the reconnect counter and the list call `show`:

```rust
    use_subscription(|| {
        // A weak reference: the feed holds the connection, which must not keep itself alive.
        let weak = Rc::downgrade(&feed);
        feed.hub().connection().on_reconnected(move || {
            if let Some(feed) = weak.upgrade() {
                feed.forget_joins();
            }
            let mut reconnects = reconnects;
            reconnects += 1;
        })
    });
    let syncing = feed.clone();
    use_effect(use_reactive!(|project_ids| {
        let _ = reconnects();
        let feed = syncing.clone();
        // Not tied to the effect: a join already sent must finish even if the list changes again.
        spawn(async move {
            let outcome = feed.show(&project_ids).await;
            error.set(outcome.err().map(|e| e.message()));
        });
    }));
```

Notice the two decisions the comments explain: the weak reference keeps the connection from holding itself alive through its own handler, and the task is spawned rather than awaited in the effect, so a join already sent finishes even if the list changes again.

## One user's tabs, and one sign-in session

A user may have several tabs and browsers open. A message about their data must reach all of their connections and no one else's - and some messages are for one sign-in session only.

### Address every connection of one user

SignalR addresses users through an `IUserIdProvider`. WorkSite's returns the access token's user id claim for each connection and formats a `Guid` the same way everywhere, so every sender calls `Clients.User(HubUserIdProvider.IdOf(userId))`. From [`HubUserIdProvider.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/HubUserIdProvider.cs):

```csharp
/// <summary>
/// Tells SignalR which user a connection belongs to (the access token's user id), so that a
/// message can be sent to every connection of one user.
/// </summary>
public sealed class HubUserIdProvider : IUserIdProvider
{
    /// <summary>A user id in the form SignalR addresses users by.</summary>
    /// <param name="userId">The user.</param>
    /// <returns>The id as text.</returns>
    public static string IdOf(Guid userId) => userId.ToString("D");

    /// <inheritdoc />
    public string GetUserId(HubConnectionContext connection)
    {
        ArgumentNullException.ThrowIfNull(connection);
        var userId = AuthClaims.TryGetGuid(connection.User, AuthClaims.UserId);
        return userId.HasValue ? IdOf(userId.Value) : null;
    }
}
```

It is registered once, in `AddWorkSiteHubs`. A connection without a valid user id gets `null`, so it is in no user's set; only `[Authorize]` hubs address users.

### Keep per-user state and tell every tab

A user starts a timer in one tab, and every tab must agree on its state at once. WorkSite's `[Authorize]` timer hub reads the user id from `Context.User`, checks the project, stores the timer in a singleton keyed by user, sends `TimerChanged` to all the user's connections, and also returns the state to the caller. From [`TimerHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/TimerHub.cs):

```csharp
    private Guid UserId => Context.User.GetUserId();

    /// <summary>The signed-in user's timer as it is now.</summary>
    /// <returns>The timer, or "not running".</returns>
    public TimerState Get() => _timers.State(UserId, _time.GetUtcNow());

    /// <summary>Starts a timer on one of the user's projects, replacing a timer that is already running.</summary>
    /// <param name="projectId">The project.</param>
    /// <param name="description">What is being worked on; may be empty.</param>
    /// <returns>The timer.</returns>
    /// <exception cref="HubException">The project is not the user's, or is archived.</exception>
    public async Task<TimerState> Start(Guid projectId, string description)
    {
        var userId = UserId;
        var project = await _projects.GetAsync(userId, projectId, Context.ConnectionAborted);
        if (project == null)
        {
            throw new HubException("Choose one of your projects.");
        }

        if (project.IsArchived)
        {
            throw new HubException("This project is archived. Choose another project.");
        }

        var text = (description ?? string.Empty).Trim();
        if (text.Length > InputRules.MaxEntryDescriptionLength)
        {
            throw new HubException($"The description can be at most {InputRules.MaxEntryDescriptionLength} characters.");
        }

        _timers.Start(userId, new RunningTimer
        {
            ProjectId = project.Id,
            ProjectName = project.Name,
            ClientName = project.ClientName,
            IsBillable = project.IsBillable,
            Description = text,
            StartedAt = _time.GetUtcNow(),
        });
        var state = _timers.State(userId, _time.GetUtcNow());
        await Clients.User(HubUserIdProvider.IdOf(userId)).TimerChanged(state);
        return state;
    }
```

The hub validates the same way the REST action does (the description length from `InputRules`). The state sent to the page is a wire class; the stored `RunningTimer` is the server's own and never crosses the wire. `Stop` removes the timer, records a time entry through the repository, sends `TimerChanged` with the "not running" state and the REST side's data-changed notice; `Discard` clears without recording.

A second hosted service sends each user their own tick, once a second, to that user's connections only. From [`TimerTicker.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/TimerTicker.cs):

```csharp
    /// <inheritdoc />
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1), _time);
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            var now = _time.GetUtcNow();
            foreach (var userId in _timers.Users)
            {
                var state = _timers.State(userId, now);
                if (state.IsRunning)
                {
                    await _hub.Clients.User(HubUserIdProvider.IdOf(userId)).Tick(state);
                }
            }
        }
    }
```

### Ignore a late message that would undo a newer state

A tick already in flight when the user stops the timer must not bring the old timer back. The page keeps what it knows in a plain model with an `apply` method: a change message always replaces the state; a tick replaces it only when it is the same running timer (same start time) or when the page knows nothing yet. From [`timer.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/timer.rs):

```rust
/// A message from the hub about the timer.
#[derive(Clone, Debug, PartialEq)]
pub enum TimerUpdate {
    /// The once-a-second `Tick` of a running timer.
    Tick(TimerState),
    /// The timer started or stopped (`TimerChanged`, or the answer to a call this page made).
    Changed(TimerState),
}

/// What this page knows about the user's timer.
#[derive(Clone, Debug, Default, PartialEq)]
pub struct TimerModel {
    state: Option<TimerState>,
}

impl TimerModel {
    pub fn apply(&mut self, update: TimerUpdate) {
        match update {
            TimerUpdate::Changed(state) => self.state = Some(state),
            // A tick only moves the timer this page already shows: one that arrives just after
            // a stop must not bring the old timer back.
            TimerUpdate::Tick(state) => {
                let same_timer = match &self.state {
                    None => true,
                    Some(current) => current.is_running && state.is_running && current.started_at == state.started_at,
                };
                if same_timer {
                    self.state = Some(state);
                }
            }
        }
    }

    /// The timer, while one is running.
    pub fn running(&self) -> Option<&TimerState> {
        self.state.as_ref().filter(|state| state.is_running)
    }
}
```

Native tests pin both cases. Any hub whose messages can arrive out of order with a page's own calls deserves the same plain model.

### Tell a user's other tabs that their data changed

A change made through the REST API in one tab should make the user's other tabs reload what it affects. WorkSite's changes hub has no methods - the page only listens - and a singleton notifier over the hub's context sends a `DataChange` to every connection of the user. From [`ChangesHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ChangesHub.cs) and [`ChangeNotifier.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/ChangeNotifier.cs):

```csharp
/// <summary>
/// Data-changed notices: when a client, project or time entry is created, changed or deleted,
/// every connection of that user is told, so other open tabs can refresh. Needs sign-in. The
/// notices are sent by <see cref="ChangeNotifier"/>; the frontend calls nothing here.
/// </summary>
[WireHub("/api/hubs/changes")]
[Authorize]
public sealed class ChangesHub : Hub<IChangesClient>
{
}
```

```csharp
/// <summary>Tells a user's connections that one of their records changed.</summary>
public sealed class ChangeNotifier
{
    private readonly IHubContext<ChangesHub, IChangesClient> _hub;

    /// <summary>Creates the notifier.</summary>
    /// <param name="hub">The hub's connections.</param>
    public ChangeNotifier(IHubContext<ChangesHub, IChangesClient> hub)
    {
        _hub = hub;
    }

    /// <summary>Sends a data-changed notice to every connection of a user.</summary>
    /// <param name="userId">The user whose data changed.</param>
    /// <param name="entity">The kind of record.</param>
    /// <param name="kind">What happened to it.</param>
    /// <param name="id">The record's id.</param>
    /// <returns>A task that completes when the notice is sent.</returns>
    public Task NotifyAsync(Guid userId, ChangedEntity entity, ChangeKind kind, Guid id)
        => _hub.Clients.User(HubUserIdProvider.IdOf(userId)).Changed(new DataChange { Entity = entity, Kind = kind, Id = id });
}
```

Each controller takes the notifier and calls it after a successful change. From [`ClientsController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ClientsController.cs):

```csharp
        try
        {
            var client = await _clients.CreateAsync(CurrentUserId, input, cancellationToken);
            await _changes.NotifyAsync(CurrentUserId, ChangedEntity.Client, ChangeKind.Created, client.Id);
            return Created($"/api/clients/{client.Id}", client);
        }
```

An empty hub still needs `[WireHub]`, `[Authorize]` and a client interface, and must be mapped, or the page has nothing to connect to. The notice also reaches the tab that made the change; the page decides what to reload.

On the page, WorkSite keeps one counter per kind of record in a global signal. Each list a page shows names the kinds it is built from, and reads their combined stamp inside its resource, so the resource runs again exactly when one of them changes - and a reconnect bumps every counter, because changes may have been missed. From [`changes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/changes.rs):

```rust
/// A hook: the combined stamp of `built_from`, for a `use_resource` to read so that it runs again
/// when data of one of those kinds changes.
pub fn use_change_stamp(built_from: &'static [ChangedEntity]) -> Memo<u64> {
    use_memo(move || CHANGE_STAMPS.read().stamp(built_from))
}

/// Passes every `Changed` message, and every reconnect, to `on_note` until the subscriptions are
/// dropped.
pub fn follow(hub: &ChangesHub, on_note: impl Fn(ChangeNote) + 'static) -> [Subscription; 2] {
    let on_note = Rc::new(on_note);
    let on_change = on_note.clone();
    [
        hub.on_changed(move |change: DataChange| on_change(ChangeNote::One(change.entity))),
        hub.connection().on_reconnected(move || on_note(ChangeNote::All)),
    ]
}
```

How a page uses it, from [`clients.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/clients.rs):

```rust
    // Loads again when clients, their projects or their hours change elsewhere.
    let changes = use_change_stamp(CLIENTS_WITH_TOTALS);
    let mut clients = use_resource(move || {
        let _ = changes();
        let archived = show_archived();
        async move { api::clients::list(Some(archived)).await }
    });
```

An unknown entity in a message is ignored by the generated decoder rather than delivered.

### Tell exactly the connections of one sign-in session

After a sign-out, or a password change in another browser, every page still open on the ended session should sign out at once, while the user's other sessions stay signed in. SignalR's users and groups cannot say "this session", so the mapping is the application's own: an empty `[Authorize]` hub records, as each connection arrives, which user and session it belongs to, and forgets it when it leaves. From [`SessionHub.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/SessionHub.cs):

```csharp
/// <summary>
/// Session-ended notices: when the user signs out, or changes their password in another browser,
/// the pages still open on the ended session are told and sign out at once. The notices are sent
/// by <see cref="SessionNotifier"/>; the frontend calls nothing here. Needs sign-in.
/// </summary>
[WireHub("/api/hubs/session")]
[Authorize]
public sealed class SessionHub : Hub<ISessionClient>
{
    private readonly SessionConnections _connections;

    /// <summary>Creates the hub.</summary>
    /// <param name="connections">Which session each connection belongs to.</param>
    public SessionHub(SessionConnections connections)
    {
        _connections = connections;
    }

    /// <inheritdoc />
    public override Task OnConnectedAsync()
    {
        var sessionId = Context.User.GetSessionId();
        if (sessionId.HasValue)
        {
            _connections.Add(Context.ConnectionId, Context.User.GetUserId(), sessionId.Value);
        }

        return base.OnConnectedAsync();
    }

    /// <inheritdoc />
    public override Task OnDisconnectedAsync(Exception exception)
    {
        _connections.Remove(Context.ConnectionId);
        return base.OnDisconnectedAsync(exception);
    }
}
```

A singleton notifier picks the connection ids - those of one session, or all of a user's but one session's - and sends through `Clients.Clients(ids)`. From [`SessionNotifier.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Hubs/SessionNotifier.cs):

```csharp
    /// <summary>Tells every page of a session that the user signed out.</summary>
    /// <param name="sessionId">The session that ended.</param>
    /// <returns>A task that completes when the notices are sent.</returns>
    public Task SignedOutAsync(Guid sessionId)
        => SendAsync(_connections.OfSession(sessionId), SessionEndReason.SignedOut);

    /// <summary>Tells the pages of a user's other sessions that the password changed.</summary>
    /// <param name="userId">The user.</param>
    /// <param name="keepSessionId">The session the password was changed from, which stays signed in.</param>
    /// <returns>A task that completes when the notices are sent.</returns>
    public Task PasswordChangedAsync(Guid userId, Guid keepSessionId)
        => SendAsync(_connections.OfUserExcept(userId, keepSessionId), SessionEndReason.PasswordChanged);

    private Task SendAsync(IReadOnlyList<string> connectionIds, SessionEndReason reason)
        => connectionIds.Count == 0
            ? Task.CompletedTask
            : _hub.Clients.Clients(connectionIds).Ended(new SessionEnded { Reason = reason });
```

The sign-out action reads the session id before it ends the session, then notifies. On the page, `follow_session` (in `use_app_hubs` above) passes each `Ended` message's reason to the session state, which shows a notice and signs the page out; an unknown reason is dropped by the generated decoder rather than signing the page out with a wrong sentence. Chapter [11 - Security and sign-in](11-security-and-sign-in.md) covers the sign-out and password-change actions that call the notifier.

## Testing a hub

A hub has two ends, and each is tested where it lives: the page's hub code natively with `cargo test` against the platform's fake hub, the hub's decisions in unit tests with mocks, and the whole path over a real connection to the test server. Chapter [12 - Testing your web application](12-testing-your-web-application.md) sets up the test projects; this section shows what is particular to hubs.

### The page side, natively, against the fake hub

`codebrix_webplatform::signalr::testing` exists in native builds only (plain `cargo test`, not a `wasm32` build). A `FakeHub` stands in for the server; the client logic under test is the same code that runs in the browser, with a virtual clock that moves only when the test moves it. The example from the core AGENT-README's TESTING WITH THE FAKE HUB:

```rust
use codebrix_webplatform::signalr::testing::{advance, block_on,
    settle, FakeHub};
use serde_json::json;

#[test]
fn ticks_reach_the_handler() {
    let fake = FakeHub::install(&CLOCK_HUB);  // BEFORE connecting
    fake.on_invoke("Now", |_| Ok(json!({"city": "Paris"})));
    let hub = ClockHub::connect();
    let now = block_on(hub.now());            // runs the client
    let seen = Rc::new(Cell::new(0));
    let sink = seen.clone();
    let _subscription = hub.on_tick(move |_| sink.set(sink.get() + 1));
    settle();
    fake.push("Tick", vec![json!({"city": "Paris"})]);
    assert_eq!(seen.get(), 1);
}
```

| Call | What it does |
|---|---|
| `FakeHub::install(&HUB)` | Installs the fake before connecting; dropping it uninstalls it and closes the connection |
| `push(method, args)` | Sends a message to the page |
| `on_invoke(method, answer)` | Answers a call with `Ok(value)` or `Err(server text)` |
| `never_answer(method)` | Leaves a call waiting |
| `on_stream`, `on_stream_open`, `on_stream_error` | Answers a stream with items, or items then an error |
| `sent()`, `cancelled_streams()` | What the page sent and which streams it dropped |
| `drop_connection()`, `refuse_connections(bool)`, `silence(bool)` | Misbehavior, to test reconnecting |
| `require_sign_in_failure(bool)` | 401 until a refresh has renewed the session |
| `settle()`, `advance(ms)`, `block_on(future)` | Run the client until idle, move the clock, run a call to the end |

Keep the decisions in plain functions that take what a handler receives - `live_status`, `ReportRun::next`, `TimerModel::apply`, `plan` - and test those directly; then a few fake-hub tests prove the wiring. Everything is per thread.

### The hub's decisions, in a unit test

A hub is an ordinary class: construct it with its dependencies, then set the two properties SignalR sets for each call - `Context` (who is calling, and the connection's `ConnectionAborted` token) and `Clients` (whose `User(id)` returns a mocked client interface). This is a pattern from [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md), written with the [CodeBrix.TestMocks](../libraries/CodeBrix.TestMocks.md) library and [SilverAssertions](../libraries/SilverAssertions.md):

```csharp
private TimerHub CreateHub()
{
    //What SignalR gives a hub for one call: who is calling, and the clients it can reach.
    var context = new Mock<HubCallerContext>();
    context.Setup(c => c.User).Returns(SignedIn.Principal(UserId));
    context.Setup(c => c.ConnectionAborted).Returns(CancellationToken.None);
    var clients = new Mock<IHubCallerClients<ITimerClient>>();
    clients.Setup(c => c.User(HubUserIdProvider.IdOf(UserId))).Returns(_userConnections.Object);
    return new TimerHub(_timers, _projects.Object, _entries.Object, _changes.Object, _clock.Object)
    {
        Context = context.Object,
        Clients = clients.Object,
    };
}
```

A refusal is asserted by its exact message, and by the absence of side effects:

```csharp
[Fact]
public async Task Start_refuses_an_archived_project_with_a_message_fit_to_show()
{
    //Arrange
    var project = GivenProject(archived: true);
    var hub = CreateHub();

    //Act
    var act = () => hub.Start(project.Id, "Measuring");

    //Assert
    await act.Should().ThrowAsync<HubException>().WithMessage("This project is archived*");
    _timers.Get(UserId).Should().BeNull();
    _userConnections.VerifyNoOtherCalls();
}
```

Typed hubs are what make this straightforward: the client is an interface the mock implements, and the verification names the message method. Asserting the exact `HubException` type keeps a stray `InvalidOperationException` from passing - only a `HubException`'s message reaches the client.

A service that sends through `IHubContext` is tested the same way, with the context, its `Clients` and the client interface mocked. The same blueprint file shows the change notifier's test, including `clients.VerifyGet(c => c.All, Times.Never())` - the unit-level form of "one user's change is never broadcast".

### The whole path, over a real connection

WorkSite's backend tests talk to hubs exactly as a browser does - through the Origin check, cookie authentication and the hub - over the test server's WebSocket, without referencing a SignalR client package. Its [`HubTestConnection`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Infrastructure/HubTestConnection.cs) opens the test server's WebSocket client with an `Origin` header and the signed-in client's cookies, sends the JSON protocol handshake, and dispatches incoming frames by message type: invocations to a channel per message name, stream items to a list per stream, completions to a waiting task. Its test API is `InvokeAsync`, `NextAsync(name, timeout)`, `StaysSilentAsync`, `StartStreamAsync`, `ItemsOf`, `CompletionOfAsync` and `CancelStreamAsync`.

A test with two tabs of one user, one invocation and two pushed messages, from [`TimerHubTests.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/TimerHubTests.cs):

```csharp
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);
        var projectId = await NewProjectAsync(client, "Site build");
        await using var firstTab = await HubTestConnection.ConnectAsync(_factory, "/api/hubs/timer", client);
        await using var secondTab = await HubTestConnection.ConnectAsync(_factory, "/api/hubs/timer", client);

        //Act
        var state = await firstTab.InvokeAsync("Start", projectId, "  Laying foundations  ");
        var seenElsewhere = await secondTab.NextAsync("TimerChanged", TimeSpan.FromSeconds(5));
        var tick = await secondTab.NextAsync("Tick", TimeSpan.FromSeconds(5));
```

A refusal is asserted as the sentence the user will see. The test connection strips SignalR's "An unexpected error occurred invoking ..." wrapper the same way the frontend's client does. From [`EstimatorHubTests.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/EstimatorHubTests.cs):

```csharp
    [Theory]
    [InlineData(0, 100, "Hours must be more than 0 and at most 24.")]
    [InlineData(24.5, 100, "Hours must be more than 0 and at most 24.")]
    [InlineData(8, -1, "The rate must be between 0 and 10,000.")]
    [InlineData(8, 10001, "The rate must be between 0 and 10,000.")]
    public async Task Estimate_answers_out_of_range_input_with_a_sentence_fit_to_show(double hours, double rate, string expected)
    {
        //Arrange
        await using var connection = await HubTestConnection.ConnectAsync(_factory, "/api/hubs/estimator");

        //Act
        Func<Task> act = () => connection.InvokeAsync("Estimate", hours, rate);

        //Assert
        (await act.Should().ThrowAsync<HubTestException>()).Which.Message.Should().Be(expected);
    }
```

And the two protections every hub relies on are proved with ordinary HTTP requests to the negotiate address. From [`HubOriginTests.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.Api.Tests/Hubs/HubOriginTests.cs):

```csharp
    [Theory]
    [InlineData("/api/hubs/clock", "https://evil.example")]
    [InlineData("/api/hubs/clock", "http://localhost")]
    [InlineData("/api/hubs/clock", "https://localhost:444")]
    [InlineData("/api/hubs/clock", null)]
    [InlineData("/api/hubs/timer", "https://evil.example")]
    [InlineData("/api/hubs/timer", null)]
    [InlineData("/api/hubs/session", "null")]
    public async Task every_hub_refuses_a_connection_that_does_not_come_from_the_site(string hubPath, string origin)
    {
        //Arrange
        using var client = _factory.CreateApiClient();
        await TestUsers.RegisterAsync(client);

        //Act
        var response = await client.SendAsync(Negotiate(hubPath, origin), withRequestedWith: true);

        //Assert
        await ProblemAssertions.ShouldBeProblemAsync(response, HttpStatusCode.Forbidden, "forbidden_origin");
    }
```

A different scheme, a different port, no Origin at all and the literal `"null"` origin are all refused. A signed-in hub answers a visitor's negotiate with an empty 401, like the REST API, and cookies saved before a sign-out are refused after it. Message arguments are checked as JSON in these tests, which pins the camelCase names and the enum representation the page receives.

> [!NOTE]
> SignalR answers the handshake immediately before it adds the connection to the hub's connections, so a broadcast sent at that moment may miss it. A hub method called after `ConnectAsync` returns is always handled after the adding. The full set of hub test recipes - the stream test, resending from the server side until a connection hears it, the bookkeeping classes without a connection - is in [BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md).

## Several backend instances: relaying with Redis publish/subscribe

SignalR sends only to the connections of the instance that sends. When the backend runs as more than one instance behind a load balancer, a user's tabs may be connected to any of them, and a change made on one instance must reach the user's tabs on all of them. The answer is a relay over Redis publish/subscribe, through the [CodeBrix.Redis](../libraries/CodeBrix.Redis.md) library. No sample application runs several instances; everything in this section is a pattern from [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md).

```mermaid
flowchart LR
  A[Instance A: a controller] --> N[RedisChangeNotifier]
  N --> R[(Redis channel)]
  R --> RA[Relay in instance A]
  R --> RB[Relay in instance B]
  RA --> TA[User's tabs on A]
  RB --> TB[User's tabs on B]
```

With Redis configured, the change notifier publishes the notice on a Redis channel instead of sending it. A hosted service in every instance subscribes to that channel and sends each notice to its own connections of that user, through the same typed hub context. The page needs no change: the notice reaches the tab through the same hub and the same `Changed` message.

The notice travels as JSON:

```csharp
/// <summary>A data-changed notice as it travels between backend instances over Redis (JSON).</summary>
public sealed class ChangeMessage
{
    /// <summary>The user whose data changed.</summary>
    public Guid UserId { get; set; }

    /// <summary>The kind of record.</summary>
    public ChangedEntity Entity { get; set; }

    /// <summary>What happened to it.</summary>
    public ChangeKind Kind { get; set; }

    /// <summary>The record's id.</summary>
    public Guid Id { get; set; }
}
```

The notifier publishes on a literal channel named under the application's key prefix:

```csharp
public sealed class RedisChangeNotifier : IChangeNotifier
{
    private readonly IConnectionMultiplexer _redis;
    private readonly IReportCache _reports;
    private readonly RedisChannel _channel;

    /// <summary>Creates the notifier.</summary>
    /// <param name="redis">The application's one multiplexer.</param>
    /// <param name="reports">The report cache to clear.</param>
    /// <param name="keyPrefix">The application's key prefix; the channel is named with it.</param>
    public RedisChangeNotifier(IConnectionMultiplexer redis, IReportCache reports, string keyPrefix)
    {
        _redis = redis;
        _reports = reports;
        _channel = ChannelFor(keyPrefix);
    }

    /// <summary>The channel the notices travel on.</summary>
    /// <param name="keyPrefix">The application's key prefix.</param>
    /// <returns>The channel: a literal name, never a pattern.</returns>
    public static RedisChannel ChannelFor(string keyPrefix) => RedisChannel.Literal(keyPrefix + "changes");

    /// <inheritdoc />
    public async Task NotifyAsync(Guid userId, ChangedEntity entity, ChangeKind kind, Guid id)
    {
        await _reports.InvalidateAsync(userId);
        var message = new ChangeMessage { UserId = userId, Entity = entity, Kind = kind, Id = id };
        await _redis.GetSubscriber().PublishAsync(_channel, JsonSerializer.Serialize(message));
    }
}
```

The relay in every instance subscribes in `StartAsync`, before the host reports that it has started, and uses the library's message queue, which delivers in publish order, one at a time:

```csharp
/// <summary>Subscribes BEFORE the host reports that it has started, so no notice published after start-up is missed.</summary>
/// <param name="cancellationToken">Cancels the start.</param>
/// <returns>A task that completes when the subscription is in place.</returns>
public override async Task StartAsync(CancellationToken cancellationToken)
{
    if (_redis != null)
    {
        //The queue form delivers messages one at a time, in the order they were published.
        _queue = await _redis.GetSubscriber().SubscribeAsync(_channel);
    }

    await base.StartAsync(cancellationToken);
}

/// <inheritdoc />
public override async Task StopAsync(CancellationToken cancellationToken)
{
    if (_queue != null)
    {
        await _queue.UnsubscribeAsync();
    }

    await base.StopAsync(cancellationToken);
}

/// <inheritdoc />
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    if (_queue == null)
    {
        return;
    }

    while (!stoppingToken.IsCancellationRequested)
    {
        ChannelMessage message;
        try
        {
            message = await _queue.ReadAsync(stoppingToken);
        }
        catch (OperationCanceledException)
        {
            return;
        }
        catch (ChannelClosedException)
        {
            return;
        }

        await DeliverAsync(message.Message);
    }
}

private async Task DeliverAsync(RedisValue payload)
{
    ChangeMessage change;
    try
    {
        change = JsonSerializer.Deserialize<ChangeMessage>((string)payload);
    }
    catch (JsonException e)
    {
        //One bad message must not stop the relay.
        _logger.LogWarning(e, "A change notice from Redis could not be read and was dropped.");
        return;
    }

    if (change != null)
    {
        await _hub.Clients.User(HubUserIdProvider.IdOf(change.UserId))
            .Changed(new DataChange { Entity = change.Entity, Kind = change.Kind, Id = change.Id });
    }
}
```

Registration keeps a backend without Redis sending directly:

```csharp
//One instance: send notices straight to the connections. With Redis (one or several
//instances): publish them, and let every instance's relay send them to its connections.
services.AddSingleton<ChangeNotifier>();
services.AddSingleton<IChangeNotifier>(provider =>
{
    var settings = provider.GetRequiredService<WorkSiteSettings>();
    if (string.IsNullOrWhiteSpace(settings.RedisConnectionString))
    {
        return provider.GetRequiredService<ChangeNotifier>();
    }

    return new RedisChangeNotifier(provider.GetRequiredService<IConnectionMultiplexer>(),
        provider.GetRequiredService<IReportCache>(), settings.Cache.KeyPrefix);
});
```

```csharp
services.AddHostedService(provider =>
{
    var settings = provider.GetRequiredService<WorkSiteSettings>();
    var redis = string.IsNullOrWhiteSpace(settings.RedisConnectionString)
        ? null
        : provider.GetRequiredService<IConnectionMultiplexer>();
    return new RedisChangeRelay(redis, provider.GetRequiredService<IHubContext<ChangesHub, IChangesClient>>(),
        settings.Cache.KeyPrefix, provider.GetRequiredService<ILogger<RedisChangeRelay>>());
});
```

The relay's sharp edges, from the same recipe:

- **Use the queue form.** The handler form of `Subscribe` may run handlers concurrently; the `ChannelMessageQueue` form is sequential. Notices about one record must not overtake each other.
- **Name channels yourself.** Use `RedisChannel.Literal` (or `Pattern` when you mean a pattern). The key prefix of `WithKeyPrefix` does not apply to channels, so add the prefix to the name.
- **Publish/subscribe keeps nothing.** An instance that is not subscribed at the moment of publishing never gets the notice, and its tabs show older data until they next load it. After a lost connection the page reloads everything it shows, which closes that gap.
- **Clear shared caches once.** The cache is cleared before publishing, once, because all instances share the one Redis.

[BLUEPRINTS-Testing-DocumentsCachesAndContent.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DocumentsCachesAndContent.md) has a pattern test that proves delivery order against a real Redis server started through CodeBrix.Docker. Chapter [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) covers the multiplexer, the key prefix and the cache this relay clears.

## Every recipe and where it is

| To do this | Read |
|---|---|
| Declare, register and map hubs; the generated client; connect, show state, share through context | [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md) |
| Answer, refuse, answer null, handle every `HubError`, use `send`, `on`, `last_message` | [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md) |
| Push on a beat or now and then; messages with several arguments or none | [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md) |
| One user's tabs, one session, groups, streams, the Redis relay | [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md) |
| Test the page's hub code natively | [BLUEPRINTS-Testing-BuildProgramAndFrontend.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-BuildProgramAndFrontend.md) ("Test hub handling natively with the fake hub") |
| Unit-test hubs and hub contexts with mocks | [BLUEPRINTS-Testing-ControllersHubsAndSeams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-ControllersHubsAndSeams.md) |
| Test hubs over a real connection; Origin and sign-in rules | [BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-EndpointsSecurityAndHubs.md) |
| The SignalR client's full reference: connecting, cookies, hooks, `HubConnection`, `HubStream`, `HubError`, the fake hub | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt) (DECLARING A HUB; THE SHARED RUST CRATE, `codebrix_webplatform::signalr`) |

## Checklist

- [ ] Every hub derives from `Hub<TClient>`, and every message is a `Task` method on the client interface - no untyped `SendAsync`
- [ ] Every hub carries `[WireHub("/api/hubs/...")]` and `[Authorize]` or `[AllowAnonymous]` on the class, and is mapped with `WireHubAttribute.GetPath`
- [ ] The dev server's origin is in `AdditionalHubOrigins` in Development only; `RequireHubOrigin` stays on
- [ ] Hubs and senders read the clock through an injected `TimeProvider`
- [ ] Hubs that need sign-in are held by a component mounted only while someone is signed in, and the page calls `session_started()` and `session_ended()` where its session changes
- [ ] A page that shows a pushed value asks for a first value at once, and asks again after a reconnect
- [ ] Refusals meant for the user are `HubException`s with a sentence; the page shows `HubError::message()` and treats `Closed` as "may have happened"
- [ ] Handlers capture signals or weak references, never the hub itself
- [ ] Group membership is checked for ownership on join, cleaned on disconnect, and joined again after a reconnect
- [ ] Messages about one user's data go to `Clients.User(...)` with one id format everywhere; one session's messages go to its recorded connection ids
- [ ] Streams check their arguments before the first item, honor the cancellation token, and are canceled on the page by dropping them
- [ ] The page's decisions live in plain functions with native tests; the hub's decisions have unit tests; the Origin and sign-in rules have tests over the real pipeline
- [ ] A backend that runs as several instances relays its user notices over Redis publish/subscribe with the ordered queue form

---

**Where to go next**

- [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) - the next chapter: file answers, file sources and the CSV, zip, PDF and Excel files a backend builds
- [11 - Security and sign-in](11-security-and-sign-in.md) - the session the signed-in hubs depend on, and the actions that end it
- [12 - Testing your web application](12-testing-your-web-application.md) - the test projects these hub tests live in
- [CodeBrix.Redis](../libraries/CodeBrix.Redis.md) - the library behind the relay between backend instances
