<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › [PlayTest](README.md) › Locators, actions and assertions</sub>

# Locators, actions and assertions

**This page covers the body of every browser test: opening an address of the application and checking where the browser is, finding elements the way a user and an assistive technology do, asserting on what the page shows with assertions that retry, and acting on controls with actions that wait until the control is ready.** Every example is a real test of the ControlGallery sample, whose pages exist to be tested, with the page code it drives where that helps. Reach for this page when a locator matches too much or too little, when an assertion fails on a page that looks right, or when you are tempted to add a fixed delay: the library already waits for more than you think.

The tests below run in ControlGallery's base class from [Getting started](getting-started.md#give-every-test-a-fresh-page): `Page` is the test's fresh page, `Id("x")` is `Page.GetByTestId("x")`, `Expect` forwards to `Assertions.Expect`, `BaseUrl` is the application's address without its trailing slash, and `Status` is the test class's locator for the page's status line, where every ControlGallery page writes what happened last. `Should()` is [SilverAssertions](../../libraries/SilverAssertions.md).

## The objects a test works with

| Object | What it is |
| --- | --- |
| `IBrowser` | One installed browser, launched by PlayTest and shared for the run |
| `IBrowserContext` | An isolated session in a browser - its own cookies, storage, permissions and downloads. Two contexts in one test are two independent users |
| `IPage` | One tab of a context. `app.NewPageAsync()` makes a fresh context with one page in it |
| `ILocator` | A description of how to find elements on a page; it finds nothing until it is used |

- Closing a page, context or browser twice is harmless. Any operation on a closed one fails with `PlayTestException` "Target page, context or browser has been closed".
- Pages, contexts and browsers raise events - a page's `Load`, `DOMContentLoaded`, `Close`, `Popup`, `Dialog`, `Download`, `FileChooser`, `Console`, `PageError`, `Request`, `Response` and `WebSocket` among them. Handlers run on PlayTest's own event queue, in the order the browser reported them; never block in one. The events are the subject of [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) and [Network, state and environment](network-state-and-environment.md).
- Only the main frame of a page is reachable.

## Opening pages and moving between them

### Open a page and check the response, title and address

`Page.GotoAsync(path)` resolves the path against the context's base address - the application's - waits for the load event and returns the main document's `IResponse`. Assertions on the page (`ToHaveTitleAsync`, `ToHaveURLAsync`) and on elements then retry until the frontend has rendered. From [NavigationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/NavigationTests.cs):

```csharp
    [Fact]
    public async Task GotoAsync_answers_the_home_page_with_status_200()
    {
        var response = await Page.GotoAsync("/");

        response.Status.Should().Be(200);
        response.Ok.Should().BeTrue();
        (await response.HeaderValueAsync("content-security-policy")).Should().Contain("script-src 'self' 'wasm-unsafe-eval'");
        await Expect(Page).ToHaveTitleAsync("Home - Control Gallery");
        await Expect(Page).ToHaveURLAsync(BaseUrl + "/");
        await Expect(Id("site-name")).ToHaveTextAsync("Control Gallery");
    }

    [Fact]
    public async Task GotoAsync_waits_for_the_load_state_it_is_asked_for()
    {
        var response = await Page.GotoAsync("/locators", new() { WaitUntil = WaitUntilState.DOMContentLoaded });
        response.Status.Should().Be(200);

        await Page.WaitForLoadStateAsync(LoadState.Load);
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Level = 1 })).ToHaveTextAsync("Locators");

        var markup = await Page.ContentAsync();
        markup.Should().Contain("<div id=\"main\"").And.Contain("data-testid=\"page-heading\"");
        Page.IsClosed.Should().BeFalse();
    }
```

The response's headers are the real ones: the first test checks the backend's Content-Security-Policy, which is there because the backend under test runs in Production. `ContentAsync()` returns the page's current markup, and `IsClosed` says whether the page was closed.

> [!IMPORTANT]
> A CodeBrix.WebPlatform frontend renders after the load event, because it is WebAssembly that starts once the document has loaded. Wait for what the user sees - the retrying assertions and the auto-waiting locators - not for load states. `WaitUntil` (`Load`, the default, `DOMContentLoaded`, `NetworkIdle` - 500 ms without a request - and `Commit`) and `WaitForLoadStateAsync` are there when a test needs them; `WaitForLoadStateAsync` returns at once if the state was already reached.

An HTTP error status (404, 500) is a completed navigation: the response is returned and nothing is thrown. Only an address that cannot be reached throws. `PageGotoOptions.Referer` sets the Referer header of the navigation.

### Follow links, go back and forward, and reload

Click links found by role inside the named navigation landmark, then assert the address with a regular expression; `GoBackAsync`, `GoForwardAsync` and `ReloadAsync` drive the browser's history. From [NavigationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/NavigationTests.cs):

```csharp
    [Fact]
    public async Task Navigation_link_changes_the_address_and_back_and_forward_follow_it()
    {
        await Page.GotoAsync("/");
        var navigation = Page.GetByRole(AriaRole.Navigation, new() { Name = "Main" });

        await navigation.GetByRole(AriaRole.Link, new() { Name = "Forms" }).ClickAsync();
        await Expect(Page).ToHaveURLAsync(new Regex("/forms$"));
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Level = 1 })).ToHaveTextAsync("Forms");

        await navigation.GetByRole(AriaRole.Link, new() { Name = "Clipboard" }).ClickAsync();
        await Expect(Page).ToHaveURLAsync(new Regex("/clipboard$"));

        await Page.GoBackAsync();
        await Expect(Page).ToHaveURLAsync(new Regex("/forms$"));
        await Expect(Page).ToHaveTitleAsync("Forms - Control Gallery");

        await Page.GoForwardAsync();
        await Expect(Page).ToHaveURLAsync(new Regex("/clipboard$"));
        Page.Url.Should().Be(BaseUrl + "/clipboard");
    }

    [Fact]
    public async Task ReloadAsync_loads_the_same_page_again()
    {
        await Page.GotoAsync("/actions");
        await Id("increment").ClickAsync();
        await Expect(Id("counter-value")).ToHaveTextAsync("Count: 1");

        var response = await Page.ReloadAsync();

        response.Status.Should().Be(200);
        await Expect(Page).ToHaveURLAsync(BaseUrl + "/actions");
        await Expect(Id("counter-value")).ToHaveTextAsync("Count: 0");
    }
```

- `GoBackAsync`, `GoForwardAsync` and `ReloadAsync` return the response, or null when there is no such history entry or the move stayed in the document - a router's in-page move. Assert the address and the page, not the response.
- A reload starts the frontend from scratch: the counter is back to 0. That makes a reload the way to prove what is, and is not, kept - a preference in local storage, a signed-in session (see [Network, state and environment](network-state-and-environment.md)).
- `Page.Url` is the current address, read without waiting. Prefer `Expect(Page).ToHaveURLAsync` where the address may still change.

### Wait for a page that moves on or loads late by itself

A page that redirects after a moment, or fills in once a slow backend call answers, must be waited for rather than guessed at with a delay. `WaitForURLAsync` takes a glob, a regular expression or a predicate and returns when the address matches. For a slow page, wait for a marker element the page shows once everything has arrived, with a longer time limit on that one assertion. From [NavigationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/NavigationTests.cs):

```csharp
    [Fact]
    public async Task Redirecting_page_moves_on_by_itself()
    {
        await Page.GotoAsync("/redirect");

        await Page.WaitForURLAsync("**/redirected");
        await Expect(Id("redirected-message")).ToHaveTextAsync("You were sent here by the redirecting page.");
        await Expect(Page).ToHaveTitleAsync("Redirected - Control Gallery");
    }

    [Fact]
    public async Task Slow_page_is_complete_once_the_backend_has_answered()
    {
        await Page.GotoAsync("/slow");

        await Expect(Id("slow-done")).ToBeVisibleAsync(new() { Timeout = 15000 });
        await Expect(Id("slow-data")).ToHaveTextAsync("Data: loaded after 1500 ms");
        await Expect(Id("slow-picture-state")).ToHaveTextAsync("Picture: loaded");
        await Expect(Page.GetByAltText("A picture the backend answers late")).ToBeVisibleAsync();
    }
```

