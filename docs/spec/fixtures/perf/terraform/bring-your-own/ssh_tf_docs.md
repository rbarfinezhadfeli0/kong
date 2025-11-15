# Documentation: ssh.tf

## File Metadata

- **Path**: `spec/fixtures/perf/terraform/bring-your-own/ssh.tf`
- **Size**: 189 bytes
- **Lines**: 6
- **Type**: text

## Original Source

```
# copy the file to current directory to be loaded by framework
resource "local_sensitive_file" "key_priv" {
  source  = var.ssh_key_path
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

- Generated: 2025-11-15T12:43:58.557060Z

---
*Auto-generated documentation*
