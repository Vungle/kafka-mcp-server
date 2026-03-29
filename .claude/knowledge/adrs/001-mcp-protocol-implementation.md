# ADR-001: MCP Protocol for Kafka-LLM Integration

## Status
Accepted

## Context
We need to expose Kafka cluster operations to LLMs in a structured, safe way. Options considered:
1. **REST API** — Standard HTTP endpoints. Requires custom client integration per LLM.
2. **CLI wrapper** — Shell-out to kafka-console tools. Fragile, hard to parse, no structured output.
3. **MCP (Model Context Protocol)** — Standardized protocol for LLM-tool interaction with typed tools, resources, and prompts.

## Decision
Use MCP via `github.com/mark3labs/mcp-go` (v0.25.0). The MCP surface is split into three primitives:

- **Tools** (9 total, registered in `mcp/tools.go`): Actions like `produce_message`, `consume_messages`, `list_topics`, `list_brokers`, `describe_topic`, `list_consumer_groups`, `describe_consumer_group`, `describe_configs`, `cluster_overview`. Tools take typed parameters and return JSON text via `mcp.NewToolResultText()` or errors via `mcp.NewToolResultError()`.

- **Resources** (4 total, registered in `mcp/resources.go`): Read-only monitoring data at `kafka-mcp://{cluster}/overview`, `/health-check`, `/under-replicated-partitions`, `/consumer-lag-report`. Resources return `application/json` via `mcp.TextResourceContents`.

- **Prompts** (4 total, registered in `mcp/prompts.go`): LLM-facing formatted reports — `kafka_cluster_overview`, `kafka_health_check`, `kafka_under_replicated_partitions`, `kafka_consumer_lag_report`. Prompts return markdown-formatted text with health status indicators.

## Consequences
- Tools handle both mutations (produce) and queries (list/describe) — the distinction is that resources are passive monitoring endpoints.
- All three primitives depend on the `kafka.KafkaClient` interface, keeping the MCP layer decoupled from franz-go.
- STDIO transport is the only current transport (`mcp/server.go` Start function), compatible with Claude Desktop and MCP CLI tools.
- Adding new capabilities follows a consistent pattern: define in the appropriate Register function, wire to KafkaClient methods.

## Key Files
- `mcp/server.go` — Server creation and transport start
- `mcp/tools.go` — Tool definitions and handlers
- `mcp/resources.go` — Resource definitions and handlers
- `mcp/prompts.go` — Prompt definitions and handlers
- `mcp/response_helpers.go` — Shared formatting utilities
- `cmd/main.go` — Wiring: RegisterResources, RegisterTools, RegisterPrompts
