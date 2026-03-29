# ADR-002: franz-go as Kafka Client Library

## Status
Accepted

## Context
Need a Go Kafka client library that supports SASL, TLS, and the full Kafka admin protocol. Options:
1. **confluent-kafka-go** — Wraps librdkafka via CGO. Heavy dependency, cross-compilation pain.
2. **segmentio/kafka-go** — Pure Go but limited admin API support (no DescribeConfigs, limited consumer group operations).
3. **twmb/franz-go** — Pure Go, no CGO, comprehensive protocol support, built-in SASL mechanisms.

## Decision
Use `github.com/twmb/franz-go` (v1.18.1) with `github.com/twmb/franz-go/pkg/kmsg` (v1.11.2) for Kafka protocol message types.

Key usage patterns in `kafka/client.go`:

- **Client creation**: `kgo.NewClient()` with seed brokers, client ID, SASL mechanism, TLS config, consumer group options. Connectivity verified with `cl.Ping()` at startup.

- **SASL**: `pkg/sasl/plain` for PLAIN, `pkg/sasl/scram` for SCRAM-SHA-256/512. Configured in `NewClient()` via switch on `cfg.SASLMechanism`.

- **Metadata operations**: `kgo.Client.RequestSharded()` with `kmsg.MetadataRequest` for topics, brokers, partitions. Sharded means the request fans out to all brokers and aggregates responses.

- **Consumer group operations**: `kmsg.ListGroupsRequest` (sharded), `kmsg.DescribeGroupsRequest` (via `kgo.Client.Request()` which routes to coordinator), `kmsg.OffsetFetchRequest` for committed offsets, `kmsg.ListOffsetsRequest` (sharded) for log end offsets.

- **Produce**: `kgo.Client.ProduceSync()` for synchronous single-message production.

- **Consume**: `kgo.Client.PollFetches()` with `AddConsumeTopics()`. Auto-commit disabled (`kgo.DisableAutoCommit()`).

## Consequences
- No CGO dependency — simple cross-compilation and Docker builds.
- All Kafka protocol details (kmsg types, error codes via `kerr.ErrorForCode()`) are isolated in the `kafka/` package.
- `RequestSharded` pattern requires iterating shard responses and handling per-broker errors gracefully (some brokers may fail while others succeed).
- franz-go's pointer semantics for topic names in metadata responses (`*string`) require nil checks throughout.

## Key Files
- `kafka/client.go` — All franz-go usage
- `kafka/resource_types.go` — ConfigResourceType mapping to `kmsg.ConfigResourceType`
- `go.mod` — franz-go v1.18.1, kmsg v1.11.2
