# Documentation: Cargo.toml

## File Metadata

- **Path**: `spec/fixtures/proxy_wasm_filters/tests/Cargo.toml`
- **Size**: 303 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```
[package]
name = "tests"
version = "0.0.1"
authors = ["Thibault Charbonnier <thibaultcha@me.com>"]
edition = "2018"

[lib]
path = "src/filter.rs"
crate-type = ["cdylib"]

[dependencies]
proxy-wasm = "0.2"
url = "2.2"
log = "0.4"
http = "0.2"
chrono = "0.4"
enum-utils = "0.1.2"
parse_duration = "2.1.1"

```

## Overview

Test file containing test cases.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.580340Z

---
*Auto-generated documentation*
