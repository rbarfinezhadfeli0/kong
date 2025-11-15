# Documentation: tags.lua

## File Metadata

- **Path**: `kong/db/schema/entities/tags.lua`
- **Size**: 442 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name         = "tags",
  primary_key  = { "tag" },
  endpoint_key = "tag",
  dao          = "kong.db.dao.tags",
  db_export = false,

  fields = {
    { tag          = typedefs.tag, },
    { entity_name  = { description = "The name of the Kong Gateway entity being tagged.", type = "string", required = true }, },
    { entity_id    = typedefs.uuid { required = true }, },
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

- Generated: 2025-11-15T12:43:40.628513Z

---
*Auto-generated documentation*
