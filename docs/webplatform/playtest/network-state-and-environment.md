<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › [PlayTest](README.md) › Network, state and environment</sub>

# Network, state and environment

**This page covers what passes between the page and the backend while a CodeBrix.WebPlatform.PlayTest test runs, and what the browser keeps and shows the page: waiting for and reading requests and responses, stubbing, aborting, holding back and changing calls, the console and page errors, WebSocket frames and live updates between two signed-in users, then sign-in, localStorage, cookies, saved sign-in state, the fixed viewport, the color scheme, language, time zone and permissions.** With these, a test proves what the frontend asked for and what it did with the answer, reaches error paths the real backend rarely takes, and gives the same result on every machine.

The examples come from the ControlGallery sample in the [CodeBrix.WebPlatform.PlayTest repository](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery): mostly [NetworkTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/NetworkTests.cs), [StateTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/StateTests.cs) and [EnvironmentTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/EnvironmentTests.cs). The helpers they use - `Page`, `Context`, `BaseUrl`, `Id("test-id")` for `Page.GetByTestId`, `Expect`, `NewContextAsync()` for a second context, `BackendStateAsync()` for what the backend remembers - come from the sample's base class, explained in [Getting started](getting-started.md) and summarized in [Forms, input, dialogs and files](forms-input-dialogs-and-files.md#how-to-read-the-examples). `.Should()` is [SilverAssertions](../../libraries/SilverAssertions.md).

## Watching calls to the backend

The gallery's Network page has one button per kind of backend call: a fast JSON answer, an echo, a slow answer, a 500, a 404 and an answer with known headers. The backend actions behind them exist on purpose, so the tests need no stubs to see each case; [Making pages testable](making-pages-testable.md#answer-slowly-with-a-failure-or-with-known-headers-on-purpose) shows them.

### Wait for a response and read it

`Page.RunAndWaitForResponseAsync(action, "**/api/...")` starts waiting BEFORE the action, runs it, and returns the first matching `IResponse`. `JsonAsync()` gives the body as a `JsonElement?` (`JsonAsync<T>()` as a type), and `response.Request` is the request that got it:

```csharp
[Collection(GalleryCollection.Name)]
public sealed class NetworkTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private ILocator Status => Id("network-status");

    [Fact]
    public async Task RunAndWaitForResponseAsync_returns_the_answer_of_a_backend_call()
    {
        await Page.GotoAsync("/network");

        var response = await Page.RunAndWaitForResponseAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync(), "**/api/network/fast");

        response.Status.Should().Be(200);
        response.Ok.Should().BeTrue();
        response.Url.Should().Be(BaseUrl + "/api/network/fast");
        response.Headers["content-type"].Should().StartWith("application/json");
        var json = (await response.JsonAsync()).Value;
        json.GetProperty("message").GetString().Should().Be("fast");
        json.GetProperty("count").GetInt32().Should().Be(1);
        response.Request.Method.Should().Be("GET");
        await Expect(Id("result-fast")).ToHaveTextAsync("fast #1");
    }
```

Notice the last line. The response proves the call happened; the page's read-out proves the frontend used the answer. Assert both. The URL argument may be a glob (resolved against the base address), a .NET `Regex`, or a predicate on the response, and the body readers (`BodyAsync`, `TextAsync`, `JsonAsync`) wait until the request has finished.

| Glob part | Matches |
| --- | --- |
| `*` | Anything except `/` |
| `**` | Anything |
| `{a,b}` | Either alternative |
| `\` | Escapes the next character |
| `?` | A literal question mark |

### Inspect what the frontend sent

To prove WHAT the frontend sent - a POST with the right JSON, the request marker header, a header a route added - `Page.RunAndWaitForRequestAsync(action, predicate)` returns the `IRequest`:

```csharp
    [Fact]
    public async Task RunAndWaitForRequestAsync_returns_a_post_with_its_headers_and_body()
    {
        await Page.GotoAsync("/network");
        await Page.GetByLabel("Echo text").FillAsync("over the wire");

        var request = await Page.RunAndWaitForRequestAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Post echo" }).ClickAsync(),
            r => r.Url.EndsWith("/api/network/echo", StringComparison.Ordinal));

        request.Method.Should().Be("POST");
        request.PostData.Should().Contain("over the wire");
        request.PostDataJSON().Value.GetProperty("text").GetString().Should().Be("over the wire");
        (await request.HeaderValueAsync("x-requested-with")).Should().Be("ControlGallery");
        var response = await request.ResponseAsync();
        (await response.TextAsync()).Should().Contain("\"length\":13");
        await Expect(Id("result-echo")).ToHaveTextAsync("over the wire (13 characters, echo #1)");
    }
```

The `x-requested-with` header is the backend's request marker, which the generated client sends with every request. Response headers can be read one by one, all together, or as an array:

```csharp
    [Fact]
    public async Task Response_headers_are_read_one_by_one_and_all_together()
    {
        await Page.GotoAsync("/network");

        var response = await Page.RunAndWaitForResponseAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Call headers endpoint" }).ClickAsync(), "**/api/network/headers");

        (await response.HeaderValueAsync("X-Gallery-Demo")).Should().Be("headers");
        (await response.HeaderValueAsync("x-gallery-request-id")).Should().Be("1");
        var all = await response.AllHeadersAsync();
        all["cache-control"].Should().Be("no-store");
        (await response.HeadersArrayAsync()).Select(h => h.Name.ToLowerInvariant()).Should().Contain("x-gallery-demo");
        await Expect(Id("result-headers")).ToHaveTextAsync("request 1 with X-Gallery-Demo, X-Gallery-Request-Id, Cache-Control");
    }
```

`HeaderValueAsync` finds a header in any case; the dictionaries are read with lower-case names. A request's `AllHeadersAsync()` gives the headers as finally sent, with host and cookies.

| `IRequest` | `IResponse` |
| --- | --- |
| `Url`, `Method`, `Headers`, `AllHeadersAsync()`, `HeaderValueAsync(name)` | `Status`, `StatusText`, `Ok` (200-299), `Url`, `Headers` |
| `PostData`, `PostDataBuffer`, `PostDataJSON()` | `AllHeadersAsync`, `HeaderValueAsync`, `HeaderValuesAsync`, `HeadersArrayAsync` |
| `ResourceType`, `IsNavigationRequest` | `BodyAsync`, `TextAsync`, `JsonAsync`, `JsonAsync<T>` |
| `RedirectedFrom`, `RedirectedTo`, `Failure` | `FinishedAsync()`, `Request` |
| `ResponseAsync()` | A redirect's response has no body |

### An HTTP error status is a response

An error status is a RESPONSE, not a failed request: wait for it like any other, check `Status`, `Ok` and the problem body's `code`, and assert the page's message. The backend's error answers are the platform's standard `application/problem+json` body (`title`, `status`, `code`), and the gallery's frontend shows `code` and `title`:

```csharp
    [Fact]
    public async Task Failing_endpoints_answer_500_and_404_and_the_page_shows_why()
    {
        await Page.GotoAsync("/network");

        var failed = await Page.RunAndWaitForResponseAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Call failing endpoint" }).ClickAsync(), "**/api/network/fail");
        failed.Status.Should().Be(500);
        failed.Ok.Should().BeFalse();
        (await failed.JsonAsync()).Value.GetProperty("code").GetString().Should().Be("server_error");
        await Expect(Id("result-fail")).ToHaveTextAsync("error 500 server_error: The call failed on purpose.");

        var missing = await Page.RunAndWaitForResponseAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Call missing endpoint" }).ClickAsync(), "**/api/network/missing");
        missing.Status.Should().Be(404);
        await Expect(Id("result-missing")).ToHaveTextAsync("error 404 not_found: There is nothing at this address.");
    }
