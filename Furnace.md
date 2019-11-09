# Upgrade - Furnace #


***
Version: 1.12 - Dust 0.003.6
***
This upgrade works like a normal furnace (it smelts stuff at 8 items per coal/charcoal)  
  
### How It Works: ###  
Pedestal Looks for an inventory below it, It searches for any items that can be smelted, it then checks to make sure it can hold the smelted items in the pedestal inventory, lastly it checks to make sure there is enough fuel in reserves to smelt what is there.  
  
### Redstone Control ###  
* Signal - Shuts off Smelting and Particle Effects (Pedestal can still accept fuel)
* No Signal (default)
  
### Recommended Setup: ###  
* Placing a Chest, and then placing a Pedestal against it (Shift-R Click with pedestal in hand).
* Having a way to put items to be smelted in the chest.
* Having a way to drop fuel items on the pedestal (This is how the pedestal receives fuel to store in reserves.)
* Have a way to remove smelted products from pedestal, like linking to an [[Item Pedestal Network]] or using a hopper.
  
### Crafting: ###  
[WIP]  
  
  
  
## Particle Effects ##  
Since fuel is input by dropping on pedestal, there is no way to "see" exactly how much fuel is stored, however a rough estimate can be gotten by looking at the particles being emitted.  
All figures are based off fuel burn time (1 Coal/Charcoal = 1600 Fuel)
* Between 1 and 12800 Fuel - Small Smoke
* Between 12801 and 102400 Fuel - Small Flames
* Between 102401 and 409600 Fuel - Lots of Smoke and Small Flames
* Between 409601 and 1638400 Fuel - Lots of Flames
* Over 1638400 Fuel - Lots of Smoke and Flames
  
## Upgrade Augments ##
By using the [[Speed]] Enchant you can increase the rate at which it smelts from:  
* No Modifier - 200 Ticks per Smelt Operation
* 1x = 100 Ticks
* 2x = 50 Ticks
* 3x = 33 Ticks
* 4x = 20 Ticks
* 5x = 10 Ticks 
   
It can also be modified with the [[Void Storage]] effect, which increases the amount of items smelted at once.  
* No Modifier - 1 Item per Smelt Operation
* 1x = 2 Items
* 2x = 4 Items
* 3x = 8 Items
* 4x = 12 Items
* 5x = 16 Items