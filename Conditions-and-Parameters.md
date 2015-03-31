# Generic Arguments
| Parameter            | Description |
|---                   |---          |
| \<modid>:\<itemName> | Get's the item corresponding to a mod. Example: To get dirt you'd use _minecraft:dirt_. To get Equivalent Exchange 3's Inert Stone, you'd use _EE3:stoneInert_. |
| meta=#               | Sets the metadata for items\blocks. Goes right after the item declaration and right before setting the count for the items. Example: To get **Spruce Wood Planks**, you'd use _minecraft:planks meta=1_. Setting meta to 32767 will ignore metadata values for items. |
| count=#              | Sets the number of an item needed or the number of times an action needs to be repeated. Example: To make a player require 13 pieces of **Pink Wool**, you'd use _minecraft:wool meta=6 count=13_. Not including count will automatically make it 1. |

# Condition Types (and their subtypes)

## Block

| Condition Type ID | block |
|---                |---    |

This type does nothing by itself. You must specify a subtype in the _params_ field.

### Break (Subtype)

Fires when a player breaks a block

| Parameter | break \<block> | 
|---        |---            |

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
|---                |---    |

Fires when a player picks up an item

| Parameter | \<item or block>  | 
|---        |---                |

Example: Pick up oak log

`minecraft:log`
