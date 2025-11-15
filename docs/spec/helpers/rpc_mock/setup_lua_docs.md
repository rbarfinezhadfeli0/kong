# Documentation: setup.lua

## File Metadata

- **Path**: `spec/helpers/rpc_mock/setup.lua`
- **Size**: 461 bytes
- **Lines**: 28
- **Type**: text

## Original Source

```lua
local misc = require("spec.internal.misc")


local recover


--- DP mock requires worker_events and timer to run and they needs to be patched to work properly.
local function setup()
  misc.repatch_timer()
  if not kong.worker_events then
    misc.patch_worker_events()
    recover = true
  end
end


local function teardown()
  misc.unrepatch_timer()
  if recover then
    kong.worker_events = nil
  end
end


return {
  setup = setup,
  teardown = teardown,
}
```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:59.760541Z

---
*Auto-generated documentation*
