# Documentation: custom_dao.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/plugin-with-custom-dao/strategies/postgres/custom_dao.lua`
- **Size**: 121 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
local CustomDAO = {}

function CustomDAO:custom_method()
  return "I was implemented for postgres"
end

return CustomDAO

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.091495Z

---
*Auto-generated documentation*
