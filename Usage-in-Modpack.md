# Using AnvilAPI in modpack
Feel free to incorporate this mod into your Modpack as it was specifically designed for that purpose.

## Setup

### Download
The most recent releases of the AnvilAPI mod are available for download on both [CurseForge](https://curseforge.com/minecraft/mc-mods/anvilapi) and [Modrinth](https://modrinth.com/mod/anvilapi) platforms. Select the version that suits your preferred Modloader. AnvilAPI is compatible with popular Modloaders such as [Forge](https://www.curseforge.com/minecraft/mc-mods/anvilapi/files/all?gameVersionTypeId=1), [Fabric](https://www.curseforge.com/minecraft/mc-mods/anvilapi/files/all?gameVersionTypeId=4), and [NeoForge](https://www.curseforge.com/minecraft/mc-mods/anvilapi/files/all?gameVersionTypeId=6).

### Install
AnvilAPI should be installed on both the client and server sides to ensure all features are available.

## Create custom recipes
AnvilAPI provides the capability to create your own custom anvil recipes (similar to [vanilla recipes](https://minecraft.gamepedia.com/Recipe)), covering basic combinations and specific item repair recipes. Both functionalities are achieved through the use of datapacks. Explore further details about it [here](https://minecraft.gamepedia.com/Data_pack).
\
See examples below:

### Create basic recipe
Here is an example JSON illustrating a basic recipe:

```json
{
  "type": "minecraft:anvil",
  "inputs": [
    {
      "item": "minecraft:copper_ingot",
      "count": 2,
      "consume": false
    },
    {
      "item": "minecraft:gold_ingot",
      "count": 5
    }
  ],
  "experience": 15,
  "shapeless": true,
  "result": {
    "count": 3,
    "item": "minecraft:diamond"
  }
}
```

As you can see, we've created an anvil recipe that allows crafting 3 diamonds from 2 copper ingots and 5 gold ingots, utilizing 15 experience levels. Importantly, with `"consume": false`, the 2 copper ingots remain untouched throughout the process. Moreover, the recipe is shapeless, meaning we can arrange the ingredients in any configuration.
> [!NOTE]
> You can also use **tags** instead of specific items. More information on this can be found [here](https://minecraft.fandom.com/wiki/Tag).

There are also more advanced features for combining recipes. Let's discuss them here:

#### Remaining item
You can add a remaining item to the recipe. This item is returned in place of the selected ingredient (or dropped onto the anvil if slot is not empty) during the process.
\
Example:

```json
{
  "type": "minecraft:anvil",
  "inputs": [
    {
      "item": "minecraft:copper_ingot",
      "count": 2,
      "consume": false
    },
    {
      "item": "minecraft:gold_ingot",
      "count": 5,

      // Here ↓
      "return": {
        "count": 6,
        "item": "minecraft:iron_ingot"
      }
    }
  ],
  "experience": 15,
  "shapeless": true,
  "result": {
    "count": 3,
    "item": "minecraft:diamond"
  }
}
```

In this case, we're modifying our basic recipe slightly so that during crafting, 5 gold ingots are used, and 6 iron ingots take their place.
> [!NOTE]
> It's important to highlight that if an input has `"consume": false` set and has a remaining item, the remaining item will consistently be dropped onto the anvil throughout the crafting process.

#### Input with durability
If an ingredient has durability, you can utilize it instead of consuming the entire item by including `"useDurability": true`. 
\
You can do it as shown in this example:

```json
{
  "type": "minecraft:anvil",
  "inputs": [
    {
      "item": "minecraft:copper_ingot",
      "count": 2,
      "consume": false
    },
    {
      "item": "minecraft:golden_pickaxe",
      "count": 5,

      // Here ↓
      "useDurability": true
    }
  ],
  "experience": 15,
  "shapeless": true,
  "result": {
    "count": 3,
    "item": "minecraft:diamond"
  }
}
```

In this example, we've set up the recipe to use 5 durability points from a golden pickaxe, rather than using up 5 entire pickaxes (which is practically impossible).
> [!IMPORTANT]
> In this example, we've intentionally changed **gold ingot** to **golden pickaxe** because this feature won't work with ingots since they don't have durability.

#### Input with NBT Tag
If you wish for the recipe to only accept items with a specific NBT Tag, you can accomplish this using the example below.

```json
{
  "type": "minecraft:anvil",
  "inputs": [
    {
      "item": "minecraft:copper_ingot",
      "count": 2,
      "consume": false
    },
    {
      "item": "minecraft:diamond_sword",
      "count": 5,
      "useDurability": true,

      // Here ↓
      "nbt": "{Enchantments:[{id:\"minecraft:sharpness\",lvl:3s}]}"
    }
  ],
  "experience": 15,
  "shapeless": true,
  "result": {
    "count": 3,
    "item": "minecraft:diamond"
  }
}
```

As you can see, we've added `"nbt": "{Enchantments:[{id:\"minecraft:sharpness\",lvl:3s}]}"` to the recipe, making it necessary for the diamond sword to have the **Sharpness III** enchantment to meet this recipe requirement.

> [!TIP]
> The ingredient item can include additional NBT Tags, such as other enchantments, and it will still fulfill the recipe requirement. If you desire a strict match for the NBT Tag, include `"strictNbt": true`.

### Create repair recipe
**TODO**

## Disable existing recipes
**TODO**

## Integrations
**TODO**