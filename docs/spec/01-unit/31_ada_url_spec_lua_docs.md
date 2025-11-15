# Documentation: 31-ada-url_spec.lua

## File Metadata

- **Path**: `spec/01-unit/31-ada-url_spec.lua`
- **Size**: 605 bytes
- **Lines**: 33
- **Type**: text

## Original Source

```lua
local ada = require("resty.ada")


local assert = assert
local describe = describe
local it = it


local equal = assert.equal
local is_nil = assert.is_nil
local is_table = assert.is_table


local function is_err(msg, ok, err)
  is_nil(ok)
  equal(msg, err)
  return ok, err
end


describe("Ada", function()
  describe("URL", function()
    describe(".parse", function()
      it("rejects invalid url", function()
        is_err("invalid url", ada.parse("<invalid>"))
      end)
      it("accepts valid url", function()
        is_table(ada.parse("http://www.google.com/"))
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

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:48.226581Z

---
*Auto-generated documentation*
