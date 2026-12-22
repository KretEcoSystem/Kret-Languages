# KretSignal (`.ksig`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Windows Lab (`FC05-02`) — shared IPC/network transport and full Core integration remain open.

| Property | Value |
| --- | --- |
| **Language** | KretSignal (`kretsignal "1.0"`) |
| **Primary extension** | `.ksig` |
| **Catalog group** | Automation |
| **Maturity tier** | Windows Lab |
| **Runtime technology** | Signal compiler (`SignalCompiler`), planner (`SignalPlanner`), durable broker (`DurableSignalBroker`) in C#/.NET |
| **Works with** | `KretFollow`, `KretFlow` *(planned)*, `KretLink` *(spec)* |

---

## Purpose

KretSignal defines typed event signals and durable delivery topics between loosely coupled KretOS components, declaring explicit versioned payload contracts, severity levels, topic resources, delivery guarantees, queue capacities, and message TTLs.

---

## Verified in Windows Lab (`FC05-02`)

- **`kretsignal "1.0"` compiler & IR validator (`kretsignal.ir/0.1`):**
  - Verifies signal references, unique declaration names and topic resources, capacity and TTL bounds, and catalog contract/topic lookups.
  - Independent IR validation (`SignalCompiler.Validate`) with deterministic ordering and UTF-8 byte ranges.
- **Durable queue & acknowledgements:** persisted queue, consumer `ACK` confirmations, and delivery retry history (`DurableSignalBroker`).
- **Opaque KCS denial:** denied topic or contract scopes return `Status: "DENIED"` with `Plan: null` and diagnostic offset `0`.

## What Remains Open

- Shared cross-process / network transport and full integration with all Core modules.

---

## Verified Syntax & Rules (FC05-02)

Extracted directly from `KretSignal/managed/KretSignal.Foundation/SignalCompiler.cs` and `KretSignal/tests/KretSignal.Verification/M1Verification.cs`:

### Document Header & Structure

```text
kretsignal "1.0"
signals <PlanName> {
  topic <TopicName> {
    signal <SignalName>;
    resource "<topic.resource>";
    delivery <DeliveryMode>;
    capacity <uint>;
    ttl <uint> ms;
  }
  signal <SignalName> {
    contract "<contract.id@semver>";
    severity <Severity>;
  }
}
```

`topic` and `signal` declarations may appear in any order inside `signals <PlanName> { ... }` (a `topic` may reference a `signal` declared later in the same block).

### Verified Enumerations

- **Delivery mode (`SignalDelivery`):** `atMostOnce`, `atLeastOnce` *(camelCase; snake_case such as `at_least_once` is rejected with `KRSG-SYNTAX`)*.
- **Severity (`SignalLevel`):** `FATAL`, `ERROR`, `WARNING`, `INFO`, `HINT`, `DEBUG`.

### Lab Limits & Diagnostics (`KRSG-*`)

- File extension enforced by `SignalCompiler.Read`: `.ksig` (`KRSG-FORMAT` otherwise).
- Max source file: **256 KiB**; max signals: **128**; max topics: **128**.
- Topic `capacity`: **1 .. 256** (`KRSG-LIMIT` outside range; leading zeros rejected with `KRSG-SYNTAX`).
- Topic `ttl`: **100 ms .. 86,400,000 ms** (`KRSG-LIMIT` outside range).
- Diagnostics: `KRSG-FORMAT`, `KRSG-SYNTAX`, `KRSG-VERSION`, `KRSG-REF`, `KRSG-TYPE`, `KRSG-LIMIT`, `KRSG-ACCESS`, `KRSG-UNAVAILABLE`.

---

## Verified Examples (MIT License)

- [`examples/kretsignal/events.ksig`](../../examples/kretsignal/events.ksig) — Verified `kretsignal "1.0"` signal and durable topic definition extracted from `KretSignal/tests/KretSignal.Verification/M1Verification.cs`.
