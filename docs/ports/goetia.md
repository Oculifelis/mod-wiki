# Goetia Invoked

![Goetia Invoked logo](../assets/goetia-logo.png){ width="128" align=right }

An unofficial port of TeamRoots' Goetia 0.3.3 to Forge 1.20.1 and NeoForge 1.21.1, 26.1.2, 26.2 and 26.3. It is not made or supported by the original authors, so report port problems to Oculifelis. Original artwork and model geometry are kept.

Goetia adds angelic and demonic alignment, 13 gesture-cast spells, chalk symbols, three summoned demons and blood rituals. Find ancient notes in dungeon chests to learn symbols, draw them with Demonic Chalk, and spend experience to activate them. The Soul Focus opens the gesture interface.

## What packs can change

The jar reads these data files in the `goetia` namespace.

| File | What it controls |
|---|---|
| `forge_recipes.json` | Demon Forge conversions and their costs. |
| `blood_colors.json` | Blood colors. |
| Loot modifier | Adds Lost Demon Notes and Lost Angel Notes to `minecraft:chests/simple_dungeon`. |

Thaumaturge aspects for the items are optional data that loads only with Thaumaturge.

## Alignment and symbols

Angelic and demonic spells are tied to alignment. A spell's cost is an alignment threshold, and a symbol needs more experience levels than its stated cost. Death keeps impurity and knowledge but resets purity.

| Symbol | Summons or makes |
|---|---|
| Summon Imp | Imp |
| Summon Fiend | Fiend |
| Summon Demon | Demon |
| Devil's Trap | Traps demons |
| Demon Forge | Forges demonic gear |
| Open Soul | Work in progress |

## Demons

| Demon | Health | Attack | Speed |
|---|---|---|---|
| Imp | 28 | 3 | 0.72 |
| Fiend | 52 | 6 | 0.55 |
| Demon | 92 | 6 | 0.5 |

All three have a follow range of 24.

## Demon Forge

The forge turns a Demon Horn into a Demon Horn Spear and a Diamond Sword into an Abyssal Blade. Each costs 45. Forging consumes the whole first input stack and the demons that took part.

## Spells

| Spell | Alignment | Cost | Gesture steps | Duration in ticks |
|---|---|---|---|---|
| Burning Touch | Demon | 30 | 4 | 600 |
| Blast | Demon | 47 | 3 | instant |
| Rebuke | Demon | 73 | 5 | 600 |
| Inner Fire | Demon | 111 | 6 | 2400 |
| Armor of the Fallen | Demon | 138 | 7 | 600 |
| Chained Strikes | Demon | 171 | 7 | 600 |
| Ebon Wings | Demon | 196 | 11 | 1800 |
| Voracious Strikes | Demon | 250 | 7 | 300 |
| Angelic Power | Angel | 111 | 6 | 2400 |
| Angel Wings | Angel | 196 | 11 | 1800 |
| Blessing of Growth | Angel | 325 | 6 | instant |
| Sky's Wrath | Angel | 540 | 4 | instant |
| Smite | Angel | 1000 | 10 | instant |

Blood Rain is a further spell in the language file.

## Blocks and items

- Altar, Bowl, Candle, Angel Candle and Demon Candle, with Angel and Demon Candlesticks.
- Demonic Chalk, Imp Tallow, Tallow and Soul Focus.
- Abyssal Blade, Demon Horn Spear, Demon Hide and Demon Horn.
- Holy Cross, Holy Water Bottle, Holy Water bucket and fluid.
- Blood Bottle and Blood Knife.
- Six Lost Demon Notes and six Lost Angel Notes.
- Imp, Fiend and Demon spawn eggs.

## Versions and requirements

The documented build is 0.3.3-port.2. JEI is optional and shows demon forge entries.

| Minecraft | Loader |
|---|---|
| 1.20.1 | Forge 47.4.28 |
| 1.21.1 | NeoForge 21.1.259 |
| 26.1.2 | NeoForge 26.1.2.122 |
| 26.2 | NeoForge 26.2.0.93 |
| 26.3 | NeoForge 26.3.0.101 |

[CurseForge project](https://www.curseforge.com/minecraft/mc-mods/goetia-unofficial-port) · [Other ports](index.md)

## Credits and licence

Goetia was created by TeamRoots, with credit to Elucent, SirShadow, werty1124 and AlexisMachina. The original project is maintained by EpicSquid315. Under MIT. Port by **Oculifelis**.
