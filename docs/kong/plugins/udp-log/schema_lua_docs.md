# Documentation: schema.lua

## File Metadata

- **Path**: `kong/plugins/udp-log/schema.lua`
- **Size**: 543 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name = "udp-log",
  fields = {
    { protocols = typedefs.protocols },
    { config = {
        type = "record",
        fields = {
          { host = typedefs.host({ required = true }) },
          { port = typedefs.port({ required = true }) },
          { timeout = { description = "An optional timeout in milliseconds when sending data to the upstream server.", type = "number", default = 10000 }, },
          { custom_fields_by_lua = typedefs.lua_code },
    }, }, },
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

- Generated: 2025-11-15T12:43:44.448261Z

---
*Auto-generated documentation*
