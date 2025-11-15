# Documentation: 05-get_body.t

## File Metadata

- **Path**: `t/01-pdk/07-service-response/05-get_body.t`
- **Size**: 438 bytes
- **Lines**: 26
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

=== TEST 1: service.response.get_body() returns full raw body
--- http_config eval: $t::Util::HttpConfig
--- config
    location = /t {
        content_by_lua_block {
            -- TODO: implement
        }
    }
--- request
GET /t
--- response_body

--- no_error_log
[error]

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:59.907503Z

---
*Auto-generated documentation*
