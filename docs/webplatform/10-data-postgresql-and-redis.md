<sub>[CodeBrix](../../README.md) › [Build a CodeBrix.WebPlatform web application](README.md) › Data with PostgreSQL and Redis</sub>

# Data with PostgreSQL and Redis

**By the end of this chapter you will be able to put a real database behind a CodeBrix.WebPlatform backend: a PostgreSQL database reached through the [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) library, with one data source, repositories that keep every user's rows apart, every common query and write, transactions, errors translated into answers the API can give, and a schema that versions itself at start-up - and, when one query is worth it, a Redis cache in front of it through [CodeBrix.Redis](../libraries/CodeBrix.Redis.md).** The database half is taught from WorkSite, the complete signed-in business application in the CodeBrix.WebPlatform repository: every PostgreSQL sample below is its real code. The Redis half is taught as patterns, because no sample application in the repository uses Redis.

The frontend never talks to either store. It calls the backend through the generated client ([04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md)); the backend's controllers and hubs call repositories; the repositories hold all the SQL. Everything in this chapter happens on the C#/.NET side.

## What you are building

WorkSite's backend is three .NET projects and a database. The API project is an ordinary ASP.NET Core application with REST controllers and SignalR hubs; it renders no UI. A wire library holds every class that crosses to the frontend. A data library holds every line of SQL. PostgreSQL is reached only by the data library, and only from the server.

```mermaid
flowchart LR
  Page[Rust frontend in the browser] -->|generated client| Api[WorkSite.Api]
  Api --> Core[WorkSite.Core]
  Api --> Data[WorkSite.DataAccess]
  Data --> Core
  Data --> Pg[(PostgreSQL)]
  Api -.->|optional cache| Redis[(Redis)]
```

The dotted line is the pattern at the end of this chapter: a cache the controllers never see, which the backend runs happily without.

| Piece | Where it lives in WorkSite | What it holds |
| --- | --- | --- |
| Wire library | `backend/libs/WorkSite.Core` | Model, request and response classes, the hubs' message classes and client interfaces, small shared rules |
| Data library | `backend/libs/WorkSite.DataAccess` | All SQL, the versioned schema scripts, demo data, the server-only classes |
| API project | `backend/WorkSite.Api` | Controllers, hubs, settings, sign-in, start-up; the only project with a web framework |
| Database | a PostgreSQL server | One application database the backend creates and migrates itself |
| Cache (pattern) | a Redis server | Computed answers per user, forgettable in one delete |

## Split the backend into three projects

The generated Rust client describes every class that crosses the wire, so those classes must live where nothing server-only can leak into them. WorkSite's [`MAINTAINER-README.txt`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/MAINTAINER-README.txt) states the rule in one paragraph:

```text
THE RULE FOR WHERE A CLASS LIVES: anything that crosses the wire to the
frontend belongs in WorkSite.Core; anything only the server sees (the user
with its password hash, sessions, repository inputs and filters, all SQL)
stays in WorkSite.DataAccess or WorkSite.Api.
```

Notice that the rule is about secrecy, not tidiness. A password hash in a wire class would be written into the generated client's model and could be sent by mistake; in the data library it cannot be.

`WorkSite.Core` references only the CodeBrix.WebPlatform.Core package, for the contract attributes, and that package has no web framework dependency - so the wire library stays plain .NET. `WorkSite.DataAccess` references Core and the PostgreSQL client, and embeds the schema scripts. Here is the data library's project file, adapted from `WorkSite.DataAccess.csproj` in [BLUEPRINTS-BackendDataAndServices.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendDataAndServices.md):

```xml
<ItemGroup>
  <EmbeddedResource Include="Migrations\*.sql" LogicalName="WorkSite.DataAccess.Migrations.%(Filename)%(Extension)" />
</ItemGroup>

<ItemGroup>
  <ProjectReference Include="..\WorkSite.Core\WorkSite.Core.csproj" />
</ItemGroup>

<ItemGroup>
  <PackageReference Include="(the CodeBrix.PostgresClient package)" />
</ItemGroup>
```

Three lines carry the whole design: the schema travels inside the assembly, the data library sees the wire classes, and nothing else references the database client. The project files in the repository are the source of truth for the exact package references; the block shows the shape.

The same user exists twice, once on each side of the line. The server-only class in [`WorkSite.DataAccess/Models/User.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Models/User.cs) carries what must never be sent:

```csharp
    /// <summary>The ASP.NET Core Identity password hash; never the password.</summary>
    public string PasswordHash { get; set; } = string.Empty;
```

And the wire's version in [`WorkSite.Core/Contracts/UserResponse.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Contracts/UserResponse.cs) is the same user "without anything secret":

```csharp
/// <summary>The contract's <c>User</c>: a user without anything secret.</summary>
[WireRequired]
public sealed class UserResponse
{
```

Two more conventions come with the layout. Each library has an `InternalsVisibleTo.cs` naming its own test project, so internal helpers such as `MigrationScript.ParseVersion` and `DatabaseMigrator.QuoteIdentifier` are tested without being public. And WorkSite builds with nullable reference types and implicit usings off: the contract's nullability is said with `[WireRequired]` and `[WireOptional]`, not with `?` on reference types.

### Keep small shared rules in the wire library

A rule that the API's validation, the SQL and the tests must all agree on is written once, in plain .NET, in Core. [`ClientColors.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Models/ClientColors.cs) lists the badge colors a client may have:

```csharp
/// <summary>The badge colour families a client can have (Tailwind CSS colour names).</summary>
public static class ClientColors
{
    /// <summary>The colour used when none is chosen.</summary>
    public const string Default = "slate";

    /// <summary>Every allowed colour, in the order a picker shows them.</summary>
    public static IReadOnlyList<string> All { get; } =
        ["slate", "red", "orange", "amber", "green", "teal", "sky", "indigo", "violet", "pink"];

    /// <summary>Whether <paramref name="color"/> is one of <see cref="All"/> (exact, lower case).</summary>
    /// <param name="color">The colour to check.</param>
    /// <returns>True for an allowed colour.</returns>
    public static bool IsValid(string color)
        => color != null && All.Contains(color, StringComparer.Ordinal);
}
```

The schema repeats the list as a CHECK constraint in [`0001_initial.sql`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Migrations/0001_initial.sql), so the database refuses what the API would:

```sql
    CONSTRAINT ck_clients_color CHECK (color IN
        ('slate', 'red', 'orange', 'amber', 'green', 'teal', 'sky', 'indigo', 'violet', 'pink')),
```

The same goes for calendar arithmetic. Core's `ReportPeriods` starts weeks on Monday, and PostgreSQL's `date_trunc('week', ...)` in the report SQL starts them on Monday too, so the dashboard's .NET arithmetic and the database's grouping agree. [BLUEPRINTS-BackendDataAndServices.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendDataAndServices.md) has both recipes in full.

## The settings the database needs

The connection string is a setting like any other, and WorkSite treats every setting the same way: one small class per configuration section, defaults in the property initializers, the environment variable that sets each property named in its XML comment, and one check at start-up that lists every problem at once.

The root settings class in [`WorkSiteSettings.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Configuration/WorkSiteSettings.cs) holds the connection string and one instance of each section class:

```csharp
/// <summary>
/// Every WorkSite setting, read from configuration (environment variables use a double
/// underscore as the section separator) and checked once at startup.
/// </summary>
public sealed class WorkSiteSettings
{
    /// <summary>The configuration key of the database connection string.</summary>
    public const string ConnectionStringName = "WorkSite";

    /// <summary>The PostgreSQL connection string (<c>ConnectionStrings__WorkSite</c>, required).</summary>
    public string ConnectionString { get; set; }

    /// <summary>The optional demo account.</summary>
    public DemoSettings Demo { get; set; } = new();
```

The class goes on with one instance each of the `Jwt`, `Auth`, `Security` and `RateLimiting` sections, which [11 - Security and sign-in](11-security-and-sign-in.md) uses.

`appsettings.json` holds only safe defaults and never a secret. The connection string, with its password, arrives from the container's environment. This is the relevant part of WorkSite's [`docker/compose.yaml`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/docker/compose.yaml):

```yaml
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ASPNETCORE_URLS: https://+:8443
      ASPNETCORE_Kestrel__Certificates__Default__Path: /https/worksite-dev.pfx
      ASPNETCORE_Kestrel__Certificates__Default__Password: ${WORKSITE_CERT_PASSWORD:?set WORKSITE_CERT_PASSWORD in .env}
      ConnectionStrings__WorkSite: Host=db;Port=5432;Database=worksite;Username=worksite;Password=${WORKSITE_DB_PASSWORD};SSL Mode=Disable
      Jwt__SigningKey: ${WORKSITE_JWT_SIGNING_KEY:?set WORKSITE_JWT_SIGNING_KEY in .env}
      Demo__Enabled: ${WORKSITE_DEMO_ENABLED:-false}
      Demo__Username: ${WORKSITE_DEMO_USERNAME:-demo}
      Demo__Password: ${WORKSITE_DEMO_PASSWORD:-}
```

Notice `ConnectionStrings__WorkSite`: the double underscore is the section separator, so this one variable fills `ConnectionStrings:WorkSite`, which `GetConnectionString("WorkSite")` reads. The sample's rule is that secrets live in `samples/WorkSite/.env`, which git ignores; [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) shows how the build program creates that file with random secrets.

### Read the settings late, check them early

The settings are registered as a singleton built by a factory, so nothing reads `IConfiguration` until the first resolve. That matters for tests: a `WebApplicationFactory<Program>` host adds its configuration after the services method has run, and an eager read would miss it. From [`WorkSiteServices.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Startup/WorkSiteServices.cs):

```csharp
        //Read lazily, after every configuration source (including test hosts) has been added.
        services.AddSingleton(provider => WorkSiteSettings.Load(provider.GetRequiredService<IConfiguration>()));
```

`Load` binds each section, fills defaults, and asks `Validate()` for one sentence per problem. The database's sentence names the variable to set and gives an example value; the signing-key checks that follow it are in [11 - Security and sign-in](11-security-and-sign-in.md):

```csharp
    /// <summary>Lists what is wrong with these settings.</summary>
    /// <returns>One sentence per problem; empty when the settings are usable.</returns>
    public IReadOnlyList<string> Validate()
    {
        var problems = new List<string>();
        if (string.IsNullOrWhiteSpace(ConnectionString))
        {
            problems.Add("ConnectionStrings__WorkSite is required: the PostgreSQL connection string, " +
                         "for example Host=db;Database=worksite;Username=worksite;Password=...");
        }
```

A non-empty list becomes one `WorkSiteConfigurationException` whose message joins every sentence. `Program.Main` resolves the settings right after `Build()`, so a missing connection string stops the process with one critical log line before any request is served. From [`Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Program.cs):

```csharp
/// <summary>The WorkSite REST backend and static file host.</summary>
public partial class Program
{
    /// <summary>Starts the application.</summary>
    /// <param name="args">Command-line arguments.</param>
    /// <returns>A task that completes when the application stops.</returns>
    public static async Task Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        builder.Services.AddWorkSite();
        var app = builder.Build();

        try
        {
            app.Services.GetRequiredService<WorkSiteSettings>();
        }
        catch (WorkSiteConfigurationException e)
        {
            app.Logger.LogCritical("{Message}", e.Message);
            throw;
        }

        await DatabaseInitializer.InitializeAsync(app.Services, app.Lifetime.ApplicationStopping);
        app.UseWorkSite();
        await app.RunAsync();
    }
}
```

Read that `Main` as the order of events this chapter follows: register everything, build, prove the configuration is usable, bring the database up to date, build the pipeline, serve. The `DatabaseInitializer` line is covered in [Migrate and seed before the first request](#migrate-and-seed-before-the-first-request).

> [!TIP]
> Keep `Validate()` public and returning the list. A test can then check every configuration rule without starting a host, and the operator of a container sees all of their mistakes in one start-up, not one per restart.

## Connections: one data source, a pooled connection per call

### One data source for the whole application

The data source owns the connection pool, the type mappings and the logging. The CodeBrix.PostgresClient library's AGENT-README calls it the recommended entry point and says to create ONE per connection string, for the application's lifetime. WorkSite registers it as a singleton built from the validated settings, hands it the host's logger factory, and registers every repository as a singleton over it. From [`WorkSiteServices.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Startup/WorkSiteServices.cs):

```csharp
        //Read lazily, after every configuration source (including test hosts) has been added.
        services.AddSingleton(provider => WorkSiteSettings.Load(provider.GetRequiredService<IConfiguration>()));
        services.AddSingleton(provider =>
        {
            var settings = provider.GetRequiredService<WorkSiteSettings>();
            var builder = new PgSqlDataSourceBuilder(settings.ConnectionString);
            builder.UseLoggerFactory(provider.GetRequiredService<ILoggerFactory>());
            return builder.Build();
        });

        services.AddSingleton<IUserRepository, UserRepository>();
        services.AddSingleton<ISessionRepository, SessionRepository>();
        services.AddSingleton<IClientRepository, ClientRepository>();
        services.AddSingleton<IProjectRepository, ProjectRepository>();
        services.AddSingleton<ITimeEntryRepository, TimeEntryRepository>();
        services.AddSingleton<IDashboardRepository, DashboardRepository>();
        services.AddSingleton<IReportRepository, ReportRepository>();
        services.AddSingleton<SchemaVersionReader>();
```

