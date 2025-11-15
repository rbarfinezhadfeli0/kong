# Documentation: 10-migrations_spec.lua

## File Metadata

- **Path**: `spec/01-unit/01-db/01-schema/10-migrations_spec.lua`
- **Size**: 1641 bytes
- **Lines**: 66
- **Type**: text

## Original Source

```lua
local Migrations = require "kong.db.schema.others.migrations"
local Schema = require "kong.db.schema"


local MigrationsSchema = Schema.new(Migrations)


describe("migrations schema", function()

  it("validates 'name' field", function()
    local ok, errs = MigrationsSchema:validate {
      postgres = { up = "" },
    }
    assert.is_nil(ok)
    assert.equal("required field missing", errs["name"])
  end)

  it("requires at least one field of pg.up, pg.up_f, pg.teardown", function()
    local t = {}

    local ok, errs = MigrationsSchema:validate(t)
    assert.is_nil(ok)
    assert.same({"at least one of these fields must be non-empty: " ..
      "'postgres.up', 'postgres.up_f', 'postgres.teardown'" },
      errs["@entity"])
  end)

  it("validates 'postgres.up' property", function()
    local not_a_string = 1
    local t = {
      ["postgres"] = {
        up = not_a_string
      }
    }

    local ok, errs = MigrationsSchema:validate(t)
    assert.is_nil(ok)
    assert.equal("expected a string", errs["postgres"]["up"])
  end)

  it("validates 'postgres.up_f' property", function()
    local t = {
      ["postgres"] = {
        up_f = "this is not a function"
      }
    }

    local ok, errs = MigrationsSchema:validate(t)
    assert.is_nil(ok)
    assert.equal("expected a function", errs["postgres"]["up_f"])
  end)

  it("validates 'postgres.teardown' property", function()
    local t = {
      ["postgres"] = {
        teardown = "not a function"
      }
    }

    local ok, errs = MigrationsSchema:validate(t)
    assert.is_nil(ok)
    assert.equal("expected a function", errs["postgres"]["teardown"])
  end)

end)

```

## Overview

Schema definition file.

## Components

- 10 function(s)

## Dependencies

- `kong.db.schema.others.migrations`
- `kong.db.schema`

## Notes

- Generated: 2025-11-15T12:43:46.937988Z

---
*Auto-generated documentation*
