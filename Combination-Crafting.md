### These docs are for version 1.x! [Head here for the version 2.x+ docs.](https://mods.blakebr0.com/docs/extendedcrafting)

# CraftTweaker Syntax
## Adding a new recipe:
    mods.extendedcrafting.CombinationCrafting.addRecipe(<output>, rfCost, <input>, [<pedestalItem>, <pedestalItem>]);
    
    mods.extendedcrafting.CombinationCrafting.addRecipe(<output>, rfCost, rfRate, <input>, [<pedestalItem>, <pedestalItem>]);
output = the item the recipe is for  
rfCost = the amount of RF required to craft this recipe    
rfRate = (OPTIONAL) the rate the recipe should take RF. rfCost/rfRate = the number of ticks required to craft the recipe. If this isn't defined it will use the default value defined in the configuration file    
input = the input item that will go in the middle on the crafting core    
pedestalItems = an array of items that are required to be on pedestals for the recipe. You can have anywhere from 0-48 of them   
### Example:
    mods.extendedcrafting.CombinationCrafting.addRecipe(<minecraft:stick> * 10, 10000, 100, <minecraft:diamond>, [<ore:ingotIron>, <minecraft:stick>]);

## Removing recipes:
    mods.extendedcrafting.CombinationCrafting.remove(<output>);
output = the item of which you want their recipes removed