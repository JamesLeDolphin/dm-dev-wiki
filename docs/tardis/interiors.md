---
title: TARDIS Interiors
layout: default
parent: TARDIS
has_toc: false
nav_order: 2
---
- TOC
{:toc}
* * *

# TARDIS Interiors
As of 1.16.5 Dalek Mod, users can add custom TARDIS interiors via datapacks. This feature has been ported over and improved upon in 1.20.1 Dalek Mod.

TARDIS interior JSON file must be placed at `data/{modid}/tardis/exteriors/` folder.

Example interior JSON file:
```json
{
    "schematic": "dalekmod:blockstack_default",
    "preview_image": "dalekmod:textures/gui/interior_selection/blockstack_default.png",
    "recipe": [...],
    "offset": [1, 3, -1],
    "door_offset": [-13.5, 12, 31.5],
    "default_player_facing": 180.0,
    "name": {
        "translate": "dalekmod.interior.name.blockstack_default"
    },
    "unlocked_by_default": true,
    "entry_sound": "dalekmod:tardis.first_enter.default",
    "conditions": {}
}
```
| Property                | Type                                                  | Description                                                                                      | Default                                                | Required |
| ----------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------ | -------- |
| `schematic`             | [Resource Location]                                   | The location of this [interior's schematic](#interior-schematic).                                | N/A                                                    | ✅       |
| `preview_image`         | [Resource Location]                                   | The location of the preview image.                                                               | "dalekmod:textures/gui/interior_selection/missing.png" | ❌       |
| `recipe`                | [Interior Recipe](#interior-recipe)                   | The list of blocks needed to build this interior.                                                | N/A                                                    | ✅       |
| `offset`                | Integer list                                          | Amount of blocks to shift the interior placement. Used for aligning the interior with corridors. | [0, 0, 0]                                              | ❌       |
| `door_offset`           | Float list                                            | Amount of blocks to offset the interior door position.                                           | [0.0, 0.0, 0.0]                                        | ❌       |
| `default_player_facing` | Float                                                 | The rotation the player should face when entering the TARDIS.                                    | 0.0                                                    | ❌       |
| `name`                  | [Component](https://misode.github.io/text-component/) | The name of the interior. Translatable components are recommended.                               | N/A                                                    | ✅       |
| `unlocked_by_default`   | Boolean                                               | Whether the interior is accessible from the initial interior selection screen.                   | False                                                  | ❌       |
| `entry_sound`           | [Resource Location]                                   | Sound that plays on first entry to this interior.                                                | "dalekmod:tardis.first_enter.default"                  | ❌       |
| `conditions`            | [AddConditions](../add_conditions)                    | Conditions for this interior to be added.                                                        | (none)                                                 | ❌       |




## Interior Schematic
Interior schematic is the actual interior structure saved to a file. Dalek Mod 1.16.5 uses `.schm` file format for schematics. In 1.20.1 the format was changed to `.dmschem`. While `.schm` files can still be loaded, it's recommended to convert them to the newer format.

Schematics are made by using the `/dalekmod schem` command. Select the top and bottom corners of the interior with `/dalekmod schem pos1` and `/dalekmod schem pos2` commands, and then save the interior with `/dalekmod schem save <name>`. Saved schematics can be located inside the Minecraft installation in `schematics` folder.

## Interior Recipe
Interior recipes determine how many of which blocks the ARS block needs to switch to that interior.

Recipes are defined in the same JSON file as the rest of the interior properties, and can be formatted in two seprate ways.

The compact version:
```json
"recipe": {
    "dalekmod:ship_light": 70,
    "minecraft:quartz_block": 700,
    "dalekmod:stainless_steel_door": 4
}
```

The legacy version:
```json
"recipe": [
    {
      "item": "dalekmod:ship_light",
      "quantity": 70
    },
    {
      "item": "minecraft:quartz_block",
      "quantity": 700
    },
    {
      "item": "dalekmod:stainless_steel_door",
      "quantity": 4
    },
]
```

Recipes can be generated with `/dalekmod interior recipe <name> <from> <to> [optimized]` command, where `<from>` and `<to>` are the corners of the interior. The `[optimized]` option replaces certain blocks for their base materials to make the interior building process less tedious.

[Resource Location]: https://minecraft.wiki/w/Identifier