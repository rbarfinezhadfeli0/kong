# Documentation: .gitignore

## File Metadata

- **Path**: `.gitignore`
- **Size**: 501 bytes
- **Lines**: 48
- **Type**: text

## Original Source

```
.DS_Store
.vagrant/
.buildpath
.project
.idea
.env
.vscode
.VSCodeCounter

servroot*
mockserver

# kong
nginx_tmp/
kong*.yml

# luacov
luacov.*
/doc

# autodoc
autodoc/output

# ldoc
spec/docs

kong-build-tools
bin/grpcurl

*.so
*.bak
*.rock

worktree/
bin/bazel
bin/h2client

# wasm
*.wasm
spec/fixtures/proxy_wasm_filters/build
spec/fixtures/proxy_wasm_filters/target

# bazel
bazel-*
# remove it after migrating from WORKSPACE to Bzlmod
MODULE.bazel.lock
spec/fixtures/external_plugins/go/go-hello

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `WORKSPACE`

## Notes

- Generated: 2025-11-15T12:43:21.246186Z

---
*Auto-generated documentation*
