# Documentation: default.lua

## File Metadata

- **Path**: `spec/helpers/rpc_mock/default.lua`
- **Size**: 261 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```lua
local default_cert = {
  cluster_mtls = "shared",
  cluster_cert = "spec/fixtures/kong_clustering.crt",
  cluster_cert_key = "spec/fixtures/kong_clustering.key",
  nginx_conf = "spec/fixtures/custom_nginx.template",
}

return {
  default_cert = default_cert,
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:59.757339Z

---
*Auto-generated documentation*
