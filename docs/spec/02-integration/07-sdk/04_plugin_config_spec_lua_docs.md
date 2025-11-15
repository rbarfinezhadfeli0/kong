# Documentation: 04-plugin-config_spec.lua

## File Metadata

- **Path**: `spec/02-integration/07-sdk/04-plugin-config_spec.lua`
- **Size**: 1172 bytes
- **Lines**: 55
- **Type**: text

## Original Source

```lua
local helpers = require "spec.helpers"
local cjson = require "cjson"


describe("Plugin configuration", function()
  local proxy_client

  lazy_setup(function()
    local bp = helpers.get_db_utils(nil, {
      "plugins",
    }, {
      "plugin-config-dump",
    })

    local route = bp.routes:insert({ hosts = { "test.test" } })

    bp.plugins:insert({
      name = "plugin-config-dump",
      instance_name = "test",
      route = { id = route.id },
      config = {},
    })

    assert(helpers.start_kong({
      plugins = "bundled,plugin-config-dump",
      nginx_conf = "spec/fixtures/custom_nginx.template",
    }))
  end)

  lazy_teardown(function()
    helpers.stop_kong()
  end)

  before_each(function()
    proxy_client = helpers.proxy_client()
  end)

  after_each(function()
    if proxy_client then
      proxy_client:close()
    end
  end)

  it("conf", function()
    local res = proxy_client:get("/request", {
      headers = { Host = "test.test" }
    })

    local body = assert.status(200, res)
    local json = cjson.decode(body)
    assert.equal("test", json.plugin_instance_name)
    assert.equal(kong.default_workspace, json.__ws_id)
  end)
end)

```

## Overview

Configuration file.

## Components

- 6 function(s)

## Dependencies

- `spec.helpers`
- `cjson`

## Notes

- Generated: 2025-11-15T12:43:49.613122Z

---
*Auto-generated documentation*
