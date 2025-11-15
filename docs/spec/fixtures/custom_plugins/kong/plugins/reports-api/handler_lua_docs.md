# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/reports-api/handler.lua`
- **Size**: 260 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```lua
local ReportsApiHandler = {
  PRIORITY = 1000,
  VERSION = "1.0",
}

function ReportsApiHandler:preread()
  local reports = require "kong.reports"
  reports._sync_counter()
  reports.send_ping()
  ngx.print("ok")
  ngx.exit(200)
end


return ReportsApiHandler

```

## Overview

API implementation file.

## Components

- 1 function(s)

## Dependencies

- `kong.reports`

## Notes

- Generated: 2025-11-15T12:43:56.105672Z

---
*Auto-generated documentation*