The glob rules: `*` matches anything but `/`, `**` matches anything, `{a,b}` matches either, `\` escapes, and `?` is a literal; a relative glob uses the base address. A page that publishes "done" (here `slow-done`) once all its data has arrived gives the test one thing to wait for, and asserting each piece afterwards needs no more waiting - [Making pages testable](making-pages-testable.md) shows the page's side.

### Run one test over every page of the application

When every page shares conventions - a title, one level-1 heading, a description, a highlighted navigation link - one test can check them all. A plain xUnit `[Theory]` with one row per path works like any other test, and each row gets its own fresh page from the base class. From [NavigationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/NavigationTests.cs):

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

The same idea checks the home page's list of links - its count, its first and last, and one in between:

```csharp
    [Fact]
    public async Task Home_page_links_to_every_other_page()
    {
        await Page.GotoAsync("/");

        var pages = Page.GetByRole(AriaRole.List, new() { Name = "Pages" }).GetByRole(AriaRole.Link);
        await Expect(pages).ToHaveCountAsync(15);
        await Expect(pages.First).ToHaveTextAsync("Locators");
        await Expect(pages.Last).ToHaveTextAsync("Redirect");
        await Expect(pages.Nth(3)).ToHaveAttributeAsync("href", "/input");
    }
```

`Exact = true` on the link's name keeps "Actions" from matching any other link whose name contains it. The navigation is found by its landmark role and accessible name, so give each landmark a name in the page. To run a theory once per browser, use `[PlayTestTheory]` with `[PlayTestBrowser]` ([Getting started](getting-started.md#run-one-test-on-several-browsers)).

### Check the page-not-found route

An address the frontend's router does not know must show the application's own not-found page, with a way back. The backend serves the frontend for any address, so the status is 200 and the test asserts the page, not the status. From [NavigationTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/NavigationTests.cs):

```csharp
    [Fact]
    public async Task Unknown_address_shows_the_page_not_found()
    {
        var response = await Page.GotoAsync("/no-such-page");

        response.Status.Should().Be(200);
        await Expect(Id("not-found-path")).ToHaveTextAsync("There is no page at /no-such-page.");
        await Page.GetByRole(AriaRole.Link, new() { Name = "Go to the home page" }).ClickAsync();
        await Expect(Page).ToHaveURLAsync(BaseUrl + "/");
    }
```

The 200 belongs to the single-page application: the backend does not know the frontend's routes. A real 404 comes only from the API addresses, and it is a response like any other ([Network, state and environment](network-state-and-environment.md)). The frontend's side - one `Route` enum with a catch-all not-found page - is in [08 - The frontend: structure, routing and state](../08-the-frontend-structure-routing-and-state.md).

## Finding elements

A locator describes how to find elements; it is lazy, resolved again on every use, and holds nothing. The same `GetBy...` methods exist on `IPage` and on `ILocator`, where they search inside that element.

| Locator | Matches |
| --- | --- |
| `GetByRole(AriaRole.Button, new() { Name = "Save" })` | Elements with that role whose accessible name matches |
| `GetByText("Welcome back")` | Elements whose visible text matches |
| `GetByLabel("Email")` | Form fields by their `<label>`, `aria-label` or `aria-labelledby` |
| `GetByPlaceholder("Search")` | Fields by their `placeholder` |
| `GetByAltText("Logo")` | Pictures by their `alt` text |
| `GetByTitle("Close")` | Elements by their `title` attribute |
| `GetByTestId("save-button")` | The element whose `data-testid` is that value, exactly |
| `Locator("css selector")`, `locator.Locator(otherLocator)` | A CSS selector, or another locator inside this one |

Refine any of them with `Filter(new() { HasText, HasTextRegex, HasNotText, Has, HasNot, Visible })`, `First`, `Last`, `Nth(i)`, `And`, `Or` and `Describe("what it is")`.

Names and texts match a case-insensitive substring with white space collapsed, unless `Exact = true` asks for the whole text with its case. Regular expressions (`NameRegex`, `HasTextRegex` and the `Regex` overloads) are .NET's.

### Find elements by role and accessible name

The most robust way to find a control is the way an assistive technology announces it: its role - button, link, checkbox, heading - and its accessible name. The name comes from the text, an `aria-label` or a label, as the browser computes it. Role options such as `Pressed`, `Checked`, `Disabled`, `Expanded`, `Selected`, `Level` and `Description` narrow the match by state. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task GetByRole_name_matches_a_case_insensitive_substring_unless_exact()
    {
        await Page.GotoAsync("/locators");

        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Save" })).ToHaveCountAsync(3);
        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Save", Exact = true })).ToHaveAttributeAsync("data-testid", "save-exact");
        await Expect(Page.GetByRole(AriaRole.Button, new() { NameRegex = new Regex("^save$", RegexOptions.IgnoreCase) })).ToHaveCountAsync(2);

        await Page.GetByRole(AriaRole.Button, new() { Name = "Save as" }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Save as");
    }

    [Fact]
    public async Task GetByRole_uses_the_accessible_name_with_white_space_collapsed_and_aria_label()
    {
        await Page.GotoAsync("/locators");

        var spaced = Page.GetByRole(AriaRole.Button, new() { Name = "Extra spaces", Exact = true });
        await Expect(spaced).ToHaveAccessibleNameAsync("Extra spaces");
        await Expect(spaced).ToHaveTextAsync("Extra spaces");

        var icon = Page.GetByRole(AriaRole.Button, new() { Name = "Close panel" });
        await Expect(icon).ToHaveTextAsync("X");
        await icon.ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Close panel");
    }

    [Fact]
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

What the page gives the icon button - the text "X" and the name "Close panel" - from [locators.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/locators.rs):

```rust
                    button { class: BUTTON, "data-testid": "icon-button", "aria-label": "Close panel", onclick: click("Close panel"), "X" }
```

- "Save" matches "Save", "Save as" and "save" - three buttons. `Exact = true` matches only the whole name with its case. Choose `Exact` whenever one name is the start of another.
- Role queries leave hidden elements out unless `IncludeHidden = true` (see [Hidden elements and missing ones](#hidden-elements-and-missing-ones)).
- On Firefox, a substring, any-case or regular-expression name is matched in two steps: on a name the library computes, which the browser then confirms. An element whose name the two compute differently is then not found; use `Exact = true` there, which is the browser's own match. A password input is found by role `textbox` on Firefox only through its name.

Prefer `GetByRole` for controls and `GetByTestId` for read-outs, canvases and containers. Text changes with wording; roles and names are part of the page's accessibility contract, and test ids are part of its testing contract. [Making pages testable](making-pages-testable.md) shows how ControlGallery gives every control all three.

### Find elements by their visible text

For non-interactive content - a message, a paragraph, a piece of text without a label - that has no role worth naming, `GetByText` matches a case-insensitive substring with white space collapsed, the whole text with `Exact = true`, or a `Regex`. Text split across nested elements still matches. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task GetByText_matches_substrings_exact_text_and_regular_expressions()
    {
        await Page.GotoAsync("/locators");

        await Expect(Page.GetByText("Hello, gallery")).ToBeVisibleAsync();
        await Expect(Page.GetByText("hello, GALLERY")).ToBeVisibleAsync();
        await Expect(Page.GetByText("hello, GALLERY", new() { Exact = true })).ToHaveCountAsync(0);
        await Expect(Page.GetByText(new Regex(@"Unique text \d+"))).ToHaveTextAsync("Unique text 42");
        await Expect(Page.GetByText("Nested bold text")).ToHaveAttributeAsync("data-testid", "text-nested");
    }
```

