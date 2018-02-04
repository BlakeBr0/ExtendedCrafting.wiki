CraftTweaker Syntax

Adding a new shaped recipe:

     mods.extendedcrafting.TableCrafting.addShaped(<output>, [[<>, <>, <>], [<>, <>, <>], [<>, <>, <>]]);  


output = the item the recipe creates

<> = an input stack for the slot shown

The input arrays work in the same way as the normal crafting recipes, check out the MineTweaker wiki for more information.

Adding a new shapeless recipe:

     mods.extendedcrafting.TableCrafting.addShapeless(<output>, [<input>, <input>]); 

output = the item the recipe creates

input = an array of items required to make the recipe. You can have up to 81 items


Removing recipes:

     mods.extendedcrafting.TableCrafting.remove(<output>);

output = the item of which you want their recipes removed