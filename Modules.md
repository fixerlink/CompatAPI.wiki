Modules are internal feature toggles for a modid, allowing a mod to be split into independently enabled subsystems. Modules are not tied to external target mods.

# 1. Module Discovery
Compat API automatically detects modules from the following paths:
## Code
`net/<modid>/modules/<module_id>/`

## Data
`data/<modid>/modules/<module_id>/`

No manual registration code is required.

# 2. Module Configuration
Each modid receives a modules section in its config:

```
[modules]
example_module = true
extra_feature = false
```

If a module entry is missing, it is treated as enabled (fail-open).

# 3. Module Data Pack Injection
If a module is enabled, Compat API injects a built-in data pack:
`compatapi:<modid>:modules:<module>`

All standard data types are supported:
* recipes
* loot tables
* tags
* advancements
* functions
* loot modifiers

# 4. Module Loot Condition
Compat API provides the condition:
`compatapi:module_enabled`

JSON format:
```
{
  "condition": "compatapi:module_enabled",
  "modid": "compatdelight",
  "module": "example_module"
}
```

This condition is automatically added to loot modifiers inside module data packs.

# 5. Module Code Execution
Module classes are discovered and loaded automatically. Execution is gated at runtime:
* if a module is disabled, all hooks and event listeners are skipped
* listeners may still be registered, but are never executed

This guarantees safe disabling without crashes or side effects.
