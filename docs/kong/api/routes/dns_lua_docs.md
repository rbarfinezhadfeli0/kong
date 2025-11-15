# Documentation: dns.lua

## File Metadata

- **Path**: `kong/api/routes/dns.lua`
- **Size**: 474 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```lua
local kong = kong


return {
  ["/status/dns"] = {
    GET = function (self, db, helpers)

      if not kong.configuration.new_dns_client then
        return kong.response.exit(501, {
          message = "not implemented with the legacy DNS client"
        })
      end

      return kong.response.exit(200, {
        worker = {
          id = ngx.worker.id() or -1,
          count = ngx.worker.count(),
        },
        stats = kong.dns.stats(),
      })
    end
  },
}

```

## Overview

API implementation file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:38.259734Z

---
*Auto-generated documentation*
