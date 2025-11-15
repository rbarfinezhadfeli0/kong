# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/translate-backwards-older-plugin/handler.lua`
- **Size**: 225 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```lua
local kong = kong

local TranslateBackwardsOlderPlugin = {
  PRIORITY = 1000,
  VERSION = "0.1.0",
}

function TranslateBackwardsOlderPlugin:access(conf)
    kong.log("access phase")
end

return TranslateBackwardsOlderPlugin

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.268756Z

---
*Auto-generated documentation*
