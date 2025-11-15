# Documentation: sys.lua

## File Metadata

- **Path**: `kong/conf_loader/sys.lua`
- **Size**: 297 bytes
- **Lines**: 20
- **Type**: text

## Original Source

```lua
local ffi = require "ffi"
local C = ffi.C


ffi.cdef([[
  struct group *getgrnam(const char *name);
  struct passwd *getpwnam(const char *name);
  int unsetenv(const char *name);
]])


return {
  getgrnam = C.getgrnam,
  getpwnam = C.getpwnam,

  getenv   = os.getenv,
  unsetenv = C.unsetenv,
}


```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `ffi`

## Notes

- Generated: 2025-11-15T12:43:39.443052Z

---
*Auto-generated documentation*
