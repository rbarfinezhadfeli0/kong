# Documentation: daos.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/unique-foreign/daos.lua`
- **Size**: 583 bytes
- **Lines**: 25
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  {
    name = "unique_foreigns",
    primary_key = { "id" },
    admin_api_name = "unique-foreigns",
    fields = {
      { id = typedefs.uuid },
      { name = { type = "string" }, },
    },
  },
  {
    name = "unique_references",
    primary_key = { "id" },
    admin_api_name = "unique-references",
    fields = {
      { id = typedefs.uuid },
      { note = { type = "string" }, },
      { unique_foreign = { type = "foreign", reference = "unique_foreigns", on_delete = "cascade", unique = true }, },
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

- Generated: 2025-11-15T12:43:57.271028Z

---
*Auto-generated documentation*
