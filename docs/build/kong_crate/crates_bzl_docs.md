# Documentation: crates.bzl

## File Metadata

- **Path**: `build/kong_crate/crates.bzl`
- **Size**: 186 bytes
- **Lines**: 7
- **Type**: text

## Original Source

```
"""Setup Crates repostories """

load("@atc_router_crate_index//:defs.bzl", atc_router_crate_repositories = "crate_repositories")

def kong_crates():
    atc_router_crate_repositories()

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.260852Z

---
*Auto-generated documentation*
