# Documentation: daos.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/plugin-with-custom-dao/daos.lua`
- **Size**: 238 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  {
    dao = "kong.plugins.plugin-with-custom-dao.custom_dao",
    name = "custom_dao",
    primary_key = { "id" },
    fields = {
      { id = typedefs.uuid },
    },
  },
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:56.087754Z

---
*Auto-generated documentation*
