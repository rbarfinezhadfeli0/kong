# Documentation: handler.lua

## File Metadata

- **Path**: `kong/plugins/response-transformer/handler.lua`
- **Size**: 1152 bytes
- **Lines**: 46
- **Type**: text

## Original Source

```lua
local body_transformer = require "kong.plugins.response-transformer.body_transformer"
local header_transformer = require "kong.plugins.response-transformer.header_transformer"
local kong_meta = require "kong.meta"


local transform_headers = header_transformer.transform_headers
local transform_json_body = body_transformer.transform_json_body


local is_body_transform_set = header_transformer.is_body_transform_set
local is_json_body = header_transformer.is_json_body
local kong = kong


local ResponseTransformerHandler = {
  PRIORITY = 800,
  VERSION = kong_meta.version,
}


function ResponseTransformerHandler:header_filter(conf)
  transform_headers(conf, kong.response.get_headers())
end


function ResponseTransformerHandler:body_filter(conf)

  if not is_body_transform_set(conf)
    or not is_json_body(kong.response.get_header("Content-Type"))
  then
    return
  end

  local body = kong.response.get_raw_body()

  local json_body, err = transform_json_body(conf, body)
  if err then
    kong.log.warn("body transform failed: " .. err)
    return
  end
  return kong.response.set_raw_body(json_body)
end


return ResponseTransformerHandler

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `kong.meta`
- `kong.plugins.response-transformer.body_transformer`
- `kong.plugins.response-transformer.header_transformer`

## Notes

- Generated: 2025-11-15T12:43:44.413079Z

---
*Auto-generated documentation*
