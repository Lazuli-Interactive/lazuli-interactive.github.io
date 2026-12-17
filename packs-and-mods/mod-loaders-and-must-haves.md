> Source: "Mod Loaders and Must-Haves", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves (updated 2026-12-15)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Mod Loaders and Must-Haves

**In plain words:** Burnout Paradise Remastered has no official mod support, so the community built its own. A **mod loader** is the "cartridge slot" that lets mods plug into the game, and a **mod menu** gives them an in-game window. Almost every mod, including Mod Cars, needs **Bo98's mod loader**, and online play needs **matty-ross's Protection**.

> Thank you to Bo98, ThirteenAG, matty-ross and Brick for making Remastered modding possible. None of these are made by us.

## How mods get into the game

![The game starts Bo98's mod loader, which opens Mod Manager, Protection and every other mod](https://lazuli-interactive.github.io/screenshots/packs-how-mods-load.webp)

*The game starts the mod loader, and the mod loader opens everything else.*

The game itself has no mod menu and no mods button. What happens instead:

1. You start the game as normal.
2. The **mod loader** wakes up with it and opens every mod in the `mods` folder.
3. The **Mod Manager** draws the mod windows on top of the game.
4. **Protection** watches what goes in and out when you play online.

If one piece is missing, everything after it stops working. No loader means no mods at all.

## At a glance

| Name | What it does | Need it for Mod Cars? |
|---|---|---|
| [Mod loader](https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves#bo98s-mod-loader) | Loads mods when the game starts | **Yes** |
| [BPR Modder](https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves#bpr-modder) | An app that installs `.bprmod` mods | No |
| [Mod Manager](https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves#matty-ross-mod-manager) | Draws mod windows in the game | **Yes** |
| [Protection](https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves#protection) | Keeps online play safe | **Yes** |
| [Brick Remastered](https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves#brick-remastered) | A menu of handy options | No |

The mod loader and BPR Modder are by [Bo98](https://bpr.bo98.uk) (the loader is built on ThirteenAG's Ultimate ASI Loader). Mod Manager and Protection are by [matty-ross](https://github.com/matty-ross/bpr-mods-repository). Brick Remastered is by Brick.

> 💡 **The easy way:** Mod Cars Manager's **Setup** tab checks the mod loader, Mod Manager and Protection, and **Get the official files…** installs the official ones with a backup and Undo. See [Mod Cars Manager App](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#setup).

## Mod loaders

### Bo98's mod loader

One small file, `dinput8.dll`, in the game folder, plus a `mods` folder for the mods themselves. It starts with the game and loads every mod in `mods`.

- **The black window is normal.** A black console window opens when the game starts. That's the loader hooking in, and it closes with the game.
- **The first start after adding mods** can take about a minute and look frozen. Give it time.
- `mods\config.xml` says which mods are switched on.

![The mod loader's black window, with lines about files and the Mod Manager loading](https://lazuli-interactive.github.io/screenshots/modloader-console.png)

*The loader's window while the game starts. The "Loaded" line at the bottom is the Mod Manager reporting that it's ready.*

### BPR Modder

Bo98's app for installing and running **`.bprmod`** mods, like Brick Remastered and Traffic Toggle. It installs from its own Setup file. `.bprmod` files are encrypted by the loader, so they can't be opened or edited.

## Mod menus

### matty-ross Mod Manager

`mod-manager.dll` and `imgui.dll` in the game folder. It draws the mod windows you see in the game, and many mods (Protection included) put their settings in it. Not the same thing as our Mod Cars Manager app.

![The F keys on a keyboard, with F3, F5, F7, F8, F9 and F10 marked](https://lazuli-interactive.github.io/screenshots/packs-mod-keys.webp)

*The keys mods use. F3 and F5 need their own mods: Debug Viewer and Traffic Toggle.*

| Key | What it does |
|---|---|
| **F9** | Opens the mod menu |
| **F10** | Turns the mod HUD on and off. Most other mod hotkeys only work while it's on |
| **F8** | Hides or shows all mod windows |
| **F7** | Mod settings. **Environment → Traffic Density → Override**, slider to 0, turns traffic off |
| **F3** | Debug Viewer (its own mod): traffic count and FPS. If a mod hits a script error, it shows here |
| **F5** | Traffic Toggle (its own mod): traffic on or off |

### Brick Remastered

Brick's `.bprmod` for BPR Modder. It's a box of handy extras, meant for offline play:

- **Portable Junkyard:** change car anywhere, without driving to a Junkyard. It lists locked cars too.
- **Paint anywhere**, plus a speedometer, wheel choices and a shorter garage timer.
- **Boost:** change your boost type or refill the bar.

| Key | What it does |
|---|---|
| **F9** | Opens its menu |
| **F10** | Turns its on-screen readout on and off |
| **3** and **4** | Paint colour. Hold **Ctrl** for the paint type |
| **5** and **6** | Boost type |
| **7** | Refill boost |

## Must-have mods

### Protection

**Required for Mod Cars.** matty-ross's Protection (`mods\protection.dll`) keeps online play safe:

- **Your mod cars go out as normal cars.** Other players see the stock car your mod car was built from, so their game can't crash.
- **Odd cars coming in become normal cars**, so another player's mod can't crash *your* game.
- **Without Protection running,** the Mod Cars row hides itself and the Manager won't install packs.

Keep these in mind:

- **Protection and the Mod Manager must be the same version.** Don't mix files from different versions.
- **Leave "Vehicle Protection Enabled" on.** Press **F7** in the game and open **Protection** to see it.
- **Only one copy.** Some mod packs (like Old To The New) install their own `protection.dll`. Keep just one in `mods`.

> 💡 How online play works, and what other players see: [Online Play and Protection](https://lazuli-interactive.github.io/how-the-game-works/online-play-and-protection).

## Turning a mod off

> ⚠️ Close the game first. Never change the `mods` folder while the game is running, and keep Protection on.

1. Close the game.
2. Copy the whole `mods` folder somewhere safe. That's your undo.
3. Open `mods\config.xml` and switch off only the mod you mean to.
4. To undo, close the game and put your copy back.

## See also

- [Which Mods Work Together](https://lazuli-interactive.github.io/packs-and-mods/which-mods-work-together)
- [Old To The New](https://lazuli-interactive.github.io/packs-and-mods/old-to-the-new), [Reversion Remastered](https://lazuli-interactive.github.io/packs-and-mods/reversion-remastered) and [Russian Vanity](https://lazuli-interactive.github.io/packs-and-mods/russian-vanity): the big mod packs.
- [Other Mods](https://lazuli-interactive.github.io/packs-and-mods/other-mods)
- [Mod Cars Manager App](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager)
