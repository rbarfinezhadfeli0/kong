# Documentation: feat-aws-lambda-decode-empty-array.yml

## File Metadata

- **Path**: `changelog/3.8.0/kong/feat-aws-lambda-decode-empty-array.yml`
- **Size**: 265 bytes
- **Lines**: 5
- **Type**: text

## Original Source

```yaml
message: |
    **AWS-Lambda**: A new configuration field `empty_arrays_mode` is now added to control whether Kong should send `[]` empty arrays (returned by Lambda function) as `[]` empty arrays or `{}` empty objects in JSON responses.`
type: feature
scope: Plugin

```

## Overview

Source code file.

## Components

- 1 function(s)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:35.848529Z

---
*Auto-generated documentation*
