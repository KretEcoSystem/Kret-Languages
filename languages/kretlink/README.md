# KretLink (`.klink`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** **Design / Specification** (`FC05-02`) — **no confirmed production runtime in KretCore.** `KlinkParser.cs`, the `calc.klink` specification example, and Lab RPC proofs (`KcsLinkEndpoint`) exist in FC05-02, but Stable/Production execution is not activated.

| Property | Value |
| --- | --- |
| **Language** | KretLink (`klink "1.0"`) |
| **Primary extension** | `.klink` |
| **Catalog group** | Data |
| **Maturity tier** | **Design / Specification** *(Lab RPC proof only; no confirmed production runtime)* |
| **Source in FC05-02** | `KretLink/src/Kret.Link.Contracts/KlinkParser.cs`, `KretLink/examples/CSharpBridge/Bridge/calc.klink`, `Shared/KretLink.Kcs/KcsLinkEndpoint.cs` |
| **Works with** | `KretBridge` *(prototype)*, `KretScript`, `KretSignal` |

---

## Purpose

KretLink is the typed service-contract language intended to describe RPC methods, parameter and return types, timeouts, and declared permission metadata between applications, services, and components (for example, generating C# interfaces checked by the KretScript compiler).

---

## What Exists in FC05-02 vs What Remains Open

### Present in FC05-02 (`Lab / Developer / Test` Only)

- **Approved contract format `klink "1.0"` and parser (`KlinkParser.cs`):** parses a single `service <name> { ... }` block into a canonical `LinkContract` model.
- **Specification & bridge example (`calc.klink`):** demonstrates `version`, `method`, `param`, `returns`, `description`, `timeout`, `permission`, and experimental `stream`.
- **Lab RPC endpoint proof (`KcsLinkEndpoint`):** `kretlink-rpc/1` over named pipes with OS process identity, mutual HMAC proof, independent KCS channel/message grants (`lab.data.read` on `klnk.c.<hash>`, `lab.data.write` on `klnk.m.<hash>`), and Lab limits (**64 KiB** arguments/results, **30 s** timeout).

### Critical Restrictions & Open Work

- **No confirmed production runtime** in KretCore (`Stable` and `Production` are not activated).
- **Streams are experimental and rejected in Lab (`D-KCS-13`):** `KlinkParser` accepts `stream` syntax only with warning `KCS-LNK-0121`, and `KcsLinkEndpoint` rejects streams at runtime.
- **Contract permissions do not self-grant in Core:** `permission <name>` inside `.klink` is metadata only — it never grants capabilities in KretCore/KCS (`KretLink/README.md`).

---

## Verified Contract Syntax (`klink "1.0"`, FC05-02)

Extracted directly from `RuntimeLab/KretLink/src/Kret.Link.Contracts/KlinkParser.cs`:

### Document Structure

```text
klink "1.0"

service <service.name> {
    version "<SemVer>"

    method <methodName> {
        [description "<text>"]
        [param <paramName> <Type | "ComplexType">] ...
        [returns <Type | "ComplexType">]      // defaults to Unit if omitted
        [permission <permission.name>] ...    // metadata only; grants nothing in Core
        [timeout <duration>]                  // e.g. 1s, 5s
    }

    // Experimental syntax only (warning KCS-LNK-0121; rejected in Lab under D-KCS-13):
    stream <streamName> {
        [description "<text>"]
        [param <paramName> <Type | "ComplexType">] ...
        returns <ElementType | "ComplexType"> // required on stream
        [permission <permission.name>] ...
        [timeout <duration>]
    }
}
```

### Rules Enforced by `KlinkParser.cs`

- File must begin with `klink "1.0"`.
- Exactly one top-level `service <name> { ... }` block is required.
- `version "<SemVer>"` is required once inside `service`.
- Allowed elements inside `service`: `version`, `method`, `stream`.
- Allowed fields inside `method` / `stream`: `description`, `param`, `returns`, `permission`, `timeout` (none accept child blocks).
- Simple types are written bare (`Int64`, `String`, `Bool`, `Unit`); generic or nullable compound types are quoted strings (`"List<Float64>"`, `"Map<String, String>"`, `"Float64?"`).
- Comments use `// ...`.

---

## Specification Example (MIT License)

- [`examples/kretlink/calc.klink`](../../examples/kretlink/calc.klink) — Verbatim `demo.calc` contract from `RuntimeLab/KretLink/examples/CSharpBridge/Bridge/calc.klink`. **Note:** specification/Lab-parser example only; KretLink has no confirmed production runtime, and `stream primes` triggers `KCS-LNK-0121` and is rejected in Lab (`D-KCS-13`).
