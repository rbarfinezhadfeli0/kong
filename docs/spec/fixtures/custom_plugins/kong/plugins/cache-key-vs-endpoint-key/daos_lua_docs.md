# Documentation: daos.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/cache-key-vs-endpoint-key/daos.lua`
- **Size**: 821 bytes
- **Lines**: 32
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  {
    name = "ck_vs_ek_testcase",
    primary_key = { "id" },
    endpoint_key = "name",
    cache_key = { "route", "service" },
    fields = {
      { id = typedefs.uuid },
      { name = typedefs.utf8_name }, -- this typedef declares 'unique = true'
      { service = { type = "foreign", reference = "services", on_delete = "cascade",
                    default = ngx.null, unique = true }, },
      { route   = { type = "foreign", reference = "routes", on_delete = "cascade",
                    default = ngx.null, unique = true }, },
    },
    entity_checks = {
      { mutually_exclusive = {
          "service",
          "route",
        }
      },
      { at_least_one_of = {
          "service",
          "route",
        }
      }
    }
  }
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:54.719263Z

---
*Auto-generated documentation*
