# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/secret-response/handler.lua`
- **Size**: 449 bytes
- **Lines**: 22
- **Type**: text

## Original Source

```lua
local kong_meta = require "kong.meta"
local decode = require "cjson".decode


local SecretResponse = {
  PRIORITY = 529,
  VERSION = kong_meta.version,
}


function SecretResponse:access()
  local reference = kong.request.get_query_arg("reference")
  local resp, err = kong.vault.get(reference)
  if not resp then
    return kong.response.exit(400, { message = err })
  end
  return kong.response.exit(200, decode(resp))
end


return SecretResponse

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.meta`
- `cjson`

## Notes

- Generated: 2025-11-15T12:43:56.137726Z

---
*Auto-generated documentation*
