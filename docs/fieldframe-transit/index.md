# Fieldframe Transit

![Fieldframe Transit](img/banner.png)

*Ride glass tubes in smooth curves, pick a stop on branching lines, and send mobs through them.*

Fieldframe Transit adds glass travel tubes to [Fieldframe](../fieldframe/index.md). Lay a tube in smooth curves from one
Tube Mouth to another. A player who steps in rides it to the other end. Mobs that walk into an entrance go too, so it also
moves animals between pens.

![Two tube lines on pillars running between two stations at sunset](img/tube-lines.jpg)

**Requires** [Fieldframe](../fieldframe/index.md) and [Fundamentum](../fundamentum/index.md), which needs
[Curios](https://www.curseforge.com/projects/309927). On 1.21.1 and 1.20.1 these are Fieldframe 0.3.5 and Fundamentum 1.30.0 or later.

Version 0.2.1 is out for NeoForge 26.1.2 and 1.21.1, and Forge 1.20.1 ([Versions](../fieldframe/versions.md), [CurseForge](https://www.curseforge.com/projects/1796698)).

A ![Tube Drive](img/tube_drive.png){ .mc-icon .mc-inline } **Tube Drive** module on a chassis next to the entrance pays for each trip in RF: 200 RF plus 20 RF per block of tube.
Tubes carry players and mobs only, never items, fluids or power.

| Picture | Block | What it does |
|---|---|---|
| ![Transit Tube](img/transit_tube.png){ .mc-icon } | **[Transit Tube](#the-tubes)** | laid in smooth curves between mouths; eight come from brass and glass |
| ![Tube Mouth](img/tube_mouth.png){ .mc-icon } | **[Tube Mouth](#mouths-and-the-drive)** | opens on its front and takes a tube at its back; every mouth is an exit |
| ![Tube Drive](img/tube_drive.png){ .mc-icon } | **[Tube Drive](#mouths-and-the-drive)** | a module on a chassis next to the entrance that pays for each trip in RF |
|  | **[Stop Panel](#junctions-and-the-stop-panel)** | a module on the drive's chassis with a button for each stop on the line |

## The tubes

![A Tube Mouth, the side of a Tube Mouth, a Transit Tube from the side and from the end, and the Tube Drive module](img/tubes.png)

Place a ![Transit Tube](img/transit_tube.png){ .mc-icon .mc-inline } **Transit Tube** on a block and it is a straight one-block node. Right-click one of its free ends with
tubes in hand, then right-click another free end, or any block to put a new node there. A glowing preview shows the
curve, green when it fits and red with the reason when it doesn't. The tube bends between the ends in a smooth curve
that leaves and enters each end straight. Laying carries on from the far end. Sneak-right-click stops.

A curve costs one tube per block of its length. It can be up to 32 blocks long, can't bend tighter than one block,
can't double back, and can't pass through anything solid. Breaking any part of a curve removes the whole curve and gives
the tubes back.

Eight tubes come from brass and glass.

## Mouths and the drive

A ![Tube Mouth](img/tube_mouth.png){ .mc-icon .mc-inline } **Tube Mouth** opens on its front and takes a tube at its back. Every mouth is an exit. An entrance takes in mobs that
step in front of it and players who walk in looking at it or right-click it. Sneaking never goes in, and a redstone
signal locks the entrance.

The **Tube Drive** goes on a chassis side facing an entrance mouth. It fills its own charge from the chassis and pays
each trip up front. Speed upgrades on the chassis make trips faster. Its signal can switch it off. If a trip can't
start, the mouth says why, such as a missing drive, too little power, a dead end, an unloaded area or a blocked exit.
A player who logs out during a trip comes back at the exit.

## Junctions and the Stop Panel

A curve laid onto one of the four sides of a tube node makes a junction, so one line can branch out to many Tube Mouths.
Riders go straight on at every junction unless a stop is picked.

The **Stop Panel** is a module that goes on a side face of the entrance drive's chassis. Its face is a 3 by 3 grid of
buttons: five stops per page, nearest first, Straight on in the middle, previous and next page, and a status lamp.
Press a stop to send riders there, or Straight on to clear the pick. Each button shows its label on screen while a
player looks at it.

A sign next to a Tube Mouth names that stop. A sign line that is exactly `#RRGGBB` colours the stop's button and lamp.
A redstone signal of strength N picks stop N on the whole list, and the stronger of the face signal and the panel's
`stop` binding counts. Mobs ride to the signal's pick, else the pressed stop, else straight on. A trip costs the same as
before, for the path taken.

## Built on Fundamentum

Transit uses Fundamentum's curve code for the shape of its tubes. Tube lengths and costs use Fieldframe's tuning data below.

## For pack makers

Every number is a Tube Drive tunable, set with Fieldframe's tuning data (`data/<ns>/fieldframe/tuning/*.json`) or
[KubeJS](https://www.curseforge.com/projects/238086) `FieldframeEvents.tuning`:

| Tunable | Default |
|---|---|
| `charge_capacity` | 20,000 RF |
| `capacity_per_tier` | 20,000 RF more for each chassis tier above Basic |
| `charge_rf_per_tick` | 200 |
| `rf_per_trip` | 200 |
| `rf_per_block` | 20 |
| `speed` | 0.8 blocks per tick, times the chassis speed |
| `max_length` | 160 blocks for a whole line |
| `length_per_tier` | 128 blocks more for each chassis tier above Basic |
| `cooldown` | 40 ticks before a traveller can ride again |

Entity types in the tag `fieldframe_transit:no_tube_travel` never ride. The tag ships empty.

The longest curve (32) and the tightest bend (1 block) are in the server config `fieldframe_transit-server.toml`.
Recipes are plain data under `data/fieldframe_transit/recipe/`.

## Credits

By **Oculifelis**.

The licence is LGPL-3.0-or-later from 0.2.1. Earlier builds were All Rights Reserved.
