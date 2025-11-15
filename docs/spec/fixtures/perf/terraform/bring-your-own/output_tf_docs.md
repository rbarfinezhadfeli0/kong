# Documentation: output.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/bring-your-own/output.tf`
- **Size**: 340 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```
output "kong-ip" {
  value = var.kong_ip
}

output "kong-internal-ip" {
  value =  local.kong_internal_ip_fallback
}

output "db-ip" {
  value = var.db_ip
}

output "db-internal-ip" {
  value = var.db_internal_ip
}

output "worker-ip" {
  value = var.worker_ip
}

output "worker-internal-ip" {
  value = local.worker_internal_ip_fallback
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.556266Z

---
*Auto-generated documentation*
