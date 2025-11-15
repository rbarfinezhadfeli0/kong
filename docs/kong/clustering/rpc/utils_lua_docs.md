# Documentation: utils.lua

## File Metadata

- **Path**: `kong/clustering/rpc/utils.lua`
- **Size**: 1166 bytes
- **Lines**: 59
- **Type**: text

## Original Source

```lua
local _M = {}
local cjson = require("cjson")
local snappy = require("resty.snappy")
local lrucache = require("resty.lrucache")


local string_sub = string.sub
local assert = assert
local cjson_encode = cjson.encode
local cjson_decode = cjson.decode
local rfind = require("pl.stringx").rfind
local snappy_compress = snappy.compress
local snappy_uncompress = snappy.uncompress


local cap_names = lrucache.new(100)


function _M.parse_method_name(method)
  local cap = cap_names:get(method)

  if cap then
    return cap[1], cap[2]
  end

  local pos = rfind(method, ".")
  if not pos then
    return nil, "not a valid method name"
  end

  local cap = { method:sub(1, pos - 1), method:sub(pos + 1) }

  cap_names:set(method, cap)

  return cap[1], cap[2]
end


function _M.is_timeout(err)
  return err and (err == "timeout" or string_sub(err, -7) == "timeout")
end


function _M.compress_payload(payload)
  local json = cjson_encode(payload)
  local data = assert(snappy_compress(json))
  return data
end


function _M.decompress_payload(compressed)
  local json = assert(snappy_uncompress(compressed))
  local data = cjson_decode(json)
  return data
end


return _M

```

## Overview

Source code file.

## Components

- 4 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:39.392397Z

---
*Auto-generated documentation*
