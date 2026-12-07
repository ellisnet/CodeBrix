<sub>[CodeBrix](../../../README.md) › [Build a CodeBrix.WebPlatform web application](../README.md) › CardsAndDice</sub>

# CardsAndDice

**Cards, decks, piles, dice and an animated tabletop on the [GameEngine](GameEngine.md), for the Rust-to-WebAssembly frontend of a CodeBrix.WebPlatform application.** Every shuffle, deal and roll is decided at once by a seeded generator and animated afterwards, so a seeded game replays identically; the table animates deals, flips, rolls and drag and drop, plays its own sounds, and draws card, tarot, dice and symbol artwork that the application's backend serves with one line. A card composer writes wrapped, aligned text onto cards as letter outlines in a font the game supplies.

| | |
| --- | --- |
| **Package** | [`CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever), referenced by the build program **and** the backend |
| **Adds** | For the build program: the Rust crate `codebrix-gameengine-cardsanddice` as a crate bundle and `CardsAndDiceCrates.Register()`. For the backend: the assets assembly with the card and dice artwork (SVG), the table sounds (Ogg/Vorbis) and their catalog, and the file source `CardsAndDiceFileSource` |
| **Requires** | .NET 10 or later; the GameEngine package, which it brings with it, together with [`CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.WebGpu.Animation.ApacheLicenseForever); a browser with WebGPU to play |

One package plays two roles. The build program takes the crate from it; the backend takes the artwork from it. The crate, like the engine, has two parts: everything except its `browser` module - cards, decks, piles, dice, layouts, the table with its animation and its queue of steps, the texture cache's policy, the catalog - is plain Rust that builds and is tested on the development machine, so a game's rules over the table are tested without a browser; `browser` (WebAssembly only) puts the table on a running engine and draws the artwork. As everywhere in CodeBrix.WebPlatform, there is no JavaScript to write and no Node.js anywhere.

## Add it to your application

### The build program

Add the package to the build program and register it before anything is materialized. `CardsAndDiceCrates.Register()` registers the GameEngine bundles (the engine's, and through it the WebGpu, Graphics and Audio ones) and the Animation bundle, then its own, so it is the only call a cards game needs:

```bash
dotnet add package CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever
```

From CardsAndDiceDemo's [`build/CardsAndDiceDemo.BuildFrontend/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/CardsAndDiceDemo/build/CardsAndDiceDemo.BuildFrontend/Program.cs):

```csharp
        // THE ONE REGISTRATION CALL. The crate bundles are registered BEFORE anything is materialized, or the
        // frontend's dependency on codebrix-gameengine-cardsanddice is "no matching package". CardsAndDice's Register()
        // registers the GameEngine bundle (which registers the WebGpu, Graphics and Audio bundles) and the Animation
        // bundle first.
        CardsAndDiceCrates.Register();

        var root = FindSampleRoot();
        var frontend = new PlatformFrontend(CreateOptions(root, Console.Out));
```

Calling it again, or after `GameEngineCrates.Register()`, changes nothing. The package pins Core, the GameEngine package of the same build and WebGpu.Animation at exactly the versions it was built against. Serve the crates' notices with the site beside those of the packages it builds on: `string notices = CardsAndDiceCrates.ReadNotices();` (the [GameEngine](GameEngine.md#the-build-program) page shows the whole notices file).

### The frontend's Cargo.toml

The frontend names both crates at the versions their archives carry, and reaches the WebGpu, Audio and Animation crates through re-exports rather than naming them again (`codebrix_gameengine_cardsanddice::codebrix_gameengine` and `codebrix_gameengine_cardsanddice::browser::codebrix_webgpu_animation`). From the AGENT-README:

```toml
    [dependencies]
    codebrix-gameengine = "..."                # the engine archive's version
    codebrix-gameengine-cardsanddice = "..."   # this archive's version
```

The frontend also names the shared platform crate by path and Dioxus, as every CodeBrix.WebPlatform frontend does; CardsAndDiceDemo's [`frontend/Cargo.toml`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/CardsAndDiceDemo/frontend/Cargo.toml) is a complete one. The usings a cards game meets:

```rust
    use codebrix_gameengine_cardsanddice::{AssetCatalog, CardsAndDiceTable, CardLayout, CardPose, Die, RectangleF, SizeF, Vector2};
    use codebrix_gameengine_cardsanddice::cards::{BuiltInDecks, PlayingCardsOptions, PlayingCardTheme, TarotOptions};
    use codebrix_gameengine_cardsanddice::table::{TableEvent, DealOptions, DealToOptions, CardSelectionMode};
    use codebrix_gameengine_cardsanddice::browser::{CardsArtwork, CardsAndDice, AttachOptions, load_table_sounds, WebCardFont};
    use codebrix_gameengine_cardsanddice::compose::{CardComposer, CardFace, CardTextAlign, TextOverflow, CardTextBox, compose_text_svg};
```

### The backend: one line serves the artwork

Reference the same package from the backend, for its assets assembly. The backend needs none of the crate archives, so it leaves the package's build files out:

```xml
    <PackageReference Include="CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever"
                      ExcludeAssets="build;buildTransitive" />
```

Then write **one line** on the backend assembly, beside its request marker in `WireDeclarations.cs` (no namespace). That line is the whole registration - nothing goes in `Program.cs`:

```csharp
    using CodeBrix.WebPlatform.Core.Mapping;
    using CodeBrix.WebPlatform.GameEngine.CardsAndDice.Assets;

    [assembly: WireFileSource(typeof(CardsAndDiceFileSource), FileSourceAccess.AllowAnonymous)]
```

The source's name is `"cards-and-dice"` (`CardsAndDiceFileSource.SourceName`). The Backend package serves, for GET and HEAD:

| Address | What |
| --- | --- |
| `/api/file-sources/cards-and-dice` | The list of files (JSON) |
| `/api/file-sources/cards-and-dice/<file name>` | One file: every card, back, die, symbol and sound under its catalog key, `catalog.json`, `tarot-provenance.json`, and the license files of the artwork |

**The file name of a file is its catalog key**: its path inside the artwork with its category folder and extension - `"playing/traditional/AS.svg"`, `"sounds/card-shuffle.ogg"`. Names are case-sensitive. Each file has its exact length and a strong ETag made from its content; conditional requests answer 304 and range requests are answered for every file.

When the frontend is built, BackendMapper writes the module `cards_and_dice` into the generated `src/generated/file_sources.rs`, so the frontend fetches by key:

```rust
    use crate::generated::file_sources::cards_and_dice;

    let catalog = cards_and_dice::bytes("catalog.json").await?;
    let svg = cards_and_dice::bytes(entry.file_name()).await?;
    let address = cards_and_dice::url("backs/royal.svg");
```

GoddessTempleDiscovery serves the add-in's artwork beside its own art and fonts, with two lines. From [`backend/GoddessTempleDiscovery.Api/WireDeclarations.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/backend/GoddessTempleDiscovery.Api/WireDeclarations.cs):

```csharp
using CodeBrix.WebPlatform.Core.Mapping;
using CodeBrix.WebPlatform.GameEngine.CardsAndDice.Assets;
using GoddessTempleDiscovery.Assets;

//What this backend declares about itself for the generated frontend code. The request marker: the value every
//state-changing request (the Field Journal's POST) must carry in X-Requested-With; the platform's backend library
//reads it back from here, and the generated client code sends it.
[assembly: WireRequestMarker("GoddessTempleDiscovery")]

//The game's art and fonts (GoddessTempleDiscovery.Assets), served by the platform below
//api/file-sources/goddess-temple, open to everyone; the generated module is file_sources::goddess_temple.
[assembly: WireFileSource(typeof(GoddessTempleFileSource), FileSourceAccess.AllowAnonymous)]

//The CardsAndDice artwork (the card backs, the dice, the sounds), served below api/file-sources/cards-and-dice,
//open to everyone; the generated module is file_sources::cards_and_dice.
[assembly: WireFileSource(typeof(CardsAndDiceFileSource), FileSourceAccess.AllowAnonymous)]
```

**Who may call** is the line's second argument: `FileSourceAccess.AllowAnonymous` (anyone - the usual choice for game art), or `FileSourceAccess.Authorize` for a signed-in user (add `Policy = "<policy>"` for a policy of the application's own; the backend then needs its sign-in pieces). `Name = "<name>"` on the line gives the source another name, and so another address and module.

