# KDQL (`.kdql`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Windows Lab (`FC05-02`) — full query scope and final specification conformance remain open.

| Property | Value |
| --- | --- |
| **Language** | KDQL (`1.0` Lab subset) |
| **Primary extension** | `.kdql` |
| **Catalog group** | Data |
| **Maturity tier** | Windows Lab |
| **Runtime technology** | Rust (`kdql` crate: lexer, parser, semantic analyzer, evaluator) + typed C#/.NET exchange layer |
| **Works with** | `KretDB`, `KretUI` *(partial Lab)*, `KretScript` |

---

## Purpose

KDQL is the query, schema, and manipulation language for **KretDB**. It enforces strict static typing (no implicit conversions), separates named typed parameters from query text, and supports exact fixed-point decimal arithmetic.

---

## Verified in Windows Lab (`FC05-02`)

- **113 conformance vectors** passing against the storage-independent frontend (`kdql/tests/conformance.rs`).
- **Strict 10-type system** with explicit `CAST(expr AS type)` only along the approved cast matrix (no implicit type coercion).
- **Named typed parameters** (`:param_name`), normalized to lowercase, with a single consistent type inferred per parameter name (`T_PARAM` on conflict) and values passed out-of-band in `kdb-row/1`.
- **Relational & Partitioned DDL, DML, and queries** executed against recovered `.kdb` files:
  - `CREATE TABLE ... USING MODEL RELATIONAL | PARTITIONED`, `CREATE INDEX`
  - `SELECT` (`DISTINCT`, `INNER JOIN ... ON`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `OFFSET`)
  - `INSERT ... ON CONFLICT (...) DO UPDATE SET ... RETURNING ...`, `UPDATE`, `DELETE`
  - `BEGIN TRANSACTION`, `COMMIT`, `ROLLBACK`, `BEGIN BATCH ... APPLY BATCH`
- **Exact decimal `AVG`** using a fixed-memory 6-limb accumulator (`exact_average.rs`) on `DECIMAL(38, s)` without floating-point drift.

## What Remains Open

- Broader SQL-family join types (`LEFT`/`RIGHT`/`FULL OUTER JOIN`, subqueries, CTEs) and full final specification closure.
- Query optimizer for very large local datasets.

---

## Verified Lexical & Syntactic Rules (FC05-02)

Extracted directly from `KretDB/native/kdql/src/{lexer.rs,ast.rs,types.rs}`:

### Encoding, Comments & Identifiers

- Input must be valid **UTF-8**; an optional UTF-8 BOM is allowed only at byte offset `0`.
- Comments: `-- line comment` and `/* block comment */` (non-nested).
- Unquoted identifiers: ASCII `[A-Za-z_][A-Za-z0-9_]*`, normalized to lowercase, max **128 characters**.
- Quoted identifiers: `"exact name"` (doubled `""` to escape `"`, no `\0`, `\r`, `\n`, non-empty, max **128 characters**).
- Named parameters: `:name` (unquoted identifier rules, normalized to lowercase, max **128 characters**).

### The 10 Approved Data Types

| Type | Representation / Constraints |
| --- | --- |
| `INT` | 32-bit signed integer (`i32`) |
| `BIGINT` | 64-bit signed integer (`i64`) |
| `DECIMAL(p, s)` | Exact `i128` decimal; `1 <= p <= 38`, `0 <= s <= p` |
| `BOOLEAN` | `TRUE` / `FALSE` |
| `TEXT` | Unbounded UTF-8 text (up to 16 MiB) |
| `VARCHAR(n)` | UTF-8 text limited to `n` Unicode scalar values (`1 <= n <= 65535`); shares comparison family with `TEXT` |
| `UUID` | 16-byte identifier; literal `UUID 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'` |
| `DATE` | Proleptic Gregorian `0001-01-01`..`9999-12-31`; literal `DATE 'YYYY-MM-DD'` |
| `TIMESTAMP` | UTC instant in microseconds; literal `TIMESTAMP 'YYYY-MM-DDTHH:MM:SSZ'` (requires `Z` or `+-HH:MM`) |
| `BLOB` | Binary bytes (up to 16 MiB); literal `X'...'` (even number of hex digits); equality only (not orderable or keyable) |

`NULL` represents the absence of a value (not an 11th type).

### Literals & Operators

- **Numbers:** `0 | [1-9][0-9]*` with optional `.digits`. Leading zeros (e.g., `01`) and scientific exponents (e.g., `1e3`) are **rejected**.
- **Strings:** single-quoted `'...'` with `''` escaping `'`.
- **Operators:** `+`, `-`, `*`, `/`, `%`, `=`, `<>`, `!=`, `<`, `<=`, `>`, `>=`, `AND`, `OR`, `NOT`, `IS [NOT] NULL`, `[NOT] IN (...)`, `[NOT] BETWEEN ... AND ...`, `[NOT] LIKE ...`.
- **Built-in expression forms:** `CAST(e AS type)`, `EXTRACT(field FROM e)`, `CURRENT_TIMESTAMP`, function calls including aggregates (`COUNT(*)`, `SUM`, `MIN`, `MAX`, `AVG`).

### Reserved Keywords (`KDQL-LEX-1.0`)

`AND`, `APPLY`, `AS`, `ASC`, `BATCH`, `BEGIN`, `BETWEEN`, `BIGINT`, `BLOB`, `BOOLEAN`, `BY`, `CAST`, `CHECK`, `CLUSTERING`, `COMMIT`, `CONFLICT`, `CREATE`, `CURRENT_TIMESTAMP`, `DATE`, `DECIMAL`, `DEFAULT`, `DELETE`, `DESC`, `DISTINCT`, `DO`, `EXTRACT`, `FALSE`, `FOREIGN`, `FROM`, `GROUP`, `HAVING`, `IN`, `INDEX`, `INNER`, `INSERT`, `INT`, `INTO`, `IS`, `JOIN`, `KEY`, `LIKE`, `LIMIT`, `MODEL`, `NOT`, `NULL`, `OFFSET`, `ON`, `OR`, `ORDER`, `PARTITIONED`, `PRIMARY`, `REFERENCES`, `RELATIONAL`, `RETURNING`, `ROLLBACK`, `SELECT`, `SET`, `TABLE`, `TEXT`, `TIMESTAMP`, `TRANSACTION`, `TRUE`, `UNIQUE`, `UPDATE`, `USING`, `UUID`, `VALUES`, `VARCHAR`, `WHERE`, `WITH`.

---

## Verified Examples (MIT License)

- [`examples/kdql/queries_and_aggregates.kdql`](../../examples/kdql/queries_and_aggregates.kdql) — Verified `SELECT`, `INNER JOIN`, `GROUP BY`, `ORDER BY`, aggregates, named parameters, and `ON CONFLICT ... RETURNING` statements extracted from `KretDB/native/kdb-engine/tests/e2e.rs`.
- [`examples/kretdb/schema_and_transactions.kdql`](../../examples/kretdb/schema_and_transactions.kdql) — Verified DDL and transactional statements.
