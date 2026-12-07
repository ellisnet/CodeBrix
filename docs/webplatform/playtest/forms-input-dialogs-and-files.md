<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › [PlayTest](README.md) › Forms, input, dialogs and files</sub>

# Forms, input, dialogs and files

**This page covers every kind of input a CodeBrix.WebPlatform.PlayTest test gives a page beyond a plain click - filling each kind of form control, typing keys and chords, holding keys like a game player, driving the mouse at exact positions, dragging - and every moment a page reaches outside itself: the browser's own dialogs, the dialogs and menus the page draws, uploads, file choosers, downloads, the clipboard and new tabs.** Each capability is shown with the test that proves it and, where it helps, the page markup the test drives. Everything here runs in a real installed Google Chrome, Microsoft Edge or Mozilla Firefox, driven from C# with no Node.js anywhere.

The tests on this page come from the ControlGallery sample in the [CodeBrix.WebPlatform.PlayTest repository](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery): a normal CodeBrix.WebPlatform application with one page per group of controls, and a test project that exercises the whole PlayTest API against those pages. The page markup is Rust (Dioxus) from the sample's frontend.

## How to read the examples

Every test class in the sample derives from one small base class, built in [Getting started](getting-started.md). It hands every test a fresh browser context and page, clears the backend's memory first, and offers a few helpers the tests below use without comment:

| Helper | What it is |
| --- | --- |
| `Page`, `Context` | The test's page and its browser context, fresh for every test |
| `BaseUrl` | The backend's address, without a trailing slash |
| `Id("test-id")` | `Page.GetByTestId("test-id")`: the element with that `data-testid` |
| `Expect(...)` | The retrying assertions, `Assertions.Expect` |
| `Status`, `Log` | Defined per test class: the page's status line and event log, found by test id |
| `BackendStateAsync()` | What the backend remembers, as JSON, read directly through its services |
| `NewContextAsync()` | A second, independent context (another user), closed after the test |

`.Should()` is [SilverAssertions](../../libraries/SilverAssertions.md): value assertions for values the test already holds. UI state is always asserted with the retrying `Expect`. [Locators, actions and assertions](locators-actions-and-assertions.md) explains the locators and the auto-waiting every action below relies on.

## Form controls

### Text, email, password, number and multi-line fields

`FillAsync(text)` REPLACES a field's text. It focuses the field, selects the old text with the platform's select-all chord sent as real keys (Control+A, Meta+A on macOS), and inserts the new text, so the page sees genuine input events. `ClearAsync()` is `FillAsync("")`. Assert the result with `ToHaveValueAsync` and `ToBeEmptyAsync`.

This test, from [FormTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/FormTests.cs), fills every kind of text field on the gallery's Forms page, each found the way a user would name it:

```csharp
    [Fact]
    public async Task FillAsync_types_into_text_email_password_number_and_multi_line_fields()
    {
        await Page.GotoAsync("/forms");

        await Page.GetByLabel("Full name").FillAsync("Ada Lovelace");
        await Page.GetByRole(AriaRole.Textbox, new() { Name = "Email" }).FillAsync("ada@example.org");
        await Page.GetByLabel("Password").FillAsync("difference-engine");
        await Page.GetByRole(AriaRole.Spinbutton, new() { Name = "Quantity" }).FillAsync("7");
        await Page.GetByLabel("Comments").FillAsync("First line\nSecond line");

        await Expect(Id("full-name")).ToHaveValueAsync("Ada Lovelace");
        await Expect(Id("email")).ToHaveValueAsync("ada@example.org");
        await Expect(Id("password")).ToHaveValueAsync("difference-engine");
        await Expect(Id("quantity")).ToHaveValueAsync("7");
        await Expect(Id("comments")).ToHaveValueAsync("First line\nSecond line");
        await Expect(Log).ToContainTextAsync("input fullName=Ada Lovelace");
        await Expect(Log).ToContainTextAsync("input password (17 characters)");
        await Expect(Id("full-name")).ToBeEditableAsync();
    }

    [Fact]
    public async Task ClearAsync_empties_a_field()
    {
        await Page.GotoAsync("/forms");
        var email = Page.GetByLabel("Email");
        await email.FillAsync("someone@example.org");

        await email.ClearAsync();

        await Expect(email).ToBeEmptyAsync();
        await Expect(email).ToHaveValueAsync("");
    }
```

Notice the roles: a number field has role `spinbutton`, a multi-line field has role `textbox`. The page's event log proves the field received real `input` events, which is why a page that logs keys also sees the select-all chord. Checkboxes, radio buttons, file inputs and button inputs cannot be filled; date, time, month, week, local date-time, color and range inputs are set directly, as shown further down.

### Checkboxes and the indeterminate state

`CheckAsync`, `UncheckAsync` and `SetCheckedAsync(bool)` click ONLY when needed, and fail when the click did not change the state. The state is read by `ToBeCheckedAsync` (with `Checked = false` or `Indeterminate = true`), the role option `Checked = true`, `IsCheckedAsync`, or `ToHaveJSPropertyAsync("checked", true)`:

```csharp
    [Fact]
    public async Task CheckAsync_UncheckAsync_and_SetCheckedAsync_change_a_checkbox()
    {
        await Page.GotoAsync("/forms");
        var subscribe = Page.GetByRole(AriaRole.Checkbox, new() { Name = "Subscribe to the newsletter" });
        await Expect(subscribe).Not.ToBeCheckedAsync();

        await subscribe.CheckAsync();
        await Expect(subscribe).ToBeCheckedAsync();
        await Expect(Page.GetByRole(AriaRole.Checkbox, new() { Name = "Subscribe to the newsletter", Checked = true })).ToBeVisibleAsync();
        (await subscribe.IsCheckedAsync()).Should().BeTrue();

        await subscribe.UncheckAsync();
        await Expect(subscribe).ToBeCheckedAsync(new() { Checked = false });

        await subscribe.SetCheckedAsync(true);
        await Expect(subscribe).ToHaveJSPropertyAsync("checked", true);
        await Expect(Log).ToContainTextAsync("change subscribe=true");
    }

    [Fact]
    public async Task A_checkbox_can_be_indeterminate()
    {
        await Page.GotoAsync("/forms");
        var terms = Page.GetByRole(AriaRole.Checkbox, new() { Name = "Accept the terms" });

        await Page.GetByRole(AriaRole.Button, new() { Name = "Make indeterminate" }).ClickAsync();

        await Expect(terms).ToBeCheckedAsync(new() { Indeterminate = true });
        await Expect(Id("terms-state")).ToHaveTextAsync("Terms: indeterminate");

        await terms.CheckAsync();
        await Expect(Id("terms-state")).ToHaveTextAsync("Terms: checked");
    }
```

