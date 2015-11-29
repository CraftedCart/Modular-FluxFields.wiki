Crystal Refinery
================

> The info in this page is up to date as of v1.0-Alpha2 Development [(Commit 38 `87290d4`)](https://github.com/CraftedCart/Modular-FluxFields/commit/87290d4243fbaa131b580a661259a9996ec7aa87)

#### Goto
[Quick Stats](#quickStats) | 
[Crafting Recipe](#craftingRecipe) | 
[Info](#info) | 
[Processing](#processing) | 
[GUI](#gui)

<a name="quickStats"></a>
### Quick Stats
<table>
	<tr>
		<th>Stat</th>
		<th>Info</th>
	</tr>
	<tr>
		<td>Texture</td>
		<td><img src="http://i.imgur.com/A9oFRGs.png" title="Crystal Refinery"></td>
	</tr>
	<tr>
		<td>Unlocalised Name</td>
		<td>mff:crystalRefinery</td>
	</tr>
	<tr>
		<td>Localised Name (en_US)</td>
		<td>Crystal Refinery</td>
	</tr>
	<tr>
		<td>Hardness</td>
		<td>6</td>
	</tr>
	<tr>
		<td>Harvest Level</td>
		<td>
			<a href="http://minecraft.gamepedia.com/Pickaxe">
				<img src="http://i.imgur.com/VWYcWfq.png" title="Iron Pickaxe"> Iron Pickaxe
			</a>
		</td>
	</tr>
	<tr>
		<td>Max Power Storage</td>
		<td>100,000 FE</td>
	</tr>
	<tr>
		<td>Power Draw Rate</td>
		<td>10,000 FE / t</td>
	</tr>
	<tr>
		<td>Base Power Usage</td>
		<td>99.12 FE / t</td>
	</tr>
	<tr>
		<td>Base Processing Time</td>
		<td>120s (2400t)</td>
	</tr>
	<tr>
		<td>Accepted Upgrades</td>
		<td>
			<img src="http://i.imgur.com/KNnMW0U.png" width="32"> Speed Upgrade<br>
			<img src="http://i.imgur.com/XFKm9L0.png" width="32"> Efficiency Upgrade
		</td>
	</tr>
</table>

<a name="craftingRecipe"></a>
### Planned Crafting Recipe
<table>
	<tr>
		<td><a href="http://minecraft.gamepedia.com/Redstone">
		<img src="http://i.imgur.com/sbJDDb3.png" title="Stone Slab" width="32">
		</a></td>
		
		<td><a href="http://minecraft.gamepedia.com/Slab">
		<img src="http://i.imgur.com/NvmMVVx.png" title="Stone Slab" width="32">
		</a></td>
		
		<td><a href="http://minecraft.gamepedia.com/Redstone">
		<img src="http://i.imgur.com/sbJDDb3.png" title="Stone Slab" width="32">
		</a></td>
	</tr>
	<tr>
		<td><img src="http://i.imgur.com/ddSLDMI.png" title="Unpowered Magnet" width="32"></td>
		
		<td><a href="http://minecraft.gamepedia.com/Block_Of_Iron">
		<img src="http://i.imgur.com/Owy2yZZ.png" title="Block of Iron" width="32"></td>
		</a></td>
		
		<td><img src="http://i.imgur.com/ddSLDMI.png" title="Unpowered Magnet" width="32"></td>
	</tr>
	<tr>
		<td><a href="http://minecraft.gamepedia.com/Slab">
		<img src="http://i.imgur.com/NvmMVVx.png" title="Stone Slab" width="32">
		</a></td>
		
		<td><a href="http://minecraft.gamepedia.com/Slab">
		<img src="http://i.imgur.com/NvmMVVx.png" title="Stone Slab" width="32">
		</a></td>
		
		<td><a href="http://minecraft.gamepedia.com/Slab">
		<img src="http://i.imgur.com/NvmMVVx.png" title="Stone Slab" width="32">
		</a></td>
	</tr>
</table>

Items marked with TBD are to be done. This crafting recipe does not exist yet.

<a name="info"></a>
### Info
The crystal refinery is a machine required to produce refined crystals, which are needed to craft several components within Modular FluxFields. Raw crystals are fed into the machine, and after 120 seconds (2400t) (You can, and will probably want to speed this up with speed upgrades), a refined crystal is outputted. You can automate this by pumping items in and extracting items out from any side.

The crystal refinery requires power to run. Place a [[<img src="http://i.imgur.com/DHiiufL.png" title="Power Cube Item" height="12"> Power Cube|Power-Cube]] above it and it will draw power from that.

<a name="processing"></a>
### Processing
The crystal refinery can process the following items.

<table>
	<tr>
		<th>Input</th>
		<th>Output</th>
	</tr>
	<tr>
		<td><img src="http://i.imgur.com/YoAHp1b.png" width="32"> Raw Amethyst</td>
		<td><img src="http://i.imgur.com/ZKSRvhB.png" width="32"> Refined Amethyst</td>
	</tr>
</table>

<a name="gui"></a>
### GUI
![Gui Screenshot](http://i.imgur.com/uoPfDfg.png?1)
The current power status and time remaining until the raw crystal is refined are displayed at the top.  
Insert raw crystals into the left slot, and refined crystals come out of the right slot.  
Up to 3 stacks of upgrades may be inserted into the right 3 slots on the GUI.