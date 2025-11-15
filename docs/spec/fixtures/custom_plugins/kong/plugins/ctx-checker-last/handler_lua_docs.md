# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/ctx-checker-last/handler.lua`
- **Size**: 361 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```lua
local CtxCheckerHandler = require "spec.fixtures.custom_plugins.kong.plugins.ctx-checker.handler"


local CtxCheckerLastHandler =  {
  VERSION = "0.1-t",
  PRIORITY = 0,
  _name = "ctx-checker-last",
}


CtxCheckerLastHandler.access = CtxCheckerHandler.access
CtxCheckerLastHandler.header_filter = CtxCheckerHandler.header_filter


return CtxCheckerLastHandler

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `spec.fixtures.custom_plugins.kong.plugins.ctx-checker.handler`

## Notes

- Generated: 2025-11-15T12:43:56.017908Z

---
*Auto-generated documentation*
