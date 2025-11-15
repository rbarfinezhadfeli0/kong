# Documentation: filters.lua

## File Metadata

- **Path**: `autodoc/pdk/ldoc/filters.lua`
- **Size**: 725 bytes
- **Lines**: 31
- **Type**: text

## Original Source

```lua
local output_folder = "pdk"
local pl_template = require "pl.template"

return {
  nav = function(t)
    local tf = assert(io.open("autodoc/pdk/ldoc/nav_yml.ltp", "rb"))
    local template = tf:read("*all")
    tf:close()

    local new_nav_yml = assert(pl_template.substitute(template, {
      modules  = t,
      base_url = "/" .. output_folder,
      _parent = _G,
    }))
    print(new_nav_yml)
  end,

  json = function(t)
    local tf = assert(io.open("autodoc/pdk/ldoc/json.ltp", "rb"))
    local template = tf:read("*all")
    tf:close()

    local json_str = assert(pl_template.substitute(template, {
      modules  = t,
      base_url = "/" .. output_folder,
      _parent = _G,
    }))
    print(json_str)
  end,
}

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `pl.template`

## Notes

- Generated: 2025-11-15T12:43:21.353941Z

---
*Auto-generated documentation*
