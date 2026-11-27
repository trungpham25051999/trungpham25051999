# Hi, I'm Trung Pham 👋

**C/C++ engineer focused on Linux systems, networking and distributed data pipelines.**

I like problems where correctness and performance meet: non-blocking I/O, memory ownership,
delivery guarantees under failure, and making every claim backed by a test or a measurement.

## 🚀 Featured project — NexStream

A C++20 distributed telemetry platform, split into independent repositories with Clean/Hexagonal
architecture, pinned versioned contracts and CI (Debug, Release, ASan/UBSan).

```
Agent ──TCP + length-prefixed Protobuf──► HAProxy (TLS 1.3) ──► epoll Gateway ──► Kafka/Redpanda
  │ SQLite durable queue                                 │ PostgreSQL auth        ├──► ClickHouse ──► Query API
  └────────── ACK only after Kafka delivery report ◄─────┘                        └──► Processor ──► alerts / DLQ
```

| Repository | What it shows |
|---|---|
| [nexstream-starter](https://github.com/trungpham25051999/nexstream-starter) | System overview, architecture, roadmap |
| [nexstream-ingest](https://github.com/trungpham25051999/nexstream-ingest) | epoll reactor, incremental frame decoder, async Kafka producer, bounded buffers/backpressure, async PostgreSQL auth |
| [nexstream-publisher](https://github.com/trungpham25051999/nexstream-publisher) | Nonblocking TCP/TLS client, SQLite WAL durable queue, retry with backoff, `/proc` metrics agent |
| [nexstream-processor](https://github.com/trungpham25051999/nexstream-processor) | Kafka consumer group, pure-domain anomaly rules, at-least-once + DLQ, rebalance hardening |
| [nexstream-query](https://github.com/trungpham25051999/nexstream-query) | Read-only HTTP API over ClickHouse with bounded, whitelisted queries |
| [nexstream-contracts](https://github.com/trungpham25051999/nexstream-contracts) | Versioned Protobuf wire protocol, golden vectors, installable CMake package |
| [nexstream-deploy](https://github.com/trungpham25051999/nexstream-deploy) | Docker Compose stack, ClickHouse/PostgreSQL schemas, E2E tests, ADRs |

## 🛠️ Tech

- **Languages:** C++20 · C · Python (test tooling) · SQL · Bash
- **Systems:** Linux, epoll, nonblocking sockets, eventfd, RAII ownership, thread pools
- **Data & messaging:** Kafka / Redpanda (librdkafka), Protobuf, ClickHouse, PostgreSQL (libpq), SQLite
- **Tooling:** CMake, GCC/Clang, AddressSanitizer/UBSan, CTest, GitHub Actions, Docker Compose, HAProxy/TLS

## 📌 How I work

- Design first: ADRs, interface contracts and explicit failure semantics before code.
- Small, test-backed increments; positive **and** failure-path tests.
- No unmeasured claims — benchmarks and status pages say *not run* until they are.