### Find form fields by their label, placeholder, alternative text or title

`GetByLabel` matches a `<label for>`, a wrapping `<label>`, `aria-label` and `aria-labelledby`. `GetByPlaceholder`, `GetByAltText` and `GetByTitle` match the `placeholder`, `alt` and `title` attributes - a substring, case-insensitive, unless `Exact`. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task GetByLabel_finds_inputs_labelled_four_ways()
    {
        await Page.GotoAsync("/locators");

        await Page.GetByLabel("Search query").FillAsync("engines");
        await Page.GetByLabel("City").FillAsync("London");

        await Expect(Page.GetByRole(AriaRole.Searchbox, new() { Name = "Search query" })).ToHaveValueAsync("engines");
        await Expect(Id("label-labelledby")).ToHaveValueAsync("London");
    }

    [Fact]
    public async Task GetByPlaceholder_GetByAltText_and_GetByTitle_find_their_elements()
    {
        await Page.GotoAsync("/locators");

        await Page.GetByPlaceholder("Type a nickname").FillAsync("Countess");
        await Expect(Id("placeholder-input")).ToHaveValueAsync("Countess");

        var picture = Page.GetByAltText("Gallery picture: a blue square");
        await Expect(picture).ToHaveAttributeAsync("width", "64");
        await Expect(Page.GetByRole(AriaRole.Img, new() { Name = "Gallery picture: a blue square with an orange circle" })).ToBeVisibleAsync();

        await Expect(Page.GetByTitle("A title attribute")).ToHaveTextAsync("Text with a title");
    }
