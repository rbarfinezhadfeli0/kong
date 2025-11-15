# Documentation: schema.lua

## File Metadata

- **Path**: `kong/vaults/env/schema.lua`
- **Size**: 305 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
return {
  name = "env",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { prefix = { type = "string", match = [[^[%a_-][%a%d_-]*$]], description = "The prefix for the environment variable that the value will be stored in." } },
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

- Generated: 2025-11-15T12:43:45.745287Z

---
*Auto-generated documentation*
