# Documentation: schema.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/translate-backwards-older-plugin/schema.lua`
- **Size**: 695 bytes
- **Lines**: 26
- **Type**: text

## Original Source

```lua
return {
  name = "translate-backwards-older-plugin",
  fields = {
    {
      config = {
        type = "record",
        fields = {
          { new_field = { type = "string", default = "new-value" } },
        },
        shorthand_fields = {
          { old_field = {
            type = "string",
            translate_backwards = { 'new_field' },
            deprecation = {
              message = "translate-backwards-older-plugin: config.old_field is deprecated, please use config.new_field instead",
              removal_in_version = "4.0", },
            func = function(value)
              return { new_field = value }
            end
          } },
        },
      },
    },
  },
}

```

## Overview

Schema definition file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.270117Z

---
*Auto-generated documentation*
