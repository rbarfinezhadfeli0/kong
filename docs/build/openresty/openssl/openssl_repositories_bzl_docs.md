# Documentation: openssl_repositories.bzl

## File Metadata

- **Path**: `build/openresty/openssl/openssl_repositories.bzl`
- **Size**: 674 bytes
- **Lines**: 19
- **Type**: text

## Original Source

```
"""A module defining the third party dependency OpenSSL"""

load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")
load("@bazel_tools//tools/build_defs/repo:utils.bzl", "maybe")
load("@kong_bindings//:variables.bzl", "KONG_VAR")

def openssl_repositories():
    version = KONG_VAR["OPENSSL"]
    maybe(
        http_archive,
        name = "openssl",
        build_file = "//build/openresty/openssl:BUILD.bazel",
        sha256 = KONG_VAR["OPENSSL_SHA256"],
        strip_prefix = "openssl-" + version,
        urls = [
            "https://github.com/openssl/openssl/releases/download/openssl-" + version + "/openssl-" + version + ".tar.gz",
        ],
    )

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.294864Z

---
*Auto-generated documentation*
