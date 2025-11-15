# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/short-circuit/handler.lua`
- **Size**: 774 bytes
- **Lines**: 41
- **Type**: text

## Original Source

```lua
local cjson = require "cjson"


local kong = kong
local tostring = tostring
local init_worker_called = false


local ShortCircuitHandler =  {
  VERSION = "0.1-t",
  PRIORITY = 1000000,
}


function ShortCircuitHandler:init_worker()
  init_worker_called = true
end


function ShortCircuitHandler:access(conf)
  return kong.response.exit(conf.status, {
    status  = conf.status,
    message = conf.message,
  }, {
    ["Kong-Init-Worker-Called"] = tostring(init_worker_called),
  })
end


function ShortCircuitHandler:preread(conf)
  local message = cjson.encode({
    status             = conf.status,
    message            = conf.message,
    init_worker_called = init_worker_called,
  })
  return kong.response.exit(conf.status, message)
end


return ShortCircuitHandler

```

## Overview

Source code file.

## Components

- 3 function(s)

## Dependencies

- `cjson`

## Notes

- Generated: 2025-11-15T12:43:57.249837Z

---
*Auto-generated documentation*
