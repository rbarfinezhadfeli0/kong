# Documentation: 00-sanity.t

## File Metadata

- **Path**: `t/03-dns-client/00-sanity.t`
- **Size**: 959 bytes
- **Lines**: 45
- **Type**: text

## Original Source

```
use strict;
use warnings FATAL => 'all';
use Test::Nginx::Socket::Lua;

plan tests => 5;

run_tests();

__DATA__

=== TEST 1: load lua-resty-dns-client
--- config
    location = /t {
        access_by_lua_block {
            local client = require("kong.resty.dns.client")
            assert(client.init())
            local host = "localhost"
            local typ = client.TYPE_A
            local answers, err = assert(client.resolve(host, { qtype = typ }))
            ngx.say(answers[1].address)
        }
    }
--- request
GET /t
--- response_body
127.0.0.1
--- no_error_log



=== TEST 2: load lua-resty-dns-client
--- config
    location = /t {
        access_by_lua_block {
            local client = require("kong.resty.dns.client")
            assert(client.init({ timeout = 0 }))
            ngx.exit(200)
        }
    }
--- request
GET /t
--- error_log
[notice]
timeout = 2000 ms (a non-positive timeout of 0 configured - using default timeout)

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:44:01.063030Z

---
*Auto-generated documentation*
