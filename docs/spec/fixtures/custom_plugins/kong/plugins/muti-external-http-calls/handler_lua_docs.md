# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/muti-external-http-calls/handler.lua`
- **Size**: 414 bytes
- **Lines**: 23
- **Type**: text

## Original Source

```lua
local http = require "resty.http"

local EnableBuffering = {
  PRIORITY = 1000000,
  VERSION = "1.0",
}


function EnableBuffering:access(conf)
  local httpc = http.new()
  httpc:set_timeout(1)

  for suffix = 0, conf.calls - 1 do
    local uri = "http://really.really.really.really.really.really.not.exists." .. suffix
    pcall(function()
      httpc:request_uri(uri)
    end)
  end
end


return EnableBuffering

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `resty.http`

## Notes

- Generated: 2025-11-15T12:43:56.075634Z

---
*Auto-generated documentation*