```

The four kinds of label on the page, from [locators.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/locators.rs):

```rust
            Section { title: "Labels", id: "labels-section",
                div { class: "flex flex-col gap-2",
                    div {
                        label { r#for: "first-name", class: "mr-2", "First name" }
                        input { id: "first-name", class: INPUT, "data-testid": "label-for", r#type: "text" }
                    }
                    label { class: "flex items-center gap-2",
                        "Last name"
                        input { class: INPUT, "data-testid": "label-wrapping", r#type: "text" }
                    }
                    input { class: INPUT, "data-testid": "label-aria", "aria-label": "Search query", r#type: "search" }
                    div {
                        span { id: "city-label", class: "mr-2", "City" }
                        input { class: INPUT, "data-testid": "label-labelledby", "aria-labelledby": "city-label", r#type: "text" }
                    }
                }
```

A field with only a placeholder has no label, and `GetByLabel` will not find it. Give every field a real label: tests and screen readers both benefit.

### Find elements by test id or CSS selector

When an element has no useful role or text - a read-out line, a canvas, a container - or when a locator must survive wording changes, `GetByTestId("x")` finds `data-testid="x"` exactly (or by a `Regex`), and `Page.Locator("css")` takes a CSS selector, with an optional `css=` prefix. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task GetByTestId_and_css_locators_find_their_elements()
    {
        await Page.GotoAsync("/locators");

        await Expect(Page.GetByTestId("by-test-id")).ToHaveTextAsync("Found by test id");
        await Expect(Page.GetByTestId(new Regex("^by-test"))).ToHaveCountAsync(1);
        await Expect(Page.Locator("#css-target-id")).ToHaveTextAsync("Found by CSS");
        await Expect(Page.Locator(".css-target")).ToHaveIdAsync("css-target-id");
        await Expect(Page.Locator("css=div.css-target")).ToHaveClassAsync("css-target");
        await Expect(Page.Locator("[data-testid='names-section'] button")).ToHaveCountAsync(6);
    }
```

> [!WARNING]
> Selector strings are CSS only. `text=`, `xpath=`, `>>` and CSS extensions such as `:has-text()` or `:visible` fail with a message. Use the `GetBy...` locators, `Filter` and chaining instead.

The test id attribute is `data-testid` unless `playTest.Selectors.SetTestIdAttribute("data-test")` changes it, for locators made afterwards.

### Reach into an open shadow root

The `GetBy...` locators find elements inside open shadow roots without anything extra - a web component, or a shadow root made from Rust through web-sys, as ControlGallery does. A CSS selector is matched in the document and in each open shadow root, so `[data-testid='shadow-text']` finds an element inside one. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task Locators_reach_into_an_open_shadow_root()
    {
        await Page.GotoAsync("/locators");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Shadow button" }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Shadow button");
        await Expect(Page.Locator("[data-testid='shadow-text']")).ToContainTextAsync("Text inside the shadow root");
        await Expect(Page.GetByTestId("shadow-button")).ToHaveTextAsync("Shadow button");
    }
```

One CSS selector cannot span the shadow boundary: its parts must all lie in one tree, so `#shadow-host span` matches nothing. Chain from the host instead - `page.Locator("#host").Locator("button")` reaches into the host's shadow tree - or use the `GetBy...` locators. Closed shadow roots are never reached.

### Several matches: strict mode, First, Last and Nth

Locators are strict. An action or a single-element read fails at once - not after the time limit - when several elements match, with "strict mode violation" and the matches listed. `First`, `Last` and `Nth(i)` pick one; `CountAsync`, `AllAsync`, `AllInnerTextsAsync`, `AllTextContentsAsync` and `EvaluateAllAsync` work on all of them. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task Several_matches_break_strict_mode_until_first_last_or_nth_picks_one()
    {
        await Page.GotoAsync("/locators");
        var duplicates = Page.GetByRole(AriaRole.Button, new() { Name = "Duplicate" });
        await Expect(duplicates).ToHaveCountAsync(3);
        (await duplicates.CountAsync()).Should().Be(3);

        Func<Task> click = () => duplicates.ClickAsync();
        await click.Should().ThrowAsync<PlayTestException>().WithMessage("*strict mode violation*");

        await duplicates.First.ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Duplicate 1");
        await duplicates.Last.ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Duplicate 3");
        await duplicates.Nth(1).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Duplicate 2");
    }
```

`Nth` counts from 0, and a negative index counts from the end. Strictness is a feature: a test that silently clicked the first of several buttons would pass for the wrong reason. Narrow the locator - by name, by filter, by chaining from a container - before reaching for `First`. The page's selector shortcuts (`Page.ClickAsync("css")` and its relatives) take the first match instead, unless the call's `Strict = true` or the context's `StrictSelectors = true`; prefer locators.

### Narrow a list with Filter

`locator.Filter(new() { ... })` keeps the matches that have (`HasText`, `HasTextRegex`, `Has`) or do not have (`HasNotText`, `HasNot`) a text or an inner element; `Visible = true` keeps the visible ones. The result is a locator, so it chains on. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task Filter_by_text_and_by_child_picks_one_card()
    {
        await Page.GotoAsync("/locators");
        var cards = Page.GetByRole(AriaRole.List, new() { Name = "Products" }).GetByRole(AriaRole.Listitem);
        await Expect(cards).ToHaveCountAsync(3);

        await cards.Filter(new() { HasText = "Banana" }).GetByRole(AriaRole.Button, new() { Name = "Add to cart" }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Add to cart (Banana)");

        await cards.Filter(new() { Has = Page.GetByRole(AriaRole.Heading, new() { Name = "Cherry" }) }).GetByRole(AriaRole.Button).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Add to cart (Cherry)");

        await Expect(cards.Filter(new() { HasTextRegex = new Regex(@"Price [13]\.00") })).ToHaveCountAsync(2);
        await Expect(cards.Filter(new() { HasNotText = "Apple" })).ToHaveCountAsync(2);
        await Expect(cards.Filter(new() { HasNot = Page.GetByText("Price 0.50") })).ToHaveCountAsync(2);
        await Expect(Page.GetByTestId("product-card").Filter(new() { HasText = "Apple" }).GetByRole(AriaRole.Heading)).ToHaveTextAsync("Apple");
    }
```

The cards the page renders, from [locators.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/locators.rs):

```rust
                ul { class: "grid grid-cols-3 gap-2", "aria-label": "Products",
                    for (name, price) in [("Apple", "1.00"), ("Banana", "0.50"), ("Cherry", "3.00")] {
                        li { key: "{name}", class: "rounded border border-slate-300 p-2 dark:border-slate-700", "data-testid": "product-card",
                            h3 { class: "font-semibold", "{name}" }
                            p { "Price {price}" }
                            button {
                                class: BUTTON,
                                "data-testid": "add-to-cart-{name}",
                                onclick: move |_| note(log, format!("Clicked: Add to cart ({name})")),
                                "Add to cart"
                            }
                        }
                    }
                }
```

`Has` and `HasNot` take a locator that is matched inside each candidate: `Page.GetByRole(AriaRole.Heading, ...)` here means "a card that holds this heading", not a heading anywhere on the page. Naming the list (`aria-label`) is what lets the test find it by role.

### Combine and chain locators

`a.And(b)` matches elements both match, `a.Or(b)` matches either, and `container.Locator(other)` and `container.GetBy...` look inside a container. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task And_Or_and_chained_locators_combine()
    {
        await Page.GotoAsync("/locators");

        await Expect(Page.GetByRole(AriaRole.Button).And(Page.GetByTestId("save-as"))).ToHaveTextAsync("Save as");
        await Expect(Page.GetByTestId("no-such-element").Or(Page.GetByTestId("save-exact"))).ToHaveTextAsync("Save");
        await Expect(Id("css-section").Locator(Page.GetByText("Found by CSS"))).ToBeVisibleAsync();
        await Expect(Id("css-section").GetByTestId("by-test-id")).ToHaveTextAsync("Found by test id");
        await Expect(Id("names-section").GetByRole(AriaRole.Button)).ToHaveCountAsync(6);
    }
```

`Or` is the way to wait for one of two outcomes - for example a drawn canvas or its fallback message ([Canvas, audio and evidence](canvas-audio-and-evidence.md)). If both can be present at once, the strict rule applies.

### Find headings, list items and table cells

Structured content has roles of its own: `GetByRole(AriaRole.Heading, new() { Level = n })` per heading level, `AriaRole.List` with `AriaRole.Listitem` for lists, and `AriaRole.Table`, `Row`, `Columnheader` and `Cell` for tables. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task GetByRole_level_finds_headings_of_each_level()
    {
        await Page.GotoAsync("/locators");

        await Expect(Page.GetByRole(AriaRole.Heading, new() { Level = 1 })).ToHaveTextAsync("Locators");
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Level = 2, Name = "Level two heading" })).ToHaveAttributeAsync("data-testid", "heading-2");
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Level = 3, Name = "Level three heading" })).ToBeVisibleAsync();
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Level = 4 })).ToHaveTextAsync("Level four heading");
        await Expect(Id("heading-3")).ToHaveRoleAsync(AriaRole.Heading);
    }

    [Fact]
    public async Task List_items_read_as_a_list_of_texts()
    {
        await Page.GotoAsync("/locators");
        var fruits = Page.GetByRole(AriaRole.List, new() { Name = "Fruits" }).GetByRole(AriaRole.Listitem);

        await Expect(fruits).ToHaveTextAsync(new[] { "Apple", "Banana", "Cherry" });
        await Expect(fruits).ToContainTextAsync(new[] { "Ban", "Che" });
        (await fruits.AllTextContentsAsync()).Should().Equal("Apple", "Banana", "Cherry");
        (await fruits.AllInnerTextsAsync()).Should().Equal("Apple", "Banana", "Cherry");
        (await fruits.AllAsync()).Should().HaveCount(3);
    }

    [Fact]
    public async Task Table_rows_cells_and_column_headers_are_found_by_role()
    {
        await Page.GotoAsync("/locators");
        var table = Page.GetByRole(AriaRole.Table, new() { Name = "Scores" });

        await Expect(table.GetByRole(AriaRole.Row)).ToHaveCountAsync(4);
        await Expect(table.GetByRole(AriaRole.Columnheader)).ToHaveTextAsync(new[] { "Name", "Score" });
    }
```

`ToHaveTextAsync(string[])` expects exactly those texts in that order; `ToContainTextAsync(string[])` expects an ordered subsequence. Name lists and tables with `aria-label` so that a page with several of them stays addressable by role.

### Hidden elements and missing ones

A test that proves something is not shown must know the difference between hidden - by `display` or `visibility` - and not in the page at all. `ToBeHiddenAsync` and `Not.ToBeVisibleAsync` hold for both; `ToBeAttachedAsync` tells "in the page" from "not in the page". Role queries leave hidden elements out unless `IncludeHidden = true`, and `Filter(new() { Visible = true })` does the same for any locator. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task Hidden_elements_are_hidden_and_left_out_of_role_queries_unless_asked_for()
    {
        await Page.GotoAsync("/locators");

        await Expect(Id("hidden-display")).ToBeHiddenAsync();
        await Expect(Id("hidden-display")).ToBeAttachedAsync();
        await Expect(Id("hidden-visibility")).Not.ToBeVisibleAsync();
        (await Id("hidden-visibility").IsHiddenAsync()).Should().BeTrue();
        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Hidden by display" })).ToHaveCountAsync(0);
        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Hidden by display", IncludeHidden = true })).ToHaveCountAsync(1);
        await Expect(Page.Locator("button").Filter(new() { HasText = "Hidden by" })).ToHaveCountAsync(2);
        await Expect(Page.Locator("button").Filter(new() { HasText = "Hidden by", Visible = true })).ToHaveCountAsync(0);
        await Expect(Page.GetByText("Hidden from assistive technology")).ToBeVisibleAsync();
        await Expect(Page.GetByTestId("no-such-element")).Not.ToBeAttachedAsync();
    }
```

- A missing element fails most assertions, also with `Not`. The presence and visibility assertions - `ToBeHiddenAsync`, `Not.ToBeVisibleAsync`, `ToBeAttachedAsync(new() { Attached = false })` and `Not.ToBeInViewportAsync` - decide by themselves.
- `aria-hidden` content is still visible to the eye: `GetByText` finds it and `ToBeVisibleAsync` holds.
- `IncludeHidden = true` fails on Firefox with its capability message, so this test is one that cannot pass there ([What Firefox cannot do](getting-started.md#what-firefox-cannot-do)).

### Disabled and read-only controls

`ToBeDisabledAsync`, `ToBeEnabledAsync` and `ToBeEditableAsync` (with `Not`) assert a control's state with retries; `IsEnabledAsync`, `IsDisabledAsync` and `IsEditableAsync` read it once. The role option `Disabled = true` finds a control only in that state. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task Disabled_and_read_only_controls_report_their_state()
    {
        await Page.GotoAsync("/locators");

        var disabled = Page.GetByRole(AriaRole.Button, new() { Name = "Disabled action", Disabled = true });
        await Expect(disabled).ToBeDisabledAsync();
        (await disabled.IsEnabledAsync()).Should().BeFalse();
        (await disabled.IsDisabledAsync()).Should().BeTrue();

        var readOnly = Page.GetByRole(AriaRole.Textbox, new() { Name = "Read only field" });
        await Expect(readOnly).ToBeEnabledAsync();
        await Expect(readOnly).Not.ToBeEditableAsync();
        (await readOnly.IsEditableAsync()).Should().BeFalse();
        await Expect(readOnly).ToHaveValueAsync("Read only value");
        (await readOnly.InputValueAsync()).Should().Be("Read only value");
    }
```

A read-only field is enabled but not editable: assert both when both matter.

### Read values from an element

When a test needs a value to compute with - a number to parse, a text to compare - rather than a state to wait for, the reads return the value at that moment: `TextContentAsync`, `InnerTextAsync`, `InnerHTMLAsync`, `InputValueAsync`, `GetAttributeAsync` (null when the attribute is absent), `IsVisibleAsync`, `IsHiddenAsync`, `IsEnabledAsync`, `IsDisabledAsync`, `IsCheckedAsync`, `IsEditableAsync`, `BoundingBoxAsync` and `CountAsync`. From [LocatorTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/LocatorTests.cs):

```csharp
    [Fact]
    public async Task Read_methods_return_text_attributes_and_markup()
    {
        await Page.GotoAsync("/locators");
        var nested = Id("text-nested");

        (await nested.TextContentAsync()).Should().Be("Nested bold text");
        (await nested.InnerTextAsync()).Should().Be("Nested bold text");
        (await nested.InnerHTMLAsync()).Should().Contain("<strong>bold</strong>");
        (await Id("gallery-picture").GetAttributeAsync("alt")).Should().Be("Gallery picture: a blue square with an orange circle");
        (await Id("gallery-picture").GetAttributeAsync("no-such-attribute")).Should().BeNull();
        (await nested.IsVisibleAsync()).Should().BeTrue();
        (await Id("hidden-display").IsVisibleAsync()).Should().BeFalse();
    }
```

A read does not retry. Use it after a retrying assertion has established the state, or use the retrying assertion itself (`ToHaveTextAsync`, `ToHaveAttributeAsync`) when the value may still change. For what only script can see, `page.EvaluateAsync<T>(...)` evaluates an expression in the page ([Network, state and environment](network-state-and-environment.md)).

## Asserting what the page shows

```csharp
    using static CodeBrix.WebPlatform.PlayTest.Assertions;

    await Expect(page.GetByTestId("status")).ToHaveTextAsync("Saved");
    await Expect(page.GetByRole(AriaRole.Button, new() { Name = "Save" })).ToBeEnabledAsync();
    await Expect(page.GetByRole(AriaRole.Listitem)).ToHaveCountAsync(3);
    await Expect(page).ToHaveURLAsync(new Regex("/orders/\\d+$"));
    await Expect(page).ToHaveTitleAsync("Orders");
    await Expect(page.GetByText("Loading")).Not.ToBeVisibleAsync();
    await Expect(page.GetByTestId("total"), "the basket total").ToContainTextAsync("12.50");
```

Those lines, from the package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt), show the whole shape. Every assertion retries until it holds or its time limit - 5 s by default - runs out, and then throws `PlayTestAssertionException` with the author's message (`Expect(x, message)`), what was expected, the locator, what was last seen, the time limit and the call log.

| Kind | Assertions |
| --- | --- |
| Presence and visibility | `ToBeAttachedAsync`, `ToBeVisibleAsync`, `ToBeHiddenAsync`, `ToBeInViewportAsync` |
| State | `ToBeCheckedAsync`, `ToBeDisabledAsync`, `ToBeEnabledAsync`, `ToBeEditableAsync`, `ToBeEmptyAsync`, `ToBeFocusedAsync` |
| Text and value | `ToHaveTextAsync`, `ToContainTextAsync`, `ToHaveValueAsync`, `ToHaveValuesAsync` |
| Markup and style | `ToHaveAttributeAsync`, `ToHaveClassAsync`, `ToContainClassAsync`, `ToHaveIdAsync`, `ToHaveCSSAsync`, `ToHaveJSPropertyAsync` |
| Accessibility | `ToHaveRoleAsync`, `ToHaveAccessibleNameAsync`, `ToHaveAccessibleDescriptionAsync`, `ToHaveAccessibleErrorMessageAsync` |
| Count | `ToHaveCountAsync` |
| The page | `ToHaveTitleAsync`, `ToHaveURLAsync` |

Every assertion has a `Not` form. Several matching elements fail a single-element assertion at once (strict mode); `ToHaveCountAsync` and the list forms of `ToHaveTextAsync`, `ToContainTextAsync`, `ToHaveClassAsync` and `ToContainClassAsync` (one entry per element) work on all matches. Texts are compared with white space collapsed.

Assert user-interface state with the retrying `Expect`; assert values - a number you computed, a JSON property, a response status - with your value-assertion library, such as SilverAssertions' `Should()`. A one-shot read straight after an action sees the moment, not the outcome.

### Text: strings, regular expressions, lists and options

`ToHaveTextAsync` checks the whole text and `ToContainTextAsync` a part. Both take a string, a .NET `Regex`, or an array for a list of elements, and the options `IgnoreCase` and `UseInnerText` (the rendered text). From [AssertionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/AssertionTests.cs):

```csharp
    [Fact]
    public async Task Text_assertions_take_strings_regular_expressions_lists_and_options()
    {
        await Page.GotoAsync("/locators");
        var hello = Id("text-hello");

        await Expect(hello).ToHaveTextAsync(new Regex("^Hello, \\w+$"));
        await Expect(hello).ToHaveTextAsync("HELLO, GALLERY", new() { IgnoreCase = true });
        await Expect(hello).ToContainTextAsync("gallery");
        await Expect(hello).ToContainTextAsync(new Regex("gal+ery"));
        await Expect(hello).ToContainTextAsync("Hello", new() { UseInnerText = true });
        await Expect(hello).Not.ToHaveTextAsync("Hello");
        await Expect(hello).Not.ToContainTextAsync("Goodbye");
        await Expect(Page.GetByRole(AriaRole.List, new() { Name = "Fruits" }).GetByRole(AriaRole.Listitem))
            .ToHaveTextAsync(new[] { new Regex("^A"), new Regex("^B"), new Regex("^C") });
        await Expect(Page.GetByRole(AriaRole.List, new() { Name = "Fruits" }).GetByRole(AriaRole.Listitem))
            .ToContainTextAsync(new[] { new Regex("pp"), new Regex("err") });
    }
```

`ToHaveTextAsync("Hello")` fails for "Hello, gallery": a string means the whole text. Use `ToContainTextAsync` for a part. A list form checks every match - exact count and order for `ToHaveTextAsync`, an ordered subsequence for `ToContainTextAsync`.

### Attributes, classes, ids and computed styles

`ToHaveAttributeAsync`, `ToHaveClassAsync` (the whole class attribute), `ToContainClassAsync` (some classes, in any order), `ToHaveIdAsync` and `ToHaveCSSAsync` (the computed value) take strings or regular expressions; the class assertions also take a list, one entry per matched element. From [AssertionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/AssertionTests.cs):

```csharp
    [Fact]
    public async Task Attribute_class_id_and_css_assertions_take_regular_expressions_and_lists()
    {
        await Page.GotoAsync("/locators");
        var target = Page.Locator(".css-target");
        var save = Id("save-exact");

        await Expect(target).ToHaveIdAsync(new Regex("^css-target"));
        await Expect(target).ToHaveClassAsync(new Regex("css-"));
        await Expect(Page.Locator("#css-target-id, [data-testid='by-test-id']")).ToHaveClassAsync(new[] { "", "css-target" });
        await Expect(save).ToContainClassAsync("rounded-md");
        await Expect(save).ToContainClassAsync("text-sm rounded-md");
        await Expect(Page.Locator("[data-testid='save-exact'], [data-testid='save-as']")).ToContainClassAsync(new[] { "rounded-md", "bg-sky-700" });
        await Expect(save).Not.ToContainClassAsync("hidden");
        await Expect(save).ToHaveAttributeAsync("data-testid", new Regex("^save-"));
        await Expect(save).Not.ToHaveAttributeAsync("data-testid", "save-as");
        await Expect(save).ToHaveCSSAsync("cursor", new Regex("^(default|pointer)$"));
        await Expect(Id("hidden-display")).ToHaveCSSAsync("display", "none");
    }
```

Computed styles come back in the browser's form: colors as `rgb(...)`, sizes in `px`. Asserting Tailwind classes ties a test to styling, so prefer assertions on what the user sees, and keep class checks for state that only a class expresses - ControlGallery's highlighted navigation link, `font-semibold`, is one.

### Role, accessible name and state

`ToHaveRoleAsync`, `ToHaveAccessibleNameAsync` and the state assertions take option forms - `Enabled = false`, `Editable = false`, `Visible = false`, `Attached = false`, `Ratio = 1` - as well as `Not`. From [AssertionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/AssertionTests.cs):

```csharp
    [Fact]
    public async Task Role_name_count_and_state_assertions_take_options_and_Not()
    {
        await Page.GotoAsync("/locators");

        await Expect(Id("icon-button")).ToHaveRoleAsync(AriaRole.Button);
        await Expect(Id("icon-button")).ToHaveAccessibleNameAsync(new Regex("close", RegexOptions.IgnoreCase));
        await Expect(Id("icon-button")).ToHaveAccessibleNameAsync("CLOSE PANEL", new() { IgnoreCase = true });
        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Duplicate" })).Not.ToHaveCountAsync(2);
        await Expect(Id("disabled-button")).Not.ToBeEnabledAsync();
        await Expect(Id("disabled-button")).ToBeEnabledAsync(new() { Enabled = false });
        await Expect(Id("readonly-input")).ToBeEditableAsync(new() { Editable = false });
        await Expect(Id("hidden-display")).ToBeVisibleAsync(new() { Visible = false });
        await Expect(Id("no-such-element")).ToBeAttachedAsync(new() { Attached = false });
        await Expect(Id("label-for")).ToBeEmptyAsync();
        await Expect(Id("text-hello")).Not.ToBeEmptyAsync();
        await Expect(Id("text-hello")).ToBeInViewportAsync(new() { Ratio = 1 });
    }
```

An option form and `Not` say the same thing: `Not.ToBeEnabledAsync()` and `ToBeEnabledAsync(new() { Enabled = false })`. `ToHaveAccessibleNameAsync` with a regular expression or `IgnoreCase` fails on Firefox with the capability message; an exact name works there.

### The page's title and address

`Expect(Page).ToHaveTitleAsync` and `ToHaveURLAsync` take a string or a `Regex`, options such as `IgnoreCase`, and `Not`; `TitleAsync()` reads the title once. `ToHaveURLAsync(string)` expects that exact address, a relative one resolved against the base address. From [AssertionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/AssertionTests.cs):

```csharp
    [Fact]
    public async Task Page_assertions_take_regular_expressions_options_and_Not()
    {
        await Page.GotoAsync("/locators");

        await Expect(Page).ToHaveTitleAsync(new Regex("^Locators - "));
        await Expect(Page).Not.ToHaveTitleAsync("Home - Control Gallery");
        await Expect(Page).ToHaveURLAsync(new Regex("/locators$"));
        await Expect(Page).ToHaveURLAsync((BaseUrl + "/LOCATORS").ToUpperInvariant(), new() { IgnoreCase = true });
        await Expect(Page).Not.ToHaveURLAsync(new Regex("/forms$"));
        (await Page.TitleAsync()).Should().Be("Locators - Control Gallery");
    }
```

Each ControlGallery page sets its title to `<Page> - Control Gallery` through the platform's `set_title`, a script-free call the Content-Security-Policy allows, so the title is a reliable "this page has rendered" signal.

### Wait for an element to appear, go hidden or leave the page

When a step must wait for an element's state without asserting on its content - an overlay removed before a screenshot, say - `locator.WaitForAsync()` waits for the element to be visible, and `State = WaitForSelectorState.Attached`, `Detached` or `Hidden` waits for the other states. From [AssertionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/AssertionTests.cs):

```csharp
    [Fact]
    public async Task WaitForAsync_waits_for_an_element_to_appear_and_to_go()
    {
        await Page.GotoAsync("/actions");

        await Id("appears-later").WaitForAsync();
        (await Id("appears-later").IsVisibleAsync()).Should().BeTrue();

        await Id("overlay").WaitForAsync(new() { State = WaitForSelectorState.Detached });
        await Id("hidden-display-nowhere").WaitForAsync(new() { State = WaitForSelectorState.Hidden });
        await Id("far-button").WaitForAsync(new() { State = WaitForSelectorState.Attached });
        await Expect(Id("overlay")).Not.ToBeAttachedAsync();
    }
```

In most tests a retrying assertion (`ToBeVisibleAsync`, `Not.ToBeAttachedAsync`) does the same and reads better; `WaitForAsync` fits helper code that must not assert.

### Give a locator a description for failure messages

`locator.Describe("what it is")` returns a locator whose `Description` is shown in messages and that otherwise behaves like the original, so a failure says "the Save button" rather than repeating a long locator. From [AssertionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/AssertionTests.cs):

```csharp
    [Fact]
    public async Task A_described_locator_keeps_its_description()
    {
        await Page.GotoAsync("/locators");

        var save = Page.GetByRole(AriaRole.Button, new() { Name = "Save", Exact = true }).Describe("the Save button");

        save.Description.Should().Be("the Save button");
        await save.ClickAsync();
        await Expect(Id("locators-status")).ToHaveTextAsync("Clicked: Save");
        await Expect(Id("locators-section-that-is-not-there").Or(save)).ToBeVisibleAsync();
    }
```

`Expect(locator, "message")` adds the author's own message to one assertion as well.

## Time limits

| Wait | Default | Changed by |
| --- | --- | --- |
| Actions and navigation | 30 s | The call's `Timeout` option; `page.SetDefaultTimeout` / `SetDefaultNavigationTimeout`, or the same on the context (the page wins; the navigation limit wins for navigation) |
| Assertions | 5 s | The call's `Timeout` option; `Assertions.SetDefaultExpectTimeout` |
| A browser launch | 180 s | `BrowserTypeLaunchOptions.Timeout` |

`0` means no limit. An action or navigation that runs out throws `System.TimeoutException` - "Timeout 30000ms exceeded." - with what was waited for and a call log of the operation's steps and of what the page did meanwhile: navigation, console and network. An assertion that runs out throws `PlayTestAssertionException`, a `PlayTestException`. From [ActionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ActionTests.cs):

```csharp
    [Fact]
    public async Task An_action_on_an_element_that_never_appears_times_out()
    {
        await Page.GotoAsync("/actions");

        Func<Task> click = () => Id("no-such-element").ClickAsync(new() { Timeout = 500 });

        await click.Should().ThrowAsync<TimeoutException>();
    }

    [Fact]
    public async Task An_assertion_that_never_comes_true_fails_after_its_timeout()
    {
        await Page.GotoAsync("/actions");

        Func<Task> expect = () => Expect(Id("no-such-element")).ToBeVisibleAsync(new() { Timeout = 500 });

        await expect.Should().ThrowAsync<PlayTestException>();
    }

    [Fact]
    public async Task SetDefaultTimeout_shortens_the_wait_of_every_action()
    {
        await Page.GotoAsync("/actions");
        Page.SetDefaultTimeout(300);

        Func<Task> click = () => Id("no-such-element").ClickAsync();

        await click.Should().ThrowAsync<TimeoutException>();
    }
```

Never raise every limit to cure a slow page. Give the one slow wait its own `Timeout`, as the slow-page test in [Wait for a page that moves on or loads late by itself](#wait-for-a-page-that-moves-on-or-loads-late-by-itself) does.

## Acting on controls

```csharp
    await page.GetByRole(AriaRole.Button, new() { Name = "Save" }).ClickAsync();
    await page.GetByLabel("Remember me").CheckAsync();
    await page.GetByLabel("Colour").SelectOptionAsync("blue");
    await page.GetByTestId("item-3").DragToAsync(page.GetByTestId("bin"));
```

Those lines are from the package's AGENT-README.txt. Every action waits, up to the action time limit, until its element is:

- **attached** to the page,
- **visible**,
- **enabled**, where that matters,
- **stable** - not moving - and
- **the real target of the hit test** at the action point, with nothing covering it.

It then scrolls the element into view, also inside scrolling boxes, and sends real input through the browser's input pipeline. When the limit runs out, the `System.TimeoutException`'s call log says why it waited: `element is not enabled`, `<div ...> intercepts pointer events`, `element is outside of the viewport`. `Force = true` skips the checks, `Trial = true` checks without acting, and `Scroll = ScrollMode.None` never scrolls.

Before any locator looks at a page - every read, action and assertion - the library also waits, at no cost to the test author:

- for the document's **first paint** on Chrome and Edge, up to about a second after the document was committed: before it the browser may not have laid the page out at all, elements have no boxes and input does not reach them;
- while a **stylesheet** of the current document is still loading, and a short settling time after the last one finished, bounded to a couple of seconds per call, on every browser: a CodeBrix.WebPlatform frontend adds its stylesheet as it first renders, and a box read before it is applied is a box the page has already changed a moment later.

So `BoundingBoxAsync()` right after `GotoAsync` gives the laid-out box, and a raw mouse click at its center lands. There is nothing to add to a test.

### Click, double-click and right-click a control

`ClickAsync`, `DblClickAsync` and `ClickAsync(new() { Button = MouseButton.Right })` on a locator are the basic pointer actions. The page writes what happened into its status line, and the test asserts that. From [ActionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ActionTests.cs):

```csharp
[Collection(GalleryCollection.Name)]
public sealed class ActionTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private ILocator Status => Id("actions-status");

    private ILocator Log => Id("actions-log");

    [Fact]
    public async Task ClickAsync_DblClickAsync_and_a_right_click_reach_their_buttons()
    {
        await Page.GotoAsync("/actions");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Click me", Exact = true }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Click me");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Double-click me" }).DblClickAsync();
        await Expect(Status).ToHaveTextAsync("Double-clicked");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Right-click me" }).ClickAsync(new() { Button = MouseButton.Right });
        await Expect(Status).ToHaveTextAsync("Right-clicked");
    }
```

The same double-click from raw mouse input at the element's center:

```csharp
    [Fact]
    public async Task Mouse_ClickAsync_with_a_click_count_double_clicks()
    {
        await Page.GotoAsync("/actions");
        var box = await Id("double-click-button").BoundingBoxAsync();

        await Page.Mouse.ClickAsync(box.X + box.Width / 2, box.Y + box.Height / 2, new() { ClickCount = 2 });

        await Expect(Status).ToHaveTextAsync("Double-clicked");
    }
```

The test class keeps its status line and its event log as locator properties, so every test reads them the same way. The page handles the right click with `oncontextmenu` and `prevent_default`, so no browser menu appears. Mouse coordinates are viewport CSS pixels, and raw mouse moves never scroll the page; locator actions do.

### Hover to show a tooltip

`HoverAsync` moves the pointer onto the element after the same readiness checks as a click; moving the mouse elsewhere ends the hover. On ControlGallery's Actions page the tooltip has the role `tooltip`, and the button points at it with `aria-describedby`, so it is also the button's accessible description. From [ActionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ActionTests.cs):

```csharp
    [Fact]
    public async Task HoverAsync_shows_the_tooltip_that_describes_the_button()
    {
        await Page.GotoAsync("/actions");
        var hover = Page.GetByRole(AriaRole.Button, new() { Name = "Hover me" });

        await hover.HoverAsync();

        await Expect(Status).ToHaveTextAsync("Hovered");
        await Expect(Page.GetByRole(AriaRole.Tooltip)).ToHaveTextAsync("Tooltip text");
        await Expect(hover).ToHaveAccessibleDescriptionAsync("Tooltip text");

        await Page.Mouse.MoveAsync(5, 5);
        await Expect(Status).ToHaveTextAsync("Unhovered");
        await Expect(Page.GetByRole(AriaRole.Tooltip)).ToHaveCountAsync(0);
    }
```

`ToHaveAccessibleDescriptionAsync` fails on Firefox with its capability message. The browser-specific version of this test names Chrome and Edge only - see [Leave out a browser that cannot do what a test needs](getting-started.md#leave-out-a-browser-that-cannot-do-what-a-test-needs).

### Move the focus with FocusAsync and Tab

`FocusAsync` focuses the element, and `Page.Keyboard.PressAsync("Tab")` moves the focus on as a user would; `ToBeFocusedAsync` and its `Not` form assert it. From [ActionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ActionTests.cs):

```csharp
    [Fact]
    public async Task FocusAsync_focuses_the_field_and_Tab_moves_the_focus_on()
    {
        await Page.GotoAsync("/actions");
        var field = Page.GetByLabel("Focus field");

        await field.FocusAsync();
        await Expect(field).ToBeFocusedAsync();
        await Expect(Status).ToHaveTextAsync("Focused: Focus field");

        await Page.Keyboard.PressAsync("Tab");
        await Expect(field).Not.ToBeFocusedAsync();
        await Expect(Status).ToHaveTextAsync("Blurred: Focus field");
    }
```

On Firefox, with tests running in parallel, another test's new window can take the window focus. The focused element stays focused - `ToBeFocusedAsync` holds - but a focus ring can be missing from a screenshot.

### Let actions wait for a control that is not ready yet

Real pages are rarely ready at once: a button is enabled after data arrives, appears after a moment, slides into place, or is briefly covered by an overlay. The test acts, and the library waits. ControlGallery's Actions page makes each case happen for one second after the page is shown. From [actions.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/actions.rs):

```rust
//! Actions: click, double-click, right-click, hover, focus and blur, each written to the log; controls that are
//! ready only after a moment - a button enabled after a second, one that appears after a second, one that slides for
//! a second, one covered by an overlay for a second - a counter, and buttons far down the page and far down a
//! scrolling box. The timers start when the page is shown.

use dioxus::prelude::*;

use crate::ui::{note, Log, Page, Section, StatusLog, BUTTON, INPUT, READOUT};
use crate::web;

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
```

The tests that act on those controls, from [ActionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ActionTests.cs):

```csharp
    [Fact]
    public async Task ClickAsync_waits_for_a_button_that_is_enabled_later()
    {
        await Page.GotoAsync("/actions");
        var later = Page.GetByRole(AriaRole.Button, new() { Name = "Enabled later" });
        await Expect(later).ToBeDisabledAsync();

        await later.ClickAsync();

        await Expect(later).ToBeEnabledAsync();
        await Expect(Status).ToHaveTextAsync("Clicked: Enabled later");
    }

    [Fact]
    public async Task ClickAsync_waits_for_a_button_that_appears_later()
    {
        await Page.GotoAsync("/actions");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Appeared later" }).ClickAsync();

        await Expect(Status).ToHaveTextAsync("Clicked: Appeared later");
    }

    [Fact]
    public async Task ClickAsync_waits_for_a_moving_button_to_stop()
    {
        await Page.GotoAsync("/actions");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Moving target" }).ClickAsync();

        await Expect(Status).ToHaveTextAsync("Clicked: Moving target");
    }

    [Fact]
    public async Task ClickAsync_waits_until_nothing_covers_the_button()
    {
        await Page.GotoAsync("/actions");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Covered button" }).ClickAsync();

        await Expect(Status).ToHaveTextAsync("Clicked: Covered button");
        await Expect(Log).Not.ToContainTextAsync("Clicked: Overlay");
        await Expect(Id("overlay")).ToHaveCountAsync(0);
    }
```

Nothing in these tests waits by hand - no `WaitForTimeoutAsync`, no polling. Fixed delays make tests slow and still flaky. The covered-button test also proves the click did not land on the overlay: the log never says "Clicked: Overlay". Use `Force = true` only when a test means to click through something.

### Use click options: a click count, a trial click, a position and modifier keys

`ClickAsync(new() { ... })` takes `ClickCount`, `Trial`, `Position` (relative to the element's box), `Modifiers`, `Button` and `Delay`. From [ActionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ActionTests.cs):

```csharp
    [Fact]
    public async Task ClickAsync_with_a_click_count_clicks_several_times()
    {
        await Page.GotoAsync("/actions");
        var increment = Page.GetByRole(AriaRole.Button, new() { Name = "Increment" });

        await increment.ClickAsync();
        await increment.ClickAsync(new() { ClickCount = 3 });

        await Expect(Id("counter-value")).ToHaveTextAsync("Count: 4");
        (await Id("counter-value").TextContentAsync()).Should().Be("Count: 4");
    }

    [Fact]
    public async Task ClickAsync_trial_checks_the_button_without_clicking_it()
    {
        await Page.GotoAsync("/actions");
        await Expect(Log).ToContainTextAsync("Timers done");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Click me", Exact = true }).ClickAsync(new() { Trial = true });

        await Expect(Log).Not.ToContainTextAsync("Clicked: Click me");
        await Expect(Status).ToHaveTextAsync("Timers done");
    }
```

A position and modifier keys, from [KeyboardAndPointerTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/KeyboardAndPointerTests.cs):

```csharp
    [Fact]
    public async Task ClickAsync_with_a_position_and_modifiers_clicks_there_with_the_keys_held()
    {
        await Page.GotoAsync("/input");
        var area = Id("pointer-area");

        await area.ClickAsync(new() { Position = new Position { X = 5, Y = 6 } });
        await Expect(Status).ToHaveTextAsync("click 5,6 button=0 detail=1");

        await area.ClickAsync(new() { Position = new Position { X = 50, Y = 60 }, Modifiers = new[] { KeyboardModifier.Shift } });
        await Expect(Status).ToHaveTextAsync("click 50,60 button=0 detail=1 +Shift");
    }
```

- `ClickCount = 3` on top of a single click gives four increments: each click of the count is a click event.
- `Trial = true` performs every readiness check and then does nothing - the way to assert that a control is clickable without changing state. The test first waits for the page's timers to finish ("Timers done"), so the status line holds its last entry; that it still says "Timers done" afterwards shows nothing was clicked.

### Scroll an element into view, in the page or in a scrolling box

Actions scroll their element into view by themselves, also inside scrolling boxes. `ScrollIntoViewIfNeededAsync` does it without acting, and `ToBeInViewportAsync` asserts the result. From [ActionTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ActionTests.cs):

```csharp
    [Fact]
    public async Task ScrollIntoViewIfNeededAsync_brings_a_far_button_into_the_viewport()
    {
        await Page.GotoAsync("/actions");
        var far = Page.GetByRole(AriaRole.Button, new() { Name = "Far down button" });
        await Expect(far).ToBeVisibleAsync();
        await Expect(far).Not.ToBeInViewportAsync();

        await far.ScrollIntoViewIfNeededAsync();

        await Expect(far).ToBeInViewportAsync();
        var box = await far.BoundingBoxAsync();
        box.Should().NotBeNull();
        box.Width.Should().BeGreaterThan(0);
        (box.Y + box.Height).Should().BeLessThanOrEqualTo(1080);
    }

    [Fact]
    public async Task ClickAsync_scrolls_inside_a_scrolling_box_to_reach_its_button()
    {
        await Page.GotoAsync("/actions");
        var inner = Page.GetByRole(AriaRole.Region, new() { Name = "Scrolling box" }).GetByRole(AriaRole.Button, new() { Name = "Inner far button" });
        await Expect(inner).Not.ToBeInViewportAsync();

        await inner.ClickAsync();

        await Expect(Status).ToHaveTextAsync("Clicked: Inner far button");
        await Expect(inner).ToBeInViewportAsync();
    }
```

Visible and in the viewport are different things: the far button is `ToBeVisibleAsync` - it is rendered - and `Not.ToBeInViewportAsync` - it is off screen - at the same time. `ToBeInViewportAsync(new() { Ratio = 1 })` asks for the whole element on screen.

### The other actions

| Action | What it does | Where it is covered |
| --- | --- | --- |
| `FillAsync`, `ClearAsync` | Focuses the field, selects its text with the platform's select-all chord as real keys, and inserts the new text; date, time, color and range inputs are set directly | [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) |
| `PressAsync`, `PressSequentiallyAsync` | Focus first, then send a key or chord, or type text key by key | [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) |
| `CheckAsync`, `UncheckAsync`, `SetCheckedAsync` | Click only when the state must change, and fail when the click did not change it | [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) |
| `SelectOptionAsync` | Chooses options by value or label, or exactly with `SelectOptionValue`; returns the chosen values | [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) |
| `DragToAsync`, `page.DragAndDropAsync` | Press on the source, move to the target, release | [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) |
| `SetInputFilesAsync` | Sets the files of a file input, from disk or from memory | [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) |
| `TapAsync` | A touch tap; needs a context made with `HasTouch = true` (Chrome and Edge) | [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) |
| `page.Keyboard`, `page.Mouse` | Raw keys, held keys, chords, the mouse at exact positions, continuous movement and the wheel | [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) |

The recipe-by-recipe source for this page is [`BLUEPRINTS-PlayTest-LocatorsAndActions.md`](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-LocatorsAndActions.md); the page side of every control these tests drive is in [`BLUEPRINTS-ControlsAndBrowserBehaviours.md`](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-ControlsAndBrowserBehaviours.md).

## Pitfalls

- **Waiting for load states before asserting on a CodeBrix.WebPlatform page.** The page renders after the load event; assert with `Expect`, which retries.
- **Ambiguous locators.** A substring name match finds "Save" inside "Save as". Use `Exact = true` whenever one name is the start of another, and narrow by container or `Filter` before reaching for `First`.
- **Acting on a locator that matches several elements.** Strict mode fails at once; pick one with `First` / `Nth`, or narrow the locator.
- **Selector strings with `text=`, `xpath=`, `>>` or `:has-text`.** Selectors are CSS only; use the `GetBy...` locators.
- **A CSS selector across a shadow boundary.** Chain from the host, or use `GetBy...`.
- **A one-shot read straight after an action.** It sees the moment, not the outcome; use the retrying assertion.
- **`ToHaveTextAsync` with part of the text.** A string means the whole text; use `ToContainTextAsync`.
- **Fixed delays.** `WaitForTimeoutAsync` to "let the page settle" makes a test slow and still flaky; actions and assertions already wait.
- **Raising every time limit for one slow page.** Give the one slow wait its own `Timeout`.
- **Firefox-only failures on role names and accessibility checks.** Use `Exact = true` names on Firefox, and leave Firefox out of tests that read accessible descriptions or hidden roles.

---

**Where to go next**

- [Forms, input, dialogs and files](forms-input-dialogs-and-files.md) - form controls, typed and held keys, the mouse, dialogs, uploads and downloads
- [Making pages testable](making-pages-testable.md) - the roles, names, test ids and status lines these locators rely on
- [Getting started](getting-started.md) - the fixture, the base class and running the suite
- [PlayTest](README.md) - the hub page
