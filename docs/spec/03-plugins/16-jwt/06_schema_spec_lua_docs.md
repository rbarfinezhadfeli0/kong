# Documentation: 06-schema_spec.lua

## File Metadata

- **Path**: `spec/03-plugins/16-jwt/06-schema_spec.lua`
- **Size**: 1347 bytes
- **Lines**: 50
- **Type**: text

## Original Source

```lua
local schema_def = require "kong.plugins.jwt.schema"
local v = require("spec.helpers").validate_plugin_config_schema


describe("Plugin: jwt (schema)", function()
  it("validates 'maximum_expiration'", function()
    local ok, err = v({
      maximum_expiration = 60,
      claims_to_verify = { "exp", "nbf" },
    }, schema_def)

    assert.is_nil(err)
    assert.is_truthy(ok)
  end)

  describe("errors", function()
    it("when 'maximum_expiration' is negative", function()
      local ok, err = v({
        maximum_expiration = -1,
        claims_to_verify = { "exp", "nbf" },
      }, schema_def)

      assert.is_falsy(ok)
      assert.same({
        maximum_expiration = "value should be between 0 and 31536000"
      }, err.config)

      local ok, err = v({
        maximum_expiration = -1,
        claims_to_verify = { "nbf" },
      }, schema_def)

      assert.is_falsy(ok)
      assert.same({
        maximum_expiration = "value should be between 0 and 31536000"
      }, err.config)
    end)

    it("when 'maximum_expiration' is specified without 'exp' in 'claims_to_verify'", function()
      local ok, err = v({
        maximum_expiration = 60,
        claims_to_verify = { "nbf" },
      }, schema_def)

      assert.is_falsy(ok)
      assert.equals("expected to contain: exp", err.config.claims_to_verify)
    end)
  end)
end)

```

## Overview

Schema definition file.

## Components

- 5 function(s)

## Dependencies

- `kong.plugins.jwt.schema`

## Notes

- Generated: 2025-11-15T12:43:50.884620Z

---
*Auto-generated documentation*
