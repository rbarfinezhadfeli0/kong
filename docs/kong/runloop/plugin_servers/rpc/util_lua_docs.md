# Documentation: util.lua

## File Metadata

- **Path**: `kong/runloop/plugin_servers/rpc/util.lua`
- **Size**: 355 bytes
- **Lines**: 20
- **Type**: text

## Original Source

```lua
local function index_table(table, field)
    if table[field] then
      return table[field]
    end

    local res = table
    for segment, e in ngx.re.gmatch(field, "\\w+", "jo") do
      if res[segment[0]] then
        res = res[segment[0]]
      else
        return nil
      end
    end
    return res
  end

return {
    index_table = index_table,
}

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:45.646757Z

---
*Auto-generated documentation*
