# Documentation: init.lua

## File Metadata

- **Path**: `spec/fixtures/custom_vaults/kong/vaults/echo/init.lua`
- **Size**: 258 bytes
- **Lines**: 18
- **Type**: text

## Original Source

```lua
local encode = require "cjson".encode


local function get(conf, resource, version)
  return encode({
    prefix = conf.prefix,
    suffix = conf.suffix,
    resource = resource,
    version = version,
  })
end


return {
  VERSION = "1.0.0",
  get = get,
}

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `cjson`

## Notes

- Generated: 2025-11-15T12:43:57.287743Z

---
*Auto-generated documentation*
