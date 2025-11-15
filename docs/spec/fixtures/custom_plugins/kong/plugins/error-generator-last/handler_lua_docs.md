# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/error-generator-last/handler.lua`
- **Size**: 1167 bytes
- **Lines**: 65
- **Type**: text

## Original Source

```lua
local error = error


local ErrorGeneratorLastHandler = {}


ErrorGeneratorLastHandler.PRIORITY = -1000000
ErrorGeneratorLastHandler.VERSION = "1.0"

function ErrorGeneratorLastHandler:init_worker()
end


function ErrorGeneratorLastHandler:certificate(conf)
  if conf.certificate then
    error("[error-generator-last] certificate")
  end
end


function ErrorGeneratorLastHandler:rewrite(conf)
  if conf.rewrite then
    error("[error-generator-last] rewrite")
  end
end


function ErrorGeneratorLastHandler:preread(conf)
  if conf.preread then
    error("[error-generator-last] preread")
  end
end



function ErrorGeneratorLastHandler:access(conf)
  if conf.access then
    error("[error-generator-last] access")
  end
end


function ErrorGeneratorLastHandler:header_filter(conf)
  if conf.header_filter then
    error("[error-generator-last] header_filter")
  end
end


function ErrorGeneratorLastHandler:body_filter(conf)
  if conf.header_filter then
    error("[error-generator-last] body_filter")
  end
end


function ErrorGeneratorLastHandler:log(conf)
  if conf.log then
    error("[error-generator] body_filter")
  end
end


return ErrorGeneratorLastHandler

```

## Overview

Source code file.

## Components

- 8 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.039928Z

---
*Auto-generated documentation*
