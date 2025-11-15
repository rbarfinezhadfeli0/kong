# Documentation: api.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/slow-query/api.lua`
- **Size**: 608 bytes
- **Lines**: 26
- **Type**: text

## Original Source

```lua
return {
  ["/slow-resource"] = {
    GET = function(self)
      local delay = self.params.delay or 1

      if self.params.prime then
        ngx.timer.at(0, function()
          local _, err = kong.db.connector:query("SELECT pg_sleep(" .. delay .. ")")
          if err then
            ngx.log(ngx.ERR, err)
          end
        end)

        return kong.response.exit(204)
      end

      local _, err = kong.db.connector:query("SELECT pg_sleep(" .. delay .. ")")
      if err then
        return kong.response.exit(500, { error = err })
      end

      return kong.response.exit(204)
    end,
  },
}

```

## Overview

API implementation file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.252824Z

---
*Auto-generated documentation*
