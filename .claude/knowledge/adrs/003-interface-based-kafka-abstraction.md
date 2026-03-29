# ADR-003: Interface-Based Kafka Abstraction

## Status
Accepted

## Context
MCP tool and resource handlers need Kafka operations, but coupling them directly to franz-go would make testing difficult and create tight dependency on a specific client library.

## Decision
Define a `KafkaClient` interface in `kafka/interface.go` with all Kafka operations:

```go
type KafkaClient interface {
    ProduceMessage(ctx context.Context, topic string, key, value []byte) error
    ConsumeMessages(ctx context.Context, topics []string, maxMessages int) ([]Message, error)
    ListTopics(ctx context.Context) ([]string, error)
    ListBrokers(ctx context.Context) ([]string, error)
    DescribeTopic(ctx context.Context, topicName string) (*TopicMetadata, error)
    ListConsumerGroups(ctx context.Context) ([]ConsumerGroupInfo, error)
    DescribeConsumerGroup(ctx context.Context, groupID string, includeOffsets bool) (*DescribeConsumerGroupResult, error)
    DescribeConfigs(ctx context.Context, resourceType ConfigResourceType, resourceName string, configKeys []string) (*DescribeConfigsResult, error)
    GetClusterOverview(ctx context.Context) (*ClusterOverviewResult, error)
    StringToResourceType(resourceTypeStr string) (ConfigResourceType, error)
    Close()
}
```

The concrete `kafka.Client` struct (wrapping `*kgo.Client`) implements this interface with a compile-time check: `var _ KafkaClient = (*Client)(nil)`.

All MCP registration functions accept `kafka.KafkaClient` (the interface), not `*kafka.Client` (the concrete type). In `cmd/main.go`, the concrete client is explicitly cast: `var kafkaInterface kafka.KafkaClient = kafkaClient`.

## Consequences
- MCP handlers can be tested with mock KafkaClient implementations without needing a running Kafka cluster.
- franz-go types (`kgo`, `kmsg`, `kerr`) are completely isolated inside `kafka/client.go` — no MCP code imports franz-go.
- Domain types (`Message`, `TopicMetadata`, `ConsumerGroupInfo`, etc.) are defined in `kafka/client.go` with JSON tags for direct serialization in tool responses.
- `ConfigResourceType` enum in `kafka/resource_types.go` wraps `kmsg.ConfigResourceType` values, keeping the abstraction boundary clean.
- Adding a new Kafka operation requires: (1) add to interface, (2) implement in client.go, (3) wire into appropriate MCP handler.

## Key Files
- `kafka/interface.go` — Interface definition + compile-time check
- `kafka/client.go` — Implementation + domain types
- `kafka/resource_types.go` — ConfigResourceType abstraction
- `cmd/main.go` — Interface cast and wiring
