# Documentation: main.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/aws-ec2/main.tf`
- **Size**: 371 bytes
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
    aws = {
      source  = "hashicorp/aws"
      version = "~> 3.0"
    }
    tls = {
      version = "~> 3.4"
    }
    random = {
      version = "~> 3.3"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.552358Z

---
*Auto-generated documentation*
