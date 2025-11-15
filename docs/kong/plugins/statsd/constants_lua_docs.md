# Documentation: constants.lua

## File Metadata

- **Path**: `kong/plugins/statsd/constants.lua`
- **Size**: 262 bytes
- **Lines**: 10
- **Type**: text

## Original Source

```lua
-- Common constants
local constants = {
  -- Lua style pattern, used in schema validation
  REGEX_STATUS_CODE_RANGE = [[^[0-9]+-[0-9]+$]],
  -- PCRE pattern, used in log_handler.lua
  REGEX_SPLIT_STATUS_CODES_BY_DASH = [[(\d\d\d)-(\d\d\d)]],
}

return constants

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:44.434640Z

---
*Auto-generated documentation*
