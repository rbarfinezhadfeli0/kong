# Documentation: 08-get_method.t

## File Metadata

- **Path**: `t/01-pdk/04-request/08-get_method.t`
- **Size**: 966 bytes
- **Lines**: 49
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

=== TEST 1: request.get_method() returns request method as string 1/2
--- http_config eval: $t::Util::HttpConfig
--- config
    location = /t {
        access_by_lua_block {
            local PDK = require "kong.pdk"
            local pdk = PDK.new()

            ngx.say("method: ", pdk.request.get_method())
        }
    }
--- request
GET /t
--- response_body
method: GET
--- no_error_log
[error]



=== TEST 2: request.get_method() returns request method as string 2/2
--- http_config eval: $t::Util::HttpConfig
--- config
    location = /t {
        access_by_lua_block {
            local PDK = require "kong.pdk"
            local pdk = PDK.new()

            ngx.say("method: ", pdk.request.get_method())
        }
    }
--- request
POST /t
--- response_body
method: POST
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

- Generated: 2025-11-15T12:43:59.833222Z

---
*Auto-generated documentation*
