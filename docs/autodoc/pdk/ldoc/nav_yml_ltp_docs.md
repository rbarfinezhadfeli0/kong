# Documentation: nav_yml.ltp

## File Metadata

- **Path**: `autodoc/pdk/ldoc/nav_yml.ltp`
- **Size**: 228 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```
    - text: Plugin Development Kit
      url: $(base_url)
      items:
# for _, mod in ipairs(modules) do
#   if string.lower(mod.name) ~= "pdk" then

      - text: $(mod.name)
        url: $(base_url)/$(mod.name)
#   end
# end

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.356740Z

---
*Auto-generated documentation*
