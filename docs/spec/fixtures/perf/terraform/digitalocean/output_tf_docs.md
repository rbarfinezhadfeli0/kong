# Documentation: output.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/digitalocean/output.tf`
- **Size**: 534 bytes
- **Lines**: 24
- **Type**: text

## Original Source

```
output "kong-ip" {
  value = digitalocean_droplet.kong.ipv4_address
}

output "kong-internal-ip" {
  value = digitalocean_droplet.kong.ipv4_address_private
}

output "db-ip" {
  value = var.seperate_db_node ? digitalocean_droplet.db.0.ipv4_address: ""
}

output "db-internal-ip" {
  value = var.seperate_db_node ? digitalocean_droplet.db.0.ipv4_address_private: ""
}

output "worker-ip" {
  value = digitalocean_droplet.worker.ipv4_address
}

output "worker-internal-ip" {
  value = digitalocean_droplet.worker.ipv4_address_private
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.560967Z

---
*Auto-generated documentation*