```

`RequestFailed` is for network errors and aborts only. The same holds for navigation: `GotoAsync` to an address that answers 404 or 500 completes and returns the response; only an address that cannot be reached throws. [04 - The backend contract and the generated client](../04-the-backend-contract-and-the-generated-client.md) describes the problem body.

### A loading state while a slow call is under way

The page shows "waiting..." while a call is under way, and the real result after. Two retrying assertions in a row catch both: the first sees the waiting state, the second waits for the answer. With an endpoint that takes a chosen time, the test slows nothing down itself:

```csharp
    [Fact]
    public async Task A_slow_endpoint_shows_its_waiting_state_until_it_answers()
    {
        await Page.GotoAsync("/network");
        await Page.GetByLabel("Delay in milliseconds").FillAsync("1200");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Call slow endpoint" }).ClickAsync();

        await Expect(Id("result-slow")).ToHaveTextAsync("waiting...");
        await Expect(Id("result-slow")).ToHaveTextAsync("waited 1200 ms");
    }
```

If the waiting state could be too short to see reliably, hold the call back with a route instead - see [Hold a request back](#hold-a-request-back) - so the test decides when it ends.

### Start waiting before the action

Several things often follow one action - a request, its response, a console line - or the action is not a single call you can wrap in `RunAndWait...`. Then call the `WaitFor...` methods FIRST, keep their tasks, act, and await the tasks:

```csharp
    [Fact]
    public async Task The_WaitFor_forms_wait_for_events_an_action_started_before()
    {
        await Page.GotoAsync("/network");
        var request = Page.WaitForRequestAsync("**/api/network/fast");
        var response = Page.WaitForResponseAsync(r => r.Url.EndsWith("/api/network/fast", StringComparison.Ordinal) && r.Status == 200);
        var finished = Page.WaitForRequestFinishedAsync(new() { Predicate = r => r.Url.EndsWith("/api/network/fast", StringComparison.Ordinal) });
        var console = Page.WaitForConsoleMessageAsync(new() { Predicate = m => m.Text == "Gallery log line" });

        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();
        await Page.GetByRole(AriaRole.Button, new() { Name = "Log to console" }).ClickAsync();

        (await request).Method.Should().Be("GET");
        (await response).Status.Should().Be(200);
        (await (await finished).ResponseAsync()).Status.Should().Be(200);
        (await console).Type.Should().Be("log");
    }
```

A waiter started AFTER the action can miss an event that already happened. When the action is one call, prefer the `RunAndWaitFor...` form, which cannot get the order wrong. A waiter that runs out fails with "Timeout &lt;n&gt;ms exceeded. Waiting for event "response"."

| Started before the action | Wraps the action |
| --- | --- |
| `WaitForRequestAsync`, `WaitForResponseAsync`, `WaitForRequestFinishedAsync` | `RunAndWaitForRequestAsync`, `RunAndWaitForResponseAsync`, `RunAndWaitForRequestFinishedAsync` |
| `WaitForConsoleMessageAsync` | `RunAndWaitForConsoleMessageAsync` |
| `WaitForWebSocketAsync` | `RunAndWaitForWebSocketAsync` |
| `WaitForPopupAsync`, `WaitForDownloadAsync`, `WaitForFileChooserAsync` | `RunAndWaitForPopupAsync`, `RunAndWaitForDownloadAsync`, `RunAndWaitForFileChooserAsync` |

### Record every request and response of a page

For a list of what the page fetched, in order and with statuses, attach handlers to `Page.Request` and `Page.Response` (the context has the same events) before `GotoAsync`. `RunAndWaitForRequestFinishedAsync` waits until a particular request is done, and `Page.RequestsAsync()` gives the page's latest requests, oldest first:

```csharp
    [Fact]
    public async Task Request_and_Response_events_see_every_call()
    {
        var requests = new List<string>();
        var responses = new List<int>();
        Page.Request += (_, request) => requests.Add(request.Method + " " + new Uri(request.Url).AbsolutePath);
        Page.Response += (_, response) =>
        {
            if (response.Url.EndsWith("/api/network/missing", StringComparison.Ordinal))
            {
                responses.Add(response.Status);
            }
        };
        await Page.GotoAsync("/network");

        await Page.RunAndWaitForRequestFinishedAsync(() => Page.GetByRole(AriaRole.Button, new() { Name = "Call missing endpoint" }).ClickAsync(),
            new() { Predicate = r => r.Url.EndsWith("/api/network/missing", StringComparison.Ordinal) });

        requests.Should().Contain("GET /network");
        requests.Should().Contain("GET /api/network/missing");
        responses.Should().Equal(404);
        (await Page.RequestsAsync()).Select(r => new Uri(r.Url).AbsolutePath).Should().Contain("/api/network/missing");
    }
```

The page load itself is a navigation request of resource type `document`, and console messages say where they came from:

```csharp
    [Fact]
    public async Task The_page_load_is_a_navigation_request_and_console_messages_say_where_they_come_from()
    {
        var navigation = await Page.RunAndWaitForRequestAsync(() => Page.GotoAsync("/network"), r => r.IsNavigationRequest);
        navigation.ResourceType.Should().Be("document");
        navigation.Url.Should().Be(BaseUrl + "/network");

        var message = await Page.RunAndWaitForConsoleMessageAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Info to console" }).ClickAsync(),
            new() { Predicate = m => m.Text == "Gallery info line" });

        message.Location.Should().Contain(BaseUrl);
        message.Timestamp.Should().BeGreaterThan(0);
    }
