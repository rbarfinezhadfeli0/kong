# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/invalid-schema/schema.lua`
- **Size**: 188 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
return {
  name = "invalid-schema",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { foo = { type = "bar" } },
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

- Generated: 2025-11-15T12:43:56.065673Z

---
*Auto-generated documentation*
