# Documentation: project.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/digitalocean/project.tf`
- **Size**: 306 bytes
- **Lines**: 12
- **Type**: text

## Original Source

```
data "digitalocean_project" "benchmark" {
  name = var.do_project_name
}

resource "digitalocean_project_resources" "benchmark" {
  project = data.digitalocean_project.benchmark.id
  resources = [
    digitalocean_droplet.kong.urn,
    digitalocean_droplet.db.urn,
    digitalocean_droplet.worker.urn
  ]
}
```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.561684Z

---
*Auto-generated documentation*
