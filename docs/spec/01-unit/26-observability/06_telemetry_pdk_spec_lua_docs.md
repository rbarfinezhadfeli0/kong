# Documentation: 06-telemetry-pdk_spec.lua

## File Metadata

- **Path**: `spec/01-unit/26-observability/06-telemetry-pdk_spec.lua`
- **Size**: 1062 bytes
- **Lines**: 39
- **Type**: text

## Original Source

```lua
require "kong.tools.utils"


describe("Telemetry PDK unit tests", function()
  describe("log()", function()
    local old_kong = _G.kong

    lazy_setup(function()
      local kong_global = require "kong.global"
      _G.kong = kong_global.new()
      kong_global.init_pdk(kong)
    end)

    lazy_teardown(function()
      _G.kong = old_kong
    end)

    it("fails as expected with invalid input", function()
      local ok, err = kong.telemetry.log()
      assert.is_nil(ok)
      assert.equals("plugin_name must be a string", err)

      ok, err = kong.telemetry.log("plugin_name")
      assert.is_nil(ok)
      assert.equals("plugin_config must be a table", err)

      ok, err = kong.telemetry.log("plugin_name", {})
      assert.is_nil(ok)
      assert.equals("message_type must be a string", err)
    end)

    it ("considers attributes and message as optional", function()
      local ok, err = kong.telemetry.log("plugin_name", {}, "message_type")
      assert.is_nil(ok)
      assert.matches("Telemetry logging is disabled", err)
    end)
  end)
end)

```

## Overview

Source code file.

## Components

- 6 function(s)

## Dependencies

- `kong.global`
- `kong.tools.utils`

## Notes

- Generated: 2025-11-15T12:43:48.203254Z

---
*Auto-generated documentation*
