# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_vaults/kong/vaults/mocksocket/schema.lua`
- **Size**: 219 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
return {
  name = "mocksocket",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { prefix = { type = "string", match = [[^[%a_][%a%d_]*$]] } },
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

- Generated: 2025-11-15T12:43:57.293767Z

---
*Auto-generated documentation*
