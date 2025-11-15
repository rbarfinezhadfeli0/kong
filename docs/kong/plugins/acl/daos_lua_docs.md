# Documentation: daos.lua

## File Metadata

- **Path**: `kong/plugins/acl/daos.lua`
- **Size**: 521 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  {
    dao = "kong.plugins.acl.acls",
    name = "acls",
    primary_key = { "id" },
    cache_key = { "consumer", "group" },
    workspaceable = true,
    fields = {
      { id = typedefs.uuid },
      { created_at = typedefs.auto_timestamp_s },
      { consumer = { type = "foreign", reference = "consumers", required = true, on_delete = "cascade" }, },
      { group = { type = "string", required = true } },
      { tags  = typedefs.tags },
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

- Generated: 2025-11-15T12:43:41.953436Z

---
*Auto-generated documentation*
