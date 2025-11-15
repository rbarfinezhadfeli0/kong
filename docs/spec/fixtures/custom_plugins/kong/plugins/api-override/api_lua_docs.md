# Documentation: api.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/api-override/api.lua`
- **Size**: 557 bytes
- **Lines**: 26
- **Type**: text

## Original Source

```lua
local kong = kong


return {
  ["/routes"] = {
    schema = kong.db.routes.schema,
    GET = function(_, _, _, parent)
      kong.response.set_header("Kong-Api-Override", "ok")
      return parent()
    end,
    POST = function(_, _, _, parent)
      kong.response.set_header("Kong-Api-Override", "ok")
      return parent()
    end,
  },
  ["/services"] = {
    schema = kong.db.services.schema,
    methods = {
      GET = function(_, _, _, parent)
        kong.response.set_header("Kong-Api-Override", "ok")
        return parent()
      end
    }
  }
}

```

## Overview

API implementation file.

## Components

- 3 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:54.716280Z

---
*Auto-generated documentation*
