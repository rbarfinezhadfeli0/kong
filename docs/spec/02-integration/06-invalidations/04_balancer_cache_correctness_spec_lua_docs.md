# Documentation: 04-balancer_cache_correctness_spec.lua

## File Metadata

- **Path**: `spec/02-integration/06-invalidations/04-balancer_cache_correctness_spec.lua`
- **Size**: 1117 bytes
- **Lines**: 36
- **Type**: text

## Original Source

```lua
local helpers = require "spec.helpers"

local POLL_INTERVAL = 0.3

for _, strategy in helpers.each_strategy() do
  describe("balancer cache [#" .. strategy .. "]", function()

    lazy_setup(function()
      -- truncate the database so we have zero upstreams
      helpers.get_db_utils(strategy, { "upstreams", })

      assert(helpers.start_kong {
        log_level             = "debug",
        database              = strategy,
        proxy_listen          = "0.0.0.0:8000, 0.0.0.0:8443 ssl",
        admin_listen          = "0.0.0.0:8001",
        db_update_frequency   = POLL_INTERVAL,
        nginx_conf            = "spec/fixtures/custom_nginx.template",
      })
    end)

    lazy_teardown(function()
      helpers.stop_kong()
    end)


    -- https://github.com/Kong/kong/issues/8970
    it("upstreams won't reload at unusual rate", function()
      assert.logfile().has.line("loading upstreams dict into memory", true, 5)
      -- turncate log
      io.open("./servroot/logs/error.log", "w"):close()
      assert.logfile().has.no.line("loading upstreams dict into memory", true, 20)
    end)
  end)
end

```

## Overview

Source code file.

## Components

- 4 function(s)

## Dependencies

- `spec.helpers`

## Notes

- Generated: 2025-11-15T12:43:49.607626Z

---
*Auto-generated documentation*
