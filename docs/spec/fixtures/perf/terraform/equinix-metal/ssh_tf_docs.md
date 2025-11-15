# Documentation: ssh.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/equinix-metal/ssh.tf`
- **Size**: 147 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```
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

- Generated: 2025-11-15T12:43:58.569166Z

---
*Auto-generated documentation*
