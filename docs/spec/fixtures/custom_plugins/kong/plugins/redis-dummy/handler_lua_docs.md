# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/redis-dummy/handler.lua`
- **Size**: 168 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```lua
local kong = kong

local RedisDummy = {
  PRIORITY = 1000,
  VERSION = "0.1.0",
}

function RedisDummy:access(conf)
    kong.log("access phase")
end

return RedisDummy

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.098712Z

---
*Auto-generated documentation*
