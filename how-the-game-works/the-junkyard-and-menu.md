> Source: "The Junkyard", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/how-the-game-works/the-junkyard-and-menu (updated 2026-12-16)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# The Junkyard

**In plain words:** driving into a Junkyard looks simple, but the game does a lot in that moment. It works out which groups to show, which cars you own, and which picture and paint go with each. This page follows one visit from start to finish.

> Burnout Paradise © Electronic Arts / Criterion Games. Pictures on this page are shown for documentation.

![The Junkyard artwork from the car select screen](https://lazuli-interactive.github.io/screenshots/works-junkyard-art.webp)

*The artwork behind the car select screen.*

Looking for a Junkyard on the map? See [Cars and Boost](https://lazuli-interactive.github.io/burnout-paradise-remastered/cars-and-boost#the-junkyard).

## One visit, step by step

1. **You drive in.** The game counts the cars you own in each group.
2. **You pick a group.** Groups where you own nothing are left out. If only one is left, the game skips this screen.
3. **You pick a car.** The game goes through its whole [car list](https://lazuli-interactive.github.io/how-the-game-works/car-list-and-ids) and keeps the cars in that group.
4. **You pick a finish**, if the car has any.
5. **You drive out**, and your save remembers the car.

## The groups

The game sorts its cars into **eight** groups:

| Car | Group | Cars (with finishes) |
|:---:|---|:---:|
| ![Cavalry](https://lazuli-interactive.github.io/screenshots/cars/PUSMC01.webp) | **Paradise Cars** | 76 (358) |
| ![A bike](https://lazuli-interactive.github.io/screenshots/cars/PUSMBST.webp) | **Bikes** | 4 (20) |
| ![Olympus](https://lazuli-interactive.github.io/screenshots/cars/PBTSVK01.webp) | **Online-only cars** | 2 (12) |
| ![Toy car](https://lazuli-interactive.github.io/screenshots/cars/PSDBC01.webp) | **Toy Cars** | 13 (13) |
| ![Cavalry Bootlegger](https://lazuli-interactive.github.io/screenshots/cars/PDLCGL.webp) | **Legendary Cars** | 4 (4) |
| ![Extreme Hot Rod](https://lazuli-interactive.github.io/screenshots/cars/PDSHR01.webp) | **Boost Specials** | 2 (2) |
| ![PCPD Cavalry](https://lazuli-interactive.github.io/screenshots/cars/PCCMC01.webp) | **Cops and Robbers** | 35 (39) |
| ![Dust Storm](https://lazuli-interactive.github.io/screenshots/cars/PDDK01.webp) | **Big Surf Island** | 9 (11) |

**Why you don't see the online-only cars offline:** your save marks the Olympus and the Rai-Jin Turbo as locked, so that group looks empty. In a car-only online lobby, the game lends them to you. Mod Cars makes them pickable offline too.

## The pictures

Every car has a ready-made picture, kept in picture sheets with **six cars to a page** and one set of sheets per group. The game doesn't take a photo of your car. That's why the picture never shows your own paint.

A car with no picture in its group's sheet shows a red box, or the last picture that was loaded. It's a common mistake in home-made packs.

## Every colour in the game

![Every paint colour in the game, in rows for Gloss, Metallic, Pearlescent, Special and Party](https://lazuli-interactive.github.io/screenshots/works-paint-colours.webp)

*All 85 colours, straight from the game's colour table.*

| Paint type | Colours | What it is |
|---|:---:|---|
| **Gloss** | 25 | Plain, shiny paint |
| **Metallic** | 25 | Paint with a metal shine |
| **Pearlescent** | 25 | Two colours in one: a base, and a second one that shines over it |
| **Special** | 2 | The **Gold** and **Platinum** finishes |
| **Party** | 8 | Eight bright colours |

Some of the Pearlescent colours look nearly black here because the chart only shows the base. Your save doesn't keep the colour itself, only two small numbers: which type, and which colour.

## Which cars are yours

Your save has a list with **512 places**, one for each car or finish. It also remembers the paint on each one, and the damage on a car you've just taken down. That's why a new car waits for you in the Junkyard **with the dents you gave it**.

The game's own cars can fill more than 400 of those places. See [Your Save File](https://lazuli-interactive.github.io/how-the-game-works/the-save-file).

## How Mod Cars fits in

Mod Cars adds its rows to the game's own screen instead of making a new one:

| What you see | What's happening |
|---|---|
| A **Mod Cars** row | It's added after the game has built its own rows. It only appears while [Protection](https://lazuli-interactive.github.io/how-the-game-works/online-play-and-protection) is running |
| A list for each pack | The same rows, with new names. Seven to a page, then **More Lists** |
| A **DLC Cars** row | The five add-on groups, folded into one row |
| Every mod car is already yours | Mod Cars keeps its own "you own this" notes, so it never fills those 512 places |

Because those notes aren't in your save, quitting in a mod car means you may start in a **Cavalry** next time. Just pick your car again.

Sources: our own reads of the game's files, and our own testing in the game.

## See also

- [Car List](https://lazuli-interactive.github.io/burnout-paradise-remastered/car-list)
- [Mod Cars Pack](https://lazuli-interactive.github.io/playing-with-mod-cars/mod-cars-pack)
- [Cars and Boost](https://lazuli-interactive.github.io/burnout-paradise-remastered/cars-and-boost)
