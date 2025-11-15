# Documentation: schema_spec.lua

## File Metadata

- **Path**: `spec/03-plugins/34-zipkin/schema_spec.lua`
- **Size**: 561 bytes
- **Lines**: 23
- **Type**: text

## Original Source

```lua
local schema_def = require "kong.plugins.zipkin.schema"
local v = require("spec.helpers").validate_plugin_config_schema

describe("Plugin: Zipkin (schema)", function()
  it("rejects repeated tags", function()
    local ok, err = v({
      http_endpoint = "http://example.dev",
      static_tags = {
        { name = "foo", value = "bar" },
        { name = "foo", value = "baz" },
      },
    }, schema_def)

    assert.is_falsy(ok)
    assert.same({
      config = {
        static_tags = "repeated tags are not allowed: foo"
      }
    }, err)
  end)
end)


```

## Overview

Schema definition file.

## Components

- 2 function(s)

## Dependencies

- `kong.plugins.zipkin.schema`

## Notes

- Generated: 2025-11-15T12:43:52.127278Z

---
*Auto-generated documentation*
