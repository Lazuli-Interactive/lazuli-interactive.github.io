> Source: "Online Play and Protection", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/how-the-game-works/online-play-and-protection (updated 2026-12-15)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Online Play and Protection

**In plain words:** when you play online, your game tells the others which car you're driving by sending its [id](https://lazuli-interactive.github.io/how-the-game-works/car-list-and-ids). It doesn't send the car itself. If someone gets an id their game doesn't know, it can **crash**. matty-ross's **Protection** mod stops that by sending a normal car's id instead.

> Burnout Paradise © Electronic Arts / Criterion Games. Pictures on this page are shown for documentation.

![You drive the Chrome Car. Protection swaps it, and other players see the Cavalry it was built from](https://lazuli-interactive.github.io/screenshots/works-online-stand-in.webp)

*You see your mod car. Everyone else sees the normal car it was built from.*

## How online works

- **Games talk to each other.** EA's servers are still running, but car details travel straight from player to player.
- **Only the id is sent**, when you join and each time you change car.
- **Everyone uses their own files.** If you've replaced the look of a normal car, only you see it.

## What Protection does

| What | How Protection handles it |
|---|---|
| **Your car going out** | A mod car is sent as its **donor**, the normal car it was built from |
| **Cars coming in** | An id that isn't a normal car is turned into one, so an odd car can't crash *your* game |
| **Freeburn challenges** | The same idea, for challenges that aren't in the normal game |

- **Mod Cars needs it.** Without Protection running, the Mod Cars row hides itself and the Manager won't install packs.
- **There's nothing to set up.** The installer tells Protection which normal car goes with each mod car.

How to get it: [Mod Loaders and Must-Haves](https://lazuli-interactive.github.io/packs-and-mods/mod-loaders-and-must-haves#protection).

## What other players see

| You… | They see… |
|---|---|
| Drive a mod car | Its donor car |
| Use one of the game's own colours | The same colour |
| Use **Use my colour** in [Cosmetics](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-manager#cosmetics) | Not your colour. It only shows on your screen |
| Use a mod that changes a normal car's look | That car as it looks in *their* game |

## Playing online safely

- **Leave Protection on.** Always.
- **Trying a new car?** [Back up your save](https://lazuli-interactive.github.io/playing-with-mod-cars/install-mod-cars#back-up-your-save), then try it with friends in a private session first.
- **Pick mod cars from the Mod Cars menu.** Cars picked with other tools don't get a donor set up.

Something not right? See [Fixes and Questions](https://lazuli-interactive.github.io/start-here/fixes-and-questions#online).

## What's next for Protection

Protection may change. When a newer version comes out, we'll update Mod Cars to match, and this page too.

## See also

- [Playing Online](https://lazuli-interactive.github.io/burnout-paradise-remastered/playing-online)
- [Mod Cars Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-pack)
