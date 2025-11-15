# Documentation: nginx_inject.lua

## File Metadata

- **Path**: `kong/templates/nginx_inject.lua`
- **Size**: 223 bytes
- **Lines**: 12
- **Type**: text

## Original Source

```lua
return [[
> if database == "off" then
lmdb_environment_path ${{LMDB_ENVIRONMENT_PATH}};
lmdb_map_size         ${{LMDB_MAP_SIZE}};

> if lmdb_validation_tag then
lmdb_validation_tag   $(lmdb_validation_tag);
> end

> end
]]

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:45.666580Z

---
*Auto-generated documentation*
