# Datapacks
This section will show you how to create recipes using datapacks!

AnvilAPI uses the vanilla datapack system for recipe customization. [(More information)](https://minecraft.gamepedia.com/Data_pack)
## Prerequisites
Recipes are added using json files, similar to vanilla recipes. [(More information)](https://minecraft.gamepedia.com/Recipe)
## **The recipe file**
>This section will go over the values available to use in a Combination Crafting recipe. Syntax can be inferred from the example json below.
>
>`type`: The recipe type (must be `minecraft:anvil`)
>
>`inputs`: The inputs are divided into 2 groups below
> - `input1`: Items in the left slot, 
>
>   `amount` - amount of them (optional | default = 1), 
>
>   `consume` - should be consumed (optional | default = true)
> - `input2`: Items in the right slot, 
>
>   `amount` - amount of them (optional | default = 1), 
>
>   `consume` - should be consumed (optional | default = true)
>
>`output`: The output item of this recipe
>
>`experience`: Experience required to make this recipe
>
>`shapeless`: Defines if this recipe is shapless
### Example
``` json
{
  "type": "minecraft:anvil",
  "inputs": {
    "input1": {
      "items": {
        "item": "minecraft:iron_ingot"
      },
      "amount": 2,
      "consume": false
    },
    "input2": {
      "items": {
        "item": "minecraft:gold_ingot"
      },
      "amount": 3
    }
  },
  "output": {
    "item": "minecraft:diamond"
  },
  "experience": 5,
  "shapeless": true
}
```
This shapeless recipe example creates **1 diamond** from **2 iron ingots** and consuming **3 gold ingots**, using **5 experience levels**.