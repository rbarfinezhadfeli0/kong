# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/error-generator/schema.lua`
- **Size**: 893 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  name = "error-generator",
  fields = {
    { consumer = typedefs.no_consumer },
    { protocols = typedefs.protocols_http },
    { config = {
        type = "record",
        fields = {
          { certificate   = { type = "boolean", required = false, default = false } },
          { rewrite       = { type = "boolean", required = false, default = false } },
          { preread       = { type = "boolean", required = false, default = false } },
          { access        = { type = "boolean", required = false, default = false } },
          { header_filter = { type = "boolean", required = false, default = false } },
          { body_filter   = { type = "boolean", required = false, default = false } },
          { log           = { type = "boolean", required = false, default = false } },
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

- Generated: 2025-11-15T12:43:56.043723Z

---
*Auto-generated documentation*
