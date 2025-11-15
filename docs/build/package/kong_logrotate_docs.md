# Documentation: kong.logrotate

## File Metadata

- **Path**: `build/package/kong.logrotate`
- **Size**: 265 bytes
- **Lines**: 16
- **Type**: text

## Original Source

```
/usr/local/kong/logs/*.log {
  su kong kong
  rotate 14
  daily
  missingok
  compress
  delaycompress
  notifempty
  sharedscripts
  postrotate
  if [ -f /usr/local/kong/pids/nginx.pid ]; then
    kill -USR1 `cat /usr/local/kong/pids/nginx.pid`
  fi
  endscript
}

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.338192Z

---
*Auto-generated documentation*
