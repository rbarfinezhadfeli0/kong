# Documentation: 01-teardown_spec.lua

## File Metadata

- **Path**: `spec/04-perf/99-teardown/01-teardown_spec.lua`
- **Size**: 201 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```lua
-- run this file, if want to reuse an infra and only do a cleanup at the end

local perf = require("spec.helpers.perf")

perf.use_defaults()

perf.teardown(os.getenv("PERF_TEST_TEARDOWN_ALL") or false)
```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:52.261548Z

---
*Auto-generated documentation*
