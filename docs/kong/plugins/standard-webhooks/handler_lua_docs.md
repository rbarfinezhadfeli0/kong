# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/standard-webhooks/handler.lua`
- **Size**: 251 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```lua
local plugin = require "kong.plugins.standard-webhooks.internal"

local StandardWebhooks = {
    VERSION = require("kong.meta").version,
    PRIORITY = 760
}

function StandardWebhooks:access(conf)
    plugin.access(conf)
end

return StandardWebhooks

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.plugins.standard-webhooks.internal`

## Notes

- Generated: 2025-11-15T12:43:44.430920Z

---
*Auto-generated documentation*
