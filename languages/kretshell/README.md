# KretShell (`.ksh`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Windows Lab (`FC05-02`) — full Windows scripting and unified command registry remain open.

| Property | Value |
| --- | --- |
| **Language** | KretShell |
| **Primary extension** | `.ksh` |
| **Catalog group** | Core |
| **Maturity tier** | Windows Lab |
| **Runtime technology** | `KretShell.Syntax` (strict UTF-8 parser, pure evaluator, typed host pipeline) + C#/.NET CLI |
| **Works with** | `KretPolicy`, `KretL`, `KretScript` |

---

## Purpose

KretShell is the command-line and pipeline language for KretCore 1.0, combining explicit typed expressions, functions, and readable data pipelines (`|>`) with KCS-authorized Core command execution.

---

## Verified in Windows Lab (`FC05-02`)

- **Strict UTF-8 syntax analyzer (`KretShell.Syntax`):**
  - Statements separated by `;` (optional trailing `;`), blocks `{ ... }`, bindings (`let` immutable, `var` mutable), typed functions (`fn`), conditionals (`if (...) { ... } [else { ... }]`), `return`, assignments, and command pipelines (`|>`).
  - Exact byte-offset diagnostics (`KSH-LAB-*`: `ENCODING`, `CHARACTER`, `NUMBER`, `LEXER`, `SYNTAX`, `LIMIT`, `TYPE`, `ASSIGN`, `NAME`, `RETURN`, `ARITHMETIC`, `LITERAL`, `DUPLICATE`, `EFFECT`, `COMMAND`).
  - Verified against 2048 deterministic malformed/random byte inputs and strict Lab limits.
- **Pure evaluator (`ShellPure`):**
  - Deterministic evaluation of bindings, lexical scoping, recursion, short-circuit `&&`/`||`, checked `Int64`/`Float64` arithmetic, and step budgets. Rejects host effects (`@cmd` -> `KSH-LAB-EFFECT`).
- **Typed in-process host pipeline (`ShellHostPipeline`):**
  - Exact command registry with typed stages, preflight KCS authorization checks before any side effect runs, and immediate stop on mid-pipeline grant revocation (`DENIED`, withholding output).
- **Terminal CLI integration:** selected KretCore terminal commands (including plugin lifecycle and KretConnect flows) verified in Windows Lab.

## What Remains Open

- Full multi-file `.ksh` scripting and general OS operations on Windows.
- Unified registry exposing all module commands in one shell environment.

---

## Verified Syntax & Rules (FC05-02)

Extracted directly from `KretShell/managed/KretShell.Syntax/Parser.cs` and `KretShell/tests/managed/KretShell.Syntax.Tests/Program.cs`:

### Statement Forms

- **Separator:** statements in a unit or `{ ... }` block are separated by `;` (trailing `;` is allowed; empty `;;` is rejected).
- **Bindings:**
  - `let name [: Type] = expr` (immutable; reassigning fails with `KSH-LAB-ASSIGN`)
  - `var name [: Type] = expr` (mutable; reassigned via `name = expr`)
- **Functions:** `fn name(p1: Type1, p2: Type2) -> ReturnType { ... }` (no trailing comma in parameter list).
- **Conditionals:** `if (expr) { ... }` or `if (expr) { ... } else { ... }` (`else if` without braces is rejected by the Lab parser).
- **Return:** `return expr`
- **Commands & Pipelines:**
  - Zero-argument command stage: `@command`
  - Command with arguments: `command: arg1, arg2`
  - Pipeline (left-associative): `stage1 |> stage2 |> stage3`
  - Pipelines are **statement-level only** — `let x = a |> b` and `(a |> b)` are rejected (`KSH-LAB-SYNTAX`).

### Operator Precedence (Lowest to Highest)

1. `||`
2. `&&`
3. `==`, `!=` *(non-associative: `a == b == c` is rejected)*
4. `<`, `<=`, `>`, `>=` *(non-associative: `a < b <= c` is rejected)*
5. `+`, `-` *(left-associative)*
6. `*`, `/` *(left-associative)*
7. Unary `!`, `-`

### Lexical Rules & Lab Limits (`KSH-1.0-SYN-LAB-PROFILE-01`)

- **Single-line Lab profile:** `KretShell.Syntax` (`ShellSyntax.Analyze`) is a **single-line** canonical frontend — literal line breaks (`\n`, `\r`, `U+0085`, `U+2028`, `U+2029`), bidi control characters, and non-ASCII characters outside strings/comments are rejected with `KSH-LAB-CHARACTER`.
- **Comments:** `#` to end of unit (cannot contain line breaks in the single-line Lab profile).
- **Numbers:** integers (no leading zeros like `007`, no `_` separators like `1_000`; `-9223372036854775808` supported); floats require a decimal point (e.g., `0.1`, `0.01e01`; `1e3` without decimal point is rejected with `KSH-LAB-NUMBER`).
- **Strings:** `"..."` with escapes `\"`, `\\`, `\t`, `\r`, `\n`, `\u{HEX}` (raw tabs, lone `\r`, invalid/surrogate codepoints rejected).
- **Lab limits:** max source **65,536 bytes**, max identifier **64 bytes**, max tokens **8,192**, max tree depth **64**.

---

## Verified Examples (MIT License)

- [`examples/kretshell/syntax_and_pipeline.ksh`](../../examples/kretshell/syntax_and_pipeline.ksh) — Verified bindings, function definition, conditional command invocation, and `@source |> passthrough |> sink:` pipeline extracted from `KretShell/tests/managed/KretShell.Syntax.Tests/Program.cs`.
