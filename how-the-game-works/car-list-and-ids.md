> Source: "Car List and IDs", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/how-the-game-works/car-list-and-ids (updated 2026-12-15)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Car List and IDs

**In plain words:** the game has one master list of every car it knows. Each car gets a row with a short **id**, a bit like a gamertag: the Hunter Cavalry is `PUSMC01`. If a car isn't on this list, the game doesn't know it exists.

> Burnout Paradise © Electronic Arts / Criterion Games. Pictures on this page are shown for documentation.

## One car, many rows

![Six versions of the Cavalry: three finishes, gold, the Oval Champ 69 and the PCPD car, each with its own id](https://lazuli-interactive.github.io/screenshots/works-car-list-rows.webp)

*One car, six rows. Each has its own id, its own paint and its own files.*

Every **finish** (paint style) is a whole extra row with a whole extra set of files. That's why a game with 139 cars and bikes to pick from has **496 rows**:

| Rows | How many |
|---|:---:|
| Cars of their own | 113 |
| Versions of another car: finishes, reward cars, police cars and so on | 383 |
| **Total** | **496** |

42 of those rows are traffic, trailers included.

- A finish **points at its main car**, so the Junkyard shows it as a paint choice instead of a new car.
- Some versions are cars in their own right. The **Oval Champ 69** is built from the Cavalry, but has its own name and place in the Junkyard.

## What the list knows about a car

| What | Example: the Cavalry |
|---|---|
| **Id** | `PUSMC01` |
| **Name and maker** | Cavalry, by Hunter |
| **Main car** | None, it *is* the main car |
| **Wheels** | A 5-spoke |
| **Starting colour** | A gloss blue from the [paint chart](https://lazuli-interactive.github.io/how-the-game-works/the-junkyard-and-menu#every-colour-in-the-game) |
| **Junkyard group** | Paradise Cars |
| **Stats and boost type** | What you see in the Junkyard |
| **Engine sound** | An engine and an exhaust noise |

How it drives isn't here. That's in the car's [own files](https://lazuli-interactive.github.io/how-the-game-works/car-files#what-a-car-is-made-of).

## How to read an id

Criterion's ids are shorthand, and some pieces are easy to spot. The files call the Cavalry "US Muscle 01", so:

| Car | Id | How we read it |
|---|---|---|
| ![Cavalry](https://lazuli-interactive.github.io/screenshots/cars/PUSMC01.webp) | `PUSMC01` | **US** **M**uscle **C**ar 01 |
| ![PCPD Cavalry](https://lazuli-interactive.github.io/screenshots/cars/PCCMC01.webp) | `PCCMC01` | The same **MC01**, for the police. Cops and Robbers ids start with `PCC` |
| ![Tempesta](https://lazuli-interactive.github.io/screenshots/cars/PEUSC02.webp) | `PEUSC02` | `PEU` cars are the European ones |
| ![Toy car](https://lazuli-interactive.github.io/screenshots/cars/PSDBC01.webp) | `PSDBC01` | `PSD` starts most of the toy cars |

Ids starting `PBT` are mostly from the cut [Beat the Team](https://lazuli-interactive.github.io/game-history/unused-cars#beat-the-team) pack, and traffic starts with `TUS`, `TEU` or `TASS`. The game never explains its ids, so this is our own reading. **[Likely]**

## How many cars fit?

| Limit | Number |
|---|---|
| Cars on the list, the game's own included | **1024**, so about **528** mod cars |
| Cars in one Mod Cars list | about **190** |
| Mod Cars lists | about **200** |
| Space in your save | Mod cars use **none** |

1024 is the game's own limit, not something we've filled. We've tested about 530 cars in total (the game's 496 and some mod cars), and the Manager warns you past 700 in total.

## Rules for new cars

- Up to **12 characters**: capital letters, numbers and `_`.
- **Never use an id the game already has.** That *replaces* the car instead of adding one.
- A copied car's id must be **as long as** the id it was copied from.
- **Leave the cut cars' ids alone**, in case those cars are ever found. The Manager refuses these 18: `PCCSVK01`, `PCCRWT01`, `BTC03`, `PDCT01`, `PDTR01`, `PDRR01`, `PDSSR01`, `PDD01`, `PUSCVFA`, `PUSRNFA`, `PBTCGT01`, `PBTHH01`, `PBTCFB01`, `PBTJP01`, `PBTKS01`, `PBTWRT01`, `PBTTHO01`, `PBTNI01`. What they were: [Unused and Cut Cars](https://lazuli-interactive.github.io/game-history/unused-cars#every-cut-id).

> 💡 **The Manager checks these for you** when you press **Copy a car**. See [Add or Make a Car Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/add-or-make-a-car-pack).

## For modders

### What's in a row

Each row is `0x108` bytes:

| Offset | Field |
|---|---|
| `+0x00` | Car id |
| `+0x08` | Main car it belongs to (the parent) |
| `+0x10` | Wheel |
| `+0x30` | Name |
| `+0x70` | Manufacturer |
| `+0x94` | Flags: `1` = can be picked; `0x1000` and up = which update it came from |
| `+0xA0` | Handling number, which leads to the car's data in its `_AT` file |
| `+0xF8` | Junkyard groups, one bit each |
| `+0xFD` | Finish type |
| `+0x102`, `+0x103` | Starting colour, and which paint type it's from |

To make a car show as a finish, use `FinishOf=<car id>` in [pack.ini](https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file).

### List numbers

| Number | Used for |
|---|---|
| 0–7 | The game's own groups |
| 8–13, 16–31 | Older Mod Cars lists |
| 14, 15 | The menu's own "Mod Cars" and "Back" rows |
| **32–255** | **Own lists.** Use one of these for a new pack |

The game only has room for 32 groups, so own lists live outside its car list, in `mods\mod-cars\<pack>.ini`. Two packs can't share a number.

### Ids our packs use

| Pack | Ids |
|---|---|
| **Sponsor Cars** | `PSPBEST`, `PSPBZ`, `PSPCIR`, `PSPGAS`, `PSPMETL`, `PSPMICR`, `PSPWAL`, `PSPPS3`, `PSPT`, `PSPTS`, `PSPYODO` |
| **Dev Cars** | `PBTEA1B`, `PBTEA1C`, `PBTHM0B`, `PBTHM0C`, and the cut cars' own ids for the Hippy Van, Oval Steel Racer, Tiger GT and Tempesta Dream |
| **The Chrome Car** | `PSPCHRO`, built from the Cavalry |
| **Traffic Cars** | Ids starting `TUS`, `TEU` and `TASS`, with trailers `TUSTR01` to `TUSTR06` |

### Why the sponsor cars used to crash

- **While driving:** their own handling files ask for data the PC game doesn't have. Each one now uses the handling of the car it was built from.
- **While joining online:** four of them reused the internal names of normal cars' materials, and the game mixed the two up. They now have names of their own.

If your own car crashes the game, check those two things first.

Sources: the game's own car list, and the community's [VEHICLES.xlsx](https://drive.google.com/file/d/19_5ZXKY3zBkhileGWTMg3pcm7l8ZsGtQ/view) to check it against.

## See also

- [Traffic](https://lazuli-interactive.github.io/how-the-game-works/traffic): every traffic vehicle, with pictures
- [Car List](https://lazuli-interactive.github.io/burnout-paradise-remastered/car-list): every car with its picture and stats
- [The Junkyard](https://lazuli-interactive.github.io/how-the-game-works/the-junkyard-and-menu)
- [The pack.ini File](https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file)
