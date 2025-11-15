# Documentation: version.lua

## File Metadata

- **Path**: `kong/clustering/compat/version.lua`
- **Size**: 824 bytes
- **Lines**: 44
- **Type**: text

## Original Source

```lua
local type = type
local tonumber = tonumber
local isplitn = require("kong.tools.string").isplitn

local MAJOR_MINOR_PATTERN = "^(%d+)%.(%d+)%.%d+"

local _M = {}


---@param  version     string
---@return integer|nil major
---@return integer|nil minor
function _M.extract_major_minor(version)
  if type(version) ~= "string" then
    return nil, nil
  end

  local major, minor = version:match(MAJOR_MINOR_PATTERN)
  if not major then
    return nil, nil
  end

  major = tonumber(major, 10)
  minor = tonumber(minor, 10)

  return major, minor
end


---@param s string
---@return integer
function _M.string_to_number(s)
  local base = 1000000000
  local num = 0
  for v in isplitn(s, ".", 4) do
    v = v:match("^(%d+)")
    num = num + base * (tonumber(v, 10) or 0)
    base = base / 1000
  end
  return num
end

return _M

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:38.283560Z

---
*Auto-generated documentation*
