# Documentation: 20-get_raw_path.t

## File Metadata

- **Path**: `t/01-pdk/04-request/20-get_raw_path.t`
- **Size**: 1788 bytes
- **Lines**: 89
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

=== TEST 1: request.get_raw_path() returns path component of uri
--- http_config eval: $t::Util::HttpConfig
--- config
    location = /t {
        access_by_lua_block {
            local PDK = require "kong.pdk"
            local pdk = PDK.new()

            ngx.say("path: ", pdk.request.get_raw_path())
        }
    }
--- request
GET /t
--- response_body
path: /t
--- no_error_log
[error]



=== TEST 2: request.get_raw_path() returns at least slash
--- http_config eval: $t::Util::HttpConfig
--- config
    location = / {
        access_by_lua_block {
            local PDK = require "kong.pdk"
            local pdk = PDK.new()

            ngx.say("path: ", pdk.request.get_raw_path())
        }
    }
--- request
GET http://kong
--- response_body
path: /
--- no_error_log
[error]



=== TEST 3: request.get_raw_path() is not normalized
--- http_config eval: $t::Util::HttpConfig
--- config
    location /t/ {
        access_by_lua_block {
            local PDK = require "kong.pdk"
            local pdk = PDK.new()

            ngx.say("path: ", pdk.request.get_raw_path())
        }
    }
--- request
GET /t/Abc%20123%C3%B8/../test/.
--- response_body
path: /t/Abc%20123%C3%B8/../test/.
--- no_error_log
[error]



=== TEST 4: request.get_raw_path() strips query string
--- http_config eval: $t::Util::HttpConfig
--- config
    location /t/ {
        access_by_lua_block {
            local PDK = require "kong.pdk"
            local pdk = PDK.new()

            ngx.say("path: ", pdk.request.get_raw_path())
        }
    }
--- request
GET /t/demo?param=value
--- response_body
path: /t/demo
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

- Generated: 2025-11-15T12:43:59.853025Z

---
*Auto-generated documentation*