```

Handlers run on PlayTest's own event queue in the order the browser reported the events; never block inside one. `ResourceType` tells a `fetch` from a `document`, `script`, `stylesheet`, `image`, `font` or `xhr` request.

## Changing what the network does

### Stub a backend call with a route

When the test needs an answer the backend would not give - a particular body, an error status, an outage - without changing the backend, a route answers from the test. `Page.RouteAsync(glob, route => route.FulfillAsync(new() { ... }))` fulfills matching requests with a `Status` and one of `Body`, `BodyBytes`, `Path` or `Json` (serialized, `application/json`), plus `ContentType` and `Headers`. `UnrouteAllAsync()` removes the routes, and the next call goes to the backend again:

```csharp
    [Fact]
    public async Task RouteAsync_fulfils_a_call_with_an_answer_of_the_test()
    {
        await Page.RouteAsync("**/api/network/fast", route => route.FulfillAsync(new()
        {
            Status = 200,
            ContentType = "application/json",
            Body = "{\"message\":\"from the test\",\"count\":42}",
        }));
        await Page.GotoAsync("/network");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();

        await Expect(Id("result-fast")).ToHaveTextAsync("from the test #42");
        (await BackendStateAsync()).GetProperty("fastCount").GetInt32().Should().Be(0);

        await Page.UnrouteAllAsync();
        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();
        await Expect(Id("result-fast")).ToHaveTextAsync("fast #1");
    }

    [Fact]
    public async Task RouteAsync_fulfils_with_json_and_a_status_of_the_test()
    {
        await Page.RouteAsync("**/api/network/fail", route => route.FulfillAsync(new()
        {
            Status = 503,
            Json = new { title = "Closed for the test.", status = 503, code = "unavailable" },
        }));
        await Page.GotoAsync("/network");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Call failing endpoint" }).ClickAsync();

        await Expect(Id("result-fail")).ToHaveTextAsync("error 503 unavailable: Closed for the test.");
    }
```

The backend's own state proves the stub answered: `fastCount` is still 0. A route's URL may be a glob, a `Regex` or a `Func<string, bool>`, and `new() { Times = n }` limits how often it answers. Routes come off one by one with `UnrouteAsync(url[, handler])`, by disposing the `IAsyncDisposable` that `RouteAsync` returned, or all at once - `UnrouteAllAsync(new() { Behavior = UnrouteBehavior.Wait })` waits for running handlers. While a page has a route, every request of the page passes through PlayTest and the browser's cache is bypassed for it.

### Abort a request and check the page's error path

`route.AbortAsync()` fails the request - a lost connection, a blocked request - with error code `"failed"` by default; other `RequestAbortErrorCode` names exist, and an unknown code throws "Unknown error code: &lt;code&gt;". `Page.RequestFailed` reports the request with its `Failure` text:

```csharp
    [Fact]
    public async Task RouteAsync_aborts_a_call_and_the_page_reports_the_failure()
    {
        var failed = new List<IRequest>();
        Page.RequestFailed += (_, request) => failed.Add(request);
        await Page.RouteAsync("**/api/network/fast", route => route.AbortAsync());
        await Page.GotoAsync("/network");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();

        await Expect(Id("result-fast")).ToContainTextAsync("error");
        failed.Should().Contain(r => r.Url.EndsWith("/api/network/fast", StringComparison.Ordinal));
        failed.First(r => r.Url.EndsWith("/api/network/fast", StringComparison.Ordinal)).Failure.Should().NotBeNullOrEmpty();
    }
```

### Hold a request back

To look at the page WHILE a call is in flight, for as long as the test likes, let the route handler await a `TaskCompletionSource` before `route.ContinueAsync()`. The test waits until the request was made, asserts the in-flight state, then completes the source:

```csharp
    [Fact]
    public async Task RouteAsync_holds_a_call_back_until_the_test_lets_it_continue()
    {
        var release = new TaskCompletionSource();
        await Page.RouteAsync("**/api/network/fast", async route =>
        {
            await release.Task;
            await route.ContinueAsync();
        });
        await Page.GotoAsync("/network");

        await Page.RunAndWaitForRequestAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync(), "**/api/network/fast");
        await Expect(Id("result-fast")).ToBeEmptyAsync();
        release.SetResult();

        await Expect(Id("result-fast")).ToHaveTextAsync("fast #1");
    }
```

> [!IMPORTANT]
> Every route handler must answer each request exactly once - `FulfillAsync`, `AbortAsync`, `ContinueAsync` or `FallbackAsync`. A second answer throws "Route is already handled!". A handler that THROWS does not leave the request hanging: the request is continued to the network and "route handler failed" is written to the call log.

### Route a whole area for a context and fall back for the rest

One route can cover a whole area of the API (`/api/network/**`) for every page of the context, popups included. `Context.RouteAsync(glob, handler)` lets the handler decide per request - here fulfilling one call with bytes and custom headers, and calling `FallbackAsync()` for the rest, which passes the request to the next route or the network:

```csharp
    [Fact]
    public async Task A_context_route_fulfils_with_bytes_and_headers_and_falls_back_for_other_calls()
    {
        var fellBack = 0;
        await Context.RouteAsync("**/api/network/**", async route =>
        {
            if (route.Request.Url.EndsWith("/api/network/fast", StringComparison.Ordinal))
            {
                await route.FulfillAsync(new()
                {
                    Status = 200,
                    Headers = new Dictionary<string, string> { ["Content-Type"] = "application/json", ["X-From"] = "context-route" },
                    BodyBytes = System.Text.Encoding.UTF8.GetBytes("{\"message\":\"bytes\",\"count\":7}"),
                });
            }
            else
            {
                fellBack++;
                await route.FallbackAsync();
            }
        });
        await Page.GotoAsync("/network");

        var response = await Page.RunAndWaitForResponseAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync(), "**/api/network/fast");
        (await response.HeaderValueAsync("x-from")).Should().Be("context-route");
        await Expect(Id("result-fast")).ToHaveTextAsync("bytes #7");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Call headers endpoint" }).ClickAsync();
        await Expect(Id("result-headers")).ToHaveTextAsync("request 1 with X-Gallery-Demo, X-Gallery-Request-Id, Cache-Control");
        fellBack.Should().Be(1);
    }
```

The order: the page's routes first (newest first), then the context's. When every matching route fell back, the request goes to the network with the changes the routes passed on. Redirect hops are not routed, and CORS preflights are answered automatically.

### Continue a request with changed headers

To let a request reach the backend with something changed - an added header, another method, other data - continue it with `route.ContinueAsync(new() { Headers, Url, Method, PostData })`. `Headers` REPLACES all headers, so copy `route.Request.Headers` and add to it:

```csharp
    [Fact]
    public async Task A_route_continues_a_call_with_changed_headers()
    {
        await Page.RouteAsync("**/api/network/echo", route => route.ContinueAsync(new()
        {
            Headers = new Dictionary<string, string>(route.Request.Headers) { ["x-added-by-route"] = "yes" },
        }));
        await Page.GotoAsync("/network");

        var response = await Page.RunAndWaitForResponseAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Post echo" }).ClickAsync(), "**/api/network/echo");

        response.Status.Should().Be(200);
        response.StatusText.Should().Be("OK");
        (await response.BodyAsync()).Length.Should().BeGreaterThan(0);
        (await response.FinishedAsync()).Should().BeNull();
        response.Request.ResourceType.Should().Be("fetch");
        response.Request.IsNavigationRequest.Should().BeFalse();
        await Expect(Id("result-echo")).ToHaveTextAsync("hello (5 characters, echo #1)");
    }
