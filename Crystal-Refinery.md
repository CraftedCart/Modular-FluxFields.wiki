Crystal Refinery
================

> The info in this page is up to date with v1.0-Alpha2 development [(Commit 39: 17a726a)](https://github.com/CraftedCart/Modular-FluxFields/commit/17a726a78c444ce612972b6f4c4ee9c6d6eb568b)

#### Goto
[Quick Stats](#quickStats) | 
[Crafting Recipe](#craftingRecipe) | 
[Info](#info) | 
[Processing](#processing) | 
[GUI](#gui)

<a name="quickStats"></a>
### Quick Stats
| Stat                      | Info                                                         |
|---------------------------|--------------------------------------------------------------|
| Texture                   | ![Missing texture](http://i.imgur.com/A9oFRGs.png)           |
| Unlocalised name          | tile.mff:crystalRefinery.name                                |
| Localised name (en_US)    | Crystal Refinery                                             |
| Hardness                  | 6                                                            |
| Harvest Level             | ![Iron Pickaxe](http://i.imgur.com/VWYcWfq.png) Iron Pickaxe |
| Max Power Storage         | 100000 FE                                                    |
| Power Draw Rate           | 10000 FE / t                                                 |
| Base Power Usage          | 99.12 FE / t                                                 |
| Accepted Upgrades         | <img src="http://i.imgur.com/KNnMW0U.png" width="32"> Speed Upgrade, <img src="http://i.imgur.com/XFKm9L0.png" width="32"> Efficiency Upgrade |

<a name="craftingRecipe"></a>
### Planned Crafting Recipe
<table>
	<tr>
		<td><img src="http://i.imgur.com/ddSLDMI.png" title="Block of Ruby" width="32"></td>
		
		<td><a href="http://minecraft.gamepedia.com/Slab">
		<img src="http://i.imgur.com/NvmMVVx.png" title="Stone Slab" width="32">
		</a></td>
		
		<td><img src="http://i.imgur.com/ddSLDMI.png" title="Block of Ruby" width="32"></td>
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
The crystal refinery is a machine required to produce refined crystals, which (will be) needed to craft several components within Modular FluxFields. Raw crystals are fed into the machine, and after 120 seconds (2400t) (You can, and will probably want to speed this up with speed upgrades), refined crystals are outputted. You can automate this by pumping items in and extracting items out from any side.

The crystal refinery requires power to run. Place an energy cube above it and it will draw power from that.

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
![Gui Screenshot](http://i.imgur.com/uoPfDfg.png)
The current power status and time remaining until the rew crystal is refined are displayed at the top.  
Insert raw crystals into the left slot, and refined crystals come out of the right slot.
Up to 3 stacks of upgrades may be inserted into the left 3 slots on the GUI.