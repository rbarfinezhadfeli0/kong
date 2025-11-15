# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/session/handler.lua`
- **Size**: 423 bytes
- **Lines**: 23
- **Type**: text

## Original Source

```lua
local access = require "kong.plugins.session.access"
local header_filter = require "kong.plugins.session.header_filter"
local kong_meta = require "kong.meta"


local KongSessionHandler = {
  PRIORITY = 1900,
  VERSION = kong_meta.version,
}


function KongSessionHandler:header_filter(conf)
  header_filter.execute(conf)
end


function KongSessionHandler:access(conf)
  access.execute(conf)
end


return KongSessionHandler

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `kong.plugins.session.header_filter`
- `kong.meta`
- `kong.plugins.session.access`

## Notes

- Generated: 2025-11-15T12:43:44.419056Z

---
*Auto-generated documentation*
