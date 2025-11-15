# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/fail-once-auth/handler.lua`
- **Size**: 345 bytes
- **Lines**: 18
- **Type**: text

## Original Source

```lua
-- a plugin fixture to force one authentication failure

local FailOnceAuth =  {
  VERSION = "0.1-t",
  PRIORITY = 1000,
}

local failed = {}

function FailOnceAuth:access(conf)
  if not failed[conf.service_id] then
    failed[conf.service_id] = true
    return kong.response.exit(401, { message = conf.message })
  end
end

return FailOnceAuth

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.047478Z

---
*Auto-generated documentation*
