# Documentation: output.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/equinix-metal/output.tf`
- **Size**: 549 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```
output "kong-ip" {
  value = equinix_metal_device.kong.access_public_ipv4
}

output "kong-internal-ip" {
  value = equinix_metal_device.kong.access_private_ipv4
}

output "db-ip" {
  value = var.seperate_db_node ? equinix_metal_device.db.0.access_public_ipv4: ""
}

output "db-internal-ip" {
  value = var.seperate_db_node ? equinix_metal_device.db.0.access_private_ipv4: ""
}

output "worker-ip" {
  value = equinix_metal_device.worker.access_public_ipv4
}

output "worker-internal-ip" {
  value = equinix_metal_device.worker.access_private_ipv4
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.567129Z

---
*Auto-generated documentation*
