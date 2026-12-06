# MCPHub

> Package any tool once. Expose it as an MCP server — the way you choose.

MCPHub is a self-hosted gateway for the [Model Context Protocol](https://modelcontextprotocol.io). It lets you collect tools from existing MCP servers, REST APIs, CLIs, and scripts, then expose **only the tools a user picks** as their own clean, dedicated MCP endpoint.

One catalog of tools. Many tailored endpoints. No copying configs, no leaking credentials, no flooding a model with tools it never needs.

> **Status:** design stage. The behavior described here is the intended scope; the implementation is just getting started.

---

## The problem

Every new MCP server brings its own configuration file, transport, auth scheme, and tool names. As the ecosystem grows, so does the friction:

- **Tool sprawl** — valuable tools live across dozens of servers and clients.
- **Context bloat** — exposing every tool to a model makes tool selection worse, not better.
- **Duplicated credentials** — every client needs every secret for every server.
- **No composition** — combining a GitHub tool, an internal API, and a shell command means managing three connections.
- **No control** — it is hard to say "this user may use *these* five tools, and nothing else."

MCPHub solves this by separating **where tools come from** from **how they are exposed**.

## How it works

1. **Import** — MCPHub connects to tool sources and indexes their tools with schemas and metadata.
2. **Package** — users assemble named collections of exactly the tools they want, optionally renamed or re-described for their workflow.
3. **Expose** — each collection becomes an MCP server with its own transport, authentication, and policy.
4. **Route** — MCPHub proxies each call to the original tool, injecting secrets and logging the invocation.

Each client connects to only the endpoint it needs:

```json
{
  "mcpServers": {
    "research": {
      "url": "http://localhost:8765/mcp/research",
      "headers": {
        "Authorization": "Bearer ${MCPHUB_TOKEN}"
      }
    }
  }
}
```

## Core concepts

| Concept | Meaning |
| --- | --- |
| **Tool** | A single callable action with an input schema, backed by a source. |
| **Catalog** | The searchable index of every tool MCPHub knows about. |
| **Collection** | A user-defined set of tools (e.g. `research`, `dev`) — the unit of exposure. |
| **Endpoint** | An MCP server that serves one collection over a chosen transport. |
| **Policy** | Rules applied to a collection or endpoint: access, rate limits, approval, redaction. |

## Features

### Tool sources
- Proxy existing MCP servers over stdio, Streamable HTTP, or SSE.
- Import REST APIs from an OpenAPI specification.
- Wrap CLI commands and local scripts as typed tools.
- Register custom tools in code with a JSON Schema input.

### User-chosen exposure
- Browse and search the catalog from a web UI or CLI.
- Pin exactly which tools go into a collection — with `*` wildcards to keep it maintainable.
- Rename tools and override descriptions to match a workflow.
- Preview the exact tool list and schemas a client will see before publishing.

### MCP endpoints
- One endpoint per collection, namespaced under `/mcp/<collection>`.
- Transports: stdio, Streamable HTTP, and SSE.
- Support for multiple protocol versions.
- Hot reload when a collection changes — no client restart.
- Health checks and a machine-readable manifest of exposed tools.

### Security and control
- Per-user API keys or OAuth in front of each endpoint.
- Secrets stored in the OS keychain, environment, or an external vault — never in prompts or tool responses.
- Allow/deny lists on both source tools and endpoints.
- Per-endpoint rate limits, timeouts, and call budgets.
- Human approval mode for sensitive tools (writes, deletes, shell).
- Redaction of secrets and sensitive values in logs.

### Operations
- Structured logs for every tool call: caller, tool, duration, status, redacted arguments.
- OpenTelemetry traces and metrics.
- Zero-downtime config reloads.
- Single binary / Docker image, runs locally or self-hosted.

## Quick start (planned)

```bash
# Install (planned)
npm install -g @mcphub/cli

# Start the hub with a config directory
mcphub serve ./test-config

# List imported tools
mcphub tools list

# Create a collection interactively
mcphub collections create research --pick github-search-repos,fetch-url
```

See [`tools.md`](tools.md) for tool configuration, [`auth.md`](auth.md) for HTTP auth, and [`test-config/`](test-config/) for examples.

## License

MIT (to be added with the first implementation).
