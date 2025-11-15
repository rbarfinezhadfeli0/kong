# Documentation: lua-cross.patch

## File Metadata

- **Path**: `build/luarocks/lua/patches/lua-cross.patch`
- **Size**: 264 bytes
- **Lines**: 13
- **Type**: text

## Original Source

```
diff --git a/src/Makefile b/src/Makefile
index e0d4c9f..23f8273 100644
--- a/src/Makefile
+++ b/src/Makefile
@@ -7,7 +7,7 @@
 # Your platform. See PLATS for possible values.
 PLAT= none

-CC= gcc
+CC?= gcc
 CFLAGS= -O2 -Wall $(MYCFLAGS)
 AR= ar rcu
 RANLIB= ranlib
```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.272361Z

---
*Auto-generated documentation*
