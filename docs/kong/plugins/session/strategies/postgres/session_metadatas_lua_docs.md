# Documentation: session_metadatas.lua

## File Metadata

- **Path**: `kong/plugins/session/strategies/postgres/session_metadatas.lua`
- **Size**: 560 bytes
- **Lines**: 23
- **Type**: text

## Original Source

```lua
local fmt = string.format

local session_metadatas = {}

function session_metadatas:select_by_audience_and_subject(audience, subject)
  if type(audience) ~= "string" then
    error("audience must be string")
  end

  if type(subject) ~= "string" then
    error("subject must be string")
  end

  local qs = fmt(
    "SELECT * FROM session_metadatas WHERE audience = %s AND subject = %s;",
    kong.db.connector:escape_literal(audience),
    kong.db.connector:escape_literal(subject))

  return kong.db.connector:query(qs, "read")
end

return session_metadatas

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:44.429676Z

---
*Auto-generated documentation*
