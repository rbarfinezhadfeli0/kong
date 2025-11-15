# Documentation: 01-get_id.t

## File Metadata

- **Path**: `t/01-pdk/12-node/01-get_id.t`
- **Size**: 658 bytes
- **Lines**: 36
- **Type**: text

## Original Source

```
use strict;
use warnings FATAL => 'all';
use Test::Nginx::Socket::Lua;
do "./t/Util.pm";

plan tests => repeat_each() * (blocks() * 3);

run_tests();

__DATA__

=== TEST 1: node.get_id() returns node identifier
--- http_config eval
qq{
    $t::Util::HttpConfig

    lua_shared_dict kong 24k;
}
--- config
    location = /t {
        content_by_lua_block {
            local PDK = require "kong.pdk"
            local pdk = PDK.new()

            math.randomseed(ngx.time())

            ngx.say(pdk.node.get_id())
        }
    }
--- request
GET /t
--- response_body_like
[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}
--- no_error_log
[error]

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `kong.pdk`

## Notes

- Generated: 2025-11-15T12:44:01.044383Z

---
*Auto-generated documentation*
