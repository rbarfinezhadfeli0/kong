# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/plugin-config-dump/handler.lua`
- **Size**: 189 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```lua
local PluginConfigDumpHandler =  {
  VERSION = "1.0.0",
  PRIORITY = 1,
}

function PluginConfigDumpHandler:access(conf)
  kong.response.exit(200, conf)
end

return PluginConfigDumpHandler

```

## Overview

Configuration file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.084495Z

---
*Auto-generated documentation*
