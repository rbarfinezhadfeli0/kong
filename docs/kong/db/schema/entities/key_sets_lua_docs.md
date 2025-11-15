# Documentation: key_sets.lua

## File Metadata

- **Path**: `kong/db/schema/entities/key_sets.lua`
- **Size**: 687 bytes
- **Lines**: 34
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name           = "key_sets",
  dao            = "kong.db.dao.key_sets",
  primary_key    = { "id" },
  endpoint_key   = "name",
  admin_api_name = "key-sets",
  workspaceable  = true,
  ttl            = false,
  fields         = {
    {
      id = typedefs.uuid,
    },
    {
      name = {
        type     = "string",
        description = "The name to associate with the given Key Set.",
        required = false,
        unique   = true,
      },
    },
    {
      tags = typedefs.tags,
    },
    {
      created_at = typedefs.auto_timestamp_s,
    },
    {
      updated_at = typedefs.auto_timestamp_s,
    },
  },
}

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:40.617550Z

---
*Auto-generated documentation*
