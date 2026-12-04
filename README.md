# GetRecited MCP server, agent skills and plugin

[GetRecited](https://getrecited.com) measures how AI answer engines such as ChatGPT, Claude, Perplexity, Gemini and Google AI Overviews mention, describe and cite a brand. This repository holds what an AI agent or an agent app installs to work with GetRecited: two remote MCP servers, two agent skills and an Agent Plugins manifest that bundles them.

## MCP servers

Both servers run at getrecited.com over Streamable HTTP. There is nothing to install or run locally.

| Server | Address | Credential | Tools |
| --- | --- | --- | --- |
| GetRecited documentation | `https://getrecited.com/mcp/docs` | None | `search_documentation`, `get_documentation` |
| GetRecited read API | `https://getrecited.com/mcp` | A workspace API key (`ctx_…`) as a Bearer token | `list_tracked_brands`, `get_brand_visibility`, `list_recent_scans`, `list_cited_sources`, `list_reports`, `get_report` |

The documentation server answers questions about GetRecited's product, pricing, API and authentication from its public documents. The read API server reads one workspace: tracked brands, their sampled daily visibility in AI answers, scan status, the domains answers cite, and frozen reports. Every tool is read-only; none starts a scan, spends credits or changes anything. A key lists only the tools its scopes allow.

An administrator creates a key in the GetRecited dashboard under Settings → Developer. [The pricing page](https://getrecited.com/pricing) shows which plans include API access.

### Connect a client

```json
{
  "mcpServers": {
    "getrecited-docs": { "url": "https://getrecited.com/mcp/docs" },
    "getrecited": {
      "url": "https://getrecited.com/mcp",
      "headers": { "Authorization": "Bearer ctx_…" }
    }
  }
}
```

A client that starts servers over stdio can run the [`getrecited-mcp`](https://www.npmjs.com/package/getrecited-mcp) npm package instead, which forwards to the same hosted servers:

```json
{
  "mcpServers": {
    "getrecited": { "command": "npx", "args": ["-y", "getrecited-mcp"], "env": { "GETRECITED_API_KEY": "ctx_…" } },
    "getrecited-docs": { "command": "npx", "args": ["-y", "getrecited-mcp", "docs"] }
  }
}
```

The file and the field names differ between clients; every client needs the address and, for the read API, the header. In Claude Code:

```sh
claude mcp add --transport http getrecited-docs https://getrecited.com/mcp/docs
claude mcp add --transport http getrecited https://getrecited.com/mcp --header "Authorization: Bearer $GETRECITED_API_KEY"
```

Keep the key in a secret store or an environment variable, never in a repository or a chat.

## Agent skills

| Skill | Use it when |
| --- | --- |
| [getrecited-documentation](skills/getrecited-documentation/SKILL.md) | A user asks about GetRecited features, pricing, authentication or integration, and the answer must come from the official documentation |
| [getrecited-read-api](skills/getrecited-read-api/SKILL.md) | A user wants to read their own GetRecited brands, visibility, scans, cited sources or reports through the API or MCP |

Install both with:

```sh
npx skills add GetRecited/getrecited-mcp
```

The same files are served at `https://getrecited.com/skills/<name>/SKILL.md` and listed, with a SHA-256 digest of each, in [the skill index](https://getrecited.com/.well-known/agent-skills/index.json).

## Agent plugin

[`plugin.json`](plugin.json) and [`mcp.json`](mcp.json) follow [Agent Plugins](https://agent-plugins.org/specification) 1.0.0 and bundle the two skills with the two servers. No key is stored in them: the client supplies it.

## MCP Registry

[`servers/`](servers) holds the `server.json` of each server for the [official MCP Registry](https://registry.modelcontextprotocol.io), under the `com.getrecited` namespace that getrecited.com proves it owns.

## Documentation

- [GetRecited API documentation](https://getrecited.com/developers): the read API, both MCP servers, errors and rate limits
- [GetRecited API authentication](https://getrecited.com/auth): keys, scopes and OAuth client credentials
- [GetRecited agent guide](https://getrecited.com/agents): what an agent may do with and without a key
- [llms.txt](https://getrecited.com/llms.txt) and the [OpenAPI document](https://getrecited.com/openapi.json)

## Agent configuration

`AGENTS.md` is the single source of instructions for coding agents. `CLAUDE.md`, `.cursor/rules/`, `.windsurf/rules/` and `.github/copilot-instructions.md` point Claude Code, Cursor, Windsurf and GitHub Copilot at it, and `.mcp.json` connects Claude Code to the documentation server when this repository is opened.

## What is not here

The GetRecited application, its SDKs (`@getrecited/sdk` on npm, `getrecited` on PyPI), its command-line client and the `getrecited-mcp` npm package are not in this repository.

## Licence

[MIT](LICENSE)
