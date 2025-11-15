# Documentation: connector.lua

## File Metadata

- **Path**: `kong/db/strategies/off/connector.lua`
- **Size**: 1191 bytes
- **Lines**: 69
- **Type**: text

## Original Source

```lua
local meta = require "kong.meta"


local OffConnector   = {}
OffConnector.__index = OffConnector


local function ignore()
  return true
end


function OffConnector.new(kong_config)
  local self = {
    database = "off",
    timeout = 1,
    close = ignore,
    connect = ignore,
    truncate_table = ignore,
    truncate = ignore,
    insert_lock = ignore,
    remove_lock = ignore,
    schema_reset = ignore,
  }

  return setmetatable(self, OffConnector)
end


function OffConnector:infos()
  return {
    strategy = "off",
    db_name = "in memory",
    db_desc = "cache",
    db_ver = meta._VERSION,
  }
end


function OffConnector:connect_migrations(opts)
  return {}
end


function OffConnector:query()
  return nil, "cannot perform queries without a database"
end


function OffConnector:schema_migrations(subsystems)
  local rows = {}
  for _, subsystem in ipairs(subsystems) do
    local migs = {}
    for _, mig in ipairs(subsystem.migrations) do
      table.insert(migs, mig.name)
    end
    table.insert(rows, {
      subsystem = subsystem.name,
      executed = migs,
      last_executed = migs[#migs],
      pending = {},
    })
  end
  return rows
end


return OffConnector

```

## Overview

Source code file.

## Components

- 6 function(s)

## Dependencies

- `kong.meta`

## Notes

- Generated: 2025-11-15T12:43:40.664744Z

---
*Auto-generated documentation*
