# Documentation: subsystems.lua

## File Metadata

- **Path**: `kong/db/migrations/subsystems.lua`
- **Size**: 159 bytes
- **Lines**: 5
- **Type**: text

## Original Source

```lua
return {
  { name = "core", namespace = "kong.db.migrations.core", },
  { name = "*plugins", namespace = "kong.plugins.*.migrations", name_pattern = "%s" },
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.609579Z

---
*Auto-generated documentation*
