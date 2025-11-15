# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/rpc-notification-test/handler.lua`
- **Size**: 1227 bytes
- **Lines**: 47
- **Type**: text

## Original Source

```lua
local RpcNotificationTestHandler = {
  VERSION = "1.0",
  PRIORITY = 1000,
}


function RpcNotificationTestHandler:init_worker()
  kong.rpc.callbacks:register("kong.test.notification", function(node_id, msg)
    ngx.log(ngx.DEBUG, "notification is ", msg)

    local role = kong.configuration.role

    -- cp notify dp back
    if role == "control_plane" then
      local res, err = kong.rpc:notify(node_id, "kong.test.notification", "world")
      assert(res == true)
      assert(err == nil)

      local res, err = kong.rpc:notify(node_id, "kong.test.not_exists_in_dp")
      assert(res == true)
      assert(err == nil)
    end

    -- perr should not get this by notification
    return role
  end)

  local worker_events = assert(kong.worker_events)

  -- if rpc is ready we will start to notify
  worker_events.register(function(capabilities_list)
    -- dp notify cp
    local res, err = kong.rpc:notify("control_plane", "kong.test.notification", "hello")

    assert(res == true)
    assert(err == nil)

    local res, err = kong.rpc:notify("control_plane", "kong.test.not_exists_in_cp")
    assert(res == true)
    assert(err == nil)

  end, "clustering:jsonrpc", "connected")
end


return RpcNotificationTestHandler

```

## Overview

Test file containing test cases.

## Components

- 3 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.130688Z

---
*Auto-generated documentation*
