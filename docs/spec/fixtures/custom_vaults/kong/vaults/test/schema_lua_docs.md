# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_vaults/kong/vaults/test/schema.lua`
- **Size**: 489 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  name = "test",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { default_value     = { type = "string", required = false } },
          { default_value_ttl = { type = "number", required = false } },
          { ttl                 = typedefs.ttl },
          { neg_ttl             = typedefs.ttl },
          { resurrect_ttl       = typedefs.ttl },
        },
      },
    },
  },
}

```

## Overview

Test file containing test cases.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:57.298875Z

---
*Auto-generated documentation*
