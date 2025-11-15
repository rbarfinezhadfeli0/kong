# Documentation: 05-check_spec.lua

## File Metadata

- **Path**: `spec/02-integration/02-cmd/05-check_spec.lua`
- **Size**: 670 bytes
- **Lines**: 17
- **Type**: text

## Original Source

```lua
local helpers = require "spec.helpers"

describe("kong check", function()
  it("validates a conf", function()
    local _, _, stdout = assert(helpers.kong_exec("check " .. helpers.test_conf_path))
    assert.matches("configuration at .- is valid", stdout)
  end)
  it("reports invalid conf", function()
    local _, stderr = helpers.kong_exec("check spec/fixtures/invalid.conf")
    assert.matches("[error] untrusted_lua has an invalid value", stderr, nil, true)
  end)
  it("doesn't like invalid files", function()
    local _, stderr = helpers.kong_exec("check inexistent.conf")
    assert.matches("[error] no file at: inexistent.conf", stderr, nil, true)
  end)
end)

```

## Overview

Source code file.

## Components

- 4 function(s)

## Dependencies

- `spec.helpers`

## Notes

- Generated: 2025-11-15T12:43:48.251698Z

---
*Auto-generated documentation*
