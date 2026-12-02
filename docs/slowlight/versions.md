# Versions

**1.21.1 NeoForge** is the main version. The table gives the public build for each main target. See [CurseForge](https://www.curseforge.com/projects/1786927) for downloads.

| Minecraft | Loader | Slowlight | KubeJS | Almanac (Patchouli) | Aerial Hell compat | What differs |
|---|---|---|---|---|---|---|
| **1.21.1** | NeoForge 21.1 | 0.9.5 | yes | yes | yes | nothing: the main version |
| 1.20.1 | Forge 47.4 | 0.9.5 | `event.custom` only | yes | yes | [a few small cuts](#1201-forge) |
| 26.1.2 | NeoForge 26.1.2 | 0.9.5 | yes | yes | yes | [the Ember Kiln's heat](#2612-neoforge) |
| 26.2 | NeoForge 26.2 | 0.9.5 | no build exists | no | no Aerial Hell build | [no Patchouli](#262-and-263-neoforge) |
| 26.3 | NeoForge 26.3 | 0.9.5 | no build exists | no | no Aerial Hell build | [no Patchouli](#262-and-263-neoforge) |

Older CurseForge file tags include [26.1, 0.9.1](https://www.curseforge.com/minecraft/mc-mods/slowlight/files/9553835), [26.1.1, 0.9.1](https://www.curseforge.com/minecraft/mc-mods/slowlight/files/9553835), [1.20, 0.9.1](https://www.curseforge.com/minecraft/mc-mods/slowlight/files/9553833).

## Changes in 0.9.5

Lockers and reinforced lockers accept locks and keys. Gloamwood blocks weather and can be waxed or scraped. With Colorfly installed, firefly lanterns keep night-only kiln recipes ageing during the day. Firefly Mead ages over three nights.

## Changes in 0.9.2

- JEI has info pages for the Flower Press, Pressed Flowers, Letter to Later, the three pearls and Lanternfruit Peel.
- The Duskbloom Jam jar is round.
- The Sandglass is drawn bigger in slots.
- The author and links are fixed.
- On 1.21.1 the Display Pedestal recognises Automagia items.
- On 1.20.1 the Twilight Forest meef and venison jerky recipes are gone.

## Changes in 0.9

**0.9.1** keeps the content of **0.9.0** across the five targets. **0.9.0** added [Waystones and Nightfall](waystones.md), capped preserve jars, a tumbling Sandglass and a one-tick Gloamwood button.

**Also runs on** Forge 1.20 (the 1.20.1 jar) and NeoForge 26.1.0 / 26.1.1 (the 26.1.2 jar). Not 1.20.2 to 1.20.6, 1.21.0 or 1.21.3 and up.

The licence is LGPL-3.0-or-later from 0.9.1, code and art. Licence texts and credits are in the jar. 0.9.0 and older were All Rights Reserved.

## 1.20.1 (Forge)

Everything is in except these, which 1.20.1 itself can't do:

- **The Scrape pottery sherd** isn't among the kiln gravel's finds (the sherd came in 1.21). The other finds are the
  same.
- **The flow and bolt armour trims** don't exist on 1.20.1, so they can't take the Slowlight Shard as a material. Every
  other trim pattern can.
- **The Keepsake Urn** plays the pot's place sound where 1.21 has a sound for putting something into a pot.
- A dispenser drops Gloamwood boats as items instead of placing them, and a boat smashed by a fall drops oak
  planks and sticks, as every modded boat does on 1.20.1.
- **KubeJS 6** has no recipe schemas, so `event.recipes.slowlight.ageing` doesn't exist; `event.custom` and
  `event.remove` work. Datapack recipes use 1.20.1's format: see [For pack makers](packs.md#on-other-versions).
- On Aerial Hell, the Vine Blossom is pressable only if the installed Aerial Hell has it.

## 26.1.2 (NeoForge)

Nothing is cut. One thing behaves differently: the **Ember Kiln** works where water would evaporate (26.1 decides that
per biome, not per dimension). In vanilla that still means the Nether; a mod that adds a scorching biome elsewhere may
let it work there too.

## 26.2 and 26.3 (NeoForge)

Everything under 26.1.2 applies, and:

- **No Patchouli** exists for these versions, so there's no *A Slow Almanac* (its recipe doesn't show).
- **No KubeJS** build exists yet.
- **Aerial Hell** has no build for these versions, so its compat has nothing to load with (it's in the jar, ready for when it does).
- **Starglass** uses a static texture on 26.2 and 26.3.
- Sulfur cube types (0.8.3) exist in these versions, and a cube that swallows a Slowlight Shard block
  drifts while one holding a Still Shard block hangs still. See [To build with](items.md#to-build-with).
