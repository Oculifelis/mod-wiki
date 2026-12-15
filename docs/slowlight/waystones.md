# Waystones and Nightfall

## Waystones

Set a Twin Pearl into a Waystone. It keeps one half and gives you the other. Put that half into a second Waystone to pair them. Each shipment costs a Chorus Pearl and can carry one stack. A shipment takes in-game days to arrive, and a pair can carry one shipment at a time.

| Picture | Item | What it does |
|---|---|---|
| ![Chorus Pearl](img/chorus_pearl.png){ .mc-icon } | Chorus Pearl | A Waystone burns one for every stack it sends. Two left on the ground together fuse into a Twin Pearl in about a minute. |
| ![Twin Pearl](img/twin_pearl.png){ .mc-icon } | Twin Pearl | Links a pair of Waystones. |
| ![Half Pearl](img/half_pearl.png){ .mc-icon } | Half Pearl | The half the first Waystone gives back. Set it in a second Waystone to pair them. A broken stone drops one that points to its twin. |
| ![Unfalling Feather](img/unfalling_feather.png){ .mc-icon } | Unfalling Feather | Carry it to drift downward. Sneak to drop at normal speed. |
| ![Wandering Apple](img/wandering_apple.png){ .mc-icon } | Wandering Apple | Eat it to rise to the open sky. |

### Transit recipes

These changes happen when the right item travels along the right route. JEI also shows the routes.

| From | To | Send | Receive |
|---|---|---|---|
| Any | Nether | Red Stained Glass | Crimson Mosaic Glass |
| End | Overworld | Stone Bricks | Hollowstone |
| Any | Nether | Orange Stained Glass | Magma Mosaic Glass |
| Any | Nether | Light Blue Stained Glass | Soul Mosaic Glass |
| Overworld | End | Glass | Starglass |
| Nether | End | Candle | Starwick Candle |
| End | Nether | Glass | Tinted Glass |
| End | Any | Feather | Unfalling Feather |
| End | Overworld | Apple | Wandering Apple |
| Any | Nether | Cyan Stained Glass | Warped Mosaic Glass |

### To build with

Nine Chorus Pearls make a Block of Chorus Pearl, and it crafts back into nine. A pearl ringed with iron nuggets makes a Pearl Lantern, and sneak-using one changes its cage. A pearl between two iron nuggets makes four Pearl Chains. Polished deepslate makes two Display Pedestals, which hold one item on show.

Stone bricks shipped from the End arrive as Hollowstone, which has stairs, slabs and walls. Stained glass shipped to the Nether comes in four colors of Mosaic Glass (crimson, warped, soul and magma), and a stonecutter cuts Mosaic Glass into Rose Glass and Rose Glass into Lattice Glass, and back the other way.

## Nightfall

| Picture | Feature | What it does |
|---|---|---|
| | Cheese Wheel | Age a milk bucket for seven days in a dark kiln, then place the wheel and eat it a wedge at a time. |
| | Moon and cellar recipes | Some recipes need a full or new moon, dark conditions or a cold biome. Amber Draught, Cider and Lanternwine age faster in a dark cellar. See [Kiln recipes](recipes.md). |
| | Moondial | Put it under open sky and read the moon phase with a comparator. |
| ![Letter to Later](img/letter_to_later.png){ .mc-icon } | Letter to Later | Seal a signed book with honeycomb for 1 to 365 in-game days. The book stays sealed until the wait is over. |
| | Moths | Gather around the Slowlight Lantern and ripe Lanternfruit. |

## For pack makers

Transit recipes use <code>slowlight:transit</code> under <code>data/slowlight/recipe/transit/</code>. Each recipe has an <code>ingredient</code>, a <code>result</code> and <code>from</code> and <code>to</code> dimensions. Use <code>"any"</code> for an unrestricted end of the route. On Forge 1.20.1, use <code>recipes/</code> and add KubeJS transit recipes with <code>event.custom</code>.
