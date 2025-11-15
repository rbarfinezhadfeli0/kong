# Documentation: variables.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/bring-your-own/variables.tf`
- **Size**: 755 bytes
- **Lines**: 44
- **Type**: text

## Original Source

```
variable "kong_ip" {
  type = string
}

variable "kong_internal_ip" {
  type = string
  default = ""
}

variable "worker_ip" {
  type = string
}

variable "worker_internal_ip" {
  type = string
  default = ""
}

locals {
  kong_internal_ip_fallback = var.kong_internal_ip != "" ? var.kong_internal_ip : var.kong_ip
  worker_internal_ip_fallback = var.worker_internal_ip != "" ? var.worker_internal_ip : var.worker_ip
}

# db IP fallback is done in the lua part
variable "db_ip" {
  type = string
  default = ""
}

variable "db_internal_ip" {
  type = string
  default = ""
}

variable "ssh_key_path" {
  type = string
}

variable "seperate_db_node" {
  type        = bool
  description = "Whether to create a separate db instance"
  default     = false
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.557793Z

---
*Auto-generated documentation*
