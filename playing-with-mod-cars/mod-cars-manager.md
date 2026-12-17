> Source: "Mod Cars Manager App", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager (updated 2026-12-15)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Mod Cars Manager App

**In plain words:** Mod Cars Manager is a free Windows app by Lazuli Interactive. It checks your game setup, installs car packs safely with a backup and **Undo**, lets you repaint cars and change their boost, and shows the game's map and your stats. Looking never changes your game: only clicking **Install**, **Undo** or **Save** does.

**Current version: 2.1.7** (2026-12-15), with Mod Cars Pack v1.5.2. Works with the EA app and Steam versions. New here? Start with [Install Mod Cars](https://lazuli-interactive.github.io/playing-with-mod-cars/install-mod-cars).

## The tabs at a glance

| Tab | What it's for |
|---|---|
| [Setup](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#setup) | Checks your game, installs the official mod loader and Protection, Install history with Undo, the Update log |
| [Car packs](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#car-packs) | Install, pick cars from, edit or add car packs |
| [Lists](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#lists) | Your Mod Cars lists, every car in the game, and every wheel |
| [Cosmetics](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#cosmetics) | Paint colours, live colours, colour changers, boost and hover |
| [Paradise's Map](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#paradises-map) | The game's map with your progress, live position and events |
| [Profile](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#profile) | Your licence, stats and online counts |
| [Pack maker](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#pack-maker) | Tools for making your own car packs |
| [Credits](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#credits) | Who made it, our supporters and the mods it builds on |

A tab with a coloured dot needs a look: orange is a heads-up, red is something to fix.

## Setup


The first tab, and the one to check when something seems off.

- **Summary banner:** one line, like "6 good · 1 heads-up · 0 to fix". A heads-up is just information; "to fix" needs you.
- **Your setup:** is the game found, and are the mod loader, Protection and the Mod Cars menu in place. **Check again** at the top re-runs every check.
- **Game version:** "Supported version" for tested games. "Not on the tested list yet" is only a heads-up: the Mod Cars menu checks the game itself when it starts.
- **Mod loader & Protection:** shows each file as **Official**, **Missing** or **Different version**. **Get the official files…** downloads the official ones from their makers, checks them, and installs them with a backup.
- **Mod loader (Bo98):** every mod in your loader folder, marked **DLL** or **BPRMOD**. Switched-off mods are grey.
- **Install history:** every install, with **Undo** to put your files back exactly as they were.
- **Update log:** what changed in each version of the app.

**Game folder:** shown above the tabs. If the app picked the wrong one, click **Change…** and pick the folder with `BurnoutPR.exe`.

## Car packs


Each pack has a card that says **Safe to install** or **Already installed**.

| Button | What it does |
|---|---|
| **Install…** | Checks the pack, tries it on a throwaway copy, shows every file it will change, then installs on **Install now** |
| **Pick cars…** | Installs only the cars you tick, or removes a single car |
| **Edit pack.ini** | Changes the pack's settings with checks (keeps a `pack.ini.bak`) |
| **Add a car pack…** | Adds someone else's pack folder. See [Add or Make a Car Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/add-or-make-a-car-pack) |


> ⚠️ **Close the game** before you install or undo anything.

If the PC crashes or loses power during an install, a red banner says **The last install was interrupted**. Click **Put my game back**, then **Yes**. Install buttons stay off until you do.

## Lists


- **Mod car lists:** one bar per list in the Mod Cars menu, against the **190-car** limit per list. A list past the limit is hidden in the game on purpose.
- **Every car:** all the game's cars by group.
- **Wheels:** every wheel, grouped by design.

## Cosmetics


Pick a car (or leave it on the car you're driving), then change how it looks.

| Option | What it does | Do other players see it online? |
|---|---|---|
| **Use my colour** | Any colour you like (RGB) | No, only on your screen |
| **Live colour number** | One of the game's own palette colours, including "glow" colours past the end of the palette | Yes |
| **Colour changer** | Steps through several colours while you drive | Yes |
| **Paint at next start** | A one-time repaint | Yes, once applied |
| **Default colours** | Puts the car's original colour back | — |

If you repaint in the Junkyard paint shop or with the in-game F9 Mod Menu, the Manager steps aside for the car you're driving, so your new paint stays.


### Boost and hover

Change any car's boost while you play. Changes are saved per car.

- **Boost type:** Car's own, Speed, Aggression, Stunt, None or Locked.
- **Boost level** (1–20) and **boost loss level** (0–20).
- **Switchable boost:** change boost type while driving.
- **Hover mode:** the Jansen P12 88 Special's hover look on any car: wheels on the ground, normal camera, a trail from the tyres.

With **Live** ticked (the default), changes save by themselves. The line **"In the game now"** shows what the game is really using. **Car's own boost** puts it back to normal.

## Paradise's Map


The game's own map of Paradise City and Big Surf Island, read from your game files.

- Show **events, discoveries, drive-thrus, landmarks** or **Road Rules**, for cars or bikes. Everything you've done is ticked off.
- Click an event for a card with its details and route. Tick **Record my racing lines** to keep your own line for each event.
- While the game runs, **your car moves live on the map**. Online, you also see other players, Freeburn challenges, online races and Cops and Robbers.

Using a map mod like Old To The New? Its extras show with a purple **+**. See [Old To The New](https://lazuli-interactive.github.io/packs-and-mods/old-to-the-new).

## Profile


Your licence cards and stats, online driving, and how many Freeburn challenges you've done. The Map and Profile tabs only **read** your save: they never change it, and nothing is sent anywhere.

## Pack maker

For people making their own car packs.

- **Make a new pack:** starts a new pack folder with its `pack.ini`.
- **Copy a car under a new id:** copies a game car's three files under a new id of the same length (for example `PUSRI01` → `REVRAC1`) and adds it to your pack.
- **Take the car files from a folder:** turns a downloaded *replacement* car mod into a brand-new car.
- **Open packs folder:** opens the folder where the app keeps your packs.

It never writes into the game folder and never overwrites files. Full guide: [Add or Make a Car Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/add-or-make-a-car-pack).

## Credits

Who made Mod Cars, our Patreon supporters, and the community mods and tools the Manager is built with, plus buttons for YouTube, Discord, GitHub and Patreon.

## If something goes wrong

Find what you see on [Fixes and Questions](https://lazuli-interactive.github.io/start-here/fixes-and-questions).

## See also

- [Meet the Mod Cars](https://lazuli-interactive.github.io/playing-with-mod-cars/meet-the-mod-cars)
- [Install Mod Cars](https://lazuli-interactive.github.io/playing-with-mod-cars/install-mod-cars)
- [Update Log](https://lazuli-interactive.github.io/start-here/update-log)
- [Mod Loaders and Must-Haves](https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves)
