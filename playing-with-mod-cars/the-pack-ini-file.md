> Source: "The pack.ini File", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file (updated 2026-12-14)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# The pack.ini File

**In plain words:** every car pack has one plain text file called `pack.ini`: the pack's ID card. It says which cars to add, which Mod Cars list they go in, and what they're called. Packs never include the game's car list or language files; the installer builds those on each PC from `pack.ini`, so many packs can sit side by side.

> 💡 **Tip:** You rarely need to type it by hand. The Manager's **Copy a car** writes it for you, and **Edit pack.ini** on a pack's card changes it with checks. See [Mod Cars Manager App](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager).


## The smallest useful pack.ini

```
[Pack]
Name=My First Pack
List=16
Label=My First Cars

[Car MYPACK01]
Donor=PASBCCA2
Name=My First Car
```

One new car, "My First Car", in your own list "My First Cars", with the stats of the donor car `PASBCCA2`.

## What goes in the pack folder

| Item | What it is |
|---|---|
| `pack.ini` | The ID card, at the top of the pack folder |
| `VEHICLES\VEH_<ID>_GR.BIN`, `_AT.BIN`, `_CD.BIN` | The car's looks, handling and crashes, and id tag. All three for every `[Car]` (or already in the game) |
| `WHEELS\` | Only if your car brings new wheel files |
| `thumbs\<ID>.png` | The junkyard picture |
| `README.txt` | A note for players (optional) |

> ⚠️ **Warning:** `VEHICLES\` may only hold your own `[Car]` ids' three files. No sub-folders. `WHEELS\` must not contain `WHEELLIST.BUNDLE` or overwrite a different wheel already in the game. Car files must be real game files under 64 MB; at most 1000 files in `VEHICLES` plus `WHEELS`.

## How the file is read

```
[Section name]
Key=Value
```

- A line starting with `;` or `#` is a comment.
- **A space followed by `#` or `;` starts a comment, even mid-text.** `Ranked #1 in Paradise` becomes `Ranked`. Avoid `#` and `;` in your text.
- Spaces around keys and values are trimmed. Key names ignore capitals, but write `[Car ID]` and `[Existing ID]` exactly like that.
- Type car ids in **CAPITALS** (A–Z, 0–9, `_`).
- Quotes aren't needed; if you type them, they stay in the text. One line per value.
- Save as UTF-8 or plain text. No hidden control characters.
- Each key and each section only once (the Manager blocks repeats).

**Limits:** file 1 MB, lines 1000 characters, 256 sections, 1024 settings, names 63 characters, values 511.

## The [Pack] section

| Key | Needed? | What it does |
|---|---|---|
| `Name=` | Yes | The pack's name, up to 100 characters: letters, numbers, spaces, `.` `_` `-` only. Also names the list file `mods\mod-cars\<Name>.ini`. Don't rename an installed pack |
| `List=` | Yes | Which Mod Cars list the cars go in (table below) |
| `Label=` | Own list | The list's name in the menu, up to 63 characters |
| `Icons=` | Own list | Picture sheet: `paradise`, `bike`, `toy`, `legendary`, `boost`, `cop` or `island`. Default and recommended: `boost` |
| `Order=` | Own list | Position in the menu, default 50 (built-in lists use 10–14) |

| List | What it is |
|---|---|
| 10, 11, 12 | Sponsor Cars, Dev Cars, Traffic Cars (built in) |
| 8, 9, 13, 16–31, 64–255 | **Your own list** (needs `Label=`). 8 and 9 without a `Label=` keep the old names "Legacy Cars" and "Toy Mod Cars" |
| 14, 15 | Reserved by the menu |

Two packs can't share a list number. Mod Cars keeps every list itself, so `List=N` is installed as own list 32+N; you don't need to do anything about that.

## The [Car ID] section: a new car

For a car that brings its own files, like `[Car REVRAC01]`.

**Choosing the id:** up to 12 characters (the game uses 8), starting with your pack's initials. **Never a stock id** (that would replace the stock car), unless it equals its own `Donor=` to update a hidden stock car in place, like Dev Cars. Never one of the 18 reserved cut-car ids, or an id another pack installed.

| Key | Needed? | Max | What it does |
|---|---|---|---|
| `Donor=` | Yes | | A car in the game. Your car copies its whole entry: boost type, stat bars, engine sound, wheels, maker |
| `Name=` | Yes | 63 | The junkyard name (an ALL-CAPS copy is made for you) |
| `Manufacturer=` | No | 31 | The small text above the name. Default: the donor's |
| `Blurb=` | No | 511 | The junkyard description |
| `Thumbnail=` | No | | Picture path like `thumbs\REVRAC01.png`, or `game` (below) |
| `Wheel=` | No | 31 | A wheel name from the game's wheel list. Default: the donor's |
| `FinishOf=` | No | | Makes this car a **finish** of another car (below) |