Notice three things. The factory runs lazily, after the settings, so a test host's connection string reaches it. The repositories are singletons because they keep no per-request state: every method takes the user id and a cancellation token. And the controllers and hubs take the interfaces, so a test can replace any repository.

The library logs under categories such as `PgSql.Connection`, `PgSql.Command`, `PgSql.Transaction` and `PgSql.Exception`; one key in [`appsettings.json`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/appsettings.json) sets all of them:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "PgSql": "Warning"
    }
  },
```

The connection string is never passed to the logger, so the password cannot leak into logs. WorkSite also never calls `EnableParameterLogging`, which keeps parameter values - password hashes, email addresses - out of the logs; keep it off in production.

A test or a one-off tool that needs no logging makes its data source in one call, `PgSqlDataSource.Create(connectionString)`, and disposes it itself - the data-access tests' class fixture, [`DatabaseFixture.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Infrastructure/DatabaseFixture.cs), migrates a fresh database and does exactly that. The host disposes the application's singleton; a data source you create yourself is yours to dispose.

> [!WARNING]
> Cache the data source, never an open `PgSqlConnection`. A singleton repository holding a connection would share one connection across concurrent requests, and a connection runs one command at a time.

### Open a pooled connection per call and give it back promptly

Every repository method opens a connection from the pool at its top and returns it when the method ends. Opening from the pool is cheap; holding a connection is not. From [`ClientRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ClientRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<Client> GetAsync(Guid userId, Guid clientId, CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        return await connection.QuerySingleOrDefaultAsync<Client>(
            Select + "WHERE c.user_id = @userId AND c.id = @clientId",
            new { userId, clientId }, cancellationToken: cancellationToken);
    }
```

When a method makes a second call that opens its own connection - create a row, then read it back through `GetAsync` - the first connection is scoped to a block so it is back in the pool before the second is taken. From the same file:

```csharp
    /// <inheritdoc />
    public async Task<Client> CreateAsync(Guid userId, ClientInput input, CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(input);
        var clientId = Guid.CreateVersion7();
        await using (var connection = await _dataSource.OpenConnectionAsync(cancellationToken))
        {
            try
            {
                await connection.ExecuteAsync(
                    "INSERT INTO clients (id, user_id, name, contact_name, contact_email, notes, color, is_archived, created_at) " +
                    "VALUES (@clientId, @userId, @name, @contactName, @contactEmail, @notes, @color, @isArchived, @createdAt)",
                    new
                    {
                        clientId,
                        userId,
                        name = input.Name,
                        contactName = input.ContactName ?? string.Empty,
                        contactEmail = input.ContactEmail ?? string.Empty,
                        notes = input.Notes ?? string.Empty,
                        color = input.Color,
                        isArchived = input.IsArchived,
                        createdAt = DateTime.UtcNow,
                    },
                    cancellationToken: cancellationToken);
            }
            catch (PostgresException e) when (UniqueViolations.Translate(e) != null)
            {
                throw UniqueViolations.Translate(e);
            }
        }

        return await GetAsync(userId, clientId, cancellationToken);
    }
```

The block form matters under load: with the plain `await using var`, every create would hold two pooled connections at once. Several calls on one opened connection are normal - the dashboard repository runs five queries on one connection, one after another - as long as each is awaited before the next. Buffered results (`QueryAsync<T>` materializes every row before it returns) leave no reader open between them.

### Change a connection string with the builder

Deriving one connection string from another - the same server with another database, the same database without pooling, or reading which database a string names - goes through `PgSqlConnectionStringBuilder`, never through string surgery on `;`-separated pairs. Two one-liners from [`DatabaseMigrator.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/DatabaseMigrator.cs):

```csharp
    /// <summary>The name of the application database, from the connection string.</summary>
    public string DatabaseName => new PgSqlConnectionStringBuilder(_connectionString).Database;
```

```csharp
    private static string WithoutPooling(string connectionString)
        => new PgSqlConnectionStringBuilder(connectionString) { Pooling = false }.ConnectionString;
```

`Pooling = false` is for connections whose END matters: the migrator's advisory lock is a session lock, and it must really end when the connection closes, not live on in a pooled physical connection. The test helper in [`PostgresServer.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Infrastructure/PostgresServer.cs) uses the builder to point at a fresh database name on the test server:

```csharp
    /// <summary>A connection string for a database on the test server; the database is not created.</summary>
    /// <param name="database">The database name.</param>
    /// <returns>The connection string.</returns>
    public static async Task<string> ForDatabaseAsync(string database)
    {
        var builder = new PgSqlConnectionStringBuilder(await GetServerConnectionStringAsync()) { Database = database };
        return builder.ConnectionString;
    }
```

Which object to open a connection from depends on the job:

| Job | Open through | Why |
| --- | --- | --- |
| Every repository method | the application's `PgSqlDataSource` | The pool, type mappings and logging are the data source's |
| A test or tool with no logging | `PgSqlDataSource.Create(connectionString)` | One call; dispose it yourself |
| Migrations and the database's creation | `new PgSqlConnection(...)` with `Pooling = false` | The connection's end must release a session lock |
| One-off work in a test helper | `new PgSqlConnection(connectionString)` | Uses an internal pool keyed by the string, but none of a data source's mappings or logging |

## Repositories, and keeping every user's rows apart

WorkSite is multi-user: every user must only ever see and change their own rows. It enforces that at three levels - every query, every join, and the schema itself - so that one forgotten clause is not enough to leak data.

### Every query scoped to the user

There is one interface per aggregate (`IClientRepository`, `IProjectRepository`, ...), every method takes the owning `userId`, and the sealed PostgreSQL implementation puts `user_id = @userId` in every WHERE clause. From [`ClientRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ClientRepository.cs):

```csharp
public sealed class ClientRepository : IClientRepository
{
    private const string Select =
        "SELECT c.id, c.name, c.contact_name, c.contact_email, c.notes, c.color, c.is_archived, c.created_at, " +
        "(SELECT count(*) FROM projects p WHERE p.client_id = c.id AND p.user_id = c.user_id) AS project_count, " +
        "(SELECT coalesce(sum(te.hours), 0) FROM time_entries te JOIN projects p ON p.id = te.project_id " +
        " WHERE p.client_id = c.id AND te.user_id = c.user_id) AS total_hours " +
        "FROM clients c ";

    private readonly PgSqlDataSource _dataSource;

    /// <summary>Creates the repository.</summary>
    /// <param name="dataSource">The application database.</param>
    public ClientRepository(PgSqlDataSource dataSource)
    {
        _dataSource = dataSource;
    }

    /// <inheritdoc />
    public async Task<IReadOnlyList<Client>> ListAsync(Guid userId, bool includeArchived,
        CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        var clients = await connection.QueryAsync<Client>(
            Select + "WHERE c.user_id = @userId AND (@includeArchived OR NOT c.is_archived) " +
            "ORDER BY lower(c.name), c.id",
            new { userId, includeArchived }, cancellationToken: cancellationToken);
        return clients.ToList();
    }
```

Its `GetAsync`, shown under [Open a pooled connection per call](#open-a-pooled-connection-per-call-and-give-it-back-promptly), uses the same `Select` with `WHERE c.user_id = @userId AND c.id = @clientId`. What to notice:

- `GetAsync` returns null for "not found" and for "someone else's" alike, so the API cannot tell the difference and cannot reveal it. [11 - Security and sign-in](11-security-and-sign-in.md) shows the controller side: another user's record answers 404, not 403.
- Reads share one `Select` constant with computed totals, so a list row and a single row are built by the same SQL.
- Every order ends with the id (`ORDER BY lower(c.name), c.id`), so equal names come back in a stable order.
- New ids are `Guid.CreateVersion7()`, which is time-ordered.

The user id itself never comes from the request. It comes from the access token, through the base controller's `CurrentUserId`; [11 - Security and sign-in](11-security-and-sign-in.md) covers that half.

### The owner filter in joins, subqueries and LEFT JOINs

The queries that are easiest to get wrong are aggregates in subqueries, joins across three tables, and LEFT JOINs that must keep rows with no data. Every join and correlated subquery in WorkSite matches the owner as well as the key (`p.user_id = c.user_id` in the `Select` above), so a row of one user can never be counted under another's. The shared join of every time-entry query, in [`TimeEntryRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/TimeEntryRepository.cs), is written once and reused by the report and dashboard repositories:

```csharp
    /// <summary>The joins every time-entry query uses; each join also matches the owning user.</summary>
    internal const string From =
        "FROM time_entries te " +
        "JOIN projects p ON p.id = te.project_id AND p.user_id = te.user_id " +
        "JOIN clients c ON c.id = p.client_id AND c.user_id = p.user_id ";
```

In a LEFT JOIN over generated rows - one per day, for a chart - the owner test goes in the JOIN's ON clause, not the WHERE clause. In WHERE it would remove the days with no entries. From [`DashboardRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/DashboardRepository.cs):

```csharp
        var daily = await connection.QueryAsync<DailyHours>(
            "SELECT d.day::date AS date, " +
            "coalesce(sum(te.hours), 0) AS hours, " +
            "coalesce(sum(te.hours) FILTER (WHERE te.is_billable), 0) AS billable_hours " +
            "FROM generate_series(@dailyStart::date, @today::date, interval '1 day') AS d(day) " +
            "LEFT JOIN time_entries te ON te.user_id = @userId AND te.work_date = d.day::date " +
            "GROUP BY d.day ORDER BY d.day",
            new { userId, dailyStart, today }, cancellationToken: cancellationToken);
```

A table with no owner column of its own is either not user data (`schema_version` is global) or must be reached through an owner.

### Make the schema itself keep each user's rows apart

A WHERE clause can be forgotten; a constraint cannot. Every table below `users` carries a `user_id`. Parents declare `UNIQUE (id, user_id)`, and children reference `(parent_id, user_id)` - so a composite foreign key makes it impossible for one user's project or time entry to point at another user's rows, whatever the code does. From [`0001_initial.sql`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Migrations/0001_initial.sql):

```sql
CREATE TABLE projects (
    id           uuid          PRIMARY KEY,
    user_id      uuid          NOT NULL,
    client_id    uuid          NOT NULL,
    name         varchar(120)  NOT NULL,
    description  text          NOT NULL DEFAULT '',
    hourly_rate  numeric(10,2),
    is_billable  boolean       NOT NULL DEFAULT true,
    is_archived  boolean       NOT NULL DEFAULT false,
    created_at   timestamptz   NOT NULL DEFAULT now(),
    CONSTRAINT ck_projects_hourly_rate CHECK (hourly_rate IS NULL OR (hourly_rate >= 0 AND hourly_rate <= 10000)),
    CONSTRAINT fk_projects_client FOREIGN KEY (client_id, user_id) REFERENCES clients (id, user_id),
    CONSTRAINT ux_projects_id_user UNIQUE (id, user_id)
);

CREATE UNIQUE INDEX ux_projects_client_name ON projects (client_id, lower(name));
CREATE INDEX ix_projects_user_id ON projects (user_id);
```

Notice that every constraint and index has a name of its own. The repositories translate violations by those names (see [Errors the API can answer with](#errors-the-api-can-answer-with)), so the names are part of the code's contract with the schema. And because of the composite key, pointing a project at ANOTHER user's client is a foreign-key violation, reported to the user exactly as a client that does not exist.

The isolation is proved end to end by a scenario test at both layers that calls every repository method, and every API route, as another user; [12 - Testing your web application](12-testing-your-web-application.md) shows it.

## Reading

The library's mapper (`PgSqlMapper`) adds query and command extension methods to the connection. These are the calls WorkSite uses, and what each one is for:

| Call | Returns | Use it for |
| --- | --- | --- |
| `QueryAsync<T>` | every row as a `T` | lists |
| `QuerySingleOrDefaultAsync<T>` | one `T`, or null; THROWS on more than one row | a lookup by key, an `UPDATE ... RETURNING` that may match nothing |
| `QueryFirstOrDefaultAsync<T>` | the first `T`, or null | an `ORDER BY ... LIMIT 1` that decides which row wins |
| `QuerySingleAsync<T>` | one `T`; throws on none | an `INSERT ... RETURNING` |
| `ExecuteScalarAsync<T>` | the first column of the first row, or `default(T)` | "does it exist?", a version, an id |
| `QueryAsync` (not generic) | `dynamic` rows | aggregate rows without a class |
| `ExecuteAsync` | the number of rows affected | INSERT, UPDATE, DELETE |

### Named parameters from an anonymous object

Values never go into the SQL text. The SQL names each value `@name`, and the second argument of the call is an anonymous object whose property names match, ignoring case. A local with the same name is passed as it is (`new { userId, clientId }`); other values are renamed in the object (`name = input.Name`). From [`ClientRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ClientRepository.cs):

```csharp
                rows = await connection.ExecuteAsync(
                    "UPDATE clients SET name = @name, contact_name = @contactName, contact_email = @contactEmail, " +
                    "notes = @notes, color = @color, is_archived = @isArchived " +
                    "WHERE id = @clientId AND user_id = @userId",
                    new
                    {
                        clientId,
                        userId,
                        name = input.Name,
                        contactName = input.ContactName ?? string.Empty,
                        contactEmail = input.ContactEmail ?? string.Empty,
                        notes = input.Notes ?? string.Empty,
                        color = input.Color,
                        isArchived = input.IsArchived,
                    },
                    cancellationToken: cancellationToken);
```

The rules that go with it:

- The mapper recognizes ONLY `@name`; `:name` is not bound.
- Properties the SQL does not use are skipped, so one object can serve several statements - `DeleteAsync` passes the same `new { userId, clientId }` to its DELETE and to its EXISTS check.
- A `bool` parameter can stand in a WHERE clause on its own: `(@includeArchived OR NOT c.is_archived)` lists everything or only active rows with one fixed SQL string.
- The optional arguments after the parameter object are the transaction and the cancellation token. With no transaction, pass the token by name: `cancellationToken: cancellationToken`.
- Enum values bind as their underlying integer. WorkSite never passes one; its report repository switches on the enum to pick a fixed SQL string instead.

### Map rows to classes by column name

`QueryAsync<T>` and its relatives build a `T` per row from a public parameterless constructor and writable public properties. Columns bind to properties ignoring case AND underscores, so `project_id` fills `ProjectId` and `created_at` fills `CreatedAt` with no alias. Aliases are written only where the column's own name is not the property's: a joined table's `name` becomes `project_name` or `client_name`. From [`TimeEntryRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/TimeEntryRepository.cs):

```csharp
    /// <summary>The joins every time-entry query uses; each join also matches the owning user.</summary>
    internal const string From =
        "FROM time_entries te " +
        "JOIN projects p ON p.id = te.project_id AND p.user_id = te.user_id " +
        "JOIN clients c ON c.id = p.client_id AND c.user_id = p.user_id ";

    /// <summary>The columns of <see cref="TimeEntry"/>.</summary>
    internal const string Columns =
        "te.id, te.project_id, p.name AS project_name, p.client_id, c.name AS client_name, te.work_date, te.hours, " +
        "te.description, te.is_billable, te.created_at, te.updated_at ";
```

The class the rows land in is the wire class itself, trimmed here to a few of its properties, from [`WorkSite.Core/Models/TimeEntry.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.Core/Models/TimeEntry.cs):

```csharp
/// <summary>Hours worked on one project on one day.</summary>
[WireRequired]
public sealed class TimeEntry
{
    /// <summary>The entry's id.</summary>
    public Guid Id { get; set; }

    /// <summary>The project the hours were worked on.</summary>
    public Guid ProjectId { get; set; }

    /// <summary>The project's name.</summary>
    public string ProjectName { get; set; } = string.Empty;

    /// <summary>The day the work was done.</summary>
    public DateOnly WorkDate { get; set; }

    /// <summary>The hours worked, more than 0 and at most 24, two decimals.</summary>
    public decimal Hours { get; set; }

    /// <summary>When the entry was created (UTC).</summary>
    public DateTime CreatedAt { get; set; }
}
```

The mapper does not care that `TimeEntry` carries `[WireRequired]` for the generated client; it needs only the public setters. Width changes are converted (a `count(*)`, which is `bigint`, fills an `int` property). One sharp edge: a column with no matching property is ignored silently, and so is a property with no matching column - a misspelled alias leaves the property at its default instead of failing. WorkSite's repository tests read every property back to catch that.

### Zero or one row: Single or First

`QuerySingleOrDefaultAsync<T>` returns null for no row and THROWS for more than one - right for a lookup by primary key, where two rows would be a bug. `QueryFirstOrDefaultAsync<T>` returns the first of any number of rows - right with an `ORDER BY ... LIMIT 1` that decides which one wins. Both appear in [`UserRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/UserRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<User> GetByIdAsync(Guid userId, CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        return await connection.QuerySingleOrDefaultAsync<User>(
            "SELECT " + Columns + " FROM users WHERE id = @userId",
            new { userId }, cancellationToken: cancellationToken);
    }

    /// <inheritdoc />
    public async Task<User> FindByIdentifierAsync(string identifier, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(identifier))
        {
            return null;
        }

        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        return await connection.QueryFirstOrDefaultAsync<User>(
            "SELECT " + Columns + " FROM users " +
            "WHERE lower(username) = lower(@identifier) OR lower(email) = lower(@identifier) " +
            "ORDER BY (lower(username) = lower(@identifier)) DESC LIMIT 1",
            new { identifier = identifier.Trim() }, cancellationToken: cancellationToken);
    }
```

`FindByIdentifierAsync` accepts a username OR an email. Each is unique on its own, but one identifier can match one user's username and another user's email, so two rows can match; the ORDER BY puts the username match first and `LIMIT 1` keeps one. Notice too that a blank identifier returns null before any connection is opened.

### One value with ExecuteScalarAsync

`ExecuteScalarAsync<T>` returns the first column of the first row converted to `T`, and `default(T)` when there is no row or the value is NULL. `SELECT EXISTS (...)` always returns one boolean row, which makes it the natural "does it exist?". From [`SessionRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/SessionRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<bool> IsLiveAsync(Guid sessionId, Guid userId, CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        return await connection.ExecuteScalarAsync<bool>(
            "SELECT EXISTS (SELECT 1 FROM sessions WHERE id = @sessionId AND user_id = @userId " +
            "AND revoked_at IS NULL AND expires_at > @now)",
            new { sessionId, userId, now = DateTime.UtcNow }, cancellationToken: cancellationToken);
    }
```

The time the check is made against is a parameter (`@now`, from `DateTime.UtcNow`) rather than the server's `now()`, so the tests and the server agree on one clock. For "the id or nothing", ask for a nullable type so "no row" is `null`, not `Guid.Empty`. From [`DemoDataSeeder.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Seeding/DemoDataSeeder.cs):

```csharp
        var existing = await connection.ExecuteScalarAsync<Guid?>(
            "SELECT id FROM users WHERE lower(username) = lower(@username)",
            new { username = request.Username }, transaction, cancellationToken);
        if (existing.HasValue)
        {
            return new DemoSeedResult { Created = false, UserId = existing.Value };
        }
```

### Aggregate rows without a class

Totals and counts that feed several properties of a bigger answer do not need a class of their own. The non-generic `QueryAsync` returns `dynamic` rows; each is an `ExpandoObject`, which is an `IDictionary<string, object>` keyed by the exact column names. From [`ReportRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ReportRepository.cs):

```csharp
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        var totals = (IDictionary<string, object>)(await connection.QueryAsync(
            "SELECT coalesce(sum(te.hours), 0) AS total_hours, " +
            "coalesce(sum(te.hours) FILTER (WHERE te.is_billable), 0) AS billable_hours, " +
            "coalesce(sum(te.hours) FILTER (WHERE NOT te.is_billable), 0) AS non_billable_hours, " +
            "coalesce(round(sum(te.hours * p.hourly_rate) FILTER (WHERE te.is_billable), 2), 0) AS total_amount, " +
            "count(*)::integer AS entry_count " +
            TimeEntryRepository.From + whereClause,
            parameters, cancellationToken: cancellationToken)).Single();
```

And the values are read back by alias, in the same file:

```csharp
        return new ReportSummary
        {
            From = query.From,
            To = query.To,
            GroupBy = query.GroupBy.ToString().ToLowerInvariant(),
            TotalHours = (decimal)totals["total_hours"],
            BillableHours = (decimal)totals["billable_hours"],
            NonBillableHours = (decimal)totals["non_billable_hours"],
            TotalAmount = (decimal)totals["total_amount"],
            EntryCount = (int)totals["entry_count"],
            Rows = rows,
        };
```

A dynamic row's values are NOT converted to your types, unlike the typed mapping. `count(*)` is `bigint` (a `long`), so the SQL casts it (`count(*)::integer`) before C# casts it to `int`. `sum(...)` over no rows is NULL, so `coalesce(..., 0)` keeps the `(decimal)` cast from failing. Alias every computed column; the keys are the names as written in the SQL.

### Optional filters: a dictionary of parameters

When the WHERE clause depends on which filters are set, a list of fixed SQL fragments and a `Dictionary<string, object>` grow together, one entry per filter. The dictionary takes the anonymous object's place. From [`ReportRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ReportRepository.cs):

```csharp
    private static (string WhereClause, Dictionary<string, object> Parameters) BuildFilter(Guid userId, DateOnly from,
        DateOnly to, Guid? clientId, Guid? projectId)
    {
        var parameters = new Dictionary<string, object>
        {
            ["userId"] = userId,
            ["from"] = from,
            ["to"] = to,
        };
        var where = new List<string> { "te.user_id = @userId", "te.work_date BETWEEN @from AND @to" };
        if (clientId.HasValue)
        {
            where.Add("p.client_id = @clientId");
            parameters["clientId"] = clientId.Value;
        }

        if (projectId.HasValue)
        {
            where.Add("te.project_id = @projectId");
            parameters["projectId"] = projectId.Value;
        }

        return ("WHERE " + string.Join(" AND ", where) + " ", parameters);
    }
```

Only fixed strings ever reach the SQL; user input reaches only the dictionary. The keys are the names without `@`, and because unused keys are skipped, the same dictionary serves the totals query and the rows query.

### A filtered page with its totals

A list page wants one page of rows and totals over the whole filtered set. [`TimeEntryRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/TimeEntryRepository.cs) clamps the page (`Math.Max(1, filter.Page)`, `Math.Clamp(filter.PageSize, 1, 100)`), builds the filter list and dictionary exactly as above, reads the count and sum as a dynamic row, then reads the page with `LIMIT` and `OFFSET`:

```csharp
        var whereClause = "WHERE " + string.Join(" AND ", where) + " ";

        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        var totals = (IDictionary<string, object>)(await connection.QueryAsync(
            "SELECT count(*)::integer AS total_count, coalesce(sum(te.hours), 0) AS total_hours " + From + whereClause,
            parameters, cancellationToken: cancellationToken)).Single();

        parameters["limit"] = pageSize;
        parameters["offset"] = (long)(page - 1) * pageSize;
        var items = await connection.QueryAsync<TimeEntry>(
            "SELECT " + Columns + From + whereClause +
            "ORDER BY te.work_date DESC, te.created_at DESC, te.id DESC LIMIT @limit OFFSET @offset",
            parameters, cancellationToken: cancellationToken);

        return new TimeEntryPage
        {
            Items = items.ToList(),
            Page = page,
            PageSize = pageSize,
            TotalCount = (int)totals["total_count"],
            TotalHours = (decimal)totals["total_hours"],
        };
```

The OFFSET is computed as `long` so a huge page number cannot overflow `int` before PostgreSQL sees it. The filter class lives in the data library (it is server-only); the controller turns the query string into it. The list action and its query string are in [05 - Endpoint kinds](05-endpoint-kinds.md), and the page that shows the result is in [09 - Components, forms and styling](09-components-forms-and-styling.md).

### Dashboard figures in one statement with FILTER

A dashboard of several sums over different periods is one aggregate query with `sum(...) FILTER (WHERE ...)` per figure, over a date range that covers all of them. This block is adapted from `DashboardRepository.cs` in [BLUEPRINTS-PostgreSqlDataAccess.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-PostgreSqlDataAccess.md); the elided lines are more figures of the same shape:

```csharp
        var totals = (IDictionary<string, object>)(await connection.QueryAsync(
            "SELECT " +
            "coalesce(sum(te.hours) FILTER (WHERE te.work_date = @today), 0) AS hours_today, " +
            "coalesce(sum(te.hours) FILTER (WHERE te.work_date BETWEEN @weekStart AND @weekEnd), 0) AS hours_this_week, " +
            // ...
            "coalesce(round(sum(te.hours * p.hourly_rate) FILTER " +
            "  (WHERE te.work_date BETWEEN @monthStart AND @monthEnd AND te.is_billable), 2), 0) AS amount_this_month " +
            "FROM time_entries te JOIN projects p ON p.id = te.project_id AND p.user_id = te.user_id " +
            "WHERE te.user_id = @userId AND te.work_date BETWEEN @minDate AND @maxDate",
            new
            {
                // ...
            },
            cancellationToken: cancellationToken)).Single();
```

The period boundaries come from Core's `ReportPeriods`, and "today" is a parameter, so tests choose it. Amounts count only billable hours on projects with a rate, rounded to cents in SQL; a project with no rate adds nothing. The chart's one-row-per-day query is the `generate_series` LEFT JOIN shown under [the owner filter](#the-owner-filter-in-joins-subqueries-and-left-joins). The sizes of the dashboard's lists are public constants on the repository, so the tests use the same numbers.

## Writing

### Insert and get the stored row back

Keys are made in .NET with `Guid.CreateVersion7()` and passed as a parameter, so the code knows the key before the INSERT runs. When the table alone has every column the answer needs, `INSERT ... RETURNING <columns>` with `QuerySingleAsync<T>` gives the stored row in the same round trip. From [`UserRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/UserRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<User> CreateAsync(NewUser user, CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(user);
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        try
        {
            return await connection.QuerySingleAsync<User>(
                "INSERT INTO users (id, first_name, last_name, email, username, password_hash, is_demo, created_at) " +
                "VALUES (@id, @firstName, @lastName, @email, @username, @passwordHash, @isDemo, @createdAt) " +
                "RETURNING " + Columns,
                new
                {
                    id = Guid.CreateVersion7(),
                    firstName = user.FirstName,
                    lastName = user.LastName,
                    email = user.Email,
                    username = user.Username,
                    passwordHash = user.PasswordHash,
                    isDemo = user.IsDemo,
                    createdAt = DateTime.UtcNow,
                },
                cancellationToken: cancellationToken);
        }
        catch (PostgresException e) when (UniqueViolations.Translate(e) != null)
        {
            throw UniqueViolations.Translate(e);
        }
    }
```

When the answer has computed columns from other tables - a client's project count and hours - the repository inserts with `ExecuteAsync` and then reads the row through its own `GetAsync`, as `ClientRepository.CreateAsync` did under [Open a pooled connection per call](#open-a-pooled-connection-per-call-and-give-it-back-promptly). A created row and a read row are then built by the same SELECT. Notice two details in both: `created_at` has a database default, but the code passes `DateTime.UtcNow` anyway, so the time comes from one clock and the seeder can pass a time in the past; and the unique-violation `catch` wraps only the INSERT, never the read-back.

### Update, and tell "updated" from "not found"

The UPDATE's WHERE clause names the row AND its owner, and `ExecuteAsync` returns how many rows it changed. Zero means "not found or not yours", and the method returns null without a second query. From [`TimeEntryRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/TimeEntryRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<TimeEntry> UpdateAsync(Guid userId, Guid entryId, TimeEntryInput input,
        CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(input);
        int rows;
        await using (var connection = await _dataSource.OpenConnectionAsync(cancellationToken))
        {
            try
            {
                rows = await connection.ExecuteAsync(
                    "UPDATE time_entries SET project_id = @projectId, work_date = @workDate, hours = @hours, " +
                    "description = @description, is_billable = @isBillable, updated_at = @now " +
                    "WHERE id = @entryId AND user_id = @userId",
                    new
                    {
                        entryId,
                        userId,
                        projectId = input.ProjectId,
                        workDate = input.WorkDate,
                        hours = input.Hours,
                        description = input.Description ?? string.Empty,
                        isBillable = input.IsBillable,
                        now = DateTime.UtcNow,
                    },
                    cancellationToken: cancellationToken);
            }
            catch (PostgresException e) when (IsProjectReferenceViolation(e))
            {
                throw new ReferenceNotFoundException("projectId", e);
            }
        }

        return rows == 0 ? null : await GetAsync(userId, entryId, cancellationToken);
    }
```

`updated_at = @now` is set by the UPDATE itself and `created_at` is never in the SET list. When the caller needs the updated row and the table has it all, `UPDATE ... RETURNING` with `QuerySingleOrDefaultAsync<T>` does both in one statement, null when nothing matched. From [`UserRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/UserRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<User> UpdateProfileAsync(Guid userId, string firstName, string lastName, string email,
        CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        try
        {
            return await connection.QuerySingleOrDefaultAsync<User>(
                "UPDATE users SET first_name = @firstName, last_name = @lastName, email = @email " +
                "WHERE id = @userId RETURNING " + Columns,
                new { userId, firstName, lastName, email }, cancellationToken: cancellationToken);
        }
        catch (PostgresException e) when (UniqueViolations.Translate(e) != null)
        {
            throw UniqueViolations.Translate(e);
        }
    }
```

WorkSite has no optimistic concurrency check (no row version compared on update): the last PUT wins. The races it does guard are the next section.

### A check and a change in one statement

When two requests may race to change the same row - two tabs refreshing with one token, two sign-outs - and only one may succeed, put the condition in the UPDATE's WHERE clause instead of reading first and writing second. The check and the change are then one statement and a second request cannot slip in between them. From [`SessionRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/SessionRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<bool> RevokeAsync(Guid sessionId, CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        var rows = await connection.ExecuteAsync(
            "UPDATE sessions SET revoked_at = @now WHERE id = @sessionId AND revoked_at IS NULL",
            new { sessionId, now = DateTime.UtcNow }, cancellationToken: cancellationToken);
        return rows == 1;
    }
```

`AND revoked_at IS NULL` makes revoking idempotent and truthful: the first call returns true, every later one false. The affected-row count (or the RETURNING row) says who won. The refresh-token rotation is the same idea with two outcomes, and `coalesce(revoked_at, @now)` keeps a value already set rather than overwriting it; [11 - Security and sign-in](11-security-and-sign-in.md) shows that statement and what its outcomes mean. The guarded deletes use the idea too, with `AND NOT EXISTS (...)` in the DELETE (see [Errors the API can answer with](#errors-the-api-can-answer-with)).

## Transactions

Work that must happen completely or not at all - an account with its clients, projects and entries; a schema script and the record that it was applied - runs in one transaction. Open a connection, begin the transaction, pass it as the third argument on EVERY call, then commit. An early `return` or an exception disposes the transaction without a commit, which rolls it back. From [`DemoDataSeeder.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Seeding/DemoDataSeeder.cs):

```csharp
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        await using var transaction = await connection.BeginTransactionAsync(cancellationToken);

        //Two instances starting together must not both seed.
        await connection.ExecuteAsync("SELECT pg_advisory_xact_lock(@key)", new { key = SeedLockKey }, transaction,
            cancellationToken);

        var existing = await connection.ExecuteScalarAsync<Guid?>(
            "SELECT id FROM users WHERE lower(username) = lower(@username)",
            new { username = request.Username }, transaction, cancellationToken);
        if (existing.HasValue)
        {
            return new DemoSeedResult { Created = false, UserId = existing.Value };
        }

        var now = DateTime.UtcNow;
        var start = request.Today.AddDays(-(HistoryDays - 1));
        var userId = Guid.CreateVersion7();
        await connection.ExecuteAsync(
            "INSERT INTO users (id, first_name, last_name, email, username, password_hash, is_demo, created_at) " +
            "VALUES (@userId, @firstName, @lastName, @email, @username, @passwordHash, true, @createdAt)",
            new
            {
                userId,
                firstName = request.FirstName,
                lastName = request.LastName,
                email = request.Email,
                username = request.Username,
                passwordHash = request.PasswordHash,
                createdAt = Earlier(AtUtc(start.AddDays(-7), 9), now),
            },
            transaction, cancellationToken);
```

The method goes on to insert the clients, the projects and every generated entry the same way, each call passing `transaction`, and ends with the commit:

```csharp
        await transaction.CommitAsync(cancellationToken);
        return result;
```

What to notice:

- With the transaction passed positionally, the token follows positionally too: `(sql, param, transaction, cancellationToken)`.
- The "already exists" path returns without committing. Nothing was written, so the rollback on dispose costs nothing - and the advisory lock taken inside the transaction is released with it.
- A `PgSqlCommand` takes the transaction in its constructor; the migrator below runs a whole script that way.
- The isolation level is the default (Read Committed). WorkSite never passes another and never uses savepoints.
- Many rows in one transaction are still one INSERT per row here. For real bulk loads, the library's AGENT-README names binary COPY (`BeginBinaryImport`) and `PgSqlBatch`; see the [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) page.

The migrator adds the other half of the pattern: an explicit rollback with `CancellationToken.None`, so a canceled start-up still rolls back, and a rethrow as its own exception type. From [`DatabaseMigrator.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/DatabaseMigrator.cs):

```csharp
    private async Task ApplyAsync(PgSqlConnection connection, MigrationScript script, CancellationToken cancellationToken)
    {
        _logger.LogInformation("Applying schema script {Version:0000}_{Name} to {Database}.",
            script.Version, script.Name, DatabaseName);

        await using var transaction = await connection.BeginTransactionAsync(cancellationToken);
        try
        {
            await using (var command = new PgSqlCommand(script.Sql, connection, transaction))
            {
                command.CommandTimeout = 0;
                await command.ExecuteNonQueryAsync(cancellationToken);
            }

            await connection.ExecuteAsync(
                "INSERT INTO schema_version (version, name, applied_at) VALUES (@version, @name, @appliedAt)",
                new { version = script.Version, name = script.Name, appliedAt = DateTime.UtcNow },
                transaction, cancellationToken);
            await transaction.CommitAsync(cancellationToken);
        }
        catch (Exception e) when (e is not OperationCanceledException)
        {
            await transaction.RollbackAsync(CancellationToken.None);
            _logger.LogError(e, "Schema script {Version:0000}_{Name} failed and was rolled back.", script.Version, script.Name);
            throw new MigrationFailedException(script.Version, script.Name, e);
        }
    }
```

A cancellation itself is not caught (`when (e is not OperationCanceledException)`); it propagates as a cancellation.

## Values and types

These are the mappings WorkSite relies on, with the column type, the .NET type and the rule that goes with each:

| PostgreSQL column | .NET value | Rule |
| --- | --- | --- |
| `uuid` | `Guid` | Made in .NET with `Guid.CreateVersion7()` |
| `timestamptz` | `DateTime`, Kind Utc | Write only UTC; reads come back with Kind Utc |
| `date` | `DateOnly` | No time, no zone; "today" is a parameter |
| `numeric` | `decimal` | A nullable `decimal?` where NULL means something |
| `bytea` | `byte[]` | Searched by value through a unique index |
| `text`, `varchar` | `string` | "Empty, not missing" is `NOT NULL DEFAULT ''` |
| `boolean` | `bool` | Can stand alone in a WHERE clause |
| `count(*)` in a dynamic row | `long` | Cast in SQL (`::integer`) before casting in C# |

### NULL, on purpose

A `null` property in the parameter object binds SQL NULL. A NULL parameter has no type for PostgreSQL to infer, so where the SQL cannot tell the type from its context, it casts - with the parameter's own type in BOTH places it appears. From [`ProjectRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ProjectRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<IReadOnlyList<Project>> ListAsync(Guid userId, Guid? clientId, bool includeArchived,
        CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        var projects = await connection.QueryAsync<Project>(
            Select + "WHERE p.user_id = @userId " +
            "AND (@clientId::uuid IS NULL OR p.client_id = @clientId::uuid) " +
            "AND (@includeArchived OR (NOT p.is_archived AND NOT c.is_archived)) " +
            "ORDER BY lower(c.name), c.id, lower(p.name), p.id",
            new { userId, clientId, includeArchived }, cancellationToken: cancellationToken);
        return projects.ToList();
    }
```

A nullable `decimal` is passed the same way, as `@hourlyRate::numeric` (see `ProjectRepository.CreateAsync` in the [blueprint](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-PostgreSqlDataAccess.md)). Text the application treats as "empty, not missing" is `NOT NULL DEFAULT ''` in the schema, and the repository writes `?? string.Empty`. On the way back, a NULL column fills a nullable property with null, and the SQL decides NULL explicitly where it matters - a `CASE ... END` with no ELSE. From the export query in [`ReportRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ReportRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<IReadOnlyList<ExportRow>> GetExportRowsAsync(Guid userId, DateOnly from, DateOnly to,
        Guid? clientId, Guid? projectId, CancellationToken cancellationToken = default)
    {
        var (whereClause, parameters) = BuildFilter(userId, from, to, clientId, projectId);
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        var rows = await connection.QueryAsync<ExportRow>(
            "SELECT te.work_date, c.name AS client_name, p.name AS project_name, te.hours, te.is_billable, p.hourly_rate, " +
            "CASE WHEN te.is_billable AND p.hourly_rate IS NOT NULL THEN round(te.hours * p.hourly_rate, 2) END AS amount, " +
            "te.description " +
            TimeEntryRepository.From + whereClause +
            "ORDER BY te.work_date, lower(c.name), lower(p.name), te.created_at, te.id",
            parameters, cancellationToken: cancellationToken);
        return rows.ToList();
    }
```

The rows land in [`ExportRow.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Models/ExportRow.cs), whose nullable properties carry the NULLs:

```csharp
    /// <summary>The project's hourly rate, or null.</summary>
    public decimal? HourlyRate { get; set; }

    /// <summary>Hours times rate for billable hours with a rate; otherwise null.</summary>
    public decimal? Amount { get; set; }
```

The mapper turns `null` into SQL NULL itself. A hand-made `PgSqlParameter` with a null `Value` throws instead; use `DBNull.Value` there.

### Instants as UTC, days as dates

Instants are `timestamptz` columns and `DateTime` values with Kind Utc. Days are `date` columns and `DateOnly` values. From [`0001_initial.sql`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Migrations/0001_initial.sql):

```sql
CREATE TABLE time_entries (
    id           uuid          PRIMARY KEY,
    user_id      uuid          NOT NULL,
    project_id   uuid          NOT NULL,
    work_date    date          NOT NULL,
    hours        numeric(5,2)  NOT NULL,
    description  varchar(500)  NOT NULL DEFAULT '',
    is_billable  boolean       NOT NULL,
    created_at   timestamptz   NOT NULL DEFAULT now(),
    updated_at   timestamptz   NOT NULL DEFAULT now(),
    CONSTRAINT ck_time_entries_hours CHECK (hours > 0 AND hours <= 24),
    CONSTRAINT fk_time_entries_project FOREIGN KEY (project_id, user_id) REFERENCES projects (id, user_id)
);
```

A `DateTime` with Kind Local or Unspecified is written as `timestamp WITHOUT time zone`; into a `timestamptz` column the SERVER then converts it with the session's time zone, and the instant shifts. That is why [`SessionRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/SessionRepository.cs) converts any `DateTime` it is handed:

```csharp
    private static DateTime ToUtc(DateTime value)
        => value.Kind == DateTimeKind.Utc ? value : DateTime.SpecifyKind(value.ToUniversalTime(), DateTimeKind.Utc);
```

"Today" is always a parameter computed by the caller, so the same query answers for any day and tests pick the date. Where PostgreSQL must know a parameter is a date - inside `generate_series` - the SQL casts it (`@today::date`). Group and format dates in SQL when the answer is text keys (`to_char(date_trunc('week', te.work_date), 'YYYY-MM-DD')`), and turn a key into a display label in .NET with the invariant culture.

### Binary values as bytea

Hashes and keys are bytes, not text, and are searched by value. A `bytea` column and a `byte[]` property map directly, and a unique index makes the lookup fast and unique; a PARTIAL index indexes an optional column only where it has a value. From [`0001_initial.sql`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Migrations/0001_initial.sql):

```sql
-- One row per sign-in. Only SHA-256 hashes of refresh tokens are stored, never the tokens.
CREATE TABLE sessions (
    id                           uuid        PRIMARY KEY,
    user_id                      uuid        NOT NULL REFERENCES users (id),
    refresh_token_hash           bytea       NOT NULL,
    previous_refresh_token_hash  bytea,
    created_at                   timestamptz NOT NULL DEFAULT now(),
    last_refreshed_at            timestamptz,
    expires_at                   timestamptz NOT NULL,
    revoked_at                   timestamptz
);

CREATE UNIQUE INDEX ux_sessions_refresh_token_hash ON sessions (refresh_token_hash);
CREATE INDEX ix_sessions_previous_refresh_token_hash ON sessions (previous_refresh_token_hash)
    WHERE previous_refresh_token_hash IS NOT NULL;
CREATE INDEX ix_sessions_user_id ON sessions (user_id);
```

The repository takes the hash, never the token: hashing is the caller's job, so the data library never sees a token. A `byte[]` is a sequence, but the mapper does NOT expand it into an IN-list (strings and byte arrays are excluded from that expansion). In tests, compare byte arrays by content, not by reference.

### Names unique and searchable ignoring case

Usernames, emails and names that people type must treat "Ada" and "ada" as the same name, for uniqueness and for lookup. A unique EXPRESSION index on `lower(column)` does both - with the owner's id in front when the name is unique per owner. From [`0001_initial.sql`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Migrations/0001_initial.sql):

```sql
CREATE UNIQUE INDEX ux_users_email ON users (lower(email));
CREATE UNIQUE INDEX ux_users_username ON users (lower(username));
```

```sql
CREATE UNIQUE INDEX ux_clients_user_name ON clients (user_id, lower(name));
```

Lookups compare `lower(column) = lower(@value)`, which the index serves. "Is this name taken by anyone else?" takes the current user's id to leave out, as an optional uuid parameter. From [`UserRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/UserRepository.cs):

```csharp
    /// <inheritdoc />
    public async Task<bool> UsernameExistsAsync(string username, Guid? exceptUserId = null,
        CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        return await connection.ExecuteScalarAsync<bool>(
            "SELECT EXISTS (SELECT 1 FROM users WHERE lower(username) = lower(@username) " +
            "AND (@exceptUserId::uuid IS NULL OR id <> @exceptUserId::uuid))",
            new { username, exceptUserId }, cancellationToken: cancellationToken);
    }
```

The stored value keeps the case the user typed; only comparisons ignore it. The EXISTS checks give friendly validation messages, but the unique index is what actually prevents duplicates under concurrency - and its violation is translated by index name, next.

## Errors the API can answer with

### Catch a server error by its SQLSTATE and constraint name

Errors the server reports arrive as `PostgresException`, with `SqlState` (compare it with the `PostgresErrorCodes` constants such as `UniqueViolation` and `ForeignKeyViolation`) and `ConstraintName` (the index or constraint, by the name the schema gave it). An exception filter catches only the cases the code can answer; anything else keeps propagating with its stack intact. From [`TimeEntryRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/TimeEntryRepository.cs):

```csharp
    private static bool IsProjectReferenceViolation(PostgresException exception)
        => exception.SqlState == PostgresErrorCodes.ForeignKeyViolation
           && exception.ConstraintName == "fk_time_entries_project";
```

A real race shows why both fields matter. Two instances creating the database at once do not both fail with `DuplicateDatabase`; the loser gets a unique violation on the catalog index. From [`DatabaseMigrator.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/DatabaseMigrator.cs):

```csharp
        try
        {
            await connection.ExecuteAsync("CREATE DATABASE " + QuoteIdentifier(database), cancellationToken: cancellationToken);
        }
        catch (PostgresException e) when (e.SqlState == PostgresErrorCodes.DuplicateDatabase
                                          || (e.SqlState == PostgresErrorCodes.UniqueViolation
                                              && e.ConstraintName == "pg_database_datname_index"))
        {
            //Another instance created it between the check and the CREATE. PostgreSQL reports a
            //simultaneous CREATE as a unique violation on the catalog rather than as 42P04.
            return false;
        }

        _logger.LogInformation("Created database {Database}.", database);
        return true;
```

`PostgresException.Detail` is empty unless the connection string sets `Include Error Detail=true` (it can contain row data). WorkSite never sets it; `SqlState` and `ConstraintName` are all it needs.

### Translate violations into typed errors

The database is the only place that can decide uniqueness and references under concurrency, but the API needs a typed error naming the field, so it can answer with a validation problem for that field instead of a 500. [`UniqueViolations.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Errors/UniqueViolations.cs) maps each known unique index to its camelCase wire field:

```csharp
internal static class UniqueViolations
{
    private static readonly Dictionary<string, string> FieldsByIndex = new(StringComparer.Ordinal)
    {
        ["ux_users_email"] = "email",
        ["ux_users_username"] = "username",
        ["ux_clients_user_name"] = "name",
        ["ux_projects_client_name"] = "name",
    };

    /// <summary>
    /// Returns a <see cref="DuplicateValueException"/> for a unique violation on one of the known
    /// indexes, or null for any other error.
    /// </summary>
    /// <param name="exception">The server error.</param>
    /// <returns>The translated exception, or null.</returns>
    public static DuplicateValueException Translate(PostgresException exception)
    {
        if (exception.SqlState != PostgresErrorCodes.UniqueViolation || exception.ConstraintName == null)
        {
            return null;
        }

        return FieldsByIndex.TryGetValue(exception.ConstraintName, out var field)
            ? new DuplicateValueException(field, exception)
            : null;
    }
}
```

A repository with references of its own adds them on top. From [`ProjectRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ProjectRepository.cs):

```csharp
    private static Exception Translate(PostgresException exception)
    {
        var duplicate = UniqueViolations.Translate(exception);
        if (duplicate != null)
        {
            return duplicate;
        }

        if (exception.SqlState == PostgresErrorCodes.ForeignKeyViolation
            && exception.ConstraintName == "fk_projects_client")
        {
            return new ReferenceNotFoundException("clientId", exception);
        }

        return null;
    }
```

Every repository catches only what it can translate - `catch (PostgresException e) when (Translate(e) != null)` - so an unexpected error stays an error. Deletes that would orphan rows return an outcome instead of throwing. From [`ClientRepository.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Repositories/ClientRepository.cs):

```csharp
    public async Task<DeleteOutcome> DeleteAsync(Guid userId, Guid clientId, CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        int rows;
        try
        {
            rows = await connection.ExecuteAsync(
                "DELETE FROM clients c WHERE c.id = @clientId AND c.user_id = @userId " +
                "AND NOT EXISTS (SELECT 1 FROM projects p WHERE p.client_id = c.id)",
                new { userId, clientId }, cancellationToken: cancellationToken);
        }
        catch (PostgresException e) when (e.SqlState == PostgresErrorCodes.ForeignKeyViolation)
        {
            return DeleteOutcome.InUse;
        }

        if (rows == 1)
        {
            return DeleteOutcome.Deleted;
        }

        var exists = await connection.ExecuteScalarAsync<bool>(
            "SELECT EXISTS (SELECT 1 FROM clients WHERE id = @clientId AND user_id = @userId)",
            new { userId, clientId }, cancellationToken: cancellationToken);
        return exists ? DeleteOutcome.InUse : DeleteOutcome.NotFound;
    }
```

The delete guards twice: `NOT EXISTS` in the statement, and the foreign-key catch for a child inserted between the check and the delete.

### What the controller does with them

The controller turns each typed error into the platform's standard error body. From [`ProjectsController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/ProjectsController.cs):

```csharp
    /// <summary>Creates a project.</summary>
    /// <param name="request">The project's values.</param>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>201 with the project; 400; 409 when the client already has a project with that name.</returns>
    [HttpPost]
    [ProducesResponseType(typeof(Project), StatusCodes.Status201Created)]
    public async Task<IActionResult> Create([FromBody] ProjectRequest request, CancellationToken cancellationToken)
    {
        var userId = CurrentUserId;
        var (input, errors) = Read(request, isArchived: false);
        if (!errors.HasErrors && await _clients.GetAsync(userId, input.ClientId, cancellationToken) == null)
        {
            errors.Add("clientId", UnknownClient);
        }

        if (errors.HasErrors)
        {
            return Invalid(errors);
        }

        try
        {
            var project = await _projects.CreateAsync(userId, input, cancellationToken);
            await _changes.NotifyAsync(userId, ChangedEntity.Project, ChangeKind.Created, project.Id);
            return Created($"/api/projects/{project.Id}", project);
        }
        catch (DuplicateValueException)
        {
            return ProblemResult(ApiProblems.Conflict(NameTaken, "name", NameTaken));
        }
        catch (ReferenceNotFoundException)
        {
            return Invalid("clientId", UnknownClient);
        }
    }
```

Read the flow as a whole. A friendly check first (the client must be the user's). Then the write, where the database has the final word. A duplicate becomes 409 naming the field; a reference that vanished in a race becomes the same 400 as an unknown client. The `_changes.NotifyAsync` line tells the user's other tabs that their data changed - [06 - Live updates with SignalR](06-live-updates-with-signalr.md) covers it, and the Redis pattern below hooks the cache into it. The error body itself is in [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md).

| Database outcome | Data library | API answer |
| --- | --- | --- |
| Unique index violated | `DuplicateValueException(field)` | 409 conflict naming the field |
| Composite foreign key violated | `ReferenceNotFoundException(field)` | 400 validation message on the field |
| Zero rows updated | null | 404 not found |
| Delete blocked by children | `DeleteOutcome.InUse` | the controller's own refusal |
| Anything else | the original `PostgresException` | stays an error, never translated |

## The schema versions itself at start-up

WorkSite owns its database. Each change to the schema is a numbered SQL file, and every start brings the database up to the newest one - so a fresh container, a test database and a long-lived server all end in the same state, without a migration tool.

### Embedded scripts, read in version order

The scripts are `Migrations/NNNN_name.sql` files, embedded under a fixed logical name by the project-file line shown at the start of this chapter. [`MigrationScript.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/MigrationScript.cs) reads them, and parses the version from the digits before the first `_`:

```csharp
    /// <summary>
    /// Reads every embedded <c>Migrations/NNNN_name.sql</c> script of this assembly, ordered by version.
    /// </summary>
    /// <returns>The built-in scripts, oldest first.</returns>
    public static IReadOnlyList<MigrationScript> LoadEmbedded()
    {
        var assembly = typeof(MigrationScript).Assembly;
        var scripts = new List<MigrationScript>();
        foreach (var resourceName in assembly.GetManifestResourceNames())
        {
            if (!resourceName.StartsWith(ResourcePrefix, StringComparison.Ordinal)
                || !resourceName.EndsWith(".sql", StringComparison.Ordinal))
            {
                continue;
            }

            var fileName = resourceName.Substring(ResourcePrefix.Length);
            scripts.Add(new MigrationScript(ParseVersion(fileName), ParseName(fileName), ReadResource(assembly, resourceName)));
        }

        return scripts.OrderBy(s => s.Version).ToList();
    }

    /// <summary>Reads the version number from a file name such as <c>0001_initial.sql</c>.</summary>
    /// <param name="fileName">The script's file name.</param>
    /// <returns>The version number.</returns>
    internal static int ParseVersion(string fileName)
    {
        var underscore = fileName.IndexOf('_');
        if (underscore <= 0
            || !int.TryParse(fileName.AsSpan(0, underscore), NumberStyles.None, CultureInfo.InvariantCulture, out var version))
        {
            throw new InvalidOperationException(
                $"The migration script '{fileName}' is not named NNNN_name.sql.");
        }

        return version;
    }
```

The `LogicalName` in the project file must match `MigrationScript`'s resource prefix (`WorkSite.DataAccess.Migrations.`): rename the library and both change together. A file not named `NNNN_name.sql` stops `LoadEmbedded` with a message naming the file, and two scripts with the same version are refused when the migrator is constructed.

### The migrator

`DatabaseMigrator.MigrateAsync` creates the application database if it does not exist, takes an advisory lock on an unpooled connection, creates the `schema_version` table, and applies each newer script in its own transaction (the `ApplyAsync` shown under [Transactions](#transactions)). The start of the method, from [`DatabaseMigrator.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/DatabaseMigrator.cs):

```csharp
    public async Task<MigrationResult> MigrateAsync(CancellationToken cancellationToken = default)
    {
        var created = await EnsureDatabaseExistsAsync(cancellationToken);

        await using var connection = new PgSqlConnection(WithoutPooling(_connectionString));
        await connection.OpenAsync(cancellationToken);

        await connection.ExecuteAsync("SELECT pg_advisory_lock(@key)", new { key = AdvisoryLockKey },
            cancellationToken: cancellationToken);
        try
        {
            await connection.ExecuteAsync(
                "CREATE TABLE IF NOT EXISTS schema_version (" +
                "version integer PRIMARY KEY, " +
                "name text NOT NULL, " +
                "applied_at timestamptz NOT NULL DEFAULT now())",
                cancellationToken: cancellationToken);

            var previous = await ReadVersionAsync(connection, cancellationToken);
            var applied = new List<MigrationScript>();
            foreach (var script in _scripts.Where(s => s.Version > previous))
            {
                await ApplyAsync(connection, script, cancellationToken);
                applied.Add(script);
            }
```

The method's `finally` releases the lock with `pg_advisory_unlock`, passing `CancellationToken.None` so a canceled start-up does not leave it held. A second constructor takes the scripts as a list, which is how tests apply scripts of their own.

### Create the application database from the maintenance database

The server exists - a fresh container, a test server, a managed service - but the application's database does not. The application creates it on first start, so no deployment step has to. The migrator reads the database name from the connection string, connects to the SAME server's maintenance database with pooling off, checks `pg_database`, and runs `CREATE DATABASE`. From [`DatabaseMigrator.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/DatabaseMigrator.cs):

```csharp
    private async Task<bool> EnsureDatabaseExistsAsync(CancellationToken cancellationToken)
    {
        var builder = new PgSqlConnectionStringBuilder(_connectionString);
        var database = builder.Database;
        if (string.IsNullOrWhiteSpace(database))
        {
            throw new InvalidOperationException("The WorkSite connection string must name a database (Database=...).");
        }

        builder.Database = _maintenanceDatabase;
        builder.Pooling = false;
        await using var connection = new PgSqlConnection(builder.ConnectionString);
        await connection.OpenAsync(cancellationToken);

        var exists = await connection.ExecuteScalarAsync<bool>(
            "SELECT EXISTS (SELECT 1 FROM pg_database WHERE datname = @database)",
            new { database }, cancellationToken: cancellationToken);
        if (exists)
        {
            return false;
        }
```

A database name cannot be a bound parameter, so the name is quoted as an identifier by a small helper in the same file:

```csharp
    /// <summary>Quotes a PostgreSQL identifier, doubling any embedded double quotes.</summary>
    /// <param name="identifier">The identifier.</param>
    /// <returns>The quoted identifier.</returns>
    internal static string QuoteIdentifier(string identifier)
        => "\"" + identifier.Replace("\"", "\"\"", StringComparison.Ordinal) + "\"";
```

The `CREATE DATABASE` itself, and the race it guards, is the block under [Catch a server error by its SQLSTATE and constraint name](#catch-a-server-error-by-its-sqlstate-and-constraint-name). The connecting user needs the right to create databases: in the Compose deployment that is the database image's own superuser, and in the tests it is `postgres`. Compose creates only the `postgres` database, and the migrator creates `worksite` on first start. An empty `Database=` is refused with a clear message rather than migrating the maintenance database.

### A whole script as one command, with no time limit

A schema script holds several statements whose number is not known in advance. It runs as one `PgSqlCommand` with the script as its text, inside the transaction, with `CommandTimeout = 0` - see `ApplyAsync` under [Transactions](#transactions). The default command timeout is 30 seconds, and a migration that builds an index on a big table must not die there. Named-parameter mode, the default, lets one command hold several `;`-separated statements; a positional-parameter command (`$1`) may hold only ONE statement. Because the whole script is one transaction, a failure leaves no half-done change: WorkSite's migrator test runs a script that creates a table and then divides by zero, and proves the table is gone.

### Several instances starting at once

Start-up work that must happen exactly once, even when two instances of the backend start together, takes a PostgreSQL advisory lock. Each job has its own 64-bit key. The migrator's, from [`DatabaseMigrator.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/DatabaseMigrator.cs):

```csharp
    /// <summary>The advisory lock key every WorkSite migrator takes ("WorkSite" in ASCII).</summary>
    public const long AdvisoryLockKey = 0x576F726B53697465;
```

| Job | Lock | Released by |
| --- | --- | --- |
| Applying schema scripts | `pg_advisory_lock` (session level), on an unpooled connection | `pg_advisory_unlock` in `finally`, and the connection's end |
| Seeding demo data | `pg_advisory_xact_lock` (transaction level) | the commit or the rollback |

The seeder takes its lock and then checks whether its work is already done, as the [Transactions](#transactions) block shows. WorkSite's migrator test starts four migrators together and checks that each script was applied once.

### Add the next schema script

When the schema changes, add `Migrations/0002_<name>.sql` to the data library. The project file embeds every `Migrations\*.sql`, so nothing else is registered; every instance applies the script once on its next start and records `(version, name, applied_at)` in `schema_version`. WorkSite's migrator test shows what a second script looks like, from [`DatabaseMigratorTests.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/tests/WorkSite.DataAccess.Tests/Schema/DatabaseMigratorTests.cs):

```csharp
    private static readonly MigrationScript AddNickname = new(2, "add_nickname",
        "ALTER TABLE users ADD COLUMN nickname text NOT NULL DEFAULT '';");
```

The same test applies version 1, inserts a user, applies versions 1 and 2, and checks that the result reports the previous and current versions, that only `add_nickname` was applied, and that the old row kept its data with an empty nickname.

> [!IMPORTANT]
> Scripts only ever ADD to the schema. Never edit `0001_initial.sql` once a database has recorded version 1: the migrator compares only version numbers, so the edit would never run there. Write each script to succeed on the schema the previous version left - `ADD COLUMN ... NOT NULL DEFAULT ''` keeps existing rows valid. After adding a script, the health probe's `databaseVersion` rises, and the API test that pins it must move with it.

## Migrate and seed before the first request

The schema must be current before the first request, and an optional demo account should exist on a fresh database without ever overwriting an account a real user created under the same name. `Program.Main` awaits one static initializer between `Build()` and the pipeline. From [`DatabaseInitializer.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Startup/DatabaseInitializer.cs):

```csharp
/// <summary>Runs at startup, before requests are served: migrates the database, then seeds the demo account.</summary>
public static class DatabaseInitializer
{
    /// <summary>Migrates the database and, when enabled, seeds the demo account.</summary>
    /// <param name="services">The application services.</param>
    /// <param name="cancellationToken">Cancels startup.</param>
    /// <returns>A task that completes when the database is ready.</returns>
    public static async Task InitializeAsync(IServiceProvider services, CancellationToken cancellationToken)
    {
        var settings = services.GetRequiredService<WorkSiteSettings>();
        var logger = services.GetRequiredService<ILoggerFactory>().CreateLogger("WorkSite.Startup");

        var migrator = new DatabaseMigrator(settings.ConnectionString,
            services.GetRequiredService<ILoggerFactory>().CreateLogger<DatabaseMigrator>());
        var migration = await migrator.MigrateAsync(cancellationToken);
        if (migration.DatabaseCreated)
        {
            logger.LogInformation("Created database {Database}.", migrator.DatabaseName);
        }

        logger.LogInformation(
            migration.AppliedScripts.Count == 0
                ? "Database schema already current at version {Version} ({Applied} scripts applied)."
                : "Database schema now at version {Version} ({Applied} scripts applied).",
            migration.CurrentVersion, migration.AppliedScripts.Count);

        var demo = services.GetRequiredService<DemoAccountState>();
        if (!settings.Demo.Enabled)
        {
            logger.LogInformation("The demo account is disabled.");
            return;
        }

        var hasher = services.GetRequiredService<IPasswordHasher<User>>();
        var seeder = new DemoDataSeeder(services.GetRequiredService<PgSqlDataSource>());
        var seed = await seeder.SeedAsync(new DemoSeedRequest
        {
            Username = settings.Demo.Username,
            PasswordHash = hasher.HashPassword(null, settings.Demo.Password),
            Today = DateOnly.FromDateTime(services.GetRequiredService<TimeProvider>().GetUtcNow().UtcDateTime),
        }, cancellationToken);

        if (seed.Created)
        {
            logger.LogInformation(
                "Seeded the demo account {Username}: {Clients} clients, {Projects} projects, {Entries} time entries.",
                settings.Demo.Username, seed.ClientCount, seed.ProjectCount, seed.EntryCount);
            demo.Enabled = true;
        }
        else
        {
            var existing = await services.GetRequiredService<IUserRepository>()
                .FindByUsernameAsync(settings.Demo.Username, cancellationToken);
            demo.Enabled = existing is { IsDemo: true };
            if (demo.Enabled)
            {
                logger.LogInformation("The demo account {Username} already exists; it was left unchanged.",
                    settings.Demo.Username);
            }
            else
            {
                logger.LogWarning(
                    "The username {Username} belongs to an ordinary account, so the demo account is not offered.",
                    settings.Demo.Username);
            }
        }

        demo.Username = settings.Demo.Username;
    }
}
```

What to notice:

- The step takes the host's stopping token (`app.Lifetime.ApplicationStopping` in `Main`), so stopping the host during a slow migration cancels it.
- The demo password is hashed with the same `IPasswordHasher<User>` the sign-in uses, before the data library sees it. The password itself comes from configuration (`Demo__Password`, from `.env` in Compose) and is never in the repository.
- The seed's `Today` is read from the registered `TimeProvider`, the clock the controllers read too. The seeded history and the dashboard's "today" agree, and a test that registers a fixed clock gets seeded data around its own date.
- If the configured demo username belongs to an ordinary account, the demo is not offered and a warning is logged; the account is never touched.

The outcome goes into a plain singleton, [`DemoAccountState.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Startup/DemoAccountState.cs), registered with `services.AddSingleton<DemoAccountState>();`:

```csharp
namespace WorkSite.Api.Startup;

/// <summary>Whether the demo account exists and can be offered on the sign-in page.</summary>
public sealed class DemoAccountState
{
    /// <summary>True once the demo account has been seeded (now or on an earlier start).</summary>
    public bool Enabled { get; set; }

    /// <summary>The demo username.</summary>
    public string Username { get; set; } = string.Empty;
}
```

The anonymous meta action reads it much later, without redoing the work, and sends the username but never the password. The singleton is written before `app.RunAsync()`, so no request can see it half-written. [05 - Endpoint kinds](05-endpoint-kinds.md) shows the meta action.

### Deterministic demo data, once

The seeder creates a demo account with realistic history so the site has something to show on first start - only when it does not exist, the same every time, and never touching anyone's real data. The header of [`DemoDataSeeder.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Seeding/DemoDataSeeder.cs) states the contract:

```csharp
/// <summary>
/// Creates the demo account: a user with a handful of clients, several projects each, and about
/// four months of time entries generated backwards from a given date.
/// </summary>
/// <remarks>
/// The history is deterministic: the same "today" always produces the same entries. Work happens
/// mostly on weekdays, with varied hours, notes and a mix of billable and non-billable time. The
/// seeder runs only when no user with the demo username exists, and never changes existing data.
/// </remarks>
public sealed class DemoDataSeeder
{
    /// <summary>How many days of history are generated, ending on the requested date.</summary>
    public const int HistoryDays = 120;
```

Its shape is the one to copy, more than its content: a static table of clients and projects, a `Random` with a fixed seed for the entries, one transaction under an advisory lock, an early return when the user exists, and a result that counts what was created. Creation times are clamped with a small helper so no row is created "in the future" when "today" is later than the clock:

```csharp
    private static DateTime AtUtc(DateOnly day, int hour)
        => day.ToDateTime(new TimeOnly(hour, 0), DateTimeKind.Utc);

    private static DateTime Earlier(DateTime a, DateTime b) => a < b ? a : b;
```

### Report the schema version from the health probe

A health check should prove the database answers - not only that the process is up - and tell an operator which schema version a deployment runs. [`SchemaVersionReader.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/libs/WorkSite.DataAccess/Schema/SchemaVersionReader.cs) runs one statement that answers 0 when the table does not exist yet and the highest version otherwise:

```csharp
/// <summary>Reads the applied schema version of the application database.</summary>
public sealed class SchemaVersionReader
{
    private readonly PgSqlDataSource _dataSource;

    /// <summary>Creates the reader.</summary>
    /// <param name="dataSource">The application database.</param>
    public SchemaVersionReader(PgSqlDataSource dataSource)
    {
        _dataSource = dataSource;
    }

    /// <summary>The highest applied schema version; 0 when none has been applied.</summary>
    /// <param name="cancellationToken">Cancels the query.</param>
    /// <returns>The version.</returns>
    public async Task<int> GetCurrentVersionAsync(CancellationToken cancellationToken = default)
    {
        await using var connection = await _dataSource.OpenConnectionAsync(cancellationToken);
        return await connection.ExecuteScalarAsync<int>(
            "SELECT CASE WHEN to_regclass('schema_version') IS NULL THEN 0 " +
            "ELSE (SELECT coalesce(max(version), 0) FROM schema_version) END",
            cancellationToken: cancellationToken);
    }
}
```

The anonymous health action in [`HealthController.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/backend/WorkSite.Api/Controllers/HealthController.cs) returns 200 with the version, or logs the failure and returns 503 (its constructor, which takes the reader and a logger, is trimmed):

```csharp
/// <summary>
/// Health check: whether the database answers, and its schema version. The build program's <c>run</c> waits on it before
/// it prints the site's address.
/// </summary>
[ApiController]
[AllowAnonymous]
[Route("api/health")]
[WireIgnore]
public sealed class HealthController : WorkSiteControllerBase
{
    private readonly SchemaVersionReader _schemaVersion;
    private readonly ILogger<HealthController> _logger;

    /// <summary>Reports whether the database answers, and its schema version.</summary>
    /// <param name="cancellationToken">Cancels the request.</param>
    /// <returns>200 <c>{ status: "ok", databaseVersion }</c>; 503 when the database does not answer.</returns>
    [HttpGet]
    public async Task<IActionResult> Get(CancellationToken cancellationToken)
    {
        try
        {
            var version = await _schemaVersion.GetCurrentVersionAsync(cancellationToken);
            return Ok(new HealthResponse { Status = "ok", DatabaseVersion = version });
        }
        catch (Exception e) when (e is not OperationCanceledException)
        {
            _logger.LogError(e, "The health check could not reach the database.");
            return StatusCode(503, new HealthResponse { Status = "unavailable", DatabaseVersion = 0 });
        }
    }
}
```

`[WireIgnore]` keeps the probe out of the generated client: the frontend never calls it, but the build program's `run` command and the deployment's probe do. The database error is logged, never returned - the 503 body says only "unavailable" - and a client that went away (`OperationCanceledException`) is not turned into a 503.

## A Redis cache in front of the database

> [!NOTE]
> No sample application in the CodeBrix.WebPlatform repository uses Redis. Everything in this part is a pattern from [BLUEPRINTS-RedisCaching.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RedisCaching.md), written to fit a backend shaped like WorkSite: it caches the summary report such a backend recomputes from every time entry in a range.

Redis here is a cache, not the store of record. PostgreSQL still holds every row; Redis holds answers that are expensive to compute and cheap to recompute. That one decision shapes every pattern below: the backend runs with no Redis at all, a Redis outage makes the site slower but never broken, and every change to a user's data forgets that user's cached answers at once.

### Settings: optional, and checked like the rest

The Redis address and the cache's expiry and key prefix are settings like any other. The connection string sits beside the database's under `ConnectionStrings` (`ConnectionStrings__Redis`) and is optional: without it the backend runs with no cache. A `Cache` section holds the rest. As a pattern:

```csharp
/// <summary>The report cache (configuration section <c>Cache</c>).</summary>
public sealed class CacheSettings
{
    /// <summary>
    /// How long a cached report lives, in minutes (<c>Cache__ReportMinutes</c>, default 10). Every
    /// change to a user's data removes that user's cached reports at once; the expiry is the bound
    /// on anything a missed removal would leave behind.
    /// </summary>
    public int ReportMinutes { get; set; } = 10;

    /// <summary>
    /// The prefix of every key the application writes (<c>Cache__KeyPrefix</c>, default
    /// <c>worksite:</c>), so several applications, or test runs, can share one Redis database.
    /// </summary>
    public string KeyPrefix { get; set; } = "worksite:";
}
```

The root settings class gains the connection string and the section, again as a pattern:

```csharp
/// <summary>
/// The Redis connection string (<c>ConnectionStrings__Redis</c>, optional), for example
/// <c>cache:6379</c>. Without it the application runs with no report cache.
/// </summary>
public string RedisConnectionString { get; set; }

/// <summary>The report cache.</summary>
public CacheSettings Cache { get; set; } = new();
```

`Load` reads the Redis connection string with `GetConnectionString` beside the database's and binds the `Cache` section like the others, and `Validate()` adds a sentence per problem:

```csharp
if (Cache.ReportMinutes < 1)
{
    problems.Add("Cache__ReportMinutes must be at least 1.");
}

if (string.IsNullOrWhiteSpace(Cache.KeyPrefix))
{
    problems.Add("Cache__KeyPrefix must not be empty.");
}
```

The defaults go into `appsettings.json` as well; no secret does. A Redis connection string can carry a password (`host:6379,password=...`), so treat it as a secret, like the database's, and let it arrive from the environment. Because the settings are read lazily, test hosts can set `ConnectionStrings:Redis` and `Cache:KeyPrefix` with `UseSetting`.

### One connection multiplexer for the whole backend

The connection multiplexer owns the sockets and pipelines every command of every request over them. It is expensive to create and meant to be shared: one per application, as a singleton, is the rule the [CodeBrix.Redis](../libraries/CodeBrix.Redis.md) documentation puts first. As a pattern, one registration extension adds it, the cache, and the plain fallback:

```csharp
/// <summary>Registers Redis and the report cache.</summary>
public static class WorkSiteCaching
{
    /// <summary>The name the backend's connections carry in Redis's CLIENT LIST.</summary>
    public const string ClientName = "worksite-api";

    /// <summary>
    /// Adds ONE connection multiplexer for the whole application (when a Redis connection string
    /// is configured), the report cache, and the report repository behind the cache.
    /// </summary>
    /// <param name="services">The service collection.</param>
    /// <returns>The same collection.</returns>
    public static IServiceCollection AddWorkSiteCaching(this IServiceCollection services)
    {
        //A singleton: the multiplexer owns the sockets and is shared by every request. It is only
        //created when something asks for it, so an application without Redis never connects.
        services.AddSingleton<IConnectionMultiplexer>(provider =>
        {
            var settings = provider.GetRequiredService<WorkSiteSettings>();
            var options = ConfigurationOptions.Parse(settings.RedisConnectionString);
            options.ClientName = ClientName;
            //Keep retrying instead of failing the start-up: a cache outage must not stop the site.
            options.AbortOnConnectFail = false;
            options.LoggerFactory = provider.GetRequiredService<ILoggerFactory>();
            return ConnectionMultiplexer.Connect(options);
        });

        services.AddSingleton<IReportCache>(provider =>
        {
            var settings = provider.GetRequiredService<WorkSiteSettings>();
            if (string.IsNullOrWhiteSpace(settings.RedisConnectionString))
            {
                return new NoReportCache();
            }

            return new RedisReportCache(provider.GetRequiredService<IConnectionMultiplexer>(), settings.Cache,
                provider.GetRequiredService<ILogger<RedisReportCache>>());
        });
```

Notice `AbortOnConnectFail = false`: a cache outage cannot stop the site from starting, and the multiplexer keeps reconnecting. When no connection string is configured, the cache is one where every read misses:

```csharp
/// <summary>The cache used when no Redis connection string is configured: every read misses.</summary>
public sealed class NoReportCache : IReportCache
{
    /// <inheritdoc />
    public Task<ReportSummary> GetSummaryAsync(Guid userId, ReportQuery query) => Task.FromResult<ReportSummary>(null);

    /// <inheritdoc />
    public Task SetSummaryAsync(Guid userId, ReportQuery query, ReportSummary summary) => Task.CompletedTask;

    /// <inheritdoc />
    public Task InvalidateAsync(Guid userId) => Task.CompletedTask;
}
```

The rules that go with the multiplexer:

- Never a multiplexer per request or per operation: that exhausts connections under load and shows up as timeouts. `GetDatabase()` and `GetSubscriber()` are the cheap calls - make them per operation; do not cache them in fields for speed.
- The container disposes the singleton when the host stops; the application does not.
- Leave `AllowAdmin` off in the application's connection string; it unlocks the destructive server commands.
- Referencing the library installs its analyzers into the project, and a misused transaction is a compile error (SER305). Build with the .NET SDK the library's AGENT-README names, or the analyzers do not load. The [CodeBrix.Redis](../libraries/CodeBrix.Redis.md) page lists them.

### Cache-aside, without the controller knowing

The cache sits in front of one repository and implements that repository's own interface, so no controller changes. A summary is read from the cache; on a miss it is computed by the database and then cached. The export, which must always be current, passes straight through. As a pattern:

```csharp
/// <summary>
/// Cache-aside in front of the report repository: a summary is read from the cache, and on a
/// miss computed by the database and then cached. The export is never cached - a download is
/// always the current rows. The controller does not know the cache exists.
/// </summary>
public sealed class CachedReportRepository : IReportRepository
{
    private readonly IReportRepository _inner;
    private readonly IReportCache _cache;

    /// <summary>Creates the repository.</summary>
    /// <param name="inner">The repository that computes the reports.</param>
    /// <param name="cache">Where computed summaries are kept.</param>
    public CachedReportRepository(IReportRepository inner, IReportCache cache)
    {
        _inner = inner;
        _cache = cache;
    }

    /// <inheritdoc />
    public async Task<ReportSummary> GetSummaryAsync(Guid userId, ReportQuery query, CancellationToken cancellationToken = default)
    {
        var cached = await _cache.GetSummaryAsync(userId, query);
        if (cached != null)
        {
            return cached;
        }

        var summary = await _inner.GetSummaryAsync(userId, query, cancellationToken);
        await _cache.SetSummaryAsync(userId, query, summary);
        return summary;
    }

    /// <inheritdoc />
    public Task<IReadOnlyList<ExportRow>> GetExportRowsAsync(Guid userId, DateOnly from, DateOnly to, Guid? clientId,
        Guid? projectId, CancellationToken cancellationToken = default)
        => _inner.GetExportRowsAsync(userId, from, to, clientId, projectId, cancellationToken);
}
```

The registration puts the database repository under its own type and gives the controllers the wrapper:

```csharp
//The controllers ask for IReportRepository and get the cached one; the database one is
//registered under its own type for the decorator to wrap.
services.AddSingleton<ReportRepository>();
services.AddSingleton<IReportRepository>(provider =>
    new CachedReportRepository(provider.GetRequiredService<ReportRepository>(), provider.GetRequiredService<IReportCache>()));
```

Replace the plain `AddSingleton<IReportRepository, ReportRepository>()` line rather than adding to it: with two registrations of the interface the last one wins, and a test of the cached path would quietly run uncached. The cache's own interface is small enough to mock and has no Redis type in it:

```csharp
/// <summary>
/// Remembers computed summary reports per user. A cache never fails a request: when the store
/// cannot be reached a read is a miss and a write does nothing.
/// </summary>
public interface IReportCache
{
    /// <summary>A cached summary for exactly this user and query.</summary>
    /// <param name="userId">The owner.</param>
    /// <param name="query">The range, grouping and filters.</param>
    /// <returns>The summary, or null on a miss.</returns>
    Task<ReportSummary> GetSummaryAsync(Guid userId, ReportQuery query);

    /// <summary>Caches a summary for this user and query.</summary>
    /// <param name="userId">The owner.</param>
    /// <param name="query">The range, grouping and filters.</param>
    /// <param name="summary">The computed summary.</param>
    /// <returns>A task that completes when the summary is stored.</returns>
    Task SetSummaryAsync(Guid userId, ReportQuery query, ReportSummary summary);

    /// <summary>Forgets every cached report of a user (their data changed).</summary>
    /// <param name="userId">The user.</param>
    /// <returns>A task that completes when the reports are forgotten.</returns>
    Task InvalidateAsync(Guid userId);
}
```

The cache methods take no `CancellationToken`, because the CodeBrix.Redis library's commands do not take one; the database call keeps the request's token. Cache-aside has a known race: a request that read the database immediately before a change can write the old summary into the cache immediately after the change cleared it. The expiry bounds how long that can last, so keep it short for data users edit and look at in quick succession.

### Keys: one hash per user, one field per query

Cached data belongs to one user, and "this user's data changed" must forget all of it at once - every range, grouping and filter the user has looked at - without scanning the key space. The pattern is one Redis hash per user, `reports:{userId}`, with one field per distinct query:

```csharp
/// <summary>
/// The report cache's key design: ONE hash per user, <c>reports:{userId}</c>, holding one field
/// per distinct query. Forgetting a user's reports is then a single delete, and no user's key
/// can ever be read for another (the user id is in the key, not only in the query). The
/// application-wide prefix is added by the database view (<c>WithKeyPrefix</c>), not here.
/// </summary>
public static class ReportCacheKeys
{
    /// <summary>The hash that holds every cached report of a user.</summary>
    /// <param name="userId">The user.</param>
    /// <returns>The key, without the application prefix.</returns>
    public static string User(Guid userId) => "reports:" + userId.ToString("N");

    /// <summary>The field of one query inside the user's hash: every part of the query, in a fixed order.</summary>
    /// <param name="query">The query.</param>
    /// <returns>The field name.</returns>
    public static string Field(ReportQuery query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return string.Join('|',
            query.From.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture),
            query.To.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture),
            query.GroupBy.ToString().ToLowerInvariant(),
            query.ClientId?.ToString("N") ?? "-",
            query.ProjectId?.ToString("N") ?? "-");
    }
}
```

The application-wide prefix is added by the library's key-prefixing view of the database, built per operation:

```csharp
/// <summary>The application's view of the database: every key it names gets the prefix.</summary>
private IDatabase Database => _redis.GetDatabase().WithKeyPrefix(_keyPrefix);
```

Three rules keep the keys honest. Every part of the query must be in the field, or two different reports share one entry - a new filter on the query means a new part in `Field`, and a key test should say so. Format dates and ids with the invariant culture and fixed formats; a key built with the server's culture changes when the culture does. And keys read or written through `WithKeyPrefix` never show the prefix to your code, while keys read outside it (a test using the raw multiplexer) must add it.

A whole hash expires at once, so frequent misses for one user keep extending the life of that user's older fields. Correctness does not depend on the expiry - every change clears the hash - but memory does, which the Redis server's memory cap and eviction policy bound.

### Store as JSON, with the expiry in the same transaction

A cache entry must never exist without its expiry: if the process stops between "write the value" and "set the expiry", a key with no expiry stays forever. A Redis transaction (`CreateTransaction`, MULTI/EXEC) queues both commands and sends them together; Redis applies both or neither. The values are JSON with the web defaults, the same camelCase the API answers with. As a pattern:

```csharp
private static readonly JsonSerializerOptions Json = new(JsonSerializerDefaults.Web);
```

```csharp
/// <inheritdoc />
public async Task<ReportSummary> GetSummaryAsync(Guid userId, ReportQuery query)
{
    try
    {
        var cached = await Database.HashGetAsync(ReportCacheKeys.User(userId), ReportCacheKeys.Field(query));
        return cached.IsNullOrEmpty ? null : JsonSerializer.Deserialize<ReportSummary>((string)cached, Json);
    }
    catch (Exception e) when (e is RedisConnectionException or RedisTimeoutException or JsonException)
    {
        _logger.LogWarning(e, "The report cache could not be read; computing the report instead.");
        return null;
    }
}

/// <inheritdoc />
public async Task SetSummaryAsync(Guid userId, ReportQuery query, ReportSummary summary)
{
    ArgumentNullException.ThrowIfNull(summary);
    var key = ReportCacheKeys.User(userId);
    try
    {
        //One MULTI/EXEC: the hash never exists without its expiry.
        var transaction = Database.CreateTransaction();
        var set = transaction.HashSetAsync(key, ReportCacheKeys.Field(query), JsonSerializer.Serialize(summary, Json));
        var expire = transaction.KeyExpireAsync(key, _expiry);
        if (await transaction.ExecuteAsync())
        {
            await Task.WhenAll(set, expire);
        }
    }
    catch (Exception e) when (e is RedisConnectionException or RedisTimeoutException)
    {
        _logger.LogWarning(e, "The report cache could not be written; the report was still returned.");
    }
}
```

What to notice:

- Capture the queued tasks, call `ExecuteAsync`, THEN await them. Awaiting a queued command before `Execute` deadlocks; the library's analyzer reports it as error SER305.
- A missing value is `RedisValue.Null`, tested with `IsNullOrEmpty` - not `null`.
- Casting a `RedisValue` to `string` is implicit; to a number it is explicit and throws on a missing value, so cast to a nullable type instead.
- An entry that fails to deserialize (a changed model, a hand-edited value) is a miss, not an error: the read catches `JsonException`.
- Where atomicity does not matter, a batch (`CreateBatch`) saves the MULTI/EXEC.

### Invalidate at the one place every change already passes

A summary report is built from time entries, but it also shows project names and rates and client names and colors - so a change to any of the three must clear it, from every controller and hub that can make one. WorkSite already has the one place every such change passes: every create, update and delete of a client, project or time entry, over REST or through the timer hub, calls the change notifier once, after the change is stored (the `_changes.NotifyAsync` line in the `ProjectsController` block above). The pattern gives the notifier the cache:

```csharp
/// <summary>
/// Passes on a change to a user's data: first it forgets the user's cached reports, then it tells
/// the user's connections. The order matters - a tab that hears "your data changed" asks again at
/// once, and must not be answered from the cache.
/// </summary>
public sealed class ChangeNotifier
{
    private readonly IHubContext<ChangesHub, IChangesClient> _hub;
    private readonly IReportCache _reports;

    /// <summary>Creates the notifier.</summary>
    /// <param name="hub">The hub's connections.</param>
    /// <param name="reports">The report cache to clear.</param>
    public ChangeNotifier(IHubContext<ChangesHub, IChangesClient> hub, IReportCache reports)
    {
        _hub = hub;
        _reports = reports;
    }

    /// <summary>Clears the user's cached reports, then sends a data-changed notice to every connection of the user.</summary>
    /// <param name="userId">The user whose data changed.</param>
    /// <param name="entity">The kind of record.</param>
    /// <param name="kind">What happened to it.</param>
    /// <param name="id">The record's id.</param>
    /// <returns>A task that completes when the notice is sent.</returns>
    public async Task NotifyAsync(Guid userId, ChangedEntity entity, ChangeKind kind, Guid id)
    {
        await _reports.InvalidateAsync(userId);
        await _hub.Clients.User(HubUserIdProvider.IdOf(userId)).Changed(new DataChange { Entity = entity, Kind = kind, Id = id });
    }
}
```

Clear first, notify second. The other order lets the page's reload reach the cache before the clear and show the old summary until the next change.

The frontend needs nothing new. WorkSite's reports page already loads its summary again when the changes hub reports a change to any kind of item a summary is built from. From [`frontend/src/live/changes.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/live/changes.rs):

```rust
/// Totals worked out from the entries, by client and project (the dashboard, the reports).
pub const SUMMARIES: &[ChangedEntity] = &[ChangedEntity::TimeEntry, ChangedEntity::Project, ChangedEntity::Client];
```

And from [`frontend/src/pages/app/reports.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/samples/WorkSite/frontend/src/pages/app/reports.rs), the resource that re-runs whenever that signal moves:

```rust
    let mut summary = use_resource(move || {
        let _ = summaries();
        let request = filter().map(|f| f.summary_query());
        async move {
            match request {
                Ok(request) => Some(api::reports::summary(&request).await),
                Err(_) => None,
            }
        }
    });
```

A change made by something that does not call the notifier - a database script, another program - is not seen; the expiry is the only bound then. Prove the wiring end to end in a test: cache a summary, record time over REST, check that the user's key is gone, fetch again - and check that one user's change leaves another user's cached reports alone.

### Keep the site working when Redis is not

If Redis is down, slow or restarting, every request must still be answered - from the database, more slowly - and the outage must show in the log. Each cache operation catches exactly the library's transport failures, logs them and carries on: a read becomes a miss, a write is skipped, and a failed invalidation is logged as an ERROR because it can leave reports stale until they expire. As a pattern:

```csharp
/// <inheritdoc />
public async Task InvalidateAsync(Guid userId)
{
    try
    {
        await Database.KeyDeleteAsync(ReportCacheKeys.User(userId));
    }
    catch (Exception e) when (e is RedisConnectionException or RedisTimeoutException)
    {
        //The reports stay cached until they expire; say so loudly.
        _logger.LogError(e, "The report cache of user {UserId} could not be cleared; reports may be stale for up to {Minutes} minutes.",
            userId, _expiry.TotalMinutes);
    }
}
```

> [!WARNING]
> `catch (RedisException)` does NOT catch a timeout: `RedisTimeoutException` derives from `TimeoutException`, and `RedisCommandException` from `Exception`. Name the types you mean. Do not catch `RedisCommandException` or `RedisServerException` here - they mean the code sent a wrong command, which a test should see. Log the whole `RedisTimeoutException`; its message carries queue depths and thread-pool counts, usually the real cause.

### Publish/subscribe between backend instances

When the backend runs as more than one instance behind a load balancer, a user's tabs may be connected to any instance, but SignalR sends only to the connections of the instance that sends. A change made on one instance must reach the user's tabs on all of them. The pattern: with Redis configured, the change notifier PUBLISHES the notice on a Redis channel instead of sending it, and a hosted service in every instance subscribes and sends each notice to its own connections. The message, as a pattern from [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md):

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

The publishing notifier clears the shared cache once, then publishes on a literal channel under the application's prefix:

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

The relay in every instance subscribes in `StartAsync`, before the host reports that it has started, using the library's message queue, which delivers in publish order, one at a time:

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
```

`StopAsync` unsubscribes the queue; `ExecuteAsync` reads it in a loop (`await _queue.ReadAsync(stoppingToken)`) until the host stops or the channel closes, and hands each message to `DeliverAsync`, which reads the JSON and sends the notice to this instance's connections of that user:

```csharp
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

Both are registered so that a backend without Redis keeps sending directly. The notifier:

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

The relay is added with `services.AddHostedService(...)` in every case, given a null multiplexer when no Redis connection string is configured - which is why `StartAsync` and `ExecuteAsync` check for it.

The rules that go with publish/subscribe:

- The handler form of `Subscribe` may run handlers concurrently; the `ChannelMessageQueue` form is sequential. Notices about one record must not overtake each other, so use the queue.
- Name channels with `RedisChannel.Literal` (or `Pattern` when you mean a pattern). The key prefix of `WithKeyPrefix` does not apply to channels, so add the prefix to the name yourself.
- Publish/subscribe is fire-and-forget: an instance that is not subscribed at the moment of publishing never gets the notice, and its tabs show older data until they next load it. After a lost connection the frontend reloads everything it shows.
- The cache is cleared before publishing, once, because all instances share the one Redis.
- The frontend needs no change: the notice reaches the tab through the same hub and the same `Changed` message. [06 - Live updates with SignalR](06-live-updates-with-signalr.md) covers the hub side.

### Running Redis beside the backend

In a deployment, the cache is one more container on the same private network as the backend, started before it and never published to the host: no persistence (a cache that survives a restart can serve data from before a change it never heard about), a memory cap that evicts the keys used longest ago first, and a health check the web container waits on. The backend gets `ConnectionStrings__Redis` pointing at it. [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) has the Compose service, as a pattern from [BLUEPRINTS-DockerDeployment.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DockerDeployment.md).

## Testing against real servers

WorkSite's data layer is tested against a real PostgreSQL server that the test run starts and removes through [CodeBrix.Docker](../libraries/CodeBrix.Docker.md): the tests fail - never skip - without Docker, the image is pulled only when missing, the container gets a free port and a health check, and every test class gets a database of its own (the `DatabaseFixture` above asks for a new database NAME and lets the migrator create it). The cache pattern is tested the same way, against a throw-away Redis server with a key prefix per test. [12 - Testing your web application](12-testing-your-web-application.md) teaches both, together with the scenario test that proves user isolation at both layers and the assertions on what the database stored - empty text, NULLs and UTC times.

## Deploying with Docker

The deployed application is two containers - the backend and PostgreSQL - plus the optional cache. The database container is private, durable and health-checked; the backend starts only after it is healthy; the connection string and every secret arrive from the settings file through the environment; and the migrator brings the schema up to date on each start, which is also how a deployment is upgraded with its schema. The health probe above is what the deployment script polls before it reports the site's address. [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) covers the whole deployment, and the backend and database can also run without containers.

## What the samples do not show

[BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) lists the database and cache topics no sample demonstrates: optimistic concurrency, json and array column types, other transaction isolation levels, bulk loading, LISTEN and NOTIFY, and Redis beyond a cache and publish/subscribe (distributed locks, streams as a work queue, server-side scripts). The [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) and [CodeBrix.Redis](../libraries/CodeBrix.Redis.md) pages document the library APIs those topics use.

## Every recipe and where it lives

The full recipes - each with its "when you want this", the code and its "watch for" notes - are in three blueprint files of the CodeBrix.WebPlatform repository:

| Topic | Blueprint file |
| --- | --- |
| The three backend projects, shared rules, settings classes, start-up checks, the start-up singleton | [BLUEPRINTS-BackendDataAndServices.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-BackendDataAndServices.md) |
| The data source, pooled connections, the connection-string builder | [BLUEPRINTS-PostgreSqlDataAccess.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-PostgreSqlDataAccess.md) |
| Repositories, per-user isolation, composite keys | [BLUEPRINTS-PostgreSqlDataAccess.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-PostgreSqlDataAccess.md) |
| Every read and write pattern, transactions, values and types | [BLUEPRINTS-PostgreSqlDataAccess.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-PostgreSqlDataAccess.md) |
| SQLSTATE errors and their translation | [BLUEPRINTS-PostgreSqlDataAccess.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-PostgreSqlDataAccess.md) |
| Migrations, database creation, advisory locks, seeding, the health probe | [BLUEPRINTS-PostgreSqlDataAccess.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-PostgreSqlDataAccess.md) |
| Redis settings, the multiplexer, cache-aside, keys, expiry, invalidation, outages | [BLUEPRINTS-RedisCaching.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-RedisCaching.md) |
| Redis publish/subscribe between backend instances | [BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-LiveUpdates-MessagesGroupsAndStreams.md) |
| Testing against throw-away database containers | [BLUEPRINTS-Testing-DatabaseContainers.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Testing-DatabaseContainers.md) |
| The database and cache containers in a deployment | [BLUEPRINTS-DockerDeployment.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DockerDeployment.md) |

The repository's [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Index.md) lists every recipe title across all the files.

## Checklist

- [ ] Every class that crosses the wire is in the wire library; every line of SQL and every server-only class is in the data library
- [ ] The connection string and every password arrive from the environment; `appsettings.json` holds no secret
- [ ] Settings are read lazily and checked once after `Build()`, with every problem listed in one message
- [ ] There is ONE `PgSqlDataSource`, a singleton, given the host's logger factory; no repository holds a connection
- [ ] Every repository method opens a pooled connection and returns it promptly; a create that reads back scopes its first connection to a block
- [ ] Every query, join and subquery matches the owning user; a LEFT JOIN's owner test is in its ON clause
- [ ] Child tables reference their parents through composite `(id, user_id)` foreign keys, and every constraint and index is named
- [ ] Values reach SQL only as `@name` parameters; optional filters build a dictionary of parameters, never SQL from user text
- [ ] Every order ends with the id, and every computed column has an alias
- [ ] Instants are written as UTC to `timestamptz`; days are `date` and `DateOnly`; "today" is a parameter
- [ ] Check-and-change races are one statement; multi-statement work is one transaction with the transaction passed to every call
- [ ] Server errors are caught by SQLSTATE and constraint name and translated into typed errors; everything else propagates
- [ ] The schema is versioned by embedded `NNNN_name.sql` scripts applied at start-up under an advisory lock, and applied scripts are never edited
- [ ] Migration and seeding run before `app.RunAsync()`, with the host's stopping token
- [ ] The health probe reads the schema version and answers 503 without the database's error text
- [ ] A Redis cache, if any, is optional, uses ONE multiplexer, never fails a request, and is cleared before the user's tabs are told their data changed

---

**Where to go next**

- [11 - Security and sign-in](11-security-and-sign-in.md) - the next chapter: the sessions table in use, and authorization on every record
- [12 - Testing your web application](12-testing-your-web-application.md) - throw-away PostgreSQL and Redis containers, and the isolation tests
- [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) - the database and cache containers in a Docker deployment
- [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) - the full data-provider and mapper API
