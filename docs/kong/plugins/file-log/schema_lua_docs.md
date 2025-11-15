# Documentation: schema.lua

## File Metadata

- **Path**: `kong/plugins/file-log/schema.lua`
- **Size**: 774 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  name = "file-log",
  fields = {
    { protocols = typedefs.protocols },
    { config = {
        type = "record",
        fields = {
          { path = { description = "The file path of the output log file. The plugin creates the log file if it doesn't exist yet.", type = "string",
                     required = true,
                     match = [[^[^%s*&%%\`][^*&%%\`]*[^%s*&%%\`]$]],
                     err = "not a valid filename",
          }, },
          { reopen = { description = "Determines whether the log file is closed and reopened on every request.", type = "boolean", required = true, default = false }, },
          { custom_fields_by_lua = typedefs.lua_code },
        },
    }, },
  }
}

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:43.146736Z

---
*Auto-generated documentation*
