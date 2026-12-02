# Flora Ferox

![Flora Ferox logo](../assets/floraferox_logo.png){ width="140" align=right }

36 plant creatures across the Overworld, the Nether and the End. You grow and splice herbs and brew from them, then
fight what they wake with bows, arbalests, seed guns, throwables, whips, sceptres and cleavers.

The source code is on GitHub at [FloraFerox-Source](https://github.com/Oculifelis/FloraFerox-Source).

**Requires** [Fundamentum](../fundamentum/index.md) and [Curios](https://www.curseforge.com/projects/309927). **Optional:** [JEI](https://www.curseforge.com/projects/238222), for the Grafting Bench splices, the
brews and info pages.

**Optional:** [Boss Checklist](https://www.curseforge.com/projects/1355708) for tracking bosses.

| Minecraft | Loader | Public build | Required mods |
|---|---|---|---|
| 26.3 | NeoForge 26.1.2.71+ | [1.23.0](https://www.curseforge.com/minecraft/mc-mods/flora-ferox/files/9788005) | Fundamentum 2.0.0+, Curios 15.0.0+ |
| 26.2 | NeoForge 26.1.2.71+ | [1.23.0](https://www.curseforge.com/minecraft/mc-mods/flora-ferox/files/9787999) | Fundamentum 2.0.0+, Curios 15.0.0+ |
| 26.1.2 | NeoForge 26.1.2.71+ | [1.23.0](https://www.curseforge.com/minecraft/mc-mods/flora-ferox/files/9788016) | Fundamentum 2.0.0+, Curios 15.0.0+ |
| 1.21.1 | NeoForge 21.1.259+ | [1.23.0](https://www.curseforge.com/minecraft/mc-mods/flora-ferox/files/9788014) | Fundamentum 2.0.0+, Curios 9.0.0+ |
| 1.20.1 | Forge 47+ | [1.23.0](https://www.curseforge.com/minecraft/mc-mods/flora-ferox/files/9788009) | Fundamentum 2.0.0+, Curios 5.0.0+ |

In 1.20.0, the seed guns fire glowing seeds again, there are four throwables, and the wings leave a trail of leaves, embers or frost. In 1.19.0, the Briar King and Crimson Behemoth take on different appearances by biome, and the Thorn Matriarch has a new body. See [Boss appearances](bestiary.md#boss-appearances).

[CurseForge project](https://www.curseforge.com/projects/1788773)

[Flora Ferox downloads](https://www.curseforge.com/projects/1788773/files) are available for all five targets above.

## The four families

Every creature, herb, weapon and charm belongs to one of four herb families. Each family takes full damage from one
kind of damage, and half from every other kind. Untyped damage, such as fire and falling, is not scaled.

| Picture | Family | Herb | Weak to | Weapon line |
|---|---|---|---|---|
| ![Pulseroot](img/pulseroot.png){ .mc-icon } | **Pulse**{ #pulse } | Pulseroot | ranged | bows and arbalests |
| ![Duskpetal](img/duskpetal.png){ .mc-icon } | **Dusk**{ #dusk } | Duskpetal | magic | sceptres |
| ![Moonwisp](img/moonwisp.png){ .mc-icon } | **Moon**{ #moon } | Moonwisp | summons | whips |
| ![Mirecap](img/mirecap.png){ .mc-icon } | **Mire**{ #mire } | Mirecap | melee | cleavers |

The [bestiary](bestiary.md) lists every creature with its family, stats, moves and drops.

## How it plays

1. **Pick a flower.** Picking a sunflower (Pulse), a rose, poppy, peony or pink tulip (Dusk), a blue orchid or
   cornflower (Moon), or a lily pad, moss or mangrove propagule (Mire) has a 1 in 6 chance of waking that family's
   first monster.
2. **Splice a herb.** At the ![Grafting Bench](img/grafting_bench.png){ .mc-icon .mc-inline } **Grafting Bench**{ #grafting-bench }, splice wheat seeds with that flower to get the family's herb seeds.
   Splice those with an ![Ember Graft](img/ember_graft.png){ .mc-icon .mc-inline } **Ember Graft** for the burning strain, then with a ![Rime Graft](img/rime_graft.png){ .mc-icon .mc-inline } **Rime Graft** for the frozen strain.
3. **Grow and pick it.** Herbs grow on farmland like any crop. Picking a grown herb always wakes a monster: the common
   herb wakes its family's first monster, and the burning and frozen strains wake the [hunters](bestiary.md#the-hunters).
4. **Spend the drops.** Tokens, trophies and grafts buy and craft better gear.

The **Weedwarden**{ #weedwarden } is a villager who works at the Grafting Bench. She trades seeds, grafts, pellets, charms and weapons
for tokens and trophies. The three ![Grower's Almanac I](img/growers_almanac_1.png){ .mc-icon .mc-inline }![Grower's Almanac II](img/growers_almanac_2.png){ .mc-icon .mc-inline }![Grower's Almanac III](img/growers_almanac_3.png){ .mc-icon .mc-inline } **Grower's Almanac** books explain each step: the first is crafted, and the
Weedwarden sells the other two.

## Brewing

Each herb brewed into an Awkward Potion gives its family's drink: twelve in all, with splash, lingering and arrow
versions. Each boosts its family's damage type and adds a vanilla effect to go with it. The burning strains add fire
resistance, and the frozen strains add one more effect.

## Gear

Every weapon line has three tiers: a plain one, a burning one that sets targets alight, and a frozen one that slows
and chills them. Each later tier is crafted from the one before, with herbs, a graft and the family's trophy.

| Picture | Line | What it does |
|---|---|---|
| ![Mirecap Cleaver](img/mirecap_cleaver.png){ .mc-icon } ![Flare Cleaver](img/flare_cleaver.png){ .mc-icon } ![Rime Cleaver](img/rime_cleaver.png){ .mc-icon } | **Cleavers (melee)**{ #cleavers-melee } | Right click sends a slash flying a few blocks. |
| ![Dusk Sceptre](img/dusk_sceptre.png){ .mc-icon } ![Ember Sceptre](img/ember_sceptre.png){ .mc-icon } ![Rime Sceptre](img/rime_sceptre.png){ .mc-icon } | **Sceptres (magic)**{ #sceptres-magic } | Left click casts petal bolts. Right click is the tier's support: Dusk Bloom heals you and allies within 4 blocks, Ember Ward rings you in fire and makes you fireproof, Rime Shell gives Resistance and Absorption and freezes hostiles near you. |
| ![Pulse Pistol](img/pulse_pistol.png){ .mc-icon } ![Seed Pellet](img/seed_pellet.png){ .mc-icon } | **Seed guns (ranged)**{ #seed-guns-ranged } | One-handed pistols that fire glowing seeds, using Seed Pellets, on left click. The Pulse Pistol fires a green seed, the Scorch Spitter a charred ember seed and the Rime Repeater a frosted one. They have their own enchantments: Heartsight, Seed Hopper, Weedkiller, Quickdraw, Bloom Shot, Heartmend and Infinity. |
| ![Runed Seed](img/runed_seed.png){ .mc-icon } ![Spore Flask](img/spore_flask.png){ .mc-icon } ![Leafrang](img/leafrang.png){ .mc-icon } ![Thorn Javelin](img/thorn_javelin.png){ .mc-icon } | **Throwables**{ #throwables } | Runed Seed bursts into a rune ring that shoves and slows. Spore Flask sets things alight and leaves a poison cloud. The Leafrang hits again on the way back. The Thorn Javelin sticks and roots what it hits. |
| ![Moonwisp Whip](img/moonwisp_whip.png){ .mc-icon } ![Moonflare Whip](img/moonflare_whip.png){ .mc-icon } ![Moonrime Whip](img/moonrime_whip.png){ .mc-icon } | **Whips (summon or melee)**{ #whips-summon-or-melee } | Fundamentum cord whips. Your pets attack whatever the whip hits. A whip hit counts as summon or melee, never both at once. |
| ![Heartstring Bow](img/heartstring_bow.png){ .mc-icon } ![Scorchstring Bow](img/scorchstring_bow.png){ .mc-icon } ![Rimestring Bow](img/rimestring_bow.png){ .mc-icon } | **Bows (ranged)**{ #bows-ranged } | Heartstring, Scorchstring and Rimestring. A full draw leaves a heart seed in what it hits, which bursts 0.75 seconds later for 4, 5 or 6 damage within 2.5 blocks. The Scorchstring's burst sets things alight, the Rimestring's slows and chills them. |
| ![Pulse Arbalest](img/pulse_arbalest.png){ .mc-icon } ![Scorch Arbalest](img/scorch_arbalest.png){ .mc-icon } ![Rime Arbalest](img/rime_arbalest.png){ .mc-icon } | **Arbalests (ranged)**{ #arbalests-ranged } | Crossbows whose bolt pierces one mob and roots the first it hits. The Scorch Arbalest sets the rooted mob alight, the Rime Arbalest slows and chills it. |
| ![Mirecap Grapple](img/mirecap_grapple.png){ .mc-icon } ![Dusk Tendril](img/dusk_tendril.png){ .mc-icon } ![Pulse Hook](img/pulse_hook.png){ .mc-icon } ![Moonwisp Grapnel](img/moonwisp_grapnel.png){ .mc-icon } | **Grappling hooks**{ #grappling-hooks } | One for every weapon, worn in the hook slot and fired with H. Mire grapples pull hardest, Dusk tendrils hang in the air on a miss, Pulse hooks reach furthest, Moon grapnels hold you still. |
| ![Leafwing](img/leafwing.png){ .mc-icon } ![Emberwing](img/emberwing.png){ .mc-icon } ![Rimewing](img/rimewing.png){ .mc-icon } | **Wings**{ #wings } | Leafwing, Emberwing and Rimewing, each flying further than the last. In flight they shed leaves, embers or frost and make their own sound. |
| ![Leafguard Plate](img/leafguard_plate.png){ .mc-icon } ![Emberbark Plate](img/emberbark_plate.png){ .mc-icon } ![Rimebark Plate](img/rimebark_plate.png){ .mc-icon } | **Armour**{ #armour } | Leafguard, Emberbark and Rimebark. Each set has four helmets, one per damage type. Sets add no damage or critical chance: the helmet decides the set effect (twelve in all, each on its helmet's tooltip), and Rimebark adds a class perk: the melee helmet gives Speed and 20% faster swings and Cleaver slashes, the ranged one winds bows and crossbows 20% faster, the magic one makes sceptres and guns recover 20% faster, and the summon one strengthens your pets nearby. |
| ![Pulse Charm](img/pulse_charm.png){ .mc-icon } ![Dusk Charm](img/dusk_charm.png){ .mc-icon } ![Moon Charm](img/moon_charm.png){ .mc-icon } ![Mire Charm](img/mire_charm.png){ .mc-icon } | **Charms**{ #charms } | A charm for each family, and one for each hunter's trophy. Each adds to its family's damage; the trophy charms add a small effect too. Worn in a Curios charm slot or carried. |
| ![Peace Lily Charm](img/peace_lily_charm.png){ .mc-icon } | **Peace Lily Charm**{ #peace-lily-charm } | Every Flora Ferox creature leaves you alone until you strike it. |

## Built on Fundamentum

The wings, grappling hooks and whips are [Fundamentum](../fundamentum/index.md)'s, and so are the slots they go in.
Wings go in the wings slot and lift you for their flight time, then glide. Hooks go in the hook slot and fire with
**H**. Whips swing Fundamentum's cord, where the tip hits hardest and cracks for a crit. The guns and bows also use
Fundamentum's poses for how they're held. The submitted 1.20.0 jars contain three wing definitions, twelve hook definitions, four thrown-weapon definitions and one spore reaction.

| Picture | Wings | Flight time | Rise speed | Air speed | Glide fall |
|---|---|---|---|---|---|
| ![Leafwing](img/leafwing.png){ .mc-icon } | **Leafwing**{ #leafwing } | 1.5 s | 0.35 | x1.0 | 0.15 |
| ![Emberwing](img/emberwing.png){ .mc-icon } | **Emberwing**{ #emberwing } | 2.25 s | 0.42 | x1.15 | 0.12 |
| ![Rimewing](img/rimewing.png){ .mc-icon } | **Rimewing**{ #rimewing } | 3 s | 0.5 | x1.3 | 0.09 |

| Picture | Hook | Family | Range | Pull | Out at once | Special |
|---|---|---|---|---|---|---|
| ![Pulse Hook](img/pulse_hook.png){ .mc-icon } | **Pulse Hook**{ #pulse-hook } | Pulse | 26 | 0.9 | 1 | |
| ![Scorch Hook](img/scorch_hook.png){ .mc-icon } | **Scorch Hook**{ #scorch-hook } | Pulse | 30 | 1.05 | 1 | |
| ![Rime Hook](img/rime_hook.png){ .mc-icon } | **Rime Hook**{ #rime-hook } | Pulse | 34 | 1.2 | 1 | |
| ![Dusk Tendril](img/dusk_tendril.png){ .mc-icon } | **Dusk Tendril**{ #dusk-tendril } | Dusk | 18 | 0.8 | 1 | hangs in the air 1.5 s on a miss |
| ![Ember Tendril](img/ember_tendril.png){ .mc-icon } | **Ember Tendril**{ #ember-tendril } | Dusk | 22 | 0.95 | 1 | hangs 2 s |
| ![Rime Tendril](img/rime_tendril.png){ .mc-icon } | **Rime Tendril**{ #rime-tendril } | Dusk | 26 | 1.1 | 1 | hangs 2.5 s |
| ![Moonwisp Grapnel](img/moonwisp_grapnel.png){ .mc-icon } | **Moonwisp Grapnel**{ #moonwisp-grapnel } | Moon | 18 | 0.75 | 2 | holds you still |
| ![Moonflare Grapnel](img/moonflare_grapnel.png){ .mc-icon } | **Moonflare Grapnel**{ #moonflare-grapnel } | Moon | 22 | 0.9 | 2 | holds you still |
| ![Moonrime Grapnel](img/moonrime_grapnel.png){ .mc-icon } | **Moonrime Grapnel**{ #moonrime-grapnel } | Moon | 26 | 1.05 | 2 | holds you still |
| ![Mirecap Grapple](img/mirecap_grapple.png){ .mc-icon } | **Mirecap Grapple**{ #mirecap-grapple } | Mire | 15 | 1.1 | 3 | |
| ![Flare Grapple](img/flare_grapple.png){ .mc-icon } | **Flare Grapple**{ #flare-grapple } | Mire | 19 | 1.25 | 3 | |
| ![Rime Grapple](img/rime_grapple.png){ .mc-icon } | **Rime Grapple**{ #rime-grapple } | Mire | 23 | 1.4 | 3 | |

Fundamentum's `whips.flatHandles` option (`config/fundamentum-client.toml`) draws the whips in hand as flat icons.

## For pack makers

Creature spawns are standard NeoForge biome modifiers (`data/floraferox/neoforge/biome_modifier/`), so a datapack can
move or remove them. The chance of a picked flower waking a monster is the config value `verdureHarvestChance`.

The wings and hooks are Fundamentum data, so a datapack can retune them by putting a file at the same path. Fundamentum
merges files field by field, so a file needs only the fields it changes.

| What | Path | Format |
|---|---|---|
| Wings | `data/floraferox/fundamentum/wings/<name>.json` | [Wings](../fundamentum/datapack/wings.md) |
| Hooks | `data/floraferox/fundamentum/hooks/<name>.json` | [Hooks](../fundamentum/datapack/hooks.md) |
| Throwables | `data/floraferox/fundamentum/thrown/<name>.json` | [Thrown weapons](../fundamentum/datapack/weapon-tuning.md#thrown-weapons) |
| Spore flash | `data/floraferox/fundamentum/element_reaction/spore_flash.json` | [Element reactions](../fundamentum/datapack/elements.md) |
| Whips | `data/floraferox/fundamentum/whips/<name>.json` (none ship; a file keyed by `item` overrides a whip's tuning) | [Whips](../fundamentum/datapack/whips.md) |

## Credits

By Oculifelis: code, design and art. Inspired by Violent Verdure, the Terraria mod by Violytta Ran.

| By | Work | Licence | Used for |
|---|---|---|---|
| Rhodox | Painterly Pack | used with permission | |
| Malcolm Riley | [Unused Textures](https://github.com/malcolmriley/unused-textures) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | recoloured |
| TriQue06 | Mythic Upgrades | MIT | the base of the armour |

**Licence:** LGPL-3.0-or-later. Third-party art keeps the terms above.

## Grotto lairs and block effects

The 1.23.0 Field Guide lists mob health and drops. Pack makers can also change the three grotto lairs and four block-effect definitions shipped on NeoForge 26.1.2. Put an override at the same path as the original file.

### Bloomback’s lair

`data/floraferox/fundamentum/grotto_lairs/bloomback.json`

```json
{
  "boss": "floraferox:bloomback",
  "biome": "floraferox:flower_grotto",
  "offering": "floraferox:blossom_offering",
  "regrow_ticks": 72000,
  "needs_offering": true,
  "enraged_phases": [
    "enraged"
  ],
  "enraged_speed": 0.25,
  "enraged_damage": 0.3
}
```

| Field | Meaning |
|---|---|
| `boss`, `biome` | Entity and biome for the lair. |
| `needs_offering`, `offering` | Whether an offering is required and which item to bring. |
| `regrow_ticks` | Regrowth delay in game ticks. |
| `enraged_phases`, `enraged_speed`, `enraged_damage` | Phase names and the associated speed and damage tuning. |

### Bog Reed

`data/floraferox/fundamentum/grotto_effects/bog_reed.json`

```json
{
  "block": "floraferox:bog_reed",
  "effects": [
    {
      "effect": "minecraft:slowness",
      "duration": 60,
      "amplifier": 1
    }
  ],
  "every": 20
}
```

The `block` selects the plant. Each entry in `effects` gives a status effect, a duration in ticks and a zero-based amplifier. `every` sets the interval in ticks. The Bog Reed applies Slowness II for 60 ticks at 20-tick intervals.
