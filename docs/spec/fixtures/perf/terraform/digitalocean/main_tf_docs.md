# Documentation: main.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/digitalocean/main.tf`
- **Size**: 397 bytes
- **Lines**: 27
- **Type**: text

## Original Source

```
terraform {
  required_version = "~> 1.2"

  required_providers {
    local = {
      version = "~> 2.2"
    }
    null = {
      version = "~> 3.1"
    }
    digitalocean = {
      source = "digitalocean/digitalocean"
      version = "~> 2.0"
    }
    tls = {
      version = "~> 3.4"
    }
    random = {
      version = "~> 3.3"
    }
  }
}

provider "digitalocean" {
  token = var.do_token
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.560119Z

---
*Auto-generated documentation*
