# Documentation: nginx-directives.conf

## File Metadata

- **Path**: `spec/fixtures/nginx-directives.conf`
- **Size**: 327 bytes
- **Lines**: 9
- **Type**: text

## Original Source

```
nginx_http_variables_hash_bucket_size = 128
nginx_stream_variables_hash_bucket_size = 128
nginx_http_lua_shared_dict = custom_cache 5m
nginx_stream_lua_shared_dict = custom_cache 5m
nginx_proxy_proxy_bind = 127.0.0.1
nginx_sproxy_proxy_bind = 127.0.0.1
nginx_admin_server_tokens = off
nginx_status_client_body_buffer_size = 8k

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.497609Z

---
*Auto-generated documentation*
