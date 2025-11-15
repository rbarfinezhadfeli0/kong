# Documentation: ot.lua

## File Metadata

- **Path**: `kong/observability/tracing/propagation/injectors/ot.lua`
- **Size**: 1010 bytes
- **Lines**: 44
- **Type**: text

## Original Source

```lua
local _INJECTOR = require "kong.observability.tracing.propagation.injectors._base"
local to_hex    = require "resty.string".to_hex

local pairs = pairs
local ngx_escape_uri = ngx.escape_uri

local OT_INJECTOR = _INJECTOR:new({
  name = "ot",
  context_validate = {
    all = { "trace_id", "span_id" },
  },
  trace_id_allowed_sizes = { 8, 16 },
  span_id_size_bytes = 8,
})


function OT_INJECTOR:create_headers(out_tracing_ctx)
  local headers = {
    ["ot-tracer-traceid"] = to_hex(out_tracing_ctx.trace_id),
    ["ot-tracer-spanid"] = to_hex(out_tracing_ctx.span_id),
  }

  if out_tracing_ctx.should_sample ~= nil then
    headers["ot-tracer-sampled"] = out_tracing_ctx.should_sample and "1" or "0"
  end

  local baggage = out_tracing_ctx.baggage
  if baggage then
    for k, v in pairs(baggage) do
      headers["ot-baggage-" .. k] = ngx_escape_uri(v)
    end
  end

  return headers
end


function OT_INJECTOR:get_formatted_trace_id(trace_id)
  return { ot = to_hex(trace_id) }
end


return OT_INJECTOR

```

## Overview

Source code file.

## Components

- 2 function(s)

## Dependencies

- `kong.observability.tracing.propagation.injectors._base`
- `resty.string`

## Notes

- Generated: 2025-11-15T12:43:41.899514Z

---
*Auto-generated documentation*
