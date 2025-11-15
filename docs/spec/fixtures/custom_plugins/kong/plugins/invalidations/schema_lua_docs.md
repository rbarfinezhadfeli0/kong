# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/invalidations/schema.lua`
- **Size**: 401 bytes
- **Lines**: 28
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  name = "invalidations",
  fields = {
    {
      protocols = typedefs.protocols {
        default = {
          "http",
          "https",
          "tcp",
          "tls",
          "grpc",
          "grpcs"
        },
      },
    },
    {
      config = {
        type = "record",
        fields = {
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

- Generated: 2025-11-15T12:43:56.068241Z

---
*Auto-generated documentation*
