# Upgrade - Crafter (1x1, 2x2, and 3x3 varients) #
  
  
  
### How the Crafter Functions, By Versions. ###
***
Version: 1.12 - Dust 0.003.6 (No Changes)
***

***
Version: 1.12 - Dust 0.003.5
***
### Setup ###
Place Pedestal against an Inventory and insert the upgrade in pedestal.  
This Upgrade searches for valid recipes in an inventory, and crafts them, putting the result in the pedestal to be transferred or removed later.
  
### How it Works ###
The Crafter has 3 variants but they all work in basically the same way.  
When you open an inventory (any inventory will work, dropper, chest, furnace, etc...) there are slots. From left to right, top to bottom, the slots are numbered from 1 to the max number of slots you can see. (Dropper: 1-9, Chest: 1-27, etc...)  
Each crafter checks for a number of slots in order to craft... 
* 1x1 Upgrade: checks every (1) slots in an inventory for a valid recipe.(Good for making logs into planks)
* 2x2 Upgrade: checks every (4) slots in an inventory for a valid recipe.(Good for making Snow/Clay Blocks, can also do torches, sticks and any 1x1 recipe)
* 3x3 Upgrade: checks every (9) slots in an inventory for a valid recipe. (Good for coal blocks, can also do furnaces, chests, and everything else)  
  
The Crafter Upgrade crafts round robin style, crafting the first listed recipe, then moving to the 2nd, then to the 3rd, etc... until coming to the end and starting over again.  
  
In cases where recipes leave a leftover slots that are unused, the crafter ignores them and will restart from the beginning.  
  
Setting recipes in inventories will require a single item to be put in each slot acting as a placeholder, the crafter will ALWAYS leave a single stackable item in a slot, unless its a container item (buckets of milk in cake recipe for example), container items will be ejected out the top of the pedestal as item entities after that recipe is crafted, so be sure to setup a way to collect them!  
  
When auto inputting items into inventories, to refill your recipes, be careful, some devices will fill your empty slots (Hoppers) To help prevent this from happening you can fill empty slots with the [[Crafting Placeholder]] item, which will look like an empty slot to the crafter, but prevent any other items from entering that slot.  
  
The alternate option is to use the [[Single Export]] Upgrade which ONLY puts items in an inventory IF there are slots already partially filled, it WILL NOT fill empty slots.  
  
### Now for an Example ###
In this example I followed the setup directions using a Dropper as my inventory.  
The dropper has 9 slots, and I'll number them for reference...  
[  1  ][  2  ][  3  ]  
[  4  ][  5  ][  6  ]  
[  7  ][  8  ][  9  ] 
  
Say the Upgrade we use is the 1x1, Since this upgrade checks for recipes that only need 1 block/item, a Dropper will hold 9 recipes basically. So if we put 9 types of Logs in the Dropper, 9 Types of Planks will get crafted.
  
Now for the 2x2 upgrade, This one checks for 4 slots, imagine the crafting table when you open your player inventory...  
[  1  ][  2  ]  
[  3  ][  4  ]  
  
So in a dropper, since we have 9 slots this will be able to hold 2 recipes with 1 slot left over. 
Now how do recipes get placed? Say we're crafting torches, normally you'd put coal/charcoal above sticks in your inventory crafting grid, so either slots 1 & 3 or slots 2 & 4 would get used.  
To setup crafting Torches using both charcoal and coal (We'll be using slots 2 & 4 for the recipe layout) in a Dropper the recipe would go like this...  
  
[  -  ][  C  ][  ---  ]  
[  S  ][  -  ][  Ch  ]  
[  -  ][  S  ][  ---  ]  
  
Dropper slot 1 = Empty ------ Player Inventory Crafting slot 1  
Dropper Slot 2 = Coal -------- Player Inventory Crafting slot 2  
Dropper slot 3 = Empty ------ Player Inventory Crafting slot 3  
Dropper slot 4 = Stick -------- Player Inventory Crafting slot 4  
Dropper slot 5 = Empty ------ Player Inventory Crafting slot 1  
Dropper Slot 6 = Charcoal --- Player Inventory Crafting slot 2  
Dropper slot 7 = Empty ------ Player Inventory Crafting slot 3  
Dropper slot 8 = Stick -------- Player Inventory Crafting slot 4  
Dropper slot 9 = Empty (leftover slot is ignored and skipped by the crafter)  
(If you scale the inventory size up to a chest which has 27 slots, you'll be able to set 6 recipes with the last 3 remaining slots being ignored)  
  
Finally the 3x3 upgrade which requires 9 slots, using a dropper with this one is actually very easy to do since the dropper slots align with a normal 9 slot crafting grid.(No further explanation needed for the dropper) Even scaling this up with a larger inventory like a chest(27 slots = able to set 3 recipes) is pretty easy to understand.  
Chest example:  
First row in a chest is slots 1-9, second row is 10-18, and the last row is 19-27.  
  
[ 01 ][ 02 ][ 03 ][ 04 ][ 05 ][ 06 ][ 07 ][ 08 ][ 09 ]  
[ 10 ][ 11 ][ 12 ][ 13 ][ 14 ][ 15 ][ 16 ][ 17 ][ 18 ]  
[ 19 ][ 20 ][ 21 ][ 22 ][ 23 ][ 24 ][ 25 ][ 26 ][ 27 ]  
  
So lets make 3 recipes, oak planks(1x1 recipe), clay block(4x4 recipe), and an ender chest.  
Recipe 1 will be OAK LOG in slot 1, leaving slots 2-9 EMPTY   
Recipe 2 will be CLAY in slots 10-11, leaving slot 12 EMPTY, CLAY in slots 13-14, leaving slots 15-18 EMPTY
Recipe 3 will be OBSIDIAN in slots 19-22, EYE OF ENDER IN slot 23, and OBSIDIAN in slots 24-27

  
[ Lo ][ 02 ][ 03 ]  [ 04 ][ 05 ][ 06 ]  [ 07 ][ 08 ][ 09 ]  
[ Cl ][ Cl ][ 12 ]  [ Cl ][ Cl ][ 15 ]  [ 16 ][ 17 ][ 18 ]  
[ Ob ][ Ob ][ Ob ]  [ Ob ][ En ][ Ob ]  [ Ob ][ Ob ][ Ob ]  
  

