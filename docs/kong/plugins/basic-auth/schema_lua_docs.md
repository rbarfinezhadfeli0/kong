# Documentation: schema.lua

## File Metadata

- **Path**: `kong/plugins/basic-auth/schema.lua`
- **Size**: 1172 bytes
- **Lines**: 18
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"


return {
  name = "basic-auth",
  fields = {
    { consumer = typedefs.no_consumer },
    { protocols = typedefs.protocols_http },
    { config = {
        type = "record",
        fields = {
          { anonymous = { description = "An optional string (Consumer UUID or username) value to use as an “anonymous” consumer if authentication fails. If empty (default null), the request will fail with an authentication failure `4xx`. Please note that this value must refer to the Consumer `id` or `username` attribute, and **not** its `custom_id`.", type = "string" }, },
          { hide_credentials = { description = "An optional boolean value telling the plugin to show or hide the credential from the upstream service. If `true`, the plugin will strip the credential from the request (i.e. the `Authorization` header) before proxying it.", type = "boolean", required = true, default = false }, },
          { realm = { description = "When authentication fails the plugin sends `WWW-Authenticate` header with `realm` attribute value.", type = "string", required = true, default = "service" }, },
    }, }, },
  },
}

```

## Overview

Schema definition file.

## Components

*No major components*

## Dependencies

- `the`
- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:43.125656Z

---
*Auto-generated documentation*
