# Documentation: 02-lookup_cfg_spec.lua

## File Metadata

- **Path**: `spec/01-unit/28-plugins-iterator/02-lookup_cfg_spec.lua`
- **Size**: 1911 bytes
- **Lines**: 55
- **Type**: text

## Original Source

```lua
local PluginsIterator = require("kong.runloop.plugins_iterator")

describe("PluginsIterator.lookup_cfg", function()
	local combos = {
		["r:s:c"] = "config1",
		["r::c"] = "config2",
		[":s:c"] = "config3",
		["r:s:"] = "config4",
		["::c"] = "config5",
		["r::"] = "config6",
		[":s:"] = "config7",
		["::"] = "config8"
	}

	it("returns the correct configuration for a given route, service, consumer combination", function()
		local result = PluginsIterator.lookup_cfg(combos, "r", "s", "c")
		assert.equals(result, "config1")
	end)

	it("returns the correct configuration for a given route, consumer combination", function()
		local result = PluginsIterator.lookup_cfg(combos, "r", nil, "c")
		assert.equals(result, "config2")
	end)

	it("returns the correct configuration for a given service, consumer combination", function()
		local result = PluginsIterator.lookup_cfg(combos, nil, "s", "c")
		assert.equals(result, "config3")
	end)

	it("returns the correct configuration for a given route, service combination", function()
		local result = PluginsIterator.lookup_cfg(combos, "r", "s", nil)
		assert.equals(result, "config4")
	end)

	it("returns the correct configuration for a given consumer combination", function()
		local result = PluginsIterator.lookup_cfg(combos, nil, nil, "c")
		assert.equals(result, "config5")
	end)

	it("returns the correct configuration for a given route combination", function()
		local result = PluginsIterator.lookup_cfg(combos, "r", nil, nil)
		assert.equals(result, "config6")
	end)

	it("returns the correct configuration for a given service combination", function()
		local result = PluginsIterator.lookup_cfg(combos, nil, "s", nil)
		assert.equals(result, "config7")
	end)

	it("returns the correct configuration for the global configuration", function()
		local result = PluginsIterator.lookup_cfg(combos, nil, nil, nil)
		assert.equals(result, "config8")
	end)
end)

```

## Overview

Source code file.

## Components

- 9 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:48.208967Z

---
*Auto-generated documentation*
