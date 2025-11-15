# Documentation: 03-api_spec.lua

## File Metadata

- **Path**: `spec/03-plugins/21-bot-detection/03-api_spec.lua`
- **Size**: 2098 bytes
- **Lines**: 85
- **Type**: text

## Original Source

```lua
local helpers = require "spec.helpers"
local cjson = require "cjson"


local BAD_REGEX = [[(https?:\/\/.*]]  -- illegal regex, errors out


for _, strategy in helpers.each_strategy() do
  describe("Plugin: bot-detection (API) [#" .. strategy .. "]", function()
    local proxy_client
    local route1
    local route2

    lazy_setup(function()
      local bp = helpers.get_db_utils(strategy, {
        "routes",
        "services",
        "plugins",
      })

      route1 = bp.routes:insert {
        hosts = { "bot1.test" },
      }

      route2 = bp.routes:insert {
        hosts = { "bot2.test" },
      }

      assert(helpers.start_kong({
        database   = strategy,
        nginx_conf = "spec/fixtures/custom_nginx.template",
      }))
    end)

    lazy_teardown(function()
      helpers.stop_kong()
    end)

    before_each(function()
      proxy_client = helpers.admin_client()
    end)

    after_each(function()
      if proxy_client then
        proxy_client:close()
      end
    end)

    it("fails when using a bad regex in allow", function()
      local res = assert(proxy_client:send {
        method  = "POST",
        path    = "/plugins/",
        body    = {
          name = "bot-detection",
          config = { allow = { BAD_REGEX } },
          route = { id = route1.id }
        },
        headers = {
          ["content-type"] = "application/json"
        }
      })
      local body = assert.response(res).has.status(400)
      local json = cjson.decode(body)
      assert.same("schema violation", json.name)
      assert.same({ "not a valid regex: " .. BAD_REGEX }, json.fields.config.allow)
    end)

    it("fails when using a bad regex in deny", function()
      local res = assert(proxy_client:send {
        method  = "POST",
        path    = "/plugins/",
        body    = {
          name = "bot-detection",
          config = { allow = { BAD_REGEX } },
          route = { id = route2.id }
        },
        headers = {
          ["content-type"] = "application/json"
        }
      })
      assert.response(res).has.status(400)
    end)
  end)
end

```

## Overview

API implementation file.

## Components

- 7 function(s)

## Dependencies

- `spec.helpers`
- `cjson`

## Notes

- Generated: 2025-11-15T12:43:50.918755Z

---
*Auto-generated documentation*
