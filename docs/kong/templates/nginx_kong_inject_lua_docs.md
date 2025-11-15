# Documentation: nginx_kong_inject.lua

## File Metadata

- **Path**: `kong/templates/nginx_kong_inject.lua`
- **Size**: 242 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```lua
return [[
lua_ssl_verify_depth   ${{LUA_SSL_VERIFY_DEPTH}};
> if lua_ssl_trusted_certificate_combined then
lua_ssl_trusted_certificate '${{LUA_SSL_TRUSTED_CERTIFICATE_COMBINED}}';
> end
lua_ssl_protocols ${{NGINX_HTTP_LUA_SSL_PROTOCOLS}};
]]

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:45.671641Z

---
*Auto-generated documentation*
