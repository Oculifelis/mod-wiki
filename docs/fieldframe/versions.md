# Versions

| Minecraft | Loader | Fieldframe | Frameworks | Fieldframe needed by Frameworks | Transit | Fieldframe needed by Transit |
|---|---|---|---|---|---|---|
| 26.3 | NeoForge 26.3.0.76+ | 0.4.1 | 0.1.7 | 0.3.7+ | 0.3.0 | 0.4.1+ |
| 26.2 | NeoForge 26.2.0.57+ | 0.4.1 | 0.1.7 | 0.3.7+ | 0.3.0 | 0.4.1+ |
| 26.1.2 | NeoForge 26.1.2.71+ | 0.4.1 | 0.1.7 | 0.3.4+ | 0.3.0 | 0.4.1+ |
| 1.21.1 | NeoForge 21.1.262+ | 0.4.1 | 0.1.7 | 0.3.6+ | 0.3.0 | 0.4.1+ |
| 1.20.1 | Forge 47+ | 0.4.1 | 0.1.7 | 0.3.6+ | 0.3.0 | 0.4.1+ |

Fieldframe requires [Fundamentum](../fundamentum/index.md) 1.30.0+ and [Metallurgy: Recast](../metallurgy/index.md) 1.4.4+ (1.4.5+ on 26.3). All five Frameworks packages identify themselves as 0.1.7 in the mod list.

## Fieldframe 0.4.1

Shift-click sends fuel to the correct generator lane. Generators show a burn bar, locked Workshop lanes have a label, and addons can put buttons and indicator lamps on module faces.

### Frameworks 0.1.7

Adds builds for 26.2 and 26.3. Pattern Controllers run multiblock machines that a datapack or KubeJS script defines.
Plasma Injectors take their fuel from tags, deuterium and Ender Alloy dust by default. JEI shows which machine makes
the Deuterium bucket.

### Fieldframe 0.4.0

Adds the Field Coil, a module that powers nearby machines without cables, and the Field Receiver, which takes
power from a Field Coil field. More Field Coils on one machine make the field wider. Holding the Configurator shows
the field's edges. The coil's RF per tick and field width can be changed with datapacks ([Tuning keys](tuning.md)).

### Fieldframe 0.3.9

Adds builds for 26.2 and 26.3. Modules, the Configurator and Frame Bolts reach a chassis face that touches another chassis: click near the edge of the visible face beside the join. The Exchanger has a settings screen, keybinds, a size display and a block outline. Ender Tank contents show in Jade. Machine recipes use more Metallurgy metals. Exchanger ranges and modes and the Tag Unifier's mod order can be changed with datapacks ([For pack makers](pack-makers.md)). Large factories run faster.

### Transit 0.2.1 for 1.21.1 and 1.20.1

Adds the same tubes, stations, curves and Tube Drive as on 26.1.2.

### Fieldframe 0.3.7 and Frameworks 0.1.6

Fundamentum is required. Using a machine opens the Workshop, a smaller screen with tabs for each face and for routing. The full editor still opens from there. The Heater gives Slag (10%) when it smelts ores and raw ores. Fluid Armor pair effects can be changed with datapacks on every edition. Each fluid bucket shows in JEI which machines make its fluid. Frameworks adds a JEI page for the Arc Furnace's alloys.

### Transit 0.2.1 on 26.1.2

Adds the round-3 look, a gunmetal frame with cyan light lines. The code is now LGPL-3.0-or-later.

### Fieldframe 0.3.5 and 0.1.3, Frameworks 0.1.5 and 0.1.4

Fixes the full-bright fluid layer on buckets so molten fluids show under shaders. Oculifelis's own artwork is LGPL-3.0-or-later.

### Fieldframe 0.3.4 and 0.1.2, Frameworks 0.1.4 and 0.1.3

Fluids can be placed in the world.

### 0.3.3 on 26.1.2, 0.1.1 on 1.21.1 and 1.20.1

New looks for the molten fluids.
