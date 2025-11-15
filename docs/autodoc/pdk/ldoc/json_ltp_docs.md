# Documentation: json.ltp

## File Metadata

- **Path**: `autodoc/pdk/ldoc/json.ltp`
- **Size**: 251 bytes
- **Lines**: 12
- **Type**: text

## Original Source

```
[
# for i, mod in ipairs(modules) do
#   local name = mod.name
#   if string.lower(name) == "pdk" then
#     name = "index"
#   end
  { "name": "$(name)",
    "generated_name": "$(mod.name)",
    "file": "$(mod.file)" }$(i < #modules and ",")
# end
]

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.354792Z

---
*Auto-generated documentation*
