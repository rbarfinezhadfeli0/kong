# Documentation: 000_base_foreign_entity.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/foreign-entity/migrations/000_base_foreign_entity.lua`
- **Size**: 651 bytes
- **Lines**: 25
- **Type**: text

## Original Source

```lua
return {
  postgres = {
    up = [[
      CREATE TABLE IF NOT EXISTS "foreign_entities" (
        "id"    UUID   PRIMARY KEY,
        "name"  TEXT   UNIQUE,
        "same"  UUID
      );

      CREATE TABLE IF NOT EXISTS "foreign_references" (
        "id"       UUID   PRIMARY KEY,
        "name"     TEXT   UNIQUE,
        "same_id"  UUID   REFERENCES "foreign_entities" ("id") ON DELETE CASCADE
      );

      DO $$
      BEGIN
        CREATE INDEX IF NOT EXISTS "foreign_references_fkey_same" ON "foreign_references" ("same_id");
      EXCEPTION WHEN UNDEFINED_COLUMN THEN
        -- Do nothing, accept existing state
      END$$;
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

- Generated: 2025-11-15T12:43:56.055460Z

---
*Auto-generated documentation*
