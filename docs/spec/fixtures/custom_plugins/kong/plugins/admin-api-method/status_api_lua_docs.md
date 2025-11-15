# Documentation: status_api.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/admin-api-method/status_api.lua`
- **Size**: 123 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
return {
 ["/hello"] = {
    GET = function()
      kong.response.exit(200, { hello = "from status api" })
    end,
  },
}

```

## Overview

API implementation file.

## Components

- 1 function(s)

## Dependencies

- `status`

## Notes

- Generated: 2025-11-15T12:43:54.715505Z

---
*Auto-generated documentation*
