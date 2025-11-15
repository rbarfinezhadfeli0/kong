# Documentation: parameters.lua

## File Metadata

- **Path**: `kong/db/schema/entities/parameters.lua`
- **Size**: 541 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name               = "parameters",
  primary_key        = { "key", },
  workspaceable      = false,
  generate_admin_api = false,
  cache_key          = { "key" },

  fields = {
    { created_at     = typedefs.auto_timestamp_s },
    { key            = { description = "They key value of a parameter.", type = "string", required = true, unique = true, }, },
    { value          = { description = "The value attached to the key.", type = "string", required = true, }, },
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

- Generated: 2025-11-15T12:43:40.620159Z

---
*Auto-generated documentation*
