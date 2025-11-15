# Documentation: key_sets.lua

## File Metadata

- **Path**: `kong/db/dao/key_sets.lua`
- **Size**: 1402 bytes
- **Lines**: 65
- **Type**: text

## Original Source

```lua
local key_sets = {}


function key_sets:truncate()
  return self.super.truncate(self)
end


function key_sets:select(primary_key, options)
  return self.super.select(self, primary_key, options)
end


function key_sets:page(size, offset, options)
  return self.super.page(self, size, offset, options)
end


function key_sets:each(size, options)
  return self.super.each(self, size, options)
end


function key_sets:insert(entity, options)
  return self.super.insert(self, entity, options)
end


function key_sets:update(primary_key, entity, options)
  return self.super.update(self, primary_key, entity, options)
end


function key_sets:upsert(primary_key, entity, options)
  return self.super.upsert(self, primary_key, entity, options)
end


function key_sets:delete(primary_key, options)
  return self.super.delete(self, primary_key, options)
end


function key_sets:select_by_name(unique_value, options)
  return self.super.select_by_name(self, unique_value, options)
end


function key_sets:update_by_name(unique_value, entity, options)
  return self.super.update_by_name(self, unique_value, entity, options)
end


function key_sets:upsert_by_name(unique_value, entity, options)
  return self.super.upsert_by_name(self, unique_value, entity, options)
end


function key_sets:delete_by_name(unique_value, options)
  return self.super.delete_by_name(self, unique_value, options)
end


return key_sets

```

## Overview

Source code file.

## Components

- 12 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:39.452821Z

---
*Auto-generated documentation*
