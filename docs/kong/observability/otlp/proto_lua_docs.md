# Documentation: proto.lua

## File Metadata

- **Path**: `kong/observability/otlp/proto.lua`
- **Size**: 421 bytes
- **Lines**: 15
- **Type**: text

## Original Source

```lua
local grpc = require "kong.tools.grpc"

local proto_fpath = "opentelemetry/proto/collector/trace/v1/trace_service.proto"
local proto_logs_fpath = "opentelemetry/proto/collector/logs/v1/logs_service.proto"

local function load_proto()
  local grpc_util = grpc.new()
  local protoc_instance = grpc_util.protoc_instance

  protoc_instance:loadfile(proto_fpath)
  protoc_instance:loadfile(proto_logs_fpath)
end

load_proto()

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.tools.grpc`

## Notes

- Generated: 2025-11-15T12:43:41.875835Z

---
*Auto-generated documentation*
