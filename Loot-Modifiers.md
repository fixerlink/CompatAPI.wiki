Every example below includes:

- Before API wraps it — what you write
- After API wraps it — what Forge/Neoforge actually receives (API automatically inserts compatapi:compat_enabled)


# 1. `compatapi:add_simple_item`

## What it does
Adds one new ItemStack to the generated loot.

## Parameters
- item — the ID of the item to add.
- min — minimum number of items.
- max — maximum number of items.
If min == max, the amount is fixed.
- looting_bonus_max — maximum bonus applied per Looting level.
Looting formula:
`total = base + random(0..looting_bonus_max) × looting_level`


### Before API wraps it

```
{
  "type": "compatapi:add_simple_item",
  "item": "minecraft:beef",
  "min": 1,
  "max": 3,
  "looting_bonus_max": 1
}
```

### After API wraps it

```
{
  "type": "compatapi:add_simple_item",
  "conditions": [
    {
      "condition": "compatapi:compat_enabled",
      "owner": "compatdelight",
      "target": "ad_astra"
    }
  ],
  "item": "minecraft:beef",
  "min": 1,
  "max": 3,
  "looting_bonus_max": 1
}
```

# 2. `compatapi:add_loot_table`

## What it does
Loads the specified loot table and appends all its drops to the current loot.

## Parameters
- table — the loot table ID to pull items from.

### Before API wraps it

```
{
  "type": "compatapi:add_loot_table",
  "table": "minecraft:chests/simple_dungeon"
}
```

### After API wraps it

```
{
  "type": "compatapi:add_loot_table",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "table": "minecraft:chests/simple_dungeon"
}
```

# 3. `compatapi:add_multi_item`

## What it does
Chooses one item entry randomly by weight and adds it to the loot.

## Parameters
The modifier contains a list named items.
Each entry includes:
- item — item ID
- min — minimum count
- max — maximum count
- looting_bonus_max — maximum Looting bonus
- weight — the probability weight (higher = more likely)

### Before API wraps it

```
{
  "type": "compatapi:add_multi_item",
  "items": [
    { "item": "minecraft:iron_ingot", "min": 1, "max": 3, "looting_bonus_max": 1, "weight": 5 },
    { "item": "minecraft:gold_ingot", "min": 1, "max": 2, "looting_bonus_max": 0, "weight": 2 }
  ]
}
```

### After API wraps it

```
{
  "type": "compatapi:add_multi_item",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "items": [
    { "item": "minecraft:iron_ingot", "min": 1, "max": 3, "looting_bonus_max": 1, "weight": 5 },
    { "item": "minecraft:gold_ingot", "min": 1, "max": 2, "looting_bonus_max": 0, "weight": 2 }
  ]
}
```

# 4. `compatapi:multiply_loot`

## What it does
Multiplies the count of every item in the loot by a factor.

## Parameters
- factor — multiplier applied to each ItemStack’s count.
- - 2.0 doubles all loot
- - 0.5 halves it
- - If result ≤ 0, the item is removed

### Before API wraps it

```
{
  "type": "compatapi:multiply_loot",
  "factor": 2.0
}
```

### After API wraps it

```
{
  "type": "compatapi:multiply_loot",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "factor": 2.0
}
```

# 5. `compatapi:remove_all_except`

## What it does
Keeps only items listed in the whitelist; removes all others.

## Parameters
- whitelist — list of allowed item IDs.
Any item not in this list is removed.

### Before API wraps it

```
{
  "type": "compatapi:remove_all_except",
  "whitelist": ["minecraft:diamond", "minecraft:emerald"]
}
```

### After API wraps it

```
{
  "type": "compatapi:remove_all_except",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "whitelist": ["minecraft:diamond", "minecraft:emerald"]
}
```

# 6. `compatapi:remove_item`

## What it does
Removes all stacks of a specific item from the loot.

## Parameters
- item — the item ID to remove.

### Before API wraps it

```
{
  "type": "compatapi:remove_item",
  "item": "minecraft:rotten_flesh"
}
```

### After API wraps it

```
{
  "type": "compatapi:remove_item",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "item": "minecraft:rotten_flesh"
}
```

# 7. `compatapi:replace_multi_item`

## What it does
Selects one weighted entry (same as `add_multi_item`) and replaces one random existing loot stack with it.

## Parameters (text explanation)
Each entry inside items defines:
- item — ID of the replacement item
- min, max — amount range
- looting_bonus_max — Looting bonus
- weight — chance of picking this entry
If the loot is empty, the modifier does nothing.

### Before API wraps it

```
{
  "type": "compatapi:replace_multi_item",
  "items": [
    { "item": "minecraft:diamond", "min": 1, "max": 2, "looting_bonus_max": 1, "weight": 1 },
    { "item": "minecraft:emerald", "min": 2, "max": 4, "looting_bonus_max": 2, "weight": 3 }
  ]
}
```

### After API wraps it

```
{
  "type": "compatapi:replace_multi_item",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "items": [
    { "item": "minecraft:diamond", "min": 1, "max": 2, "looting_bonus_max": 1, "weight": 1 },
    { "item": "minecraft:emerald", "min": 2, "max": 4, "looting_bonus_max": 2, "weight": 3 }
  ]
}
```

# 8. `compatapi:replace_simple_item`

## What it does
Replaces one random existing loot stack with a new ItemStack.

## Parameters (text explanation)
- item — replacement item ID
- min — minimum count
- max — maximum count
- looting_bonus_max — Looting bonus
If the loot is empty, nothing happens.

### Before API wraps it

```
{
  "type": "compatapi:replace_simple_item",
  "item": "minecraft:diamond",
  "min": 1,
  "max": 3,
  "looting_bonus_max": 1
}
```

### After API wraps it

```
{
  "type": "compatapi:replace_simple_item",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "item": "minecraft:diamond",
  "min": 1,
  "max": 3,
  "looting_bonus_max": 1
}
```

# 9. `compatapi:reroll_loot`

## What it does
Completely replaces the loot with the result of another loot table.

## Parameters (text explanation)
- table — loot table ID used to regenerate the loot.

### Before API wraps it

```
{
  "type": "compatapi:reroll_loot",
  "table": "minecraft:chests/ancient_city"
}
```

### After API wraps it

```
{
  "type": "compatapi:reroll_loot",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "table": "minecraft:chests/ancient_city"
}
```

# 10. `compatapi:transform_item`

## What it does
Applies NBT to items in the generated loot.

## Parameters (text explanation)
- match_item (optional) — if provided, only items matching this ID get transformed; if omitted, all items are transformed.
- nbt — NBT data string applied using merge(), meaning:
- - new keys overwrite old ones
- - missing keys are added
This allows renaming items, adding model data, enchantments, attributes, etc.

### Before API wraps it

```
{
  "type": "compatapi:transform_item",
  "match_item": "minecraft:diamond_sword",
  "nbt": "{display:{Name:'{\"text\":\"OP Sword\",\"color\":\"red\",\"bold\":true}'}}"
}
```

### After API wraps it

```
{
  "type": "compatapi:transform_item",
  "conditions": [
    { "condition": "compatapi:compat_enabled", "owner": "compatdelight", "target": "ad_astra" }
  ],
  "match_item": "minecraft:diamond_sword",
  "nbt": "{display:{Name:'{\"text\":\"OP Sword\",\"color\":\"red\",\"bold\":true}'}}"
}
```
# 11. Global Loot Modifier List

You never create: `forge/loot_modifiers/global_loot_modifiers.json
` 

API generates it automatically based on detected compat modifiers.