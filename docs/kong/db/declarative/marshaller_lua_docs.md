# Documentation: marshaller.lua

## File Metadata

- **Path**: `kong/db/declarative/marshaller.lua`
- **Size**: 458 bytes
- **Lines**: 35
- **Type**: text

## Original Source

```lua
local buffer = require "string.buffer"


local encode = buffer.encode
local decode = buffer.decode


local _M = {}


function _M.marshall(value)
  if value == nil then
    return nil
  end

  value = encode(value)

  return value
end


function _M.unmarshall(value, err)
  if value == nil or err then
    -- this allows error/nil propagation in deserializing value from LMDB
    return nil, err
  end

  value = decode(value)

  return value
end


return _M

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `LMDB`
- `string.buffer`

## Notes

- Generated: 2025-11-15T12:43:39.467750Z

---
*Auto-generated documentation*
