# Documentation: repositories.bzl

## File Metadata

- **Path**: `build/cross_deps/repositories.bzl`
- **Size**: 338 bytes
- **Lines**: 9
- **Type**: text

## Original Source

```
load("//build/cross_deps/libxcrypt:repositories.bzl", "libxcrypt_repositories")
load("//build/cross_deps/libyaml:repositories.bzl", "libyaml_repositories")
load("//build/cross_deps/zlib:repositories.bzl", "zlib_repositories")

def cross_deps_repositories():
    zlib_repositories()
    libyaml_repositories()
    libxcrypt_repositories()

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:21.374485Z

---
*Auto-generated documentation*
