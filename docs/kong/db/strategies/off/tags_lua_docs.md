# Documentation: tags.lua

## File Metadata

- **Path**: `kong/db/strategies/off/tags.lua`
- **Size**: 395 bytes
- **Lines**: 20
- **Type**: text

## Original Source

```lua
local Tags = {}


-- Used by /tags/:tag endpoint
-- @tparam string tag_pk the tag value
-- @treturn table|nil,err,offset
function Tags:page_by_tag(tag, size, offset, options)
  options.tags = { tag, }
  return self:page_for_tags(size, offset, options)
end


-- Used by /tags endpoint
function Tags:page(size, offset, options)
  return self:page_for_tags(size, offset, options)
end


return Tags

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:40.670995Z

---
*Auto-generated documentation*
