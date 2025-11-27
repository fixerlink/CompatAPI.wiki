Compat API adds: `compatapi:compat_enabled
`

The condition evaluates three requirements:

1. The target mod is installed.
Compat API verifies that the mod specified as the integration target actually exists in the mod list.
2. The integration toggle is enabled.
Each owner/target pair has a configuration toggle.
If the user disables an integration, it will not load.
3. The owning mod explicitly depends on Compat API.
This ensures integrations only activate for mods that intentionally use Compat API.

If any of these checks fail, the compatibility module — including its loot modifiers, data pack subtree, or compat class — is skipped safely and without errors.

