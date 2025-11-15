# Documentation: api.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/admin-api-method/api.lua`
- **Size**: 487 bytes
- **Lines**: 20
- **Type**: text

## Original Source

```lua
return {
  ["/method_without_exit"] = {
    GET = function()
      kong.response.set_status(201)
      kong.response.set_header("x-foo", "bar")
      ngx.print("hello")
    end,
  },
  ["/parsed_params"] = {
    -- The purpose of the dummy filter is to let `parse_params`
    -- of api/api_helpers.lua to be called twice.
    before = function(self, db, helpers, parent)
    end,

    POST = function(self, db, helpers, parent)
      kong.response.exit(200, self.params)
    end,
  },
}

```

## Overview

API implementation file.

## Components

- 3 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:54.712529Z

---
*Auto-generated documentation*
