# Documentation: conf.lua

## File Metadata

- **Path**: `spec/internal/conf.lua`
- **Size**: 176 bytes
- **Lines**: 9
- **Type**: text

## Original Source

```lua
local CONSTANTS = require("spec.internal.constants")
local conf_loader = require("kong.conf_loader")


local conf = assert(conf_loader(CONSTANTS.TEST_CONF_PATH))


return conf

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:59.774746Z

---
*Auto-generated documentation*
