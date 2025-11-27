# 1. Declare Dependency

Add this to `mods.toml`:
`dependencies.<modid> = [
  { modId="compatapi", mandatory=true }
]
`

Without this, Compat API ignores your mod completely.

# 2. Create a Compat Module

Place your compat class here: `net.<owner>.<modid>.compats.<target_modid>/YourClass.java
`

Example: `net.compatdelight.compats.create.CreateCompat
`

Inside your class:

```
public class CreateCompat {
    public static void register(IEventBus bus) {
        // register items, blocks, effects, etc
    }
}
```

# 3. Add Data Pack Files

Folder: `data/<owner>/compats/<target_modid>/
`

Example: 

`data/compatdelight/compats/create/recipes/new_dish.json
data/compatdelight/compats/create/loot_modifiers/add_drop.json
`

Nothing else is needed — API handles everything.

# 4. Optional: Check Integration in Code
``` 
if (CompatGate.enabled("compatdelight", "create")) {
    // Integration logic here
}
```