**Compression** is off unless the backend turns on the platform's response compression. SVG and JSON compress well - the tarot's traced artwork above all - so a site that serves the art over a slow link turns it on. From CardsAndDiceDemo's [`backend/CardsAndDiceDemo.Api/Program.cs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/CardsAndDiceDemo/backend/CardsAndDiceDemo.Api/Program.cs):

```csharp
        // The platform's backend library, first call. Whole-file answers of compressible types are compressed as they
        // are sent: the SVG artwork (the tarot's cards are its largest part; SVG compresses to under a third of its
        // stored size) and the catalog. The Ogg sounds are compressed already, and ranges never are.
        builder.Services.AddPlatformBackend(options =>
        {
            options.ContentSecurityPolicy = ContentSecurityPolicy;
            options.CompressResponses = ResponseCompression.FileAnswers;
        });
```

Whole-file answers of the SVG and JSON files are compressed when the browser accepts Brotli or gzip; range answers are always the file's own bytes; the generated functions need nothing for it, because the browser decodes the answer.

**Serving the art your own way.** Leave the line out and nothing is served or generated; the backend can still use the files directly, in a `[WireFile]` action of its own, through `CardsAndDiceFileSource` or `AssetCatalog.Open(key)`. Or keep the line and switch the serving off, so code of the backend's own can serve the source - found through the `FileSourceRegistry` service as `registry.Find("cards-and-dice").Source` - at the same addresses or anywhere else:

```csharp
        builder.Services.AddPlatformBackend(options =>
        {
            options.ExcludedFileSources.Add("cards-and-dice"); // this source
            // options.ServeFileSources = false;               // or every source
        });
```

The assets assembly is never compiled into the WebAssembly file. The backend serves straight from the loaded assembly: nothing is extracted to disk, and after start-up no copy of the files is held in memory.

## Using it

### The pieces, in the order a game meets them

| Piece | Where it runs | What it is |
| --- | --- | --- |
| `AssetCatalog` | Browser-free | The catalog of every artwork and sound by key, read from `catalog.json` |
| `CardsAndDiceTable` | Browser-free | The card world of decks, piles and cards; areas that show piles; dice; actions decided at once and animated afterwards; events as a queue |
| `CardsArtwork` | Browser | The store of SVG documents by key, shared by the page and the table; it never fetches - the game's closure does |
| `CardsAndDice` | Browser | The table attached to a running engine and the artwork store: it advances the table, feeds it the pointer, plays its sounds and draws it |
| `CardComposer` | Browser-free, with a font from the browser | Writes a card's title, value, symbol and wrapped description as an SVG of letter outlines |

### The catalog and the artwork store

`AssetCatalog::from_json(text)` reads `catalog.json`, which the game fetches from the backend like any file. Keys are the file names: `get(key)`, `search(q)`, `in_category(c)`, `keys_under(folder)`, `back_keys()`, `tarot_keys()` and `sound_keys()`. An entry's `fit()` says how its document is shown - `Document` (its own box) or `NaturalSource` (symbols with no size stated, drawn around the origin).

`CardsArtwork` is the store of SVG documents by key - a cheap handle shared by the page's code and the table. `artwork.load(&keys, fetch)` fetches, with the game's closure over the generated client, the keys the store lacks, and reads each document once; `add_svg(key, bytes)` hands one in directly, for artwork of the game's own. **The crate never fetches.**

The store draws each artwork into a texture with the canvas's GPU, and it gets that GPU only through a layer on the game canvas. Put `artwork.gpu_layer()` in `GameCanvas`'s `under` list - it draws nothing itself. From CardsAndDiceDemo's [`frontend/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/CardsAndDiceDemo/frontend/src/main.rs):

```rust
            div { id: BOX_ID, class: "mt-3",
                GameCanvas {
                    host: page.host.clone(),
                    under: vec![page.gpu_layer.clone()],
                    class: "w-full",
                    canvas_class: "block aspect-[16/10] w-full rounded bg-black outline-none",
                    label: "The Fortune Table",
                    unavailable_class: "mt-4 rounded border border-amber-300 bg-amber-50 p-4 text-amber-900",
                }
            }
```

