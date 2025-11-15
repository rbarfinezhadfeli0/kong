# Documentation: oauth2_tokens.lua

## File Metadata

- **Path**: `kong/plugins/oauth2/daos/oauth2_tokens.lua`
- **Size**: 266 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```lua
local oauth2_tokens = {}


local sha1_bin = ngx.sha1_bin
local to_hex = require "resty.string".to_hex


function oauth2_tokens:cache_key(access_token)
  return "oauth2_tokens:" .. to_hex(sha1_bin(self.super.cache_key(self, access_token)))
end


return oauth2_tokens

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `resty.string`

## Notes

- Generated: 2025-11-15T12:43:43.220235Z

---
*Auto-generated documentation*
