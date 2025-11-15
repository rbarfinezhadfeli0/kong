# Documentation: refactor_dns_client.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/refactor_dns_client.yml`
- **Size**: 502 bytes
- **Lines**: 8
- **Type**: text

## Original Source

```yaml
message: >
  Starting from this version, a new DNS client library has been implemented and added into Kong, which is disabled by default. The new DNS client library has the following changes
  - Introduced global caching for DNS records across workers, significantly reducing the query load on DNS servers.
  - Introduced observable statistics for the new DNS client, and a new Status API `/status/dns` to retrieve them.
  - Simplified the logic and make it more standardized
type: feature
scope: Core

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `this`

## Notes

- Generated: 2025-11-15T12:43:36.988297Z

---
*Auto-generated documentation*
