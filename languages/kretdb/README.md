# KretDB (`.kdb`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Windows Lab (`FC05-02`) — full production acceptance remains open; storage format & ABI are **NOT FROZEN**.

| Property | Value |
| --- | --- |
| **Language / Technology** | KretDB |
| **Primary extension** | `.kdb` *(sidecars: `.kdb-wal`, `.kdb-lock`, `.kdb-tmp`, `.kdb-wal-tmp`)* |
| **Catalog group** | Data |
| **Maturity tier** | Windows Lab |
| **Runtime technology** | Native Rust engine (`kdb-engine`, `kdb-abi`, `kdb-foundation`, `kdql`) + C#/.NET host & FFI (`KretDB.Host`, `KretDB.Interop`, `KretDB.KcsExchange`) |
| **Works with** | `KDQL`, `KretMapping` *(planned)*, `KretTemp` *(planned)*, `KretPolicy` |

---

## Purpose

KretDB is KretOS's local, crash-resilient transactional database engine with a write-ahead log (WAL) and KCS access-control integration, designed to store telemetry, plugin state, and typed tables without an external database server.

All schema definitions, writes, transactions, and queries against `.kdb` files are expressed in **[`KDQL`](../kdql/README.md)**.

---

## Verified in Windows Lab (`FC05-02`)

- **Transactions & WAL crash recovery (`kdb-data/1`, `kdb-wal/1`):**
  - `BEGIN TRANSACTION` / `COMMIT` / `ROLLBACK` verified end-to-end (`KDB-E2E-01`..`07`).
  - Commit is acknowledged only after WAL `write` + `sync_data` (`FlushFileBuffers`).
  - Crash recovery replays committed WAL records after the checkpoint LSN, discards torn WAL tails (`discarded_bytes`), and drops uncommitted sessions.
  - Exclusive OS file lock (`.kdb-lock`) enforces one runtime per database file; atomic checkpoints write `.kdb-tmp` + `sync_all` + `rename`.
- **Page integrity verification:**
  - 4096-byte pages (`KRETDB01` header, format version `1`) with CRC-32C checksums on header and data pages, tree catalog, and B+ tree structure checks.
  - Corrupted data pages are refused on open (`KDQL-0506`) instead of silently reading corrupt state.
- **KCS typed exchange (`KretDB.KcsExchange`):**
  - Canonical table export and import scoped by KCS grants (`lab.data.read` / `lab.data.write`) with UUID-tracked durable receipts and SHA-256 payload verification, preventing duplicate imports on retry.
- **Authorization & revocation:**
  - Separate `OPEN`, `READ`, `WRITE`, and `trusted_migration` (DDL) contexts; revoking a session mid-transaction prevents `COMMIT` (`KDQL-0404` / `A_CONTEXT`).
- **Additional Lab tests:**
  - Windows CNG encryption and TTL tests exist in the FC05-02 Lab test suites (`kdb-abi/tests/encryption.rs`, `KretDB.Interop/TtlInterop.cs`, `Verify-CLAUDE-DB02Encryption.ps1`), while `KDB-STORAGE-FORMAT-1.md` notes that full frozen storage-format encryption and bounded buffer management remain open.

## What Remains Open

- Owner freezing of `KDB-STORAGE-FORMAT-1` and `KDB-ABI-1` (`NOT FROZEN`).
- Full production engine acceptance and long-duration load qualification.
- Bounded buffer manager (the Lab engine keeps the working B+ tree set in memory between checkpoints).
- Service-host IPC/RPC transport profiles (`PR-06`/`PR-07`) and multi-machine synchronization.

---

## Verified Storage & DDL Model (FC05-02)

### Database Files

| File | Role |
| --- | --- |
| `<db>.kdb` | `kdb-data/1` data image (4096-byte pages, magic `KRETDB01`, version `1`) |
| `<db>.kdb-wal` | `kdb-wal/1` write-ahead log (24-byte header, magic `KDBWAL01`) |
| `<db>.kdb-lock` | Exclusive OS lock (`File::try_lock`) |
| `<db>.kdb-tmp`, `<db>.kdb-wal-tmp` | Atomic checkpoint staging files |

### Supported Table Models (via KDQL DDL)

1. **`USING MODEL RELATIONAL`** — supports `PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `DEFAULT`, `FOREIGN KEY ... REFERENCES`, `CHECK`, secondary indexes (`CREATE INDEX ... ON ...`), `ON CONFLICT (...) DO UPDATE`, and `RETURNING`.
2. **`USING MODEL PARTITIONED`** — supports nested partition + clustering keys (`PRIMARY KEY ((partition_cols...), clustering_cols...)`) and `WITH CLUSTERING ORDER BY (col [ASC|DESC], ...)`.

### Key Limits (FC05-02)

- Primary key encoded size: max **2048 bytes**.
- Trees per database header catalog: max **201**.
- Unbounded `TEXT` / `BLOB` value size: max **16 MiB**.
- `VARCHAR(n)`: `1 <= n <= 65535` Unicode scalar values.
- `DECIMAL(p, s)`: `1 <= p <= 38`, `0 <= s <= p`.

---

## Verified Examples (MIT License)

- [`examples/kretdb/schema_and_transactions.kdql`](../../examples/kretdb/schema_and_transactions.kdql) — Verified `RELATIONAL` and `PARTITIONED` table schemas, index creation, and `BEGIN TRANSACTION` / `COMMIT` transfer extracted from `KretDB/native/kdb-engine/tests/e2e.rs`.
