# Documentation: metrics.conf

## File Metadata

- **Path**: `spec/fixtures/prometheus/metrics.conf`
- **Size**: 272 bytes
- **Lines**: 14
- **Type**: text

## Original Source

```
server {
   server_name kong_prometheus_exporter;
   listen 0.0.0.0:9542;

   location / {
       default_type text/plain;
       content_by_lua_block {
           local serve = require "kong.plugins.prometheus.serve"
           serve.prometheus_server()
       }
   }

}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `kong.plugins.prometheus.serve`

## Notes

- Generated: 2025-11-15T12:43:58.572163Z

---
*Auto-generated documentation*
