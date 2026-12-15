# Weapon traits

Weapon traits are data. A trait says what a weapon does on a hit, tier by tier. A weapon type gives a set of traits and
base stats to every item in a tag. An assignment adds traits to items or takes them away. All three folders follow
`/reload`, sync to clients for tooltips, and skip a bad file with a log line instead of failing the load.

This is in every build, from Forge 1.20.1 to NeoForge 26.3.

| Folder | What it holds |
|---|---|
| `data/<namespace>/fundamentum/traits/<name>.json` | What a trait does at each tier |
| `data/<namespace>/fundamentum/weapon_types/<name>.json` | Items in a tag, the traits they get and their base stats |
| `data/<namespace>/fundamentum/trait_assign/<name>.json` | Traits added to or removed from items |

## Traits

```json
{
  "colour": "#B02020",
  "tiers": [
    [{"type": "apply_effect", "effect": "fundamentum:bleed", "duration": 100, "chance": 0.25}],
    [{"type": "apply_effect", "effect": "fundamentum:bleed", "duration": 100, "chance": 0.5}]
  ]
}
```

- `tiers` holds one list of effects per tier, from tier 1. A tier above the last one uses the last one.
- A tier may also be an object, `{"effects": [...], "description": "my.lang.key", "args": [...]}`.
- `colour` (or `color`) tints the name in the tooltip. `name` and `description` give other lang keys.
- `show_numeral` set to false hides the tier numeral in the tooltip.
- `weapon_kind` limits every effect of the trait to `melee`, `thrown` or `ranged` hits, or a list of them. An effect
  can carry its own `weapon_kind` too, and then both must allow the hit.
- `needs_mod` is a mod id or a list of them. The file loads only when one of them is present.
- A pack file with the same id is merged over the shipped one. Objects merge and lists replace, so a pack that sets
  `tiers` replaces every tier.

The tooltip shows the name from `trait.<namespace>.<path>`, a tier numeral when the trait has more than one tier, and a
gray line from `trait.<namespace>.<path>.desc.<tier>` (or `.desc`).

`args` on the trait, or on one tier, fills the description's `%s` slots (or `%1$s`, `%2$s`) from the tier's own
numbers, so one lang line serves every tier. Each entry names a field of the tier's effects. `"chance"` reads the first
effect and `"2.chance"` the second. `{"field": "chance", "effect": 1, "scale": 100}` also multiplies the number, here
to show a percent. Numbers keep at most two decimals, and a missing field shows `?`.

```json
{
  "args": [{"field": "chance", "scale": 100}],
  "tiers": [
    [{"type": "apply_effect", "effect": "fundamentum:bleed", "duration": 100, "chance": 0.25}],
    [{"type": "apply_effect", "effect": "fundamentum:bleed", "duration": 100, "chance": 0.5}]
  ]
}
```

With `"trait.mymod.bleed.desc": "%s%% chance to cause bleeding"`, tier 1 reads 25% and tier 2 reads 50%.

### Effects

| Type | Fields | What it does |
|---|---|---|
| `armour_pierce` | `amount` 0 to 1 | Ignores that share of the target's armour reduction |
| `bonus_damage` | `amount`, `multiplier` | Adds flat damage, and the base hit times `multiplier` |
| `attribute` | `attribute`, `amount`, `operation`, `slot` | Adds an attribute modifier to the item |
| `crit_chance` | `chance` 0 to 1 | Chance for a full-strength player swing to crit |
| `crit_damage` | `amount` | Adds to the crit multiplier (vanilla is 1.5) |
| `knockback` | `strength` | Extra knockback away from the attacker, or along the flight of a projectile |
| `apply_effect` | `effect`, `duration`, `amplifier`, `chance`, `to` | Gives an effect to the target, or to the attacker with `"to": "self"` |
| `sweep` | `ratio` | Any item sweeps on a full grounded swing, and sweeping damage ratio goes up |
| `shield_disable` | `seconds` | Puts a blocking shield on cooldown |
| `damage_absorb` | `share` 0 to 1, `durability`, `blocking_only` | Held in the main hand, turns that share of incoming melee damage into durability loss |
| `offhand_penalty` | `amount` 0 to 1 | Cuts damage by that share while the off hand holds anything |
| `ignite` | `seconds` | Sets the target on fire |
| `heal_on_hit` | `amount`, `share` | Heals the attacker a flat amount plus a share of the damage |
| `iframe_cut` | `ticks` | The target can be hit again after that many ticks (vanilla is 20) |
| `run_function` | `function`, `as` | Runs a function as the target, or as the attacker with `"as": "attacker"` |

