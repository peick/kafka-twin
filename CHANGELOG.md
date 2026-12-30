# Change Log

## 1.0.1 - 2026-12-30

- Add an optional `prefix` for destination topic names. With `prefix: "alpha-"`, `orders` replicates to `alpha-orders` with the same partitions and offsets.
- Add `memoryguard` for `serve`, `catchup`, and `verify`. When enabled, a recent unexpected exit temporarily reduces buffering and padding concurrency on restart. The configured limits return automatically, and `kafka_twin_memoryguard_active` reports when reduced limits apply.

## 1.0.0 - 2026-12-27

Initial release of kafka-twin.

- Replicate Kafka topics between clusters while preserving partition numbers and offsets.
- Verify replicated records and initialize an empty twin at the source’s earliest retained offsets.
- Monitor replication progress with Prometheus metrics.
