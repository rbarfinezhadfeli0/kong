# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/request-aware-table/handler.lua`
- **Size**: 641 bytes
- **Lines**: 42
- **Type**: text

## Original Source

```lua
local RAT = require "kong.tools.request_aware_table"

local kong = kong
local tab

local _M = {
  PRIORITY = 1001,
  VERSION = "1.0",
}

local function access_table()
  -- write access
  tab.foo = "bar"
  tab.bar = "baz"
  -- read/write access
  tab.baz = tab.foo .. tab.bar
end


function _M:access(conf)
  local query = kong.request.get_query()
  if query.new_tab == "true" then
    -- new table
    tab = RAT.new()
    ngx.exit(200)
  end

  if query.clear == "true" then
    -- clear table
    tab:clear()
    ngx.exit(200)
  end

  -- access multiple times during same request
  for _ = 1, 3 do
    access_table()
  end
end


return _M

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `kong.tools.request_aware_table`

## Notes

- Generated: 2025-11-15T12:43:56.108552Z

---
*Auto-generated documentation*
