# Documentation: otelcol.yaml

## File Metadata

- **Path**: `spec/fixtures/opentelemetry/otelcol.yaml`
- **Size**: 503 bytes
- **Lines**: 33
- **Type**: text

## Original Source

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:

processors:
  batch:

exporters:
  logging:
    loglevel: debug
  file:
    path: /etc/otel/file_exporter.json

extensions:
  health_check:
  pprof:
  zpages:
    endpoint: "0.0.0.0:55679"

service:
  extensions: [pprof, zpages, health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [logging, file]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [logging, file]

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.509794Z

---
*Auto-generated documentation*
