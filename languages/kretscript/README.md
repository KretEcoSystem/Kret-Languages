# KretScript (`.krs`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Windows Lab — **Developer Preview** (`FC05-02`). Full VM lifecycle integration with production KretCore remains in progress.

| Property | Value |
| --- | --- |
| **Language** | KretScript |
| **Primary extension** | `.krs` |
| **Catalog group** | Core |
| **Maturity tier** | Windows Lab (Developer Preview) |
| **Runtime technology** | Custom bytecode compiler (`frontend`, `compiler`, `bytecode`, `driver`) + VM (`Rust` / `.NET` ABI host) |
| **Works with** | `KretUI` *(partial Lab)*, `KretLink` *(spec)*, `KretL`, `KDQL` |

---

## Purpose

KretScript is the deterministic, sandboxed scripting language for KretOS plugins: UI actions, calculations, event handlers, and controlled calls into authorized Core operations. It uses explicit `Result<T, E>` error handling and executes inside a managed VM under KCS permissions and execution budgets.

---

## Verified in Windows Lab (`FC05-02`)

- **End-to-end compilation to verified bytecode and VM execution** across Lab example suites (`01_hello.krs` through `13_budget.krs`, `tests_demo.krs`, multi-module `geometry/shapes.krs`).
- **Step debugging** verified in Windows Lab.
- **Language features verified in FC05-02 examples:**
  - Typed functions (`fn`), immutable/mutable bindings (`let`, `let mut`), module constants (`const`).
  - Generic `record` definitions with optional default field values and generic functions (`fn swap<A, B>(...)`).
  - Explicit error handling with `Result<T, E>` (`Ok(...)`, `Err(...)`, `.isOk()`, `.isErr()`, `.unwrap()`, `.unwrapErr()`).
  - Collections & tuples: `List<T>`, `set{...}`, tuple literals `(a, b)`, range iteration `for (i in a..b)`.
  - Multi-module `import` / `export` (`import geometry.shapes`, `import math`, `import fs`).
  - Cooperative `async fn`, `Task<T>`, and `await` on the VM scheduler.
  - KCS default-deny permission checks (e.g., `fs.readText` outside a grant is denied) and execution budget enforcement.
- **Static type checking** against external contracts (e.g., `.klink` signatures).

## What Remains Open

- Full KretScript VM lifecycle integration inside production KretCore.
- Expansion of the standard library for target plugin domains.

---

## Verified Lexical & Syntactic Rules (FC05-02)

Extracted directly from `KretScript/native/crates/frontend/src/lexer.rs` and `KretScript/examples/*.krs`:

### Encoding, Comments & Statements

- Input must be valid **UTF-8**; a leading **UTF-8 BOM is rejected** (`KRS-LEX-0001`).
- Newlines terminate statements; newlines inside `(...)` and `[...]` are suppressed.
- Comments: `// line comment` and non-nesting `/* block comment */`.
- Plain identifiers: ASCII `[A-Za-z_][A-Za-z0-9_]*`. Unicode identifiers require backtick quoting (`` `name` ``) without backticks, whitespace, control chars, or combining marks.

### Reserved Keywords (`19`)

`fn`, `let`, `mut`, `const`, `record`, `if`, `else`, `while`, `for`, `in`, `return`, `break`, `continue`, `true`, `false`, `import`, `export`, `async`, `await`.

### Literals & Operators

- **Integers (`Int64`):** decimal, `0x...` hex, `0b...` binary, with `_` digit separators (`-9223372036854775808` handled specially via `IntMinMagnitude`). Overflow is an error.
- **Floats (`Float64`):** `1.5`, `1e9`, `2.5e-3`.
- **Strings (`String`):** `"..."` with escapes `\n`, `\t`, `\r`, `\0`, `\\`, `\"`, `\u{HEX}`.
- **Booleans (`Bool`):** `true`, `false`.
- **Unit (`Unit`):** `()`.
- **Operators:** `+`, `-`, `*`, `/`, `%`, `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, `..`, `->`.

### Verified Core Types & Built-ins Observed in FC05-02 Examples

- **Types:** `Int64`, `Float64`, `String`, `Bool`, `Unit`, `List<T>`, `Result<T, E>`, `Task<T>`, user `record` types, tuples.
- **Built-in helpers & methods observed in Lab examples:** `print(...)`, `toString(...)`, `parseInt(...)`, `Ok(...)`, `Err(...)`, `.isOk()`, `.isErr()`, `.unwrap()`, `.unwrapErr()`, `.push(...)`, `.pop()`, `.len()`, `.isEmpty()`, `.slice(...)`, `.split(...)`, `set{...}` with `.add(...)`.

---

## Verified Examples (MIT License)

All examples below are copied verbatim from `RuntimeLab/KretScript/examples/` in FC05-02:

- [`examples/kretscript/01_hello.krs`](../../examples/kretscript/01_hello.krs) — Minimal `print` call.
- [`examples/kretscript/02_calculator.krs`](../../examples/kretscript/02_calculator.krs) — Expression evaluator using `List<T>`, `Result<Int64, String>`, `while`, and `for`.
- [`examples/kretscript/05_records_generics.krs`](../../examples/kretscript/05_records_generics.krs) — Generic `record` types, field defaults, and generic functions.
- [`examples/kretscript/08_errors.krs`](../../examples/kretscript/08_errors.krs) — Explicit `Result<T, E>` error handling.
- [`examples/kretscript/09_async.krs`](../../examples/kretscript/09_async.krs) — `async fn`, `Task<Int64>`, and `await`.
- [`examples/kretscript/12_permission.krs`](../../examples/kretscript/12_permission.krs) — KCS default-deny permission test (`import fs`).
