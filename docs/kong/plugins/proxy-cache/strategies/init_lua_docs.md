# Documentation: init.lua

## File Metadata

- **Path**: `kong/plugins/proxy-cache/strategies/init.lua`
- **Size**: 561 bytes
- **Lines**: 27
- **Type**: text

## Original Source

```lua
local require = require
local setmetatable = setmetatable


local _M = {}

_M.STRATEGY_TYPES = {
  "memory",
}

-- strategies that store cache data only on the node, instead of
-- cluster-wide. this is typically used to handle purge notifications
_M.LOCAL_DATA_STRATEGIES = {
  memory = true,
  [1]    = "memory",
}

local function require_strategy(name)
  return require("kong.plugins.proxy-cache.strategies." .. name)
end

return setmetatable(_M, {
  __call = function(_, opts)
    return require_strategy(opts.strategy_name).new(opts.strategy_opts)
  end
})

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:44.369247Z

---
*Auto-generated documentation*
