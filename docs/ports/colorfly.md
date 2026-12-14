# Colorfly (Unofficial)

![Colorfly (Unofficial) logo](../assets/colorfly-logo.png){ width="128" align=right }

An unofficial port of Colorfly by feDoran to Fabric on 1.20.1, 1.21.1, 26.1.2, 26.2 and 26.3, Forge on 1.20.1 and NeoForge on 1.21.1, 26.1.2, 26.2 and 26.3. It is not made or supported by feDoran. Report port problems to Oculifelis.

Colorfly adds two firefly mobs, the Greenfly and the Bluefly, that blink with the time of day, the weather and nearby mobs. Right-click one with a glass bottle to capture it, then craft the bottle into a lantern or release it.

## What packs can change

Nearly everything is datapack JSON or tags, with the files under the `color` namespace.

| Data | What it controls |
|---|---|
| Capture rules `color/capture/<mob>.json` | What a container turns a mob into. Glass bottles are the capture containers by default. |
| Brewing rule `color/brewing/glowing.json` | An awkward potion plus a Greenfly or Bluefly Bottle gives Glowing. |
| Blink rules `color/blink_rules/default.json` | Blink signals and their timing, for idle, sos, human, dark, wet and storm, and groups of mobs they react to. |
| Entity tags `color:blink/*`, `avoid/*`, `hunt/*` | Which mobs trigger which blink, which mobs fireflies avoid and which they hunt. Spiders, frogs and players are avoided by default. |
| Spawn rules | Biome tag `spawns_greenfly`, and spawn rule files `color/spawn_rule/*.json` on Fabric or biome modifiers on Forge and NeoForge. |
| Block tag for spawn surfaces | Grass block, moss block, moss carpet, mycelium, mud, mangrove roots and muddy mangrove roots. |
| Thaumaturge aspects | Optional aspect values for every item, loaded only with Thaumaturge. |

## Mobs

| Mob | Health | Flying speed | Spawn weight | Group size |
|---|---|---|---|---|
| Greenfly | 1 | 0.25 | 10 | 10 to 15 |
| Bluefly | 1 | 0.25 | 1 | 1 to 3 |

Greenflies spawn in flower forests, dark forests, lush caves, swamps, mangrove swamps, meadows, windswept forests, taigas, old growth pine and spruce taigas, sunflower plains, forests, birch forests and old growth birch forests. Bluefly spawn in flower forests, dark forests and lush caves. Both belong to the ambient category.

Colorflies released from a bottle or given a name tag do not despawn. Spiders and Colorflies are hostile to each other, and frogs eat Colorflies.

## Blocks and items

- Greenfly Bottle and Bluefly Bottle.
- Greenfly Lantern and Bluefly Lantern, with light level 12. They need a pickaxe and an iron tool to drop.
- Greenfly and Bluefly spawn eggs.
- Potion of Glowing.

## Versions and requirements

This guide covers the built 1.0.0-port.2 package. The public download on December 2 is 1.0.0-port.1. Requires Fabric API on Fabric. GeckoLib is not needed. Thaumaturge is optional.

| Minecraft | Loaders |
|---|---|
| 1.20.1 | Fabric, Forge 47.2.30 |
| 1.21.1 | Fabric, NeoForge 21.1.263 |
| 26.1.2 | Fabric, NeoForge 26.1.2.122 |
| 26.2 | Fabric, NeoForge 26.2.0.95 |
| 26.3 | Fabric, NeoForge 26.3.0.101 |

[CurseForge project](https://www.curseforge.com/minecraft/mc-mods/colorfly-unofficial) · [Other ports](index.md)

## Credits and licence

Original mod by **feDoran**, under MIT. Port by **Oculifelis**.
