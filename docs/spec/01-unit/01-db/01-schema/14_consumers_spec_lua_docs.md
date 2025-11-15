# Documentation: 14-consumers_spec.lua

## File Metadata

- **Path**: `spec/01-unit/01-db/01-schema/14-consumers_spec.lua`
- **Size**: 778 bytes
- **Lines**: 34
- **Type**: text

## Original Source

```lua
local consumers = require "kong.db.schema.entities.consumers"
local Entity       = require "kong.db.schema.entity"

local Consumers = assert(Entity.new(consumers))

describe("consumers schema", function()
  describe("username attribute", function()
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
        local ok, err = Consumers:validate({
          username = valid_names[i],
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

- 3 function(s)

## Dependencies

- `kong.db.schema.entity`
- `kong.db.schema.entities.consumers`

## Notes

- Generated: 2025-11-15T12:43:46.962025Z

---
*Auto-generated documentation*
