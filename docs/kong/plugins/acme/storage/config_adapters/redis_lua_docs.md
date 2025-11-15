# Documentation: redis.lua

## File Metadata

- **Path**: `kong/plugins/acme/storage/config_adapters/redis.lua`
- **Size**: 487 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```lua
local function redis_config_adapter(conf)
    return {
        host = conf.host,
        port = conf.port,
        database = conf.database,
        auth = conf.password,
        ssl = conf.ssl,
        ssl_verify = conf.ssl_verify,
        ssl_server_name = conf.server_name,
        username = conf.username,
        password = conf.password,

        namespace = conf.extra_options.namespace,
        scan_count = conf.extra_options.scan_count,
    }
end

return redis_config_adapter

```

## Overview

Configuration file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:41.978545Z

---
*Auto-generated documentation*
