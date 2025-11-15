# Documentation: 15-workspaces_spec.lua

## File Metadata

- **Path**: `spec/01-unit/01-db/01-schema/15-workspaces_spec.lua`
- **Size**: 1899 bytes
- **Lines**: 71
- **Type**: text

## Original Source

```lua
local workspaces = require "kong.db.schema.entities.workspaces"
local Entity       = require "kong.db.schema.entity"

local Workspaces = assert(Entity.new(workspaces))

describe("workspaces schema", function()
  describe("name attribute", function()
    -- refusals
    it("rejects invalid names", function()
      local invalid_names = {
        "examp:le",
        "examp;le",
        "examp/le",
        "examp le",
        -- see tests for utils.validate_utf8 for more invalid values
        string.char(105, 213, 205, 149),
      }

      for i = 1, #invalid_names do
        local ok, err = Workspaces:validate({
          name = invalid_names[i],
          config = {},
          meta = {},
        })
        assert.falsy(ok)
        assert.matches("invalid", err.name)
      end
    end)

    it("rejects reserved names", function()
      local core_entities = require "kong.constants".CORE_ENTITIES
      for i = 1, #core_entities do
        local ok, err = Workspaces:validate({
          name = core_entities[i],
          config = {},
          meta = {},
        })
        assert.falsy(ok)
        assert.matches("must not be one of: workspaces, consumers, certificates, services, routes, snis, upstreams, targets, plugins, tags, ca_certificates, clustering_data_planes, parameters", err.name)
      end
    end)

    -- acceptance
    it("accepts valid names", function()
      local valid_names = {
        "example",
        "EXAMPLE",
        "exa.mp.le",
        "3x4mp13",
        "3x4-mp-13",
        "3x4_mp_13",
        "~3x4~mp~13",
        "~3..x4~.M-p~1__3_",
        "孔",
        "Конг",
        "🦍",
      }

      for i = 1, #valid_names do
        local ok, err = Workspaces:validate({
          name = valid_names[i],
          config = {},
          meta = {},
        })
        assert.is_nil(err)
        assert.is_true(ok)
      end
    end)
  end)
end)

```

## Overview

Schema definition file.

## Components

- 5 function(s)

## Dependencies

- `kong.db.schema.entity`
- `kong.constants`
- `kong.db.schema.entities.workspaces`

## Notes

- Generated: 2025-11-15T12:43:46.962994Z

---
*Auto-generated documentation*
