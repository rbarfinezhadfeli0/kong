# Documentation: api.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/rpc-hello-test/api.lua`
- **Size**: 559 bytes
- **Lines**: 21
- **Type**: text

## Original Source

```lua
return {
  ["/rpc-hello-test"] = {
    resource = "rpc-hello-test",

    GET = function()
      local headers = kong.request.get_headers()
      local greeting = headers["x-greeting"]
      local node_id = headers["x-node-id"]
      if not greeting or not node_id then
        kong.response.exit(400, "Greeting header is required")
      end
    
      local res, err = kong.rpc:call(node_id, "kong.test.hello", greeting)
      if not res then
        return kong.response.exit(500, err)
      end
    
      return kong.response.exit(200, res)
    end
  },
}
```

## Overview

Test file containing test cases.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.127263Z

---
*Auto-generated documentation*
