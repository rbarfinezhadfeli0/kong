# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/rewriter/handler.lua`
- **Size**: 228 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```lua
-- a plugin fixture to test running of the rewrite phase handler.

local Rewriter =  {
  VERSION = "0.1-t",
  PRIORITY = 1000,
}

function Rewriter:rewrite(conf)
  ngx.req.set_header("rewriter", conf.value)
end

return Rewriter

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.113153Z

---
*Auto-generated documentation*