```

### Add a header to every request, or take the context offline

`Page.SetExtraHTTPHeadersAsync(...)` - also on the context, and as the context option `ExtraHTTPHeaders` - adds headers to every request; a page header wins over the context's of the same name. `Context.SetOfflineAsync(true)` makes navigations and fetches fail, and `navigator.onLine` false, until it is set back:

```csharp
    [Fact]
    public async Task SetExtraHTTPHeadersAsync_adds_a_header_to_every_request()
    {
        await Page.SetExtraHTTPHeadersAsync(new Dictionary<string, string> { ["X-Test-Run"] = "control-gallery" });
        await Page.GotoAsync("/network");

        var request = await Page.RunAndWaitForRequestAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync(), "**/api/network/fast");

        (await request.HeaderValueAsync("x-test-run")).Should().Be("control-gallery");
        (await request.AllHeadersAsync())["x-test-run"].Should().Be("control-gallery");
    }

    [Fact]
    public async Task SetOfflineAsync_makes_backend_calls_fail_until_the_context_is_online_again()
    {
        await Page.GotoAsync("/network");
        await Expect(Id("hub-state")).ToHaveTextAsync("Hub: Connected");

        await Context.SetOfflineAsync(true);
        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();
        await Expect(Id("result-fast")).ToContainTextAsync("error");

        await Context.SetOfflineAsync(false);
        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();
        await Expect(Id("result-fast")).ToHaveTextAsync("fast #1");
    }
```

The offline test waits for the page's hub to connect first, so the page is fully up before the network goes away. A navigation can also carry a Referer: `new PageGotoOptions { Referer = "..." }` is sent exactly as given, and fails when the extra headers already name a different one.

## The console and page errors

`Page.Console` (and `context.Console`), `WaitForConsoleMessageAsync` and `RunAndWaitForConsoleMessageAsync` give an `IConsoleMessage`: `Type` (`"log"`, `"debug"`, `"info"`, `"warning"`, `"error"`, ...), `Text`, `Location` (`url:line:column`), `Timestamp` and `Page`. `Page.PageError` reports an uncaught error's text and stack. `ConsoleMessagesAsync()` and `PageErrorsAsync()` give what arrived since the page's last new document:

```csharp
    [Fact]
    public async Task Console_messages_arrive_with_their_level()
    {
        var seen = new List<string>();
        Page.Console += (_, message) => seen.Add(message.Type + ": " + message.Text);
        await Page.GotoAsync("/network");

        var warning = await Page.RunAndWaitForConsoleMessageAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Warning to console" }).ClickAsync(),
            new() { Predicate = m => m.Text == "Gallery warning line" });
        warning.Type.Should().Be("warning");
        warning.Page.Should().BeSameAs(Page);

        await Page.GetByRole(AriaRole.Button, new() { Name = "Log to console" }).ClickAsync();
        await Page.GetByRole(AriaRole.Button, new() { Name = "Info to console" }).ClickAsync();
        var error = await Page.RunAndWaitForConsoleMessageAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Error to console" }).ClickAsync(),
            new() { Predicate = m => m.Text == "Gallery error line" });
        error.Type.Should().Be("error");

        seen.Should().Contain(new[] { "warning: Gallery warning line", "log: Gallery log line", "info: Gallery info line", "error: Gallery error line" });
        (await Page.ConsoleMessagesAsync()).Select(m => m.Text).Should().Contain("Gallery info line");
    }

    [Fact]
    public async Task An_uncaught_error_of_the_page_is_reported_as_a_page_error()
    {
        var raised = new TaskCompletionSource<string>();
        Page.PageError += (_, error) => raised.TrySetResult(error);
        await Page.GotoAsync("/network");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Throw an uncaught error" }).ClickAsync();

        var error = await raised.Task.WaitAsync(TimeSpan.FromSeconds(10), TestContext.Current.CancellationToken);
        error.Should().Contain("An uncaught error, thrown on purpose");
        (await Page.PageErrorsAsync()).Should().Contain(e => e.Contains("An uncaught error, thrown on purpose"));
        await Page.GetByRole(AriaRole.Button, new() { Name = "Fetch fast JSON" }).ClickAsync();
        await Expect(Id("result-fast")).ToHaveTextAsync("fast #1");
    }
```

`Text` is the console call's arguments joined with spaces - objects as `{a: 1}`, arrays as `[1, 2]`, no `%s` formatting. Notice that the second test also proves the page keeps working after the error. A failing test's `failure.txt` already holds the recent console lines - see [Canvas, audio and evidence](canvas-audio-and-evidence.md#the-evidence-a-failing-test-leaves).

## WebSockets

A page that talks over a WebSocket - a plain socket, or a SignalR hub's connection - is observed with `Page.RunAndWaitForWebSocketAsync(action, new() { Predicate = ... })`, or `WaitForWebSocketAsync` started before. The returned `IWebSocket` reports its traffic through `FrameSent`, `FrameReceived` and `Close`, and `IsClosed`:

```csharp
    [Fact]
    public async Task WebSocket_frames_sent_and_received_are_observed()
    {
        await Page.GotoAsync("/network");
        var socket = await Page.RunAndWaitForWebSocketAsync(
            () => Page.GetByRole(AriaRole.Button, new() { Name = "Connect WebSocket", Exact = true }).ClickAsync(),
            new() { Predicate = s => s.Url.EndsWith("/api/ws/echo", StringComparison.Ordinal) });
        var sent = new TaskCompletionSource<string>();
        var received = new TaskCompletionSource<string>();
        socket.FrameSent += (_, frame) => sent.TrySetResult(frame.Text);
        socket.FrameReceived += (_, frame) => received.TrySetResult(frame.Text);
        await Expect(Id("ws-state")).ToHaveTextAsync("WebSocket: open");

        await Page.GetByLabel("WebSocket message", new() { Exact = true }).FillAsync("ping from the test");
        await Page.GetByRole(AriaRole.Button, new() { Name = "Send over WebSocket" }).ClickAsync();

        (await sent.Task.WaitAsync(TimeSpan.FromSeconds(10), TestContext.Current.CancellationToken)).Should().Be("ping from the test");
        (await received.Task.WaitAsync(TimeSpan.FromSeconds(10), TestContext.Current.CancellationToken)).Should().Be("echo: ping from the test");
        await Expect(Id("ws-messages")).ToHaveTextAsync("echo: ping from the test");

        var closed = new TaskCompletionSource();
        socket.Close += (_, _) => closed.TrySetResult();
        await Page.GetByRole(AriaRole.Button, new() { Name = "Disconnect WebSocket" }).ClickAsync();
        await closed.Task.WaitAsync(TimeSpan.FromSeconds(10), TestContext.Current.CancellationToken);
        socket.IsClosed.Should().BeTrue();
        await Expect(Id("ws-state")).ToHaveTextAsync("WebSocket: closed");
    }

    [Fact]
    public async Task WaitForWebSocketAsync_returns_a_socket_the_page_opens_later()
    {
        await Page.GotoAsync("/network");
        await Expect(Id("hub-state")).ToHaveTextAsync("Hub: Connected");
        var waiting = Page.WaitForWebSocketAsync(new() { Predicate = s => s.Url.EndsWith("/api/ws/echo", StringComparison.Ordinal) });

        await Page.GetByRole(AriaRole.Button, new() { Name = "Connect WebSocket", Exact = true }).ClickAsync();

        var socket = await waiting;
        socket.IsClosed.Should().BeFalse();
        await Expect(Id("ws-state")).ToHaveTextAsync("WebSocket: open");
    }
