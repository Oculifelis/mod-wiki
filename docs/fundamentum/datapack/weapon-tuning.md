# Weapon tuning

These examples come from built jars: Flora Ferox 1.20.0 submitted with Fundamentum 1.28.0, and Arcana Varia 0.8.0 for NeoForge 26.1.2. See [Versions](../versions.md) for public availability.

## Thrown weapons

Flora Ferox ships four definitions under `data/floraferox/fundamentum/thrown/`. A datapack can replace the matching file. For example, `leafrang.json` contains:

```json
{
  "item": "floraferox:leafrang",
  "throw_speed": 1.4,
  "damage": 5,
  "pierce": 1,
  "returns": {
    "range": 14,
    "hits_on_return": true
  },
  "spin": "flat",
  "spin_speed": 40
}
```

`item` identifies the item. This Leafrang has damage 5, throw speed 1.4, pierces one target, returns at range 14 and can hit on the return. The other submitted definitions show a consumable that breaks on impact (`runed_seed` and `spore_flask`) and a recoverable projectile that sticks (`thorn_javelin`).

## Scythes

Arcana Varia 0.8.0 ships four definitions under `data/arcanavaria/fundamentum/scythes/`. For example, `thaumium_scythe.json` contains:

```json
{
  "item": "arcanavaria:thaumium_scythe",
  "damage": 7,
  "reach": 4,
  "moves": {
    "sweet_spot": {},
    "backswing": {}
  }
}
```

The four files set damage and reach and name the available moves. The Void and Exanimator files also set `harvest_souls.heal_per_soul` to 1. The Elemental file maps `crescent_wave` to `sneak_use`. Copy the matching file and change the values you want to retune.

## Flail kinds and materials

Fundamentum 2.1.0 on NeoForge 26.1.2 ships six flail kinds and eleven materials. To change one, put a JSON file at the same path in a datapack. The kind sets the head and chain geometry. The material sets motion, contact effects, colours and sound.

### Ball and chain

`data/fundamentum/fundamentum/flail_kinds/ball_and_chain.json`

```json
{
  "head_count": 1,
  "chain_length": 2.4,
  "chain_segments": 9,
  "impact_radius": 0.6
}
```

| Field | Meaning |
|---|---|
| `head_count` | Number of heads. |
| `chain_length`, `chain_segments` | Length of the chain and the number of segments along it. |
| `impact_radius` | Radius around a head impact. |

### Bone material

`data/fundamentum/fundamentum/flail_materials/bone.json`

```json
{
  "head_mass": 0.7,
  "inertia": 0.8,
  "stiffness": 0.25,
  "damping": 0.07,
  "bounce": 0.35,
  "impact": {
    "effects": [
      {
        "id": "minecraft:weakness",
        "seconds": 3,
        "amplifier": 0
      }
    ]
  },
  "sound": "minecraft:entity.skeleton.hurt",
  "head_color": "#E3DCC2",
  "chain_color": "#B8B094"
}
```

| Field | Meaning |
|---|---|
| `head_mass`, `inertia` | Weight and resistance to changes in motion. |
| `stiffness`, `damping`, `bounce` | Chain response, loss of motion and rebound. |
| `impact.effects` | Effects on contact, with duration in seconds and zero-based amplifier. |
| `sound`, `head_color`, `chain_color` | Sound event and colours of the head and chain. |
