# Documentation: tty.lua

## File Metadata

- **Path**: `kong/cmd/utils/tty.lua`
- **Size**: 157 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local ffi = require "ffi"


ffi.cdef [[
  int isatty(int fd);
]]


local function isatty()
  return ffi.C.isatty(0) == 1
end


return {
  isatty = isatty,
}

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `ffi`

## Notes

- Generated: 2025-11-15T12:43:39.428943Z

---
*Auto-generated documentation*