```

`IWebSocket.Url` is the `ws:` or `wss:` address. WebSocket handshakes are not reported as requests. Frames, `Close`, `SocketError` and `IsClosed` work on Chrome and Edge; on Firefox they fail at the call, so there assert what the page SHOWS instead - the `ws-state` and `ws-messages` read-outs above.

## Live updates between two signed-in users

A feature where one user's action shows up live on another user's page - chat, presence, notifications over a SignalR hub - needs two users at once. Two browser contexts are two independent users with their own cookies: the test's own page, and a page in a second context from the base class's `NewContextAsync()`. Sign each in, open the same page in both, wait until both hubs are connected, then act in one and assert in the other:

```csharp
    [Fact]
    public async Task Two_signed_in_users_see_each_others_chat_messages_live()
    {
        await GallerySteps.SignInAsync(Page, GallerySteps.Alice);
        var bobContext = await NewContextAsync();
        var bob = await bobContext.NewPageAsync();
        await GallerySteps.SignInAsync(bob, GallerySteps.Bob);
        await Page.GotoAsync("/network");
        await bob.GotoAsync("/network");
        await Expect(Id("hub-state")).ToHaveTextAsync("Hub: Connected");
        await Expect(bob.GetByTestId("hub-state")).ToHaveTextAsync("Hub: Connected");
        await Expect(Id("chat-as")).ToHaveTextAsync("Sending as alice");

        await Page.GetByLabel("Chat message", new() { Exact = true }).FillAsync("Hello, Bob");
        await Page.GetByRole(AriaRole.Button, new() { Name = "Send to chat" }).ClickAsync();
        await Expect(bob.GetByTestId("chat-message")).ToHaveTextAsync(new[] { "#1 alice: Hello, Bob" });

        await bob.GetByLabel("Chat message", new() { Exact = true }).FillAsync("Hello, Alice");
        await bob.GetByRole(AriaRole.Button, new() { Name = "Send to chat" }).ClickAsync();
        await Expect(Id("chat-message")).ToHaveTextAsync(new[] { "#1 alice: Hello, Bob", "#2 bob: Hello, Alice" });

        var messages = (await BackendStateAsync()).GetProperty("chatMessages").EnumerateArray()
            .Select(m => m.GetProperty("author").GetString()).ToList();
        messages.Should().Equal("alice", "bob");
    }

    [Fact]
    public async Task A_visitor_who_is_not_signed_in_chats_as_guest()
    {
        await Page.GotoAsync("/network");
        await Expect(Id("hub-state")).ToHaveTextAsync("Hub: Connected");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Send to chat" }).ClickAsync();

        await Expect(Id("chat-message")).ToHaveTextAsync("#1 guest: Hello from a page");
        await Expect(Status).ToHaveTextAsync("Chat sent #1");
    }
```

> [!TIP]
> Wait for the hub's "Connected" read-out on BOTH pages before sending, so both pages are listening when the message goes out. The page publishes its connection state for exactly this reason - [Making pages testable](making-pages-testable.md) explains the habit.

The second context is closed by the base class after the test, and the backend's state confirms which authors the server recorded. `GallerySteps.SignInAsync` is a step the sample's test classes share; [Making pages testable](making-pages-testable.md#show-who-is-signed-in) shows it with the page's side. The hub itself is the subject of [06 - Live updates with SignalR](../06-live-updates-with-signalr.md).

## Sign-in and what the browser keeps

### Sign in through the page, and a refused sign-in

Authentication from the user's side: a wrong password is refused with a message, a right one signs in, and sign-out signs out. Fill the sign-in form by label, click "Sign in", assert the alert or the signed-in read-out, and confirm with the backend's state:

```csharp
[Collection(GalleryCollection.Name)]
public sealed class StateTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    [Fact]
    public async Task A_wrong_password_is_refused_with_a_message()
    {
        await Page.GotoAsync("/state");
        await Page.GetByLabel("User name").FillAsync("alice");
        await Page.GetByLabel("Password").FillAsync("not-her-password");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Sign in" }).ClickAsync();

        await Expect(Page.GetByRole(AriaRole.Alert)).ToHaveTextAsync("The user name or password is wrong.");
        await Expect(Id("signed-in-as")).ToHaveTextAsync("Not signed in");
        (await BackendStateAsync()).GetProperty("signIns").GetArrayLength().Should().Be(0);
    }

    [Fact]
    public async Task Signing_in_and_out_changes_who_the_pages_show()
    {
        await GallerySteps.SignInAsync(Page, GallerySteps.Alice);

        await Expect(Id("header-user")).ToHaveTextAsync("Signed in as Alice Example");
        (await BackendStateAsync()).GetProperty("signedInUsers")[0].GetString().Should().Be("alice");

        await Page.ReloadAsync();
        await Expect(Id("signed-in-as")).ToHaveTextAsync("Signed in as alice");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Sign out" }).ClickAsync();
        await Expect(Id("signed-in-as")).ToHaveTextAsync("Not signed in");
        await Expect(Id("header-user")).ToHaveTextAsync("Not signed in");
        await Expect(Page.GetByRole(AriaRole.Form, new() { Name = "Sign in" })).ToBeVisibleAsync();
    }
