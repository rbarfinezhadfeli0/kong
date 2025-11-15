# Documentation: services.lua

## File Metadata

- **Path**: `kong/db/strategies/postgres/services.lua`
- **Size**: 467 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```lua
local kong = kong
local fmt  = string.format

local Services = {}

function Services:select_by_ca_certificate(ca_id, limit)
  local limit_condition = ""
  if limit then
    limit_condition = "LIMIT " .. kong.db.connector:escape_literal(limit)
  end

  local qs = fmt(
    "SELECT * FROM services WHERE %s = ANY(ca_certificates) %s;",
    kong.db.connector:escape_literal(ca_id),
    limit_condition)

  return kong.db.connector:query(qs, "read")
end

return Services

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.681833Z

---
*Auto-generated documentation*
