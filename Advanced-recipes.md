# Datapacks
This section will show you advanced recipe functions using datapacks!
## Item durability
> If you want, you can use item durability when consuming by adding a specific input object: `"useDurability": true`. 
> This setting will cause the durability of the item to be used up instead of consuming the entire item.
>
> **This setting will only work if specified item is damageable!**
### Example
``` json
    {
      "count": 10,
      "item": "minecraft:diamond_pickaxe"
      "useDurability": true
    }
```
## Item returned
> If you want, you can add a return item that will be created at the time of crafting in the input slot by adding a specific input object: `"return": <ItemStack>`. If there is no space in the selected slot, the return item will be thrown on the anvil.
### Example
``` json
    {
      "count": 3,
      "item": "minecraft:oak_sapling",
      "return": {
        "count": 3,
        "item": "minecraft:dead_bush"
      }
    }
```