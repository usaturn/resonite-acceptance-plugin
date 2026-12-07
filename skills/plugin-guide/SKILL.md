---
name: "acceptance-plugin"
description: Use when you work with the resonite-acceptance-plugin ResoLoop plugin and need to run its command or use its UIX recipe.
---

# resonite-acceptance-plugin

- Run the command with `resoloop [--project DIR] resonite-acceptance-plugin [ARGS...]`. It prints a greeting and each argument.
- The UIX recipe is `resonite-acceptance-plugin:card`. Look at it with `resoloop uix recipe describe resonite-acceptance-plugin:card`.
- Check that the plugin is installed and unmodified with `resoloop plugin list`.
- Since 0.1.1, the greeting includes the plugin version.
