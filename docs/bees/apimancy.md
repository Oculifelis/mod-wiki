# Apimancy

![Apimancy logo](../assets/apimancy-logo.png){ width="128" align=right }

Apimancy adds magical bee species to Complicated Bees. Some produce metals or wax. Others affect nearby creatures, blocks or aura nodes. The 0.9.0 release contains 223 species definitions in the Apimancy namespace and 247 mutation recipes.

## Breed an Iron bee

1. Raise a Common bee and an Industrious bee in [Complicated Bees](index.md). Use one as the princess and the other as the drone.
2. Put an iron block directly below the housing. Keep the colony’s flower and environment requirements satisfied.
3. Breed the pair and inspect the offspring. The Iron mutation has a base chance of 12% when the iron-block condition is met. Keep the parent lines available for another attempt.

## Frames

| Frame | When to use it |
|---|---|
| Magic | Doubles honey and comb output. |
| Resilient | Gives the Magic Frame’s boost and lasts longer. |
| Gentle | Extends queen life and reduces unwanted mutations in a line you want to keep. |
| Metabolic | Raises mutation chance when crossing two lines. |
| Necrotic | Shortens queen life for faster generations. |
| Temporal | Extends queen life to two and a half times its usual length. |
| Oblivion | Ends a queen’s cycle quickly so the housing can be cleared. |

An **Effect Jar** runs a drone’s species effect around the jar outside an apiary. A **Collector’s Bee Ring** carries the effect with the wearer. With Thaumaturge installed, node bees can change nearby aura nodes, the Vis Apiary Booster spends vis on hive performance, and the Apimancer’s Drainer feeds essentia from bees into tubes.

## Pack makers

Species use `data/apimancy/complicated_bees/species/`. Mutation recipes use `data/apimancy/recipe/mutation/`. A pack can override an existing recipe at its shipped path. This is the Iron cross from the NeoForge 26.1.2 release.

`data/apimancy/recipe/mutation/iron_1.json`

```json
{
  "type": "complicated_bees:mutation",
  "chance": 0.12,
  "first": "complicated_bees:common",
  "result": "apimancy:iron",
  "second": "complicated_bees:industrious",
  "conditions": {
    "complicated_bees:block_under": {
      "block": "minecraft:iron_block"
    }
  }
}
```

## Versions and requirements

On 1.21.1 use [Complicated Bees](https://www.curseforge.com/projects/1100137). On 26.1.2 use [Complicated Bees Unofficial](../complicatedbees/index.md).

| Minecraft | Loader | Public build | Required mods |
|---|---|---|---|
| 26.1.2 | NeoForge 26.1.2.71+ | [0.9.0](https://www.curseforge.com/minecraft/mc-mods/apimancy/files/9852075) | Complicated Bees 3.6.2+ |
| 1.21.1 | NeoForge 21.1.259+ | [0.9.0](https://www.curseforge.com/minecraft/mc-mods/apimancy/files/9852065) | Complicated Bees 1.21.1-3.6.2+ |

## Credits and licence

Apimancy is based on Magic Bees by MysteriousAges and contributors. Port by Oculifelis, under WTFPL. Some sprites use Complicated Bees artwork under MIT or unused-textures by Malcolm Riley under CC BY 4.0. Thaumaturge artwork is credited to Leclowndu93150.
