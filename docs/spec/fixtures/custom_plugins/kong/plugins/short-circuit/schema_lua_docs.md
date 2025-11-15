# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/short-circuit/schema.lua`
- **Size**: 436 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  name = "short-circuit",
  fields = {
    {
      protocols = typedefs.protocols { default = { "http", "https", "tcp", "tls" } },
    },
    {
      config = {
        type = "record",
        fields = {
          { status  = { type = "integer", default = 503 } },
          { message = { type = "string", default = "short-circuited" } },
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

- Generated: 2025-11-15T12:43:57.251843Z

---
*Auto-generated documentation*