```

A reload keeps the user signed in: the session is a cookie, and the page asks the backend who is signed in when it starts. [11 - Security and sign-in](../11-security-and-sign-in.md) covers the backend's side.

### A preference that survives a reload

A setting the page keeps in `localStorage` must survive a reload and be clearable. The gallery keeps a favorite color under the key `gallery.preference`, from [state.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/state.rs):

```rust
            Section { title: "A preference in localStorage", id: "preference-section",
                fieldset { class: "flex gap-4", "data-testid": "preference-group",
                    legend { "Favourite colour" }
                    for value in ["red", "green", "blue"] {
                        label { key: "{value}", class: "flex items-center gap-1",
                            input {
                                r#type: "radio",
                                name: "preference",
                                "data-testid": "preference-{value}",
                                checked: preference() == value,
                                onchange: move |_| {
                                    if let Some(storage) = web::window().local_storage().ok().flatten() {
                                        let _ = storage.set_item(PREFERENCE_KEY, value);
                                    }
                                    preference.set(value.to_string());
                                    note(log, format!("Preference saved: {value}"));
                                },
                            }
                            "{value}"
                        }
                    }
                }
                p { class: READOUT, "data-testid": "preference-value",
                    if preference().is_empty() { "Preference: (none)" } else { "Preference: {preference}" }
                }
                button {
                    class: BUTTON,
                    "data-testid": "preference-clear",
                    onclick: move |_| {
                        if let Some(storage) = web::window().local_storage().ok().flatten() {
                            let _ = storage.remove_item(PREFERENCE_KEY);
                        }
                        preference.set(String::new());
                        note(log, "Preference cleared");
                    },
                    "Clear the preference"
                }
            }
```

The test changes the setting through the UI, reads the stored value with `EvaluateAsync<string>("localStorage.getItem('...')")`, reloads, and asserts the UI shows it again:

```csharp
    [Fact]
    public async Task A_preference_is_kept_in_local_storage_across_a_reload()
    {
        await Page.GotoAsync("/state");
        await Expect(Id("preference-value")).ToHaveTextAsync("Preference: (none)");

        await Page.GetByRole(AriaRole.Group, new() { Name = "Favourite colour" }).GetByLabel("green").CheckAsync();
        await Expect(Id("preference-value")).ToHaveTextAsync("Preference: green");
        (await Page.EvaluateAsync<string>("localStorage.getItem('gallery.preference')")).Should().Be("green");

        await Page.ReloadAsync();
        await Expect(Id("preference-value")).ToHaveTextAsync("Preference: green");
        await Expect(Page.GetByRole(AriaRole.Radio, new() { Name = "green" })).ToBeCheckedAsync();

        await Page.GetByRole(AriaRole.Button, new() { Name = "Clear the preference" }).ClickAsync();
        await Expect(Id("preference-value")).ToHaveTextAsync("Preference: (none)");
    }
```

Each test has a fresh context, so its `localStorage` starts empty and no clean-up between tests is needed.

### Cookies

`Context.CookiesAsync()` returns every cookie of the context, HttpOnly ones included - or, with one address or several, the cookies a request to that address would carry. `AddCookiesAsync` adds cookies (each with a `Url`, or a `Domain` and a `Path`; `Expires` in Unix seconds, -1 or absent for a session cookie), and `ClearCookiesAsync()` removes them, with optional `Name`, `Domain` and `Path` filters or their regular-expression forms:

```csharp
    [Fact]
    public async Task CookiesAsync_shows_the_session_cookie_and_the_page_cookie()
    {
        await GallerySteps.SignInAsync(Page, GallerySteps.Alice);

        await Page.GetByRole(AriaRole.Button, new() { Name = "Set the page cookie" }).ClickAsync();

        await Expect(Id("page-cookies")).ToHaveTextAsync("Cookies visible to the page: gallery_page_cookie");
        var cookies = await Context.CookiesAsync();
        var session = cookies.Single(c => c.Name == "gallery_session");
        session.HttpOnly.Should().BeTrue();
        session.Path.Should().Be("/api");
        session.SameSite.Should().Be(SameSiteAttribute.Strict);
        var page = cookies.Single(c => c.Name == "gallery_page_cookie");
        page.Value.Should().Be("yes");
        page.HttpOnly.Should().BeFalse();
        (await Context.CookiesAsync(BaseUrl + "/api/auth/session")).Select(c => c.Name).Should().Contain("gallery_session");
    }

    [Fact]
    public async Task AddCookiesAsync_and_ClearCookiesAsync_change_what_the_page_sees()
    {
        await Context.AddCookiesAsync(new[] { new Cookie { Name = "added_by_test", Value = "1", Url = BaseUrl } });
        await Page.GotoAsync("/state");
        await Expect(Id("page-cookies")).ToHaveTextAsync("Cookies visible to the page: added_by_test");

        await GallerySteps.SignInAsync(Page, GallerySteps.Bob);
        await Context.ClearCookiesAsync();
        await Page.ReloadAsync();

        await Expect(Id("signed-in-as")).ToHaveTextAsync("Not signed in");
        await Expect(Id("page-cookies")).ToHaveTextAsync("Cookies visible to the page: (none)");
        (await Context.CookiesAsync()).Should().BeEmpty();
    }
```

The page can never see its HttpOnly session cookie; the test can, and checks its flags. `CookiesAsync(url)` gives what a request to that address would carry - the session cookie's path is `/api`. A cookie set without SameSite reads back as Lax on Chrome and Edge and as None on Firefox (each browser's own default); the gallery's session cookie sets Strict itself, so the test holds everywhere.

### Start a new context from a saved sign-in state

Signing in through the UI in every test is slow. Save the state once and start new contexts from it: `Context.StorageStateAsync()` returns - and with `Path` also writes - the cookies and each origin's `localStorage` as JSON, and a context made with `StorageState = json` or `StorageStatePath = path` has them in place before its first page opens:

```csharp
    [Fact]
    public async Task A_new_context_starts_from_a_saved_sign_in_state()
    {
        await GallerySteps.SignInAsync(Page, GallerySteps.Alice);
        await Page.GetByLabel("blue").CheckAsync();
        await Expect(Id("preference-value")).ToHaveTextAsync("Preference: blue");

        var saved = await Context.StorageStateAsync();
        saved.Should().Contain("gallery_session").And.Contain("gallery.preference");

        var restored = await NewContextAsync(new() { StorageState = saved });
        var page = await restored.NewPageAsync();
        await page.GotoAsync("/state");

        await Expect(page.GetByTestId("signed-in-as")).ToHaveTextAsync("Signed in as alice");
        await Expect(page.GetByTestId("preference-value")).ToHaveTextAsync("Preference: blue");
    }

    [Fact]
    public async Task A_saved_sign_in_state_can_go_through_a_file()
    {
        var folder = Directory.CreateTempSubdirectory("control-gallery-");
        try
        {
            var path = Path.Combine(folder.FullName, "state.json");
            await GallerySteps.SignInAsync(Page, GallerySteps.Bob);
            await Context.StorageStateAsync(new() { Path = path });
            File.Exists(path).Should().BeTrue();

            var restored = await NewContextAsync(new() { StorageStatePath = path });
            var page = await restored.NewPageAsync();
            await page.GotoAsync("/network");

            await Expect(page.GetByTestId("header-user")).ToHaveTextAsync("Signed in as Bob Example");
            await Expect(page.GetByTestId("chat-as")).ToHaveTextAsync("Sending as bob");
        }
        finally
        {
            folder.Delete(true);
        }
    }
