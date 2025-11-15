# Documentation: 03-get_hostname.t

## File Metadata

- **Path**: `t/01-pdk/12-node/03-get_hostname.t`
- **Size**: 665 bytes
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
^([a-zA-Z0-9](?:(?:[a-zA-Z0-9-]*|(?<!-)\.(?![-.]))*[a-zA-Z0-9]+)?)$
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

- Generated: 2025-11-15T12:44:01.047389Z

---
*Auto-generated documentation*
