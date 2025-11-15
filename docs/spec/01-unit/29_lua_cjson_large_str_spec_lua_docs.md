# Documentation: 29-lua_cjson_large_str_spec.lua

## File Metadata

- **Path**: `spec/01-unit/29-lua_cjson_large_str_spec.lua`
- **Size**: 784 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```lua
local cjson = require("cjson.safe")

describe("cjson", function()
  it("should encode large JSON string correctly", function()
  --[[
    This test is to ensure that `cjson.encode()`
    can encode large JSON strings correctly,
    the JSON string is the string element in JSON representation,
    not the JSON string serialized from a Object.

    The bug is caused by the overflow of the `int`,
    and it will casue the signal 11 when writing the string to buffer.
  --]]
  local large_string = string.rep("a", 1024 * 1024 * 1024) -- 1GB

  -- if bug exists, test will exit with 139 code (signal 11)
  local json = assert(cjson.encode({large_string = large_string}))
  assert(string.find(json, large_string, 1, true),
    "JSON string should contain the large string")
  end)
end)

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `a`

## Notes

- Generated: 2025-11-15T12:43:48.212001Z

---
*Auto-generated documentation*
