# Documentation: init.lua

## File Metadata

- **Path**: `kong/db/declarative/migrations/init.lua`
- **Size**: 255 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```lua
local route_path = require "kong.db.declarative.migrations.route_path"

return function(tbl)
  if not tbl then
    -- we can not migrate without version specified
    return
  end

  route_path(tbl, tbl._format_version)

  tbl._format_version = "3.0"
end

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.db.declarative.migrations.route_path`

## Notes

- Generated: 2025-11-15T12:43:39.468684Z

---
*Auto-generated documentation*
