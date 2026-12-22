# Verified Examples (`FC05-02`)

> **Code examples license:** MIT License ([`../LICENSE-CODE`](../LICENSE-CODE)).
> **Documentation license** (for this Markdown index): CC BY 4.0 ([`../LICENSE`](../LICENSE)).

Every sample in this directory is extracted directly from **RuntimeLab FC05-02** sources, conformance fixtures, or verification tests. No syntax has been invented, and no examples exist here for the 11 KLANG languages that lack a verified text parser/syntax in FC05-02 (`KretUI`, `KretStyle`, `KretBridge`, `KretDevice`, `KretAI`, `KretMapping`, `KretUniversal`, `KretFlow`, `KretTemp`, `KretTest`, `KretLocale`).

## Example Index & Provenance

### Windows Lab (`8` languages)

| Language | File(s) | FC05-02 Provenance | Verification Status |
| --- | --- | --- | --- |
| **KretDB** | [`kretdb/schema_and_transactions.kdql`](kretdb/schema_and_transactions.kdql) | `KretDB/native/kdb-engine/tests/e2e.rs` | Executed in Windows Lab (`KDB-E2E`) |
| **KDQL** | [`kdql/queries_and_aggregates.kdql`](kdql/queries_and_aggregates.kdql) | `KretDB/native/kdb-engine/tests/e2e.rs`, `kdql/tests/conformance.rs` | Executed & conformance-checked in Lab |
| **KretScript** | [`kretscript/01_hello.krs`](kretscript/01_hello.krs), [`02_calculator.krs`](kretscript/02_calculator.krs), [`05_records_generics.krs`](kretscript/05_records_generics.krs), [`08_errors.krs`](kretscript/08_errors.krs), [`09_async.krs`](kretscript/09_async.krs), [`12_permission.krs`](kretscript/12_permission.krs) | `KretScript/examples/*.krs` (verbatim) | Compiled & run on KretScript VM in Lab |
| **KretConfig** | [`kretconfig/application.kcfg`](kretconfig/application.kcfg), [`scalars_and_collections.kcfg`](kretconfig/scalars_and_collections.kcfg) | `KretConfig/tests/conformance/fixtures/valid/{v01,v05}*.kcfg` (verbatim) | Conformance-verified in Lab |
| **KretShell** | [`kretshell/syntax_and_pipeline.ksh`](kretshell/syntax_and_pipeline.ksh) | `KretShell/tests/managed/KretShell.Syntax.Tests/Program.cs` | Parsed & verified by `KretShell.Syntax` |
| **KretM** | [`kretm/project_suite.kmap`](kretm/project_suite.kmap) | `KretM/managed/Structure.Verification/KmapVerification.cs` | Parsed & graph-verified by `KmapAnalysis` |
| **KretFollow** | [`kretfollow/watch_disk.kfr`](kretfollow/watch_disk.kfr) | `KretFollow/tests/KretFollow.Verification/M1Verification.cs` (verbatim) | Compiled by `FollowCompiler` *(catalog ext `.krfo`, Lab compiler checks `.kfr`)* |
| **KretSignal** | [`kretsignal/events.ksig`](kretsignal/events.ksig) | `KretSignal/tests/KretSignal.Verification/M1Verification.cs` (verbatim) | Compiled by `SignalCompiler` |

### Partial Lab (`3` languages)

| Language | File(s) | FC05-02 Provenance | Verification Status |
| --- | --- | --- | --- |
| **KretL** | [`kretl/plugin_resource_manifest.kretl`](kretl/plugin_resource_manifest.kretl), [`plugin_declarative_manifest.kretl`](kretl/plugin_declarative_manifest.kretl) | `KretL/config/KRL-LAB-PLUGIN-RESOURCE-vectors.json` & `KRL-EXEC-02-DRAFT-VECTORS.json` (verbatim) | Parsed & hashed in Partial Lab *(declarative execution vector is `PROPOSAL_WIRE_ONLY_NOT_ADMITTED`)* |
| **KretPolicy** | [`kretpolicy/fan_metadata.krules`](kretpolicy/fan_metadata.krules) | `KretPolicy/embedded-pep/Program.cs` (verbatim) | Reloaded & enforced by `KcsPolicyHost` / `PolicyReadGate` |
| **KretMod** | [`kretmod/modules_bundle.kmod`](kretmod/modules_bundle.kmod) | `KretMod/KretMod.Tests/Program.cs` & `ModuleResolver.cs` | Resolved & verified across 20 Lab scenarios |

### Design / Specification (`1` language — No Confirmed Production Runtime)

| Language | File(s) | FC05-02 Provenance | Verification Status |
| --- | --- | --- | --- |
| **KretLink** | [`kretlink/calc.klink`](kretlink/calc.klink) | `KretLink/examples/CSharpBridge/Bridge/calc.klink` (verbatim) | **Specification / Lab parser example only.** No confirmed production runtime in KretCore; `stream primes` emits warning `KCS-LNK-0121` and is rejected in Lab (`D-KCS-13`). |
