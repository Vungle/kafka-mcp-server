# ADR-004: STDIO as Primary Transport

## Status
Accepted

## Context
MCP supports multiple transports: STDIO (stdin/stdout JSON-RPC), HTTP with Server-Sent Events (SSE), and WebSocket. Need to choose which to implement first.

## Decision
STDIO transport first, implemented via `server.ServeStdio(s)` in `mcp/server.go`. Selected via `MCP_TRANSPORT=stdio` (default).

Reasons:
1. **MCP standard default** — STDIO is the canonical MCP transport, supported by all MCP clients.
2. **Claude Desktop compatible** — Claude Desktop launches MCP servers as subprocesses communicating over STDIO.
3. **Simple deployment** — No network ports, no TLS termination, no CORS. Just a binary that reads stdin and writes stdout.
4. **Process lifecycle** — Signal handling (SIGINT, SIGTERM) in `cmd/main.go` provides graceful shutdown.

HTTP/SSE transport is stubbed in `mcp/server.go` Start() but returns `fmt.Errorf("HTTP transport not yet implemented")`.

## Consequences
- The server runs as a subprocess, not a standalone network service. Deployment is via Claude Desktop config or MCP CLI tools.
- Logging goes to stderr (via `slog.NewJSONHandler(os.Stderr, nil)`) to avoid contaminating the STDIO MCP protocol stream on stdout.
- No concurrent client support — STDIO is inherently single-client.
- When HTTP transport is added, it will need SSE for server-to-client streaming, and the `Start()` function will route based on `cfg.MCPTransport`.

## Key Files
- `mcp/server.go` — Transport switching in Start(), JSON logging to stderr
- `cmd/main.go` — Signal handling, transport config logging
- `config/config.go` — MCP_TRANSPORT env var (default: "stdio")
