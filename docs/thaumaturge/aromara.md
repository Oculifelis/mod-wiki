# Thaumaturgic Aromara

![Thaumaturgic Aromara logo](../assets/aromara-logo.png){ width="128" align=right }

Thaumaturgic Aromara is a port of Aromara - Thaumic Perfumery by kodesque to Thaumaturge on NeoForge 1.21.1 and 26.1.2. Press plants into scents, burn them in an Arcane Brazier to spread vapors that help or hurt what stands nearby, and melt flesh into oils in a Candle Vat to imbue tools and armor.

## What packs can change

Scents, riddles, portal rituals and all numbers are datapack JSON.

| Path | What it controls |
|---|---|
| `data/<namespace>/aromara/tuning` | Every number listed under Tuning below. |
| `data/<namespace>/aromara/scent` | Scents, with the brazier effect and oil effect of each. |
| `data/<namespace>/aromara/portal_ritual` | The rituals that summon a Servoscrivener. |
| `data/<namespace>/aromara/riddle` | Aspect riddles for research briefs. |
| `data_maps/potion/brazier_brew.json` | Burn time per potion, and which potions are blocked from the brazier. |
| Item tags | `brazier_fuel`, `brazier_brew`, `pressing_catalyst`, `vat_fat`, `vat_purifier`, `imbuable/armor` and `imbuable/tool`. |

The Huge Vishroom feature is added through a biome modifier on the `#thaumaturge:is_magical` tag.

## Research

A Scentmixing tab opens through Thaumaturge alchemy research.

## Blocks and items

- Pressing Stone presses quartz and a bundle into essentia crystals. A press takes 3,600 ticks.
- Arcane Brazier is lit with a wand for 2 ignis vis. It burns coal and applies the scent in a 10 block radius.
- Candle Vat is made by using a Heating Element on a crucible. It draws ignis essentia from below and melts flesh into a scented oil.
- Brazier Cart, an entity and item that carries a brazier.
- Servoscrivener, summoned by a portal ritual.
- Huge Vishroom Cap and Stem.
- Parchment, Research Brief, Redolent Bundle, Dried Redolent Bundle and Scent Phial. A filled phial is a Phial of Oil. A spoiled one is rancid.

## Scents

| Scent | Brazier effect | Oil effect |
|---|---|---|
| Cinderpearl | Purge Taint | Kindling Retort |
| Shimmerleaf | Alchemical Metabolism | Mercurial Edge |
| Vishroom | Confusion | Vapor Veil |

Kindling Retort goes on armor and ignites hostile mobs within 10 blocks for 2 seconds per piece. Mercurial Edge goes on tools. A tool that would break survives at 1 durability and costs 1 food. Vapor Veil goes on armor and gives each piece a 5 percent chance to ignore a hit.

The Servoscrivener needs a brain and an ender pearl thrown into a lesser cultist portal. The thrower must know the research. It sets aspect riddles that finish research briefs.

## Tuning

| Setting | Defaults |
|---|---|
| Pressing Stone | press_ticks 3600, crystal_chance 0.01, flux_chance 0.2, flux_amount 1 |
| Brazier | ticks_per_coal 100, max_coal 64, radius 10, ignite_centivis 200 |
| Brew | burn_seconds 60, extended_multiplier 2, effect_ticks 160, refresh_ticks 80, instant_every 3, coal_rate 2 |
| Purge Taint | flux_drained 1, burn_seconds 10, pressure_cleaned 0.5, goo_chance 0.1, goo_tries 10 |
| Alchemical Metabolism | food 1, vis_drained 10 |
| Confusion | pairs 1, warp_chance 0.1, warp_amount 1, warp_type 2 |
| Candle Vat | stage_ticks 2400, spoil_ticks 200, essentia_max 30, essentia_interval 160, suction 128 |
| Kindling Retort | radius 10, seconds_per_piece 2 |
| Mercurial Edge | food_cost 1 |
| Vapor Veil | chance_per_piece 0.05 |
| Servoscrivener | riddle_delay 40, inform_radius 5, jar_radius 10 |

## Versions and requirements

Requires [Thaumaturge](https://www.curseforge.com/projects/1628024) 1.1.0 or newer. JEI is optional. The public build is 0.7.1.

| Minecraft | Loader | Public build | Required mods |
|---|---|---|---|
| 26.1.2 | NeoForge 26.1.2.71+ | [0.7.1](https://www.curseforge.com/minecraft/mc-mods/thaumaturgic-aromara/files/9965309) | Thaumaturge 1.1.0+ |
| 1.21.1 | NeoForge 21.1.0+ | [0.7.1](https://www.curseforge.com/minecraft/mc-mods/thaumaturgic-aromara/files/9965308) | Thaumaturge 1.1.0+ |

[CurseForge project](https://www.curseforge.com/minecraft/mc-mods/thaumaturgic-aromara) · [Other Thaumaturge addons](index.md)

## Workshop fixes in 0.7.1

Automation keeps fuel in the Brazier Cart. JEI reads brazier fuels from the pack’s fuel tag. On 1.21.1 the Pressing Stone, Arcane Brazier, Candle Vat and Servoscrivener are visible in the world.

## Credits and licence

Original mod by kodesque (Thaumcraft 6, 1.12.2), under MIT. Thaumaturge by Leclowndu93150 and contributors. Some textures are based on Thaumaturge's art. Port by Oculifelis.
