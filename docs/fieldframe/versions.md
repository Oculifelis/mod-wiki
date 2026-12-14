# Versions

| Minecraft | Loader | Fieldframe | Frameworks package | Transit |
|---|---|---|---|---|
| 26.3 | NeoForge 26.3.0.76 or newer | 0.4.3 | 0.1.8 | 0.3.1 |
| 26.2 | NeoForge 26.2.0.57 or newer | 0.4.3 | 0.1.8 | 0.3.1 |
| 26.1.2 | NeoForge 26.1.2.71 or newer | 0.4.3 | 0.1.8 | 0.3.1 |
| 1.21.1 | NeoForge 21.1.262 or newer | 0.4.3 | 0.1.8 | 0.3.1 |
| 1.20.1 | Forge 47 or newer | 0.4.3 | 0.1.8 | 0.3.1 |

Fieldframe needs [Metallurgy: Recast](../metallurgy/index.md) 1.4.4 or newer (1.4.5 or newer on 26.3) and [Fundamentum](../fundamentum/index.md) 2.3.0 or newer. Frameworks 0.1.8 needs Fieldframe 0.4.2 or newer.

### Fieldframe 0.4.3 and Frameworks 0.1.8

Adds the Rolling Machine, a module that runs Railcraft Reborn rolling recipes on 1.20.1, 1.21.1 and 26.1.2. Adds the
Bundled Port on 1.20.1 and 1.21.1, which links a MoreRed or Project Red bundled cable to a chassis. A chassis has 16
signal channels, one per cable color. Modules also run Occultism crushing, AE2 Inscriber, EvilCraft Blood Infuser,
Integrated Dynamics squeezer and Growthcraft press and Brew Kettle recipes. The Centrifuge spins Complicated Bees,
Magic Bees and Career Bees combs. The Press has a fluid output tank. Frameworks adds the Alveary, a 3x3x3 bee house for
Complicated Bees on 1.21.1, 26.1.2 and 26.2.

### Fieldframe 0.4.2

Adds Railcraft Reborn support on 1.20.1, 1.21.1 and 26.1.2. The Crusher runs Railcraft rock crusher recipes and the
Heater runs its blast furnace recipes. A datapack table picks which other mods' machine recipes Fieldframe modules also
run. Needs Fundamentum 2.3.0 or newer.

### Fieldframe 0.4.1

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
