# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/request-transformer/handler.lua`
- **Size**: 304 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local access = require "kong.plugins.request-transformer.access"
local kong_meta = require "kong.meta"


local RequestTransformerHandler = {
  VERSION = kong_meta.version,
  PRIORITY = 801,
}


function RequestTransformerHandler:access(conf)
  access.execute(conf)
end


return RequestTransformerHandler

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.meta`
- `kong.plugins.request-transformer.access`

## Notes

- Generated: 2025-11-15T12:43:44.394378Z

---
*Auto-generated documentation*
