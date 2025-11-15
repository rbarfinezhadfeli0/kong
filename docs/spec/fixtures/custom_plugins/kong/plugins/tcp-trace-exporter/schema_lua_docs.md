# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/tcp-trace-exporter/schema.lua`
- **Size**: 386 bytes
- **Lines**: 18
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name = "tcp-trace-exporter",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { host = typedefs.host({ required = true }), },
          { port = typedefs.port({ required = true }), },
          { custom_spans = { type = "boolean", default = false }, }
        }
      }
    }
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

- Generated: 2025-11-15T12:43:57.261340Z

---
*Auto-generated documentation*
