# KretL (`.kretl`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Partial Lab (`FC05-02`) — full manifest profile registry and final KretL 2.0 semantics remain open.

| Property | Value |
| --- | --- |
| **Language** | KretL (`manifestVersion "2.0"`) |
| **Primary extension** | `.kretl` *(canonical package entry: `manifest.kretl`)* |
| **Catalog group** | Core |
| **Maturity tier** | Partial Lab |
| **Runtime technology** | `KretL.Frontend` (lossless lexer + recursive-descent parser), `KretL.Registry`, `KretL.Abstractions` in C#/.NET + `KretPackage` / `KPV` verification |
| **Works with** | `KretM`, `KretMod`, `KretPolicy` |

---

## Purpose

KretL is the declarative manifest language for KretOS components, plugins, libraries, apps, services, and system extensions. Every `.kpkg` package carries a `manifest.kretl` declaring its identity, profile version, artifacts, and SHA-256 hashes for cryptographic and semantic verification by `KPV` and `KretCore`.

---

## Verified in Partial Lab (`FC05-02`)

- **Deterministic lossless frontend (`KretL.Frontend`):**
  - Lossless UTF-8 lexer with trivia preservation (`TokenStream.Reconstruct()`) and bounded recursive-descent parser (`Parser.cs`).
  - Validates required root `component { ... }` and header fields (`manifestVersion "2.0"`, `kind`, `profileVersion`) with exact diagnostic codes (`KRL-SYN-*`, `KRL-VER-*`, `KRL-PRF-*`, `KRL-LIM-*`).
- **Canonical semantic encoding (`KRL-CAN`) & KPV verification:**
  - Computes canonical JSON representation and `semanticSha256` digests verified inside signed `.kpkg` archives (including `KretDiagnosticPlugin`).
- **Profile & vector coverage in Lab:** resource, contract, module declaration, and execution-profile draft vectors (`KretL/config/*.json`).
- **Project identity binding with KretM:** verifies consistent identity and SHA-256 integrity across `.kretl` and `.kmap`.

## What Remains Open

- Complete trusted registry of all KretL 2.0 profile schemas and final 2.0 semantics acceptance.
- Note: draft execution vectors (`KRL-EXEC-02-DRAFT-VECTORS.json`) are explicitly marked `PROPOSAL_WIRE_ONLY_NOT_ADMITTED` in FC05-02.

---

## Verified Structural Syntax (FC05-02)

Extracted directly from `KretL/src/KretL.Frontend/{Lexer.cs,Parser.cs}` and `KretL/config/*.json`:

### Root Document & Required Header

A `.kretl` document contains a single `component { ... }` block whose first declaration must be `manifestVersion "2.0"`, followed by `kind` and `profileVersion` (in either order):

```text
component {
    manifestVersion "2.0"
    kind "<profile_kind>"
    profileVersion "<major.minor>"
    ...
}
```

- **Allowed `kind` values (`Parser.cs`):** `"plugin"`, `"library"`, `"app"`, `"service"`, `"system"`.
- **Separators:** statements are separated by newlines or a single `;` (multiple consecutive semicolons are rejected with `KRL-SYN-0006`).
- **Tokens (`Lexer.cs`):** `Identifier`, `String`, `Boolean`, `Integer`, `Decimal`, `Quantity`, `{`, `}`, `[`, `]`, `,`, `;`, `::`, `@`; comments `// ...` and `/* ... */`.
- **Sections observed in FC05-02 Lab vectors:**
  - `identity { id "..." name "..." subtype <enum> version "<SemVer>" }`
  - `assets { paths ["..."] }` (resource plugin vector `profileVersion "0.13"`)
  - `packaging { artifact { id "..." role <enum> schemaId "..." schemaVersion "<SemVer>" sha256 "<64-hex>" } }` (draft execution/packaging vectors `profileVersion "0.14"`..`"0.18"` and `KretDiagnosticPlugin` `profileVersion "0.15"`)

---

## Verified Examples (MIT License)

Extracted verbatim from `RuntimeLab/KretL/config/` vectors in FC05-02:

- [`examples/kretl/plugin_resource_manifest.kretl`](../../examples/kretl/plugin_resource_manifest.kretl) — Resource plugin manifest (`profileVersion "0.13"`, from `KRL-LAB-PLUGIN-RESOURCE-vectors.json`).
- [`examples/kretl/plugin_declarative_manifest.kretl`](../../examples/kretl/plugin_declarative_manifest.kretl) — Declarative plugin manifest with `packaging { artifact { ... } }` and SHA-256 digest (`profileVersion "0.14"`, from `KRL-EXEC-02-DRAFT-VECTORS.json`, labeled `PROPOSAL_WIRE_ONLY_NOT_ADMITTED` in FC05-02).
