# Documentation: daos.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/foreign-entity/daos.lua`
- **Size**: 704 bytes
- **Lines**: 29
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  {
    name = "foreign_entities",
    primary_key = { "id" },
    endpoint_key = "name",
    cache_key = { "name" },
    admin_api_name = "foreign-entities",
    fields = {
      { id = typedefs.uuid },
      { name = { type = "string", unique = true } },
      { same = typedefs.uuid },
    },
  },
  {
    name = "foreign_references",
    primary_key = { "id" },
    endpoint_key = "name",
    admin_api_name = "foreign-references",
    fields = {
      { id = typedefs.uuid },
      { name = { type = "string", unique = true } },
      { same = { type = "foreign", reference = "foreign_entities", on_delete = "cascade" } },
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

- Generated: 2025-11-15T12:43:56.052868Z

---
*Auto-generated documentation*
