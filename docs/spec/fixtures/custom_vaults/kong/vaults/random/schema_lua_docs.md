# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_vaults/kong/vaults/random/schema.lua`
- **Size**: 414 bytes
- **Lines**: 20
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name = "random",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { prefix = { type = "string" } },
          { suffix = { type = "string" } },
          { ttl           = typedefs.ttl },
          { neg_ttl       = typedefs.ttl },
          { resurrect_ttl = typedefs.ttl },
        },
      },
    },
  },
}

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:57.296092Z

---
*Auto-generated documentation*
