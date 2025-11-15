# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/fail-once-auth/schema.lua`
- **Size**: 219 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
return {
  name = "fail-once-auth",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { message = { type = "string", default = "try again!" } },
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

- Generated: 2025-11-15T12:43:56.049150Z

---
*Auto-generated documentation*
