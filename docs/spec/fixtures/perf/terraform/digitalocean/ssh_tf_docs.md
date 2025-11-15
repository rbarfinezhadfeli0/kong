# Documentation: ssh.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/digitalocean/ssh.tf`
- **Size**: 206 bytes
- **Lines**: 11
- **Type**: text

## Original Source

```
resource "tls_private_key" "key" {
  algorithm = "RSA"
}


resource "local_sensitive_file" "key_priv" {
  content  = tls_private_key.key.private_key_pem
  filename = "./id_rsa"
  file_permission = "0600"
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:58.562588Z

---
*Auto-generated documentation*
