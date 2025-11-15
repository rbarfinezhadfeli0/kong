# Documentation: migrations.lua

## File Metadata

- **Path**: `kong/db/schema/others/migrations.lua`
- **Size**: 501 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```lua
return {
  name = "migration",
  fields = {
    { name      = { type = "string", required = true } },
    {
      postgres  = {
        type = "record", required = true,
        fields = {
          { up = { type = "string", len_min = 0 } },
          { up_f = { type = "function" } },
          { teardown = { type = "function" } },
        },
      },
    },
  },
  entity_checks = {
    {
      at_least_one_of = {
        "postgres.up", "postgres.up_f", "postgres.teardown"
      },
    },
  },
}

```

## Overview

Schema definition file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.653353Z

---
*Auto-generated documentation*
