# Upgrade - Block Placer #


***
Version: 1.12 - Dust 0.003.6
***
This upgrade Places Blocks from the Pedestal Inventory, Can Also Place Saplings and Other Plant Blocks.
  
### How It Works: ###  
Pedestal Checks if the Pedestal Inventory has an acceptable block item to place, then checks to make sure the area to place the block is cleared, then it places the block.  
  
### Redstone Control ###  
* Signal - Stops Placing Blocks
* No Signal (default)
  
### Recommended Setup: ###  
* Place a "dummy" block in the area you want the Block Placer to Place.
* Place a Pedestal on that "dummy" block. (Any Orientation should work)
* After Slotting [Block Placer] Upgrade in the Pedestal it will Start Placing any Blocks in the Pedestals Inventory.
* Additional Options - Link Pedestal to another Pedestal with items, and items will automatically fill the inventory.
### Crafting: ###  
[WIP]  
  
  
  
## Particle Effects ##  
N/A
  
## Upgrade Augments ##
By using the [[Operation Speed]] Enchant you can increase the rate at which it Places Blocks:  
* No Modifier - 20 Ticks per Place Operation
* 1x = 10 Ticks
* 2x = 5 Ticks
* 3x = 3 Ticks
* 4x = 2 Ticks
* 5x = 1 Ticks 
   
It can also be modified with the [[Range Upgrade]] Enchant, which increases the range from pedestal bottom it can place blocks.  
* No Modifier - 1 (Right Below Pedestal)
* 1x = 2 (1 Block Space between Pedestal Bottom and Block Being Broken)
* 2x = 4 
* 3x = 8 
* 4x = 12 
* 5x = 16 