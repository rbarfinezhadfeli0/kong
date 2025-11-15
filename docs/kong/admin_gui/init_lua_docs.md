# Documentation: init.lua

## File Metadata

- **Path**: `kong/admin_gui/init.lua`
- **Size**: 1098 bytes
- **Lines**: 36
- **Type**: text

## Original Source

```lua
local utils = require "kong.admin_gui.utils"

local fmt = string.format
local insert = table.insert
local concat = table.concat

local select_listener = utils.select_listener
local prepare_variable = utils.prepare_variable

local _M = {}

function _M.generate_kconfig(kong_config)
  local api_listen = select_listener(kong_config.admin_listeners, {ssl = false})
  local api_port = api_listen and api_listen.port

  local api_ssl_listen = select_listener(kong_config.admin_listeners, {ssl = true})
  local api_ssl_port = api_ssl_listen and api_ssl_listen.port

  local configs = {
    ADMIN_GUI_PATH = prepare_variable(kong_config.admin_gui_path),
    ADMIN_API_URL = prepare_variable(kong_config.admin_gui_api_url),
    ADMIN_API_PORT = prepare_variable(api_port),
    ADMIN_API_SSL_PORT = prepare_variable(api_ssl_port),
    ANONYMOUS_REPORTS = prepare_variable(kong_config.anonymous_reports),
  }

  local out = {}
  for config, value in pairs(configs) do
    insert(out, fmt("  '%s': '%s'", config, value))
  end

  return "window.K_CONFIG = {\n" .. concat(out, ",\n") .. "\n}\n"
end

return _M

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

- `kong.admin_gui.utils`

## Notes

- Generated: 2025-11-15T12:43:38.240809Z

---
*Auto-generated documentation*
