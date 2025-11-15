# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/error-generator/handler.lua`
- **Size**: 1053 bytes
- **Lines**: 65
- **Type**: text

## Original Source

```lua
local error = error


local ErrorGeneratorHandler =  {
  VERSION = "0.1-t",
  PRIORITY = 1000000,
}


function ErrorGeneratorHandler:init_worker()
end


function ErrorGeneratorHandler:certificate(conf)
  if conf.certificate then
    error("[error-generator] certificate")
  end
end


function ErrorGeneratorHandler:rewrite(conf)
  if conf.rewrite then
    error("[error-generator] rewrite")
  end
end


function ErrorGeneratorHandler:preread(conf)
  if conf.preread then
    error("[error-generator] preread")
  end
end


function ErrorGeneratorHandler:access(conf)
  if conf.access then
    error("[error-generator] access")
  end
end


function ErrorGeneratorHandler:header_filter(conf)
  if conf.header_filter then
    error("[error-generator] header_filter")
  end
end


function ErrorGeneratorHandler:body_filter(conf)
  if conf.header_filter then
    error("[error-generator] body_filter")
  end
end


function ErrorGeneratorHandler:log(conf)
  if conf.log then
    error("[error-generator] body_filter")
  end
end



return ErrorGeneratorHandler

```

## Overview

Source code file.

## Components

- 8 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.042233Z

---
*Auto-generated documentation*
