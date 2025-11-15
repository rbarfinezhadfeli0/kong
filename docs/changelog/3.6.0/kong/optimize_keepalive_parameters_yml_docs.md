# Documentation: optimize_keepalive_parameters.yml

## File Metadata

- **Path**: `changelog/3.6.0/kong/optimize_keepalive_parameters.yml`
- **Size**: 395 bytes
- **Lines**: 4
- **Type**: text

## Original Source

```yaml
message: Bumped default values of `nginx_http_keepalive_requests` and `upstream_keepalive_max_requests` to `10000`. These changes are optimized to work better in systems with high throughput. In a low-throughput setting, these new settings may have visible effects in loadbalancing - it can take more requests to start using all the upstreams than before.
type: performance
scope: Configuration

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:34.633515Z

---
*Auto-generated documentation*
