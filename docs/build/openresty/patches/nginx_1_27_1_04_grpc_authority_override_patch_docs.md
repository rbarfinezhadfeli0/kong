# Documentation: nginx-1.27.1_04-grpc-authority-override.patch

## File Metadata

- **Path**: `build/openresty/patches/nginx-1.27.1_04-grpc-authority-override.patch`
- **Size**: 872 bytes
- **Lines**: 26
- **Type**: text

## Original Source

```
diff --git a/bundle/nginx-1.27.1/src/http/modules/ngx_http_grpc_module.c b/bundle/nginx-1.27.1/src/http/modules/ngx_http_grpc_module.c
index e7726f3..7c97a21 100644
--- a/bundle/nginx-1.27.1/src/http/modules/ngx_http_grpc_module.c
+++ b/bundle/nginx-1.27.1/src/http/modules/ngx_http_grpc_module.c
@@ -8,6 +8,9 @@
 #include <ngx_config.h>
 #include <ngx_core.h>
 #include <ngx_http.h>
+#if (NGX_HTTP_LUA_KONG)
+#include <ngx_http_lua_kong_module.h>
+#endif
 
 
 typedef struct {
@@ -733,6 +736,10 @@ ngx_http_grpc_create_request(ngx_http_request_t *r)
     len = sizeof(ngx_http_grpc_connection_start) - 1
           + sizeof(ngx_http_grpc_frame_t);             /* headers frame */
 
+#if (NGX_HTTP_LUA_KONG)
+    ngx_http_lua_kong_set_grpc_authority(r, &ctx->host);
+#endif
+
     /* :method header */
 
     if (r->method == NGX_HTTP_GET || r->method == NGX_HTTP_POST) {

```

## Overview

Source code file.

## Components

*No major components*

## Dependencies

*No dependencies found*

## Notes

- Generated: 2025-11-15T12:43:32.305463Z

---
*Auto-generated documentation*
