# Documentation: enable-buffering.lua

## File Metadata

- **Path**: `kong/llm/plugin/shared-filters/enable-buffering.lua`
- **Size**: 431 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
local _M = {
  NAME = "enable-buffering",
  STAGE = "REQ_INTROSPECTION",
  DESCRIPTION = "set the response to buffering mode",
}

local ai_plugin_ctx = require("kong.llm.plugin.ctx")
local get_global_ctx, _ = ai_plugin_ctx.get_global_accessors(_M.NAME)

function _M:run(_)
  if ngx.get_phase() == "access" and (not get_global_ctx("stream_mode")) then
    kong.service.request.enable_buffering()
  end

  return true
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

- Generated: 2025-11-15T12:43:40.773242Z

---
*Auto-generated documentation*
