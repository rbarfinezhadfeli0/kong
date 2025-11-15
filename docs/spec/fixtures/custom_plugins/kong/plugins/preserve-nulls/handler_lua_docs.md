# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/preserve-nulls/handler.lua`
- **Size**: 408 bytes
- **Lines**: 18
- **Type**: text

## Original Source

```lua
local kong = kong

local PreserveNullsHandler = {
  PRIORITY = 1000,
  VERSION = "0.1.0",
}

function PreserveNullsHandler:access(plugin_conf)
  kong.service.request.set_header(plugin_conf.request_header, "this is on a request")
end

function PreserveNullsHandler:header_filter(plugin_conf)
  kong.response.set_header(plugin_conf.response_header, "this is on the response")
end


return PreserveNullsHandler

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.093133Z

---
*Auto-generated documentation*
