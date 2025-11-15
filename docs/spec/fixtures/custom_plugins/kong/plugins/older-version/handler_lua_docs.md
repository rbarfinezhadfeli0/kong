# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/older-version/handler.lua`
- **Size**: 559 bytes
- **Lines**: 32
- **Type**: text

## Original Source

```lua
local meta = require "kong.meta"


local version = setmetatable({
  major = 3,
  minor = 9,
  patch = 0,
}, {
  __tostring = function(t)
    return string.format("%d.%d.%d%s", t.major, t.minor, t.patch,
            t.suffix or "")
  end
})


local OlderVersion =  {
  VERSION = "1.0.0",
  PRIORITY = 1000,
}


function OlderVersion:init_worker()
  meta._VERSION = tostring(version)
  meta._VERSION_TABLE = version
  meta._SERVER_TOKENS = "kong/" .. tostring(version)
  meta.version = tostring(version)
  kong.version = meta._VERSION
end


return OlderVersion

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `kong.meta`

## Notes

- Generated: 2025-11-15T12:43:56.079739Z

---
*Auto-generated documentation*
