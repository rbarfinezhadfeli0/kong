# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/statsd/handler.lua`
- **Size**: 242 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local log = require "kong.plugins.statsd.log"
local kong_meta = require "kong.meta"


local StatsdHandler = {
  PRIORITY = 11,
  VERSION = kong_meta.version,
}


function StatsdHandler:log(conf)
  log.execute(conf)
end


return StatsdHandler

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.meta`
- `kong.plugins.statsd.log`

## Notes

- Generated: 2025-11-15T12:43:44.435850Z

---
*Auto-generated documentation*
