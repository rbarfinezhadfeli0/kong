# Documentation: 01-ngx-buf-double-free.t

## File Metadata

- **Path**: `t/04-patch/01-ngx-buf-double-free.t`
- **Size**: 516 bytes
- **Lines**: 26
- **Type**: text

## Original Source

```
# vim:set ft= ts=4 sw=4 et fdm=marker:

use Test::Nginx::Socket 'no_plan';

repeat_each(2);

run_tests();

__DATA__

=== TEST 1: one buf was linked to multiple ngx_chain_t nodes
--- config
    location /t {
        content_by_lua_block {
            local str = string.rep(".", 1300)
            ngx.print(str)
            ngx.flush()
            ngx.print("small chunk")
            ngx.flush()
        }
        body_filter_by_lua_block {local dummy=1}
    }
--- request
GET /t
--- response_body_like: small chunk

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:44:01.065659Z

---
*Auto-generated documentation*
