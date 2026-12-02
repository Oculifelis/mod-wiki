# Arcane Archives Unsealed

![Arcane Archives Unsealed logo](../assets/arcane-archives-logo.png){ width="128" align=right }

An unofficial port of Arcane Archives Legacy by AranaiRa, Noobanidus, Lirelent and Lenyeto to Forge 1.20.1, NeoForge 1.21.1, 26.1.2, 26.2 and 26.3. It is based on the 0.2.2-beta Legacy version. It is not made or supported by the original authors, so report port problems to Oculifelis.

Arcane Archives adds storage built on Radiant Quartz. Radiant Resonators grow the quartz. A Gemcutter's Table cuts it into storage parts. Worlds from 1.12.2 do not convert.

## Storage

| Block | Holds |
|---|---|
| Radiant Chest | 54 slots, with 4 times the normal stack size |
| Radiant Trove | 32,768 items of one type |
| Radiant Tank | 16 buckets |

Three upgrades, applied in order, raise capacity to 3 times, 6 times and 10 times. A Devouring Charm voids overflow. A Radiant Key toggles the Trove lock. The Manifest tracks where an item is stored. A Monitoring Crystal reports on a container.

## Growing quartz

A Radiant Resonator grows Raw Radiant Quartz in 6,000 ticks by default. It works only while its owner is online. The space above it must be empty. Each network allows 3 resonators.

## Gemcutter's Table

The table has 18 ingredient slots and ships 35 cuts. Edit them with CraftTweaker on Forge 1.20.1 and NeoForge 1.21.1, or with a server file at `config/arcanearchives-gemcutting.json` on any version when CraftTweaker is absent. Edits are add, replace and remove operations, limited to 512 per file. An invalid file is ignored as a whole.

## Other items

- Brazier, Invitation, Resignation and Writ.
- Scepter of Manipulation, with a default radius of 150 blocks horizontally.
- Amphora, gems and the Gem Socket.
- Commands `/hive`, `/rebuild_network` and `/brazier`.

## Config

The file is `config/arcanearchives-common.toml`. It holds the Arsenal switch. It also holds the sound settings for the Resonator and the Brazier.

## Thaumaturge

With Thaumaturge on 26.1.2, items get Thaumaturge aspects, Raw Radiant Quartz counts as Praecantatio, Lux and Vitreus at 5 each. Rivertear fills an empty Thaumaturge Crucible with 1,000 mB of water. Raw Quartz Cluster and the Brazier of Hoarding act as infusion stabilizers.

## Versions and requirements

No mods are required. Optional mods are JEI, Curios, Patchouli, Crafting Tweaks, The One Probe, Jade and Occultism storage. CraftTweaker is optional on 1.20.1 and 1.21.1. Botania is optional on 1.20.1, Astral Sorcery on 1.21.1, and Thaumaturge and Automagia on 1.21.1 and 26.1.2. The documented build is 0.2.2-port.8.

| Minecraft | Loader |
|---|---|
| 1.20.1 | Forge 47.4.28 |
| 1.21.1 | NeoForge 21.1.262 |
| 26.1.2 | NeoForge 26.1.2.122 |
| 26.2 | NeoForge 26.2 |
| 26.3 | NeoForge 26.3 |

[CurseForge project](https://www.curseforge.com/minecraft/mc-mods/arcane-archives-unsealed) · [Other ports](index.md)

## Credits and licence

Original mod by **AranaiRa**, **Noobanidus**, **Lirelent** and **Lenyeto**, with Legacy maintenance by kappa_maintainer, under MIT. The guidebook has its own licence file. Port by **Oculifelis**.
