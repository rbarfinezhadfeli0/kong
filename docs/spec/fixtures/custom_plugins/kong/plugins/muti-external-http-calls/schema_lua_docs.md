# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/muti-external-http-calls/schema.lua`
- **Size**: 283 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
return {
  name = "muti-external-http-calls",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          {
            calls = {
              type = "number",
              required = true,
            },
          }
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

- Generated: 2025-11-15T12:43:56.078574Z

---
*Auto-generated documentation*
