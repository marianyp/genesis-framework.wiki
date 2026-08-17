Everything in Genesis Framework is data-driven. It's important to note that Age and Instruction definitions are simply wrappers for [Advancements](https://minecraft.wiki/w/Advancement). For each age and instruction that you create, Genesis will automatically create advancements for them on world load. If you are not familiar with advancement definitions, I recommend reading Minecraft's wiki on [Advancement definitions](https://minecraft.wiki/w/Advancement_definition), as their syntax is very similar with minor changes.

# Ages

As mentioned, Ages are wrappers for Advancements. The primary difference between an Advancement and an Age is that Ages lock things like items/blocks/dimensions, and to gain access to them, you must first complete the Age.

To define an age JSON within your datapack, create the directory `data/your_datapack_namespace/genesisframework/age`. This folder is where your age definitions will live. The age definitions themselves can be named whatever you like.

### Age definition

`items`: (Optional) List of items that will be locked until the age is complete.

`dimensions`: (Optional) List of dimensions that will be locked until the age is complete.

`parent`: (Optional) ID representing the age's parent. If left empty, the age will be considered a root age. You can have multiple root ages to create multiple age categories.

`requiresParent`: (Optional, Default: `true`) Can be `true` or `false`. When enabled, the age cannot be earned or even progressed until the parent age has been completed.

`criteria`: (Optional) The criteria required to complete the age. When left empty, the age will be earned automatically. See the [Advancement's criteria definition](https://minecraft.wiki/w/Advancement_definition#Criteria) for more information on the definition for this field.

`requirements`: (Optional) Specifies the minimum criteria that can be achieved to complete the age. When left empty, all criteria entries will be required. See the [Advancement's requirements definition](https://minecraft.wiki/w/Advancement_definition) for more information on the definition for this field.

`display`: (Required) An object containing the icon, title, and description (optional) for the age.

### Age Example

"Diamond Armor" Age:

```json
{
  "parent": "genesis:armor/iron",
  "criteria": {
    "broken_iron": {
      "conditions": {
        "item": "#genesis:iron_armor"
      },
      "trigger": "genesis:item_broken"
    }
  },
  "display": {
    "description": {
      "translate": "age.genesis.armor.diamond.description"
    },
    "icon": {
      "id": "minecraft:diamond_chestplate"
    },
    "title": {
      "translate": "age.genesis.diamond"
    }
  },
  "items": [
    "#genesis:diamond_armor"
  ]
}
```

For more examples, please see [the Genesis mod's](https://www.curseforge.com/minecraft/mc-mods/genesis-official) age [data files](https://github.com/marianyp/Genesis/tree/26.2/src/main/generated/data/genesis/genesisframework/age).

# Instructions

<img width="656" height="128" alt="image" src="https://github.com/user-attachments/assets/790a4d6a-4e0f-4c11-a548-ab6ca614184d" />

As mentioned, Instructions are wrappers for Advancements. The primary difference between an Advancement and an Instruction is that Instructions are constantly displayed on the player's screen until they are completed. This is useful for teaching players how to use new mechanics in your mod/modpack/datapack. They are very similar to the [Tutorial hints](https://minecraft.wiki/w/Tutorial_hints) in vanilla Minecraft.

To define an instruction JSON within your datapack, create the directory `data/your_datapack_namespace/genesisframework/instruction`. This folder is where your instruction definitions will live. The instruction definitions themselves can be named whatever you like.

### Instruction definition

`parent`: (Optional) ID representing the instruction's parent. If left empty, the instruction will be considered the root instruction. You can have multiple root instructions if desired. However, this is not recommended, as it will result in the player's screen being populated with multiple Instruction Toasts, which can crowd the screen.

`criteria`: (Optional) The criteria required to complete the instruction. If left empty, the instruction cannot be completed. See the [Advancement's criteria definition](https://minecraft.wiki/w/Advancement_definition#Criteria) for more information on the definition for this field.

`requirements`: (Optional) Specifies the minimum criteria that can be achieved to complete the instruction. When left empty, all `criteria` entries will be required. See the [Advancement's requirements definition](https://minecraft.wiki/w/Advancement_definition) for more information on the definition for this field.

`display`: (Required) An object containing the icon, title, and description (optional) for the instruction.

### Instruction Example

"Find Clay" Instruction:

```json
{
  "parent": "genesis:make_campfire",
  "criteria": {
    "obtained_clay": {
      "conditions": {
        "items": [
          {
            "items": "minecraft:clay_ball"
          }
        ]
      },
      "trigger": "minecraft:inventory_changed"
    }
  },
  "display": {
    "icon": {
      "id": "minecraft:clay_ball"
    },
    "title": {
      "translate": "instruction.genesis.find_clay"
    }
  },
  "requirements": [
    [
      "obtained_clay"
    ]
  ]
}
```

For more examples, please see [the Genesis mod's](https://www.curseforge.com/minecraft/mc-mods/genesis-official) instruction [data files](https://github.com/marianyp/Genesis/tree/26.2/src/main/generated/data/genesis/genesisframework/instruction).

# Removing Ages/Instructions

If you find yourself wanting to remove an age or instruction added by another mod/datapack, simply overwrite the age/instruction with an empty file.

For example, to remove the **Furnace Block Age** found in the [Genesis mod](https://www.curseforge.com/minecraft/mc-mods/genesis-official), create the file `data/genesis/genesisframework/age/blocks/furnace.json` in your datapack and leave it empty.