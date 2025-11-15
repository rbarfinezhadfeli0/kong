# Documentation: 000_base_unique_foreign.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/unique-foreign/migrations/000_base_unique_foreign.lua`
- **Size**: 420 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
return {
  postgres = {
    up = [[
      CREATE TABLE IF NOT EXISTS "unique_foreigns" (
        "id"   UUID  PRIMARY KEY,
        "name" TEXT
      );

      CREATE TABLE IF NOT EXISTS "unique_references" (
        "id"                 UUID   PRIMARY KEY,
        "note"               TEXT,
        "unique_foreign_id"  UUID   UNIQUE        REFERENCES "unique_foreigns" ("id") ON DELETE CASCADE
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

- Generated: 2025-11-15T12:43:57.273190Z

---
*Auto-generated documentation*
