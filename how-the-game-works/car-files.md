> Source: "The Game's Files", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/how-the-game-works/car-files (updated 2026-12-15)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# The Game's Files

**In plain words:** the whole game sits in one folder. Every car is a handful of small files, the city is cut into **428 squares**, and a few shared lists tie it all together. Mods work by adding to those files, or by plugging into the game while it runs.

> Burnout Paradise © Electronic Arts / Criterion Games. Pictures on this page are shown for documentation.

## What's in the folder

| Where | What it holds |
|---|---|
| `BurnoutPR.exe` | The game itself |
| `VEHICLES` | Every car and bike: **502** of them, counting paint finishes and traffic |
| `WHEELS` | **172** wheels, shared between the cars |
| `TRK_UNIT` files | Paradise City and Big Surf Island, cut into **428** squares |
| `WorldTex` files | The pictures painted on the city: walls, signs, adverts and roads |
| `SOUND` and `ENGINES` | Music, speech and effects, and the engine noises |
| `GUIAPT` | The menus, the map and the Junkyard pictures |
| `LANGUAGE` | Every word in the game, one set per language |
| `VIDEOS` | The intro and the logos |

## What a car is made of

![The Cavalry's looks, its crash skeleton and its wheel, with the name of each file](https://lazuli-interactive.github.io/screenshots/works-files-of-a-car.webp)

*The Hunter Cavalry, straight from its own files. Its id is PUSMC01.*

Each car has **three files** of its own, and borrows a wheel:

| File | What it does |
|---|---|
| `VEH_<id>_GR.BIN` | **The looks:** the 3D model and its paint. 10.3 MB for the Cavalry |
| `VEH_<id>_AT.BIN` | **The brain:** speed, grip, weight, and how it [bends in a crash](https://lazuli-interactive.github.io/how-the-game-works/crashes-and-dents). Only 13 KB |
| `VEH_<id>_CD.BIN` | **The name tag.** Under 1 KB |
| `WHE_<number>_GR.BNDL` | **The wheel.** Several cars can share one |

So nearly all of a car's size is its looks. Everything about how it *drives* fits in a tiny file.

### The paint

A car's paint job is **one flat picture**, wrapped around the model:

![The Oval Champ 69's flat paint picture next to the finished car](https://lazuli-interactive.github.io/screenshots/works-files-paint.webp)

*The Oval Champ 69: its paint picture on the left, and the same picture on the car.*

The flat picture only has the stripes, numbers and stickers. The **main colour** (red here) is filled in by the game, which is how a paint shop can change it without touching the stickers. The number plate is in the picture too, in the top corner.

### There's more under the bonnet

The models go further than you'd notice while racing. The Cavalry has an engine, a radiator, seats and exhausts, so there's something to see when the panels come off. [See it in pieces](https://lazuli-interactive.github.io/how-the-game-works/crashes-and-dents#a-car-in-pieces).

## What the cars share

| File | What it does |
|---|---|
| `VEHICLELIST.BUNDLE` | [The car list](https://lazuli-interactive.github.io/how-the-game-works/car-list-and-ids): every car the game knows, with its stats and group |
| `LANGUAGE` files | The names and descriptions you read in the Junkyard |
| `GUIAPT` picture sheets | The [Junkyard](https://lazuli-interactive.github.io/how-the-game-works/the-junkyard-and-menu) pictures, one set per car group |
| `WHEELLIST.BUNDLE` | The list of wheels |

Two mods that both replace one of these would wipe each other out. That's why Mod Cars doesn't swap them for its own: the installer **adds** each pack's cars to the files you already have.

## The city in 428 squares

![The map of Paradise City with every square outlined. One square downtown is yellow and the 24 around it are orange](https://lazuli-interactive.github.io/screenshots/works-city-squares.webp)

*Every square of the map. The yellow square's own list has the 24 orange ones on it.*

You can drive across Paradise City without a loading screen because it's cut into pieces. Each square has its own file, and a list of the squares that should be ready while you're in it. As you drive, the game loads new ones and lets old ones go.

- The squares aren't all the same size: **small downtown**, where there's a lot to draw, and **big out in the mountains and the sea**.
- On average a square has about **21** others on its list. The most is **71**.
- **Big Surf Island** is on the same map, just further along. That's why you can simply drive over the bridge.

## What this means for mods

- **The source code isn't public**, so mods either **change the game's files** (a new car) or **plug into the game while it runs** (a new menu).
- **Plug-in mods must be 32-bit**, because the game is. If a downloaded mod does nothing at all, check that first.
- **There's a memory limit.** A 32-bit game can only use about 4 GB, so lots of huge textures can crash it.
- **Keep the game closed** while you add or remove mods, and [back up first](https://lazuli-interactive.github.io/playing-with-mod-cars/install-mod-cars#back-up-your-save).

## For modders

- **The game:** C++, DirectX 11, 32-bit. Burnout Paradise was made by Criterion (2008); Remastered was ported by Stellar Entertainment (2018).
- **Bundles** (`.BNDL`, `.BUNDLE` and most `.BIN` files) are Criterion's own zip-like format, with many small resources in one file.
- **Handling** uses EA's AttribSys, the same system as [Need for Speed](https://lazuli-interactive.github.io/game-history/other-games-like-this-one).
- **Text keys** for a car: `CAR_<id>` is the name, `CAR_CAPS_<id>` the name in capitals, and `CAR_BLURB_<id>` the description.
- **Junkyard pictures** are PNG, **482 × 300**, see-through background, car seen from the front-left.
- **Pack zips must not contain** `VEHICLELIST`, `LANGUAGE` or `GUIAPT` files. The installer builds those on each PC. See [The pack.ini File](https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file).
- **The squares** are listed in `PVS.BNDL` (a zone list): 428 zones, each with 4 corners and its neighbours.
- **Screen effects** are in `POSTFX\PFXHOOKS.PFX`, 68 of them. "Crash" fades out over 4 seconds, which is why the dark filter can hang on after a wreck.
- **Engine sounds** come in two halves, engine and exhaust. A few belong to [cars that were cut](https://lazuli-interactive.github.io/game-history/unused-cars).

Sources: the game's own files, and [burnout.wiki](https://burnout.wiki) for how they're laid out.

## See also

- [Traffic](https://lazuli-interactive.github.io/how-the-game-works/traffic): what drives where.
- [Car List and IDs](https://lazuli-interactive.github.io/how-the-game-works/car-list-and-ids)
- [Crashes and Dents](https://lazuli-interactive.github.io/how-the-game-works/crashes-and-dents)
- [Add or Make a Car Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/add-or-make-a-car-pack)
