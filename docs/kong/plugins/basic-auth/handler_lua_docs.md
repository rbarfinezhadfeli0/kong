# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/basic-auth/handler.lua`
- **Size**: 294 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```lua
-- Copyright (C) Kong Inc.
local access = require "kong.plugins.basic-auth.access"
local kong_meta = require "kong.meta"

local BasicAuthHandler = {
  VERSION = kong_meta.version,
  PRIORITY = 1100,
}


function BasicAuthHandler:access(conf)
  access.execute(conf)
end

return BasicAuthHandler

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.meta`
- `kong.plugins.basic-auth.access`

## Notes

- Generated: 2025-11-15T12:43:43.120308Z

---
*Auto-generated documentation*
