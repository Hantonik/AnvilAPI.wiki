# Datapacks
This section will show you how to create recipes using datapacks!

AnvilAPI uses the vanilla datapack system for recipe customization. [(More information)](https://minecraft.gamepedia.com/Data_pack)
## Prerequisites
Recipes are added using json files, similar to vanilla recipes. [(More information)](https://minecraft.gamepedia.com/Recipe)
## **The recipe file**
>This section will go over the values available to use in an Anvil recipe. Syntax can be inferred from the example json below.
>
>**TODO**
>
### Example
``` json
{
  "type": "minecraft:anvil",
  "inputs": [
    {
      "consume": false,
      "count": 10,
      "tag": "minecraft:planks"
    },
    {
      "count": 5,
      "item": "minecraft:iron_ingot"
    }
  ],
  "experience": 5,
  "result": {
    "count": 2,
    "item": "minecraft:diamond"
  }
}
```
This shapeless recipe example creates **2 diamonds** from **10 planks of any type** and consuming **5 iron ingots**, using **5 experience levels**.