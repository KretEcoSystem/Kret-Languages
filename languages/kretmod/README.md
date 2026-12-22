# KretMod (`.kmod`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Partial Lab (`FC05-02`) — full dynamic loading and lifecycle execution of resolved modules inside KretCore remains open.

| Property | Value |
| --- | --- |
| **Language** | KretMod (`kretmod/1`) |
| **Primary extension** | `.kmod` |
| **Catalog group** | Core |
| **Maturity tier** | Partial Lab |
| **Runtime technology** | `KretMod.Sdk` (`ModuleResolver`) + `KretMod.Cli` (C#/.NET) |
| **Works with** | `KretL`, `KretM`, `KretUniversal` *(planned)* |

---

## Purpose

KretMod describes modules, their exact versions, ABI targets, content digests, exported symbol contracts, and exact dependencies so KretOS can compute a deterministic topological load order and reject cycles, duplicate identities, or version mismatches before loading anything.

---

## Verified in Partial Lab (`FC05-02`)

Verified across **20 Lab scenarios** in `RuntimeLab/KretMod/KretMod.Tests/Program.cs` and `KretMod.Sdk/ModuleResolver.cs`:

- **Strict JSON `kretmod/1` parsing:** camelCase properties, `UnmappedMemberHandling.Disallow`, `AllowDuplicateProperties = false`, `MaxDepth = 16`.
- **Deterministic topological resolution:** declaration-order-independent build/load order (`Order`).
- **Exact-version dependency matching:** no implicit range or version substitution (`KMOD-EXACT-DEPENDENCY`).
- **Cycle & duplicate detection:** detects cycles across single or bundled files (`KMOD-CYCLE`) and duplicate module IDs (`KMOD-DECLARATION`).
- **Multi-file bundle resolution (`AnalyzeBundle`):** resolves 1..64 documents against a single admission snapshot; empty module arrays are rejected (`KMOD-FORMAT`).
- **Host admission (`IModuleAdmission`) & cooperative cancellation:** verifies `CanInspect`, `VerifyPackage(id, sha256, abi)`, and `VerifyType(exactContract)`. Late revocation or cancellation at any host callback withholds the entire plan (`DENIED` / `CANCELLED`, empty `Order`). Without a host catalog, returns `PARTIAL` (`KMOD-NO-CATALOG`).

## What Remains Open

- Full runtime loading and module lifecycle management directly inside KretCore (`ModuleResolver` strictly resolves declarations and never loads dynamic libraries or installs packages).

---

## Verified Schema & Rules (`kretmod/1`, FC05-02)

Extracted directly from `KretMod/KretMod.Sdk/ModuleResolver.cs`:

### Top-Level JSON Object

| Field | Required | Format / Constraints |
| --- | --- | --- |
| `format` | Yes | Must be exact string `"kretmod/1"` |
| `modules` | Yes | Array of `ModuleDeclaration` objects (non-empty in `AnalyzeBundle`, max **512** total) |

### `ModuleDeclaration` Object

| Field | Required | Format / Constraints |
| --- | --- | --- |
| `id` | Yes | `^[a-z][a-z0-9]*(?:[.-][a-z0-9]+)*$`, length `1..96`, globally unique |
| `version` | Yes | Strict SemVer (`1..64` chars, numeric prerelease identifiers cannot have leading zeros) |
| `sha256` | Yes | Exact **64** hexadecimal characters |
| `abi` | Yes | Identifier matching `id` pattern (`1..96` chars, e.g. `"dotnet-10"`) |
| `public` | Yes | Array of `{ "name": "<id>", "contract": "<id>@<semver>" }` (unique `name` per module) |
| `requires` | Yes | Array of `{ "id": "<id>", "version": "<semver>" }` (unique `id` per module; exact target version must exist in graph) |

### Lab Limits & Diagnostics (`KMOD-*`)

- Max source size per document: **1 MiB** (`1,048,576` bytes); max documents per bundle: **64**.
- Max modules: **512**; max dependency links: **8,192**; max public symbols: **4,096**.
- Diagnostics: `KMOD-CANCELLED`, `KMOD-SOURCE`, `KMOD-FORMAT`, `KMOD-MODULES`, `KMOD-DECLARATION`, `KMOD-GRAPH`, `KMOD-DEPENDENCY`, `KMOD-SYMBOL`, `KMOD-EXACT-DEPENDENCY`, `KMOD-CYCLE`, `KMOD-NO-CATALOG`, `KMOD-ACCESS`.

---

## Verified Examples (MIT License)

- [`examples/kretmod/modules_bundle.kmod`](../../examples/kretmod/modules_bundle.kmod) — Verified `kretmod/1` JSON manifest matching `RuntimeLab/KretMod/KretMod.Tests/Program.cs` (`lib.common` 1.2.3 and `demo.app` 1.0.0).
