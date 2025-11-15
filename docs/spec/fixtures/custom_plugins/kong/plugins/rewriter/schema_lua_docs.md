# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/rewriter/schema.lua`
- **Size**: 249 bytes
- **Lines**: 15
- **Type**: text

## Original Source

```lua
return {
  name = "rewriter",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { value = { type = "string" } },
          { extra = { type = "string", default = "extra" } },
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

- Generated: 2025-11-15T12:43:56.114396Z

---
*Auto-generated documentation*
