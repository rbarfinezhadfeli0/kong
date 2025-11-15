# Documentation: api.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/stream-api-echo/api.lua`
- **Size**: 389 bytes
- **Lines**: 20
- **Type**: text

## Original Source

```lua
local cjson_decode = require("cjson").decode


return {
  _stream = function(data)
    local json = cjson_decode(data)
    local action = json.action or "echo"

    if action == "echo" then
      return json.payload, json.err

    elseif action == "rep" then
      return string.rep("1", json.rep or 0)

    elseif action == "throw" then
      error(json.err or "error!")
    end
  end,
}

```

## Overview

API implementation file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.256467Z

---
*Auto-generated documentation*
