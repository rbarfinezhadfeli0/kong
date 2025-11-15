# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/response-phase/handler.lua`
- **Size**: 218 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local kong_meta = require "kong.meta"

local resp_phase = {}


resp_phase.PRIORITY = 950
resp_phase.VERSION = kong_meta.version


function resp_phase:access()
end

function resp_phase:response()
end

return resp_phase

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `kong.meta`

## Notes

- Generated: 2025-11-15T12:43:56.110937Z

---
*Auto-generated documentation*