Effect types without a namespace are `fundamentum:` types. `attribute` and `sweep` modifiers sit on the item, so they
ignore conditions. Effect types from scripts and other mods follow conditions like the shipped ones.
`weapon_kind` works on them as well, so a mod's own effect with `"weapon_kind": "melee"` never runs on a thrown hit.

### Projectiles and thrown weapons

A hit from a projectile or thrown weapon runs the traits of the item that fired or threw it.
A bow or crossbow gives its traits to its arrows. A thrown trident, spear, javelin or snowball uses its own item. A
projectile that names no item runs no traits. A fully drawn arrow counts as a critical hit, and `knockback` pushes
along the projectile's flight. `damage_absorb` still takes melee hits only.

Every hit is one weapon kind. A hit with no projectile is `melee`. A projectile fired from a bow, crossbow or other
launcher is `ranged`. Any other projectile, like a thrown trident or snowball, is `thrown`.

### Conditions

An effect with `"conditions"` runs only when they hold. The field takes one condition, or a list that must all hold.

| Type | Fields | Holds when |
|---|---|---|
| `crit` | | The hit is a critical hit |
| `target_tag` | `tag` | The target is in that entity tag |
| `target_unarmoured` | `max` (default 0), `slot` | The target's armour is at most `max`. With `slot` (one slot or a list), those slots are empty, and `max` counts only when given |
| `from_behind` | `angle` (default 120) | The attacker is behind the target, within that cone. A projectile counts when it flies in from there |
| `ranged` | | The hit came from a projectile or thrown weapon. `{"type": "not", "of": {"type": "ranged"}}` limits an effect to melee |
| `weapon_kind` | `kind` | The hit is that kind, `melee`, `thrown` or `ranged`, or one of a list |
| `mounted` | | The attacker is riding something |
| `sprinting` | | The attacker is sprinting |
| `chance` | `chance` 0 to 1 | A random roll passes |
| `not`, `all`, `any` | `of` | Combines other conditions |

## Weapon types

```json
{
  "items": "#mymod:greatswords",
  "attack_damage": 9,
  "attack_speed": 1.0,
  "attributes": [{"attribute": "minecraft:entity_interaction_range", "amount": 1}],
  "traits": {"fundamentum:sweeping": 3, "fundamentum:two_handed": 2},
  "skip_namespaces": ["othermod"],
  "skip_classes": ["com.othermod.api.HasOwnTraits"],
  "priority": 0
}
```

- `items` is an item id, a `#tag`, or a list of both. Every matching item gets the type, whatever kind of item it is.
- `classes` adds every item whose class is, extends or implements one of those class names. It can stand beside
  `items` or replace it.
- `attack_damage` and `attack_speed` are the totals the tooltip shows. An item with an `item_stats` entry keeps those
  stats instead.
- `attributes` adds modifiers, with the same fields as `item_stats` modifiers.
- `skip_namespaces` leaves out items from those mods. `skip_classes` leaves out items whose class is, extends or
  implements one of those class names.
- `hide_tooltip` set to true hides the trait lines on the type's items. A later type or assignment can set it back.
- Types apply in `priority` order, then by file id. A later type's stats win and its traits are added.
- `needs_mod` works the same as on traits.

