# Documentation: log-serializer-kong-latency.yml

## File Metadata

- **Path**: `changelog/3.7.0/kong/log-serializer-kong-latency.yml`
- **Size**: 712 bytes
- **Lines**: 12
- **Type**: text

## Original Source

```yaml
message: |
  The value of `latencies.kong` in the log serializer payload no longer includes
  the response receive time, so it now has the same value as the
  `X-Kong-Proxy-Latency` response header. Response receive time is recorded in
  the new `latencies.receive` metric, so if desired, the old value can be
  calculated as `latencies.kong + latencies.receive`. **Note:** this also
  affects payloads from all logging plugins that use the log serializer:
  `file-log`, `tcp-log`, `udp-log`,`http-log`, `syslog`, and `loggly`, e.g.
  [descriptions of JSON objects for the HTTP Log Plugin's log format](https://docs.konghq.com/hub/kong-inc/http-log/log-format/#json-object-descriptions).
type: bugfix
scope: PDK

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `all`

## Notes

- Generated: 2025-11-15T12:43:34.699823Z

---
*Auto-generated documentation*
