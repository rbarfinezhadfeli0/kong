# Documentation: 01-compound_key_spec.lua

## File Metadata

- **Path**: `spec/01-unit/28-plugins-iterator/01-compound_key_spec.lua`
- **Size**: 1697 bytes
- **Lines**: 44
- **Type**: text

## Original Source

```lua
local build_compound_key = require("kong.runloop.plugins_iterator").build_compound_key

describe("Testing build_compound_key function", function()
  it("Should create a compound key with all three IDs", function()
    local result = build_compound_key("route1", "service1", "consumer1")
    assert.are.equal("route1:service1:consumer1", result)
  end)

  it("Should create a compound key with only route_id and service_id", function()
    local result = build_compound_key("route1", "service1", nil)
    assert.are.equal("route1:service1:", result)
  end)

  it("Should create a compound key with only route_id and consumer_id", function()
    local result = build_compound_key("route1", nil, "consumer1")
    assert.are.equal("route1::consumer1", result)
  end)

  it("Should create a compound key with only service_id and consumer_id", function()
    local result = build_compound_key(nil, "service1", "consumer1")
    assert.are.equal(":service1:consumer1", result)
  end)

  it("Should create a compound key with only route_id", function()
    local result = build_compound_key("route1", nil, nil)
    assert.are.equal("route1::", result)
  end)

  it("Should create a compound key with only service_id", function()
    local result = build_compound_key(nil, "service1", nil)
    assert.are.equal(":service1:", result)
  end)

  it("Should create a compound key with only consumer_id", function()
    local result = build_compound_key(nil, nil, "consumer1")
    assert.are.equal("::consumer1", result)
  end)

  it("Should create an empty compound key when all parameters are nil", function()
    local result = build_compound_key(nil, nil, nil)
    assert.are.equal("::", result)
  end)
end)

```

## Overview

Source code file.

## Components

- 10 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:48.208160Z

---
*Auto-generated documentation*
