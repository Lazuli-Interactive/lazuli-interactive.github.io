> Source: "Crashes and Dents", Garage Docs by Lazuli Interactive, https://lazuli-interactive.github.io/how-the-game-works/crashes-and-dents (updated 2026-12-16)
> Using this? Credit Lazuli Interactive with that link, and the sources named below. Rules: https://lazuli-interactive.github.io/start-here/credit-and-ai

# Crashes and Dents

**In plain words:** inside every car is an invisible **crash skeleton**, and the bodywork is tied to it like a puppet to its strings. Hit a wall and the skeleton squashes, pulling the metal with it. Hit it harder and parts swing open, then fly off.

> Burnout Paradise © Electronic Arts / Criterion Games. Pictures on this page are shown for documentation.

## A car in pieces

![The Cavalry pulled apart: bonnet, engine, seats, boot, bumpers, doors, wings, skirts, radiator and wheels](https://lazuli-interactive.github.io/screenshots/works-crash-parts.webp)

*The starter Cavalry, pulled apart. This is the real model from the game's files.*

A car isn't one solid model. The Cavalry is **24 pieces** plus its wheels, and a Kitano Hydros has 31. The more pieces a car has, the more can bend and break on its own.

Look at what's hidden inside: an **engine** with its air filter and leads, a **radiator**, **seats**, red **suspension springs** and even the white fluid bottles. You only get a glimpse of them in the game, when the bonnet comes off.

## The crash skeleton

![A see-through Cavalry with its 20 crumple zones, 101 control points and 21 hinges marked](https://lazuli-interactive.github.io/screenshots/works-crash-skeleton.webp)

*The Cavalry's crash skeleton. You never see this in the game.*

| Part | What it does | On the Cavalry |
|---|---|:---:|
| **Crumple zones** | Soft spots that squash. Each knows how far it can go, and in which direction | 20 |
| **Control points** | Dots that move with the crumple zones and pull the bodywork along | 101 |
| **Hinges** | Let a part swing, until it's hit hard enough to come off | 21 |
| **Body parts** | Doors, bonnet, boot, bumpers, wings and the rest | 25 |
| **Windows** | Panes that crack first, then smash | 6 |

**The ends are softer than the sides.** The Cavalry's nose can squash by up to about a metre, but its doors only by about 25 cm.

### What swings, and how far

| Part | How far it swings on the Cavalry |
|---|---|
| **Doors, bonnet and boot** | About 60°, then they can come off |
| **Bumpers** | About 10°, then they can come off |
| **Front wings** | About 5°, then they can come off |
| **Grille and lights** | About 5°, and they're set to never come off |

## What happens when you crash

1. Your car hits something, and the nearest **crumple zones** squash.
2. The **control points** move with them.
3. The **bodywork** follows, because every corner of the model is tied to those points. That's the dent.
4. Parts on **hinges** swing open. Hit hard enough, they break off.
5. **Scratches** and crumpled metal fade in on top.

All the pieces are there in the files. The order they work in is our best reading of them. **[Likely]**

## Scratches, crumples and broken glass

![The three damage pictures: scratches, crumpled metal and smashed glass](https://lazuli-interactive.github.io/screenshots/works-crash-textures.webp)

*The damage pictures in the game's files. The scratches are the Cavalry's own.*

The small damage is painted on. Every car has its **own scratch picture**, drawn to fit its edges and wheel arches. The **crumpled metal** is one small pattern that repeats over every car.

## Good to know

- **To the game, your car is a box.** It uses one simple box shape to bump into things, not the bodywork you see. None of the 502 cars has a detailed collision shape.
- **The wheels are separate.** They come from the [wheel files](https://lazuli-interactive.github.io/how-the-game-works/car-files#what-a-car-is-made-of), not the car, so they can roll away by themselves.
- **Some cars dent less than others.** Every crumple zone has a strength from 1 to 5. Higher may mean stiffer: the Hydros has 4 at the front, the Cavalry 2 to 3. **[Unconfirmed]**
- **Damage follows you.** In Road Rage and Marked Man your dents stay, even after a wreck. Only an **auto repair** clears them.

## Why some mod cars don't dent

Cars brought over from older Burnout games often stay perfectly smooth, or crash in odd ways:

| What you see | Why |
|---|---|
| **No dents at all** | The bodywork was never tied to the crash skeleton |
| **Doors that never open** | The skeleton was cut down to one part, with no hinges |
| **Wheels fly off, but the car still has wheels** | The car has wheels built into its body, and the game's real ones were hidden underneath |

The car's maker can fix all three.

## For modders

- **The skeleton** is the `StreamedDeformationSpec` (type `0x1001C`) in the car's `_AT` file. The layout is on [burnout.wiki](https://burnout.wiki/wiki/Streamed_Deformation).
- **The ties** are `BLENDINDICES` and `BLENDWEIGHT` on every vertex of the `_GR` model. If the weights are all zero, nothing bends.
- **The safe recipe:** keep the donor car's whole skeleton, point its body parts at your model's parts, put each part's pivot at its hinge, and copy the weights from the nearest point on the donor.
- **Lights** need a body part too (`miIkPartIndex`), or they float in place while the car dents around them.
- **A new body still bumps like its donor**, because the box is in the `_AT` file.
- **Tools:** Bundle Manager, YAP, Adriwin06's AT Editor and DGIorio's Blender add-ons.

**Still unknown:** how deep a dent a given hit makes, and exactly what the number on each vertex points at.

Sources: the game's own files, read with the layout from [burnout.wiki](https://burnout.wiki/wiki/Streamed_Deformation).

## See also

- [The Game's Files](https://lazuli-interactive.github.io/how-the-game-works/car-files)
- [Cars and Boost](https://lazuli-interactive.github.io/burnout-paradise-remastered/cars-and-boost#car-stats): what Strength means
