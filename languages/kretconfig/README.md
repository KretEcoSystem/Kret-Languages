# KretConfig (`.kcfg`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Windows Lab (`FC05-02`) — final 1.0 conformance sign-off across all KretOS modules remains open.

| Property | Value |
| --- | --- |
| **Language** | KretConfig |
| **Primary extension** | `.kcfg` |
| **Catalog group** | Core |
| **Maturity tier** | Windows Lab |
| **Runtime technology** | Native Rust lossless CST parser/model/diff/patch/worker (`kretconfig-*`) + C#/.NET SDK & CLI (`KretConfig.Sdk`, `KretConfig.Adapters`) |
| **Works with** | `KretUI` *(partial Lab)*, `KretL`, `KretPolicy` |

---

## Purpose

KretConfig is an unambiguous, strictly validated configuration format replacing ad-hoc JSON/INI files for KretOS applications, ports, budgets, and layered environment overrides. It preserves comments and layout in a lossless CST for safe diffing and patching.

---

## Verified in Windows Lab (`FC05-02`)

- **Conformance suite:** 15 valid fixtures (`v01`..`v15`) and 30 invalid fixtures (`i01`..`i30`) verifying strict rejection of ambiguous constructs.
- **Lossless editing, diffing, patching, and layered overrides** (`kretconfig-edit`, `kretconfig-serialize`).
- **No implicit interpolation** (`i24-interpolation-is-not-syntax.kcfg` proves variable interpolation is not syntax).
- **Isolated worker IPC** and C#/.NET `KretConfig.Sdk` / `KretConfig.Adapters` integration in Lab.

## What Remains Open

- Final 1.0 conformance acceptance across all KretOS modules.

---

## Verified Grammar & Strictness Rules (FC05-02)

Extracted directly from `KretConfig/native/kretconfig-frontend/src/{lexer.rs,parser.rs}` and `KretConfig/tests/conformance/fixtures/`:

### Syntactic Grammar

```text
document = { line }
line     = [ws] [ section | entry ] [ws] [comment] ( newline | EOF )
section  = "[" key { "." key } "]"                 (no whitespace inside brackets)
entry    = key [ws] "=" [ws] value
value    = string | integer | float | "true" | "false" | "null" | list | map
list     = "[" {sep} [ value {sep} { "," {sep} value {sep} } [ "," {sep} ] ] "]"
map      = "{" {sep} [ field {sep} { "," {sep} field {sep} } [ "," {sep} ] ] "}"
field    = key [ws] ":" {sep} value
sep      = ws | newline | comment
```

### Lexical Rules

```text
newline    = "\n" | "\r\n"                         (lone "\r" rejected: KCFG-L007)
whitespace = (" " | "\t")+
comment    = "#" { any char except "\r" "\n" }
ident      = [A-Za-z_] [A-Za-z0-9_-]*              ("true", "false", "null" are reserved keywords)
integer    = "-"? ("0" | [1-9][0-9]*)
float      = integer ( "." [0-9]+ )? ( [eE] [+-]? [0-9]+ )?   (must have fraction and/or exponent)
string     = '"' { char - '"' - '\' - control | escape } '"'
escape     = '\"' | '\\' | '\n' | '\r' | '\t' | '\u{' hex{1,6} '}'
```

### Key Rejections Enforced by FC05-02 Conformance Tests

- **No root-level assignments:** every `key = value` must appear inside a `[section]` (`i01-root-assignment.kcfg`).
- **No duplicate keys or duplicate sections** (`i02`, `i03`, `i25`).
- **Parent sections must be declared first:** `[application]` must appear before `[application.server]` (`i04-undeclared-parent.kcfg`), and a section cannot collide with a value key (`i05`).
- **Strict UTF-8 & line endings:** invalid UTF-8 (`i06`), overlong UTF-8 (`i07`), lone `\r` (`i08`), raw tab inside strings (`i13`), and surrogate escapes (`i12`) are rejected. Leading BOM + CRLF is accepted (`v04-bom-crlf.kcfg`).
- **Strict numbers & keys:** no leading zeros (`i09`), no leading `+` sign (`i29`), no `NaN` / non-finite floats (`i10`, `i30`), no quoted keys (`i28`), no keyword keys (`true`/`false`/`null`, `i23`), no spaces inside `[section]` headers (`i21`).
- **Hard resource limits:** integers above 4096 digits (`i26`) and nesting depth above 128 (`i27`) are rejected.
- **Trailing commas are allowed** inside lists `[1, 2,]` and inline maps `{b: 2, a: 1,}` (`v08-trailing-commas.kcfg`).

---

## Verified Examples (MIT License)

Copied verbatim from `RuntimeLab/KretConfig/tests/conformance/fixtures/valid/` in FC05-02:

- [`examples/kretconfig/application.kcfg`](../../examples/kretconfig/application.kcfg) — Sections, nested section `[application.server]`, scalars, list, and multi-line inline map (`v01-owner-example.kcfg`).
- [`examples/kretconfig/scalars_and_collections.kcfg`](../../examples/kretconfig/scalars_and_collections.kcfg) — `null`, booleans, negative/zero integers, floats, and Unicode string escapes (`v05-scalars.kcfg`).
