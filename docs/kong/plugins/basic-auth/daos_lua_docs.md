# Documentation: daos.lua

## File Metadata

- **Path**: `kong/plugins/basic-auth/daos.lua`
- **Size**: 1092 bytes
- **Lines**: 32
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"
local crypto = require "kong.plugins.basic-auth.crypto"

return {
  {
    name = "basicauth_credentials",
    primary_key = { "id" },
    cache_key = { "username" },
    endpoint_key = "username",
    workspaceable = true,
    admin_api_name = "basic-auths",
    admin_api_nested_name = "basic-auth",
    fields = {
      { id = typedefs.uuid },
      { created_at = typedefs.auto_timestamp_s },
      { consumer = { type = "foreign", reference = "consumers", required = true, on_delete = "cascade" }, },
      { username = { type = "string", required = true, unique = true }, },
      { password = { type = "string", required = true, encrypted = true }, }, -- encrypted = true is a Kong Enterprise Exclusive feature, it does nothing in Kong CE
      { tags     = typedefs.tags },
    },
    transformations = {
      {
        input = { "password" },
        needs = { "consumer.id" },
        on_write = function(password, consumer_id)
          return { password = crypto.hash(consumer_id, password) }
        end,
      },
    },
  },
}

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.db.schema.typedefs`
- `kong.plugins.basic-auth.crypto`

## Notes

- Generated: 2025-11-15T12:43:43.119171Z

---
*Auto-generated documentation*
