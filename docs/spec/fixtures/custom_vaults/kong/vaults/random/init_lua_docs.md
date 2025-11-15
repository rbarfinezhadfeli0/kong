# Documentation: init.lua

## File Metadata

- **Path**: `spec/fixtures/custom_vaults/kong/vaults/random/init.lua`
- **Size**: 245 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
local utils         = require "kong.tools.rand"

local function get(conf, resource, version)
  -- Return a random string every time
  kong.log.err("get() called")
  return utils.random_string()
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

- `kong.tools.rand`

## Notes

- Generated: 2025-11-15T12:43:57.294697Z

---
*Auto-generated documentation*
