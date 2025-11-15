# Documentation: LuaJIT-2.1-20250117_01-patch-macro-luajit-version.patch

## File Metadata

- **Path**: `build/openresty/patches/LuaJIT-2.1-20250117_01-patch-macro-luajit-version.patch`
- **Size**: 545 bytes
- **Lines**: 15
- **Type**: text

## Original Source

```
diff --git a/bundle/LuaJIT-2.1-20250117/src/luajit_rolling.h b/bundle/LuaJIT-2.1-20250117/src/luajit_rolling.h
index 900eaa6..71aa3a8 100644
--- a/bundle/LuaJIT-2.1-20250117/src/luajit_rolling.h
+++ b/bundle/LuaJIT-2.1-20250117/src/luajit_rolling.h
@@ -32,7 +32,9 @@
 
 #define OPENRESTY_LUAJIT
 
+#ifndef LUAJIT_VERSION
 #define LUAJIT_VERSION		"LuaJIT 2.1.ROLLING"
+#endif
 #define LUAJIT_VERSION_NUM	20199  /* Deprecated. */
 #define LUAJIT_VERSION_SYM	luaJIT_version_2_1_ROLLING
 #define LUAJIT_COPYRIGHT	"Copyright (C) 2005-2025 Mike Pall"

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.296063Z

---
*Auto-generated documentation*