```

The saved JSON has this shape:

```text
{"cookies":[...],"origins":[{"origin":"...","localStorage":[{"name":"...","value":"..."}]}]}
```

`context.SetStorageStateAsync(path)` replaces an existing context's cookies and `localStorage`.

> [!WARNING]
> A saved state holds a live session cookie. Keep such files out of source control.

## What the page sees of the browser

### The fixed viewport, scale and color scheme

Every page that `PlayTestApplication` makes has a FIXED viewport at device scale 1, and the run's simulated operating-system theme as its color scheme. A test therefore gives the same answer on every machine, whatever its screen or desktop theme:

| Setting | Value |
| --- | --- |
| Viewport, landscape (default) | 1920 x 1080 CSS pixels |
| Viewport, portrait | 1080 x 1920 CSS pixels |
| Device scale | 1 |
| Color scheme | Light, unless the run asks for dark (`--theme dark`, `CODEBRIX_PLAYTEST_THEME`, `<CodeBrixPlayTestPreferredTheme>`) |

`screen.width`, `screen.height` and the screen orientation follow the viewport, and the scheme a page sees never follows the desktop's own theme. The gallery's Environment page shows what the browser reports:

```csharp
[Collection(GalleryCollection.Name)]
public sealed class EnvironmentTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    [Fact]
    public async Task Every_test_starts_landscape_at_scale_1_in_the_light_scheme()
    {
        await Page.GotoAsync("/environment");

        await Expect(Id("viewport-size")).ToHaveTextAsync("Viewport: 1920x1080");
        await Expect(Id("orientation")).ToHaveTextAsync("Orientation: landscape");
        await Expect(Id("pixel-ratio")).ToHaveTextAsync("Device pixel ratio: 1");
        await Expect(Id("color-scheme")).ToHaveTextAsync("Colour scheme: light");
        await Expect(Id("scheme-swatch")).ToHaveCSSAsync("background-color", "rgb(255, 255, 255)");
        Page.ViewportSize.Width.Should().Be(1920);
        Page.ViewportSize.Height.Should().Be(1080);
    }

    [Fact]
    public async Task SetViewportSizeAsync_turns_the_page_to_portrait()
    {
        await Page.GotoAsync("/environment");
        await Expect(Id("orientation")).ToHaveTextAsync("Orientation: landscape");

        await Page.SetViewportSizeAsync(1080, 1920);

        await Expect(Id("viewport-size")).ToHaveTextAsync("Viewport: 1080x1920");
        await Expect(Id("orientation")).ToHaveTextAsync("Orientation: portrait");
        await Expect(Id("environment-changes")).Not.ToHaveTextAsync("Changes seen: 0");
    }
```

`SetViewportSizeAsync(1080, 1920)` turns one page to portrait during a test. To make a whole test portrait, mark it `[PlayTestOrientation(ScreenOrientation.Portrait)]` - see [Getting started](getting-started.md). A context made with its own `ViewportSize` or `ColorScheme` overrides the fixed values.

### The dark color scheme

When the site follows `prefers-color-scheme`, test the dark variant with `Page.EmulateMediaAsync(new() { ColorScheme = ColorScheme.Dark })`. It switches one page; `Light` switches it back, and `ColorScheme.Null` returns it to its context's scheme. A context made with `ColorScheme = ColorScheme.Dark` starts dark. `ToHaveCSSAsync` checks the computed color:

```csharp
    [Fact]
    public async Task EmulateMediaAsync_switches_the_whole_site_to_the_dark_scheme_and_back()
    {
        await Page.GotoAsync("/environment");
        await Expect(Id("color-scheme")).ToHaveTextAsync("Colour scheme: light");

        await Page.EmulateMediaAsync(new() { ColorScheme = ColorScheme.Dark });

        await Expect(Id("color-scheme")).ToHaveTextAsync("Colour scheme: dark");
        await Expect(Id("scheme-swatch")).ToHaveCSSAsync("background-color", "rgb(0, 0, 0)");
        (await Page.EvaluateAsync<bool>("matchMedia('(prefers-color-scheme: dark)').matches")).Should().BeTrue();

        await Page.EmulateMediaAsync(new() { ColorScheme = ColorScheme.Light });
        await Expect(Id("color-scheme")).ToHaveTextAsync("Colour scheme: light");
    }

    [Fact]
    public async Task A_context_can_start_in_the_dark_scheme()
    {
        var dark = await NewContextAsync(new() { ColorScheme = ColorScheme.Dark });
        var page = await dark.NewPageAsync();

        await page.GotoAsync("/environment");

        await Expect(page.GetByTestId("color-scheme")).ToHaveTextAsync("Colour scheme: dark");
        await Expect(page.GetByTestId("viewport-size")).ToHaveTextAsync("Viewport: 1920x1080");
    }
```

`ColorScheme.NoPreference` works on Chrome and Edge, where pages then match the light scheme; on Firefox it fails with the capability message. The run-wide switch is `--theme dark`. The styling side - `dark:` variants that follow the visitor's setting - is in [09 - Components, forms and styling](../09-components-forms-and-styling.md).

### Language, time zone and permissions

The context options `Locale` (for example `"de-DE"`: `navigator.language`, Intl formatting and Accept-Language) and `TimezoneId` (for example `"Europe/Berlin"`) hold for the whole context and its popups. The gallery's Environment page formats one fixed instant in the browser's language and time zone, so the formatted text is assertable, from [environment.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/environment.rs):

```rust
    let navigator = window.navigator();
    let language = navigator.language().unwrap_or_default();
    let languages = navigator.languages().iter().filter_map(|l| l.as_string()).collect::<Vec<_>>().join(",");
    let format = js_sys::Intl::DateTimeFormat::new(&js_sys::Array::new(), &js_sys::Object::new());
    let time_zone = js_sys::Reflect::get(&format.resolved_options(), &JsValue::from_str("timeZone"))
        .ok()
        .and_then(|v| v.as_string())
        .unwrap_or_default();
    let options = js_sys::Object::new();
    let _ = js_sys::Reflect::set(&options, &JsValue::from_str("dateStyle"), &JsValue::from_str("full"));
    let _ = js_sys::Reflect::set(&options, &JsValue::from_str("timeStyle"), &JsValue::from_str("long"));
    let fixed_date = String::from(js_sys::Date::new(&JsValue::from_f64(FIXED_INSTANT_MS)).to_locale_string(&language, &options));
