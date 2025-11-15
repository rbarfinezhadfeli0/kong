# Documentation: routines.rs

## File Metadata

- **Path**: `spec/fixtures/proxy_wasm_filters/tests/src/routines.rs`
- **Size**: 1009 bytes
- **Lines**: 31
- **Type**: text

## Original Source

```rust
use crate::*;

pub(crate) fn add_request_header(ctx: &mut TestHttp) {
    const HEADER_NAME: &str = "X-PW-Add-Header";

    if let Some(header) = ctx.get_http_request_header(HEADER_NAME) {
        let (name, value) = header.split_once('=').unwrap();

        ctx.add_http_request_header(name, value);
        ctx.set_http_request_header(HEADER_NAME, None)
    }
}

pub(crate) fn add_response_header(ctx: &mut TestHttp) {
    const HEADER_NAME: &str = "X-PW-Add-Resp-Header";

    if let Some(header) = ctx.get_http_request_header(HEADER_NAME) {
        let (name, value) = header.split_once('=').unwrap();

        ctx.add_http_response_header(name, value);
    }

    const CONFIG_HEADER_NAME: &str = "X-PW-Resp-Header-From-Config";
    if let Some(config) = &ctx.config {
        info!("[proxy-wasm] setting {:?} header from config", CONFIG_HEADER_NAME);
        if let Some(value) = config.map.get("add_resp_header") {
            ctx.add_http_response_header(CONFIG_HEADER_NAME, value);
        }
    }
}

```

## Overview

Test file containing test cases.

## Components

*No major components*

## Dependencies

- `config`

## Notes

- Generated: 2025-11-15T12:43:58.583652Z

---
*Auto-generated documentation*
