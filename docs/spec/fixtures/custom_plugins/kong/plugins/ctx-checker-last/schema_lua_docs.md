# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/ctx-checker-last/schema.lua`
- **Size**: 709 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```lua
return {
  name = "ctx-checker-last",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { ctx_set_field   = { type = "string" } },
          { ctx_set_value   = { type = "string", default = "set_by_ctx_checker" } },
          { ctx_set_array   = { type = "array", elements = { type = "string" } } },
          { ctx_check_field = { type = "string" } },
          { ctx_check_value = { type = "string" } },
          { ctx_check_array = { type = "array", elements = { type = "string" } } },
          { ctx_kind        = { type = "string", default = "ngx.ctx" } },
          { ctx_throw_error = { type = "boolean", default = false } },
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

- Generated: 2025-11-15T12:43:56.019160Z

---
*Auto-generated documentation*
