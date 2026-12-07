<sub>[CodeBrix](../../README.md) › Build a CodeBrix.WebPlatform web application</sub>

# Build a CodeBrix.WebPlatform web application

**This track takes you from an empty folder to a web application with a C#/.NET backend and one or more frontends written in Rust and compiled to WebAssembly, built by one .NET program and served by the backend.** The backend is an ordinary ASP.NET Core application that serves REST controllers and SignalR hubs and renders no UI; the frontend is a Dioxus application in Rust that calls the backend through client code generated from the backend itself on every build. Read the chapters in order the first time; afterwards each one stands on its own.

## C# on the server, Rust in the browser, and no Node.js

CodeBrix.WebPlatform is C#/.NET on the backend and Rust compiled to WebAssembly on the frontend, with as little JavaScript as possible. Avoiding JavaScript in the frontend is a goal of the framework: the only JavaScript in a platform application is the glue the Rust toolchain generates to connect WebAssembly to the browser, and the application writes none of its own.

> [!IMPORTANT]
> Node.js is not required, not recommended and not supported as the backend. The CodeBrix.WebPlatform web application framework is explicitly designed to be a no-Node.js framework: nothing in it uses, needs, installs or talks to Node.js. The backend is ASP.NET Core, the build is a .NET program, and the frontend toolchain - the `dx` and `wasm-bindgen` programs, the standalone Tailwind program and `wasm-opt` - arrives in NuGet packages.

To build an application you install the .NET SDK and Rust (rustup) with the `wasm32-unknown-unknown` target, plus the system linker Rust asks for. Everything else - the build tools, the platform's Rust crates, the stylesheet compiler, the WebAssembly optimizer - comes from nuget.org as packages, and the frontend builds offline.

## The chapters

| Chapter | What you get from it |
| --- | --- |
| [01 - What CodeBrix.WebPlatform is](01-what-is-codebrix-webplatform.md) | The three parts of an application, the packages and what each does, the platform rules, what the framework deliberately does not do, and the add-ins at a glance |
| [02 - Your first web application](02-your-first-web-application.md) | The beginner's how-to: every file, verbatim and in order, from an empty folder to a page in the browser that calls the backend, then a second page, a REST action and a first style |
| [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md) | The solution and folder layout, the build program's steps - check, materialize, build, serve, run - the platform's crates and crate bundles, `Cargo.toml`, `Dioxus.toml` and `index.html`, and what is build output |
| [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md) | Declaring REST actions and wire classes with the contract attributes, the generated Rust client and how to call it, the standard error body, and validation from end to end |
| [05 - Endpoint kinds](05-endpoint-kinds.md) | A catalog of every kind of action, parameter, answer and model the platform maps, each from backend declaration to generated code to frontend call |
| [06 - Live updates with SignalR](06-live-updates-with-signalr.md) | Hubs from declaration to page: the generated hub client, connecting and reconnecting, messages, groups, streams, per-user and per-session pushes |
| [07 - Files, downloads and generated documents](07-files-downloads-and-generated-documents.md) | Assets, file answers, file sources, ranges and entity tags, private downloads, and CSV, zip, PDF and Excel files built on the backend |
| [08 - The frontend: structure, routing and state](08-the-frontend-structure-routing-and-state.md) | `main.rs` and the one set-up call, layouts, routes and guards, links between applications, signals, context, loading data and browser interop |
| [09 - Components, forms and styling](09-components-forms-and-styling.md) | Components, forms and validation display, modals, lists and filters, accessibility, the packaged Tailwind, theme tokens and fonts |
| [10 - Data with PostgreSQL and Redis](10-data-postgresql-and-redis.md) | The libraries behind the API, PostgreSQL through CodeBrix.PostgresClient, and a Redis cache through CodeBrix.Redis |
| [11 - Security and sign-in](11-security-and-sign-in.md) | Sign-in and sessions, authorization on actions and hubs, the request marker and Origin checks, security headers and the Content-Security-Policy |
| [12 - Testing your web application](12-testing-your-web-application.md) | Backend tests with xUnit, SilverAssertions and CodeBrix.TestMocks, throw-away PostgreSQL and Redis servers through CodeBrix.Docker, native Rust tests, in-page self-tests and browser tests |
| [13 - Splitting for size and speed](13-splitting-for-size-and-speed.md) | Several frontend applications behind one backend, and code splitting with lazy loading inside one application |
| [14 - Building, shrinking and deploying](14-building-shrinking-and-deploying.md) | Release builds, shrinking, the size report and budgets, compression, the notices file, and deploying in Docker containers with PostgreSQL |
| [15 - Graphics, animation, games, sound and charts](15-graphics-animation-games-sound-and-charts.md) | Choosing among the add-ins and combining them: WebGPU graphics, 3D scenes, animation, the game engine, cards and dice, audio and charts |
| [16 - Troubleshooting](16-troubleshooting.md) | The failures that have a known cause, by symptom |
| [17 - Reference applications](17-reference-applications.md) | Every sample application of the family: what it is, what it demonstrates, how to run it and which blueprints are drawn from it |

## The add-ins

The add-ins are the packages that make a platform frontend do more. Each one brings its Rust crate to the frontend as a crate bundle that the build program registers with one call, so the frontend still builds offline. The two build add-ins, Styling and WasmShrink, reach every application through the build program's own dependencies.