A label, or an element inside one, acts for its control, so `GetByLabel("...")` can be checked directly. On Firefox, `ToHaveJSPropertyAsync` reads only `value`, `checked` and `indeterminate`; any other property fails there with the capability message described in [On Firefox](#on-firefox).

### Radio groups

Give a radio group a `fieldset` with a `legend`: the browser then gives the group role `group` and the legend as its accessible name. This is the Plan group on the gallery's Forms page, from [forms.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/forms.rs):

```rust
                    fieldset { class: "flex gap-4", "data-testid": "plan-group",
                        legend { "Plan" }
                        for (value, label) in [("basic", "Basic"), ("standard", "Standard"), ("premium", "Premium")] {
                            label { key: "{value}", class: "flex items-center gap-1",
                                input {
                                    r#type: "radio",
                                    name: "plan",
                                    value: "{value}",
                                    "data-testid": "plan-{value}",
                                    checked: plan() == value,
                                    onchange: move |_| {
                                        plan.set(value.to_string());
                                        note(log, format!("change plan={value}"));
                                    },
                                }
                                "{label}"
                            }
                        }
                    }
```

The test finds the group by role and name, then a radio inside it by role or by label, and `GetByRole(AriaRole.Radio, new() { Checked = true })` finds whichever one is chosen:

```csharp
    [Fact]
    public async Task Radio_buttons_of_a_group_check_one_at_a_time()
    {
        await Page.GotoAsync("/forms");
        var plan = Page.GetByRole(AriaRole.Group, new() { Name = "Plan" });

        await plan.GetByRole(AriaRole.Radio, new() { Name = "Standard" }).CheckAsync();
        await Expect(plan.GetByRole(AriaRole.Radio, new() { Checked = true })).ToHaveAccessibleNameAsync("Standard");

        await plan.GetByLabel("Premium").CheckAsync();
        await Expect(plan.GetByRole(AriaRole.Radio, new() { Name = "Premium" })).ToBeCheckedAsync();
        await Expect(plan.GetByRole(AriaRole.Radio, new() { Name = "Standard" })).Not.ToBeCheckedAsync();
        await Expect(plan.GetByRole(AriaRole.Radio)).ToHaveCountAsync(3);
    }
```

`UncheckAsync` on a radio button fails with "Clicking the checkbox did not change its state": a radio is unchecked by checking another one in its group.

### Select lists

A single `select` has role `combobox`; a multiple `select` has role `listbox`. The gallery's Country and Toppings lists:

```rust
                    div { class: "grid grid-cols-[10rem_1fr] items-center gap-2",
                        label { r#for: "country", "Country" }
                        select {
                            id: "country",
                            class: INPUT,
                            name: "country",
                            "data-testid": "country",
                            value: "{country}",
                            onchange: move |e| {
                                country.set(e.value());
                                note(log, format!("change country={}", e.value()));
                            },
                            option { value: "no", "Norway" }
                            option { value: "se", "Sweden" }
                            option { value: "dk", "Denmark" }
                            option { value: "fi", "Finland" }
                        }
                        label { r#for: "toppings", "Toppings" }
                        select {
                            id: "toppings",
                            class: INPUT,
                            multiple: true,
                            size: "4",
                            name: "toppings",
                            "data-testid": "toppings",
                            onchange: move |_| {
                                let chosen = selected_options("toppings");
                                note(log, format!("change toppings={}", chosen.join(",")));
                                toppings.set(chosen);
                            },
                            for (value, label) in [("cheese", "Cheese"), ("ham", "Ham"), ("olives", "Olives"), ("pineapple", "Pineapple")] {
                                option { key: "{value}", value: "{value}", selected: toppings().iter().any(|t| t == value), "{label}" }
                            }
                        }
```

`SelectOptionAsync("x")` matches an option's value or its label. `SelectOptionValue { Value, Label, Index }` matches exactly one way, and an array chooses several options of a multiple list. The call returns the chosen values; `ToHaveValueAsync` and `ToHaveValuesAsync` assert them:

```csharp
    [Fact]
    public async Task SelectOptionAsync_chooses_by_value_and_by_label()
    {
        await Page.GotoAsync("/forms");
        var country = Page.GetByRole(AriaRole.Combobox, new() { Name = "Country" });
        await Expect(country).ToHaveValueAsync("no");

        var chosen = await country.SelectOptionAsync("se");
        chosen.Should().Equal("se");
        await Expect(country).ToHaveValueAsync("se");

        await country.SelectOptionAsync(new SelectOptionValue { Label = "Finland" });
        await Expect(country).ToHaveValueAsync("fi");
        await country.SelectOptionAsync(new SelectOptionValue { Index = 2 });
        await Expect(country).ToHaveValueAsync("dk");
        await country.SelectOptionAsync(new[] { new SelectOptionValue { Value = "fi" } });
        await Expect(country).ToHaveValueAsync("fi");
        await Expect(Log).ToContainTextAsync("change country=fi");
    }

    [Fact]
    public async Task SelectOptionAsync_chooses_several_options_of_a_multiple_list()
    {
        await Page.GotoAsync("/forms");
        var toppings = Page.GetByRole(AriaRole.Listbox, new() { Name = "Toppings" });

        var chosen = await toppings.SelectOptionAsync(new[] { "cheese", "olives" });

        chosen.Should().Equal("cheese", "olives");
        await Expect(toppings).ToHaveValuesAsync(new[] { "cheese", "olives" });
        await Expect(toppings).ToHaveValuesAsync(new[] { new Regex("^ch"), new Regex("^ol") });
        await Expect(Log).ToContainTextAsync("change toppings=cheese,olives");
    }
```

`Index` counts from 0 in the list's order: the countries are no, se, dk, fi, so `Index = 2` is "dk". `ToHaveValuesAsync` also takes .NET regular expressions, one per chosen option.

### Sliders, dates, times, colors and editable text

Some inputs are not typed into character by character. `FillAsync` sets the value of range, date, time and color inputs directly, in the input's own value format, and writes into a `contenteditable` element (role `textbox`). Keys move a slider. The gallery's Volume slider is a plain range input with its value shown beside it:

```rust
                        label { r#for: "volume", "Volume" }
                        div { class: "flex items-center gap-2",
                            input {
                                id: "volume",
                                r#type: "range",
                                min: "0",
                                max: "100",
                                step: "1",
                                name: "volume",
                                "data-testid": "volume",
                                value: "{volume}",
                                oninput: move |e| {
                                    let v = e.value().parse().unwrap_or(0);
                                    volume.set(v);
                                    note(log, format!("input volume={v}"));
                                },
                            }
                            output { class: READOUT, "data-testid": "volume-value", "{volume}" }
                        }
```

The tests set the slider, step it with an arrow key, fill the date, time and color pickers, and write into the editable notes:

```csharp
    [Fact]
    public async Task A_slider_is_set_by_FillAsync_and_moved_by_the_arrow_keys()
    {
        await Page.GotoAsync("/forms");
        var volume = Page.GetByRole(AriaRole.Slider, new() { Name = "Volume" });
        await Expect(volume).ToHaveValueAsync("50");

        await volume.FillAsync("75");
        await Expect(Id("volume-value")).ToHaveTextAsync("75");

        await volume.PressAsync("ArrowRight");
        await Expect(volume).ToHaveValueAsync("76");
        await Expect(Id("volume-value")).ToHaveTextAsync("76");
    }

    [Fact]
    public async Task FillAsync_sets_date_time_and_colour_inputs()
    {
        await Page.GotoAsync("/forms");

        await Page.GetByLabel("Date").FillAsync("2026-03-15");
        await Page.GetByLabel("Time").FillAsync("13:45");
        await Page.GetByLabel("Colour").FillAsync("#ff8800");

        await Expect(Id("date")).ToHaveValueAsync("2026-03-15");
        await Expect(Id("time")).ToHaveValueAsync("13:45");
        await Expect(Id("colour")).ToHaveValueAsync("#ff8800");
        await Expect(Log).ToContainTextAsync("input date=2026-03-15");
    }

    [Fact]
    public async Task FillAsync_writes_into_editable_text()
    {
        await Page.GotoAsync("/forms");
        var notes = Page.GetByRole(AriaRole.Textbox, new() { Name = "Editable notes" });
        await Expect(notes).ToBeEditableAsync();

        await notes.FillAsync("Notes for the engine");

        await Expect(notes).ToHaveTextAsync("Notes for the engine");
        await Expect(Id("editable-value")).ToHaveTextAsync("Editable: Notes for the engine");
    }
```

Use each input's value format: `yyyy-MM-dd` for a date, `HH:mm` for a time, lower-case `#rrggbb` for a color. A value the input refuses fails with "Malformed value". A `contenteditable` area has no value, so assert its text with `ToHaveTextAsync`. A slider the page draws itself, rather than an `input type="range"`, is dragged with the pointer - see [Dragging a slider the page draws](#dragging-a-slider-the-page-draws).

### Submitting a form and checking what the backend received

The end-to-end check: fill the form, submit it, assert the page's answer, then assert the backend's side. Scope every locator to the form - role `form`, named by its `aria-label` - so a same-named field elsewhere on the page can never be hit:

```csharp
    [Fact]
    public async Task Submitting_the_form_posts_it_to_the_backend_and_shows_the_answer()
    {
        await Page.GotoAsync("/forms");
        var form = Page.GetByRole(AriaRole.Form, new() { Name = "Order form" });
        await form.GetByLabel("Full name").FillAsync("Ada Lovelace");
        await form.GetByLabel("Email").FillAsync("ada@example.org");
        await form.GetByLabel("Subscribe to the newsletter").CheckAsync();
        await form.GetByLabel("Basic").CheckAsync();
        await form.GetByLabel("Country").SelectOptionAsync("dk");
        await form.GetByLabel("Toppings").SelectOptionAsync(new[] { "ham" });

        await form.GetByRole(AriaRole.Button, new() { Name = "Submit" }).ClickAsync();

        await Expect(Id("form-result")).ToHaveTextAsync(
            "Received #1 from Ada Lovelace | colour=#336699; comments=; country=dk; date=; email=ada@example.org; fullName=Ada Lovelace; "
            + "plan=basic; quantity=1; subscribe=true; time=; toppings=ham; volume=50");
        var state = await BackendStateAsync();
        state.GetProperty("formPosts").GetArrayLength().Should().Be(1);
        state.GetProperty("formPosts")[0].GetProperty("fullName").GetString().Should().Be("Ada Lovelace");
    }
```

Two things make this test short. The backend echoes every field it received in a fixed, sorted order, so one assertion checks the whole round trip; [Making pages testable](making-pages-testable.md#echo-what-the-backend-received) shows that backend action and the page code that sorts the fields. And the base class reads the backend's own state service directly, because PlayTest hosts the backend inside the test process.

> [!NOTE]
> The frontend posts through the generated client, so the request carries the backend's request marker header. A test that posts to the backend by hand, with an `HttpClient`, must send that header too, or the backend refuses the request. [04 - The backend contract and the generated client](../04-the-backend-contract-and-the-generated-client.md) explains the marker.

### A required field's error message

Validation from the user's side: submitting with a missing value must show a message, mark the field invalid, and send nothing. The page shows the message in an element with role `alert`, sets `aria-invalid="true"` on the field, and points at the message with `aria-errormessage` and `aria-describedby`. This is the Full name field and its message, from [forms.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/forms.rs):

```rust
                        label { r#for: "full-name", "Full name" }
                        div {
                            input {
                                id: "full-name",
                                class: INPUT,
                                r#type: "text",
                                name: "fullName",
                                required: true,
                                "data-testid": "full-name",
                                "aria-invalid": if error.is_some() { "true" } else { "false" },
                                "aria-describedby": "full-name-error",
                                "aria-errormessage": "full-name-error",
                                value: "{full_name}",
                                oninput: move |e| {
                                    full_name.set(e.value());
                                    note(log, format!("input fullName={}", e.value()));
                                },
                                onchange: move |e| note(log, format!("change fullName={}", e.value())),
                            }
                            p { id: "full-name-error", role: "alert", class: "h-5 text-sm text-red-700 dark:text-red-400", "data-testid": "full-name-error",
                                if let Some(message) = error.as_ref() { "{message}" }
                            }
```

The test asserts each piece, and that the backend received nothing:

```csharp
    [Fact]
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

`ToHaveAccessibleErrorMessageAsync` reads the message the browser associates through `aria-errormessage` and `aria-invalid`. Notice the fixed height (`h-5`) on the message element: showing the message never moves the controls below it, so the next click still lands where it should. `ToHaveAccessibleDescriptionAsync` fails on Firefox with the capability message, so this test fails there by design.

### Resetting a form

A Reset button must put every control back. Change several controls, click Reset, and assert each default:

```csharp
    [Fact]
    public async Task Reset_puts_every_control_back()
    {
        await Page.GotoAsync("/forms");
        await Page.GetByLabel("Full name").FillAsync("Grace Hopper");
        await Page.GetByLabel("Quantity").FillAsync("12");
        await Page.GetByLabel("Country").SelectOptionAsync("se");
        await Page.GetByLabel("Volume").FillAsync("10");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Reset" }).ClickAsync();

        await Expect(Page.GetByLabel("Full name")).ToBeEmptyAsync();
        await Expect(Page.GetByLabel("Quantity")).ToHaveValueAsync("1");
        await Expect(Page.GetByLabel("Country")).ToHaveValueAsync("no");
        await Expect(Page.GetByLabel("Volume")).ToHaveValueAsync("50");
        await Expect(Id("forms-status")).ToHaveTextAsync("reset");
    }
```

### The page's selector shortcuts

For short scripts, the page itself offers shortcuts that take a CSS selector as their first argument: `Page.FillAsync`, `CheckAsync`, `SelectOptionAsync`, `ClickAsync`, `PressAsync`, `FocusAsync`, and the reads `InputValueAsync`, `IsCheckedAsync`, `IsEditableAsync`, `IsVisibleAsync`, `TextContentAsync` and `GetAttributeAsync`:

```csharp
    [Fact]
    public async Task Page_selector_shortcuts_act_on_the_first_match_of_a_css_selector()
    {
        await Page.GotoAsync("/forms");

        await Page.FillAsync("[data-testid='full-name']", "Ada");
        await Page.CheckAsync("[data-testid='subscribe']");
        await Page.SelectOptionAsync("[data-testid='country']", "dk");
        await Page.ClickAsync("[data-testid='plan-premium']");
        await Page.PressAsync("[data-testid='events-field']", "z");
        await Page.FocusAsync("[data-testid='email']");

        (await Page.InputValueAsync("[data-testid='full-name']")).Should().Be("Ada");
        (await Page.IsCheckedAsync("[data-testid='subscribe']")).Should().BeTrue();
        (await Page.IsCheckedAsync("[data-testid='plan-premium']")).Should().BeTrue();
        (await Page.InputValueAsync("[data-testid='country']")).Should().Be("dk");
        (await Page.InputValueAsync("[data-testid='events-field']")).Should().Be("z");
        (await Page.IsEditableAsync("[data-testid='email']")).Should().BeTrue();
        (await Page.IsVisibleAsync("[data-testid='order-form']")).Should().BeTrue();
        (await Page.TextContentAsync("[data-testid='terms-state']")).Should().Be("Terms: unchecked");
        (await Page.GetAttributeAsync("[data-testid='quantity']", "max")).Should().Be("99");
        await Expect(Page.Locator("[data-testid='email']")).ToBeFocusedAsync();
    }
```

The shortcuts take the FIRST match, not a strict one, unless the call sets `Strict = true` or the context was made with `StrictSelectors = true`. Selector strings are CSS only. Prefer locators in new tests: they are strict, and they read like what the user sees.

## The keyboard

### Typing text, keys and chords into a field

Some fields react to individual keys - shortcuts, autocomplete, key logging - rather than only to their final value. Four calls cover them:

| Call | What it does |
| --- | --- |
| `locator.PressSequentiallyAsync("text")` | Types character by character into the element, with an optional `Delay` between keys |
| `locator.PressAsync("Shift+ArrowLeft")` | Sends one key or chord to the element, focusing it first |
| `Page.Keyboard.TypeAsync("text")` | Types into whatever has the focus |
| `Page.Keyboard.InsertTextAsync("text")` | Inserts text WITHOUT any key events |

The gallery's Events field logs every `keydown` and `keyup` with its chord and code, so the tests can see exactly what arrived:

```csharp
    [Fact]
    public async Task PressSequentiallyAsync_and_PressAsync_send_keys_with_their_chords()
    {
        await Page.GotoAsync("/forms");
        var field = Page.GetByLabel("Events field");

        await field.PressSequentiallyAsync("ab");
        await Expect(field).ToHaveValueAsync("ab");
        await Expect(Log).ToContainTextAsync("keydown: a (KeyA)");
        await Expect(Log).ToContainTextAsync("keyup: b (KeyB)");
        await Expect(Log).ToContainTextAsync("input: ab");

        await field.PressAsync("Shift+ArrowLeft");
        await Expect(Log).ToContainTextAsync("keydown: Shift+ArrowLeft (ArrowLeft)");

        await field.PressAsync("ControlOrMeta+a");
        await field.PressAsync("Backspace");
        await Expect(field).ToBeEmptyAsync();

        await field.PressSequentiallyAsync("xyz", new() { Delay = 20 });
        await Page.Keyboard.PressAsync("Tab");
        await Expect(Id("forms-status")).ToHaveTextAsync("change: xyz");
    }

    [Fact]
    public async Task InsertTextAsync_inserts_text_without_key_events()
    {
        await Page.GotoAsync("/forms");
        var field = Page.GetByLabel("Events field");
        await field.FocusAsync();

        await Page.Keyboard.InsertTextAsync("inserted");

        await Expect(field).ToHaveValueAsync("inserted");
        await Expect(Log).ToContainTextAsync("input: inserted");
        await Expect(Log).Not.ToContainTextAsync("keydown: i");
    }

    [Fact]
    public async Task Keyboard_TypeAsync_types_into_the_focused_field()
    {
        await Page.GotoAsync("/forms");
        await Page.GetByLabel("Events field").ClickAsync();

        await Page.Keyboard.TypeAsync("Hi!");

        await Expect(Page.GetByLabel("Events field")).ToHaveValueAsync("Hi!");
        await Expect(Log).ToContainTextAsync("keydown: ! (Digit1)");
    }
```

Notice that `change` fires when the field loses the focus - the `Tab` above - not on each key.

### Key names and chords

| Rule | Detail |
| --- | --- |
| Key names | `"a"`, `"KeyA"`, `"Enter"`, `"ArrowLeft"`, `"F5"` |
| Chords | `"Control+Shift+a"`, `"Shift++"` |
| `ControlOrMeta` | Meta on macOS, Control elsewhere: use it for shortcuts that follow the platform, such as `"ControlOrMeta+a"` |
| Layout | US keyboard: `!` is Shift+Digit1. A character the layout lacks is inserted as text |
| Modifiers | No text is typed while a modifier other than Shift is held |
| Shift held | Name letter keys by CODE (`"KeyD"`) for the same result on every browser: Chrome and Edge report `"d"`, Firefox `"D"` |

### Holding keys like a game player

Keyboard input to an area that is not a text field - a game, a canvas, a keyboard-driven widget - often needs keys HELD (move while an arrow is down) or pressed together. Focus the area, then use `Page.Keyboard.PressAsync("Control+a")` for a chord, and `DownAsync` ... `UpAsync` to hold keys. These tests, from [KeyboardAndPointerTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/KeyboardAndPointerTests.cs), drive the gallery's Key area, which logs every key down and up with its code:

```csharp
[Collection(GalleryCollection.Name)]
public sealed class KeyboardAndPointerTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private ILocator Status => Id("input-status");

    private ILocator Log => Id("input-log");

    [Fact]
    public async Task Keyboard_PressAsync_sends_a_chord_to_the_focused_area()
    {
        await Page.GotoAsync("/input");
        await Page.GetByRole(AriaRole.Group, new() { Name = "Key area" }).ClickAsync();

        await Page.Keyboard.PressAsync("Control+a");

        await Expect(Log).ToContainTextAsync("keydown: Control+a (KeyA)");
        await Expect(Status).ToHaveTextAsync("keyup: Control (ControlLeft)");
        await Expect(Id("key-held")).ToHaveTextAsync("Last chord down: none");
    }

    [Fact]
    public async Task Keyboard_DownAsync_holds_a_key_until_UpAsync()
    {
        await Page.GotoAsync("/input");
        await Page.GetByRole(AriaRole.Group, new() { Name = "Key area" }).FocusAsync();

        await Page.Keyboard.DownAsync("Shift");
        await Page.Keyboard.DownAsync("ArrowRight");
        await Expect(Id("key-held")).ToHaveTextAsync("Last chord down: Shift+ArrowRight");
        await Page.Keyboard.UpAsync("ArrowRight");
        await Page.Keyboard.UpAsync("Shift");

        await Expect(Log).ToContainTextAsync("keydown: Shift (ShiftLeft)");
        await Expect(Log).ToContainTextAsync("keydown: Shift+ArrowRight (ArrowRight)");
        await Expect(Status).ToHaveTextAsync("keyup: Shift (ShiftLeft)");
    }

    [Fact]
    public async Task Keyboard_DownAsync_on_a_held_key_repeats_it()
    {
        await Page.GotoAsync("/input");
        await Page.GetByRole(AriaRole.Group, new() { Name = "Key area" }).FocusAsync();

        await Page.Keyboard.DownAsync("w");
        await Page.Keyboard.DownAsync("w");
        await Page.Keyboard.UpAsync("w");

        await Expect(Id("input-log-entry")).ToHaveTextAsync(new[] { "keydown: w (KeyW)", "keydown: w (KeyW) repeat", "keyup: w (KeyW)" });
    }
```

A held key is NOT repeated over time by the browser. A second `DownAsync` of a held key is reported as a repeat (`repeat = true`); to hold a key for a while, press it down, wait, and release it. The package's [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt) shows that game-style shape, and continuous pointer movement with a button held:

```csharp
    await page.Keyboard.PressAsync("Control+Shift+K");
    await page.Keyboard.DownAsync("ArrowLeft");       // held key (game input)
    await page.WaitForTimeoutAsync(500);
    await page.Keyboard.UpAsync("ArrowLeft");
    await page.Keyboard.TypeAsync("hello", new() { Delay = 30 });
    await page.Keyboard.InsertTextAsync("text without key events");
    await page.Mouse.MoveAsync(400, 300, new() { Steps = 20 });   // continuous movement
    await page.Mouse.DownAsync();
    await page.Mouse.MoveAsync(600, 300, new() { Steps = 20 });
    await page.Mouse.UpAsync();
    await page.Mouse.WheelAsync(0, 400);
    await page.Mouse.ClickAsync(10, 10, new() { Button = MouseButton.Right });
```

Keys and mouse buttons still held when a context closes are released, so none leak into the next test. For a game, pair held input with a picture taken before and after, measured with `PixelStats` - see [Canvas, audio and evidence](canvas-audio-and-evidence.md#measuring-pictures-with-pixelstats).

## The pointer

### The mouse at exact positions

Where the POSITION matters - a canvas, a drawing area, a map, a game - take the element's box with `BoundingBoxAsync`, then drive `Page.Mouse` in viewport CSS pixels: `MoveAsync(x, y)`, `DownAsync`, `UpAsync`, `ClickAsync`, `DblClickAsync`, with a `Button` option. The gallery's Pointer area reports positions relative to itself, so the test compares exact numbers:

```csharp
    [Fact]
    public async Task Mouse_MoveAsync_DownAsync_and_UpAsync_press_at_an_exact_position()
    {
        await Page.GotoAsync("/input");
        var area = Page.GetByRole(AriaRole.Img, new() { Name = "Pointer area" });
        var box = await area.BoundingBoxAsync();

        await Page.Mouse.MoveAsync(box.X + 10, box.Y + 20);
        await Expect(Id("pointer-last-move")).ToHaveTextAsync("Last move: 10,20 buttons=0");
        await Page.Mouse.DownAsync();
        await Page.Mouse.UpAsync();

        await Expect(Log).ToContainTextAsync("pointerdown 10,20 button=0 buttons=1 type=mouse");
        await Expect(Log).ToContainTextAsync("pointerup 10,20 button=0 buttons=0 type=mouse");
        await Expect(Status).ToHaveTextAsync("click 10,20 button=0 detail=1");
    }

    [Fact]
    public async Task Mouse_ClickAsync_DblClickAsync_and_the_right_button_click_at_a_position()
    {
        await Page.GotoAsync("/input");
        var box = await Id("pointer-area").BoundingBoxAsync();

        await Page.Mouse.ClickAsync(box.X + 30, box.Y + 40);
        await Expect(Status).ToHaveTextAsync("click 30,40 button=0 detail=1");

        await Page.Mouse.DblClickAsync(box.X + 30, box.Y + 40);
        await Expect(Status).ToHaveTextAsync("dblclick");

        await Page.Mouse.ClickAsync(box.X + 30, box.Y + 40, new() { Button = MouseButton.Right });
        await Expect(Log).ToContainTextAsync("pointerup 30,40 button=2 buttons=0 type=mouse");
        await Expect(Log).ToContainTextAsync("contextmenu");
    }
```

Mouse coordinates are viewport CSS pixels at device scale 1: add the box's `X` and `Y` to an offset inside the element. Raw mouse moves never scroll the page, so scroll the element into view first if it may be off screen. Before any locator reads a page, PlayTest waits for the first paint and for the page's stylesheet to settle, so `BoundingBoxAsync()` right after `GotoAsync` already gives the laid-out box.

### Moving continuously and turning the wheel

`Mouse.MoveAsync(x, y, new() { Steps = n })` sends n intermediate moves from the current position - a hover path, a drawing stroke, a game that tracks the pointer. `Mouse.WheelAsync(dx, dy)` turns the wheel over whatever is under the pointer:

```csharp
    [Fact]
    public async Task Mouse_MoveAsync_with_steps_moves_continuously()
    {
        await Page.GotoAsync("/input");
        var box = await Id("pointer-area").BoundingBoxAsync();
        await Page.Mouse.MoveAsync(box.X + 10, box.Y + 10);
        await Expect(Id("pointer-last-move")).ToHaveTextAsync("Last move: 10,10 buttons=0");

        await Page.Mouse.MoveAsync(box.X + 110, box.Y + 60, new() { Steps = 10 });

        await Expect(Id("pointer-last-move")).ToHaveTextAsync("Last move: 110,60 buttons=0");
        var moves = int.Parse(Regex.Match(await Id("pointer-moves").InnerTextAsync(), @"\d+").Value, CultureInfo.InvariantCulture);
        moves.Should().BeGreaterThanOrEqualTo(11);
    }

    [Fact]
    public async Task Mouse_WheelAsync_scrolls_the_wheel_over_the_area()
    {
        await Page.GotoAsync("/input");
        await Page.GetByRole(AriaRole.Img, new() { Name = "Wheel area" }).HoverAsync();

        await Page.Mouse.WheelAsync(0, 120);

        await Expect(Status).ToHaveTextAsync("wheel dx=0 dy=120 mode=0");
    }
```

Assert the number of moves as a lower bound (`>= 11`), never an exact count: browsers may coalesce or add pointer events. The page counts moves in a read-out rather than logging each one - [Making pages testable](making-pages-testable.md#count-pointer-moves-in-a-read-out) shows why.

### HTML5 drag and drop

Draggable items (`draggable="true"`) dropped on drop zones are driven by `source.DragToAsync(target)`, which presses on the source, moves to the target and releases, or by `Page.DragAndDropAsync(sourceSelector, targetSelector)` with CSS selectors:

```csharp
    [Fact]
    public async Task DragToAsync_drags_an_item_onto_a_drop_zone()
    {
        await Page.GotoAsync("/input");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Item A" }).DragToAsync(Page.GetByRole(AriaRole.Region, new() { Name = "Zone 1" }));

        await Expect(Id("drop-zone-1-items")).ToHaveTextAsync("A");
        await Expect(Log).ToContainTextAsync("dragstart A");
        await Expect(Log).ToContainTextAsync("Dropped A on Zone 1");
        await Expect(Id("drop-zone-2-items")).ToBeEmptyAsync();
    }

    [Fact]
    public async Task DragAndDropAsync_drags_between_two_selectors()
    {
        await Page.GotoAsync("/input");

        await Page.DragAndDropAsync("[data-testid='drag-item-B']", "[data-testid='drop-zone-2']");

        await Expect(Id("drop-zone-2-items")).ToHaveTextAsync("B");
        await Expect(Log).ToContainTextAsync("Dropped B on Zone 2");
    }
```

HTML5 drag and drop works on Chrome and Edge. On Firefox it fails with "HTML5 drag and drop is not supported on Firefox; this test cannot pass on Firefox.", so both tests fail there by design. Drags made of pointer events work on every browser.

### Dragging a slider the page draws

A control the PAGE implements with pointer events - a custom slider, a canvas handle, a splitter - is dragged with the pointer. The gallery's Pointer slider captures the pointer on `pointerdown`, follows it while the button is held, steps with the arrow keys, and publishes its value in `aria-valuenow`, from [input.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/input.rs):

```rust
            Section { title: "Pointer drag (a slider)", id: "pointer-drag-section",
                div {
                    id: "pointer-slider",
                    role: "slider",
                    tabindex: "0",
                    "aria-label": "Pointer slider",
                    "aria-valuemin": "0",
                    "aria-valuemax": "100",
                    "aria-valuenow": "{slider}",
                    "data-testid": "pointer-slider",
                    class: "relative h-8 w-full touch-none select-none rounded bg-slate-300 dark:bg-slate-700",
                    onpointerdown: move |e| {
                        if let Some(event) = e.data().downcast::<web_sys::PointerEvent>() {
                            if let Some(track) = web::element::<web_sys::Element>("pointer-slider") {
                                let _ = track.set_pointer_capture(event.pointer_id());
                            }
                        }
                        sliding.set(true);
                        if let Some(v) = slider_value(&e) { slider.set(v); }
                        note(log, format!("slider drag start at {}", slider()));
                    },
                    onpointermove: move |e| {
                        if sliding() {
                            if let Some(v) = slider_value(&e) { slider.set(v); }
                        }
                    },
                    onpointerup: move |e| {
                        if sliding() {
                            if let Some(v) = slider_value(&e) { slider.set(v); }
                            sliding.set(false);
                            note(log, format!("slider drag end at {}", slider()));
                        }
                    },
                    onkeydown: move |e| {
                        let step = match e.key() {
                            Key::ArrowRight | Key::ArrowUp => 1,
                            Key::ArrowLeft | Key::ArrowDown => -1,
                            _ => 0,
                        };
                        if step != 0 {
                            e.prevent_default();
                            slider.set((slider() + step).clamp(0, 100));
                            note(log, format!("slider key to {}", slider()));
                        }
                    },
                    div {
                        class: "pointer-events-none absolute top-0 h-8 w-2 -translate-x-1/2 rounded bg-sky-700",
                        "data-testid": "pointer-slider-thumb",
                        left: "{slider}%",
                    }
                }
                p { class: READOUT, "data-testid": "pointer-slider-value", "Slider value: {slider}" }
            }
```

Two ways to drag it: press, move in steps and release with `Page.Mouse`, or use `DragToAsync` with `SourcePosition` and `TargetPosition` inside the element's box. Assert the control's ARIA value with a small tolerance for rounding:

```csharp
    [Fact]
    public async Task A_pointer_drag_moves_the_slider()
    {
        await Page.GotoAsync("/input");
        var slider = Page.GetByRole(AriaRole.Slider, new() { Name = "Pointer slider" });
        await slider.ScrollIntoViewIfNeededAsync();
        var box = await slider.BoundingBoxAsync();
        var middle = box.Y + box.Height / 2;

        await Page.Mouse.MoveAsync(box.X + 2, middle);
        await Page.Mouse.DownAsync();
        await Page.Mouse.MoveAsync(box.X + box.Width * 0.75f, middle, new() { Steps = 8 });
        await Page.Mouse.UpAsync();

        await Expect(slider).ToHaveAttributeAsync("aria-valuenow", new Regex("^7[456]$"));
        await Expect(Id("pointer-slider-value")).ToHaveTextAsync(new Regex(@"^Slider value: 7[456]$"));
        await Expect(Log).ToContainTextAsync("slider drag start at 0");
    }

    [Fact]
    public async Task DragToAsync_with_positions_drags_along_the_slider_and_the_keys_step_it()
    {
        await Page.GotoAsync("/input");
        var slider = Page.GetByRole(AriaRole.Slider, new() { Name = "Pointer slider" });
        var box = await slider.BoundingBoxAsync();

        await slider.DragToAsync(slider, new()
        {
            SourcePosition = new SourcePosition { X = 2, Y = box.Height / 2 },
            TargetPosition = new TargetPosition { X = box.Width / 2, Y = box.Height / 2 },
        });
        await Expect(slider).ToHaveAttributeAsync("aria-valuenow", new Regex("^(49|50|51)$"));

        var value = int.Parse(await slider.GetAttributeAsync("aria-valuenow"), CultureInfo.InvariantCulture);
        await slider.PressAsync("ArrowRight");
        await Expect(slider).ToHaveAttributeAsync("aria-valuenow", (value + 1).ToString(CultureInfo.InvariantCulture));
    }
```

Accept a small range (`7[456]`, `49|50|51`): where a pointer lands in CSS pixels and how the page rounds it can differ by one. On the page side, `pointer-events-none` on the thumb keeps it from becoming the event target, and `touch-none select-none` stop the browser from scrolling or selecting text during the drag.

### Touch

Tapping needs a context made with `HasTouch = true`; then `locator.TapAsync()` and `page.Touchscreen.TapAsync(x, y)` send one emulated touch point on Chrome and Edge. Firefox cannot emulate a touch screen: `HasTouch = true` fails there at `NewContextAsync`. No test in the sample taps; the API is documented in the KEYBOARD, MOUSE, TOUCH section of [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/AGENT-README.txt).

## The browser's own dialogs

### Answering alert, confirm and prompt

The gallery's Dialogs page opens the browser's own `alert`, `confirm` and `prompt` from Rust, logging the answer, from [dialogs.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/dialogs.rs):

```rust
            Section { title: "Browser dialogs", id: "browser-dialogs",
                div { class: "flex flex-wrap gap-2",
                    button {
                        class: BUTTON,
                        "data-testid": "show-alert",
                        onclick: move |_| {
                            note(log, "Alert opening");
                            let _ = web::window().alert_with_message(ALERT_MESSAGE);
                            note(log, "Alert closed");
                        },
                        "Show alert"
                    }
                    button {
                        class: BUTTON,
                        "data-testid": "show-confirm",
                        onclick: move |_| {
                            let answer = web::window().confirm_with_message(CONFIRM_MESSAGE).unwrap_or(false);
                            note(log, format!("Confirm result: {answer}"));
                        },
                        "Show confirm"
                    }
                    button {
                        class: BUTTON,
                        "data-testid": "show-prompt",
                        onclick: move |_| {
                            match web::window().prompt_with_message_and_default(PROMPT_MESSAGE, PROMPT_DEFAULT) {
                                Ok(Some(answer)) => note(log, format!("Prompt result: {answer}")),
                                _ => note(log, "Prompt result: (cancelled)"),
                            }
                        },
                        "Show prompt"
                    }
                }
```

To answer a dialog, attach a handler to `Page.Dialog` BEFORE the action that opens it. The handler receives an `IDialog` - `Type` (`"alert"`, `"confirm"`, `"prompt"`, `"beforeunload"`), `Message`, `DefaultValue`, `Page` - and must answer it exactly once, with `AcceptAsync(promptText)` or `DismissAsync()`. A variable the test changes between actions lets one handler answer differently each time. From [DialogTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/DialogTests.cs):

```csharp
[Collection(GalleryCollection.Name)]
public sealed class DialogTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private ILocator Status => Id("dialogs-status");

    [Fact]
    public async Task An_alert_is_handed_to_the_Dialog_handler_and_accepted()
    {
        await Page.GotoAsync("/dialogs");
        IDialog seen = null;
        Page.Dialog += async (_, dialog) =>
        {
            seen = dialog;
            await dialog.AcceptAsync();
        };

        await Page.GetByRole(AriaRole.Button, new() { Name = "Show alert" }).ClickAsync();

        await Expect(Status).ToHaveTextAsync("Alert closed");
        seen.Should().NotBeNull();
        seen.Type.Should().Be("alert");
        seen.Message.Should().Be("Hello from the Control Gallery");
    }

    [Fact]
    public async Task A_confirm_is_accepted_or_dismissed_by_the_handler()
    {
        await Page.GotoAsync("/dialogs");
        var accept = true;
        Page.Dialog += async (_, dialog) =>
        {
            dialog.Type.Should().Be("confirm");
            dialog.Message.Should().Be("Do you agree?");
            if (accept)
            {
                await dialog.AcceptAsync();
            }
            else
            {
                await dialog.DismissAsync();
            }
        };
        var confirm = Page.GetByRole(AriaRole.Button, new() { Name = "Show confirm" });

        await confirm.ClickAsync();
        await Expect(Status).ToHaveTextAsync("Confirm result: true");

        accept = false;
        await confirm.ClickAsync();
        await Expect(Status).ToHaveTextAsync("Confirm result: false");
    }

    [Fact]
    public async Task A_prompt_is_answered_with_text_or_cancelled()
    {
        await Page.GotoAsync("/dialogs");
        string answer = "Ada";
        string defaultValue = null;
        Page.Dialog += async (_, dialog) =>
        {
            defaultValue = dialog.DefaultValue;
            if (answer == null)
            {
                await dialog.DismissAsync();
            }
            else
            {
                await dialog.AcceptAsync(answer);
            }
        };
        var prompt = Page.GetByRole(AriaRole.Button, new() { Name = "Show prompt" });

        await prompt.ClickAsync();
        await Expect(Status).ToHaveTextAsync("Prompt result: Ada");
        defaultValue.Should().Be("Guest");

        answer = null;
        await prompt.ClickAsync();
        await Expect(Status).ToHaveTextAsync("Prompt result: (cancelled)");
    }
```

> [!WARNING]
> WITH a handler attached, the handler MUST answer. Until it does, the page is frozen and the action that opened the dialog does not finish: it times out, and its call log says a dialog was waiting. Answering the same dialog twice fails with "Cannot accept dialog which is already handled!".

`context.Dialog` sees the dialogs of every page of a context, and context handlers run before page handlers. Handlers run on PlayTest's own event queue, in the order the browser reported the events: never block inside one.

### The default answers

A test that does not care about a dialog never hangs on one. With no handler attached at all, PlayTest answers at once, the same way on every browser:

| Dialog | Answer with no handler | What the page sees |
| --- | --- | --- |
| `alert` | Dismissed | The call returns |
| `confirm` | Dismissed | `false` |
| `prompt` | Dismissed | `null` |
| `beforeunload` | Accepted | The page can always be left or closed |

```csharp
    [Fact]
    public async Task Without_a_handler_every_dialog_is_dismissed()
    {
        await Page.GotoAsync("/dialogs");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Show alert" }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Alert closed");
        await Page.GetByRole(AriaRole.Button, new() { Name = "Show confirm" }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Confirm result: false");
        await Page.GetByRole(AriaRole.Button, new() { Name = "Show prompt" }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Prompt result: (cancelled)");
    }
```

### A warning before leaving the page

When a page warns about unsaved work through `beforeunload`, close the page as a user would with `CloseAsync(new() { RunBeforeUnload = true })`: the page's handler runs and the call returns without waiting. Capture the dialog in a `TaskCompletionSource` from the `Dialog` event; dismissing it keeps the page open:

```csharp
    [Fact]
    public async Task Leaving_a_page_that_warns_raises_the_beforeunload_dialog()
    {
        await Page.GotoAsync("/dialogs");
        await Page.GetByLabel("Warn before leaving the page").CheckAsync();
        await Expect(Status).ToHaveTextAsync("Warn before leaving: true");
        var raised = new TaskCompletionSource<IDialog>();
        Page.Dialog += (_, dialog) => raised.TrySetResult(dialog);

        await Page.CloseAsync(new() { RunBeforeUnload = true });
        var dialog = await raised.Task.WaitAsync(TimeSpan.FromSeconds(10), TestContext.Current.CancellationToken);
        dialog.Type.Should().Be("beforeunload");
        await dialog.DismissAsync();

        Page.IsClosed.Should().BeFalse();
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Level = 1 })).ToHaveTextAsync("Dialogs and menus");
    }
```

Bound every wait on a `TaskCompletionSource` with `WaitAsync(timeout, TestContext.Current.CancellationToken)`, so a missing event fails the test instead of hanging it. Without a handler, `beforeunload` is accepted and the page closes.

## Dialogs, menus and tabs the page draws

Dialogs and widgets the PAGE draws - a modal dialog, a menu button, a tab list - are ordinary elements, found by their ARIA roles (`dialog`, `menu`, `menuitem`, `tablist`, `tab`, `tabpanel`) and state options (`Expanded`, `Selected`). The gallery's modal is a `dialog` element named by its heading through `aria-labelledby`, opened with `show_modal()` and needing no script of its own:

```rust
            Section { title: "A dialog of the page", id: "modal-section",
                button {
                    class: BUTTON,
                    "data-testid": "open-dialog",
                    "aria-haspopup": "dialog",
                    onclick: move |_| {
                        if let Some(dialog) = web::element::<web_sys::HtmlDialogElement>("about-dialog") {
                            let _ = dialog.show_modal();
                        }
                        dialog_open.set(true);
                        note(log, "Dialog opened");
                    },
                    "Open dialog"
                }
                p { class: READOUT, "data-testid": "dialog-state", "Dialog open: {dialog_open}" }
                dialog {
                    id: "about-dialog",
                    "aria-labelledby": "about-dialog-title",
                    "data-testid": "about-dialog",
                    class: "rounded-lg p-4 backdrop:bg-black/50",
                    oncancel: move |_| {
                        dialog_open.set(false);
                        note(log, "Dialog cancelled");
                    },
                    h2 { id: "about-dialog-title", class: "font-semibold", "About the gallery" }
                    p { "data-testid": "dialog-body", "A modal dialog of the page: Escape or the button closes it." }
                    button {
                        class: BUTTON,
                        "data-testid": "close-dialog",
                        onclick: move |_| {
                            if let Some(dialog) = web::element::<web_sys::HtmlDialogElement>("about-dialog") {
                                dialog.close();
                            }
                            dialog_open.set(false);
                            note(log, "Dialog closed");
                        },
                        "Close dialog"
                    }
                }
            }
```

The tests drive the modal, the menu and the tabs with clicks and `Page.Keyboard` (Escape, the arrow keys), and assert visibility, focus and ARIA attributes:

```csharp
    [Fact]
    public async Task The_modal_dialog_opens_and_closes_with_its_button_or_Escape()
    {
        await Page.GotoAsync("/dialogs");
        var dialog = Page.GetByRole(AriaRole.Dialog, new() { Name = "About the gallery" });
        await Expect(dialog).ToBeHiddenAsync();

        await Page.GetByRole(AriaRole.Button, new() { Name = "Open dialog" }).ClickAsync();
        await Expect(dialog).ToBeVisibleAsync();
        await Expect(Id("dialog-state")).ToHaveTextAsync("Dialog open: true");
        await Page.Keyboard.PressAsync("Escape");
        await Expect(dialog).ToBeHiddenAsync();
        await Expect(Status).ToHaveTextAsync("Dialog cancelled");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Open dialog" }).ClickAsync();
        await dialog.GetByRole(AriaRole.Button, new() { Name = "Close dialog" }).ClickAsync();
        await Expect(dialog).ToBeHiddenAsync();
        await Expect(Id("dialog-state")).ToHaveTextAsync("Dialog open: false");
    }

    [Fact]
    public async Task The_menu_opens_focused_moves_with_the_arrow_keys_and_runs_an_item()
    {
        await Page.GotoAsync("/dialogs");
        var button = Page.GetByRole(AriaRole.Button, new() { Name = "Actions" });
        await Expect(button).ToHaveAttributeAsync("aria-expanded", "false");

        await button.ClickAsync();

        await Expect(Page.GetByRole(AriaRole.Button, new() { Name = "Actions", Expanded = true })).ToBeVisibleAsync();
        var menu = Page.GetByRole(AriaRole.Menu, new() { Name = "Actions" });
        await Expect(menu.GetByRole(AriaRole.Menuitem)).ToHaveTextAsync(new[] { "Copy", "Paste", "Delete" });
        await Expect(menu.GetByRole(AriaRole.Menuitem, new() { Name = "Copy" })).ToBeFocusedAsync();
        await Page.Keyboard.PressAsync("ArrowDown");
        await Expect(menu.GetByRole(AriaRole.Menuitem, new() { Name = "Paste" })).ToBeFocusedAsync();

        await menu.GetByRole(AriaRole.Menuitem, new() { Name = "Delete" }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Menu: Delete");
        await Expect(menu).ToHaveCountAsync(0);
        await Expect(button).ToHaveAttributeAsync("aria-expanded", "false");
    }

    [Fact]
    public async Task Escape_closes_the_menu_and_gives_the_focus_back_to_its_button()
    {
        await Page.GotoAsync("/dialogs");
        var button = Page.GetByRole(AriaRole.Button, new() { Name = "Actions" });
        await button.ClickAsync();
        await Expect(Page.GetByRole(AriaRole.Menuitem, new() { Name = "Copy" })).ToBeFocusedAsync();

        await Page.Keyboard.PressAsync("Escape");

        await Expect(Page.GetByRole(AriaRole.Menu)).ToBeHiddenAsync();
        await Expect(button).ToBeFocusedAsync();
        await Expect(Status).ToHaveTextAsync("Menu closed by Escape");
    }

    [Fact]
    public async Task Tabs_select_by_click_and_by_the_arrow_keys()
    {
        await Page.GotoAsync("/dialogs");
        var tabs = Page.GetByRole(AriaRole.Tablist, new() { Name = "Gallery tabs" });
        await Expect(tabs.GetByRole(AriaRole.Tab, new() { Selected = true })).ToHaveTextAsync("First tab");
        await Expect(Page.GetByRole(AriaRole.Tabpanel)).ToHaveTextAsync("The first panel's content.");

        await tabs.GetByRole(AriaRole.Tab, new() { Name = "Second tab" }).ClickAsync();
        await Expect(tabs.GetByRole(AriaRole.Tab, new() { Name = "Second tab" })).ToHaveAttributeAsync("aria-selected", "true");
        await Expect(Page.GetByRole(AriaRole.Tabpanel)).ToHaveCountAsync(1);
        await Expect(Id("panel-1")).ToBeVisibleAsync();
        await Expect(Id("panel-0")).ToBeHiddenAsync();

        await Page.Keyboard.PressAsync("ArrowRight");
        var third = tabs.GetByRole(AriaRole.Tab, new() { Name = "Third tab", Selected = true });
        await Expect(third).ToBeFocusedAsync();
        await Expect(Page.GetByRole(AriaRole.Tabpanel)).ToHaveTextAsync("The third panel's content.");
        await Expect(Status).ToHaveTextAsync("Tab: Third tab");
    }
```

Focus management is part of the widget, and `ToBeFocusedAsync` checks each step: the first menu item is focused when the menu opens, Escape gives the focus back to the menu button, and an arrow key moves to the next tab AND selects it. A closed menu removed from the page has count 0; one that is only hidden is hidden. Both pass `ToBeHiddenAsync`.

## Uploads

### Files from memory or from disk

`SetInputFilesAsync` on a file input - found by its label - takes a path, several paths, a `FilePayload` (name, MIME type and bytes held in memory) or several payloads; an empty list clears the input. The browser fires `input` and `change`, so the page uploads exactly as it would for a real choice. From [FileTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/FileTests.cs):

```csharp
[Collection(GalleryCollection.Name)]
public sealed class FileTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private static FilePayload TextFile(string name, string text)
        => new FilePayload { Name = name, MimeType = "text/plain", Buffer = Encoding.UTF8.GetBytes(text) };

    private static string Sha256(string text) => Convert.ToHexStringLower(SHA256.HashData(Encoding.UTF8.GetBytes(text)));

    [Fact]
    public async Task SetInputFilesAsync_sets_one_file_from_memory_and_the_page_uploads_it()
    {
        await Page.GotoAsync("/files");

        await Page.GetByLabel("Single file").SetInputFilesAsync(TextFile("notes.txt", "hello files"));

        await Expect(Id("chosen-single")).ToHaveTextAsync("Chosen (single): notes.txt (11 bytes)");
        await Expect(Id("uploaded-single")).ToHaveTextAsync("Uploaded (single): notes.txt 11 " + Sha256("hello files"));
        var uploads = (await BackendStateAsync()).GetProperty("uploads");
        uploads.GetArrayLength().Should().Be(1);
        uploads[0].GetProperty("name").GetString().Should().Be("notes.txt");
    }

    [Fact]
    public async Task SetInputFilesAsync_sets_a_file_from_disk()
    {
        var folder = Directory.CreateTempSubdirectory("control-gallery-");
        try
        {
            var path = Path.Combine(folder.FullName, "from-disk.txt");
            await File.WriteAllTextAsync(path, "read from disk", TestContext.Current.CancellationToken);
            await Page.GotoAsync("/files");

            await Id("single-file").SetInputFilesAsync(path);

            await Expect(Id("chosen-single")).ToHaveTextAsync("Chosen (single): from-disk.txt (14 bytes)");
            await Expect(Id("uploaded-single")).ToContainTextAsync(Sha256("read from disk"));
        }
        finally
        {
            folder.Delete(true);
        }
    }

    [Fact]
    public async Task SetInputFilesAsync_sets_several_files_and_clears_them()
    {
        await Page.GotoAsync("/files");
        var several = Page.GetByLabel("Several files");

        await several.SetInputFilesAsync(new[] { TextFile("one.txt", "1"), TextFile("two.txt", "22") });

        await Expect(Id("chosen-multiple")).ToHaveTextAsync("Chosen (several): one.txt (1 bytes), two.txt (2 bytes)");
        await Expect(Id("uploaded-multiple")).ToContainTextAsync("two.txt 2 " + Sha256("22"));

        await several.SetInputFilesAsync(Array.Empty<FilePayload>());
        await Expect(Id("chosen-multiple")).ToHaveTextAsync("Chosen (several):");
        await Expect(several).ToHaveValueAsync("");
    }
```

The backend answers each upload with the name, size and SHA-256 of what it received, so the test compares a hash it computed itself with the one the page shows - the whole path proven in one assertion. [Making pages testable](making-pages-testable.md#echo-what-the-backend-received) shows that backend action.

The rules of `SetInputFilesAsync`:

- **The element must be an `input type="file"`**, or a label whose control is one; it may be hidden. The errors say which rule was broken: "Node is not an HTMLInputElement", "Not an input[type=file] element", "Non-multiple file input can only accept single file", "The file to set does not exist: &lt;path&gt;".
- **A `FilePayload` is written to a temporary folder of the context** and set from there. The page sees its name and bytes; its `File.type` follows the name's EXTENSION (the `MimeType` is not used), and `lastModified` is the time it was written.
- **Clean up your own temporary files** - `Directory.CreateTempSubdirectory` with a `finally` - and pass `TestContext.Current.CancellationToken` to file calls.

### A file chooser the page opens

A styled "Choose a file" button often opens a hidden input's chooser from code. The gallery's version, from [files.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/files.rs):

```rust
            Section { title: "A file chooser opened from code", id: "chooser-section",
                input {
                    id: "hidden-file-input",
                    r#type: "file",
                    class: "hidden",
                    "aria-label": "Hidden file input",
                    "data-testid": "hidden-file-input",
                    onchange: move |e| choose(log, "button", e.files(), chosen_button, uploaded_button),
                }
                button {
                    class: BUTTON,
                    "data-testid": "open-file-chooser",
                    onclick: move |_| {
                        if let Some(input) = web::element::<web_sys::HtmlInputElement>("hidden-file-input") {
                            input.click();
                            note(log, "File chooser opened");
                        }
                    },
                    "Choose a file"
                }
                p { class: READOUT, "data-testid": "chosen-button", "Chosen (button): {chosen_button}" }
                p { class: READOUT, "data-testid": "uploaded-button", "Uploaded (button): {uploaded_button}" }
            }
```

`Page.RunAndWaitForFileChooserAsync(action)` - or `WaitForFileChooserAsync()` started BEFORE the click - returns an `IFileChooser` (`IsMultiple`, `Page`, `SetFilesAsync(...)`). While a chooser waiter or a `Page.FileChooser` handler exists, the browser's own file dialog is replaced by the event, so no window ever appears:

```csharp
    [Fact]
    public async Task A_file_chooser_opened_from_code_takes_the_files()
    {
        await Page.GotoAsync("/files");

        var chooser = await Page.RunAndWaitForFileChooserAsync(() => Page.GetByRole(AriaRole.Button, new() { Name = "Choose a file" }).ClickAsync());
        chooser.IsMultiple.Should().BeFalse();
        await chooser.SetFilesAsync(TextFile("chosen.txt", "chosen by the chooser"));

        await Expect(Id("chosen-button")).ToHaveTextAsync("Chosen (button): chosen.txt (21 bytes)");
        await Expect(Id("uploaded-button")).ToContainTextAsync(Sha256("chosen by the chooser"));
    }

    [Fact]
    public async Task WaitForFileChooserAsync_returns_the_chooser_of_a_file_input_clicked_after_it()
    {
        await Page.GotoAsync("/files");
        var waiting = Page.WaitForFileChooserAsync();

        await Page.GetByLabel("Several files").ClickAsync();

        var chooser = await waiting;
        chooser.IsMultiple.Should().BeTrue();
        chooser.Page.Should().BeSameAs(Page);
        await chooser.SetFilesAsync(new[] { TextFile("a.txt", "a"), TextFile("b.txt", "bb") });
        await Expect(Id("chosen-multiple")).ToHaveTextAsync("Chosen (several): a.txt (1 bytes), b.txt (2 bytes)");
    }
```

The uploads travel to the backend as base64 inside a JSON body through the generated client, because the platform maps no `[FromForm]` action; [07 - Files, downloads and generated documents](../07-files-downloads-and-generated-documents.md) covers the backend side.

## Downloads

`Page.RunAndWaitForDownloadAsync(action)` - or `WaitForDownloadAsync()` started before the action - returns an `IDownload`. Each file member waits until the download has ended:

| Member | What it gives |
| --- | --- |
| `SuggestedFilename` | The name the browser would save it under |
| `Url`, `Page` | Where it came from, and the page that started it |
| `FailureAsync()` | `null` when the download completed |
| `CreateReadStreamAsync()` | The content, as a stream |
| `SaveAsAsync(path)` | A copy you keep |
| `PathAsync()`, `DeleteAsync()` | The downloaded file in the context's downloads folder, and its removal |
| `CancelAsync()` | Cancels a download still running (Chrome and Edge) |

The gallery offers an attachment, a link with a `download` name and a download that starts after a delay:

```csharp
    [Fact]
    public async Task An_attachment_download_has_its_suggested_name_and_content()
    {
        await Page.GotoAsync("/files");

        var download = await Page.RunAndWaitForDownloadAsync(() => Page.GetByRole(AriaRole.Link, new() { Name = "Download the attachment" }).ClickAsync());

        download.SuggestedFilename.Should().Be("gallery-attachment.txt");
        download.Url.Should().Be(BaseUrl + "/api/files/attachment.txt");
        (await download.FailureAsync()).Should().BeNull();
        await using var stream = await download.CreateReadStreamAsync();
        using var reader = new StreamReader(stream);
        (await reader.ReadToEndAsync(TestContext.Current.CancellationToken)).Should().Be("Control Gallery attachment\nline 2\n");
    }

    [Fact]
    public async Task A_link_with_a_download_name_is_saved_under_that_name()
    {
        var folder = Directory.CreateTempSubdirectory("control-gallery-");
        try
        {
            await Page.GotoAsync("/files");

            var download = await Page.RunAndWaitForDownloadAsync(() => Page.GetByRole(AriaRole.Link, new() { Name = "Download the report" }).ClickAsync());
            var path = Path.Combine(folder.FullName, download.SuggestedFilename);
            await download.SaveAsAsync(path);

            download.SuggestedFilename.Should().Be("gallery-report.csv");
            (await File.ReadAllTextAsync(path, TestContext.Current.CancellationToken)).Should().Be("name,value\nalpha,1\nbeta,2\n");
            (await download.PathAsync()).Should().NotBeNullOrEmpty();
        }
        finally
        {
            folder.Delete(true);
        }
    }

    [Fact]
    public async Task A_download_that_starts_after_a_delay_is_waited_for()
    {
        await Page.GotoAsync("/files");
        var waiting = Page.WaitForDownloadAsync();

        await Page.GetByRole(AriaRole.Button, new() { Name = "Download after a delay" }).ClickAsync();
        await Expect(Id("files-status")).ToHaveTextAsync("Delayed download requested");
        var download = await waiting;

        download.SuggestedFilename.Should().Be("gallery-delayed.txt");
        await Expect(Id("files-status")).ToHaveTextAsync("Delayed download started");
        download.Page.Should().BeSameAs(Page);
    }

    [Fact]
    public async Task A_saved_download_can_be_deleted()
    {
        await Page.GotoAsync("/files");

        var download = await Page.RunAndWaitForDownloadAsync(() => Page.GetByRole(AriaRole.Link, new() { Name = "Download the attachment" }).ClickAsync());
        var path = await download.PathAsync();
        File.Exists(path).Should().BeTrue();

        await download.DeleteAsync();

        File.Exists(path).Should().BeFalse();
    }
```

Downloads are accepted by default, and the context's downloads folder and its files are REMOVED when the context closes: `SaveAsAsync` whatever you keep. A context made with `AcceptDownloads = false` still reports a download, but its file members fail with "Pass { acceptDownloads: true } when you are creating your browser context." Start the wait before the action; the `RunAndWait...` form does that for you, and with `WaitFor...` keep the task and await it after the action, as the delayed download does. For files the backend generates - CSV, zip, PDF, Excel - see [07 - Files, downloads and generated documents](../07-files-downloads-and-generated-documents.md).

## The clipboard

The clipboard has no API of its own in PlayTest. Grant `clipboard-read` and `clipboard-write` to the context first - needed on Chrome and Edge, harmless on Firefox - then drive the page, read the clipboard with `EvaluateAsync<string>("navigator.clipboard.readText()")`, or use the keyboard (`ControlOrMeta+c`, `ControlOrMeta+v`). The gallery's Copy and Paste buttons use the asynchronous clipboard from Rust, from [clipboard.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/frontend/src/pages/clipboard.rs):

```rust
            Section { title: "The asynchronous clipboard", id: "async-clipboard",
                label { class: "flex items-center gap-2",
                    "Text to copy"
                    input { class: INPUT, "data-testid": "copy-text", value: "{text}", oninput: move |e| text.set(e.value()) }
                }
                div { class: "flex gap-2",
                    button {
                        class: BUTTON,
                        "data-testid": "copy-button",
                        onclick: move |_| {
                            let value = text();
                            spawn(async move {
                                let clipboard = web::window().navigator().clipboard();
                                match JsFuture::from(clipboard.write_text(&value)).await {
                                    Ok(_) => note(log, format!("Copied: {value}")),
                                    Err(error) => note(log, format!("Copy failed: {}", web::js_text(&error))),
                                }
                            });
                        },
                        "Copy"
                    }
                    button {
                        class: BUTTON,
                        "data-testid": "paste-button",
                        onclick: move |_| {
                            spawn(async move {
                                let clipboard = web::window().navigator().clipboard();
                                match JsFuture::from(clipboard.read_text()).await {
                                    Ok(value) => {
                                        let value = value.as_string().unwrap_or_default();
                                        note(log, format!("Pasted: {value}"));
                                        pasted.set(value);
                                    }
                                    Err(error) => note(log, format!("Paste failed: {}", web::js_text(&error))),
                                }
                            });
                        },
                        "Paste"
                    }
                }
                p { class: READOUT, "data-testid": "pasted-text", "Pasted: {pasted}" }
```

The tests, from [ClipboardTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/ClipboardTests.cs), go through the buttons and through the keyboard:

```csharp
[Collection(GalleryCollection.Name)]
public sealed class ClipboardTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    private ILocator Status => Id("clipboard-status");

    [Fact]
    public async Task Copy_and_Paste_go_through_the_clipboard_once_permitted()
    {
        await Context.GrantPermissionsAsync(new[] { "clipboard-read", "clipboard-write" });
        await Page.GotoAsync("/clipboard");

        await Page.GetByRole(AriaRole.Button, new() { Name = "Copy" }).ClickAsync();
        await Expect(Status).ToHaveTextAsync("Copied: Gallery clipboard text");
        (await Page.EvaluateAsync<string>("navigator.clipboard.readText()")).Should().Be("Gallery clipboard text");

        await Page.GetByLabel("Text to copy").FillAsync("Something else");
        await Page.GetByRole(AriaRole.Button, new() { Name = "Copy" }).ClickAsync();
        await Page.GetByRole(AriaRole.Button, new() { Name = "Paste" }).ClickAsync();
        await Expect(Id("pasted-text")).ToHaveTextAsync("Pasted: Something else");
    }

    [Fact]
    public async Task The_keyboard_copies_from_one_field_and_pastes_into_another()
    {
        await Context.GrantPermissionsAsync(new[] { "clipboard-read", "clipboard-write" });
        await Page.GotoAsync("/clipboard");
        var source = Page.GetByLabel("Source field");
        var scratch = Page.GetByLabel("Scratch field");

        await source.FocusAsync();
        await Page.Keyboard.PressAsync("ControlOrMeta+a");
        await Page.Keyboard.PressAsync("ControlOrMeta+c");
        await Expect(Status).ToHaveTextAsync("copy event");

        await scratch.FocusAsync();
        await Page.Keyboard.PressAsync("ControlOrMeta+v");

        await Expect(scratch).ToHaveValueAsync("Copy me with the keyboard");
        await Expect(Id("clipboard-log")).ToContainTextAsync("paste event");
        await Expect(Status).ToHaveTextAsync("input scratch=Copy me with the keyboard");
    }
```

> [!IMPORTANT]
> A browser has ONE clipboard for all its contexts. Never run clipboard tests in parallel on one browser: the sample keeps all its tests in one collection, so they run one at a time.

## Popups and new tabs

A link with `target="_blank"`, `window.open`, or a click with a modifier opens a new page. `Page.RunAndWaitForPopupAsync(action)` returns it as an `IPage`; the context also reports it as one of its pages (`Context.RunAndWaitForPageAsync`, `Context.Pages`). Assert on it like any page; `OpenerAsync()` returns the opening page and `CloseAsync()` closes it. From [PopupTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/tests/Shared/PopupTests.cs):

```csharp
[Collection(GalleryCollection.Name)]
public sealed class PopupTests(GalleryFixture fixture) : ApplicationTests(fixture)
{
    [Fact]
    public async Task A_link_to_a_new_tab_opens_a_popup_page()
    {
        await Page.GotoAsync("/popups");

        var popup = await Page.RunAndWaitForPopupAsync(() => Page.GetByRole(AriaRole.Link, new() { Name = "Open the target in a new tab" }).ClickAsync());

        await Expect(popup.GetByTestId("popup-target-marker")).ToHaveTextAsync("This is the popup target page.");
        await Expect(popup.GetByTestId("popup-opened-by")).ToHaveTextAsync("Opened by: link");
        await Expect(popup.GetByTestId("popup-has-opener")).ToHaveTextAsync("Has opener: false");
        await Expect(popup).ToHaveTitleAsync("Popup target - Control Gallery");
        // The application's router keeps the query string it was opened with and drops it from the address.
        popup.Url.Should().Be(BaseUrl + "/popup-target");
        Context.Pages.Should().HaveCount(2);
    }

    [Fact]
    public async Task Window_open_opens_a_page_that_knows_its_opener()
    {
        await Page.GotoAsync("/popups");

        var popup = await Context.RunAndWaitForPageAsync(() => Page.GetByRole(AriaRole.Button, new() { Name = "Open with window.open" }).ClickAsync());

        await Expect(popup.GetByTestId("popup-opened-by")).ToHaveTextAsync("Opened by: window-open");
        await Expect(popup.GetByTestId("popup-has-opener")).ToHaveTextAsync("Has opener: true");
        (await popup.OpenerAsync()).Should().BeSameAs(Page);
        await Expect(Id("popups-status")).ToHaveTextAsync("window.open: opened");

        await popup.CloseAsync();
        popup.IsClosed.Should().BeTrue();
        Context.Pages.Should().HaveCount(1);
    }

    [Fact]
    public async Task WaitForPopupAsync_returns_a_popup_an_action_opens_after_it()
    {
        await Page.GotoAsync("/popups");
        var waiting = Page.WaitForPopupAsync();

        await Page.GetByRole(AriaRole.Link, new() { Name = "Open the target in a new tab" }).ClickAsync();

        var popup = await waiting;
        await popup.BringToFrontAsync();
        await Expect(popup.GetByTestId("popup-opened-by")).ToHaveTextAsync("Opened by: link");
        Context.Pages.Should().Contain(popup);
    }
```

The target page says who opened it - the query it was opened with and whether it has an opener - so each check is a text assertion; [Making pages testable](making-pages-testable.md#say-on-a-new-tab-who-opened-it) shows it. Things to know:

- **Start the wait BEFORE the action.** The `RunAndWait...` form does that. A waiter fails after its time limit ("Timeout &lt;n&gt;ms exceeded. Waiting for event "popup".") and at once when its page or context closes.
- **A popup starts with its context's settings** - viewport, color scheme, locale, time zone - and time limits, before its first script runs, and it gets the context's routes from its start.
- **`OpenerAsync()` returns the opening page also for a `noopener` link**, though the page itself sees no opener ("Has opener: false").
- **The gallery's router drops the query string from the address** after reading it, so `popup.Url` has no `?from=link`.

## On Firefox

Firefox is driven over WebDriver BiDi, whose commands cover less than the protocol Chrome and Edge speak. A call that needs something Firefox cannot do FAILS AT THE CALL - it is never skipped - with `PlayTestNotSupportedException` and the message form "&lt;What&gt; is not supported on Firefox; this test cannot pass on Firefox." The cases this page meets:

| What | Calls that meet it |
| --- | --- |
| HTML5 drag and drop | `DragToAsync` / `DragAndDropAsync` with a draggable source; pointer-event drags work |
| Reading an element's accessible name, description or role | `ToHaveAccessibleDescriptionAsync`; `ToHaveAccessibleNameAsync` with a regular expression or `IgnoreCase` (an exact name works) |
| Reading an element's JavaScript properties other than value, checked and indeterminate | `ToHaveJSPropertyAsync` for any other property |
| Touch input, and emulating a touch screen | `TapAsync`, `page.Touchscreen.TapAsync`, `HasTouch = true` |
| Cancelling a download | `IDownload.CancelAsync` of a download still running |

Firefox has no clipboard permissions and needs none, and with Shift held it reports a key named by its value in upper case - name keys by code. To run a test on Chrome and Edge only, name them: `[PlayTestBrowser(Browser.Chrome, Browser.Edge)]` - see [Canvas, audio and evidence](canvas-audio-and-evidence.md#several-browsers).

## Pitfalls

- **Attaching a dialog handler that never answers.** The action that opened the dialog times out. With no handler at all, dialogs are answered for you.
- **Starting a wait after the action.** A popup, download or file chooser that already happened is missed. Use the `RunAndWait...` forms.
- **Expecting a held key to repeat by itself.** It does not; a second `DownAsync` is the repeat.
- **Asserting an exact pointer-move count or an exact dragged value.** Use a lower bound and a small range.
- **Calling `UncheckAsync` on a radio button.** Check another radio in the group instead.
- **Leaving downloads in the context's folder.** It is removed when the context closes; `SaveAsAsync` what you keep.
- **Running clipboard tests in parallel on one browser.** There is one clipboard per browser.
- **Using the page's selector shortcuts and expecting strictness.** They take the first match unless `Strict = true`.

---

**Where to go next**

- [Network, state and environment](network-state-and-environment.md) - the calls behind these actions, cookies, storage and what the page sees of the browser
- [Making pages testable](making-pages-testable.md) - the status lines, logs and echoing backend these tests assert against
- [BLUEPRINTS-PlayTest-FormsKeyboardAndPointer.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-FormsKeyboardAndPointer.md) and [BLUEPRINTS-PlayTest-DialogsFilesAndPopups.md](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/BLUEPRINTS-PlayTest-DialogsFilesAndPopups.md) - every recipe of this page, with the files they came from
- [The ControlGallery sample](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/tree/main/samples/ControlGallery) - the application and its tests