Names and blurbs go into all 14 language files, the same text in each.

> ⚠️ **Warning:** Online, Protection shows other players the **donor** car. Pick a donor that looks and drives like yours.

**`FinishOf=<car id>`** makes your car a colour finish you pick inside the main car's finish choice, like the game's Finish 2 and 3. The main car must be another car in the game (it may come later in the same pack) and not a finish itself. A finish has no picture of its own. Dev Cars uses this for its four rescued cars.

```
[Car PDLCCVL2]
Donor=PDLCCVL2
Name=Hippy Van (Finish 2)
FinishOf=PDLCCVFA
```

**The picture:** PNG, **482 × 300**, transparent, front-left view, up to 16 MB (other sizes get stretched). Without one, the car shows a red "missing" square but still works. **`Thumbnail=game`** takes the car's own picture from the player's game, so your pack carries no EA art; it's refused if the game has no picture of that car. To change a picture later, undo the install and install again.

## The [Existing ID] section: a car already in the game

Moves a car the game already has (like a hidden traffic car) into your list and makes it pickable. No car files needed; stock ids are fine here. `Name=`, `Blurb=` and `Thumbnail=` are optional.

## Limits across all packs

| Limit | Number |
|---|---|
| Cars in one pack | 256 |
| Cars in one list | 190 (a list needs at least 1) |
| Mod cars in total | about 528 (the game holds 1024 cars, 496 are its own). The Manager warns you past 700 in total |
| Lists in the menu | about 200 |

Every car in a Mod Cars list is owned automatically and uses no save slot.

## Examples

**Your own list with a new car and a moved traffic car:**

```
[Pack]
Name=Burnout Revenge Cars
List=16
Label=Burnout Revenge Cars
Icons=boost
Order=50

[Car REVRAC01]
Donor=PUSRI01
Name=Revenge Racer
Manufacturer=Krieger
Blurb=A fast road car from another Burnout.
Thumbnail=thumbs\REVRAC01.png
Wheel=8spoke_09_20_650

[Existing TUSLM01]
Name=Limousine
Thumbnail=thumbs\TUSLM01.png
```

**Updating a hidden stock car in place (Dev Cars style):** the id and donor are the same.

```
[Car PBTEA1B]
Donor=PBTEA1B
Name=Annihilator Street Rod Dev B
Thumbnail=thumbs\PBTEA1B.png
```

## What happens when you install

1. **Everything is checked first.** Any problem, nothing changes.
2. **Every file it will touch is backed up** (`mods\mod-cars\backup\<date-time>\`).
3. **Install:** car and wheel files, car-list rows, names in 14 languages, pictures, Protection's donor list, and your list file.

If something fails part-way, everything is put back. To undo later, use the Manager's **Undo** (or Kit menu **2**).

## Error messages

| Message (roughly) | Fix |
|---|---|
| `[Pack] List= must be ...` | Use a list number from the table above |
| `Label= is required for your own list` | Add `Label=` |
| `Icons= must be paradise, bike, ...` | Pick one of those words |
| `bad car id` | A–Z, 0–9, `_`, up to 12 characters |
| `[Car X] needs Donor= and Name=` | Add both |
| `missing car file VEHICLES\VEH_X_GR.BIN` | Add the missing file |
| `thumbnail not found` | Check the `Thumbnail=` path |
| `Thumbnail=game: the game has no picture of X` | Use a picture file instead |
| `donor X is not in your vehicle list` | Pick a donor the game has |
| `X is a stock car id` | Choose a new id |
| `X belongs to a car that was cut from the game` | Choose a new id |
| `X is already installed by another pack/list` | Choose a new id |
| `Name of X is too long` / `hidden control character` | Shorten or retype it |
| `wheel "X" is not in WHEELLIST` | Use a wheel the game has |
| `list N is already used by ...` | Pick another `List=` |
| `VEHICLES\<file> is not one of this pack's own car files` | Remove the extra file |
| `car.finish_of` | Point `FinishOf=` at another main car |
| `pack.ini has no [Car ID] or [Existing ID] sections` | Add at least one car |
| `no pack.ini in <folder>` | Put `pack.ini` at the top of the folder (under 1 MB) |

## Quick checklist

1. `Name=` (simple characters) and `List=` are set; `Label=` too for your own list.
2. Every `[Car]` has `Donor=`, `Name=` and all 3 files.
3. Ids are CAPITALS, unique, and start with your initials.
4. Pictures are 482 × 300 PNGs.
5. No ` #` or ` ;` in any text.
6. Check it first: the Manager checks on **Add a car pack…**, or use Kit menu **4**. See [Add or Make a Car Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/add-or-make-a-car-pack).

## See also

- [Add or Make a Car Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/add-or-make-a-car-pack)
- [Car List and IDs](https://lazuli-interactive.github.io/how-the-game-works/car-list-and-ids)
