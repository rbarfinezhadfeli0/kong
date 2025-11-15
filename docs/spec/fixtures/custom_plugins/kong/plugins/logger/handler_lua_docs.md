# Documentation: handler.lua

## File Metadata

- **Path**: `spec/fixtures/custom_plugins/kong/plugins/logger/handler.lua`
- **Size**: 758 bytes
- **Lines**: 53
- **Type**: text

## Original Source

```lua
local LoggerHandler =  {
  VERSION = "0.1-t",
  PRIORITY = 1000,
}


function LoggerHandler:init_worker()
  kong.log("init_worker phase")
end


function LoggerHandler:configure(configs)
  kong.log("configure phase")
end


function LoggerHandler:certificate(conf)
  kong.log("certificate phase")
end


function LoggerHandler:preread(conf)
  kong.log("preread phase")
end


function LoggerHandler:rewrite(conf)
  kong.log("rewrite phase")
end


function LoggerHandler:access(conf)
  kong.log("access phase")
end


function LoggerHandler:header_filter(conf)
  kong.log("header_filter phase")
end


function LoggerHandler:body_filter(conf)
  kong.log("body_filter phase")
end


function LoggerHandler:log(conf)
  kong.log("log phase")
end


return LoggerHandler

```

## Overview

Source code file.

## Components

- 9 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:56.071241Z

---
*Auto-generated documentation*
