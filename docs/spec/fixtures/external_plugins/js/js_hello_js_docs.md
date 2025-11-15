# Documentation: js-hello.js

## File Metadata

- **Path**: `spec/fixtures/external_plugins/js/js-hello.js`
- **Size**: 760 bytes
- **Lines**: 33
- **Type**: text

## Original Source

```javascript
'use strict';

// This is an example plugin that add a header to the response

class KongPlugin {
  constructor(config) {
    this.config = config
  }

  async access(kong) {
    let host = await kong.request.getHeader("host")
    if (host === undefined) {
      return await kong.log.err("unable to get header for request")
    }

    let message = this.config.message || "hello"

    // the following can be "parallel"ed
    await Promise.all([
      kong.response.setHeader("x-hello-from-javascript", "Javascript says " + message + " to " + host),
      kong.response.setHeader("x-javascript-pid", process.pid),
    ])
  }
}

module.exports = {
  Plugin: KongPlugin,
  Schema: [
    { message: { type: "string" } },
  ],
  Version: '0.1.0',
  Priority: 0,
}
```

## Overview

Source code file.

## Components

- 1 class(es)

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:57.311677Z

---
*Auto-generated documentation*
