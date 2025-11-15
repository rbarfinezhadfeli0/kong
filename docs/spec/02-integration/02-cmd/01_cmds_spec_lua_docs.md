# Documentation: 01-cmds_spec.lua

## File Metadata

- **Path**: `spec/02-integration/02-cmd/01-cmds_spec.lua`
- **Size**: 727 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```lua
local helpers = require "spec.helpers"

describe("CLI commands", function()
  describe("'kong'", function()
    it("outputs usage by default", function()
      local _, stderr = helpers.kong_exec() -- 'kong'
      assert.matches("kong COMMAND [OPTIONS]", stderr, nil, true)
    end)

    it("don't remove the cool tagline", function()
      local ok, _, stdout = helpers.kong_exec("roar")
      assert.True(ok)
      assert.matches("Kong, Monolith destroyer.", stdout, nil, true)
    end)

    describe("errors", function()
      it("errors on invalid command", function()
        local _, stderr = helpers.kong_exec "foobar"
        assert.matches("No such command: foobar", stderr, nil, true)
      end)
    end)
  end)
end)

```

## Overview

Source code file.

## Components

- 6 function(s)

## Dependencies

- `spec.helpers`

## Notes

- Generated: 2025-11-15T12:43:48.243164Z

---
*Auto-generated documentation*
