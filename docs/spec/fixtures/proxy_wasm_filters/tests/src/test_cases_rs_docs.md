# Documentation: test_cases.rs

## File Metadata

- **Path**: `spec/fixtures/proxy_wasm_filters/tests/src/test_cases.rs`
- **Size**: 741 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```rust
use crate::*;

pub(crate) fn add_request_header(ctx: &mut TestHttpHostcalls) {
    const HEADER_NAME: &str = "X-PW-Add-Header";

    if let Some(header) = ctx.get_http_request_header(HEADER_NAME) {
        let (name, value) = header.split_once('=').unwrap();

        ctx.add_http_request_header(name, value);
        ctx.set_http_request_header(HEADER_NAME, None);
    }
}

pub(crate) fn add_response_header(ctx: &mut TestHttpHostcalls) {
    const HEADER_NAME: &str = "X-PW-Add-Resp-Header";

    if let Some(header) = ctx.get_http_request_header(HEADER_NAME) {
        let (name, value) = header.split_once('=').unwrap();

        ctx.add_http_response_header(name, value);
        ctx.set_http_request_header(HEADER_NAME, None);
    }
}

```

## Overview

Test file containing test cases.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.584779Z

---
*Auto-generated documentation*
