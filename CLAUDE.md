# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Kafka MCP Server: A Go service that bridges Apache Kafka and LLMs via the Model Context Protocol (MCP). Built with Go 1.24, franz-go (Kafka client), and mark3labs/mcp-go (MCP SDK).

### MCP Surface

- **9 Tools** (actions): `produce_message`, `consume_messages`, `list_topics`, `list_brokers`, `describe_topic`, `list_consumer_groups`, `describe_consumer_group`, `describe_configs`, `cluster_overview`
- **4 Resources** (read-only data): `overview`, `health-check`, `under-replicated-partitions`, `consumer-lag-report` (URI scheme: `kafka-mcp://{cluster}/...`)
- **4 Prompts** (LLM guidance): `kafka_cluster_overview`, `kafka_health_check`, `kafka_under_replicated_partitions`, `kafka_consumer_lag_report`
- **Transport**: STDIO (default, MCP standard). HTTP/SSE planned but not implemented.

### Authentication & Security

- SASL auth: PLAIN, SCRAM-SHA-256, SCRAM-SHA-512
- TLS support with optional InsecureSkipVerify
- Environment variable configuration (no secrets in code)

## Build Commands

- `make build` - Build binary to `bin/kafka-mcp-server`
- `make test` - Run all tests (requires Docker for integration tests)
- `make test-no-kafka` - Run unit tests only (sets `SKIP_KAFKA_TESTS=true`)
- `make lint` - Run `go mod tidy` check + `golangci-lint`
- `make run-dev` - Run from source via `go run cmd/server/main.go`
- `make clean` - Remove build artifacts

## Project Structure

```
cmd/main.go          — Entry point: config load, client init, MCP server start
config/config.go     — LoadConfig() from env vars, Config struct
kafka/
  interface.go       — KafkaClient interface (all Kafka operations)
  client.go          — franz-go implementation of KafkaClient
  resource_types.go  — ConfigResourceType enum, conversion helpers
  client_test.go     — Integration tests (testcontainers-go)
mcp/
  server.go          — NewMCPServer(), Start() with transport switching
  tools.go           — RegisterTools(): 9 MCP tools
  resources.go       — RegisterResources(): 4 MCP resources
  prompts.go         — RegisterPrompts(): 4 MCP prompts
  response_helpers.go — Shared formatting for prompts and resources
```

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `KAFKA_BROKERS` | `localhost:9092` | Comma-separated broker addresses |
| `KAFKA_CLIENT_ID` | `kafka-mcp-server` | Client ID for Kafka connections |
| `MCP_TRANSPORT` | `stdio` | Transport method (`stdio` or `http`) |
| `KAFKA_SASL_MECHANISM` | `` (disabled) | `plain`, `scram-sha-256`, `scram-sha-512` |
| `KAFKA_SASL_USER` | `` | SASL username |
| `KAFKA_SASL_PASSWORD` | `` | SASL password |
| `KAFKA_TLS_ENABLE` | `false` | Enable TLS |
| `KAFKA_TLS_INSECURE_SKIP_VERIFY` | `false` | Skip TLS cert verification |

## Key Patterns

- **Interface-based Kafka abstraction**: `kafka.KafkaClient` interface decouples MCP tools from franz-go. All Kafka operations go through this interface.
- **Registration pattern**: `RegisterTools()`, `RegisterResources()`, `RegisterPrompts()` each take the MCP server and KafkaClient, registering handlers with `s.AddTool()`, `s.AddResource()`, `s.AddPrompt()`.
- **Tools vs Resources**: Tools perform actions (produce, consume) or fetch on-demand data. Resources are read-only endpoints for cluster health/monitoring data.
- **Error handling**: Tools return `mcp.NewToolResultError()` for Kafka errors (not Go errors), keeping the MCP protocol happy.
- **franz-go `RequestSharded`**: Most metadata operations use `kgo.Client.RequestSharded()` which fans out to all brokers and aggregates results.

## Testing

- Integration tests use `testcontainers-go/modules/kafka` (requires Docker)
- Set `SKIP_KAFKA_TESTS=true` to skip integration tests in CI or local without Docker
- `config/config_test.go` tests env var loading (unit, no Docker needed)

## Dependencies (key)

- `github.com/mark3labs/mcp-go` v0.25.0 — MCP protocol SDK
- `github.com/twmb/franz-go` v1.18.1 — Kafka client (pure Go, no CGO)
- `github.com/twmb/franz-go/pkg/kmsg` v1.11.2 — Kafka protocol message types
- `github.com/testcontainers/testcontainers-go/modules/kafka` v0.37.0 — Integration test containers
- `github.com/stretchr/testify` v1.10.0 — Test assertions
