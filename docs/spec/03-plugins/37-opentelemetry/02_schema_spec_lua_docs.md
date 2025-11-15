# Documentation: 02-schema_spec.lua

## File Metadata

- **Path**: `spec/03-plugins/37-opentelemetry/02-schema_spec.lua`
- **Size**: 1214 bytes
- **Lines**: 49
- **Type**: text

## Original Source

```lua
local schema_def = require "kong.plugins.opentelemetry.schema"
local validate_plugin_config_schema = require "spec.helpers".validate_plugin_config_schema

describe("Plugin: OpenTelemetry (schema)", function()
  it("rejects invalid attribute keys", function()
    local ok, err = validate_plugin_config_schema({
      endpoint = "http://example.dev",
      resource_attributes = {
        [123] = "",
      },
    }, schema_def)

    assert.is_falsy(ok)
    assert.same({
      config = {
        resource_attributes = "expected a string"
      }
    }, err)
  end)

  it("rejects invalid attribute values", function()
    local ok, err = validate_plugin_config_schema({
      endpoint = "http://example.dev",
      resource_attributes = {
        foo = "",
      },
    }, schema_def)

    assert.is_falsy(ok)
    assert.same({
      config = {
        resource_attributes = "length must be at least 1"
      }
    }, err)
  end)

  it("accepts variable values", function()
    local ok, err = validate_plugin_config_schema({
      endpoint = "http://example.dev",
      resource_attributes = {
        foo = "$(headers.host)",
      },
    }, schema_def)

    assert.truthy(ok)
    assert.is_nil(err)
  end)
end)

```

## Overview

Schema definition file.

## Components

- 4 function(s)

## Dependencies

- `kong.plugins.opentelemetry.schema`
- `spec.helpers`

## Notes

- Generated: 2025-11-15T12:43:52.150854Z

---
*Auto-generated documentation*
