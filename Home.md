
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
<Biome_ToolBagUda.TileSetterDef>
		<defName>testTileSetter</defName>
		<biomeDef>RockMoonBiome</biomeDef>
		<Pairs> <!-- Use this to swap terrains -->
			<li>
				<targetDef>Sandstone_Rough</targetDef>
				<swapDef>BiomesNEO_MoonstoneRock_Rough</swapDef>
			</li>
		</Pairs>
		<thingPairs>  <!-- Use this to swap things* -->
			<li>
				<targetDef>Sandstone</targetDef>
				<swapDef>BiomesNEO_MoonstoneRock</swapDef>
			</li>
		</thingPairs>				
</<Biome_ToolBagUda.TileSetterDef>>

*I advise that you only swap very similar things. Swapping out thingdefs is a risky procedure and it can have unforeseen consequences. Even similar objects can give problems. For example, swapping out chunk types may spawn hundreds of chunks on your map. Trying to swap things like pawns and items has never been tested. You have been warned.

<Biome_ToolBagUda.RockSetterDef>
<defName>testRockSetter</defName>
	<RockDefNames> <!-- Set the minerals that are allowed to appear in this biome -->
		<li>Sandstone</li>
	</RockDefNames>
	<BiomeDefNames>
	<li>Desert</li> <!-- Set the biome that is being targetted -->
	</BiomeDefNames>
<onlyRocksInBiome>true</onlyRocksInBiome> <!-- If set to true then will prevent the minerals from being spawned in any other biome -->
</Biome_ToolBagUda.RockSetterDef>