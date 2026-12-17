> Source: "Fixes and Questions", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/start-here/fixes-and-questions (updated 2026-12-16)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Fixes and Questions

**In plain words:** find what you see in the tables below, and try the fix next to it. Just keep one rule in mind.

> ⚠️ **The golden rule:** before you remove a mod car, switch to a normal car in the Junkyard and let the game save.

| What's the trouble? | Go to |
|---|---|
| The app won't install or run | [Installing and the Manager](https://lazuli-interactive.github.io/start-here/fixes-and-questions#installing-and-the-manager) |
| Mod Cars is missing in the game | [The Mod Cars menu](https://lazuli-interactive.github.io/start-here/fixes-and-questions#the-mod-cars-menu) |
| The game crashes or freezes | [Crashes](https://lazuli-interactive.github.io/start-here/fixes-and-questions#crashes) |
| A car looks or drives wrong | [Cars and colours](https://lazuli-interactive.github.io/start-here/fixes-and-questions#cars-and-colours) |
| Something online | [Online](https://lazuli-interactive.github.io/start-here/fixes-and-questions#online) |
| Not a problem, just a question | [Quick questions](https://lazuli-interactive.github.io/start-here/fixes-and-questions#quick-questions) |

**Still stuck?** Ask in **#mod-cars-help** on our [Discord](https://discord.gg/49hXwj5gVG), and attach [your log](https://lazuli-interactive.github.io/start-here/fixes-and-questions#where-the-log-is).

## Installing and the Manager

| What you see | What to do |
|---|---|
| **"Windows protected your PC"** | Normal for a free app without a paid certificate. Click **More info**, then **Run anyway** |
| **The app can't find the game** | Click **Change…** and pick the folder with `BurnoutPR.exe` in it |
| **"Protection missing"** | **Setup** tab, then **Get the official files…** |
| **"The game is running"** | Close the game, then try again |
| **You clicked No when Windows asked** | Click **Install…** again and choose **Yes**. The game's folder needs permission to change |
| **A red banner: "The last install was interrupted"** | Click **Put my game back**, then **Yes**. Your game goes back to how it was before |
| **Undo says you're in that car** | In the game, pick a normal car, drive for a minute, close the game, then Undo |
| **Game version: "not on the tested list yet"** | Only a heads-up. The Mod Cars menu checks the game itself when it starts |

Making your own pack? Its messages are on [The pack.ini File](https://lazuli-interactive.github.io/playing-with-mod-cars/the-pack-ini-file#error-messages).

## The Mod Cars menu

| What you see | Why, and what to do |
|---|---|
| **No Mod Cars row in the Junkyard** | Open the Manager's **Setup** tab. Protection and the Mod Cars menu must both be there, and you need at least one pack installed |
| **Cars have no names, or odd codes like `$CAR_…`** | A big mod replaced the game's text file. [Install your packs again](https://lazuli-interactive.github.io/packs-and-mods/which-mods-work-together#after-a-big-mod) |
| **"This game version is not supported"** | The menu didn't find what it needs, so it switched itself off safely. Update the Manager and install a pack again. Still there? Send us your log |
| **A list is missing** | It has more than 190 cars, which is the limit. "List 16 (no list file)" in the Manager is a harmless leftover |
| **You start in a Cavalry, not your mod car** | You quit while in a mod car, so the game started you somewhere safe. Pick your car again |

## Crashes

| When it crashes | Why, and what to do |
|---|---|
| **While loading your save** | Your save's car isn't installed any more. Install that pack again, switch to a normal car, let it save, then Undo |
| **While you quit** | A known crash in the game's own code as it shuts down. Nothing is lost |
| **On the first start after installing** | It may not be a crash. The first load can look frozen for about a minute, so wait before closing it |
| **At every start, after a game update** | Close it, move `mods\mod-cars-tab.dll` out of the game folder, and tell us on Discord |
| **Any other time** | Restart it, and tell us in **#bug-reports** which car you were in and what you were doing |

**Crashing at the start with no mods at all?** Other players say these fixed it for them: **[Unconfirmed]**

- Closing screen recorders and overlays, like **OBS** or **Dxtory**.
- Using a Windows account whose name has only English letters.

Bo98 keeps a [public list of the game's own bugs](https://github.com/Bo98/bpr-bugs), and his **Core Bugfixes** mod fixes many of them.

## Cars and colours

| What you see | Why, and what to do |
|---|---|
| **The Chrome Car looks broken or crashes** | It's Criterion's unfinished test car. Try it at your own risk |
| **Trailers drive strangely** | They were never meant to be driven |
| **Damage stays after a wreck in Road Rage or Marked Man** | Normal for the game. Drive through an Auto Repair |
| **A car won't change colour in the Junkyard** | In the Manager's **Cosmetics** tab, pick the car and press **Default colours**. Then repaint it in the game |
| **Boost or hover does nothing** | Make sure you're driving that car, and check the **In the game now** line |

## Online

| What you see | Why, and what to do |
|---|---|
| **Friends see a different car** | That's how it should be. They see the normal car yours was built from |
| **They see a Cavalry, but your car was built from something else** | Install that pack again |
| **Friends don't see your colour** | **Use my colour** only shows on your screen. Use a **Live colour number** instead |
| **A map mod's challenges won't start** | See [Old To The New](https://lazuli-interactive.github.io/packs-and-mods/old-to-the-new#after-installing-otn) |
| **A car from another mod's menu acts up** | Switch to another car. Only cars from the Mod Cars menu are set up for online |

## Where the log is

1. Press **Windows + R**, paste `%LOCALAPPDATA%\Criterion Games\Burnout Paradise Remastered` and press **Enter**.
2. Find **mod-cars-tab-log.txt**, and drag it into your Discord message.

Want to read it yourself?

| Line | Means |
|---|---|
| `Protection mod found` | Good: Mod Cars is on |
| `Protection mod ... not found` | Mod Cars is off. Install Protection |
| `list added` / `list skipped` | Which lists loaded |
| `NOT FOUND` | Something the menu needs is missing, so it switched itself off |
| `CRASH ...` | Where a crash happened. `02EBE695` is the harmless one when you quit |

## Quick questions

**Is Mod Cars free?** Yes.

**Does it replace any of my cars?** No. Every mod car is an extra one, and they use no space in your save.

**Does it work on Steam and the EA app?** Yes, both. It's for **Remastered on PC** only, not consoles or the 2009 PC version.

**Can I use it online?** Yes, with Protection on. See [Online Play and Protection](https://lazuli-interactive.github.io/how-the-game-works/online-play-and-protection).

**Can I put my game back how it was?** Yes. See [Taking packs out](https://lazuli-interactive.github.io/playing-with-mod-cars/install-mod-cars#taking-packs-out-undo).

**Can I use it next to other mods?** Mostly. See [Which Mods Work Together](https://lazuli-interactive.github.io/packs-and-mods/which-mods-work-together).

**Where is my save?** In the same folder as the log, in **Save**. How to copy it: [Back up your save](https://lazuli-interactive.github.io/playing-with-mod-cars/install-mod-cars#back-up-your-save).

**What does that word mean?** Try the [Glossary](https://lazuli-interactive.github.io/start-here/glossary).

Sources: our own testing; players' reports on [EA's forums](https://answers.ea.com/t5/Burnout-Games/Burnout-Paradise-Remastered-PC-Crashing-on-initial-loading/m-p/6999313) and the [OBS forum](https://obsproject.com/forum/threads/obs-studio-installed-causing-burnout-paradise-remastered-to-crash-at-startup.131597/) for crashes without mods.
