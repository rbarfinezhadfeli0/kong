# Documentation: 16-verbose_spec.lua

## File Metadata

- **Path**: `spec/02-integration/02-cmd/16-verbose_spec.lua`
- **Size**: 372 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```lua
local helpers = require "spec.helpers"
local meta = require "kong.meta"

describe("kong cli verbose output", function()
  it("--vv outputs debug level log", function()
    local _, stderr, stdout = assert(helpers.kong_exec("version --vv"))
    assert.matches("gracefully shutting down", stderr)
    assert.matches("Kong: " .. meta._VERSION, stdout, nil, true)
  end)
end)

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `spec.helpers`
- `kong.meta`

## Notes

- Generated: 2025-11-15T12:43:48.266985Z

---
*Auto-generated documentation*
