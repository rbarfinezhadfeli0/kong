# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_vaults/kong/vaults/echo/schema.lua`
- **Size**: 228 bytes
- **Lines**: 15
- **Type**: text

## Original Source

```lua
return {
  name = "echo",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { prefix = { type = "string" } },
          { suffix = { type = "string" } },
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

- Generated: 2025-11-15T12:43:57.289121Z

---
*Auto-generated documentation*
