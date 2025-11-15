# Documentation: init.lua

## File Metadata

- **Path**: `spec/fixtures/custom_vaults/kong/vaults/mocksocket/init.lua`
- **Size**: 778 bytes
- **Lines**: 38
- **Type**: text

## Original Source

```lua
local env = require "kong.vaults.env"
local http = require "resty.luasocket.http"


local assert = assert
local getenv = os.getenv


local function init()
  env.init()
  assert(getenv("KONG_PROCESS_SECRETS") == nil, "KONG_PROCESS_SECRETS environment variable found")
  assert(env.get({}, "KONG_PROCESS_SECRETS") == nil, "KONG_PROCESS_SECRETS environment variable found")
end


local function get(conf, resource, version)
  local client, err = http.new()
  if not client then
    return nil, err
  end

  client:set_timeouts(20000, 20000, 20000)
  assert(client:request_uri("http://mockbin.org/headers", {
    headers = {
      Accept = "application/json",
    },
  }))

  return env.get(conf, resource, version)
end


return {
  VERSION = "1.0.0",
  init = init,
  get = get,
}

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `kong.vaults.env`
- `resty.luasocket.http`

## Notes

- Generated: 2025-11-15T12:43:57.292412Z

---
*Auto-generated documentation*
