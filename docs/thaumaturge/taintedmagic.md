# Tainted Thaumaturgy

![Tainted Thaumaturgy logo](../assets/taintedmagic-logo.png){ width="128" align=right }

Tainted Thaumaturgy brings the mechanics of Tainted Magic to Thaumaturge on NeoForge 26.1.2. It adds a research tab behind Thaumaturge's eldritch research, shadowmetal and the warpwood tree, Shadow Fortress and Void Fortress armor, new wand caps, spell effects, katanas and the Thaumic Disassembler.

It is a clean reimplementation, so no code, textures or text come from the original.

## What packs can change

Tuning is JSON at `data/<namespace>/tainted/tuning/<name>.json`, and the item, block and effect lists are tags.

| Tag | What it controls |
|---|---|
| Item tags `fortress_armor`, `fortress_set`, `speed_sashes`, `voidwalker_boots`, `bloodlust`, `katanas`, `repairs_*` | Which items count as each kind. |
| Item and block tags `warpwood_logs` | What counts as warpwood. |
| Block tag `mineable/disassembler` | What the Thaumic Disassembler digs. |
| Mob effect tag `warp_afflictions` | Effects treated as warp. |

## Blocks and materials

- Shadow Ore and Block of Shadowmetal.
- Warpwood Log, Planks, Leaves, Sapling, Bark and stripped variants.
- Shadowmetal Ingot, Shadow-imbued Cloth, Crimson-stained Cloth, Crimson Plating, Thaumic Alloy and Shard of Creation.
- Voidsent Blood, Crystal Blood and Magic Funguar.

## Tools and weapons

- Shadowmetal sword, pickaxe, axe, shovel and hoe.
- Shadowmetal, Thaumium and Voidmetal Katanas. Inscriptions are Fire, Taint and Undead.
- Primordial Edge, which pulls targets in from 15 blocks.
- Crystal Dagger.
- Thaumic Disassembler. Sneaking cycles its mining speed through 20, 8, 128 and 0.

## Armor and wearables

- Shadow Fortress helmet, chestplate and leggings, with warp 5.
- Void Fortress helmet, chestplate and leggings, with warp 3.
- Voidwalker Boots and Sash of the Voidwalker, a belt for Curios.
- Warped Goggles and Voidmetal Goggles.

## Wand parts

| Part | Value |
|---|---|
| Shadowmetal Wand Cap | 0.70 vis cost |
| Crimson Cloth Wand Cap | 0.85 vis cost |
| Shadowcloth Wand Cap | 0.90 vis cost |
| Satin Wand Cap | 0.95 vis cost |
| Warpwood wand core | 250 vis |
| Warpwood staff core | 500 vis |

## Spell parts

Taint, Tainted Shockwave, Eldritch, Mage's Mace, Vis Shard, Time and Meteorology are spell parts for Thaumaturge's spell system. Mage's Mace has a Bloodlust setting that drops up to 4 Crystal Blood.

## Tuning defaults

| Setting | Defaults |
|---|---|
| Warpwood core | base_interval_ticks 200, min_interval_ticks 50, vis_per_refill 1 |
| Fortress set | armor_per_piece 1, toughness_per_piece 1, mask_bonus 1 |
| Mask | ghost_chance_divisor 10, ghost_wither_ticks 80, fiend_chance_divisor 12, fiend_heal 1, devil_ward_chance 0.5 |
| Voidwalker Sash | sash_speed_bonus 0.8 |
| Katana | min_charge_ticks 5, full_charge_ticks 40, inscription_charge_ticks 30, reach 5.0, cooldown_ticks 10 |
| Fire inscription | fire_range 24, fire_radius 2.5, fire_fraction 0.5, fire_seconds 4 |
| Taint inscription | taint_range 8, taint_half_angle 30, taint_fraction 0.6, taint_effect_ticks 100 |
| Undead inscription | undead_leech 0.25 |
| Primordial Edge | range 15, pull 0.2, close_damage 1.0 |
| Thaumic Disassembler | repair_interval_ticks 20, repair_vis 5 |

## Versions and requirements

Requires Minecraft 26.1.2, NeoForge 26.1.2.71 or newer and [Thaumaturge](https://www.curseforge.com/projects/1628024) 1.1.0 or newer. Curios and JEI are optional. The documented build is 0.9.5.

[CurseForge project](https://www.curseforge.com/minecraft/mc-mods/tainted-thaumaturgy) · [Other Thaumaturge addons](index.md)

## Credits and licence

Tainted Magic was designed by Pelz for Thaumcraft 4 and maintained by the GTNH team. Thaumaturge by Leclowndu93150 and contributors. Reimplementation by Oculifelis, under LGPL-3.0-or-later.
