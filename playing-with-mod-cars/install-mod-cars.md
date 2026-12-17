> Source: "Install Mod Cars", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/playing-with-mod-cars/install-mod-cars (updated 2026-12-15)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Install Mod Cars

**In plain words:** download the free **Mod Cars Manager** app, let it check your game, and click **Install** on a car pack. The app makes a backup first, so one click on **Undo** puts everything back. It takes about five minutes.

## At a glance

| Step | What you do |
|---|---|
| 1. Download | Get **Mod Cars Manager Setup** from the [GitHub releases page](https://github.com/TopGunMaster-source/mod-cars-releases/releases/latest) |
| 2. Install the app | Run the Setup file. No admin needed |
| 3. Set up the game | The app checks your game and can fetch the mod loader and Protection |
| 4. Install a car pack | Close the game, click **Install…** on a pack |
| 5. Play | Junkyard → **Mod Cars** row |

**You need:** Burnout Paradise Remastered on PC, from the **EA app** or **Steam**. The Ultimate Box version isn't supported.

> ⚠️ **The golden rule:** before you remove any mod car or car pack, go to the Junkyard, **switch to a normal car** and let the game save. If your save's last car disappears, the game crashes while loading your save. The Manager checks this for you when you Undo.

## 1. Download and install the app


1. Download **Mod Cars Manager … Setup.exe** from the [GitHub releases page](https://github.com/TopGunMaster-source/mod-cars-releases/releases/latest). It's the only official download.
2. Close the game, then double-click the Setup file.
3. Windows may show **"Windows protected your PC"**. That's normal for a free app without a paid certificate. Click **More info**, then **Run anyway**.
4. Finish the installer and open **Mod Cars Manager** from the Start menu.


Installing over an older Manager is fine: your settings and install history stay.

## 2. Let the app set up your game


The app opens on the **Setup** tab and finds your game by itself (EA app or Steam). If it can't, click **Change…** next to the game folder and pick the folder with `BurnoutPR.exe`.

Mod Cars needs two community mods. If either is missing, the Setup tab says so:

- **Bo98's mod loader**, which every mod plugs into.
- **matty-ross's Protection**, which keeps online play safe. Mod Cars switches itself off without it.

Click **Get the official files…** in the **Mod loader & Protection** panel, then **Install now** and **Yes**. The app downloads them from their makers, checks they're the exact official files, and makes a backup first.

## 3. Install a car pack


1. **Close the game.**
2. Open the **Car packs** tab and click **Install…** on a pack: **Sponsor Cars**, **Dev Cars** or **Traffic Cars**.
3. The app tries the install on a throwaway copy first and lists every file it will change. Nothing has changed yet.
4. Click **Install now**, then **Yes** when Windows asks.

The first pack also adds the **Mod Cars** menu to your game. Want only some of a pack's cars? Click **Pick cars…** instead.

## 4. Play


Start the game, go to the **Junkyard** and pick the **Mod Cars** row. Every mod car is already yours, and none of them use space in your save. Go back with **Backspace** or **Esc** (controller: **B** / **Circle**).

## Updating

1. Close the game.
2. Download the new **Setup** file and run it over the old one.
3. Open the Manager and install your packs again from the **Car packs** tab. This also updates the Mod Cars menu in your game.

What changed in each update: [Update Log](https://lazuli-interactive.github.io/start-here/update-log).

## Taking packs out (Undo)


1. In the game, **switch to a normal car** and let it save. Close the game.
2. In the Manager, open the **Setup** tab and find **Install history**.
3. Click **Undo** on the install, then **Undo now**, then **Yes**. Your files go back exactly as they were.

**Undo refuses** if your save is in a car it would remove. Go to the Junkyard, pick a normal car, drive a minute, close the game and try again.

## Removing Mod Cars completely

1. In the game, **switch to a normal car** and let it save. Close the game.
2. In the Manager's **Install history**, Undo every entry, newest first.
3. In the game's `mods` folder, delete `mod-cars-tab.dll` and the `mod-cars` folder.
4. Optional: uninstall the app (Windows **Settings → Apps → Mod Cars Manager → Uninstall**). Uninstalling the app doesn't change your game.

## Back up your save

A good idea before trying anything new.

1. Close the game.
2. Press **Windows + R**, paste `%LOCALAPPDATA%\Criterion Games\Burnout Paradise Remastered` and press **Enter**.
3. Copy the **Save** folder somewhere safe, like your Desktop.

To restore it, close the game and copy the folder back, choosing **Replace**.

## If something goes wrong

Find what you see on [Fixes and Questions](https://lazuli-interactive.github.io/start-here/fixes-and-questions#installing-and-the-manager).

## Advanced: install by hand with the zip

For people who'd rather not use the app. Download **Mod Cars Pack v1.5.2.zip** from the [GitHub releases page](https://github.com/TopGunMaster-source/mod-cars-releases/releases/latest). You need the mod loader and Protection installed first.

1. Right-click the zip → **Extract All…** → **Extract**. Don't run anything from inside the zip.
2. Close the game.
3. Copy **everything inside** `Copy into BurnoutPR folder` into your game folder (EA app: `C:\Program Files\EA Games\BurnoutPR`). Choose **Replace** and **Continue** when Windows asks.
4. Put the `ModCarsKit` folder anywhere, double-click **ModCarsKit.exe** and click **Yes**.
5. Type **6** (install all car packs) and press **Enter**.

**Undo by hand:** switch to a normal car in the game first, then run ModCarsKit and type **2**. Each **2** undoes one install; repeat until it says there are no backups left.

## See also

- [Mod Cars Manager App](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager): every tab explained.
- [Mod Cars Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-pack): the cars you get.
- [Add or Make a Car Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/add-or-make-a-car-pack): more cars, or your own.
