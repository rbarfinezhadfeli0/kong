# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/logger/schema.lua`
- **Size**: 311 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  name = "logger",
  fields = {
    {
      protocols = typedefs.protocols { default = { "http", "https", "tcp", "tls", "grpc", "grpcs" } },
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

- Generated: 2025-11-15T12:43:56.072521Z

---
*Auto-generated documentation*