```

`Context.GrantPermissionsAsync(names)` grants browser permissions - optionally for one origin - and `ClearPermissionsAsync()` takes them away again:

```csharp
    [Fact]
    public async Task A_context_can_have_its_own_language_and_time_zone()
    {
        var german = await NewContextAsync(new() { Locale = "de-DE", TimezoneId = "Europe/Berlin" });
        var page = await german.NewPageAsync();

        await page.GotoAsync("/environment");

        await Expect(page.GetByTestId("language")).ToHaveTextAsync("Language: de-DE");
        await Expect(page.GetByTestId("time-zone")).ToHaveTextAsync("Time zone: Europe/Berlin");
        await Expect(page.GetByTestId("fixed-date")).ToContainTextAsync("15. März 2026");
        await Expect(page.GetByTestId("fixed-date")).ToContainTextAsync("13:00:00");
    }

    [Fact]
    public async Task GrantPermissionsAsync_grants_a_permission_the_page_can_read()
    {
        await Context.GrantPermissionsAsync(new[] { "geolocation" });

        await Page.GotoAsync("/environment");

        await Expect(Id("permission-geolocation")).ToHaveTextAsync("geolocation: granted");

        await Context.ClearPermissionsAsync();
        await Page.ReloadAsync();
        await Expect(Id("permission-geolocation")).Not.ToHaveTextAsync("geolocation: granted");
    }
```

The permission names PlayTest knows are `geolocation`, `notifications`, `camera`, `microphone`, `midi`, `midi-sysex`, `background-sync`, `ambient-light-sensor`, `accelerometer`, `gyroscope`, `magnetometer`, `clipboard-read`, `clipboard-write`, `payment-handler`, `storage-access`, `local-fonts`, `local-network-access`, `screen-wake-lock`, `persistent-storage` and `push`. The context option `Permissions` grants them from the start.

- **An unknown time zone fails at `NewContextAsync`**: "Invalid timezone ID: &lt;id&gt;". An unknown permission fails: "Unknown permission: &lt;name&gt;".
- **After `ClearPermissionsAsync`**, the page sees "prompt" again only after a reload.
- **Firefox applies a grant per origin** (a grant for every origin reaches each origin as pages navigate) and has no clipboard permissions - it needs none.
- **There is no geolocation emulation**: a test can grant the permission, not set a position.

### Evaluate an expression in the page

For a value only the page knows - a browser property, a storage entry, a media query - with no element showing it, `Page.EvaluateAsync<T>(expression)` evaluates a plain expression, or calls a function text with one argument. `locator.EvaluateAsync` gets the element, `EvaluateAllAsync` all matches. Results convert to `T` through System.Text.Json; the untyped form returns a `JsonElement?`:

```csharp
    [Fact]
    public async Task EvaluateAsync_runs_expressions_and_functions_in_the_page()
    {
        await Page.GotoAsync("/environment");
        await Expect(Id("viewport-size")).ToBeVisibleAsync();

        (await Page.EvaluateAsync<int>("1 + 2")).Should().Be(3);
        (await Page.EvaluateAsync<int>("window.innerWidth")).Should().Be(1920);
        (await Page.EvaluateAsync<string>("document.title")).Should().Be("Environment - Control Gallery");
        (await Page.EvaluateAsync<int>("value => value * 2", 21)).Should().Be(42);
        (await Page.EvaluateAsync("({ answer: 42 })")).Value.GetProperty("answer").GetInt32().Should().Be(42);
        (await Id("viewport-size").EvaluateAsync<string>("element => element.tagName")).Should().Be("P");
        var permissions = Page.Locator("[data-testid^='permission-']");
        await Expect(permissions).ToHaveCountAsync(4);
        (await permissions.EvaluateAllAsync<int>("elements => elements.length")).Should().Be(4);
    }
```

It works under the application's strict Content-Security-Policy, and promises are awaited. Use arrow functions: a non-arrow `function () { return this; }` sees a different `this` on Chrome and Edge than on Firefox. A thrown error or a rejected promise surfaces as `PlayTestException` with the page's message.

> [!NOTE]
> Do not reach for `EvaluateAsync` to read the frontend's model: the WebAssembly's state is not reachable from script. Let the page publish the state a test needs as text or attributes - [Making pages testable](making-pages-testable.md) shows how - and read the backend's state through its services.

## On Firefox

Firefox is driven over WebDriver BiDi, which covers less than the protocol Chrome and Edge speak. A call that needs something Firefox cannot do FAILS AT THE CALL with `PlayTestNotSupportedException` and the message "&lt;What&gt; is not supported on Firefox; this test cannot pass on Firefox." The cases this page meets:

| What | Calls that meet it |
| --- | --- |
| Reading WebSocket frames | `IWebSocket.FrameSent` / `FrameReceived` handlers |
| Observing when a WebSocket closes | `IWebSocket.Close` / `SocketError` handlers, `IsClosed` |
| Reading the body of an error page the browser does not display | `BodyAsync` / `TextAsync` / `JsonAsync` of a navigation's error response Firefox does not display (its status and headers work) |
| Emulating the "no-preference" color scheme | `ColorScheme.NoPreference` |

Two differences are not failures: a popup's very first request can occasionally slip past a CONTEXT route on Firefox (route on the popup page itself if that matters), and the default SameSite of a cookie differs, as described under [Cookies](#cookies).

## Pitfalls

- **Starting a wait after the action.** An event that already happened is missed; use the `RunAndWaitFor...` forms.
- **Expecting `RequestFailed` for a 404 or a 500.** An error status is a response.
- **Answering a routed request twice, or not at all.** Each handler answers each request exactly once.
- **Passing only the new header to `ContinueAsync`.** `Headers` replaces them all; copy `route.Request.Headers` first.
- **Sending a chat message before both hubs are connected.** Wait for both pages' connection read-outs.
- **Asserting a time-dependent text with "now".** Format a fixed instant, and set the context's locale and time zone.
- **Reading the frontend's model with `EvaluateAsync`.** Publish state as text or attributes instead.
- **Committing a saved sign-in state.** It holds a live session cookie.

---

**Where to go next**

- [Canvas, audio and evidence](canvas-audio-and-evidence.md) - pictures, sound, screenshots and what a failing test leaves
- [Making pages testable](making-pages-testable.md) - the endpoints, read-outs and backend state these tests rely on
- [BLUEPRINTS-PlayTest-NetworkAndRealTime.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-NetworkAndRealTime.md) and [BLUEPRINTS-PlayTest-StateAndEnvironment.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-StateAndEnvironment.md) - every recipe of this page, with the files they came from
- [12 - Testing your web application](../12-testing-your-web-application.md) - backend tests underneath the browser tests