## Trait assignments

```json
{
  "items": ["minecraft:trident", "#mymod:spears"],
  "traits": {"fundamentum:reach": 2},
  "remove": ["fundamentum:two_handed"],
  "replace": false,
  "priority": 0
}
```

Assignments run after weapon types, in `priority` order, then by file id. `replace` drops every trait the item had so
far, `remove` drops the listed ones, and `traits` adds or sets tiers. A later file wins on the same trait. A trait id
that no file defines is ignored with a warning. `needs_mod` works the same as on traits. `classes` and `hide_tooltip`
work the same as on weapon types, and an assignment with `classes` needs no `items`.

The same trait can sit on one item twice at different tiers. A key with `#` and a name, like
`"fundamentum:bleed#second": 1`, adds a second copy beside `"fundamentum:bleed": 2`. Both copies run on every hit.
`remove` with the plain id drops every copy, and with the `#` name drops only that one.

## Shipped traits

Armour Piercing, Piercing, Short, Reach, Sweeping, Two-Handed, Weight, Duelist, Backstab, Shield Breaker, Concussive,
Undead Bane, Mounted Charge, Parry and Bleed ship in `data/fundamentum/fundamentum/traits/`. No item has them until a
weapon type or assignment gives them. Bleed uses the Bleeding effect, `fundamentum:bleed`, which deals 1 damage every
2 seconds through armour and ticks twice as often per level.

## Spartan Weaponry

With Spartan Weaponry or Spartan Weaponry Unofficial installed, the built-in `fundamentum:spartan_traits` pack turns on.
It gives a weapon type to each Spartan weapon tag (daggers, longswords, halberds and the rest). Items that already carry
Spartan's own traits are left out with `skip_classes`, so the same weapon never gets both. Weapons from other mods that
are in those tags get the traits. The pack can be turned off in the pack list like any other.

## Scripts

A script can add effect types:

```js
Fundamentum.traitEffect("mypack:shock", function (hit, params) {
  hit.setDamage(hit.getDamage() + params.number("amount", 1))
})
```

An effect with `"phase": "damage"` runs while the hit's damage can still change. The default, `"post"`, runs after the
hit lands. `params` reads the effect's own fields with `number`, `text` and `flag`. A trait file may
name a script type that registers later, and the type is looked up at the next hit.

## Reading traits from code

`Traits.active(stack)` lists an item's traits with their tiers, after weapon types, assignments and pack overrides.
`Traits.active(stack, id)` gives one trait or null (the first copy when there are two), and `Traits.effects(stack, type)` lists every effect of one type
on the item. Each `Trait.Effect` gives its `type()`, a copy of its fields with `json()`, and `test(hit)` for its
conditions.

A mod that runs its own code for an effect type can register a type that does nothing and look it up on each hit.
`Traits.holding(hit, type)` returns the effects of that type on the hit's weapon whose conditions hold. `Hit.of(holder,
target, weapon, source, crit, damage)` builds a hit for that check, and it is ranged when the source's direct entity is
a projectile. `hit.kind()` and `hit.getWeaponKind()` give the hit's weapon kind.

## Minecraft 1.20.1

Traits work the same on Forge 1.20.1, with a few differences in how the game handles them:

- `sweep` adds its own sweeping damage, since 1.20.1 has no sweeping ratio attribute.
- `minecraft:entity_interaction_range` and `minecraft:block_interaction_range` in weapon types and trait attributes
  read as Forge's entity and block reach.
- A `target_tag` condition naming `minecraft:undead` also matches every undead mob.
- `armour_pierce` raises the hit's damage to make up for the armour it ignores.
- Post effects run before the game's own knockback.
- Arrows on 1.20.1 do not keep the bow that fired them. An arrow that joins the world with a living owner takes the
  bow or crossbow that owner is using or holding. A mod that fires its own projectiles can name the item with
  `Traits.firedFrom(projectile, stack)`.
