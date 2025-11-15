# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/admin-api-method/schema.lua`
- **Size**: 193 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
return {
  name = "admin-api-method",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { foo = { type = "string" } },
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

- Generated: 2025-11-15T12:43:54.714652Z

---
*Auto-generated documentation*
