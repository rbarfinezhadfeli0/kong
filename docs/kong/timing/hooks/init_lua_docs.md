# Documentation: init.lua

## File Metadata

- **Path**: `kong/timing/hooks/init.lua`
- **Size**: 310 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```lua
local _M = {}

-- order matters
local HOOKS = {
  "socket",
  "dns",
  "http",
  "redis",
}


function _M.register_hooks(timing_module)
  for _, hook_name in ipairs(HOOKS) do
    local hook_module = require("kong.timing.hooks." .. hook_name)
    hook_module.register_hooks(timing_module)
  end
end


return _M

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:45.680301Z

---
*Auto-generated documentation*
