# Documentation: consumers.lua

## File Metadata

- **Path**: `kong/db/schema/entities/consumers.lua`
- **Size**: 903 bytes
- **Lines**: 36
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name          = "consumers",
  primary_key   = { "id" },
  endpoint_key  = "username",
  workspaceable = true,

  fields        = {
    { id = typedefs.uuid, },
    { created_at = typedefs.auto_timestamp_s },
    { updated_at = typedefs.auto_timestamp_s },
    {
      username = {
        description =
        "The unique username of the Consumer. You must send at least one of username or custom_id with the request.",
        type = "string",
        unique = true
      },
    },
    {
      custom_id =
      {
        description = "Stores the existing unique ID of the consumer. You must send at least one of username or custom_id with the request.",
        type = "string",
        unique = true
      },
    },
    { tags = typedefs.tags },
  },

  entity_checks = {
    { at_least_one_of = { "custom_id", "username" } },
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

- Generated: 2025-11-15T12:43:40.615493Z

---
*Auto-generated documentation*
