# Documentation: env.lua

## File Metadata

- **Path**: `kong/cmd/utils/env.lua`
- **Size**: 863 bytes
- **Lines**: 48
- **Type**: text

## Original Source

```lua
-- Parts of this file are adapted from the ljsyscall project
-- The ljsyscall project is licensed under the MIT License,
-- and copyrighted as:
--   Copyright (C) 2011-2016 Justin Cormack. All rights reserved.

local ffi = require "ffi"
local log = require "kong.cmd.utils.log"


ffi.cdef [[
  extern char **environ;
]]


local function read_all()
  log.debug("reading environment variables")

  local env = {}

  local environ = ffi.C.environ
  if not environ then
    log.warn("could not access **environ")
    return env
  end

  local i = 0

  while environ[i] ~= nil do
    local l = ffi.string(environ[i])
    local eq = string.find(l, "=", nil, true)

    if eq then
      local name = string.sub(l, 1, eq - 1)
      local val = string.sub(l, eq + 1)
      env[name] = val
    end

    i = i + 1
  end

  return env
end


return {
  read_all = read_all,
}

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `the`
- `ffi`
- `kong.cmd.utils.log`

## Notes

- Generated: 2025-11-15T12:43:39.416869Z

---
*Auto-generated documentation*
