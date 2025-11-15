# Documentation: 000_base_transformations.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/transformations/migrations/000_base_transformations.lua`
- **Size**: 296 bytes
- **Lines**: 15
- **Type**: text

## Original Source

```lua
return {
  postgres = {
    up = [[
      CREATE TABLE IF NOT EXISTS "transformations" (
        "id"          UUID  PRIMARY KEY,
        "name"        TEXT,
        "secret"      TEXT,
        "hash_secret" BOOLEAN,
        "meta"        TEXT,
        "case"        TEXT
      );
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

- Generated: 2025-11-15T12:43:57.264758Z

---
*Auto-generated documentation*
