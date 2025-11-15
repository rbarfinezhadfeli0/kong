# Documentation: targets.lua

## File Metadata

- **Path**: `kong/db/schema/entities/targets.lua`
- **Size**: 1417 bytes
- **Lines**: 37
- **Type**: text

## Original Source

```lua
local typedefs = require "kong.db.schema.typedefs"
local normalize_ip = require("kong.tools.ip").normalize_ip
local validate_utf8 = require("kong.tools.string").validate_utf8


local function validate_target(target)
  local p = normalize_ip(target)
  if not p then
    local ok = validate_utf8(target)
    if not ok then
      return nil, "Invalid target; not a valid hostname or ip address"
    end

    return nil, "Invalid target ('" .. target .. "'); not a valid hostname or ip address"
  end
  return true
end


return {
  name = "targets",
  dao = "kong.db.dao.targets",
  primary_key = { "id" },
  cache_key = { "upstream", "target" },
  endpoint_key = "target",
  workspaceable = true,
  fields = {
    { id = typedefs.uuid },
    { created_at = typedefs.auto_timestamp_ms },
    { updated_at = typedefs.auto_timestamp_ms },
    { upstream   = { description = "The unique identifier or the name of the upstream for which to update the target.", type = "foreign", reference = "upstreams", required = true, on_delete = "cascade" }, },
    { target     = { description = "The target address (ip or hostname) and port.", type = "string", required = true, custom_validator = validate_target, }, },
    { weight     = { description = "The weight this target gets within the upstream loadbalancer (0-65535).", type = "integer", default = 100, between = { 0, 65535 }, }, },
    { tags       = typedefs.tags },
  },
}

```

## Overview

Schema definition file.

## Components

- 1 function(s)

## Dependencies

- `kong.db.schema.typedefs`

## Notes

- Generated: 2025-11-15T12:43:40.629321Z

---
*Auto-generated documentation*
