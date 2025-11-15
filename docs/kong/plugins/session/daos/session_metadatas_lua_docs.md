# Documentation: session_metadatas.lua

## File Metadata

- **Path**: `kong/plugins/session/daos/session_metadatas.lua`
- **Size**: 210 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
local session_metadatas = {}

function session_metadatas:select_by_audience_and_subject(audience, subject)
  return self.strategy:select_by_audience_and_subject(audience, subject)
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

- Generated: 2025-11-15T12:43:44.418234Z

---
*Auto-generated documentation*
