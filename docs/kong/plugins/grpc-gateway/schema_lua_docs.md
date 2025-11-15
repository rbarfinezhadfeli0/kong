# Documentation: schema.lua

## File Metadata

- **Path**: `kong/plugins/grpc-gateway/schema.lua`
- **Size**: 429 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name = "grpc-gateway",
  fields = {
    { protocols = typedefs.protocols },
    { config = {
      type = "record",
      fields = {
        {
          proto = {
            description = "Describes the gRPC types and methods.",
            type = "string",
            required = false,
            default = nil,
          },
        },
      },
    }, },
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

- Generated: 2025-11-15T12:43:43.151664Z

---
*Auto-generated documentation*
