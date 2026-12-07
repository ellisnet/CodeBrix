<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Endpoint kinds</sub>

# Endpoint kinds

**This chapter is the catalog of every kind of REST endpoint a CodeBrix.WebPlatform backend can declare to deliver data to its frontends, and every kind of value those endpoints carry - each shown end to end: the C# declaration on the backend, the Rust the generator writes from it, and the call a page makes.** Scan the table below for the kind you need, jump to its section, and copy the shape. [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) explains the rules behind all of them; this chapter shows what each rule produces.

Live data pushed from the backend through SignalR hubs has its own chapter, [06 - Live updates with SignalR](06-live-updates-with-signalr.md), and so do files, [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md). This catalog points to both rather than repeating them.

## The kinds at a glance

| Kind | Backend declaration | What the frontend gets | Section |
|---|---|---|---|
| Reading data | `[HttpGet]` returning `ActionResult<T>`, `Task<T>`, `ValueTask<T>`, or `IActionResult` with `[ProducesResponseType]` | `async fn name(..) -> ApiResult<T>` | [Reading data](#reading-data) |
| Public facts and content | `[AllowAnonymous]` GET; a slug as a required query value | A function that calls with `Auth::Public` | [Anonymous facts](#anonymous-facts-about-the-application), [content by slug](#content-by-slug-as-a-query-value) |
| Lists and paging | A list answer plus a page model; optional paging query values | `ApiResult<Vec<T>>`, a page struct, an `<Action>Query` struct | [Lists and paging](#lists-and-paging) |
| Query values | `[FromQuery]` parameters, nullable or `[WireOptional]` | Arguments, `Option` for optional ones | [Query values and query classes](#query-values-and-query-classes) |
| Query classes | `[FromQuery] SomeFilter filter` | One query value per property, gathered into `<Action>Query` | [A filter class](#a-filter-class-read-from-the-query-string) |
| Route values | `{id:guid}`, `{id:int}`, `[FromRoute]`, `[controller]` | Leading arguments, encoded into the path | [Route values](#route-values) |
| Creating | `[HttpPost]`, 201 with the new model | `create(&request) -> ApiResult<T>` | [Create, replace and delete](#create-replace-and-delete-with-201-200-and-204) |
| Updating | `[HttpPut("{id}")]`, 200 with the model | `update(id, &request) -> ApiResult<T>` | [A PUT that keeps a value](#a-put-that-keeps-a-value-it-leaves-out) |
| Patching | `[HttpPatch("{id}")]` with a `[WireOptional]` body class | `patch(id, &patch)`; `None` fields sent as null | [A PATCH](#a-patch-that-changes-only-what-is-sent) |
| Deleting | `[HttpDelete("{id}")]`, 204 | `delete(id) -> ApiResult<()>` | [Create, replace and delete](#create-replace-and-delete-with-201-200-and-204) |
| Contract classes and optional values | `[WireRequired]` class, `[WireOptional]` member, nullable value types | Structs with plain or `Option` fields | [Contract classes and optional values](#contract-classes-and-optional-values) |
| Enums | An enum, as its number or (with the converter on the type) its name | A Rust enum with `ALL`, `as_str()`, `value()`, `from_value()` | [Enums](#enums) |
| Dates | `DateOnly`; `DateTime` and `DateTimeOffset` | The shared crate's `Date`; ISO 8601 `String` | [Dates and instants](#dates-and-instants) |
| Numbers and exact money | `int`, `double`, `decimal`; `[WireType]`; the build program's `RustTypeMap` | `i32`, `f64`; a money type of your own | [Numbers and exact money](#numbers-and-exact-money) |
| Dictionaries and generic models | `Dictionary<string, T>`; `Page<T>` | `BTreeMap<String, T>`; `PageOfT` | [Dictionaries and generic models](#dictionaries-and-generic-models) |
| Raw JSON | `JsonElement` | `serde_json::Value` | [Raw JSON](#raw-json) |
| Text | `string` and the string-like types | `String`, `&str` arguments, `Option<String>` | [Text and string-like values](#text-and-string-like-values) |
| Files and downloads | `[WireFile]`, `[WireFile(CanSeek = true)]` | `_url`, `_bytes`, `_stream`, plus `_range` and `_stream_from` | [Files and downloads](#files-and-downloads) |
| Problem answers | `ApiProblems`, `ApiProblemResult`, bodiless 4xx | `ApiError` | [Problem answers](#problem-answers) |
| Live data | A hub with `[WireHub("/path")]` | A hub type with methods, streams and message handlers | [Live data through hubs](#live-data-through-hubs) |

## How each entry is laid out

Each entry shows up to three blocks in order: the backend declaration, what the generator writes from it, and the frontend call. The generated Rust is build output - it lives in each frontend's `src/generated` folder, which is never committed - so it is shown to tell you what to call, never to copy.

Most entries come from the sample applications in the [CodeBrix.WebPlatform repository](https://github.com/ellisnet/CodeBrix.WebPlatform): WorkSite (a signed-in time-tracking application with PostgreSQL), ApplicationSplitter (one backend with several frontend applications) and SoundAndPicture (pictures and sound on one timeline). The rest are introduced as **patterns**: illustrative code from the blueprint files, using an expenses example, that no application in the repository contains.

## Reading data

### Declare the answer by the return type

An action returning `ActionResult<T>` - or `T`, `Task<T>` or `ValueTask<T>` - declares a 200 answer of `T` by itself, with no attribute. A collection type becomes `Vec<T>` in Rust. From ApplicationSplitter's [AdminController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Controllers/AdminController.cs):

```csharp
    /// <summary>Every account.</summary>
    /// <returns>The accounts, by number.</returns>
    [HttpGet("users")]
    public ActionResult<IReadOnlyList<TeamMember>> Users()
    {
        lock (Gate)
        {
            return Members.Select(Copy).ToArray();
        }
    }
```

What the generator writes for it - adapted from the admin frontend's generated `src/generated/api.rs`, in [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```rust
/// `ApplicationSplitter.Api.Controllers.AdminController`
pub mod admin {
    use super::*;

    /// `GET /api/admin/users` (open to everyone).
    pub async fn users() -> ApiResult<Vec<TeamMember>> {
        client::send_json(Method::GET, "/api/admin/users", None, Auth::Public).await
    }
```

The page loads the list when it opens and keeps the error's sentence, from [users.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/users.rs):

```rust
    let mut load = move || {
        accounts.set(Accounts::Loading);
        spawn(async move {
            accounts.set(match admin::users().await {
                Ok(list) => Accounts::Ready(list),
                Err(e) => Accounts::Failed(e.message()),
            });
        });
    };
    use_hook(load);
```

`return NotFound();` from such an action still produces the standard problem body below `/api`, because the Backend package adds one to every bodiless 4xx. An action has one success shape: two different body types, or a body on one path and none on another, is a mapping problem.

### Declare the answer with Task or ValueTask

An action that always succeeds with a body - a list, a total, a fixed set of choices - can return the model itself, asynchronously, and needs no attribute. These are patterns, from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
/// <summary>The categories an expense may have.</summary>
/// <returns>The categories.</returns>
[HttpGet("categories")]
[AllowAnonymous]
public ValueTask<IReadOnlyList<string>> Categories() => ValueTask.FromResult(ExpenseCategories.All);
```

```csharp
[HttpGet("/api/expense-totals")]
public async Task<ExpenseTotals> Totals(CancellationToken cancellationToken)
{
    var all = await _book.FindAsync(CurrentUserId, new ExpenseFilter(), cancellationToken);
    return new ExpenseTotals
    {
        ByCategory = all.GroupBy(e => e.Category, StringComparer.Ordinal).ToDictionary(
            g => g.Key,
            g => new CategoryTotal { Count = g.Count(), Amount = g.Sum(e => e.Amount) },
            StringComparer.Ordinal),
        Total = all.Sum(e => e.Amount),
    };
}
```

What the generator writes for them (pattern):

```rust
/// `GET /api/Expenses/categories` (open to everyone).
pub async fn categories() -> ApiResult<Vec<String>> {
    client::send_json(Method::GET, "/api/Expenses/categories", None, Auth::Public).await
}

/// `GET /api/expense-totals` (needs sign-in).
pub async fn totals() -> ApiResult<ExpenseTotals> {
    client::send_json(Method::GET, "/api/expense-totals", None, Auth::Session).await
}
```

`[AllowAnonymous]` on one action of an `[Authorize]` controller makes that one function `Auth::Public`. An action that can also answer a problem (404, 400) still needs `IActionResult` and the attribute, because a `Task<T>` cannot return an `ApiProblem`.

### Declare the answer with ProducesResponseType

The form every WorkSite controller uses: the action returns `IActionResult`, so it can answer a problem on one path and a model on another, and `[ProducesResponseType(typeof(T), status)]` tells the mapper the success answer. Without it, the mapper reports "the success answer is not declared" and the build fails. The generic form, `[ProducesResponseType<T>(status)]`, works the same way; [The generic attribute form](#the-generic-attribute-form-and-an-async-action-name) below shows it, and [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md#write-a-controller-that-backendmapper-can-read) shows a whole controller.

### Anonymous facts about the application

A public page - the sign-in page - can ask the backend for the application's name and version, and whether a demo account can be used, before anyone signs in. The controller carries `[AllowAnonymous]` on the class and one GET that declares its answer type. From WorkSite's [MetaController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/MetaController.cs):

```csharp
/// <summary>Facts about the application the sign-in page shows.</summary>
[ApiController]
[AllowAnonymous]
[Route("api/meta")]
public sealed class MetaController : WorkSiteControllerBase
{
    private static readonly string Version = ReadVersion();

    private readonly DemoAccountState _demo;

    /// <summary>Creates the controller.</summary>
    /// <param name="demo">Whether the demo account was seeded.</param>
    public MetaController(DemoAccountState demo)
    {
        _demo = demo;
    }

    /// <summary>The application name, version and demo account; never the demo password.</summary>
    /// <returns>200 with the facts.</returns>
    [HttpGet]
    [ProducesResponseType(typeof(MetaResponse), StatusCodes.Status200OK)]
    public IActionResult Get() => Ok(new MetaResponse
    {
        Name = "WorkSite",
        Version = Version,
        DemoAccount = new DemoAccountResponse
        {
            Enabled = _demo.Enabled,
            Username = _demo.Enabled ? _demo.Username : string.Empty,
        },
    });
```

The generated function, adapted from WorkSite's generated `src/generated/api.rs` in [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```rust
/// `GET /api/meta` (open to everyone).
pub async fn get() -> ApiResult<MetaResponse> {
    client::send_json(Method::GET, "/api/meta", None, Auth::Public).await
}
```

The sign-in page calls it from a resource and keeps only the success, from [sign_in.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/public/sign_in.rs):

```rust
    let meta = use_resource(|| async { api::meta::get().await.ok() });
```

Only the demo account's username is sent, and only when it is enabled; the password stays a server setting. The same controller reads the version once from the assembly's informational version.

### Content by slug as a query value

A site whose pages fetch their words from the backend needs one call for the frame every page shares, one for the page, and a few for lists. A page's address may be nested (`guides/first-steps`), so the slug cannot be a single route segment: it travels as a required query value. This is a pattern, from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
[ApiController]
[AllowAnonymous]
[Route("api/content")]
public sealed class ContentController : ControllerBase
{
    /// <summary>The frame every page shares: names, navigation, footer, loading lines.</summary>
    [HttpGet("site")]
    public ActionResult<SiteContent> Site() => ContentLibrary.Embedded.Site;

    /// <summary>One page by its slug, given as a query value because a slug may hold a slash ("" for Home).</summary>
    [HttpGet("page")]
    [ProducesResponseType(typeof(ContentPage), StatusCodes.Status200OK)]
    public IActionResult Page([FromQuery][WireRequired] string slug)
    {
        ContentPage page = ContentLibrary.Embedded.FindPage(slug ?? "");
        if (page == null) return new ApiProblemResult(ApiProblems.NotFound());
        return Ok(page);
    }

    /// <summary>The articles of one group, or of every group, in index order.</summary>
    [HttpGet("articles")]
    public ActionResult<IReadOnlyList<PageSummary>> Articles([FromQuery][WireOptional] string group) =>
        new ActionResult<IReadOnlyList<PageSummary>>(ContentLibrary.Embedded.Articles(group));
}
```

In a frontend, the generated module is named after the controller and takes the values in the same order (pattern):

```rust
use crate::generated::api::content;

let page = content::page("guides/first-steps").await?;   // ApiResult<ContentPage>
let all = content::articles(None).await?;                 // ApiResult<Vec<PageSummary>>
```

The Home page's slug is the empty text, and an empty query value arrives as a missing one, so the action reads null as `""` before the lookup. Keep a separate controller per part of the site, so each frontend's generated module is small and named for what it serves.

## Lists and paging

### A paged list with optional query values

A list endpoint with filters and paging, where the page sends only the filters the user set and the backend supplies the defaults and rejects nonsense. Every filter is a nullable value type with `[FromQuery]`, so every one is optional. From WorkSite's [TimeEntriesController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/TimeEntriesController.cs):

```csharp
    /// <summary>Lists one page of entries, newest work date first.</summary>
    /// <param name="from">The first work date, inclusive.</param>
    /// <param name="to">The last work date, inclusive.</param>
    /// <param name="clientId">Only this client's entries.</param>
    /// <param name="projectId">Only this project's entries.</param>
    /// <param name="billable">Only billable (true) or non-billable (false) entries.</param>
    /// <param name="page">The 1-based page (default 1).</param>
    /// <param name="pageSize">The page size, 1 to 100 (default 25).</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the page; 400 for invalid filters.</returns>
    [HttpGet]
    [ProducesResponseType(typeof(TimeEntryPage), StatusCodes.Status200OK)]
    public async Task<IActionResult> List([FromQuery] DateOnly? from, [FromQuery] DateOnly? to, [FromQuery] Guid? clientId,
        [FromQuery] Guid? projectId, [FromQuery] bool? billable, [FromQuery] int? page, [FromQuery] int? pageSize,
        CancellationToken cancellationToken)
    {
        var errors = new ValidationErrors();
        if (page.HasValue && page.Value < 1)
        {
            errors.Add("page", "The page must be 1 or more.");
        }

        if (pageSize.HasValue && (pageSize.Value < 1 || pageSize.Value > 100))
        {
            errors.Add("pageSize", "The page size must be between 1 and 100.");
        }

        if (from.HasValue && to.HasValue && from.Value > to.Value)
        {
            errors.Add("to", "The end date must be on or after the start date.");
        }

        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        var result = await _entries.QueryAsync(CurrentUserId, new TimeEntryFilter
        {
            From = from,
            To = to,
            ClientId = clientId,
            ProjectId = projectId,
            Billable = billable,
            Page = page ?? 1,
            PageSize = pageSize ?? 25,
        }, cancellationToken);
        return Ok(result);
    }
```

The answer is a page model: the items plus the page number, the size and totals over the whole filtered set. From [TimeEntryPage.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Models/TimeEntryPage.cs):

```csharp
/// <summary>One page of time entries, with totals over the whole filtered set.</summary>
[WireRequired]
public sealed class TimeEntryPage
{
    /// <summary>The entries on this page, newest work date first.</summary>
    public IReadOnlyList<TimeEntry> Items { get; set; } = [];

    /// <summary>The 1-based page number.</summary>
    public int Page { get; set; }

    /// <summary>The page size.</summary>
    public int PageSize { get; set; }

    /// <summary>How many entries match the filter in total.</summary>
    public int TotalCount { get; set; }

    /// <summary>The hours of every matching entry, not just this page.</summary>
    public decimal TotalHours { get; set; }
}
```

With more query values than `RustClientOptions.MaxSeparateQueryArguments` (two by default), the generator gathers them into one `ListQuery` struct with a `Default`, in the controller's module - adapted from WorkSite's generated `src/generated/api.rs` in [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```rust
/// `WorkSite.Api.Controllers.TimeEntriesController`
pub mod time_entries {
    use super::*;

    /// The query-string values of [`list`].
    #[derive(Clone, Debug, Default, PartialEq)]
    pub struct ListQuery {
        pub from: Option<Date>,
        pub to: Option<Date>,
        pub client_id: Option<String>,
        pub project_id: Option<String>,
        pub billable: Option<bool>,
        pub page: Option<i32>,
        pub page_size: Option<i32>,
    }

    /// `GET /api/time-entries` (needs sign-in).
    pub async fn list(query: &ListQuery) -> ApiResult<TimeEntryPage> {
        let query_string = QueryString::new().push_opt("from", query.from).push_opt("to", query.to).push_opt("clientId", query.client_id.as_ref()).push_opt("projectId", query.project_id.as_ref()).push_opt("billable", query.billable).push_opt("page", query.page).push_opt("pageSize", query.page_size).build();
        client::send_json(Method::GET, &format!("/api/time-entries{}", query_string), None, Auth::Session).await
    }
```

The frontend keeps the filter as a `ListQuery` and adds the page with a small trait of its own, from [api/ext.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/api/ext.rs):

```rust
pub trait Paged {
    /// The same query for page `page` (at least 1) of `page_size` entries (1 to 100).
    fn paged(self, page: i32, page_size: i32) -> Self;
}

impl Paged for ListQuery {
    fn paged(self, page: i32, page_size: i32) -> ListQuery {
        ListQuery {
            page: Some(page.max(1)),
            page_size: Some(page_size.clamp(1, MAX_PAGE_SIZE)),
            ..self
        }
    }
}
```

And the time log page calls it, re-running whenever an entry changes, from [time.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/time.rs):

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

What to notice: `Guid?` and `DateOnly?` become `Option<String>` and `Option<Date>`; the page-size limit is the backend's, and the frontend keeps the same number as a constant (`MAX_PAGE_SIZE`), so a change must be made in both; a collection in the query string is not supported by the mapper.

### One generic page model for every list

When several lists are paged the same way, one generic contract class saves a page class per item type. A closed form used by an action (`Page<Expense>`) becomes a generated struct of its own, named `PageOfExpense`; the open generic is never generated. This is a pattern, from [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md):

```csharp
/// <summary>
/// One page of any list, with the size of the whole list. A closed form of it (<c>Page&lt;Expense&gt;</c>)
/// is generated as a struct of its own (<c>PageOfExpense</c>).
/// </summary>
/// <typeparam name="T">The item type.</typeparam>
[WireRequired]
public sealed class Page<T>
{
    /// <summary>The items on this page.</summary>
    public IReadOnlyList<T> Items { get; set; } = [];

    /// <summary>The 1-based page number.</summary>
    public int Number { get; set; }

    /// <summary>The most items a page holds.</summary>
    public int Size { get; set; }

    /// <summary>How many items the whole list holds.</summary>
    public int TotalCount { get; set; }
}
```

What the generator writes for `Page<Expense>` in `src/generated/models.rs`, and a helper the frontend adds (pattern):

```rust
pub struct PageOfExpense {
    pub items: Vec<Expense>,
    pub number: i32,
    pub size: i32,
    pub total_count: i32,
}
```

```rust
/// How many pages the list has (at least 1).
pub fn page_count(page: &PageOfExpense) -> i32 {
    if page.size <= 0 { 1 } else { ((page.total_count + page.size - 1) / page.size).max(1) }
}
```

Two different .NET types that would get the same generated name are a mapping problem. The action that answers `Page<Expense>` is in [A filter class read from the query string](#a-filter-class-read-from-the-query-string).

## Query values and query classes

The rules, from the AGENT-README's DECLARING A REST ACTION: a parameter with `[FromQuery]`, or a single-value parameter without an attribute, is a query value. It is optional when it is a nullable value type, has a default value, or is a reference type marked `[WireOptional]`. Query keys are the camelCase names. The generated client's `QueryString` skips missing and empty values.

### A filter class read from the query string

One class can keep several optional filters together on the backend and be passed on to a repository, while the frontend still sees plain query values. The mapper spreads a class read with `[FromQuery]` into one query value per settable single-value property. These are patterns, from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
/// <summary>The query of <c>GET /api/expenses</c>, read with <c>[FromQuery]</c>: one query value per property.</summary>
public sealed class ExpenseFilter
{
    /// <summary>The first day, inclusive; none for no lower bound.</summary>
    public DateOnly? From { get; set; }

    /// <summary>The last day, inclusive; none for no upper bound.</summary>
    public DateOnly? To { get; set; }

    /// <summary>Only this category; none for every category.</summary>
    [WireOptional]
    public string Category { get; set; }

    /// <summary>The 1-based page; 1 when absent.</summary>
    public int? Page { get; set; }

    /// <summary>The page size, 1 to 100; 25 when absent.</summary>
    public int? PageSize { get; set; }
}
```

```csharp
[HttpGet]
public async Task<Page<Expense>> List([FromQuery] ExpenseFilter filter, CancellationToken cancellationToken)
{
    var size = Math.Clamp(filter.PageSize ?? 25, 1, MaxPageSize);
    var number = Math.Max(filter.Page ?? 1, 1);
    var matching = await _book.FindAsync(CurrentUserId, filter, cancellationToken);
    return new Page<Expense>
    {
        Items = matching.Skip((number - 1) * size).Take(size).ToList(),
        Number = number,
        Size = size,
        TotalCount = matching.Count,
    };
}
```

What the generator writes in `src/generated/api.rs` (pattern):

```rust
/// The query-string values of [`list`].
#[derive(Clone, Debug, Default, PartialEq)]
pub struct ListQuery {
    pub from: Option<Date>,
    pub to: Option<Date>,
    pub category: Option<String>,
    pub page: Option<i32>,
    pub page_size: Option<i32>,
}

/// `GET /api/Expenses` (needs sign-in).
pub async fn list(query: &ListQuery) -> ApiResult<PageOfExpense> {
    let query_string = QueryString::new().push_opt("from", query.from).push_opt("to", query.to).push_opt("category", query.category.as_ref()).push_opt("page", query.page).push_opt("pageSize", query.page_size).build();
    client::send_json(Method::GET, &format!("/api/Expenses{}", query_string), None, Auth::Session).await
}
```

The frontend fills the fields it cares about and lets `Default` do the rest (pattern):

```rust
use crate::generated::api::expenses::{self, ListQuery};

/// How many expenses one page of the list asks for.
pub const PAGE_SIZE: i32 = 25;

pub fn page_query(category: Option<&str>, page: i32) -> ListQuery {
    ListQuery {
        category: category.map(str::to_string),
        page: Some(page.max(1)),
        page_size: Some(PAGE_SIZE),
        ..Default::default()
    }
}

/// One page of the user's expenses.
pub async fn load_page(category: Option<&str>, page: i32) -> Result<PageOfExpense, ApiError> {
    expenses::list(&page_query(category, page)).await
}
```

Only a nullable value type or a `[WireOptional]` reference type comes out as `Option`; a plain `int` property would be a value the frontend must always send.

### Query values one by one

`RustClientOptions.MaxSeparateQueryArguments` (default 2) is the most query values a generated function takes one by one; above it they are gathered into `<Action>Query`. A build-program test that raises it shows the result. This is a pattern, from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md), using the `MapBackend` and `Generated` helpers shown in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md#pin-what-the-generator-writes-in-the-build-programs-tests):

```csharp
[Fact]
public void a_higher_MaxSeparateQueryArguments_passes_the_filter_values_one_by_one()
{
    //Act
    var api = Generated(MapBackend(), "api.rs", new RustClientOptions { MaxSeparateQueryArguments = 5 });

    //Assert
    api.Should().Contain("pub async fn list(from: Option<Date>, to: Option<Date>, category: Option<&str>, page: Option<i32>, page_size: Option<i32>) -> ApiResult<PageOfExpense> {");
    api.Should().NotContain("pub struct ListQuery {\n        pub from: Option<Date>,\n        pub to: Option<Date>,\n        pub category");
}
```

The option changes every controller's functions at once, and every call site that uses a query struct stops compiling (the compiler points at each). Separate optional arguments make calls long - `list(None, None, Some("travel"), Some(2), None)` - which is why the default is two.

### The browser's local date as a query value

"Today" for the user is not "today" on a UTC server. An endpoint whose figures depend on the day takes one optional `DateOnly?` and falls back to the server's UTC date from the registered `TimeProvider`. From WorkSite's [DashboardController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/DashboardController.cs):

```csharp
    /// <summary>The dashboard as seen on <paramref name="today"/>.</summary>
    /// <param name="today">The browser's local date; the server's UTC date when absent.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the dashboard.</returns>
    [HttpGet]
    [ProducesResponseType(typeof(Dashboard), StatusCodes.Status200OK)]
    public async Task<IActionResult> Get([FromQuery] DateOnly? today, CancellationToken cancellationToken)
        => Ok(await _dashboard.GetAsync(CurrentUserId, today ?? DateOnly.FromDateTime(_time.GetUtcNow().UtcDateTime), cancellationToken));
```

With one query value, the generated `get` takes it as an argument. The page passes the browser's local calendar date, from [dashboard.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/dashboard.rs):

```rust
    let today = use_hook(browser::today);
```

```rust
    let mut data = use_resource(move || {
        let _ = summaries();
        async move { api::dashboard::get(Some(today)).await }
    });
```

Rules that must not be fooled by the client's clock - a work date at most one day in the future - use the server's UTC date instead.

### An enum as optional text in the query string

A query value that picks one of a fixed set (`client`, `project`, `day`, `week`, `month`) can read as words in the URL, with a default when it is absent and a 400 with a sentence for anything else, numbers included. The parameter is a `string` marked `[WireOptional]`; the action parses it case-insensitively and refuses a numeric string, which `Enum.TryParse` would otherwise accept. From WorkSite's [ReportsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ReportsController.cs):

```csharp
    [HttpGet("summary")]
    [ProducesResponseType(typeof(ReportSummary), StatusCodes.Status200OK)]
    public async Task<IActionResult> Summary([FromQuery] DateOnly? from, [FromQuery] DateOnly? to,
        [FromQuery, WireOptional] string groupBy, [FromQuery] Guid? clientId, [FromQuery] Guid? projectId,
        CancellationToken cancellationToken)
    {
        var errors = new ValidationErrors();
        var (start, end) = Range(errors, from, to);
        var grouping = ReportGroupBy.Client;
        if (!string.IsNullOrWhiteSpace(groupBy)
            && (!Enum.TryParse(groupBy.Trim(), ignoreCase: true, out grouping) || int.TryParse(groupBy, out _)))
        {
            errors.Add("groupBy", "Group by client, project, day, week or month.");
        }

        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        var summary = await _reports.GetSummaryAsync(CurrentUserId, new ReportQuery
        {
            From = start,
            To = end,
            GroupBy = grouping,
            ClientId = clientId,
            ProjectId = projectId,
        }, cancellationToken);
        return Ok(summary);
    }
```

The generated `SummaryQuery.group_by` is `Option<String>`, and the frontend writes the word itself (`self.group_by.key()` in `api/ext.rs`; the whole `ReportFilter` is in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md#downloads-from-the-page)). An empty `groupBy=` arrives as null, and the generated client never sends an empty one, so blank and absent mean the same: the default. An enum inside a model travels differently - see [Enums](#enums).

### A required text query value that may be empty

A search box: the frontend always has a text, so the generated function should take `&str` rather than `Option<&str>`, and an empty text is a real value meaning "everything". The parameter is `[FromQuery, WireRequired] string text`. An empty text value arrives as a missing one - ASP.NET Core binds `text=` as null, and the generated client does not even send an empty value - so the action reads null as empty. These are patterns, from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
[HttpGet("search")]
[ProducesResponseType(typeof(IReadOnlyList<Expense>), StatusCodes.Status200OK)]
public async Task<IActionResult> Search([FromQuery, WireRequired] string text, CancellationToken cancellationToken)
{
    //An empty text arrives as null (ASP.NET Core binds "text=" as missing): treat both as "everything".
    var words = (text ?? string.Empty).Trim();
    var all = await _book.FindAsync(CurrentUserId, new ExpenseFilter(), cancellationToken);
    return Ok(all.Where(e => words.Length == 0
        || e.Description.Contains(words, StringComparison.OrdinalIgnoreCase)
        || (e.ReceiptNumber ?? string.Empty).Contains(words, StringComparison.OrdinalIgnoreCase)).ToList());
}
```

What the generator writes - note `push`, not `push_opt` - and the frontend's call (pattern):

```rust
/// `GET /api/Expenses/search` (needs sign-in).
pub async fn search(text: &str) -> ApiResult<Vec<Expense>> {
    let query_string = QueryString::new().push("text", text).build();
    client::send_json(Method::GET, &format!("/api/Expenses/search{}", query_string), None, Auth::Session).await
}
```

```rust
/// Searches the user's expenses; an empty text finds them all.
pub async fn search(text: &str) -> Result<Vec<Expense>, ApiError> {
    expenses::search(text.trim()).await
}
```

> [!WARNING]
> This works because the backend has nullable reference annotations off, as every CodeBrix backend does. With them on, a non-nullable `string` query parameter answers 400 for an empty value, so it could never be empty: declare it `[WireOptional]` instead.

### A defaulted date range checked in one helper

Two actions that take the same optional `from`/`to` pair must agree on the default period and on the error for a reversed range. A private helper fills the current month from the server's UTC date and records a message under `to` when the range is reversed; the report summary and the CSV export both call it first. From [ReportsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ReportsController.cs):

```csharp
    private (DateOnly From, DateOnly To) Range(ValidationErrors errors, DateOnly? from, DateOnly? to)
    {
        var today = DateOnly.FromDateTime(_time.GetUtcNow().UtcDateTime);
        var start = from ?? ReportPeriods.StartOfMonth(today);
        var end = to ?? ReportPeriods.EndOfMonth(today);
        if (start > end)
        {
            errors.Add("to", "The end date must be on or after the start date.");
        }

        return (start, end);
    }
```

## Route values

A parameter whose name matches a route token, or one marked `[FromRoute]`, is a route value. Route values come first among the generated function's arguments, in path order, and are encoded into the path. Route constraints (`:guid`, `:int`) are dropped from the generated path. Catch-all parameters (`{*rest}`), optional route parameters (`{id?}`) and default values (`{page=1}`) are not supported.

### A POST that takes only a route value

An action on one thing, named by its id in the address: toggle, archive, approve. There is no body, so the generated call sends none; because the request is a POST, the shared client adds the request marker. From ApplicationSplitter's [AdminController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Controllers/AdminController.cs):

```csharp
    /// <summary>Switches an account between enabled and disabled.</summary>
    /// <param name="id">The account's number.</param>
    /// <returns>The account as it is now, or 404.</returns>
    [HttpPost("users/{id:int}/toggle")]
    public ActionResult<TeamMember> Toggle(int id)
    {
        lock (Gate)
        {
            var member = Members.FirstOrDefault(m => m.Id == id);
            if (member == null)
            {
                return NotFound();
            }

            member.Enabled = !member.Enabled;
            return Copy(member);
        }
    }
```

Generated - an `int` route value is taken by value and encoded; adapted from the admin frontend's generated `src/generated/api.rs` in [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```rust
    /// `POST /api/admin/users/{id}/toggle` (open to everyone).
    pub async fn toggle(id: i32) -> ApiResult<TeamMember> {
        client::send_json(Method::POST, &format!("/api/admin/users/{}/toggle", encode(&id.to_string())), None, Auth::Public).await
    }
```

The page puts the server's answer in place of the old row; the whole page is in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md#call-a-state-changing-action-and-put-the-answer-in-its-place). WorkSite's sign-out and refresh actions are the same kind: a POST with no body.

### The controller token and a route that stands alone

`[Route("api/[controller]")]` is resolved by the mapper as ASP.NET Core resolves it. An action template that starts with `/` (or `~/`) does not join the controller's route. `[FromRoute]` may be written out; a parameter named like a route token is a route value either way. These are patterns, from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
[ApiController]
[Authorize]
[Route("api/[controller]")]
public sealed class ExpensesController : WorkSiteControllerBase
{
    // ...
    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(Expense), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ApiProblem), StatusCodes.Status404NotFound)]
    public IActionResult Get([FromRoute] Guid id)
    {
        var expense = _book.Find(CurrentUserId, id);
        return expense == null ? ItemNotFound() : Ok(expense);
    }

    // ...
    [HttpGet("/api/expense-totals")]
    public async Task<ExpenseTotals> Totals(CancellationToken cancellationToken)
    // ...
}
```

```rust
/// `GET /api/Expenses/{id}` (needs sign-in).
pub async fn get(id: &str) -> ApiResult<Expense> {
    client::send_json(Method::GET, &format!("/api/Expenses/{}", encode(id)), None, Auth::Session).await
}

/// `GET /api/expense-totals` (needs sign-in).
pub async fn totals() -> ApiResult<ExpenseTotals> {
    client::send_json(Method::GET, "/api/expense-totals", None, Auth::Session).await
}
```

The `[controller]` token keeps the class name's casing, so the generated address is `/api/Expenses`. ASP.NET Core matches routes without regard to case, so it works, but logs, a proxy's rules and the browser's address bar show the capital; spell the route out when that matters. Keep a route that stands alone below `/api`, where the platform's API answers apply. The stand-alone route does not also answer below the controller's prefix.

## Creating, updating, patching and deleting

Every one of these changes state, so every generated call carries the request marker; a request without it is answered 400 `missing_request_header`. The 400, 404 and 409 answers of the same set are in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md#create-update-and-delete-with-their-standard-answers).

### Create, replace and delete with 201, 200 and 204

POST declares 201 with the created model, PUT 200 with the replaced one (route value, then body), DELETE 204 with no body. Adapted from WorkSite's `TimeEntriesController.cs` in [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
    /// <summary>Records an entry.</summary>
    /// <param name="request">The entry's values; <c>isBillable</c> defaults to the project's setting.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>201 with the entry; 400 (including an archived project).</returns>
    [HttpPost]
    [ProducesResponseType(typeof(TimeEntry), StatusCodes.Status201Created)]
    public async Task<IActionResult> Create([FromBody] TimeEntryRequest request, CancellationToken cancellationToken)
            // ...
            return Created($"/api/time-entries/{entry.Id}", entry);
    // ...
    /// <summary>Replaces an entry's values.</summary>
    /// <param name="id">The entry id.</param>
    /// <param name="request">The new values; <c>isBillable</c> is kept when absent.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 with the entry; 400; 404.</returns>
    [HttpPut("{id:guid}")]
    [ProducesResponseType(typeof(TimeEntry), StatusCodes.Status200OK)]
    public async Task<IActionResult> Update(Guid id, [FromBody] TimeEntryRequest request, CancellationToken cancellationToken)
    // ...
    /// <summary>Deletes an entry.</summary>
    /// <param name="id">The entry id.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>204; 404.</returns>
    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    public async Task<IActionResult> Delete(Guid id, CancellationToken cancellationToken)
    {
        if (!await _entries.DeleteAsync(CurrentUserId, id, cancellationToken))
        {
            return ItemNotFound();
        }

        await _changes.NotifyAsync(CurrentUserId, ChangedEntity.TimeEntry, ChangeKind.Deleted, id);
        return NoContent();
    }
```

Generated - create and update return `ApiResult<T>` through `send_json`, delete returns `ApiResult<()>` through `send_empty`; adapted from WorkSite's generated `src/generated/api.rs` in the same blueprint file:

```rust
    /// `POST /api/time-entries` (needs sign-in).
    pub async fn create(request: &TimeEntryRequest) -> ApiResult<TimeEntry> {
        client::send_json(Method::POST, "/api/time-entries", Some(client::body(request)?), Auth::Session).await
    }

    /// `PUT /api/time-entries/{id}` (needs sign-in).
    pub async fn update(id: &str, request: &TimeEntryRequest) -> ApiResult<TimeEntry> {
        client::send_json(Method::PUT, &format!("/api/time-entries/{}", encode(id)), Some(client::body(request)?), Auth::Session).await
    }

    /// `DELETE /api/time-entries/{id}` (needs sign-in).
    pub async fn delete(id: &str) -> ApiResult<()> {
        client::send_empty(Method::DELETE, &format!("/api/time-entries/{}", encode(id)), None, Auth::Session).await
    }
```

The page calls `api::time_entries::delete(&entry.id)` and treats an entry that is already gone as deleted ([04](04-the-backend-contract-and-the-generated-client.md#treat-a-not-found-answer-to-a-delete-as-already-deleted)). `Created(...)` and `Ok(...)` both decode the same way in the frontend; the status is the backend's own record of what happened.

### The generic attribute form and an Async action name

Controllers that follow the .NET habit of `...Async` action names and the generic attribute form still get idiomatic Rust: `[ProducesResponseType<Expense>(StatusCodes.Status201Created)]` declares the success answer as the `typeof` form does, and an action named `CreateAsync` gets the function `create`. Error answers may be declared too; their body type must be `ApiProblem` or absent, and they change nothing in the generated code. This is a pattern, from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
[HttpPost]
[ProducesResponseType<Expense>(StatusCodes.Status201Created)]
[ProducesResponseType(typeof(ApiProblem), StatusCodes.Status400BadRequest)]
public async Task<IActionResult> CreateAsync([FromBody] ExpenseRequest request, CancellationToken cancellationToken)
{
    var errors = new ValidationErrors();
    if (request.ProjectId == null)
    {
        errors.Add("projectId", "Choose a project.");
    }
    else if (await _projects.GetAsync(CurrentUserId, request.ProjectId.Value, cancellationToken) == null)
    {
        errors.Add("projectId", "Choose one of your projects.");
    }

    CheckCategory(errors, request.Category);
    CheckDescription(errors, request.Description);
    CheckAmount(errors, request.Amount);
    if (request.Details is { ValueKind: not JsonValueKind.Object and not JsonValueKind.Null })
    {
        errors.Add("details", "The details must be a JSON object.");
    }

    if (errors.HasErrors)
    {
        return Invalid(errors);
    }

    var expense = new Expense
    {
        // ...
    };
    _book.Add(expense);
    return Created($"/api/expenses/{expense.Id}", expense);
}
```

```rust
/// `POST /api/Expenses` (needs sign-in).
pub async fn create(request: &ExpenseRequest) -> ApiResult<Expense> {
    client::send_json(Method::POST, "/api/Expenses", Some(client::body(request)?), Auth::Session).await
}
```

ASP.NET Core drops the `Async` suffix from action names too (its `SuppressAsyncSuffixInActionNames` option, on by default), so `CreatedAtAction(nameof(CreateAsync), ..)` does not find the action; answer `Created(location, body)` instead.

### A PUT that keeps a value it leaves out

One request type can serve both create and update, with some values optional on update: absent means "leave it as it is", not "reset it". The request property is a nullable value type, and the update action reads the existing record first. From WorkSite's [ClientsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ClientsController.cs):

```csharp
    [HttpPut("{id:guid}")]
    [ProducesResponseType(typeof(Client), StatusCodes.Status200OK)]
    public async Task<IActionResult> Update(Guid id, [FromBody] ClientRequest request, CancellationToken cancellationToken)
    {
        var userId = CurrentUserId;
        var existing = await _clients.GetAsync(userId, id, cancellationToken);
        if (existing == null)
        {
            return ItemNotFound();
        }

        var (input, errors) = Read(request, request?.IsArchived ?? existing.IsArchived);
        if (errors.HasErrors)
        {
            return Invalid(errors);
        }
```

The request class documents the rule on the property - adapted from `ClientRequest.cs` in the same blueprint file:

```csharp
/// <summary>PUT only: whether the client is archived; left unchanged when absent.</summary>
public bool? IsArchived { get; set; }
```

A nullable value type is optional in the generated Rust model (`Option<bool>`) unless `[WireRequired]` is placed directly on it.

### A PATCH that changes only what is sent

A small edit - rename an expense, correct its amount - where sending the whole item back would race with other edits. `[HttpPatch("{id:guid}")]` takes a body class marked `[WireOptional]` on the class, so every member is optional; the action changes what is not null. These are patterns, from [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

```csharp
/// <summary>The body of <c>PATCH /api/expenses/{id}</c>: only what is sent changes.</summary>
[WireOptional]
public sealed class ExpensePatch
{
    /// <summary>A new category, or null to keep it.</summary>
    public string Category { get; set; }

    /// <summary>A new description, or null to keep it.</summary>
    public string Description { get; set; }

    /// <summary>A new amount, or null to keep it.</summary>
    [WireType("Money", Import = "crate::money::Money")]
    public decimal? Amount { get; set; }
}
```

```csharp
[HttpPatch("{id:guid}")]
[ProducesResponseType(typeof(Expense), StatusCodes.Status200OK)]
public IActionResult Patch(Guid id, [FromBody] ExpensePatch patch)
{
    var expense = _book.Find(CurrentUserId, id);
    if (expense == null)
    {
        return ItemNotFound();
    }

    var errors = new ValidationErrors();
    if (patch.Category != null)
    {
        CheckCategory(errors, patch.Category);
    }

    if (patch.Description != null)
    {
        CheckDescription(errors, patch.Description);
    }

    if (patch.Amount != null)
    {
        CheckAmount(errors, patch.Amount.Value);
    }

    if (errors.HasErrors)
    {
        return Invalid(errors);
    }

    _book.Change(expense, e =>
    {
        e.Category = patch.Category?.Trim() ?? e.Category;
        e.Description = patch.Description?.Trim() ?? e.Description;
        e.Amount = patch.Amount ?? e.Amount;
    });
    return Ok(expense);
}
```

What the generator writes in `models.rs`, then `api.rs`, and the frontend's call (pattern):

```rust
pub struct ExpensePatch {
    #[serde(default)]
    pub category: Option<String>,
    #[serde(default)]
    pub description: Option<String>,
    #[serde(default)]
    pub amount: Option<Money>,
}

/// `PATCH /api/Expenses/{id}` (needs sign-in).
pub async fn patch(id: &str, patch: &ExpensePatch) -> ApiResult<Expense> {
    client::send_json(Method::PATCH, &format!("/api/Expenses/{}", encode(id)), Some(client::body(patch)?), Auth::Session).await
}
```

```rust
/// Changes only the description (`PATCH`): the fields left `None` are sent as null and kept.
pub async fn rename(id: &str, description: &str) -> Result<Expense, ApiError> {
    let patch = ExpensePatch { description: Some(description.to_string()), ..Default::default() };
    expenses::patch(id, &patch).await
}
```

`None` goes on the wire as `null`, not as a missing property, so "null means keep" is the rule this body can express; it cannot say "clear this value". A `[WireType]` on a nullable value type comes out wrapped: `Option<Money>`.

## Contract classes and optional values

### Contract classes the frontends read

A contract class is a plain class with `[WireRequired]` and get/set properties; an enum is an ordinary C# enum. The generator writes `#[serde(rename_all = "camelCase")]` structs with snake_case fields. From ApplicationSplitter's [Order.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Contracts/Order.cs):

```csharp
/// <summary>One made-up order.</summary>
[WireRequired]
public sealed class Order
{
    /// <summary>The order number.</summary>
    public int Number { get; set; }

    /// <summary>Who ordered.</summary>
    public string Customer { get; set; }

    /// <summary>The order's value, in whole currency units.</summary>
    public int Total { get; set; }

    /// <summary>Where the order is on its way.</summary>
    public OrderStatus Status { get; set; }

    /// <summary>The day the order was placed.</summary>
    public DateOnly PlacedOn { get; set; }
}
```

The generated `Order`, with `placed_on: Date`, is in [Calendar dates and instants](#calendar-dates-and-instants). Nullable reference types are off in a CodeBrix backend: never put `?` on a string property. Keep one type per file, in a `Contracts` folder.

### WireRequired on the class, value types speak for themselves

`[WireRequired]` on the class covers every reference-type member: each `string` becomes a Rust `String`, each list a `Vec`. Value types need nothing: `decimal` is always present, `decimal?` becomes an `Option`. Strings that may be "nothing" are sent as `""` and initialized to `string.Empty`, so the promise holds. From WorkSite's [Project.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Models/Project.cs):

```csharp
/// <summary>A piece of work for a client, with computed totals.</summary>
[WireRequired]
public sealed class Project
{
    /// <summary>The project's id.</summary>
    public Guid Id { get; set; }

    /// <summary>The client the project belongs to.</summary>
    public Guid ClientId { get; set; }

    /// <summary>The client's name.</summary>
    public string ClientName { get; set; } = string.Empty;

    /// <summary>The project's name, unique per client ignoring case.</summary>
    public string Name { get; set; } = string.Empty;

    /// <summary>A description, or "".</summary>
    public string Description { get; set; } = string.Empty;

    /// <summary>The hourly rate in US dollars, or null for no rate.</summary>
    public decimal? HourlyRate { get; set; }
```

A class with no reference-type members needs no attribute at all. From [DailyHours.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Models/DailyHours.cs):

```csharp
/// <summary>The hours of one day.</summary>
public sealed class DailyHours
{
    /// <summary>The day.</summary>
    public DateOnly Date { get; set; }

    /// <summary>All hours that day.</summary>
    public decimal Hours { get; set; }

    /// <summary>Billable hours that day.</summary>
    public decimal BillableHours { get; set; }
}
```

The generated struct marks an optional member `#[serde(default)]` and gives it an `Option` type, as the AGENT-README's generated `Client` shows (`pub notes: Option<String>`). A required string that arrives as null makes the frontend report `ApiError::Decode`; either never send null, or mark the member `[WireOptional]`.

### A request field always sent but still validated

A request body's value-type fields may be required in the form, while a missing value should get the backend's own validation message rather than a model-binding error. The property is a nullable value type, so the backend accepts null; `[WireRequired]` directly on it makes the Rust field a plain value. A nullable value type without the attribute stays optional in Rust - used for PUT-only fields. From WorkSite's [TimeEntryRequest.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Contracts/TimeEntryRequest.cs):

```csharp
/// <summary>The body of <c>POST /api/time-entries</c> and <c>PUT /api/time-entries/{id}</c>.</summary>
[WireRequired]
public sealed class TimeEntryRequest
{
    /// <summary>The project the hours were worked on.</summary>
    [WireRequired]
    public Guid? ProjectId { get; set; }

    /// <summary>The day the work was done, at most one day in the future.</summary>
    [WireRequired]
    public DateOnly? WorkDate { get; set; }

    /// <summary>The hours worked: more than 0, at most 24, two decimals at most.</summary>
    [WireRequired]
    public decimal? Hours { get; set; }

    /// <summary>What was done, at most 500 characters; may be empty.</summary>
    public string Description { get; set; }

    /// <summary>Whether the hours are billable; when absent, the project's default on POST and unchanged on PUT.</summary>
    [WireRequired]
    public bool? IsBillable { get; set; }
}
```

The special meaning applies only when `[WireRequired]` is on the property or parameter itself; on the class it does not have that effect. The checks behind it are in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md#check-an-always-sent-value-with-your-own-message).

### A wire class for a server-only model

The data library's `User` holds the password hash and other server-only fields; the API must answer with only the public ones. The wire class (`UserResponse`) lives in the contract library with `[WireRequired]`, and a static mapper in the API project copies the public fields. From WorkSite's [UserResponses.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Infrastructure/UserResponses.cs):

```csharp
/// <summary>Builds the user body the API answers with.</summary>
public static class UserResponses
{
    /// <summary>Copies the public fields of a user.</summary>
    /// <param name="user">The user.</param>
    /// <returns>The response body.</returns>
    public static UserResponse From(User user) => new()
    {
        Id = user.Id,
        Username = user.Username,
        Email = user.Email,
        FirstName = user.FirstName,
        LastName = user.LastName,
        CreatedAt = user.CreatedAt,
    };
}
```

A controller that returned the data library's `User` directly would put the password hash on the wire. [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) covers the data library behind it.

### Rename a property and keep one off the wire

`[JsonPropertyName]` and `[JsonIgnore]` are honored by the serializer and by the mapper alike: the generated field keeps its snake_case Rust name with a `rename`, and the ignored property is not generated at all. These are patterns, from [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md):

```csharp
/// <summary>The supplier's receipt number, when there is one. Sent as <c>receiptNo</c>.</summary>
[JsonPropertyName("receiptNo")]
[WireOptional]
public string ReceiptNumber { get; set; }

// ...

/// <summary>The user it belongs to. Never sent.</summary>
[JsonIgnore]
public Guid OwnerId { get; set; }
```

```rust
    #[serde(rename = "receiptNo")]
    #[serde(default)]
    pub receipt_number: Option<String>,
```

Do not change the serializer's naming policy instead; renames are per property. `[JsonIgnore]` keeps the value off every answer, so a value the frontend should send but never receive needs a request class of its own.

## Enums

### An enum as its number or as its name

By platform rule an enum travels as its number, unless the enum type carries `[JsonConverter(typeof(JsonStringEnumConverter))]`; then it travels as the member's name. The generator sees which and writes a Rust enum either way, with `ALL`, `as_str()`, `value()`, `from_value()` and `Display`. From WorkSite's [ChangeKind.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Hubs/ChangeKind.cs) and [NotificationKind.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Hubs/NotificationKind.cs):

```csharp
/// <summary>What happened to the thing a data-changed notice is about.</summary>
[JsonConverter(typeof(JsonStringEnumConverter))]
public enum ChangeKind
{
    /// <summary>It was created.</summary>
    Created,

    /// <summary>It was changed.</summary>
    Updated,

    /// <summary>It was deleted.</summary>
    Deleted,
}
```

```csharp
/// <summary>How a notification is shown. Sent as its number.</summary>
public enum NotificationKind
{
    /// <summary>For information.</summary>
    Info = 0,

    /// <summary>Good news.</summary>
    Success = 1,

    /// <summary>Something to look at.</summary>
    Warning = 2,
}
```

Generated: the text enum derives `Serialize` and `Deserialize`, while the number enum gets impls of its own that read and write the number - adapted from WorkSite's generated `src/generated/models.rs` in [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md):

```rust
/// `WorkSite.Core.Hubs.ChangeKind`
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum ChangeKind {
    #[default]
    Created,
    Updated,
    Deleted,
}
// ...
/// `WorkSite.Core.Hubs.NotificationKind`
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum NotificationKind {
    #[default]
    Info,
    Success,
    Warning,
}
// ...
impl Serialize for NotificationKind {
    fn serialize<S: serde::Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.serialize_i64(self.value())
    }
}

impl<'de> Deserialize<'de> for NotificationKind {
    fn deserialize<D: serde::Deserializer<'de>>(deserializer: D) -> Result<NotificationKind, D::Error> {
        let value = i64::deserialize(deserializer)?;
        NotificationKind::from_value(value)
            .ok_or_else(|| serde::de::Error::custom(format!("{value} is not a NotificationKind")))
    }
}
```

A page compares members directly, from ApplicationSplitter's [audit.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/audit.rs):

```rust
fn severity_tone(severity: AuditSeverity) -> Tone {
    match severity {
        AuditSeverity::Info => Tone::Grey,
        AuditSeverity::Warning => Tone::Amber,
        AuditSeverity::Critical => Tone::Red,
    }
}
```

> [!WARNING]
> Never register `JsonStringEnumConverter` globally in `Program.cs`: the mapper cannot see it, and the generated code would read numbers the backend does not send. Put the attribute on the enum type. Give a number-sent enum explicit values, as `NotificationKind` does, so reordering members never changes the wire.

A third option, when the wire wants a plain string: WorkSite's report summary sends its grouping back as a lower-case string, built with `query.GroupBy.ToString().ToLowerInvariant()`. An enum in a query value is covered in [An enum as optional text in the query string](#an-enum-as-optional-text-in-the-query-string).

### Filters built from the generated enum helpers

A page can offer "All" plus one filter per value of an enum the backend declares, with counts. Filters hold an `Option<Enum>` (`None` is all) built from `std::iter::once(None)` chained with `ALL`. From ApplicationSplitter's [orders.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/orders.rs):

```rust
                    let count_of = |s: Option<OrderStatus>| list.iter().filter(|o| s.is_none_or(|s| o.status == s)).count();
                    let filters: Vec<(Option<OrderStatus>, String, usize)> = std::iter::once(None)
                        .chain(OrderStatus::ALL.iter().copied().map(Some))
                        .map(|s| (s, s.map(|s| s.to_string()).unwrap_or_else(|| "All".to_string()), count_of(s)))
                        .collect();
```

A select lists the values with the empty value for "All", and compares back with `e.severity.as_str() == wanted`. From [audit.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/audit.rs):

```rust
                                    select { id: "severity", class: "{SELECT} w-40", value: "{severity}", onchange: move |e| severity.set(e.value()),
                                        option { value: "", "All" }
                                        for s in AuditSeverity::ALL {
                                            option { key: "{s}", value: "{s}", "{s}" }
                                        }
                                    }
```

`ALL` lists every value in declaration order, and `Display` writes the member's name. The pressed filter button carries `aria-pressed`; the list and filter patterns are in [09 - Components, forms and styling](09-components-forms-and-styling.md).

## Dates and instants

### Calendar dates and instants

`DateOnly` maps to the shared crate's `Date` (JSON `yyyy-MM-dd`), with calendar helpers. `DateTime` and `DateTimeOffset` map to `String` (ISO 8601). From ApplicationSplitter's [AuditEntry.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/backend/ApplicationSplitter.Api/Contracts/AuditEntry.cs):

```csharp
/// <summary>One made-up line of the admin application's audit log.</summary>
[WireRequired]
public sealed class AuditEntry
{
    /// <summary>The entry's number.</summary>
    public int Id { get; set; }

    /// <summary>When it happened.</summary>
    public DateTimeOffset At { get; set; }

    /// <summary>Who did it: a person's name, or "System".</summary>
    public string Actor { get; set; }

    /// <summary>What was done, such as "Changed the session timeout".</summary>
    public string Action { get; set; }

    /// <summary>What it was done to, such as an account's e-mail address.</summary>
    public string Target { get; set; }

    /// <summary>How much attention the entry deserves.</summary>
    public AuditSeverity Severity { get; set; }
}
```

Generated, with the `Order` from [Contract classes the frontends read](#contract-classes-the-frontends-read) - adapted from the admin frontend's generated `src/generated/models.rs` in [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md):

```rust
/// `ApplicationSplitter.Api.Contracts.AuditEntry`
#[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct AuditEntry {
    pub id: i32,
    pub at: String,
    pub actor: String,
    pub action: String,
    pub target: String,
    pub severity: AuditSeverity,
}
// ...
/// `ApplicationSplitter.Api.Contracts.Order`
#[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct Order {
    pub number: i32,
    pub customer: String,
    pub total: i32,
    pub status: OrderStatus,
    pub placed_on: Date,
}
```

`TimeSpan`, `TimeOnly`, `Uri` and `char` also map to `String`.

### Dates and instants in the browser's terms

A `DateOnly` arrives as `dates::Date`, which has `format_medium()`, `add_days()`, `to_iso()`, `year` and `month`. A `DateTimeOffset` arrives as an ISO 8601 string, and `browser::local_time(&s)` gives "14:05" in the visitor's own time zone. `browser::today()` is the local calendar date, and `dates::month_name` names a month. From ApplicationSplitter's [audit.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/admin/src/pages/audit.rs), [overview.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/overview.rs), [new_quote.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/new_quote.rs) and [orders.rs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/ApplicationSplitter/frontends/sales/src/pages/orders.rs), in that order:

```rust
                                                td { class: "{TD} font-mono text-xs text-zinc-400", "{browser::local_time(&e.at)}" }
```

```rust
    let today = browser::today();
    let description = format!("How {} {} is going so far.", month_name(today.month), today.year);
```

```rust
    let mut valid_until = use_signal(|| browser::today().add_days(30).to_iso());
```

```rust
            td { class: TD, "{order.placed_on.format_medium()}" }
```

`to_iso()` is the form an `input { r#type: "date" }` takes as its value. The imports are `codebrix_webplatform::browser` and `codebrix_webplatform::dates::month_name`. The `Date` type also offers `add_months`, `start_of_week`, `start_of_month`, `end_of_month` and the free functions `format_range` and `days_in_month`; it lives in the shared crate's browser-free part, so the generated `models.rs` compiles in a native test too.

## Numbers and exact money

The integer types map to their Rust equivalents (`int` to `i32`, `long` to `i64`), `float` and `double` to `f32` and `f64`, and `decimal` to `f64` - which reads a JSON number without anything extra but is not exact: 0.1 + 0.2 is not 0.3. WorkSite's hours and rates are `f64` in Rust. For money that must stay exact, map `decimal` to a type of your own, for one value or for the whole application.

### The type map for the whole application

The mapping is applied when the client code is generated, so it belongs to the build program. WorkSite's build program returns its map from one method, the one place to change it. From [WorkSiteFrontend.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend/WorkSiteFrontend.cs):

```csharp
    /// <summary>
    /// The .NET-to-Rust type mapping WorkSite generates its client code with. It is the
    /// platform's default mapping; this is the place to change it for the whole application, for
    /// example <c>types.Map&lt;decimal&gt;(new RustType("Money") { Import = "crate::money::Money" })</c>.
    /// </summary>
    /// <returns>The mapping.</returns>
    public static RustTypeMap CreateTypeMap() => new RustTypeMap();
```

A test pins it, from [WorkSiteFrontendTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/build/WorkSite.BuildFrontend.Tests/WorkSiteFrontendTests.cs):

```csharp
    [Fact]
    public void CreateTypeMap_is_the_platforms_default_mapping()
    {
        //Act
        var found = WorkSiteFrontend.CreateTypeMap().TryGet("System.DateOnly", out var date);

        //Assert
        found.Should().BeTrue();
        date.Name.Should().Be("Date");
    }
```

`RustType` has `Name`, `Import`, `With` (a module that reads and writes the value as JSON, when the type cannot implement `Serialize` and `Deserialize` itself) and `IsCopy` (generated functions take it by value). After changing the mapping, run `generate` and fix what the Rust compiler reports in the pages: that is how a contract change reaches the frontend.

### One exact amount with WireType

`[WireType("Money", Import = "crate::money::Money")]` on each money property overrides the Rust type for that value only. The wire format does not change: the backend still writes a JSON number. These are patterns, from [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md):

```csharp
/// <summary>The amount, exact to the cent. The frontend holds it in its own exact type.</summary>
[WireType("Money", Import = "crate::money::Money")]
public decimal Amount { get; set; }
```

The frontend provides the type, with `Serialize`, `Deserialize`, `Clone`, `Debug` and `PartialEq` (and `ToString` if it is used in a route or query value):

```rust
/// An amount of money, in cents.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Money {
    cents: i64,
}

impl Serialize for Money {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        // The shortest number that reads back as the same f64: 12.34 for 1234 cents.
        serializer.serialize_f64(self.cents as f64 / 100.0)
    }
}

impl<'de> Deserialize<'de> for Money {
    fn deserialize<D: Deserializer<'de>>(deserializer: D) -> Result<Money, D::Error> {
        let value = f64::deserialize(deserializer)?;
        if !value.is_finite() || value.abs() > 9.0e13 {
            return Err(serde::de::Error::custom("an amount of money out of range"));
        }
        Ok(Money { cents: (value * 100.0).round() as i64 })
    }
}
```

What the generator writes in `models.rs` - the import once, the type on each marked value - and a native test that proves the amounts add up:

```rust
use crate::money::Money;
// ...
pub struct CategoryTotal {
    pub count: i32,
    pub amount: Money,
}
```

```rust
#[test]
fn amounts_to_the_cent_read_and_write_exactly() {
    let money: Money = serde_json::from_str("12.34").unwrap();
    assert_eq!(money.cents(), 1234);
    assert_eq!(serde_json::to_string(&money).unwrap(), "12.34");
    let tenth: Money = serde_json::from_str("0.1").unwrap();
    let fifth: Money = serde_json::from_str("0.2").unwrap();
    assert_eq!(tenth + fifth, Money::from_cents(30));
    assert_eq!(serde_json::to_string(&(tenth + fifth)).unwrap(), "0.3");
}
```

The JSON number is read through `f64` and rounded to cents: exact for every amount to the cent, which is why the backend refuses a third decimal (`decimal.Round(amount, 2) != amount`). A struct that holds a type without `Default` gets no `Default` derive, so those structs are built field by field, not with `..Default::default()`.

### Every decimal through RustTypeMap

When every `decimal` in the contract is money, one line in the build program's type map turns them all into the frontend's `Money`. This build-program test makes the change and reads back what the generator writes; it is a pattern, from [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md):

```csharp
[Fact]
public void RustTypeMap_maps_every_decimal_of_the_application_to_one_type()
{
    //Arrange
    var types = WorkSiteFrontend.CreateTypeMap();
    types.Map<decimal>(new RustType("Money") { Import = "crate::money::Money" });

    //Act
    var models = Generated(MapBackend(types), "models.rs");

    //Assert
    models.Should().Contain("use crate::money::Money;")
        .And.Contain("pub struct TimeEntry {")
        .And.Contain("    pub hours: Money,")
        .And.Contain("    pub hourly_rate: Option<Money>,");
    models.Should().NotContain(": f64,");
}
```

It is all or nothing: hours (a `decimal` too) become `Money` as well, and every frontend line that does `f64` arithmetic on them stops compiling. When only some decimals are money, keep the default map and mark the money values with `[WireType]`. Nullable decimals become `Option<Money>`.

## Dictionaries and generic models

### A dictionary of models

Totals per key - per category, per client - where the keys are data, not fields. `Dictionary<string, CategoryTotal>` becomes `BTreeMap<String, CategoryTotal>`; the values need no `[WireRequired]`, because they are always present. These are patterns, from [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md):

```csharp
/// <summary>The signed-in user's expenses added up, per category.</summary>
[WireRequired]
public sealed class ExpenseTotals
{
    /// <summary>Every category that has an expense, by name.</summary>
    public Dictionary<string, CategoryTotal> ByCategory { get; set; } = new();

    /// <summary>Every amount added up.</summary>
    [WireType("Money", Import = "crate::money::Money")]
    public decimal Total { get; set; }
}
```

```rust
pub struct ExpenseTotals {
    pub by_category: BTreeMap<String, CategoryTotal>,
    pub total: Money,
}
```

Only string keys are supported; a dictionary with any other key type is a mapping problem. The map's order is the key order, not the backend's insertion order. The action that builds `ExpenseTotals` is in [Declare the answer with Task or ValueTask](#declare-the-answer-with-task-or-valuetask). A dictionary of strings - `Dictionary<string, string>` - becomes `BTreeMap<String, String>`, as in PlayTest's ControlGallery sample ([FormContracts.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.PlayTest/blob/main/samples/ControlGallery/backend/ControlGallery.Api/Contracts/FormContracts.cs)).

### Generic models

A closed generic contract class gets a combined name: `Page<Widget>` becomes `PageOfWidget`, and each closed form an action uses is generated as a struct of its own. Two different .NET types that would get the same generated name are a problem. The worked example is [One generic page model for every list](#one-generic-page-model-for-every-list). An interface or abstract class as a contract type, `object`, and a class that contains itself directly are not supported.

## Raw JSON

A part of an item whose shape the backend does not own - details a user's bookkeeping attaches, such as a cost code - can be stored and returned as it came. `System.Text.Json.JsonElement` maps to `serde_json::Value`, and `JsonElement?` to `Option<serde_json::Value>`. The backend checks only what it must (an object), clones the element it keeps, and always answers a defined value. These are patterns, from [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md):

```csharp
/// <summary>Free-form details the user's own bookkeeping adds (a JSON object, passed through as it is).</summary>
public JsonElement Details { get; set; }
```

```csharp
    if (request.Details is { ValueKind: not JsonValueKind.Object and not JsonValueKind.Null })
    {
        errors.Add("details", "The details must be a JSON object.");
    }
    // ...
        Details = request.Details is { ValueKind: JsonValueKind.Object } details
            ? details.Clone()
            : JsonDocument.Parse("{}").RootElement.Clone(),
```

The frontend builds and reads the value with `serde_json` (pattern):

```rust
/// The body of `POST /api/expenses` for a receipt the user typed in. The details are free-form
/// JSON the backend keeps as they are.
pub fn new_expense(project_id: &str, spent_on: Date, category: &str, description: &str, amount: Money,
    receipt_number: Option<&str>, cost_code: Option<&str>) -> ExpenseRequest {
    ExpenseRequest {
        project_id: project_id.to_string(),
        spent_on,
        category: category.to_string(),
        description: description.to_string(),
        amount,
        receipt_number: receipt_number.map(str::to_string),
        details: cost_code.map(|code| json!({ "costCode": code })),
    }
}

/// The cost code a user's bookkeeping put in an expense's details, if any.
pub fn cost_code(expense: &Expense) -> Option<&str> {
    expense.details.get("costCode").and_then(|value| value.as_str())
}
```

Nothing checks the inside of the value on either side; keep it to data the application only carries. A default `JsonElement` cannot be written, and the element must be `Clone()`d to outlive the request body it was read from. The frontend's `Cargo.toml` must name `serde_json`, as every platform frontend does.

## Text and string-like values

Text is the most common value on the wire, and its rules decide whether the frontend sees `String`, `&str` or `Option`:

| Where the text is | Backend | Frontend |
|---|---|---|
| A model property, always there | `string` in a `[WireRequired]` class, initialized to `string.Empty` | `pub name: String` |
| A model property that may be missing | `[WireOptional] string` | `#[serde(default)] pub notes: Option<String>` |
| A string-like value | `Guid`, `DateTime`, `DateTimeOffset`, `TimeOnly`, `TimeSpan`, `Uri`, `char`, `byte[]` | `String` |
| A route value | `Guid id`, `string file` | An `&str` argument, encoded into the path |
| An optional query value | `[FromQuery, WireOptional] string groupBy` | `Option<String>` in a query struct, `Option<&str>` as an argument |
| A required query value that may be empty | `[FromQuery, WireRequired] string text`, reading null as `""` | An `&str` argument, sent with `push` |
| A list of strings | `ValueTask<IReadOnlyList<string>>` | `ApiResult<Vec<String>>` |
| A text file | A `[WireFile]` action answering `text/csv` | The file functions - see [Files and downloads](#files-and-downloads) |

Three rules hold everywhere. String-like values are taken as `&str` by generated functions. An empty text query value arrives as a missing one ([the entry above](#a-required-text-query-value-that-may-be-empty)). And a required string must never be sent as null, or the frontend reports `ApiError::Decode`; WorkSite's convention is `""` for "nothing", documented in the property's comment (`A description, or "".`).

## Files and downloads

A `[WireFile]` action answers a file rather than JSON. It must answer GET, reads no body, and needs no `[ProducesResponseType]`. The full subject - file sources, ranges and entity tags, private downloads, and the CSV, zip, PDF and Excel files a backend builds - is [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md). This entry shows the declaration and what it produces.

WorkSite's CSV export is a `[WireFile]` GET with its inputs in the query string. From [ReportsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ReportsController.cs):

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
```

A file read in parts is marked `[WireFile(CanSeek = true)]` and returns a file result whose content can be read from any position; the platform answers range requests for it. From SoundAndPicture's [TracksController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Api/Controllers/TracksController.cs):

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

The generator writes three functions for a `[WireFile]` action and five for one with `CanSeek` - adapted from SoundAndPicture's generated `src/generated/api.rs` in [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md):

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

The frontend reads a file for its own code, or hands its address to the browser. This is the AGENT-README's example, for a `[WireFile]` action named `Data` in a meshes controller:

```rust
    // frontend (Rust): read it ...
    use crate::generated::api::meshes;
    let data: Vec<u8> = meshes::data_bytes(&id).await.map_err(|e| e.message())?;
    // ... or let the browser download it
    codebrix_webplatform::browser::navigate(&meshes::data_url(&id));
```

| Function | What it does |
|---|---|
| `<name>_url(..)` | Builds the address, for the browser to download or show (`browser::navigate`) |
| `<name>_bytes(..)` | Fetches the whole file for the page's own code, through the shared client (session refresh, problem bodies as `ApiError`) |
| `<name>_stream(..)` | The same request, the body handed over in pieces as they arrive |
| `<name>_range(.., range)` | One part of the file (`CanSeek` only): the bytes, where they start, the whole file's size |
| `<name>_stream_from(.., offset)` | The body from a byte offset to its end (`CanSeek` only) |

The names are taken: no other action of the same controller may be named `<Name>Url`, `<Name>Bytes` or `<Name>Stream` (nor, with `CanSeek`, `<Name>Range` or `<Name>StreamFrom`). A file action that answers one user's private data should answer `Cache-Control: no-store`.

## Problem answers

Every error answer of every kind above is the platform's one standard problem body, and every generated function turns it into an `ApiError`. Error answers need no declaration; declaring one changes nothing in the generated code. The kinds of "no" and how each looks on both sides:

| Situation | Backend | Frontend |
|---|---|---|
| Invalid values | `ApiProblems.Validation(errors)` - 400 `validation_failed` with messages per camelCase field | `err.field("name")`, `err.form_message(&FIELDS)` |
| Not found | `ApiProblems.NotFound(title)`, or a bare `NotFound()` that the Backend package gives a body | `err.is_not_found()` |
| Already exists, still in use | `ApiProblems.Conflict(title, field, message)` - 409 `conflict` | `err.field(..)` beside the input, `err.message()` |
| Not allowed | `[Authorize(Policy = ..)]`, or `ApiProblems.Forbidden(title)` - 403 `forbidden` | `ApiError::Problem { code, .. }` with `"forbidden"` |
| Not signed in, session ended | An empty 401 | `ApiError::Unauthorized`, after one refresh and retry |
| An application's own refusal | `new ApiProblem { Title, Status, Code }` | `err.code()` and `err.message()` |
| Missing request marker | 400 `missing_request_header`, from the Backend package | The generated client sends the marker; nothing in the page handles it |
| Unknown API address | 404 `not_found`, "There is no such API route." | `err.is_not_found()` |
| Offline for maintenance | 503 `offline` | `err.is_offline()` |

A controller returns a problem with `new ApiProblemResult(problem)`, or through a base-controller helper of its own. The SoundAndPicture effects controller shows the useful habit of a message that lists what does exist - from [EffectsController.cs](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/SoundAndPicture/backend/SoundAndPicture.Api/Controllers/EffectsController.cs):

```csharp
    [HttpGet("{file}")]
    [WireFile]
    public IActionResult Effect(string file)
    {
        SoundFile sound = library.GetEffect(file);
        if (sound == null) return new ApiProblemResult(ApiProblems.NotFound("There is no sound named '" + file + "'. The sounds are: " + string.Join(", ", library.EffectNames) + "."));
        return PhysicalFile(sound.Path, sound.ContentType, null, new EntityTagHeaderValue(sound.ETag));
    }
```

The standard error body, the base controller, codes of your own, the 409 race and validation end to end are all in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md#the-standard-error-body).

## Live data through hubs

When the backend must push data to the page rather than wait to be asked - a notice that another tab changed something, a live board, a long job's progress - the kind is a SignalR hub, not a REST action. A hub derives from `Hub<TClient>` with an interface naming each message it sends, carries `[WireHub("/api/hubs/..")]` and `[Authorize]` or `[AllowAnonymous]`, and takes and answers the same contract classes and type mapping as this chapter. The generator writes a hub type with one function per hub method (an answer once, or a stream) and a handler plus a latest-value hook per message. All of it is in [06 - Live updates with SignalR](06-live-updates-with-signalr.md).

## The type mapping table

The defaults of `RustTypeMap`, from the AGENT-README's BACKENDMAPPER API REFERENCE: TYPE MAPPING:

| .NET | Rust |
|---|---|
| `string`, `Guid`, `DateTime`, `DateTimeOffset`, `TimeOnly`, `TimeSpan`, `Uri`, `char`, `byte[]` | `String` |
| `bool` | `bool` |
| `byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong` | `u8`, `i8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64` |
| `float`, `double` | `f32`, `f64` |
| `decimal` | `f64` (not exact - see [Numbers and exact money](#numbers-and-exact-money)) |
| `DateOnly` | `Date` (the shared crate's type) |
| `System.Text.Json.JsonElement` | `serde_json::Value` |
| `T?` (nullable value type) | `Option<T>` |
| `T[]`, `List<T>`, `IEnumerable<T>`, `IReadOnlyList<T>`, `HashSet<T>` and the other collections | `Vec<T>` |
| `Dictionary<string, T>` and its interfaces | `BTreeMap<String, T>` |
| An application class or struct | A generated struct |
| An application enum | A generated enum |

Anything else - `object`, a type from `System.*` or `Microsoft.*` that is not in the table, an interface or abstract class as a contract type, a dictionary with non-string keys, a class that contains itself directly - is a problem, reported with the place it was found. Fix it by mapping the type in the build program's `RustTypeMap`, by `[WireType]` on the one value, or by changing the contract.

## Every recipe and where it is

| Recipes | Blueprint file |
|---|---|
| Success answers, anonymous reads, content by slug, query values and classes, `MaxSeparateQueryArguments`, the browser's date, enums as query text, empty text, date ranges, route values and templates, create/replace/patch/delete, file actions | [BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-RequestsAndAnswers.md) |
| Contract classes, `[WireRequired]` and `[WireOptional]`, wire classes, renames, generic pages, dictionaries, raw JSON, enums, dates and instants, the type map, exact money | [BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-EndpointKinds-ModelsAndTypeMapping.md) |
| Controllers, calling the client, the standard error body, validation | [BLUEPRINTS-BackendContractAndClient.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendContractAndClient.md) |
| File sources and their caching | [BLUEPRINTS-FilesAndFileSources.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-FilesAndFileSources.md) |
| The CSV export in full, and zip, PDF and workbook files | [BLUEPRINTS-BackendGeneratedDocuments.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendGeneratedDocuments.md) |
| Hub methods, messages and streams | [BLUEPRINTS-LiveUpdates-HubsAndClients.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-HubsAndClients.md), [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md) |

The authority for every rule in this catalog is [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/AGENT-README.txt): DECLARING A REST ACTION, CORE API REFERENCE: THE CONTRACT ATTRIBUTES, and BACKENDMAPPER API REFERENCE (mapping, type mapping, and what the generated code looks like).

## Checklist

- [ ] Each action uses the simplest declaration that says its answer: `ActionResult<T>` or `Task<T>` when it never answers a problem, `IActionResult` with `[ProducesResponseType]` when it can
- [ ] Optional query values are nullable value types or `[WireOptional]` strings, and the action supplies the defaults
- [ ] A required string query value that may be empty reads null as `""`
- [ ] A query class has only settable single-value properties; no collection travels in the query string
- [ ] Route templates use no catch-all, optional or defaulted parameters
- [ ] Create answers 201 with the model, replace 200, delete 204; a PATCH body class is `[WireOptional]`
- [ ] Nullable value types the form always sends carry `[WireRequired]` on the property itself
- [ ] Enums sent as names carry the converter on the type, and enums sent as numbers have explicit values
- [ ] Money is exact: `[WireType]` on each amount, or `decimal` mapped once in the build program's type map
- [ ] Dictionaries have string keys; free-form JSON is `JsonElement`, cloned and always defined
- [ ] File actions are GETs with `[WireFile]`, and private files answer `Cache-Control: no-store`

---

**Where to go next**

- [06 - Live updates with SignalR](06-live-updates-with-signalr.md) - the next chapter: data the backend pushes through hubs
- [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) - every file answer in depth, and the documents a backend builds
- [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) - the rules behind every kind in this catalog
- [The CodeBrix.WebPlatform repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - the samples and the blueprint files these entries come from
