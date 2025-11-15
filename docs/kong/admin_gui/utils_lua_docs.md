# Documentation: utils.lua

## File Metadata

- **Path**: `kong/admin_gui/utils.lua`
- **Size**: 500 bytes
- **Lines**: 33
- **Type**: text

## Original Source

```lua
local _M = {}


-- return first listener matching filters
function _M.select_listener(listeners, filters)
  for _, listener in ipairs(listeners) do
    local match = true

    for filter, value in pairs(filters) do
      if listener[filter] ~= value then
        match = false
        break
      end
    end

    if match then
      return listener
    end
  end
end


function _M.prepare_variable(variable)
  if variable == nil then
    return ""
  end

  return tostring(variable)
end


return _M

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:38.241889Z

---
*Auto-generated documentation*
