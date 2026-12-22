# KretM (`.kmap`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Windows Lab (`FC05-02`) — final public tooling interfaces and full package-build integration remain open.

| Property | Value |
| --- | --- |
| **Language** | KretM (`kmap "1.0"`) |
| **Primary extension** | `.kmap` |
| **Catalog group** | Core |
| **Maturity tier** | Windows Lab |
| **Runtime technology** | Rust (`kretm-core`, `kretm-abi`) + C#/.NET frontend, analyzer & CLI (`Structure.KmapFrontend`, `KretM.Cli`) |
| **Works with** | `KretL`, `KretMod`, `KretUniversal` *(planned)* |

---

## Purpose

KretM is the project-structure and architecture mapping language for KretOS. A `.kmap` file declares a project's SemVer version, architectural layers, layer dependency rules (`allow`/`deny`), modules, visibility boundaries, typed ports, file roles, and inter-module links.

---

## Verified in Windows Lab (`FC05-02`)

- **Strict `kmap "1.0"` parser (`KmapParser`):**
  - Header check (`kmap "1.0"`), extension check (`.kmap`), strict UTF-8 without BOM (`KRM-FORMAT`), strict SemVer (`KRM-VERSION`), and bounded declaration budgets (`KRM-LIMIT`).
- **Canonical, declaration-order-independent IR & build order (`KmapAnalysis`):**
  - Enforces layer rules (`allow` / `deny`), cycle rejection, module visibility (`internal` vs `public`), port type equality (including exact contract versions `contract<"id@version">`), and strict relative path normalization (`KRM-PATH`).
  - Separates graph preparation (`Prepare`) from fresh per-call environment verification (`Verify`), returning `VALID`, `PARTIAL`, `INVALID`, `DENIED`, `LIMIT`, or `CANCELLED`.
- **KretL identity binding (`KretM.ManifestIdentity`):** verifies project identity, version consistency, and SHA-256 tamper detection against `KretL` manifests.
- **KretFS inventory integration:** reads selected KretFS metadata and file presence in Lab tests.

## What Remains Open

- Final public tooling interfaces and full build/packaging pipeline integration.

---

## Verified Syntax & Rules (FC05-02)

Extracted directly from `KretM/managed/Structure.KmapFrontend/KmapParser.cs` and `KretM/managed/Structure.Verification/KmapVerification.cs`:

### Document Header & Top-Level Structure

Every file begins with:

```text
kmap "1.0"
project <Name> {
  version "<SemVer>";
  ...
}
```

Allowed project declarations inside `project <Name> { ... }`:

- `layer <LayerName>;`
- `allow <FromLayer> -> <ToLayer>;`
- `deny <FromLayer> -> <ToLayer>;`
- `module <ModuleName> { ... }`
- `file "<relative/path>" role <Role>;`
- `link <FromModule>.<OutPort> -> <ToModule>.<InPort>;`

### Module Declaration (Required Header Order)

Inside `module <Name> { ... }`, the first four statements are required in exact order:

```text
layer <LayerName>;
path "<dir/>";
kind <ModuleKind>;
visibility <Visibility>;
```

Followed by zero or more members:

- `uses <TargetModule>;`
- `input <PortName>: <PortType>;`
- `output <PortName>: <PortType>;`
- `file "<relative/path>" role <Role>;`

### Verified Enumerations & Port Types

- **Module kinds:** `app`, `library`, `plugin`, `flow`, `ui`, `bridge`, `data`.
- **Visibility:** `internal`, `public`.
- **File roles:** `source`, `data`, `ui`, `style`, `theme`, `config`, `manifest`, `asset`, `test`, `doc`, `build`, `flow`, `ai`, `map`, `bridge`, `library`.
- **Port types:**
  - Scalars: `bool`, `int64`, `text`, `bytes`
  - Containers: `list<Scalar>`, `optional<Scalar>`
  - Versioned contract reference: `contract<"id@semver">` (exact version is part of type equality)

### Lab Limits (`KmapParser`)

- Max source size: **1 MiB** (`1,048,576` bytes); max identifier length: **64** characters.
- Max layers: **64**, modules: **512**, files: **4,096**, ports: **4,096**, links: **8,192**, `uses`: **8,192**.

---

## Verified Examples (MIT License)

- [`examples/kretm/project_suite.kmap`](../../examples/kretm/project_suite.kmap) — Verified `kmap "1.0"` project with layers, `allow` rule, two modules (`Client` and `Orders`), typed ports, file roles, and `link`, extracted from `KretM/managed/Structure.Verification/KmapVerification.cs`.
