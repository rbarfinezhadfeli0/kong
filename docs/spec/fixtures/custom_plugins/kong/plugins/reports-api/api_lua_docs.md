# Documentation: api.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/reports-api/api.lua`
- **Size**: 492 bytes
- **Lines**: 20
- **Type**: text

## Original Source

```lua
local reports = require "kong.reports"
local constants = require "kong.constants"


return {
  ["/reports/send-ping"] = {
    POST = function(self)
      -- if a port was passed, patch it in constants.REPORTS so
      -- that tests can change the default reports port
      if self.params.port then
        constants.REPORTS.STATS_TLS_PORT = self.params.port
      end

      reports._sync_counter()
      reports.send_ping()
      kong.response.exit(200, { message = "ok" })
    end,
  },
}

```

## Overview

API implementation file.

## Components

- 1 function(s)

## Dependencies

- `kong.reports`
- `kong.constants`

## Notes

- Generated: 2025-11-15T12:43:56.104121Z

---
*Auto-generated documentation*
