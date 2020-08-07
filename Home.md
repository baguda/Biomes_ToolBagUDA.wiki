````
## **What is this for?**
This is a small toolkit for modders working on biomes. I designed it while working on a mod, and I thought it might be useful for people who like to design their own mods.
On it's own, this mod does nothing. It consists of two new defs that give biome designers power over the minerals on their biomes.

## **What can it do?**
This mod contains two new defs: TileSetterDef and RockSetterDef, which allow biome designers to control which minerals will be in their custom made biomes via xml.
TileSetterDef - This allows you to straight up search a specified biome for a tile or a mineral and then replace them with a like tile or mineral. For example, you can specify that your new custom biome will never have the traditional five minerals and will instead have your two new custom minerals.
RockSetterDef - This allows you to specify what kinds of minerals will spawn in a biome and whether or not that mineral is exclusive to that biome. You can specify a biome and then list out the minerals that will spawn there. You can also specify whether or not the minerals on the list will spawn only on that biome.

## **How does it work?**
The TileSetterDef is using a map comp to scan the maps as they are generated and manually swapping the items on the list.
The RockSetterDef is a harmony patch that overrides the worldgen and scans the biomes as they are being created and specifies minerals from the list to the biomes.

## **How do I use it?**
Two new defs are available in xml: 
Biome_ToolBagUda.TileSetterDef and Biome_ToolBagUda.RockSetterDef you can check out the mod for examples.