# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/get-plugin-id/handler.lua`
- **Size**: 205 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```lua
local PluginConfigDumpHandler =  {
  VERSION = "1.0.0",
  PRIORITY = 1,
}

function PluginConfigDumpHandler:access(conf)
  kong.response.exit(200, kong.plugin.get_id())
end

return PluginConfigDumpHandler

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.059286Z

---
*Auto-generated documentation*
