# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/preserve-nulls/schema.lua`
- **Size**: 730 bytes
- **Lines**: 32
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


local PLUGIN_NAME = "PreserveNulls"

local schema = {
  name = PLUGIN_NAME,
  fields = {
    { consumer = typedefs.no_consumer },
    { protocols = typedefs.protocols_http },
    { config = {
        type = "record",
        fields = {
          { request_header = typedefs.header_name {
              required = true,
              default = "Hello-World" } },
          { response_header = typedefs.header_name {
              required = true,
              default = "Bye-World" } },
          { large = {
              type = "integer",
              default = 100 } },
          { ttl = {
            type = "integer" } },
        },
      },
    },
  },
}

return schema

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:56.094953Z

---
*Auto-generated documentation*
