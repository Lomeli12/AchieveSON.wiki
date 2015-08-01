# Generic Arguments
| Argument             | Description |
|---                   |---          |
| \<modid>:\<itemName> | Get's the item corresponding to a mod. Example: To get dirt you'd use _minecraft:dirt_. To get Equivalent Exchange 3's Inert Stone, you'd use _EE3:stoneInert_. |
| meta=#               | Sets the metadata for items\blocks. Goes right after the item declaration and right before setting the count for the items. Example: To get **Spruce Wood Planks**, you'd use _minecraft:planks meta=1_. Setting meta to 32767 will ignore metadata values for items. Nont including meta will default to 0 |
| count=#              | Sets the number of an item needed or the number of times an action needs to be repeated. Example: To make a player require 13 pieces of **Pink Wool**, you'd use _minecraft:wool meta=6 count=13_. Not including count will default to 1. |

# Condition Types (and their subtypes)

## Block

| Condition Type ID | block |
|---                |---    |

This type does nothing by itself. You must specify a subtype in the _params_ field.

### Break (Subtype)

Fires when a player breaks a block

| Parameter | break \<block> | 
|---        |---             |

Example: Break 3 dirt

`break minecraft:dirt count=3`

### Place (Subtype)

Fires when a player places a block

| Parameter | place \<block> | 
|---        |---            |

Example: Place a stone block

`place minecraft:stone`

### Interact (Subtype)

Fires when a player interacts with a block (Right-clicks it)

| Parameter | interact \<block> | 
|---        |---                |

Example: Flip a lever 4 times

`interact minecraft:lever meta=32767 count=4`

## Craft

| Condition Type ID | craft |
|---                |---    |

Fires when a player crafts an item

| Parameter | \<item or block>  | 
|---        |---                |

Example: Craft 2 chests

`minecraft:chest count=2`

## Pick up item

| Condition Type ID | pickupitem |
|---                |---         |

Fires when a player picks up an item

| Parameter | \<item or block>  | 
|---        |---                |

Example: Pick up oak log

`minecraft:log`

## Use item

| Condition Type ID | useitem |
|---                |---      |

Fires when a player uses an item (Right-clicks with item in hand)

Example: Use an Ender Pearl

`minecraft:ender_pearl`

## Kill Entity

| Condition Type ID | killentity |
|---                |---         |

Fires when a player kills an entity.

| Parameter | \<entity Class>   | 
|---        |---                |

Example: Kill 4 creepers

`net.minecraft.entity.monster.EntityCreeper count=4`

## Open GUI

| Condition Type ID | opengui |
|---                |---      |

Fires when a player opens a gui.

| Parameter | \<gui Class>   | 
|---        |---             |

Example: Open the furnace gui

`net.minecraft.client.gui.inventory.GuiFurnace`

## Player

| Condition Type ID | player |
|---                |---    |

This type does nothing by itself. You must specify a subtype in the _params_ field.

### Experience Level (Subtype)

Fires when a player reaches a level

| Parameter | xplevel \<level> | 
|---        |---               |

Example: Get 50 levels

`xplevel 50`

### Position (Subtype)

Fires when a player reaches a specific coordinate.

| Parameter | pos \<xpos> \<ypos> \<zpos> | 
|---        |---                          |

Example: Get to coordinate (0, 4, 20)

`pos 0 4 20`