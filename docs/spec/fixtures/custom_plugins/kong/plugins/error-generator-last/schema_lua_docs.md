# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/error-generator-last/schema.lua`
- **Size**: 759 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
return {
  name = "error-generator-last",
  fields = {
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

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.041284Z

---
*Auto-generated documentation*
