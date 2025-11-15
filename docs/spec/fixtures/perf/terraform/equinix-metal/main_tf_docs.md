# Documentation: main.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/equinix-metal/main.tf`
- **Size**: 390 bytes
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
    equinix = {
      source = "equinix/equinix"
      version = "~> 1.6"
    }
    tls = {
      version = "~> 3.4"
    }
    random = {
      version = "~> 3.3"
    }
  }
}

provider "equinix" {
  auth_token = var.metal_auth_token
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.565609Z

---
*Auto-generated documentation*