Without the store's GPU layer nothing is ever drawn into a texture, and every card shows the placeholder color. The page keeps the host, the store and the store's layer together in one struct made once in `use_hook`, as the [GameEngine](GameEngine.md#a-game-beside-ordinary-page-content) page shows.

### Starting the page in order

Several things must be in before the game can set up a table: its font, the catalog (a table works out its artwork keys from it), any cards the game composes itself, and the table sounds. CardsAndDiceDemo runs them in order in one async function, handing each value to the game through `with_game` and retrying on the next animation frame while the host is busy. From [`frontend/src/main.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/CardsAndDiceDemo/frontend/src/main.rs), with the composing step trimmed (it is shown under [Composed cards](#composed-cards)):

```rust
/// The font, the catalog and the sounds; then the documents the game asks for.
async fn start_page(page: Page) {
    let mut status = page.status;
    if let Err(e) = page.host.fonts().add_font(game::FONT, ROBOTO.to_vec()) {
        status.set(format!("Error: the font: {e}"));
        return;
    }
    while page.host.with_game::<FortuneTable, _>(|g, _| g.font_ready = true).is_none() {
        web::next_frame().await;
    }
    let catalog = match files::catalog_text().await.and_then(|t| AssetCatalog::from_json(&t).map_err(|e| e.to_string())) {
        Ok(c) => Rc::new(c),
        Err(e) => {
            status.set(format!("Error: the catalog: {e}"));
            return;
        }
    };
    page.artwork.set_catalog(catalog.clone());
    loop {
        let given = page.host.with_game::<FortuneTable, _>(|g, _| g.set_catalog(catalog.clone()));
        if given.is_some() {
            break;
        }
        web::next_frame().await;
    }
    if let Some(bridge) = page.host.audio() {
        if let Err(e) = load_table_sounds(&bridge.engine(), files::bytes).await {
            status.set(format!("Error: the sounds: {e}"));
        }
    }
    status.set("ready".to_string());
    serve_loads(page).await;
}
```

Notice three things. The game's font is compiled into the frontend and added under a key of the game's own - an application may supply and use its own fonts, and the add-in ships none. The catalog goes to the artwork store first and to the game last, because giving it to the game may set up a table. And `load_table_sounds(&audio_engine, fetch)` loads the table's Ogg sounds into the page's audio engine under their catalog keys before the start action; the game registers them with the engine's sound facade in `on_started`.

GoddessTempleDiscovery loads the card back and the dice it shows up front, through its own `files::cards_bytes` closure. From [`frontend/src/assets.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/frontend/src/assets.rs):

```rust
    let catalog = Rc::new(AssetCatalog::from_json(&files::catalog_text().await?).map_err(|e| e.to_string())?);
    artwork.set_catalog(catalog.clone());
    let mut keys = vec![goddesstemplediscovery_game::session::CELESTIAL_BACK.to_string()];
    keys.extend((1..=6).map(|i| format!("dice/pips/{i}.svg")));
    keys.push(codebrix_gameengine_cardsanddice::catalog::die_shape_key(6));
    artwork.load(&keys, files::cards_bytes).await?;
    if let Some(bridge) = host.audio() {
        load_table_sounds(&bridge.engine(), files::cards_bytes).await?;
    }
```

`host.audio()` is `None` when the host was made with audio off; the sounds are then skipped rather than failing the load.

### Registering the table: a seeded table attached to the engine

One `CardsAndDiceTable` holds the card world (`table.cards`), the areas that show piles, and the dice. `CardsAndDiceTable::new(Some(seed))` gives it its own seeded generator. `CardsAndDice::attach(table, artwork, AttachOptions::default())` puts it on the engine and the artwork store; the game owns the attached value, reaches the plain table as `cards.table` and the store as `cards.artwork`. From CardsAndDiceDemo's [`frontend/src/game.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/CardsAndDiceDemo/frontend/src/game.rs):

```rust
impl FortuneTable {
    /// The game before the start: the CLASSIC table is set up when the catalog is in.
    pub fn new(artwork: CardsArtwork, loads: Loads) -> FortuneTable {
        let mut table = CardsAndDiceTable::new(Some(2718));
        table.selection_mode = CardSelectionMode::Multiple;
        table.label_font = Some(FONT.to_string());
        let rules = Rc::new(Cell::new(Rules::default()));
        let r = rules.clone();
        table.set_can_select(Some(Box::new(move |world, card| {
            let r = r.get();
            let pile = world.card(card).and_then(|c| c.pile());
            (r.mode == DEALER && pile != r.draw) || (r.stage == 1 && pile.is_some() && pile == r.hand)
        })));
        let r = rules.clone();
        table.set_can_drag(Some(Box::new(move |world, card| world.card(card).and_then(|c| c.pile()) != r.get().draw)));
        let cards = CardsAndDice::attach(table, artwork, AttachOptions::default());
```

Notice `label_font`: it names the game's font key for the dice labels. There is no system font; without one the labels are not drawn (warned once). `AttachOptions` carries `origin` and `scale` (table units to playfield pixels - a plain offset and scale, with no camera mapping), `draws_per_frame` (textures drawn per frame, 2 by default), `long_press_seconds` and `long_press_slop`, the `placeholder` color and the texture `policy`.

### Driving the table from the game's callbacks

The attached table advances, takes input, plays sounds and draws only when the game calls it:

| Callback | Call |
| --- | --- |
| `on_started` | `cards.register_sounds(engine)` - the five table sounds, by catalog key |
| `on_frame` | `cards.update(engine)`, then drain `cards.table.take_events()` |
| `on_paused_frame` | `cards.update(engine)` too, and drain the events |
| `on_render` | `cards.draw(engine, &mut list)` between the game's own commands |

From CardsAndDiceDemo's `game.rs`:

```rust
impl Game for FortuneTable {
    fn on_started(&mut self, engine: &mut Engine, action: StartAction) {
        self.started = Some(action);
        self.cards.register_sounds(engine);
        if self.catalog.is_some() {
            self.setup();
        }
    }

    fn on_frame(&mut self, engine: &mut Engine, _frame: &FrameTime) {
        self.step(engine);
    }

    fn on_paused_frame(&mut self, engine: &mut Engine, _frame: &FrameTime) {
        self.cards.update(engine);
        // Drained every frame, paused or not (the table holds its queue of steps until they are taken).
        for event in self.cards.table.take_events() {
            if let TableEvent::InspectRequested(card) = event {
                if let Some(c) = self.cards.table.cards.card(card) {
                    self.inspect = Some(c.definition().face.clone());
                    self.cards.table.set_input_enabled(false);
                }
            }
        }
    }

    fn on_render(&mut self, engine: &mut Engine, _frame: &FrameTime) {
        self.draw(engine);
    }
}
```

`update` advances the table by the engine's **simulated** time, so an engine pause stops the table's animation and cancels a drag in progress once. Call it from `on_paused_frame` too - otherwise a drag is not canceled while paused and the sounds asked for wait - and never from `on_fixed_update`: the table's time is per frame.

**Draw the table between the game's background and its HUD.** `cards.draw` turns the table's frame into the list's commands - artwork as rotated sprites of their textures, rectangles, circles and labels:

```rust
    fn draw(&mut self, engine: &mut Engine) {
        let font = FontKey::new(FONT);
        let left = TextOptions { align: TextAlign::Left, ..TextOptions::default() };
        let right = TextOptions { align: TextAlign::Right, ..TextOptions::default() };
        let mut hud = std::mem::take(&mut self.hud);
        hud.clear();
        hud.rectangle(CX, HEIGHT / 2.0, WIDTH, HEIGHT, FELT, RectangleOptions::default());
```

```rust
        self.cards.draw(engine, &mut hud);
        if self.mode == GALLERY {
            self.gallery(engine, &mut hud);
        }
```

```rust
        self.hud = hud;
        let snapshot = self.hud.publish();
        engine.submit(10, snapshot);
    }
```

Notice `std::mem::take`: the list comes out of `self` so `self` can be borrowed by the drawing helpers, and goes back before publishing.

### Events and the event hold

The table reports what happened as a **queue the game drains**, never as callbacks: `TableEvent::CardClicked`, `DieClicked`, `InspectRequested`, `CardDropped`, `CardDealt`, `DiceRolled`, `AnimationsCompleted` and `StepReached`. **Drain the events every update.** From CardsAndDiceDemo's `game.rs`:

```rust
    fn step(&mut self, engine: &mut Engine) {
        self.frames += 1;
        self.cards.update(engine);
        // EVERY frame: the table's queue of steps holds after a dealt card until the events are taken.
        for event in self.cards.table.take_events() {
            match event {
                TableEvent::CardClicked(card) if self.mode == DEALER => {
                    let draw = self.rules.get().draw;
                    let t = &mut self.cards.table;
                    if let Some(c) = t.cards.card_mut(card) {
                        if !c.face_up && c.pile() != draw {
                            c.selected = false;
                            let _ = t.flip(card, None);
                        }
                    }
                }
                TableEvent::InspectRequested(card) => {
                    if let Some(c) = self.cards.table.cards.card(card) {
                        self.inspect = Some(c.definition().face.clone());
                        self.cards.table.set_input_enabled(false);
                    }
                }
                _ => {}
            }
        }
```

> [!IMPORTANT]
> **The event hold** (`hold_steps_until_events_taken`, on by default): after a queued step that queued an event - a dealt card, a marker, a queued roll - the table's queue of steps stands still until the game has called `take_events`. That makes a game that reacts to an event (rolling, dealing or shuffling in answer) act at the same point of the queue at any frame rate, speed or with reduced motion. A table nobody drains stalls after its first dealt card. A game that only watches sets the field to `false`.

### Decks: built-in and your own

`BuiltInDecks` makes the standard decks into the table's card world, each with a seeded generator of its own: `BuiltInDecks::playing_cards(world, PlayingCardsOptions { seed, theme, .. })` - the traditional or the minimal (`PlayingCardTheme::Simple`) playing cards - and `BuiltInDecks::tarot(world, &catalog, TarotOptions { seed, .. })`, which needs the catalog. A deck has a draw pile and a discard pile of its own. From CardsAndDiceDemo's `game.rs`:

```rust
        let deck = match self.mode {
            ELEMENTS => {
                if self.elements.is_empty() {
                    return Err("the element cards are not composed yet".to_string());
                }
                world.create_deck(element_definitions(["fire", "water"], None)?, DeckOptions { name: "Flame & tide".to_string(), seed: Some(seed), ..DeckOptions::default() }).map_err(e)?
            }
            TAROT => {
                let catalog = self.catalog.clone().ok_or("the catalog is not in yet")?;
                BuiltInDecks::tarot(world, &catalog, TarotOptions { seed: Some(seed), ..TarotOptions::default() }).map_err(e)?
            }
            _ => BuiltInDecks::playing_cards(world, PlayingCardsOptions { seed: Some(seed), theme: if self.mode == MINIMAL { PlayingCardTheme::Simple } else { PlayingCardTheme::Traditional }, ..PlayingCardsOptions::default() }).map_err(e)?,
        };
        world.shuffle_deck(deck).map_err(e)?;
        let hand = world.create_pile("Hand").map_err(e)?;
        let (draw, discard) = {
            let d = world.deck(deck).ok_or("no deck")?;
            (d.draw_pile(), d.discard_pile())
        };
```

`world.shuffle_deck(deck)` shuffles at once, with no animation. Card errors are `CardsError`; the sample maps them to text with a small closure and `map_err(e)?`.

**Your own cards** are `CardDefinition::new(key, name, face_artwork_key)?`, with `.with_value(n)` for a value the game scores and `.with_back(back_key)` for a back of their own, made into a deck with `world.create_deck(definitions, DeckOptions { name, seed, .. })`. A definition can also carry data of the game's own - GoddessTempleDiscovery puts each rules card on its table card as data. From CardsAndDiceDemo's `game.rs`:

```rust
        let element_definitions = |names: [&str; 2], back: Option<&str>| -> Result<Vec<CardDefinition>, String> {
            let mut out = Vec::new();
            for name in names {
                for value in 1..=6i64 {
                    let d = CardDefinition::new(format!("{name}{value}"), format!("{name} {value}"), elements::key(name, value)).map_err(e)?.with_value(value as i32);
                    out.push(match back {
                        Some(b) => d.with_back(b),
                        None => d,
                    });
                }
            }
            Ok(out)
        };
```

The faces here are cards the game composed and added to the store under its own keys; `backs/crimson.svg` is one of the bundled backs (`catalog.back_keys()` lists them). A face key the store does not hold fails the preparation with "not loaded", so add composed faces before setting the table up.

### Piles, areas and layouts

Piles exist in the card world; **areas** are where and how the table shows them. `table.add_area(pile, RectangleF::from_ltrb(..), CardLayout::..)` returns an `AreaId`, with the layouts `Stack`, `Row`, `Fan`, `Grid`, `Circle` and `Manual`; `table.area_mut(id)` sets `accepts_drops` and `set_card_size(SizeF)`. From CardsAndDiceDemo's `game.rs`:

```rust
        let t = &mut self.cards.table;
        let stock = t.add_area(draw, RectangleF::from_ltrb(40.0, 200.0, 220.0, 510.0), CardLayout::Stack).map_err(e)?;
        let hand_area = t.add_area(hand, RectangleF::from_ltrb(260.0, 200.0, 1030.0, 545.0), CardLayout::Fan).map_err(e)?;
        let discard_area = t.add_area(discard, RectangleF::from_ltrb(1060.0, 220.0, 1235.0, 520.0), CardLayout::Stack).map_err(e)?;
        if let Some(a) = t.area_mut(stock) {
            a.accepts_drops = false;
            a.set_card_size(SizeF::new(130.0, 208.0)).map_err(e)?;
        }
        if let Some(a) = t.area_mut(hand_area) {
            a.set_card_size(if self.mode == TAROT { SizeF::new(145.0, 243.0) } else { SizeF::new(130.0, 208.0) }).map_err(e)?;
        }
```

`accepts_drops = false` keeps dragged cards off the stock; card sizes are per area. Table units are playfield pixels when the attachment's origin and scale are left at their defaults. A dealer table puts a center stock, one area per player and a free board together. A pile needs no area to exist: GoddessTempleDiscovery shows only the current team's hand and shelf, and the other teams' cards wait in piles with no area until their turn starts.

Read scores and labels from the table rather than keeping them twice: `card.definition().value`, `table.card_target_pose(card)` for where a card will rest (not where it is mid-flight), `area.bounds()` for a label over an area, and `pile.count()` for the cards left.

### Shuffling

Actions are **decided at once and animated afterwards**: `table.shuffle(pile)` shuffles with the table's generator, and `shuffle_with(pile, rng)` with another - a deck's own `random`. Every outcome comes from a seeded generator, and the animation never draws a number, so what is drawn depends on the calls alone, never on time, the frame step or reduced motion. A shuffle is never refused, not even while that pile's riffle runs: the pile is shuffled again and the riffle carries on.

SHUFFLE & DEAL as a player sees it - the riffle plays with its sound, and the cards fly to the hand only after it - is a shuffle now and a deal once the table has stopped animating. From CardsAndDiceDemo's `game.rs`:

```rust
        if self.stage == 0 {
            self.shuffle_deck_pile();
            if let Some(d) = self.bonus_deck.and_then(|d| self.cards.table.cards.deck(d)) {
                let (pile, mut random) = (d.draw_pile(), d.random.clone());
                let _ = self.cards.table.shuffle_with(pile, &mut random);
                if let Some(d) = self.bonus_deck.and_then(|d| self.cards.table.cards.deck_mut(d)) {
                    d.random = random;
                }
            }
            self.deal_after_shuffle = true;
            self.message = "Shuffling the deck...".to_string();
            return;
        }
```

Notice how the deck's generator is cloned out, used, and put back, so the deck's own sequence carries on. When another program must show the same cards, share the decided order as data (`shuffle_to_order`) rather than a seed.

### Dealing

`table.deal(deck, pile, n, face_up)` deals from the deck's draw pile. The sample's per-frame step deals once the riffle has finished:

```rust
        if self.deal_after_shuffle && !self.cards.table.is_animating() {
            self.deal_after_shuffle = false;
            if let (Some(deck), Some(hand)) = (self.deck, self.hand) {
                let _ = self.cards.table.deal(deck, hand, if self.mode == TAROT || self.mode == ELEMENTS { 3 } else { 5 }, true);
            }
            if let (Some(bonus_deck), Some(bonus)) = (self.bonus_deck, self.bonus) {
                let _ = self.cards.table.deal(bonus_deck, bonus, 1, true);
            }
            self.stage = 1;
            self.sync_rules();
            self.message = "Choose cards to KEEP, then replace once or bank your score.".to_string();
        }
```

**Round the players.** `table.deal_round_robin(deck, &areas, n, DealOptions { face_up, .. })` queues a deal one card at a time and returns a `DealSequenceId`; `table.deal_sequence(id).is_complete()` says when it is done, and `table.is_dealing()` is true while the queue runs. From CardsAndDiceDemo's `game.rs`:

```rust
    fn deal_players(&mut self) {
        if self.wait_for_artwork(After::DealPlayers) || self.cards.table.is_animating() {
            return;
        }
        let Some(deck) = self.deck else { return };
        self.shuffle_deck_pile();
        let players = self.players.clone();
        let t = &mut self.cards.table;
        let _ = t.deal_round_robin(deck, &players, 1, DealOptions { face_up: true, ..DealOptions::default() });
        let _ = t.deal_round_robin(deck, &players, 1, DealOptions { face_up: false, ..DealOptions::default() });
        self.dealer_sequence = t.deal_round_robin(deck, &players, 1, DealOptions { face_up: true, ..DealOptions::default() }).ok();
    }
```

Three calls queue three rounds - face up, face down, face up - and the last id tells when the whole deal is complete. The queued deal moves only while the game drains the table's events every frame.

**To an exact point.** `table.deal_to(deck, area, DealToOptions { pose: Some(CardPose::new(center, rotation_degrees)), animation: DealAnimation { style: DealStyle::Toss, duration_seconds, .. }, .. })` tosses the top card to a chosen place and angle on a free board:

```rust
    fn deal_point(&mut self) {
        if self.wait_for_artwork(After::DealPoint) || self.cards.table.is_animating() {
            return;
        }
        let (Some(deck), Some(board)) = (self.deck, self.board) else { return };
        let options = DealToOptions { pose: Some(CardPose::new(Vector2::new(CX + 180.0, 270.0), 18.0)), animation: DealAnimation { style: DealStyle::Toss, duration_seconds: 0.65, ..DealAnimation::default() }, ..DealToOptions::default() };
        self.dealer_sequence = self.cards.table.deal_to(deck, board, options).ok();
    }
```

The rest of the world's actions: `gather`, `place_card`, `try_drop`, `rotate`, and on the card world `draw`, `take_card`, `cut_pile`, `collect`, `set_pile_contents`, `deal_from_deck`, `reset_deck` and `discard`. `queue_step(..)` adds a step of the game's own to the table's queue.

### Faces, backs and flipping

Each card shows its definition's face or its back - the deck's back, or the definition's own - according to `card.face_up`. `table.flip(card, None)` turns a card over, animated: the card squeezes across. From CardsAndDiceDemo's `game.rs`, the FLIP SELECTED button:

```rust
            "flip" => {
                if let Some(hand) = self.hand {
                    let world = &self.cards.table.cards;
                    let chosen: Vec<CardId> = world.pile(hand).map(|p| p.cards().iter().copied().filter(|c| world.card(*c).is_some_and(|c| c.selected)).collect()).unwrap_or_default();
                    for c in chosen {
                        let _ = self.cards.table.flip(c, None);
                    }
                }
            }
```

The dealer table turns a hidden card over when it is clicked - the `TableEvent::CardClicked` arm in [Events and the event hold](#events-and-the-event-hold). The bundled backs incorporate the public-domain Star of Ishtar.

### Input on cards

The attachment feeds the table the frame's mouse and touch: the left button presses, moves and releases (select, drag, drop), the right button inspects; for touch, the first touch drives the table, and a press held still for `long_press_seconds` of the input clock inspects. A touch the browser cancels drops nothing; a touch that ends while paused, or vanishes unseen, is let go; a mouse button the engine reports canceled ends the drag the same way. This logic lives in the browser-free `pointer_feed::PointerFeed`, so a game that drives a table itself can use it too. Hit testing follows what is drawn: a selected card is lifted unless dragged, a flipping card is squeezed across, and the card in flight covers what is under it. `table.set_input_enabled(false)` stops the table taking input while something covers it.

**Which cards respond** is the game's decision, through two rule closures, `set_can_select` and `set_can_drag`, each `Box<dyn Fn(&CardWorld, CardId) -> bool>`. They cannot borrow the game, so the game keeps the facts they need in a small `Copy` struct behind an `Rc<Cell<..>>` (the `Rules` in the set-up code above) and refreshes it after every change they read:

```rust
    fn sync_rules(&self) {
        let draw = self.deck.and_then(|d| self.cards.table.cards.deck(d)).map(|d| d.draw_pile());
        self.rules.set(Rules { mode: self.mode, stage: self.stage, hand: self.hand, draw });
    }
```

`CardSelectionMode::Multiple` lets several cards be selected at once; a click on a card selects it, and `card.selected` says so.

**Inspecting a card** - right click, or press and hold on a touch screen - raises `TableEvent::InspectRequested(card)`. CardsAndDiceDemo keeps the card's face key, disables the table's input, and draws the artwork large over a dark veil with `cards.draw_artwork(..)`, which draws any key - an inspector, a gallery. From `game.rs`:

```rust
        if let Some(key) = self.inspect.clone() {
            hud.rectangle(CX, HEIGHT / 2.0, WIDTH, HEIGHT, Color::from_rgba(3, 11, 18, 235), RectangleOptions::default());
            self.cards.draw_artwork(engine, &mut hud, &key, Vector2::new(CX, 372.5), SizeF::new(520.0, 675.0), 0.0, 1.0, DrawImageFit::Contain);
            hud.text(&key, CX, 736.0, &font, 17.0, GOLD, TextOptions::default());
            hud.text("Click anywhere to return", CX, 772.0, &font, 16.0, CREAM, TextOptions::default());
        }
```

When the inspector's box needs more pixels than the texture has, the texture is drawn again larger, in steps of 1.5. The game's own buttons - SHUFFLE & DEAL, ROLL, BANK - are hit regions it draws in its HUD and hit-tests itself, as the [GameEngine](GameEngine.md#keyboard-pointer-and-touch) page shows; the table takes its own mouse and touch input inside `cards.update`. The card samples are pointer and touch only; keyboard or gamepad control of a table is the game's to build.

### Dice and rolling

`Die::traditional()` is a six-sided die with pip faces; `Die::new(sides)?` a die with numbered faces and any number of sides; `Die::d6()`, `Die::percentile_tens()` and `Die::percentile_units()` the rest; `with_faces` gives faces of your own. Each is placed with `table.add_die(die, center, Some(size))`. CardsAndDiceDemo switches between five six-sided dice with pips, a polyhedral set, five seven-sided dice and a percentile pair. From `game.rs`:

```rust
            DICE => {
                let sets: [&[u32]; 4] = [&[6, 6, 6, 6, 6], &[4, 6, 8, 12, 20], &[7, 7, 7, 7, 7], &[10, 10]];
                let sides = sets[self.dice_set];
                for (i, &n) in sides.iter().enumerate() {
                    let die = if self.dice_set == 3 {
                        if i == 0 {
                            Die::percentile_tens()
                        } else {
                            Die::percentile_units()
                        }
                    } else if self.dice_set == 0 {
                        Die::traditional()
                    } else {
                        Die::new(n).map_err(e)?
                    };
                    self.cards.table.add_die(die, Vector2::new(250.0 + i as f32 * 185.0, 380.0), Some(115.0)).map_err(e)?;
                }
                self.layout_dice();
                self.message = "Roll, click dice to HOLD, then reroll once or bank the total.".to_string();
                let keys = self.dice_keys();
                self.prepare_keys(keys);
                return Ok(());
            }
```

`table.roll()` rolls every die that is not held - decided at once from the table's generator, animated afterwards. A click on a die holds it (`die.held`), so ROLL, HOLD, REROLL is the game's own stage plus two calls:

```rust
        if self.mode == DICE {
            self.cards.table.roll();
            if self.stage == 1 {
                self.stage = 2;
                self.message = "Dice settling…".to_string();
            } else {
                self.stage = 1;
                self.message = "Click dice to HOLD. Reroll once, or bank this roll.".to_string();
            }
            self.sync_rules();
            return;
        }
```

**Dice the rules decided.** When a rules engine of the game's own rolls the dice (seeded and tested), the table should tumble its dice and land on exactly those faces. `table.roll_to(&results)` takes `(die, face_index)` pairs - a roll decided elsewhere, so the table draws no random number. From GoddessTempleDiscovery's [`frontend/crates/goddesstemplediscovery-game/src/session.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/GoddessTempleDiscovery/frontend/crates/goddesstemplediscovery-game/src/session.rs):

```rust
    fn roll_to(&mut self, table: &mut CardsAndDiceTable, values: &[i32], only: Option<usize>) {
        let count = values.len().min(self.dice.len());
        self.dice_in_play = count;
        self.place_dice(table, count);
        let mut results = Vec::new();
        for (i, value) in values.iter().enumerate().take(count) {
            if only.is_none_or(|o| o == i) {
                if let Some(face) = table.die(self.dice[i]).and_then(|d| d.die.face_index_of_value(*value)) {
                    results.push((self.dice[i], face));
                }
            }
        }
        let _ = table.roll_to(&results);
        for d in &self.dice {
            if let Some(die) = table.die_mut(*d) {
                die.die.held = false;
            }
        }
    }
```

And its host test proves the table's dice show the rules' values after a roll - with no browser:

```rust
    #[test]
    fn the_table_dice_show_the_engine_values_after_a_roll() {
        let (mut session, mut table) = started(31);

        session.apply(&table, GameAction::Roll).unwrap();
        session.settle(&mut table, 600.0);

        let values = session.engine().state().dice().to_vec();
        assert_eq!(session.dice_in_play(), values.len());
        for (i, v) in values.iter().enumerate() {
            assert_eq!(table.die(session.dice()[i]).unwrap().die.result().unwrap().value, *v);
        }
    }
```

`die.result()` gives the face a die landed on; `catalog::die_shape_key(sides)` names the artwork a die of that many sides needs, and `table.artwork_keys_for_cards` and the game's own key list together give everything a table shows.

### Rules engines and queued table steps

A turn-based game's rules engine decides everything at once and reports events; the table then shows them one after another - a flip, then the card going to the hand, then a refill - each waiting for the last. GoddessTempleDiscovery's session owns the rules engine, hands each action to it, and translates the events into named steps on a presentation queue, with hold times scaled by the animation speed (zero with reduced motion). From `session.rs`:

```rust
    /// Applies one action to the engine and queues the table animation of every event it raised.
    pub fn apply(&mut self, table: &CardsAndDiceTable, action: GameAction) -> Result<ApplyResult, IllegalAction> {
        let result = self.engine.apply(action)?;
        self.engine.clear_events();
        self.translate(table, &result.events);
        Ok(result)
    }

    pub fn update_queue(&mut self, table: &mut CardsAndDiceTable, seconds: f64) {
        self.table_events.extend(table.take_events());
        self.queue.tick(seconds.max(0.0));
        for _ in 0..STEPS_PER_UPDATE {
            let busy = table.is_animating();
            match self.queue.next_ready(busy) {
                Some(step) => self.begin(table, step),
                None => break,
            }
            self.table_events.extend(table.take_events());
        }
    }
```

Notice that `update_queue` is called after the table's own update, once a frame, and drains the table's events every time - the event hold again. The session never decides a rule: actions go to the engine, and only the events that come back move cards. Computer players act only when the table is idle and no page covers it. The recipes - decks whose cards carry the rules card as data, paced computer turns, a whole game played through the game driver and the card table in a host test - are in [BLUEPRINTS-CardsAndDice.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-CardsAndDice.md) and [BLUEPRINTS-GameRulesCratesAndState.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-GameRulesCratesAndState.md).

### Animation, reduced motion and speed

The table's switches are plain fields and setters: `sound_enabled`, `reduced_motion`, and `animation_speed()` / `set_animation_speed(x)`. CardsAndDiceDemo's footer buttons toggle and cycle them, and their labels read them back. From `game.rs`:

```rust
            "sound" => self.cards.table.sound_enabled = !self.cards.table.sound_enabled,
            "motion" => self.cards.table.reduced_motion = !self.cards.table.reduced_motion,
            "speed" => {
                let s = self.cards.table.animation_speed();
                let next = if s == 1.0 { 2.0 } else if s == 2.0 { 0.5 } else { 1.0 };
                let _ = self.cards.table.set_animation_speed(next);
            }
```

```rust
        hud.rectangle(CX, 777.0, WIDTH, 46.0, BAR, RectangleOptions::default());
        let t = &self.cards.table;
        Self::button(&mut hud, "sound", if t.sound_enabled { "SOUND ON" } else { "SOUND OFF" }, 42.0, 758.0 - 4.0, 155.0, false);
        Self::button(&mut hud, "motion", if t.reduced_motion { "MOTION OFF" } else { "MOTION ON" }, 213.0, 758.0 - 4.0, 165.0, false);
        Self::button(&mut hud, "speed", &format!("SPEED {}×", t.animation_speed()), 394.0, 758.0 - 4.0, 155.0, false);
        Self::button(&mut hud, "reset", "RESET TABLE", 1060.0, 758.0 - 4.0, 175.0, false);
```

Speed changes a deal's length, but the shuffle keeps its length at every speed so that it stays with its sound; reduced motion skips the wait for the riffle. None of the switches changes an outcome: the cards and the dice are decided by the calls alone.

**Resetting** a table - RESET TABLE, a new round, another table - is `cancel_preparation` for any texture preparation still running, `table.clear()`, `set_input_enabled(true)`, and a fresh `SeededRandom` assigned to `table.random`, seeded from the round and the table's settings so the same set-up replays the same cards and dice. From `game.rs`:

```rust
        self.cards.table.clear();
        self.cards.table.set_input_enabled(true);
        // The table's own generator starts again from the round and the table's settings, so that a table set up
        // again plays the same dice as before (the walkthrough's replay check).
        self.cards.table.random = SeededRandom::new(9000 + self.round as u64 * 31 + self.mode as u64 * 7 + self.dice_set as u64);
```

### Textures and preparing a deck

Each artwork is drawn **once** into a texture at the size the table needs, handed to the engine as a render target and drawn as a sprite from then on. A document with no stated size is drawn through its natural source, so the whole symbol lands in the texture. The cache (`cards.cache()`) keeps the textures within `TexturePolicy`'s budget - 256 MiB by default; the texture unused for longest goes first, and never one shown in the frame - and the policy can change at any time through `AttachOptions::policy` or `cards.set_policy(engine, policy)` (a lower budget evicts at once). Drawing is spread over frames: at most `draws_per_frame` waiting textures each frame, with the placeholder color until then.

**Fetch only what a table shows, then draw its textures before the action.** A deck dealt before its textures exist shows placeholders. `table.artwork_keys_for_cards(&cards)` gives a deck's faces and backs; the page loads the keys the store lacks; then `cards.prepare(keys)` draws them over the next frames and returns a `PreparationId`. From CardsAndDiceDemo's `game.rs`:

```rust
    fn prepare_deck(&mut self, deck: DeckId) {
        let cards: Vec<CardId> = self.cards.table.cards.deck(deck).map(|d| d.cards().to_vec()).unwrap_or_default();
        let keys = self.cards.table.artwork_keys_for_cards(&cards);
        self.prepare_keys(keys);
    }
```

```rust
        // The documents the table waits for, then its textures, then the action asked for meanwhile.
        if let Some(keys) = &self.pending_keys {
            if keys.iter().all(|k| self.cards.artwork.contains(k)) {
                let keys = self.pending_keys.take().unwrap_or_default();
                self.timing.documents_at = Some(web::now_ms());
                self.preparation = Some(self.cards.prepare(keys.iter().map(String::as_str)));
            } else if let Some(k) = keys.iter().find(|k| self.cards.artwork.failure(k).is_some()) {
                self.message = format!("Card artwork could not be loaded ({}). Choose another table or reset it.", self.cards.artwork.failure(k).unwrap_or_default());
            }
        }
```

Loading is async and belongs to the page - `CardsArtwork::load` must not be called from inside a `Game` callback, where the host is busy - so the game hands its wishes to the page through a small shared queue, and the page's loop loads each request in parts:

```rust
/// Documents the game wants the page to fetch (each request a list of catalog keys).
#[derive(Clone, Default)]
pub struct Loads(Rc<RefCell<VecDeque<Vec<String>>>>);

impl Loads {
    /// Asks for keys.
    pub fn ask(&self, keys: Vec<String>) {
        if !keys.is_empty() {
            self.0.borrow_mut().push_back(keys);
        }
    }

    /// The next request.
    pub fn take(&self) -> Option<Vec<String>> {
        self.0.borrow_mut().pop_front()
    }
}
```

```rust
/// Fetches the documents the game asks for, four at a time.
async fn serve_loads(page: Page) {
    loop {
        while let Some(keys) = page.loads.take() {
            let chunk = keys.len().div_ceil(4).max(1);
            for part in keys.chunks(chunk) {
                let (artwork, part, mut status) = (page.artwork.clone(), part.to_vec(), page.status);
                spawn(async move {
                    if let Err(e) = artwork.load(&part, files::bytes).await {
                        status.set(format!("Error: {e}"));
                    }
                });
            }
        }
        web::sleep_ms(16.0).await;
    }
}
```

`cards.preparation(id)` reports `total`, `completed`, `error`, `progress()` and `is_complete()`; start the deal when it is complete and show the progress meanwhile. CardsAndDiceDemo counts in two halves - documents in the store, then the preparation's own progress - and draws a bar into its HUD while an action waits:

```rust
    /// The preparation's progress (0 to 1), or None when there is nothing to wait for.
    pub fn preparing(&self) -> Option<f64> {
        if let Some(keys) = &self.pending_keys {
            let loaded = keys.iter().filter(|k| self.cards.artwork.contains(k)).count();
            return Some(0.5 * loaded as f64 / keys.len().max(1) as f64);
        }
        let p = self.cards.preparation(self.preparation?)?;
        (!p.is_complete()).then(|| 0.5 + 0.5 * p.progress())
    }
```

Every key of a preparation is protected from eviction while it runs and for `TexturePolicy::preparation_grace_frames` frames after it completes, so a deck prepared on another screen is there when its table opens - within that grace period. The playing-card decks and the dice cost little; the tarot's documents are large - nearly all of the artwork's bytes - so start them only when that table is chosen, and show the preparation's progress. Raise `draws_per_frame` to prepare faster at the cost of longer frames, or lower it to keep the frame rate. A game that shows several large decks at once may need a larger `TexturePolicy::budget_bytes`. A document read again under the same key replaces the old one, and the attached table lets go of the old texture at its next draw; after a lost GPU device is replaced, every texture is drawn again on the new device.

### Composed cards

The **card composer** writes text onto a card as **letter outlines** - pure shapes in one `<path>`, no `<text>` element - with word wrap and left, center or right alignment inside a box. What is drawn is what was measured: the box is laid out once as a paragraph over the game's font, and each glyph's outline is written at exactly that place. The game gives the font (its `.ttf` or `.otf` bytes) and the text; no font is bundled and no system font is used. An application may supply its own fonts - that is the intended way - carrying each with its license file and crediting it in its own notices.

The card is 250 x 400 user units: a framed rounded rectangle in the background color with the accent's outline, the **title** (up to two lines, shrunk to fit down to `TITLE_MIN_SIZE`), the **symbol**'s document nested in `SYMBOL_BOX` with every fill and stroke but "none" in the accent color, the **value** (one line), and the **description** (wrapped, set by `description_align`, shrunk to fit down to `DESCRIPTION_MIN_SIZE` by default, or cut with `TextOverflow::Cut`). Colors are CSS hex (`#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`); the text never enters the SVG as markup, so nothing needs escaping.

CardsAndDiceDemo composes its ELEMENTS cards - fire and water in the main deck, earth and air in a second - at page start, with a bundled symbol fetched by catalog key and a description set left, centered and right. From [`frontend/src/elements.rs`](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/samples/CardsAndDiceDemo/frontend/src/elements.rs):

```rust
pub const ELEMENTS: [(&str, &str, CardTextAlign, &str); 4] = [
    ("fire", "#f29b75", CardTextAlign::Left, "Fire warms the hand that holds it and burns the hand that grips it too tightly."),
    ("water", "#80c6dd", CardTextAlign::Center, "Water finds its way around every stone: patient, quiet and certain of the sea."),
    ("earth", "#a2c586", CardTextAlign::Right, "Earth keeps what is planted in it and gives it back a hundredfold in its season."),
    ("air", "#ddccf2", CardTextAlign::Center, "Air carries the seed, the song and the storm, and asks nothing of any of them."),
];
```

```rust
pub fn key(element: &str, value: i64) -> String {
    format!("custom/{element}-{value}")
}

/// The catalog key of an element's bundled symbol.
pub fn symbol_key(element: &str) -> String {
    format!("symbols/original/{element}.svg")
}
```

```rust
pub fn compose_all(font: &WebCardFont, symbols: &[(String, String)], artwork: &CardsArtwork) -> Result<Vec<ComposedSummary>, String> {
    let composer = CardComposer::new(font);
    let (left, top, width, height) = CardComposer::DESCRIPTION_BOX;
    let mut out = Vec::new();
    for (element, accent, align, description) in ELEMENTS {
        let symbol = symbols.iter().find(|(e, _)| e == element).map(|(_, s)| s.clone()).ok_or_else(|| format!("no symbol for {element}"))?;
        for value in 1..=6 {
            let mut face = CardFace::new(&element.to_uppercase(), Some(value));
            face.symbol_svg = Some(symbol.clone());
            face.description = description.to_string();
            face.accent = accent.to_string();
            face.description_align = align;
            let card = composer.compose(&face).map_err(|e| format!("{element} {value}: {e}"))?;
            let key = key(element, value);
            artwork.add_svg(&key, card.svg.as_bytes()).map_err(|e| format!("{key}: {e}"))?;
```

The page reads the font once - `WebCardFont::from_bytes(ROBOTO.to_vec())` in the sample, a font compiled into its frontend - and calls `compose_all` before the game sees the catalog, because a table is set up only after that. From then on a composed card is artwork like any other: a `CardDefinition` names it as a face.

`compose` returns a `ComposedCard { svg, title, value, description, missing }`; each text part reports its layout (lines, every glyph's position, height, `fits`, `truncated`), the size it was written at after shrinking, whether it was cut, and the characters the font lacks. **A character the font lacks** is drawn as the font's missing-glyph box and reported in `ComposedCard::missing` - choose a font that covers the game's text. By default the description **shrinks**; read `card.description.size`, or choose `TextOverflow::Cut` and read `card.description_cut()`. Text in a language written without spaces needs `CardFace::break_anywhere`; there is no hyphenation, no full justification and no reordering of mixed-direction text.

**Text on artwork of your own**: `compose_text_svg(&font, text, &CardTextBox { left, top, width, height: Some(h), size, align, max_lines, overflow, break_anywhere, fill: "#3a2a10".into() })` returns a `TextSvg`; put its `element` inside your own `<svg>` document (same user units) and `add_svg` it. `CardTextBox::new(left, top, width, size)` gives a centered box with no limit, cut when too long, in black. GoddessTempleDiscovery follows the same principle with a composer of its own in its game crate: every letter of its card faces is a vector path from its fonts' outlines, including each card's cuneiform line, set in a font the sample supplies itself.

**Host tests of a game's cards** need no font file: `compose::FixedAdvanceCardFont` (a 1000-unit em, every character 600 units wide, a space 250, box outlines) implements the same `CardFont` seam - layout, fit, outline and units per em - so card composition is tested with `cargo test`. A font of the game's own may implement the seam too.

### Saving a table

There is no save or load in the package, and nothing in the way: everything is readable and settable. The world, the areas (`set_next_area_id` before each `add_area` gives saved ids back), the dice (`set_next_die_id`), the card visuals (`card_visual_mut`), the generators (`state` / `set_state`), the queue of steps (`queued_steps` / `set_queued_steps`, deals included), the card in flight (`in_flight` / `set_in_flight`), the running wait (`step_wait` / `set_step_wait`), the deals (`deal_sequences` / `set_deal_sequences`), the busy flag, the hold and the drag all have a getter and a setter. A save taken mid-deal and mid-roll restores and runs on identically - a host test of the crate does exactly that. Where the save lives - local storage, or a backend API of the application's own - is the game's choice, as on the [GameEngine](GameEngine.md#saving-a-running-game) page.

### The catalog in .NET

The backend's own code reads the same `catalog.json` through `AssetCatalog`: `AssetCatalog.All` (every entry, by key), `Find(key)`, `Search(text)` (key or name contains it, ignoring case), `Open(key)` (a read-only, seekable stream over the embedded file) and `ReadSvg(key)`. Each `AssetEntry` has `Key`, `Name`, `Category`, `Source`, `License`, `Sha256` (of the shipped bytes) and `SourceSha256` (of the original). `CardsAndDiceFileSource` has a public constructor with no parameters - the first instance in a process reads every embedded file once for the ETags, later ones share that - and is thread-safe: one instance serves every request.

### The artwork and its licenses

The bundled artwork keeps the license of each set, and `catalog.json` - served with the art - names it per file: **CC0-1.0**, **Public-Domain** (the tarot, the Star of Ishtar) and **MIT**. The entries labeled MIT are the project's own artwork - the simple playing cards and jokers, the card-back frames, the dice and die faces, the value glyphs and original symbols - and that license's text travels with them as `LICENSE-CardsAndDiceOriginalArtwork.txt`, at the package root and served by the file source beside the catalog. The outside artwork is credited in the package's THIRD-PARTY-NOTICES.txt, and the license files of the outside art packs are served under `Provenance/`. CardsAndDiceDemo's GALLERY table browses every SVG of the catalog page by page and opens one large.

## Pitfalls

- **Not draining `table.take_events()` every update.** The queue of steps holds after each dealt card, marker or queued roll until the events are taken, so the deal stops after its first card. Drain them every frame, or set `hold_steps_until_events_taken = false` for a game that only watches.
- **Referencing the package from the backend only.** The crate archive is copied beside the program that references it; reference it from the build program too.
- **Putting the `[assembly: WireFileSource(...)]` line in the build program or a library.** It belongs on the backend assembly, the one the request marker is on; elsewhere nothing is served and no module is generated.
- **Asking for a file by a name of another case, or with a leading `/` or the `cardsdice/` resource prefix.** Names are the catalog keys exactly; a wrong name answers 404.
- **Passing the type's name to `ExcludedFileSources`.** It takes the source's name, `"cards-and-dice"`.
- **Forgetting the store's GPU layer.** Without `artwork.gpu_layer()` in the canvas's `under` list every card shows the placeholder.
- **Preparing keys whose documents are not loaded.** The preparation fails with "not loaded"; load first, then prepare.
- **Calling `cards.update` only from `on_frame`.** While paused the drag is not canceled and the sounds asked for wait; call it from `on_paused_frame` too.
- **Calling `update` from `on_fixed_update`.** The table's time is per frame; call it once per frame.
- **Labels without a font.** Set `table.label_font` to a font key the game added with `host.fonts().add_font`; without it the dice labels are not drawn.
- **Calling `CardsArtwork::load` from inside a `Game` callback.** It is async and belongs to the page; hand the game's wishes to the page through a shared queue.
- **Drawing into an artwork texture's render target with `begin_target`.** It is the texture the store drew; draw it with `image_target` only.
- **Ending a drag of your own on `ButtonReleased` only**, in a game that drives a table without `PointerFeed`. A canceled button arrives as `ButtonCancelled`; call `cancel_drag()` on it.
- **Composing cards before you have a font.** The composer needs the game's font bytes; there is no default font.
- **Ignoring `ComposedCard::missing`.** Missing characters are drawn as the font's missing-glyph box.
- **Text in a language written without spaces with `break_anywhere` off.** The text becomes one long word broken inside itself and is reported as cut.
- **Expecting the description to keep its size.** By default it shrinks; read `card.description.size`, or choose `TextOverflow::Cut`.
- **Sharing a seed with another program to get the same cards.** Share the decided orders and faces as data - `shuffle_to_order`, `roll_to` - instead.
- **Forgetting to refresh the selection and drag rules' shared facts** after a set-up, deal, roll or bank. The closures then act on stale facts.

## Related

- [GameEngine](GameEngine.md) - the engine the table is attached to: hosting, the loop, the start action, input, drawing, sound, saves and testing
- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - choosing among the add-ins and combining them
- [07 - Files, downloads and generated documents](../07-files-downloads-and-generated-documents.md) - file sources like the one that serves the artwork, and PDF files the backend builds
- [12 - Testing your web application](../12-testing-your-web-application.md) - native Rust tests of a game's rules and in-page self-tests
- [14 - Building, shrinking and deploying](../14-building-shrinking-and-deploying.md) - release builds, shrinking and size budgets
- [WebGpu](WebGpu.md) and [Audio](Audio.md) - the GPU canvas the table draws on and the audio engine behind its sounds
- [CodeBrix.WebPlatform.GameEngine](../../libraries/CodeBrix.WebPlatform.GameEngine.md) - the library page for the engine and its CardsAndDice package
- [PlayTest](../playtest/README.md) - browser tests of a web application, written in C#
- [CodeBrix.PdfDocuments](../../libraries/CodeBrix.PdfDocuments.md) - the PDF library GoddessTempleDiscovery's backend prints its Field Journal with
- [CardsAndDiceDemo](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/CardsAndDiceDemo) - "The Fortune Table": seven tables - traditional, minimal and tarot cards, composed element cards, dice, a gallery of every artwork, a dealer table with three players and a free board - and an unattended walkthrough that checks deals, flips, rolls, inspection, reduced motion and seeded replay
- [GoddessTempleDiscovery](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/tree/main/samples/GoddessTempleDiscovery) - a turn-based cards-and-dice board game at Eanna, the precinct of Holy Inanna: a rules engine whose events become queued table steps, dice rolled to the rules' values, card faces composed with text as vector outlines, panes over the canvas, and a Field Journal PDF

## Documentation and source

| Document | Where |
| --- | --- |
| Complete API guide for the add-in (ships inside the package too) | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/src/CodeBrix.WebPlatform.GameEngine.CardsAndDice/AGENT-README.txt) |
| The engine's guide | [AGENT-README.txt](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/AGENT-README.txt) |
| Every CardsAndDice recipe, with code and the sample file it came from | [BLUEPRINTS-CardsAndDice.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-CardsAndDice.md) |
| Every blueprint of the repository | [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/BLUEPRINTS-Index.md) |
| Every frontend piece, compiled for WebAssembly by the package's tests | [frontend-main.rs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/tests/CodeBrix.WebPlatform.GameEngine.CardsAndDice.Tests/Materialize/frontend-main.rs) |
| The file source and the catalog, tested | [CardsAndDiceFileSourceTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/tests/CodeBrix.WebPlatform.GameEngine.CardsAndDice.Assets.Tests/CardsAndDiceFileSourceTests.cs), [AssetCatalogTests.cs](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine/blob/main/tests/CodeBrix.WebPlatform.GameEngine.CardsAndDice.Assets.Tests/AssetCatalogTests.cs) |
| Package | [`CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever`](https://www.nuget.org/packages/CodeBrix.WebPlatform.GameEngine.CardsAndDice.ApacheLicenseForever) |

The crate's rustdoc is the full reference. The package is Apache-2.0; the bundled artwork keeps the license of each set, as above. For the provenance and licensing of open source code included in this library, see THIRD-PARTY-NOTICES.txt in the repository.

---

**Where to go next**

- [GameEngine](GameEngine.md) - the engine underneath: the loop, input, drawing, sound, saves and testing
- [15 - Graphics, animation, games, sound and charts](../15-graphics-animation-games-sound-and-charts.md) - the chapter that combines the add-ins
- [The repository on GitHub](https://github.com/ellisnet/CodeBrix.WebPlatform.GameEngine) - source, tests, samples and the blueprint files
