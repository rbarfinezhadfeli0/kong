# Documentation: crypto.lua

## File Metadata

- **Path**: `kong/plugins/basic-auth/crypto.lua`
- **Size**: 881 bytes
- **Lines**: 31
- **Type**: text

## Original Source

```lua
-- Module to hash the basic-auth credentials password field
local sha1 = require "resty.sha1"
local to_hex = require "resty.string".to_hex
local assert = assert
local ngx_null = ngx.null


--- Salt the password
-- Password is salted with the credential's consumer_id (long enough, unique)
-- @param credential The basic auth credential table
local function salt_password(consumer_id, password)
  if password == nil or password == ngx_null then
    return consumer_id
  end

  return password .. consumer_id
end


return {
  --- Hash the password field credential table
  -- @param credential The basic auth credential table
  -- @return hash of the salted credential's password
  hash = function(consumer_id, password)
    local salted = salt_password(consumer_id, password)
    local digest = sha1:new()
    assert(digest:update(salted))
    return to_hex(digest:final())
  end
}

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `resty.string`
- `resty.sha1`

## Notes

- Generated: 2025-11-15T12:43:43.117794Z

---
*Auto-generated documentation*
