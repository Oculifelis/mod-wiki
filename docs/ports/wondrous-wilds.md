# Wondrous Wilds (Unofficial)

![Wondrous Wilds (Unofficial) logo](../assets/wondrous-wilds-logo.png){ width="128" align=right }

An unofficial port of Wondrous Wilds by Neffa to Fabric on 1.20.1, 1.21.1, 26.1.2, 26.2 and 26.3, Forge on 1.20.1 and NeoForge on 1.21.1, 26.1.2, 26.2 and 26.3. It is not made or supported by Neffa, so report port problems to Oculifelis.

Wondrous Wilds adds the Firefly and the Woodpecker, nest boxes, hollow logs, and new trees and plants for birch forests and other Overworld biomes.

## What packs can change

World generation, spawn biomes and the blocks the mobs use are datapack JSON and tags.

| Data | What it controls |
|---|---|
| Configured and placed features | Yellow, orange and red birch trees, fallen birch logs, violets, lily of the valley patches, tall birch, and the birch forest and old growth birch forest tree lists, rocks and grass patches. |
| Biome tags `spawns_fireflies_on_surface`, `spawns_fireflies_on_surface_only_in_rain`, `spawns_fireflies_underground` | Where fireflies spawn. By default the surface list holds plains, forest, flower forest, birch forest, old growth birch forest, dark forest and meadow. The rain list holds swamp, jungle, mushroom fields and river. |
| Block tags `woodpeckers_interact_with`, `fireflies_hide_in`, `fireflies_spawnable_on` | Blocks woodpeckers peck, blocks fireflies rest in, and blocks they spawn on. |
| Block tags `nest_boxes`, `tree_hollows`, `hollow_logs`, `dead_logs`, `violets` | Which blocks count as each kind. |
| Advancements | Four husbandry advancements and one adventure advancement. |

## Mobs

| Mob | Health | Attack | Flying speed | Movement speed |
|---|---|---|---|---|
| Firefly | 6 | none | 0.3 | 0.1 |
| Woodpecker | 8 | 6 | 0.25 | 0.25 |

Fireflies can land on mobs. Woodpeckers drum on logs, peck at blocks, build nests in nest boxes and drop 0 to 1 feather, with Looting adding to the drop. Both mobs have spawn eggs.

## Blocks and items

| Picture | Name | What it adds |
|---|---|---|
| ![purple violet](img/purple_violet.png){ .mc-icon } | Violets | Purple, pink, red and white flowers, each with a potted form. |
| ![small polypore](img/small_polypore.png){ .mc-icon } | Polypores | Small and Big Polypore. |
|  | Birch leaves | Yellow, orange and red variants. |
| ![dead oak log](img/dead_oak_log.png){ .mc-icon } | Dead wood | Logs and wood for seven Overworld wood types plus crimson and warped. |
|  | Hollow logs | Regular, dead and stripped hollow variants for those nine wood types. |
| ![oak tree hollow](img/oak_tree_hollow.png){ .mc-icon } | Tree Hollows | Oak, spruce, birch, jungle, acacia, dark oak and mangrove. |
| ![birch nest box](img/birch_nest_box.png){ .mc-icon } | Birch Nest Box | Woodpeckers build nests here. |
| ![woodpecker crest feather](img/woodpecker_crest_feather.png){ .mc-icon } | Woodpecker Crest Feather | A woodpecker can drop a feather. |
| ![scroll of secrets nest box](img/scroll_of_secrets_nest_box.png){ .mc-icon } | Scroll of Secrets | The nest-box scroll. |
| ![lovifier](img/lovifier.png){ .mc-icon } | Lovifier | Tames a tameable Wondrous Wilds mob. |

## Config

The config is made with Cloth Config and is named `wondrouswilds`.

| Key | Default | Meaning |
|---|---|---|
| `showShadersWarning` | `true` | Shows a warning on the client when shaders are active. |
| `firefliesSpawnNaturally` | `true` | Lets fireflies spawn in the world. Needs a restart. |
| `firefliesLandOnMobs` | `true` | Lets fireflies land on mobs. |
| `woodpeckersDrum` | `true` | Lets woodpeckers drum on logs. |
| `woodpeckerDrumChance` | `600` | Chance setting for drumming, from 60 to 6000. |
| `woodpeckersInteractWithBlocks` | `true` | Lets woodpeckers peck blocks. |
| `woodpeckersBuildNests` | `true` | Lets woodpeckers build nests. |

## Versions and requirements

Requires GeckoLib and Cloth Config, plus Fabric API on Fabric. This guide covers the built 1.1.7.2 package. The public download on December 2 is 1.1.7.1.

| Minecraft | Loader | GeckoLib | Cloth Config |
|---|---|---|---|
| 1.20.1 | Fabric, Forge 47.2.30 | 4.8.4 | 11.1.136 |
| 1.21.1 | Fabric, NeoForge 21.1.263 | 4.9.3 | 15.0.140 |
| 26.1.2 | Fabric, NeoForge 26.1.2.122 | 5.5.2 | 26.1.154 |
| 26.2 | Fabric, NeoForge 26.2.0.93 | 5.5.5 | 26.2.155 |
| 26.3 | Fabric, NeoForge 26.3.0.101 | 5.5.7 | 26.3.158 |

[CurseForge project](https://www.curseforge.com/minecraft/mc-mods/wondrous-wilds-unofficial) · [Other ports](index.md)

## Credits and licence

Original mod by **Neffa**, with LudoCrypt as contributor, under LGPL-3.0. Port by **Oculifelis**.