| Add-in | Package | What it adds |
| --- | --- | --- |
| [WebGpu](add-ins/WebGpu.md) | [CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.ApacheLicenseForever) | The GPU canvas: the device, the canvas host with its layers, clock and input, the no-WebGPU path, shaders, text and sprites |
| [Graphics3D](add-ins/Graphics3D.md) | [CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Graphics.ApacheLicenseForever) | 3D scenes: lit meshes, glTF models, image-based light, shadows, picking, particles, water and glow |
| [Animation](add-ins/Animation.md) | [CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever) | Real-time 2D animation: drawing sessions, shapes and paths, text and captions, masks, pictures, SVG and Lottie, painterly strokes and water |
| [GameEngine](add-ins/GameEngine.md) | [CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.ApacheLicenseForever) | A 2D and 2.5D game engine: the loop, scenes and tiles, input with game controllers, drawing, sound and music |
| [CardsAndDice](add-ins/CardsAndDice.md) | [CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever) | Cards, decks, piles and dice on an animated tabletop, with artwork the backend serves in one line |
| [Audio](add-ins/Audio.md) | [CodeBrix.WebPlatform.Audio.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Audio.ApacheLicenseForever) | Sound files played in step with the pictures: effects at exact times, streamed tracks, mixing, positional sound and analysis |
| [Plotter](add-ins/Plotter.md) | [CodeBrix.WebPlatform.Plotter.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.Plotter.ApacheLicenseForever) | Charts, graphs and plots drawn through WebGPU, with pan, zoom, a tracker, live data and PNG and SVG export |
| [Styling](add-ins/Styling.md) | `CodeBrix.WebPlatform.Styling.Tailwind4.<Platform>.MitLicenseForever` | The standalone Tailwind program, packaged per build machine, so Tailwind is never installed |
| [WasmShrink](add-ins/WasmShrink.md) | [CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.WebPlatform.WasmShrink.ApacheLicenseForever) | The `wasm-opt` program that shrinks every release build's WebAssembly, with nothing installed |

Browser tests of a web application - written in C# with xUnit, driving a real installed browser, with no Node.js - have [their own page set](playtest/README.md), built on [CodeBrix.WebPlatform.PlayTest](../libraries/CodeBrix.WebPlatform.PlayTest.md).

## The libraries

Every repository of the family also has a full library page in the [standalone libraries](../libraries/README.md) catalog: the facts, the packages, the API in brief, the pitfalls and the license.

| Library page | What it covers |
| --- | --- |
| [CodeBrix.WebPlatform](../libraries/CodeBrix.WebPlatform.md) | The platform itself: Core, Backend, BackendMapper, FrontendBuilder and the host-tools packages |
| [CodeBrix.WebPlatform.WebGpu](../libraries/CodeBrix.WebPlatform.WebGpu.md) | The WebGpu, Graphics and Animation packages |
| [CodeBrix.WebPlatform.GameEngine](../libraries/CodeBrix.WebPlatform.GameEngine.md) | The game engine and its CardsAndDice package |
| [CodeBrix.WebPlatform.Audio](../libraries/CodeBrix.WebPlatform.Audio.md) | The audio engine |
| [CodeBrix.WebPlatform.Plotter](../libraries/CodeBrix.WebPlatform.Plotter.md) | Charts and plots |
| [CodeBrix.WebPlatform.Styling](../libraries/CodeBrix.WebPlatform.Styling.md) | The packaged Tailwind |
| [CodeBrix.WebPlatform.WasmShrink](../libraries/CodeBrix.WebPlatform.WasmShrink.md) | The packaged WebAssembly optimizer |
| [CodeBrix.WebPlatform.PlayTest](../libraries/CodeBrix.WebPlatform.PlayTest.md) | Browser tests in C# |

A backend is ordinary .NET, so the family's general-purpose libraries work in it unchanged. The ones this track uses are [CodeBrix.PostgresClient](../libraries/CodeBrix.PostgresClient.md) and [CodeBrix.Redis](../libraries/CodeBrix.Redis.md) for data, [CodeBrix.Compression](../libraries/CodeBrix.Compression.md), [CodeBrix.PdfDocuments](../libraries/CodeBrix.PdfDocuments.md) and [FreePPlus](../libraries/FreePPlus.md) for generated documents, and [CodeBrix.Docker](../libraries/CodeBrix.Docker.md), [CodeBrix.TestMocks](../libraries/CodeBrix.TestMocks.md) and [SilverAssertions](../libraries/SilverAssertions.md) for tests.

## If you only read three chapters

Read [02 - Your first web application](02-your-first-web-application.md) with a terminal open: it contains every file you need, in the order you write them, and ends with a page in the browser that calls your backend. Then read [03 - Project architecture and the build program](03-project-architecture-and-the-build-program.md), because the build program is the piece that ties the backend and the frontend together - it reads the compiled backend, writes the frontend's client code and crates, and builds the site into the backend project. Then read [04 - The backend contract and the generated client](04-the-backend-contract-and-the-generated-client.md): the backend's controllers and hubs ARE the contract, and every line the frontend sends or receives follows from the attributes it describes.

Keep [16 - Troubleshooting](16-troubleshooting.md) bookmarked, and open [17 - Reference applications](17-reference-applications.md) when you want to see a whole application that already does what you are building.

## Reading this track as a coding agent

Every package carries an `AGENT-README.txt`, a complete API reference and usage guide written for AI coding agents; it is the authority for names and behavior. Each repository also carries blueprint files - how-to recipes drawn from its sample applications, each naming the file it came from - starting at its `BLUEPRINTS-Index.md`, which is the authority for how an application is put together. The chapters of this track link to both wherever they matter: the chapter teaches the path and the reasons, and the blueprint file holds every variation.

---

**Where to go next**

- [01 - What CodeBrix.WebPlatform is](01-what-is-codebrix-webplatform.md) - start of the track
- [02 - Your first web application](02-your-first-web-application.md) - the beginner's how-to, from an empty folder to a running site
- [Build a CodeBrix.Platform application](../platform/README.md) - the desktop track: one codebase, a native window on three operating systems
- [CodeBrix.WebPlatform on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform) - source, tests, samples and blueprints
