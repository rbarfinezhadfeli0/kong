# Documentation: bump_openssl_from_3_1_4_to_3_2_0.yml

## File Metadata

- **Path**: `changelog/3.6.0/kong/bump_openssl_from_3_1_4_to_3_2_0.yml`
- **Size**: 435 bytes
- **Lines**: 9
- **Type**: text

## Original Source

```yaml
message: >-
  In OpenSSL 3.2, the default SSL/TLS security level has been changed from 1 to 2.
  Which means security level set to 112 bits of security. As a result
  RSA, DSA and DH keys shorter than 2048 bits and ECC keys shorter than
  224 bits are prohibited. In addition to the level 1 exclusions any cipher
  suite using RC4 is also prohibited. SSL version 3 is also not allowed.
  Compression is disabled.
type: breaking_change

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

- `1`

## Notes

- Generated: 2025-11-15T12:43:33.527323Z

---
*Auto-generated documentation*
