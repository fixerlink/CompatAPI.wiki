# 1. Example modifier (before API wraps it)

```
{
  "type": "compatapi:add_simple_item",
  "item": "minecraft:beef",
  "min": 1,
  "max": 3,
  "looting_bonus_max": 1
}
```

# 2. API automatically transforms it into:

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

You never need to write this manually.

# 3. Global Loot Modifier List

You never create: `forge/loot_modifiers/global_loot_modifiers.json
` 

API generates it automatically based on detected compat modifiers.