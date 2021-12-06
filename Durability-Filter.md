# Durability Filter

![image](https://user-images.githubusercontent.com/10681506/144786398-b02335f8-b386-43fc-ba4d-d3fd5e0af2ff.png)

## Crafting
- Filter Base and Wood Pickaxe

![image](https://user-images.githubusercontent.com/10681506/144786453-6b16cdfd-a0c5-4773-8763-64972c2709e4.png)

- You can Clear the Filter back to Default by Crafting it

![image](https://user-images.githubusercontent.com/10681506/144786496-c9e61133-d31e-4aab-97ed-f0580f2dbb9c.png)

### How it Works
- Checks the Configured Filter Inventory for any Items that Have Durability, It takes the Sum of all the items Durability and Calculates a Durability % Then compares incoming items to that %
    - The **Whitelist** Version is Looking for Items With an Equal or Higher Durability % then the Calculated Value.
    - The **Blacklist** Version is Looking for Items With an Equal or Lower Durability % then the Calculated Value.

## [Interactions](https://github.com/Mowmaster/Dust/wiki/Filters#interactions)