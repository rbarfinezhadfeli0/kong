# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/init-worker-lua-error/handler.lua`
- **Size**: 218 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
local InitWorkerLuaError = {}


InitWorkerLuaError.PRIORITY = 1000
InitWorkerLuaError.VERSION = "1.0"


function InitWorkerLuaError:init_worker(conf)
  error("this fails intentionally")
end


return InitWorkerLuaError

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.061804Z

---
*Auto-generated documentation*
