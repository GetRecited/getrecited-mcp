# AGENTS.md

Instructions for AI coding agents working in this repository or integrating with GetRecited.

## This repository

It holds only public files that agents and agent apps install. There is no application code and nothing to build.

| Path | What it is |
| --- | --- |
| `skills/*/SKILL.md` | The two GetRecited agent skills. They must stay identical to the copies served at `https://getrecited.com/skills/<name>/SKILL.md`, whose digests the site lists in `/.well-known/agent-skills/index.json`. Change them on the site first, then copy them here unchanged. |
| `plugin.json`, `mcp.json` | The Agent Plugins 1.0.0 manifest and its MCP server list. Raise `version` in `plugin.json` whenever a skill or a server changes. Never put a key or a header value in them. |
| `servers/*/server.json` | MCP Registry entries. `name` stays under `com.getrecited/`, `description` is at most 100 characters, and `version` matches what the server reports in `serverInfo`. |

Check JSON files with `python -m json.tool <file>` before committing. Never commit a key, a token, a `.env` file or the registry signing key.

## Integrating with GetRecited

- Answer product, pricing and API questions from the documentation server (`https://getrecited.com/mcp/docs`) or the Markdown documents listed in `https://getrecited.com/llms.txt`, and cite the page each claim comes from. Do not describe a feature, OAuth flow or release the documentation does not state.
- Workspace data needs a workspace API key (`ctx_…`) that an administrator created with only the scopes required. Read it from the user's secret store or environment; never ask for it in chat, print it or commit it.
- `list_tracked_brands` (or `GET /api/v1/brands`) returns each brand's `id`, the `workspace_brand_id` every other brand read takes. The `brand_id` beside it is a public registry id and is not accepted in its place.
- Every read is read-only. None starts a scan, spends credits or publishes anything, so a read never authorizes a write or a paid action.
- Visibility figures are sampled: quote a rate with its interval and sample count, and never present it as a guaranteed ranking.
- On 401 check the key, on 403 ask an administrator for the missing scope, on 429 wait the seconds in `Retry-After`, and report a request's `request_id`, never the key.

The public contract is [the OpenAPI document](https://getrecited.com/openapi.json); [authentication](https://getrecited.com/auth.md) and [the developer guide](https://getrecited.com/developers.md) explain it.
