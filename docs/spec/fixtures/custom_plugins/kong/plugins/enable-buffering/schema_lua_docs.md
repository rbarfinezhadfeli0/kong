# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/enable-buffering/schema.lua`
- **Size**: 378 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```lua
return {
  name = "enable-buffering",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          {
            phase = {
              type = "string",
              default = "header_filter",
            },
          },
          {
            mode = {
              type = "string",
            },
          },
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

- Generated: 2025-11-15T12:43:56.039116Z

---
*Auto-generated documentation*
