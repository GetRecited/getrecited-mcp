---
name: getrecited-read-api
description: Use when a user wants to read their authorized GetRecited tracked brands, sampled visibility or recent scan status through the API or MCP.
---

# GetRecited read API

Read [the public OpenAPI contract](https://getrecited.com/openapi.json) and [authentication](https://getrecited.com/auth.md) before an integration. The API is read-only. It never starts scans, publishes content or guarantees rankings.

Use a workspace API key or its OAuth client_credentials token from the caller's secret store. Never ask for a secret in chat or include it in source, tool output or issue reports. An administrator provisions the key in Settings → Developer. Grant only `read:brands`, `read:visibility`, `read:scans`, `read:sources` or `read:reports` needed for this task. An existing account and its entitlements determine access; do not promise automatic signup.

For REST, send `Authorization: Bearer <credential>` to `https://getrecited.com/api/v1`. For Streamable HTTP MCP, connect to `https://getrecited.com/mcp`, initialize and discover the available tools. Tools are filtered by the caller's effective scopes. No interactive authorization_code flow is provided.

1. Use `list_tracked_brands` or `GET /api/v1/brands`, with `read:brands`, to obtain the tracked brand. The returned `id` is the **workspace brand ID**. The separate `brand_id` is a registry ID and is not the visibility path parameter.
2. Use `get_brand_visibility` or `GET /api/v1/brands/{workspace_brand_id}/visibility?days=30`, with `read:visibility`, for daily rows; days must be 1–90. Rows are sampled legacy measurements. Preserve dates, sample counts and interval context; do not claim complete v2 metrics or infer causation from a before/after change.
3. Use `list_recent_scans` or `GET /api/v1/scans?limit=20`, with `read:scans`, for scan status; limit must be 1–100. Do not interpret status retrieval as starting collection.
4. Use `list_cited_sources`, with `read:sources`, for the domains the workspace's answers cite for one `workspace_brand_id`, with how many answers cite each; days must be 1–90 and limit 1–100. It is an MCP tool only: getrecited.com serves no REST request for it.
5. Use `list_reports`, with `read:reports`, for the workspace's frozen reports that have not expired, and `get_report`, with `read:reports`, for one report by its `report_id`, as it was taken. Both are MCP tools only: getrecited.com serves no REST request for them.

401 means invalid, revoked, expired or wrong-kind credentials. Follow the WWW-Authenticate resource_metadata hint. 403 means missing scope; request an administrator's scoped replacement. 404 means unavailable in this workspace, even if an object exists elsewhere. 422 requires correcting typed parameters. 429 requires waiting for Retry-After. Stop and report a persistent 503 rather than retrying indefinitely. Include the error code and request_id when available, never the credential.

The [official SDKs and CLI](https://getrecited.com/developers.md) support isolated loopback development via an operator-supplied base URL. Do not create or mutate production data to test a read integration.
