# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/hmac-auth/handler.lua`
- **Size**: 292 bytes
- **Lines**: 18
- **Type**: text

## Original Source

```lua
-- Copyright (C) Kong Inc.
local access = require "kong.plugins.hmac-auth.access"
local kong_meta = require "kong.meta"


local HMACAuthHandler = {
  VERSION = kong_meta.version,
  PRIORITY = 1030,
}


function HMACAuthHandler:access(conf)
  access.execute(conf)
end


return HMACAuthHandler

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.meta`
- `kong.plugins.hmac-auth.access`

## Notes

- Generated: 2025-11-15T12:43:43.159609Z

---
*Auto-generated documentation*
