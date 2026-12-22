# KretPolicy (`.krules`)

> **Documentation license:** CC BY 4.0 ([`../../LICENSE`](../../LICENSE))
> **Maturity tier:** Partial Lab (`FC05-02`) — full integration across all KretCore and hardware services remains open.

| Property | Value |
| --- | --- |
| **Language** | KretPolicy |
| **Primary extension** | `.krules` |
| **Catalog group** | Core |
| **Maturity tier** | Partial Lab |
| **Runtime technology** | Native rule engine + `KretPolicy.KcsAdapter`, `KcsPolicyHost`, `PolicyReadGate` (C#/.NET) |
| **Works with** | `KretShell`, `KretL`, `KretDB`, `KretTest` *(planned)* |

---

## Purpose

KretPolicy expresses Zero-Trust access-control policies (`default: deny`) in an auditable declarative format enforced together with **KCS**. Even a signed plugin with a valid KCS capability grant can only perform operations explicitly allowed by active policy rules.

---

## Verified in Partial Lab (`FC05-02`)

Verified directly in `RuntimeLab/KretPolicy/embedded-pep/{Program.cs,PolicyReadGate.cs}`:

- **Authenticated reload through KCS (`KcsPolicyHost`):** reloads `.krules` policy sources (`PolicySource`) only with owner approval.
- **Strict `default: deny` enforcement (`PolicyReadGate`):**
  - Unauthorized caller without KCS grant -> `DENIED` (zero host side effects invoked).
  - Caller with KCS `DataRead` grant requesting an operation not allowed by `.krules` (e.g., `"hardware.firmware.write"`) -> `DENIED` (**a KCS grant cannot override policy denial**).
  - Caller with both KCS grant and matching policy `allow "hardware.sensor.read"` -> `OK` (data released, bounded to 65,536 bytes).
- **In-flight session revocation:** revoking a session while a read is in progress cancels the linked `CancellationToken`, revalidates before release, withholds the result (`DENIED`, `Value: null`), and blocks subsequent calls.

## What Remains Open

- Complete grammar reference for full `.krules` language surface (FC05-02 RuntimeLab embeds only the native binary + `embedded-pep` proof harness; full parser source is outside the FC05-02 RuntimeLab folder).
- Full integration with all KretCore services and hardware modules.

---

## Verified Syntax Observed in FC05-02

Only the constructs directly verified in `KretPolicy/embedded-pep/Program.cs` are documented here (do not invent additional clauses):

```text
policy <PolicyName> {
    version: "<SemVer>";
    subject: plugin("<plugin.id>");
    default: deny;
    allow "<operation.id>";
    audit: all;
}
```

Verified statements inside `policy <Name> { ... }`:

- `version: "<SemVer>";` — policy version string.
- `subject: plugin("<id>");` — principal subject binding.
- `default: deny;` — explicit Zero-Trust default decision.
- `allow "<operation>";` — explicit operation allow rule (e.g., `"hardware.sensor.read"`).
- `audit: all;` — audit directive.

---

## Verified Examples (MIT License)

- [`examples/kretpolicy/fan_metadata.krules`](../../examples/kretpolicy/fan_metadata.krules) — Verbatim `FanMetadata` policy from `RuntimeLab/KretPolicy/embedded-pep/Program.cs`.
