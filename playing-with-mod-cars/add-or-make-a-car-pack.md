> Source: "Add or Make a Car Pack", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/playing-with-mod-cars/add-or-make-a-car-pack (updated 2026-12-14)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Add or Make a Car Pack

**In plain words:** a **car pack** is a folder of new cars with a small `pack.ini` file inside that says what's in it. Mod Cars Manager adds packs as **extra** cars in their own list in the Mod Cars menu, so packs from different people never overwrite each other or the game's own cars.

## Add someone else's pack


1. Unzip the pack. You need the folder with `pack.ini` inside.
2. In Mod Cars Manager, open the **Car packs** tab and click **Add a car pack…**.
3. Pick the pack's folder. The app checks it **before copying anything**. A pack that breaks the rules isn't added, and the reasons show in red.
4. The pack gets its own card. Close the game and click **Install…** on it.

Adding a pack doesn't install it, and you can Undo an install any time from **Install history** on the Setup tab.

> ⚠️ **Only add packs from people you trust.** The checks catch broken or suspicious packs, but can't promise a car is good.

**To remove an added pack:** Undo its install first. Then close the app and delete its folder from `%LOCALAPPDATA%\Mod Cars Manager\packs`.

## Make your own pack

This is more techy. You'll edit game car files with community tools.


1. **Start a pack.** In the Manager's **Pack maker** tab, click **Make a new pack**.
2. **Copy a donor car.** Use **Copy a car under a new id**: type a game car's id (for example `PUSRI01`) and a new id of the **same length** (for example `REVRAC1`). The app copies its three files into your pack and adds the car to `pack.ini`. Got a *replacement* car mod? Tick **Take the car files from a folder** to turn it into a new car.
3. **Edit the car's files** (the GR, AT and CD files). See [The Game's Files](https://lazuli-interactive.github.io/how-the-game-works/car-files).
4. **Add a junkyard picture:** a PNG, 482 × 300 pixels, see-through background, car seen from the front-left.
5. **Set the name, list and donor** in `pack.ini`, or with **Edit pack.ini** on the pack's card. Every line is explained in [The pack.ini File](https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file).
6. **Install and test:** install the pack, then drive **every car** in the game to make sure none crash.
7. **Share it:** zip the pack folder.


## Rules for car ids

> ⚠️ **Never use a game car's id.** That would replace the game's car instead of adding a new one. The Manager refuses it.

- **Same length:** a new id must be as long as its donor's id.
- **Cut cars' ids are kept free:** 18 ids of cars cut from the game (like `PDD01` or `BTC03`) are refused, in case those cars come back.
- **Easy way to be safe:** start your ids with your own initials.

## What a pack may contain

| Folder or file | Rule |
|---|---|
| `pack.ini` | Required. Name, list and cars |
| `VEHICLES\` | Only the three files of your own cars: `VEH_<id>_GR.BIN`, `_AT.BIN` and `_CD.BIN` |
| `WHEELS\` | No `WHEELLIST.BUNDLE`, and nothing that changes a wheel already in the game |
| Pictures | One PNG per car, 482 × 300 |
| Not allowed | The game's own `VEHICLELIST`, `LANGUAGE` or `GUIAPT` files. The Manager builds those itself |

## Limits

| Limit | Number |
|---|---|
| Cars in one list | 190 |
| Cars in the whole game | 1024 (the game has 496, so about 528 mod cars) |
| Lists in the Mod Cars menu | About 200, 7 per page |
| Car name | 63 characters |
| Brand and wheel name | 31 characters |

Two packs can't use the same list number. The Manager tells you if they clash.

## If something goes wrong

| What you see | Why, and what to do |
|---|---|
| "belongs to a car that was cut from the game… Pick a new id" | That id is kept free on purpose. Pick another |
| "already in the game" | Your id matches a game car. Pick a new id |
| Two packs want the same list | Give one pack another `List=` number |
| More than 190 cars in a list | The game can't show more. Split it into two lists |
| A section header is refused | A `[Car …]` line is missing its closing `]` |

More error messages and what they mean: [The pack.ini File](https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file#error-messages).

## Advanced: ModCarsKit

The pack zip also includes **ModCarsKit**, the text-menu installer the Manager is built on. Put a pack folder into `ModCarsKit\packs`, run **ModCarsKit.exe**, then type **4** to check it, **1** to install it or **2** to undo. The full maker's guide is `ModCarsKit\MODDING GUIDE.txt`.

## See also

- [The pack.ini File](https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file)
- [The Game's Files](https://lazuli-interactive.github.io/how-the-game-works/car-files)
- [Car List and IDs](https://lazuli-interactive.github.io/how-the-game-works/car-list-and-ids)
