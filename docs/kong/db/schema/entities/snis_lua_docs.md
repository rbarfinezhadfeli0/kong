# Documentation: snis.lua

## File Metadata

- **Path**: `kong/db/schema/entities/snis.lua`
- **Size**: 690 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"

return {
  name         = "snis",
  primary_key  = { "id" },
  endpoint_key = "name",
  dao          = "kong.db.dao.snis",

  workspaceable = true,

  fields = {
    { id           = typedefs.uuid, },
    { name         = typedefs.wildcard_host { required = true, unique = true, unique_across_ws = true }},
    { created_at   = typedefs.auto_timestamp_s },
    { updated_at   = typedefs.auto_timestamp_s },
    { tags         = typedefs.tags },
    { certificate  = { description = "The id (a UUID) of the certificate with which to associate the SNI hostname.", type = "foreign", reference = "certificates", required = true }, },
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

- Generated: 2025-11-15T12:43:40.627437Z

---
*Auto-generated documentation*
