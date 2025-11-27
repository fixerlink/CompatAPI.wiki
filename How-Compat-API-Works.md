# 1. Mod Filtering (Dependency Check) 

Compat API scans only mods that explicitly declare a dependency on compatapi. If a mod does not list Compat API in its mods.toml, the system fully ignores it.

Example (required):
`dependencies.<modid> = [
  { modId="compatapi", mandatory=true }
]
`

# 2. Compat Code Discovery

Compat API scans mod files for classes located under the path: `net/<owner>/<modid>/compats/<target_modid>/
`
Corresponding Java package: `net.<owner>.<modid>.compats.<target_modid>.<AnyClass>
`
These classes are treated as compat modules.

# 3. Automatic Hook Invocation

If a compat class contains any of the following static methods: `register(IEventBus)
bootstrap(IEventBus)
init(IEventBus)
` 
Compat API automatically invokes one of them (if found).
This allows each compat module to register its items, blocks, effects, etc., without modifying the main mod class.

# 4. Automatic Data Pack Injection

If a mod provides this folder: `data/<owner>/<modid>/compats/<target_modid>/
`
Compat API creates a virtual built-in data pack containing that subtree.

This pack loads only if:
- the target mod (<target_modid>) is installed
- the integration toggle is enabled
- the mod declares Compat API as a dependency

All file types are supported:
- recipes
- loot tables
- tags
- advancements
- functions
- predicates
- loot modifiers

# 5. Loot Modifiers Auto-Wrapping

All loot modifiers inside compat data packs are automatically:
- wrapped with `compatapi:compat_enabled`
- added to a generated `forge:loot_modifiers/global_loot_modifiers.json`

You do not need to manually manage the global list.

# 6. Compatibility Conditions
Compat API provides: `compatapi:compat_enabled`
This condition validates:
1. Target mod is loaded
2. Owner’s toggle for this integration is enabled
3. Owner mod explicitly depends on Compat API

If any of these fail — integration is disabled.

# 7. Error Isolation
All errors inside compat modules are logged and skipped. Compat API never allows integration failures to crash the game.
