# Documentation: to-strip.conf

## File Metadata

- **Path**: `spec/fixtures/to-strip.conf`
- **Size**: 361 bytes
- **Lines**: 10
- **Type**: text

## Original Source

```
database = postgres # strip me
log_level =        debug       # strip this
                               # comment too
pg_ssl = off                     # Toggles client-server TLS connections
                                 # between Kong and PostgreSQL.

pg_password = test\#123  # do not strip an escaped octothorpe

plugins = foobar,  hello-world, bundled

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.617992Z

---
*Auto-generated documentation*
