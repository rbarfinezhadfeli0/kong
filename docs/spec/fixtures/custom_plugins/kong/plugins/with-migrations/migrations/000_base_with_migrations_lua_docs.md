# Documentation: 000_base_with_migrations.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/with-migrations/migrations/000_base_with_migrations.lua`
- **Size**: 183 bytes
- **Lines**: 12
- **Type**: text

## Original Source

```lua
return {
  postgres = {
    up = [[
      CREATE TABLE IF NOT EXISTS "foos" (
        "color" TEXT PRIMARY KEY
      );

      INSERT INTO foos (color) values ('red');
    ]],
  },
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.278849Z

---
*Auto-generated documentation*
