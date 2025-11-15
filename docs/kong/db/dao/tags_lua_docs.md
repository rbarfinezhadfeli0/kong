# Documentation: tags.lua

## File Metadata

- **Path**: `kong/db/dao/tags.lua`
- **Size**: 832 bytes
- **Lines**: 32
- **Type**: text

## Original Source

```lua
local cjson = require "cjson"
local Tags = {}

function Tags:page_by_tag(tag, size, offset, options)
  local ok, err = self.schema:validate_field(self.schema.fields.tag, tag)
  if not ok then
    local err_t = self.errors:invalid_unique('tag', err)
    return nil, tostring(err_t), err_t
  end

  local rows, err_t, offset = self.strategy:page_by_tag(tag, size, offset, options)
  if err_t then
    return rows, tostring(err_t), err_t
  end
  if type(rows) == "table" then
    setmetatable(rows, cjson.array_mt)
  end
  return rows, nil, nil, offset
end

local function noop(self, ...)
  local err_t = self.errors:schema_violation({ tags = 'does not support insert/upsert/update/delete operations' })
  return nil, tostring(err_t), err_t
end

Tags.insert = noop
Tags.delete = noop
Tags.update = noop
Tags.upsert = noop

return Tags

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `cjson`

## Notes

- Generated: 2025-11-15T12:43:39.458341Z

---
*Auto-generated documentation*
