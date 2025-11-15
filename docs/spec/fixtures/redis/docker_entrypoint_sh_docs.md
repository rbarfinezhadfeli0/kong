# Documentation: docker-entrypoint.sh

## File Metadata

- **Path**: `spec/fixtures/redis/docker-entrypoint.sh`
- **Size**: 589 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```bash
#!/bin/sh
set -e

if [ -d /workspace ] ;  then
    redis-server                                                    \
        --port 6379                                                 \
        --tls-port 6380                                             \
        --tls-cert-file /workspace/spec/fixtures/redis/server.crt   \
        --tls-key-file /workspace/spec/fixtures/redis/server.key    \
        --tls-cluster no                                            \
        --tls-replication no                                        \
        --tls-auth-clients no
fi

tail -f /dev/null

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.590652Z

---
*Auto-generated documentation*
