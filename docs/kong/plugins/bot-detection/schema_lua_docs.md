# Documentation: schema.lua

## File Metadata

- **Path**: `kong/plugins/bot-detection/schema.lua`
- **Size**: 855 bytes
- **Lines**: 23
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name = "bot-detection",
  fields = {
    { consumer = typedefs.no_consumer },
    { protocols = typedefs.protocols_http },
    { config = {
        type = "record",
        fields = {
          { allow = { description = "An array of regular expressions that should be allowed. The regular expressions will be checked against the `User-Agent` header.", type = "array",
              elements = { type = "string", is_regex = true },
              default = {},
          }, },
          { deny = { description = "An array of regular expressions that should be denied. The regular expressions will be checked against the `User-Agent` header.", type = "array",
              elements = { type = "string", is_regex = true },
              default = {},
          }, },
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

- Generated: 2025-11-15T12:43:43.133147Z

---
*Auto-generated documentation*
