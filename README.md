# kafka-twin

kafka-twin copies Kafka records from a source cluster to a second cluster,
the **twin**, preserving each record’s partition and offset. Topic names
stay the same by default. With `prefix: "alpha-"`, a record at offset `42`
in partition `3` of `orders` appears at offset `42` in partition `3` of
`alpha-orders` on the twin.

Consumers can use the same offsets on the twin without translation.
Consumer group commits stay on the original cluster, so save and apply
those offsets separately when switching clusters.

## Documentation and downloads

- [Documentation](https://peick.github.io/kafka-twin/) — setup, configuration, verification, and failover
- [kafka-twin executable](https://github.com/peick/kafka-twin/releases/latest/download/kafka-twin)
- [User guide (HTML)](https://github.com/peick/kafka-twin/releases/latest/download/user-guide.html) — download and open in a browser
- [All releases](https://github.com/peick/kafka-twin/releases) · [Changelog](CHANGELOG.md)

## Kafka compatibility

The replication and offset seeding tests cover these Apache Kafka versions:

| Source | Destination | Connections tested |
|---|---|---|
| 2.8.2 (ZooKeeper) | 4.4.0 (KRaft) | Plaintext |
| 3.9.2 (KRaft) | 4.4.0 (KRaft) | Plaintext |
| 4.4.0 (KRaft) | 4.4.0 (KRaft) | Plaintext, TLS, mutual TLS |

You can configure each cluster’s connection independently. TLS requires
version 1.2 or newer. kafka-twin does not support SASL.

For other version combinations, test replication on a non-production topic
and run `verify` before moving production traffic.

## Comparison with other Kafka replication tools

If your application stores `(topic, partition, offset)` in a database,
it can reuse those references on the twin after applying any topic prefix.
Synchronizing where a consumer group resumes is a separate capability.

| Tool | Deployment | Record offsets on the destination | Consumer group offsets |
|---|---|---|---|
| **kafka-twin** | Standalone executable | Same as the source | You transfer commits separately. |
| [Apache Kafka MirrorMaker 2][mm2] | Kafka Connect | Can differ | Can translate and sync offsets for groups inactive on the destination. |
| [Confluent Cluster Linking][linking] | Built into Confluent Server and Confluent Cloud | Same as the source on mirror topics | Can sync offsets for selected groups. |
| [Amazon MSK Replicator][msk] | Managed by AWS | Can differ | Can translate and sync offsets. |

To keep offsets aligned, kafka-twin writes filler records in gaps left by
compaction. Consumers on the twin should skip records with the reserved key
`__kafka_twin_filler__`.

[mm2]: https://kafka.apache.org/44/configuration/mirrormaker-configs/
[linking]: https://docs.confluent.io/platform/current/multi-dc-deployments/cluster-linking/index.html
[msk]: https://docs.aws.amazon.com/msk/latest/developerguide/msk-replicator-bidirectional-offset-sync.html

## Quick start

Make the downloaded file executable and check its version:

```sh
chmod +x kafka-twin
./kafka-twin version
```

Save this example as `twin.yaml`. Replace the broker addresses and topic
name. The example uses TLS and expects the destination topic to exist.

```yaml
source:
  brokers: [source.example.org:9093]
  tls: {enabled: true}
destination:
  brokers: [twin.example.org:9093]
  tls: {enabled: true}
topics: [orders]
replication:
  create: false
  mismatch: fail
```

To use `alpha-orders` on the twin, add `prefix: "alpha-"` alongside
`topics` or set `KAFKA_TWIN_PREFIX=alpha-`. Keep `orders` in the source
selector. Use the same prefix when checking, replicating, and verifying.

Check connectivity and review the proposed actions without writing to either
cluster:

```sh
./kafka-twin ping -c twin.yaml
./kafka-twin check-topics -c twin.yaml
```

**Allow only one writer per twin partition.** Keep application producers on
the source. Once the checks pass and you have reviewed any proposed trims,
start replication:

```sh
./kafka-twin serve -c twin.yaml --report-interval 10s
```

To compare records at matching offsets, run `verify` in another terminal
with a separate Prometheus metrics port:

```sh
KAFKA_TWIN_METRICS_LISTEN=localhost:9112 ./kafka-twin verify -c twin.yaml --report-interval 10s
```

See the user guide for topic creation, filler records, and failover steps.
kafka-twin reads uncommitted data and copies aborted records as ordinary
records. Keep consumers that require transactional visibility on the source.

## Restart after an unexpected exit

If a process runs out of memory, the next start can use smaller buffers
and fewer concurrent padding jobs. The optional [memory guard](https://peick.github.io/kafka-twin/#memoryguard)
is off by default. To enable it, add this section to `twin.yaml` and give
each instance its own persistent, writable directory:

```yaml
memoryguard:
  enabled: true
  statedir: /var/lib/kafka-twin
  grace: 10m
  updateinterval: 30s
```

`serve`, `catchup`, and `verify` track abrupt exits independently. A manual
`SIGKILL` can also trigger reduced limits. The configured limits return
automatically after the grace period. If Linux reports cgroup memory usage
of 85% or more, the guard waits for it to drop below 85%.
