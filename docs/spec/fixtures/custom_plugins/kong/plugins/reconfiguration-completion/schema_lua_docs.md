# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/reconfiguration-completion/schema.lua`
- **Size**: 435 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name   = "reconfiguration-completion",
  fields = {
    { protocols = typedefs.protocols },
    { config = {
      type   = "record",
      fields = {
        { version = { description = "Client-assigned version number for the current Kong Gateway configuration",
                      type = "string",
                      required = true, } },
      },
    }, },
  }
}

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:56.097762Z

---
*Auto-generated documentation*
