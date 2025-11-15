# Documentation: 01-api_spec.lua

## File Metadata

- **Path**: `spec/03-plugins/26-prometheus/01-api_spec.lua`
- **Size**: 1881 bytes
- **Lines**: 75
- **Type**: text

## Original Source

```lua
local cjson   = require "cjson"
local helpers = require "spec.helpers"

describe("Plugin: prometheus (API)",function()
  local admin_client

  describe("with no 'prometheus_metrics' shm defined", function()
    setup(function()
      helpers.get_db_utils()
      assert(helpers.start_kong({
        plugins = "bundled, prometheus",
      }))

      admin_client = helpers.admin_client()
    end)
    teardown(function()
      if admin_client then
        admin_client:close()
      end

      helpers.stop_kong()
    end)

    -- skipping since Kong always injected a `prometheus_metrics` shm when
    -- prometheus plugin is loaded into memory
    pending("prometheus plugin cannot be configured", function()
      local res = assert(admin_client:send {
        method  = "POST",
        path    = "/plugins",
        body    = {
          name  = "prometheus"
        },
        headers = {
          ["Content-Type"] = "application/json"
        }
      })
      local body = assert.res_status(400, res)
      local json = cjson.decode(body)
      assert.equal(json.config, "ngx shared dict 'prometheus_metrics' not found")
    end)
  end)

  describe("with 'prometheus_metrics' defined", function()
    setup(function()
      helpers.get_db_utils()
      assert(helpers.start_kong({
        plugins = "bundled, prometheus",
      }))

      admin_client = helpers.admin_client()
    end)
    teardown(function()
      if admin_client then
        admin_client:close()
      end

      helpers.stop_kong()
    end)

    it("prometheus plugin can be configured", function()
      local res = assert(admin_client:send {
        method  = "POST",
        path    = "/plugins",
        body    = {
          name  = "prometheus"
        },
        headers = {
          ["Content-Type"] = "application/json"
        }
      })
      assert.res_status(201, res)
    end)
  end)
end)

```

## Overview

API implementation file.

## Components

- 9 function(s)

## Dependencies

- `spec.helpers`
- `cjson`

## Notes

- Generated: 2025-11-15T12:43:50.962471Z

---
*Auto-generated documentation*
