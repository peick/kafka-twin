# Change Log

## 1.0.0 - 2026-12-27

Initial release of kafka-twin.

- Replicate Kafka topics between clusters while preserving partition numbers and offsets.
- Verify replicated records and initialize an empty twin at the source’s earliest retained offsets.
- Monitor replication progress with Prometheus metrics.
