# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/reconfiguration-completion/handler.lua`
- **Size**: 858 bytes
- **Lines**: 30
- **Type**: text

## Original Source

```lua
local kong_meta = require "kong.meta"

local ReconfigurationCompletionHandler = {
  VERSION = kong_meta.version,
  PRIORITY = 2000000,
}


function ReconfigurationCompletionHandler:rewrite(conf)
  local status = "unknown"
  local if_kong_configuration_version = kong.request and kong.request.get_header('if-kong-configuration-version')
  if if_kong_configuration_version then
    if if_kong_configuration_version ~= conf.version then
      return kong.response.error(
        503,
        "Service Unavailable",
        {
          ["X-Kong-Reconfiguration-Status"] = "pending",
          ["Retry-After"] = tostring((kong.configuration.worker_state_update_frequency or 1) + 1),
        }
      )
    else
      status = "complete"
    end
  end
  kong.response.set_header("X-Kong-Reconfiguration-Status", status)
end

return ReconfigurationCompletionHandler

```

## Overview

Configuration file.

## Components

- 1 function(s)

## Dependencies

- `kong.meta`

## Notes

- Generated: 2025-11-15T12:43:56.096377Z

---
*Auto-generated documentation*
