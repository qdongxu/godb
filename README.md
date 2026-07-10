# GoDB

A pure-Go SQL database inspired by MySQL, built for time-series workloads.

## Goals

- Single-threaded, ACID-compliant SQL engine
- B+ Tree indexing with on-disk persistence
- WAL (Write-Ahead Logging) for crash recovery
- Support for common SQL syntax and aggregation operators (MAX, MIN, COUNT, SUM, AVG)
- Transaction consistency without MVCC or concurrency
- Designed for time-series data: ordered inserts, range queries, minimal random updates

## Architecture

```
godb/
├── cmd/godb/        CLI entry point
├── pkg/
│   ├── sql/         Lexer, parser, AST
│   ├── storage/     Page manager, B+ Tree, WAL, storage engine
│   ├── execution/   Query planner and executor
│   ├── transaction/ Transaction manager (single-threaded)
│   ├── catalog/     Table metadata
│   └── types/       Data type definitions
└── internal/util/   Common utilities
```

## Features

| Feature | Status |
|---------|--------|
| SQL parser (CREATE, INSERT, SELECT, UPDATE, DELETE, DROP) | In Progress |
| B+ Tree index | In Progress |
| WAL + crash recovery | In Progress |
| Transactions (BEGIN, COMMIT, ROLLBACK) | In Progress |
| Aggregation operators | Planned |
| Time-series optimization | Planned |
| GORM driver | In Progress |

## Quick Start

```bash
go build ./cmd/godb
./godb

# Interactive SQL shell
> CREATE TABLE events (id INTEGER PRIMARY KEY, ts TIMESTAMP, name TEXT, value FLOAT);
> INSERT INTO events VALUES (1, '2026-07-10 12:00:00', 'cpu', 0.85);
> SELECT * FROM events WHERE ts >= '2026-07-10' ORDER BY ts;
```

## Design Principles

1. **Durability first**: A successful transaction commit guarantees data is on disk.
2. **Simplicity**: Single-threaded execution eliminates lock complexity.
3. **Time-series friendly**: Optimized for append-heavy, range-query workloads.
4. **T-scale data**: Page-based storage with B+ Tree keeps tree height bounded.

## License

MIT License
