# Documentation: timer.lua

## File Metadata

- **Path**: `kong/cmd/utils/timer.lua`
- **Size**: 427 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
local _M = {}

function _M.shutdown()
  if _G.timerng then
    pcall(_G.timerng.destroy, _G.timerng)
  end

  -- kong.init_worker() stashes the timerng instance within the kong global and
  -- removes the _G.timerng reference, so check there too
  if _G.kong and _G.kong.timer and _G.kong.timer ~= _G.timerng then
    pcall(_G.kong.timer.destroy, _G.kong.timer)
    _G.kong.timer = nil
  end

  _G.timerng = nil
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

- Generated: 2025-11-15T12:43:39.428113Z

---
*Auto-generated documentation*
