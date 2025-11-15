# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/response-ratelimiting/handler.lua`
- **Size**: 844 bytes
- **Lines**: 35
- **Type**: text

## Original Source

```lua
-- Copyright (C) Kong Inc.

local access = require "kong.plugins.response-ratelimiting.access"
local log = require "kong.plugins.response-ratelimiting.log"
local header_filter = require "kong.plugins.response-ratelimiting.header_filter"
local kong_meta = require "kong.meta"


local ResponseRateLimitingHandler = {}


function ResponseRateLimitingHandler:access(conf)
  access.execute(conf)
end


function ResponseRateLimitingHandler:header_filter(conf)
  header_filter.execute(conf)
end


function ResponseRateLimitingHandler:log(conf)
  local ctx = kong.ctx.plugin
  if not ctx.stop_log and ctx.usage then
    log.execute(conf, ctx.identifier, ctx.current_timestamp, ctx.increments, ctx.usage)
  end
end


ResponseRateLimitingHandler.PRIORITY = 900
ResponseRateLimitingHandler.VERSION = kong_meta.version


return ResponseRateLimitingHandler

```

## Overview

Source code file.

## Components

- 3 function(s)

## Dependencies

- `kong.plugins.response-ratelimiting.log`
- `kong.meta`
- `kong.plugins.response-ratelimiting.header_filter`
- `kong.plugins.response-ratelimiting.access`

## Notes

- Generated: 2025-11-15T12:43:44.400423Z

---
*Auto-generated documentation*
