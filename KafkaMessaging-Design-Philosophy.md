## 🧠 Design Philosophy

`KafkaMessaging` is built with a clear purpose: to provide a resilient, developer-friendly abstraction over KafkaJS without overcomplicating the interface or hiding essential control.

### 🎯 Focused Responsibility

This library handles:
- Lifecycle management of producers, consumers, and admin clients
- Automatic tracking and cleanup of Kafka resources
- Graceful shutdown with timeout protection and detailed summary
- Topic creation and readiness utilities for integration testing
- Race-condition safe singleton producer initialization

It intentionally does **not**:
- Expose the raw Kafka instance (`getKafka()` is protected)
- Wrap every KafkaJS feature
- Impose opinionated patterns on advanced use cases

Developers retain full control over KafkaJS clients via `createAdmin()` if needed.

### 🔐 Encapsulation with Flexibility

By exposing only `createProducer`, `createConsumer`, and `createAdmin`, the library ensures:
- Safe resource tracking
- Clean shutdown behavior
- Reduced risk of memory leaks or unmanaged connections

Advanced users can still access KafkaJS features directly through the returned clients, but are encouraged to follow the lifecycle-aware methods provided.

The `onError` callback in `subscribe()` gives developers control over error handling without imposing a specific strategy (retry, DLQ, etc.).

### 🧪 Built for Real-World Testing

The library includes:
- `createTopic()` for dynamic topic setup
- `waitForTopicReady()` for metadata propagation
- Integration test compatibility with Docker-based Kafka brokers
- Mock-friendly design with clear public API boundaries

This makes it ideal for both production and CI environments.

### 🛠 Extendable, Not Overengineered

Rather than wrapping every KafkaJS method, `KafkaMessaging` focuses on the 90% use case: reliable message flow with clean lifecycle boundaries. Features like `publishBatch()` and `fetchTopicOffsets()` were added based on real-world needs, not speculation. Developers are free to extend or compose it as needed.