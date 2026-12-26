<p align="center"><picture><source media="(max-width: 767px)" srcset="docs/assets/banner-phone.svg"><img src="docs/assets/banner.svg" width="100%" alt="Axiom: A Redis-compatible server on a single event loop. Java 24, NIO, RESP, no framework."></picture></p>

Axiom is an in-memory data store that speaks the Redis protocol, written from scratch in about 15,000 lines of Java. Point `redis-cli` or `redis-benchmark` at it and they work. I built it to understand what Redis does between reading a socket and answering it: framing, dispatch, data structures, blocking clients, transactions and replication.

It started as the [CodeCrafters](https://codecrafters.io/challenges/redis) Redis challenge. I wanted to do it completely on my own, so after a while I left the challenge behind and built the rest without it.

**On a laptop, with 50 clients:** 81,301 `GET`/s and 68,027 `SET`/s, with 99% of requests answered within 2.1 ms and 3.1 ms.

[How it works](#how-it-works) · [Commands](#commands) · [Benchmark](#benchmark) · [Run it](#run-it) · [Limits](#limits) · [Docs](#docs)

## Highlights

- **One thread, no command locks between clients.** A single NIO selector accepts connections, reads requests and runs commands, so two commands never interleave.
- **44 commands** across strings, lists, sorted sets, streams, geo, pub/sub, transactions and replication.
- **Blocking reads without blocking the server.** `BLPOP` and `XREAD BLOCK` park the client, and the write that adds data wakes the one that waited longest.
- **Optimistic transactions.** `WATCH` marks keys, and `EXEC` returns null if any of them changed.
- **Replication over the real handshake.** Replicas connect with `PING`, `REPLCONF` and `PSYNC`, then receive writes as a stream. `WAIT` blocks until enough replicas confirm.
- **Observable.** Prometheus metrics, health and server info over HTTP.

## How it works

```mermaid
flowchart LR
    C["Clients<br/>redis-cli"] -->|RESP| S["NIO selector<br/>one thread"]
    S --> P[ProtocolParser]
    P --> D[CommandDispatcher]
    D -->|inside MULTI| Q["Transaction queue"]
    Q -->|EXEC| X[Command]
    D --> X
    X --> ST[("StorageService<br/>typed repositories")]
    ST -->|key changed| E["Wake blocked clients<br/>invalidate WATCH"]
    X --> A["Append-only file"]
    X --> R["Replica stream"]
    X -->|response| S
```

1. **Read.** The selector reports a readable socket, and its bytes go into that connection's buffer.
2. **Parse.** `ProtocolParser` turns a RESP array into command arguments.
3. **Dispatch.** `CommandDispatcher` looks the name up in a registry and validates the arguments. It then checks whether the client is in pub/sub mode or inside `MULTI`.
4. **Execute.** Each command is its own class. It works on `StorageService`, which sends the call to the repository for that type.
5. **Spread.** A changed key wakes blocked clients and invalidates transactions that watched it. Writes are also appended to the log if that is on.

### Data structures

| Type | Backed by | Why |
|---|---|---|
| List | `QuickList`: linked nodes of 64 slots, filled from the middle | Pushing and popping at both ends without shifting elements |
| Sorted set | `QuickZSet`: a score-ordered skip list plus a member-to-score map | Ordered ranges, and direct lookup of one member's score |
| Geo | The sorted set, with longitude and latitude interleaved into the score | Radius search reuses ordered ranges |
| Stream | Entries ordered by `time-sequence` ID | Range reads, and "everything after this ID" |

### Transactions

`TransactionManager` keeps an index from each watched key to the clients watching it. When a key changes, only those clients are marked invalid, so `EXEC` does not need to compare versions.

### Replication

```mermaid
sequenceDiagram
    participant R as Replica
    participant P as Primary
    R->>P: PING
    R->>P: REPLCONF listening-port, capa
    R->>P: PSYNC ? -1
    P-->>R: FULLRESYNC id offset, then an RDB payload
    loop every replicated write
        P-->>R: command
    end
    P->>R: REPLCONF GETACK
    R-->>P: REPLCONF ACK offset
```

The primary tracks an offset for each replica, which is how `WAIT` knows how many have caught up. [Limits](#limits) lists what is not replicated yet.

## Commands

| Area | Commands |
|---|---|
| Strings | `GET`, `SET` (with `PX`), `INCR`, `DECR` |
| Lists | `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LLEN`, `LRANGE`, `BLPOP` |
| Sorted sets | `ZADD`, `ZRANGE`, `ZRANK`, `ZSCORE`, `ZCARD`, `ZREM` |
| Streams | `XADD`, `XRANGE`, `XREAD` (with `BLOCK`) |
| Geo | `GEOADD`, `GEODIST`, `GEOPOS`, `GEOSEARCH` |
| Pub/Sub | `PUBLISH`, `SUBSCRIBE`, `UNSUBSCRIBE`, `PSUBSCRIBE`, `PUNSUBSCRIBE` |
| Transactions | `MULTI`, `EXEC`, `DISCARD`, `WATCH`, `UNWATCH` |
| Replication | `PSYNC`, `REPLCONF`, `WAIT` |
| Server | `PING`, `ECHO`, `TYPE`, `KEYS`, `INFO`, `CONFIG`, `FLUSHALL` |

Syntax and return values: [command reference](docs/commands.md).

## Benchmark

`redis-benchmark` on localhost, 50 clients, 10,000 requests per command, 3-byte values. Raw data: [benchmark.json](benchmark.json).

| Command | Requests/s | p50 | p99 |
|---|---|---|---|
| `RPOP` | 93,458 | 0.27 ms | 0.81 ms |
| `PING` | 86,957 | 0.28 ms | 0.70 ms |
| `GET` | 81,301 | 0.28 ms | 2.10 ms |
| `LPOP` | 79,365 | 0.29 ms | 0.70 ms |
| `RPUSH` | 70,423 | 0.33 ms | 1.81 ms |
| `ZADD` | 68,493 | 0.42 ms | 3.10 ms |
| `SET` | 68,027 | 0.42 ms | 3.10 ms |
| `INCR` | 66,667 | 0.41 ms | 2.10 ms |
| `LPUSH` | 51,813 | 0.50 ms | 3.10 ms |
| `LRANGE` | 11,765 | 2.57 ms | 14.10 ms |

It is a short run with client and server sharing one machine, so read it as a comparison between commands rather than a capacity figure. `LRANGE` is slowest because it writes many elements per reply.

## Run it

Needs JDK 24 or newer and Maven. `redis-cli` is optional.

```sh
git clone https://github.com/ankitkr-04/axiom.git
cd axiom
./run.sh start
```

The server listens on `127.0.0.1:6379`.

```sh
redis-cli SET city Bhopal
redis-cli GEOADD places 77.4126 23.2599 Bhopal 75.8577 22.7196 Indore
redis-cli GEODIST places Bhopal Indore km
```

Try a blocking read. Run the first line in one terminal and the second in another:

```sh
redis-cli BLPOP jobs 0
redis-cli RPUSH jobs "send email"
```

| Task | Command |
|---|---|
| One primary and two replicas (6379 to 6381) | `./run.sh cluster` |
| Append-only file | `./run.sh start 6379 --appendonly true --dir ./data` |
| Metrics at `localhost:8080/metrics` | `./run.sh start 6379 --http-enabled true` |
| Repeat the benchmark | `./benchmark.sh` |
| Status, logs, stop | `./run.sh status`, `./run.sh logs 6379`, `./run.sh stop-all` |

All options: [run guide](docs/run-tool-guide.md).

## Project layout

```
src/main/java
├── server/        event loop, connections, HTTP endpoints
├── protocol/      RESP parser, dispatcher, response builder
├── commands/      one class per command, grouped by type
├── storage/       repositories, expiry, append-only file, RDB
├── collections/   QuickList, QuickZSet
├── replication/   primary and replica sides of PSYNC
├── transaction/   MULTI, EXEC and WATCH
├── blocking/      parked clients and their timeouts
├── pubsub/        channels and patterns
└── metrics/       Micrometer counters
```

To add a command, extend `ReadCommand` or `WriteCommand` and register it in `CommandFactory`.

## Limits

This is a learning project, not a replacement for Redis. What it does not do:

- **Replicas start empty.** The full-sync payload is an empty RDB, so a replica only gets writes made after it connects.
- **Not every write is replicated.** `SET`, `INCR`, `DECR`, `LPUSH`, `RPUSH` and `XADD` are.
- **The append-only file restores strings, lists and sorted sets.** `DECR`, geo and stream writes are logged but skipped on restart.
- **RDB files hold strings and lists only**, and stopping the process with a signal does not write one.
- **A request must fit one 1 KB read**, and pipelined commands after the first are dropped.
- No automated tests, hashes, sets, `DEL`, `EXPIRE`, eviction, password check or TLS.

**Next:** tests for the parser and transactions, growing read buffers with pipelining, then a real snapshot in the full sync.

## Docs

[Architecture](docs/architecture.md) · [Command reference](docs/commands.md) · [Run guide](docs/run-tool-guide.md)
