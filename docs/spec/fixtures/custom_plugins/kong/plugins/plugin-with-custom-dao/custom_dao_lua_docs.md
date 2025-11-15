# Documentation: custom_dao.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/plugin-with-custom-dao/custom_dao.lua`
- **Size**: 120 bytes
- **Lines**: 10
- **Type**: text

## Original Source

```lua
local CustomDAO = {}


function CustomDAO:custom_method()
  return self.strategy:custom_method()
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

- Generated: 2025-11-15T12:43:56.086572Z

---
*Auto-generated documentation*
