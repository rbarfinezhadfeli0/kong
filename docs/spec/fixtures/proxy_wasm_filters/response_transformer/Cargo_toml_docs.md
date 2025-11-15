# Documentation: Cargo.toml

## File Metadata

- **Path**: `spec/fixtures/proxy_wasm_filters/response_transformer/Cargo.toml`
- **Size**: 298 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```
[package]
name = "response_transformer"
version = "0.0.1"
authors = ["Michael Martin <flrgh@protonmail.com>"]
edition = "2018"

[lib]
path = "src/filter.rs"
crate-type = ["cdylib"]

[dependencies]
proxy-wasm = "0.2"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
log = "0.4"

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.577575Z

---
*Auto-generated documentation*
