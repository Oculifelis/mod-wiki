# Complicated Career Bees

![Complicated Career Bees logo](../assets/complicated-career-bees-logo.png){ width="128" align=right }

Complicated Career Bees adds bees with jobs to Complicated Bees. Miners, doctors, police, smelters and a clockwork bee each work the area around their hive, and a Bee-Bee Gun sends swarms at a single target. It adds frames and honey ingots too.

## What packs can change

Bees, mutations, recipes and the tables some careers work from are datapack files. A file at the same path replaces the shipped one, and a new file adds to the set. Data map files merge per entry.

| Path | What it controls |
|---|---|
| `data/careerbees/complicated_bees/species/<bee>.json` | Each bee's genes, colors, effect and products. |
| `data/careerbees/recipe/mutation/<id>.json` | Mutation parents, result, chance and conditions. |
| `data/careerbees/data_maps/block/masonry.json` | What the Mason bee turns each block into. By default cobblestone is turned into stone, stone into stone bricks, and andesite, granite and diorite into their polished forms. |
| `data/careerbees/data_maps/complicated_bees/bee_effect/effect_timing.json` | How often each career effect fires and its chance. |
| `data/careerbees/tags/item/honey_ingot_input.json` | Items the Honey Ingot pedestal turns into honeycomb ingots. |
| `data/careerbees/tags/item/trade_currency.json` | Items the Business and Junk Sale bees count as money. |
| `data/careerbees/tags/item/apiarist_armor.json`, `bee_armor.json` | Armor that protects from bee effects. |
| `data/careerbees/tags/block_entity_type/no_acceleration.json` | Block entities the Temporal bee does not speed up. |

Effect timing takes an `interval` in ticks at productivity 1 and a `chance` from 0 to 1. The Bee-Bee Gun swarms use the same numbers. Items, blocks and effect kinds are fixed in code, so a pack cannot add a new kind of effect.

## Career effects

Each career bee has one effect.

| Effect | What it does |
|---|---|
| Mining | Digs ore out of the ground nearby. |
| Fortunate Mining | Digs ore with Fortune. |
| Silky Mining | Digs ore with Silk Touch. |
| Lumber | Fells trees and collects bark. |
| Mason | Turns rough stone into finished blocks. |
| Smelting | Smelts items on flower pedestals. |
| Honey Casting | Coats iron ingots on flower pedestals in honeycomb. |
| Crushing | Grinds ore on flower pedestals into dust. |
| Repair | Mends damaged gear on flower pedestals. |
| Armorer | Reinforces armor on flower pedestals. |
| Sharpening | Hones weapons on flower pedestals. |
| Priest | Enchants tools on flower pedestals. Bookshelves near the hive help. |
| Glazing | Glazes food on flower pedestals. Glazed food gives absorption. |
| Healing | Slowly heals living things nearby. |
| Curative | Cures zombie villagers, clears bad effects and poisons the undead. |
| Police | Arrests monsters nearby and files an incident report with what they dropped. |
| Assassin | Hunts down the strongest monster nearby. |
| Butcher | Culls animals when a herd gets crowded. |
| Husbandry | Breeds nearby animals. |
| Collecting | Picks up dropped items into the hive. |
| Business | Sells items from inventories next to the hive for emeralds. |
| Junk Sale | Spends emeralds from inventories next to the hive on bargains. |
| Taxation | Takes a cut of the loot from mobs passing by. |
| Thief | Steals items from players nearby. |
| Electrify | Calls lightning down on mobs nearby. |
| Energy | Feeds power to machines next to the hive. |
| Clockwinding | Powers furnace generators nearby. |
| Temporal | Speeds up machines and crops nearby. |
| Teleposition | Swaps blocks around inside the territory. |
| Explosive | Sets off small explosions that spare machines. |
| Burning | Sets fire to things nearby. |
| Painting | Hangs paintings on walls nearby. |
| Jazz | Plays guitar around the hive. |
| N.C.A. | Spawns creepers that drop nothing. |
| Retraining | Retrains bees on flower pedestals back to their own species' effect. |

## Items

- Bee-Bee Gun, which holds 1,000 honey, uses 2 honey per shot, and takes 250 honey from each Honey Bottle.
- Bee Armor helmet, chestplate, leggings and boots.
- Flower Pedestal and Advanced Flower Pedestal.
- Frames named Eternal, Mutation, Pheromone, Poison and Settings. A Pheromone Frame has a 25 percent chance per bee cycle to make a Vial of Pheromones.
- Honey-Comb Ingot, Tree Bark, Police Incident Report, Triquetra, and Yin and Yang Essence.
- Copper, Gold, Iron, Tin and Bronze Dust.

## Config

Every item and bee effect can be turned off in the server config. Other values include these.

| Key | Default | Meaning |
|---|---|---|
| `mobGriefing` | `true` | World effects follow the mobGriefing game rule. |
| `worldAttempts` | `40` | Block attempts per fire for world effects. |
| `miningAttempts` | `80` | Block attempts per fire for the miner bees. |
| `creeperCap` | `20` | Creepers in a territory before N.C.A. stops spawning them. |
| `energyPerTick` | `400` | Base FE per tick for the Energy bee, multiplied by speed squared. |
| `explosionMaxRadius` | `4` | Largest blast radius of the Mad Scientist, from 2 to 8. |
| `pheromoneChance` | `0.25` | Chance per bee cycle that a Pheromone Frame makes a vial. |
| `honeyCapacity` | `1000` | Honey the Bee-Bee Gun holds. |
| `honeyPerShot` | `2` | Honey per shot. |
| `unitsPerBottle` | `250` | Honey a Honey Bottle adds. |

## Versions and requirements

Use the original [Complicated Bees](https://www.curseforge.com/projects/1100137) on 1.20.1 and 1.21.1, and [Complicated Bees Unofficial](../complicatedbees/index.md) on 26.x. JEI is optional.

| Minecraft | Loader | Public build | Required mods |
|---|---|---|---|
| 26.2 | NeoForge 26.2.0.57+ | [2.1.1](https://www.curseforge.com/minecraft/mc-mods/complicated-career-bees/files/9962070) | Complicated Bees 3.6.2+26.2-port.6+ |
| 26.1.2 | NeoForge 26.1.2.71+ | [2.1.1](https://www.curseforge.com/minecraft/mc-mods/complicated-career-bees/files/9962074) | Complicated Bees 3.6.2+26.1.2-port.6+ |
| 1.21.1 | NeoForge 21.1.0+ | [2.1.1](https://www.curseforge.com/minecraft/mc-mods/complicated-career-bees/files/9962073) | Complicated Bees 1.21.1-3.6.2+ |
| 1.20.1 | Forge 47+ | [2.1.1](https://www.curseforge.com/minecraft/mc-mods/complicated-career-bees/files/9962072) | Complicated Bees 1.20.1-3.4.6+ |

[CurseForge project](https://www.curseforge.com/minecraft/mc-mods/complicated-career-bees) · [Complicated Bees](index.md)

## Hive jobs in 2.1.1

Sneak-use a pure Student drone on a hive to flag problems, or a pure Yente princess to pick breeding pairs. A Clockwork bee can wind a Clockwork Spring to power Create machines.

## Credits and licence

Complicated Bees by ACCBDD. Complicated Career Bees by **Oculifelis**, under GPL-3.0.
