> Source: "Glossary", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/start-here/glossary (updated 2026-12-16)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Glossary

**In plain words:** modding comes with a lot of strange words. This page explains them in gamer terms, one or two sentences each. Words are grouped by topic and sorted A to Z inside each group.

## Groups at a glance

| Group | What's in it |
|---|---|
| [How sure we are](https://lazuli-interactive.github.io/start-here/glossary#how-sure-we-are) | The small labels you'll see after some claims |
| [The basics](https://lazuli-interactive.github.io/start-here/glossary#the-basics) | Everyday modding words: mod, backup, hotkey |
| [Mod Cars Manager](https://lazuli-interactive.github.io/start-here/glossary#mod-cars-manager) | Buttons, tabs and labels in our app |
| [Car packs and lists](https://lazuli-interactive.github.io/start-here/glossary#car-packs-and-lists) | How a car pack is put together and where its cars show up |
| [Other mods and the game](https://lazuli-interactive.github.io/start-here/glossary#other-mods-and-the-game) | The mod loader, Protection and places in the game |
| [Inside the game's files](https://lazuli-interactive.github.io/start-here/glossary#inside-the-games-files) | How the game stores its cars, text and menus |
| [Crashes and dents](https://lazuli-interactive.github.io/start-here/glossary#crashes-and-dents) | How cars bend and break in a crash |
| [Tools and tech words](https://lazuli-interactive.github.io/start-here/glossary#tools-and-tech-words) | Community tools and programming words |

## How sure we are

Game files leave clues, not always answers. Across these docs, a small label after a claim shows how solid it is:

| Label | What it means |
|---|---|
| **[Confirmed]** | Direct proof: it's in the game's files, or Criterion said it |
| **[Likely]** | Strong clues point to it, but nothing proves it yet |
| **[Unconfirmed]** | A theory, or someone's word we can't check |
| **[Disproven]** | People have said it, but the evidence says no |

Most text has no label. It comes from the game's files or a source named on the page. If a new find settles a question, its label changes.

## The basics

| Word | What it means |
|---|---|
| **Backup** | A copy of your original game files, so you can always undo a mod |
| **Freeze (vs. crash)** | A **crash** shows an error and the game closes. A **freeze** is worse: the game (sometimes the whole PC) stops responding, and only a hard restart gets you out. See [Fixes and Questions](https://lazuli-interactive.github.io/start-here/fixes-and-questions) |
| **Hotkey** | A keyboard key that does something in the game, like F9 for the mod menu |
| **Mod** | A change to the game made by fans, like a new car |
| **Mod pack** | A bundle of mods you install together |
| **Private session** | An online game only you and invited friends can join. The safe place to try mod cars online |
| **Quit crash** | A known, harmless crash that sometimes happens while you quit the game. Nothing is lost |
| **Reverse engineering** | Working out how the game works by studying its files, since the developers never published instructions |
| **Zip** | A compressed folder. Double-click to open it, or right-click → *Extract All* |

## Mod Cars Manager

| Word | What it means |
|---|---|
| **Cosmetics tab** | The Manager tab for colours, plus the Boost and hover panel. It used to be called Paint |
| **Fingerprint (SHA-256)** | A long code worked out from a file's contents. If even one byte changes, the code changes. The Manager uses it to check a download is exactly the official file |
| **Health check** | A look-only scan of your setup. It tells you if the game, loader and Mod Cars files look right, and never changes anything |
| **Hover mode** | The Jansen P12 88 Special's hover look: car on the ground, trail from the tyres. The Cosmetics tab can give it to any car |
| **Live (saves as you change)** | A tick box in the Boost and hover panel. While it's on (the default), boost changes save themselves |
| **Mod Cars Manager** | Our Windows app, and the easy way to add car packs. It installs for you, makes a backup first, has Undo, and finds EA app and Steam games by itself. See [Mod Cars Manager App](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager) |
| **Official / Different version** | Labels in the Mod loader & Protection panel. **Official** means the file is exactly what its maker released. **Different version** means it works but isn't the exact official file |
| **Official files (setup panel)** | The **Mod loader & Protection** panel. Its **Get the official files** button downloads the mod loader, Mod Manager and Protection, checks them and installs them with a backup and Undo |
| **Pack maker tools** | A section for people who make their own cars: **Open packs folder** and **Copy a car under a new id**. It never touches your game |
| **Practice install (staging)** | Before touching your game, the Manager installs the pack onto a throwaway copy and shows you exactly what would change |
| **Steam library** | A folder where Steam keeps installed games. You can have several, and the Manager looks through all of them |
| **Switchable boost** | A car setting that lets you change boost type while driving. Turn it on per car in the Cosmetics tab |
| **Undo / restore** | Puts your game files back exactly as they were before an install, using the backup made first. Find it in the Install history panel |

## Car packs and lists

| Word | What it means |
|---|---|
| **[Existing ID]** | A `pack.ini` section that moves a car already in the game (like a hidden traffic car) into your list, with a new name and picture. It needs no car files |
| **Donor car** | The stock car a new car is built from. The new car borrows its handling, sounds and boost type |
| **Donor=** | The line in a `pack.ini` that names the donor car. Online, other players see the donor instead of your car |
| **List / list number** | A sub-list in the Mod Cars menu, like Sponsor Cars or Traffic Cars. A pack's `List=` says which one its cars go in |
| **Migrate (move the lists)** | Moves lists installed the older way over to own lists, keeping their names, pictures, order and cars. The Manager does this for you. Undo puts it back |
| **ModCarsKit** | Our small installer program (`ModCarsKit.exe`). It adds car packs without them overwriting each other, and can undo them |
| **More Lists** | The row at the bottom of a Mod Cars menu page that opens the next page of lists. Each page holds up to 7 lists |
| **Own list** | Mod Cars keeps its lists itself, outside the game's own 32 list slots, so there's room for about 200 lists |
| **pack.ini** | A small text file inside every car pack: its "ID card", with its name, its list and its cars. See [The pack.ini File](https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file) |
| **Save slot (owned car)** | Your save remembers which cars you own in a fixed list of 512 slots. Mod cars with their own new id use none of them (see Stand-in) |
| **Self-locating** | The Mod Cars menu finds what it needs in the running game by itself. A game update that only moves things around doesn't break it; if something really changed, it switches itself off safely |
| **Stand-in** | Mod Cars' own "you own this car" record for a mod car, kept outside your save. It also remembers each mod car's paint. If you quit while in a mod car, you may start in a Cavalry next time |
| **Standalone car** | A mod car that's a brand-new, *extra* car. It doesn't replace or hide any normal car |

## Other mods and the game

| Word | What it means |
|---|---|
| **.bprmod** | A mod file made for the BPR Modder loader. These are encrypted, so they can't be read or edited. See [Other Mods](https://lazuli-interactive.github.io/packs-and-mods/other-mods) |
| **Auto Repair** | The repair shops around Paradise City. Driving through one fixes all crash damage. In Road Rage and Marked Man, it's the *only* thing that clears your dents |
| **Compass points** | The eight landmarks with the game's red "Paradise City" banner, one for each direction (N, NE, E, SE, S, SW, W, NW) |
| **Junkyard** | The in-game garage where you pick your car |
| **Mod loader** | [Bo98's](https://bpr.bo98.uk) mod loader: one small file (`dinput8.dll`) in the game folder plus a `mods` folder. It's the "cartridge slot" every other mod plugs into. Hotkeys: F9 mod menu, F10 mod HUD, F3 debug viewer. See [Mod Loaders and Must-Haves](https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves) |
| **Mod Manager (matty-ross)** | [matty-ross's](https://github.com/matty-ross/bpr-mods-repository) in-game menu toolkit (`mod-manager.dll` and `imgui.dll`). It draws the mod windows you see in the game. Not the same thing as our Mod Cars Manager app |
| **Native HUD banner** | The game's own pop-up banner (the one you see after smashing a billboard), with its real art and ding sound |
| **Overlay (F8)** | The Mod Manager's on-screen windows. **F8** hides or shows them all |
| **Protection mod** | matty-ross's mod (`mods\protection.dll`). Online, it shows your mod cars to others as normal stock cars, and stops cars other players send from crashing *your* game. Mod Cars **needs** it |

## Inside the game's files

| Word | What it means |
|---|---|
| **.BIN / .BNDL file** | The game's "packed" files, where car models, wheels and stats live |
| **APT** | Criterion's own format for menus and on-screen messages, built from shapes and animation frames (like old Flash) instead of flat pictures |
| **AttribSys** | The system EA uses to store a car's handling and crash numbers inside its AT file. Need for Speed games from the same era use it too. See [The Burnout Family](https://lazuli-interactive.github.io/game-history/other-games-like-this-one) |
| **Beat the Team (BTT)** | A cut 2008 pack where you raced Criterion's developers for prize cars. Its car ids start with `PBT` |
| **Clashing resource ID** | Every piece of a car's model file has an ID tag. If two cars use the same ID for different content, the game keeps whichever loaded first and can mix them up, for example in an online lobby. See [Car List and IDs](https://lazuli-interactive.github.io/how-the-game-works/car-list-and-ids) |
| **Cut car** | A car Criterion planned and dropped. Usually only an id, a name, a picture or a sound is left. See [Unused and Cut Cars](https://lazuli-interactive.github.io/game-history/unused-cars) |
| **Event group** | In the game's event file (`PROGRESSION.DAT`), the opponent cars for an event plus the one car it features. Cut cars sometimes still have one |
| **Finish / livery** | A different look for an existing car, like a colour or special paint job. Every finish has its own row in the car list and its own model file |
| **GR / AT / CD files** | The three files every car has. **GR** = the looks (3D model and paint), **AT** = how it drives and crashes, **CD** = a tiny name tag |
| **Language file** | The game's text files. Car names, brands and descriptions in the menus come from these, not from the car files |
| **Light attachment** | The setting that says which body part a car's light is "welded" to, so its glow moves with the body. If it's missing, the glow floats in one spot |
| **Light skin point** | A second light setting: the exact point on the body part's surface the light follows as it bends in a crash |
| **Mesh** | The 3D shape of a car part, made of lots of tiny triangles |
| **Texture** | A flat picture wrapped onto a 3D shape, like paint, scratches or a crumple look |
| **Vehicle-list row** | One entry in the game's car list. It holds a car's stats (speed, boost, strength), boost type, engine sound, wheels and brand |

## Crashes and dents

| Word | What it means |
|---|---|
| **Absorption level** | A number from 1 to 5 on each crumple zone. Higher may mean stiffer, with less denting. **[Unconfirmed]** See [Crashes and Dents](https://lazuli-interactive.github.io/how-the-game-works/crashes-and-dents) |
| **AbsorptionTable** | The part of the denting system that may control how deep a dent looks while a panel is still attached. **[Unconfirmed]** Nobody has worked it out yet |
| **Body-part slot** | A "seat" in a car's crash skeleton for a breakable part, like a door or bumper. Cars often have more slots than they use |
| **Crash skeleton** | The hidden frame inside a car's AT file: crush sensors, body parts and hinges. The 3D model is glued to it and follows when it bends |
| **Deformation** | The game bending and squashing a car's body in a crash. This is what makes a dent |
| **Hinge** | A joint that lets a door, bonnet or boot swing open, then break off if hit hard enough |

## Tools and tech words

| Word | What it means |
|---|---|
| **32-bit** | An older style of program. It can only use about 4 GB of memory, and its mods must be 32-bit too |
| **Apt Player** | A free community tool by Bo98 that opens and shows APT files. Not made by us |
| **Bundle Manager** | A free community tool that opens a car's `_GR.BIN` file and shows every part and texture, with a 3D viewer. Not made by us |
| **BurnoutDecomp** | A community project (not ours) rebuilding Burnout Paradise's original code for historical research. See [The Burnout Family](https://lazuli-interactive.github.io/game-history/other-games-like-this-one) |
| **C++** | The programming language the game is written in |
| **DirectX 11** | Microsoft's toolkit the game uses to draw graphics |
| **DLL** | A small add-on file a program loads while it runs. Mods use DLLs to plug into the game |
| **Hex editor** | A tool that shows a file's raw numbers, so you can change values by hand |
| **Real-ESRGAN** | A free AI upscaling tool. It redraws a small, blurry picture bigger with believable detail. We use it to sharpen old car textures. Not good for flat, solid-colour pictures |
| **Tauri** | The toolkit Mod Cars Manager is built with. It turns a web-style screen into a normal Windows app |


## See also

- [Install Mod Cars](https://lazuli-interactive.github.io/playing-with-mod-cars/install-mod-cars): get started.
- [Fixes and Questions](https://lazuli-interactive.github.io/start-here/fixes-and-questions): when something goes wrong.
- [Community Links](https://lazuli-interactive.github.io/start-here/community-links): wikis and Discord for more help.

*Missing a word? Ask and it'll be added here.*
