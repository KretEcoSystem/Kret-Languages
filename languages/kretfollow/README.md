# KretFollow (`.krfo` / Lab `.kfr`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Windows Lab (`FC05-02`) — full hardware/service collector set and KretFlow wiring remain open.

| Property | Value |
| --- | --- |
| **Language** | KretFollow (`kretfollow "1.0"`) |
| **Catalog extension** | `.krfo` *(Note: FC05-02 Lab compiler `FollowCompiler.cs` checks `.kfr`)* |
| **Catalog group** | Automation |
| **Maturity tier** | Windows Lab |
| **Runtime technology** | Rule compiler (`FollowCompiler`), durable history (`FollowDurableHistory`), adaptive monitor (`FollowMonitor`) in C#/.NET |
| **Works with** | `KretDevice` *(prototype)*, `KretSignal`, `KretFlow` *(planned)* |

---

## Purpose

KretFollow declaratively describes what telemetry or service sources to observe, how often to sample them, what quality/value predicate must hold across consecutive samples, what cooldown applies, what severity event to emit, and what versioned follow-up action to request.

---

## Verified in Windows Lab (`FC05-02`)

- **`kretfollow "1.0"` compiler & IR validator (`kretfollow.ir/0.1`):**
  - Validates source catalog references, polling interval limits (`ms`), sample count windows, cooldowns, severities, and predicate AST depth/node budgets.
  - Independent IR validation (`FollowCompiler.Validate`) with deterministic ordering and UTF-8 byte-span tracking.
- **Durable observation history & adaptive polling:** persists observation history and adjusts polling cadence when a source becomes unavailable.
- **Opaque KCS denial:** when the catalog reports `Denied`, compilation returns `Status: "DENIED"` with `Plan: null` and diagnostic offset `0` so resource existence is not disclosed.

## What Remains Open

- Full set of production hardware and OS/service collectors.
- Production dispatch of `request "..."` actions into `KretFlow`.
- Reconciling the catalog extension (`.krfo`) with the FC05-02 Lab compiler's `.kfr` filename check.

---

## Verified Syntax & Rules (FC05-02)

Extracted directly from `KretFollow/managed/KretFollow.Foundation/FollowCompiler.cs` and `KretFollow/tests/KretFollow.Verification/M1Verification.cs`:

### Document Header & Structure

```text
kretfollow "1.0"
follow <PlanName> {
  source <SourceName> from "<resource.id>" every <uint> ms;
  rule <RuleName> {
    on <SourceName>;
    when <Predicate>;
    for <uint> samples;
    cooldown <uint> ms;
    emit <Severity> "<Label>";
    [request "<action.id@semver>";]
  }
}
```

### Predicates & Precedence

- Boolean connectives (lowest to highest): `or`, `and`, `not`, parentheses `(...)`.
- Atomic comparisons:
  - `quality == <Quality>` or `quality != <Quality>`
  - `value <op> <Int64>` where `<op>` is one of `==`, `!=`, `<`, `<=`, `>`, `>=` (signed 64-bit integer; leading zeros like `0250` are rejected).

### Verified Enumerations

- **Quality (`FollowQuality`):** `VALID`, `ESTIMATED`, `STALE`, `MISSING`, `INVALID`, `UNSUPPORTED`, `DENIED`, `ERROR`, `SIMULATED`.
- **Severity (`FollowSeverity`):** `FATAL`, `ERROR`, `WARNING`, `INFO`, `HINT`, `DEBUG`.

### Lab Limits & Diagnostics (`KRFO-*`)

- Max source file: **256 KiB**; max label length: **256**; max sources: **32**; max rules: **128**.
- Polling interval: **250 ms .. 60,000 ms** (`KRFO-LIMIT` outside range).
- Consecutive samples: **1 .. 100**; cooldown: **0 .. 86,400,000 ms** (24h).
- Predicate limits: max depth **64**, max nodes **4,096**.
- Diagnostics: `KRFO-SYNTAX`, `KRFO-VERSION`, `KRFO-REF`, `KRFO-TYPE`, `KRFO-LIMIT`, `KRFO-ACCESS`, `KRFO-UNAVAILABLE`.

---

## Verified Examples (MIT License)

- [`examples/kretfollow/watch_disk.kfr`](../../examples/kretfollow/watch_disk.kfr) — Verified `kretfollow "1.0"` plan observing `core.disk.latency`, extracted from `KretFollow/tests/KretFollow.Verification/M1Verification.cs`. *(Uses `.kfr` to match the FC05-02 Lab compiler filename check; catalog extension is `.krfo`.)*
