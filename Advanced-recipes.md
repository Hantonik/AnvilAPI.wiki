# Datapacks
This section will show you advanced recipe functions using datapacks!
## Item durability
> If you want, you can use item durability when consuming by adding in `input1` / `input2`: `"ignoreDurability": false`. 
> This setting will cause the durability of the item to be used up instead of consuming the entire item (only 1 durability so far).
>
> **This setting will only work if the item has durability!**
### Example
``` json
"input1": {
  "items": {
    "item": "minecraft:diamond_pickaxe"
  },
  "ignoreDurability": false
}
```
## Item returned
> If you want, you can add a return item that will be created at the time of crafting in the input slot by adding in `input1` / `input2`: `"return": <ItemStack>`. If there is no space in the selected slot, the return item will be thrown to the anvil.
### Example
``` json
"input1": {
  "items": {
    "item": "minecraft:diamond_pickaxe"
  },
  "return": {
    "item": "minecraft:dirt",
    "amount": 16
  }
}
```