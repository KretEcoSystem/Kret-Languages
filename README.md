# Kret Languages — Documentation

**Official documentation repository for the KLANG language ecosystem (KretOS / KretCore).**

[![Documentation license: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Code examples license: MIT](https://img.shields.io/badge/examples-MIT-green.svg)](LICENSE-CODE)

**Polski:** To repozytorium jest centralnym źródłem dokumentacji rodziny języków **KLANG** (23 współpracujące języki KretOS / KretCore + powiązana technologia motywów KretTheme) — dla programistów, autorów rozszerzeń oraz asystentów programistycznych AI. Dokumentacja uczciwie rozdziela elementy zweryfikowane w **Windows Lab (FC05-02)** od częściowych implementacji, prototypów oraz projektów planowanych.

**English:** This repository is the central, version-aware documentation reference for the **KLANG** language family (23 cooperating KretOS / KretCore languages plus the related KretTheme theming technology), for human developers and AI coding assistants. It strictly separates syntax and behavior verified in **Windows Lab (FC05-02)** from partial runtimes, prototypes, and planned designs.

> **Documentation status:** Work in progress (synced against the KretOS 23-language catalog and **RuntimeLab FC05-02**). Listing a language or feature here does **not** imply stable release, frozen ABI, or production readiness. Always check the maturity tier and verification scope before using or generating code.

---

## KLANG Catalog — Current Status (23 Languages)

Status tiers follow the KretOS catalog and FC05-02 RuntimeLab evidence:

- **Windows Lab (8):** Working parser/compiler/runtime scope verified in Windows Lab (`FC05-02`); full production acceptance remains open.
- **Partial Lab (5):** Selected runtime, parser, or host components verified in Lab; full specification, text frontend, or Core integration remains open.
- **Prototype (3):** Limited proof-of-concept in a separate/cloud Lab or against simulated/virtual adapters; no full Core integration or approved standalone language syntax.
- **Planned / Design (7):** Approved design direction or contract specification without a confirmed production runtime.

### 1. Windows Lab (`8`)

| # | Language | Ext | Group | Verified Lab Scope & Status | Docs | Verified Examples |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | **KretDB** | `.kdb` | Data | Native Rust engine + C#/.NET host/FFI. Durable WAL recovery, typed KCS exchange, page integrity verification, Lab encryption & TTL tests. Full production acceptance open. | [`languages/kretdb/`](languages/kretdb/README.md) | [`examples/kretdb/`](examples/kretdb/) |
| 2 | **KDQL** | `.kdql` | Data | Rust lexer/parser/sema/evaluator + typed .NET layer. 113 conformance vectors, strict 10-type model, exact `DECIMAL(38,3)` average, named typed parameters. Full query scope & spec closure open. | [`languages/kdql/`](languages/kdql/README.md) | [`examples/kdql/`](examples/kdql/) |
| 3 | **KretScript** | `.krs` | Core | **Developer Preview.** Custom compiler to bytecode + VM + step debugging in Lab. Functions, records, generics, `Result<T, E>`, async tasks, KCS permission checks. Full Core lifecycle integration in progress. | [`languages/kretscript/`](languages/kretscript/README.md) | [`examples/kretscript/`](examples/kretscript/) |
| 4 | **KretConfig** | `.kcfg` | Core | Rust lossless CST parser/validator/editor + C#/.NET SDK. 15 valid + 30 invalid conformance fixtures, diff/patch, layered overrides, no implicit interpolation. Final 1.0 acceptance open. | [`languages/kretconfig/`](languages/kretconfig/README.md) | [`examples/kretconfig/`](examples/kretconfig/) |
| 5 | **KretShell** | `.ksh` | Core | Strict UTF-8 parser (`KretShell.Syntax`), pure evaluator, typed host pipelines (`@source \|> stage \|> sink: ...`), selected Core terminal commands. Full Windows scripting & unified command registry open. | [`languages/kretshell/`](languages/kretshell/README.md) | [`examples/kretshell/`](examples/kretshell/) |
| 6 | **KretM** | `.kmap` | Core | `kmap "1.0"` parser, dependency graph, layer/visibility rules, KretL identity binding (SHA-256), selected KretFS metadata checks. Final public tooling interfaces open. | [`languages/kretm/`](languages/kretm/README.md) | [`examples/kretm/`](examples/kretm/) |
| 7 | **KretFollow** | `.krfo` *(Lab: `.kfr`)* | Automation | `kretfollow "1.0"` rule compiler, durable observation history, adaptive polling on unavailable source, opaque KCS `DENIED`. Full collector set & KretFlow integration open. | [`languages/kretfollow/`](languages/kretfollow/README.md) | [`examples/kretfollow/`](examples/kretfollow/) |
| 8 | **KretSignal** | `.ksig` | Automation | `kretsignal "1.0"` compiler, durable event queue, `ACK` confirmations, delivery attempt history, KCS topic resource checks. Shared IPC/network transport open. | [`languages/kretsignal/`](languages/kretsignal/README.md) | [`examples/kretsignal/`](examples/kretsignal/) |

### 2. Partial Lab (`5`)

| # | Language | Ext | Group | Verified Lab Scope & Status | Docs | Verified Examples |
| ---: | --- | --- | --- | --- | --- | --- |
| 9 | **KretUI** | `.kui` | UI | Partial Lab: 7 native Rust runtime/presentation/KPIR/FFI crates + .NET host and revision-bound control event router (`LAB_PROVISIONAL`). **Text `.kui` frontend (`frontend-kretui`) is `NOT_IMPLEMENTED` in FC05-02**; no verified `.kui` source syntax yet. | *Planned (no `.kui` parser in FC05-02)* | *None (syntax unverified)* |
| 10 | **KretStyle** | `.kuis` | UI | Partial Lab: selected cascade rules and property registry in the presentation layer, separated from KretUI and KretTheme. **Text `.kuis` frontend (`frontend-kretstyle`) is `NOT_IMPLEMENTED` in FC05-02**; no verified `.kuis` source syntax yet. | *Planned (no `.kuis` parser in FC05-02)* | *None (syntax unverified)* |
| 11 | **KretL** | `.kretl` | Core | Partial Lab: `KretL.Frontend` (`manifestVersion "2.0"`), canonical semantic SHA-256 verification with KPV, project identity binding with KretM, resource/contract/execution profile vectors. Full registry & 2.0 semantics closure open. | [`languages/kretl/`](languages/kretl/README.md) | [`examples/kretl/`](examples/kretl/) |
| 12 | **KretPolicy** | `.krules` | Core | Partial Lab: native rule engine + `KretPolicy.KcsAdapter`, `KcsPolicyHost` reload, `PolicyReadGate` enforcing `default: deny` and in-flight revocation. Full integration with all Core/hardware services open. | [`languages/kretpolicy/`](languages/kretpolicy/README.md) | [`examples/kretpolicy/`](examples/kretpolicy/) |
| 13 | **KretMod** | `.kmod` | Core | Partial Lab: `KretMod.Sdk` (`ModuleResolver`) & CLI, 20 Lab scenarios covering `kretmod/1` JSON manifests, topological sort, cycle detection (`KMOD-CYCLE`), exact versions, bundle analysis, and revocation. Full runtime loading inside Core open. | [`languages/kretmod/`](languages/kretmod/README.md) | [`examples/kretmod/`](examples/kretmod/) |

### 3. Prototypes (`3`)

| # | Language | Ext | Group | Current Status | Docs / Examples |
| ---: | --- | --- | --- | --- | --- |
| 14 | **KretBridge** | `.kbridge` | Data | **Prototype.** Limited adapter path (`KcsBridgeBroker` in AppContainer / Job Object with `KretLink` RPC frames in Lab); no full Core integration or standalone `.kbridge` language syntax. | *Prototype — no standalone syntax docs* |
| 15 | **KretDevice** | `.kdev` | Automation | **Prototype (virtual/simulated devices only).** Host gate (`KcsDeviceGate`) tested with simulated devices. **The `.kdev` language does not exist until owner rules are approved.** No physical sensor/ESP32/smart-plug proof yet. | *Prototype — `.kdev` syntax not approved* |
| 16 | **KretAI** | `.krai` | Automation | **Prototype.** Controlled adapter prototype in an isolated cloud Lab; no `.krai` execution in KretCore and no accepted real-model integration. | *Prototype — no standalone syntax docs* |

### 4. Planned / Design (`7`)

| # | Language | Ext | Group | Current Status | Docs | Examples |
| ---: | --- | --- | --- | --- | --- | --- |
| 17 | **KretMapping** | `.krmp` | Data | **Planned / Approved Design.** Preparation and audit scope approved; no confirmed runtime or parser. | *Planned* | *None* |
| 18 | **KretLink** | `.klink` | Data | **Design / Specification (no confirmed production runtime).** Approved `klink "1.0"` contract format, parser (`KlinkParser.cs`), and `calc.klink` example exist in FC05-02 alongside Lab RPC endpoint proofs; production execution in Core remains open and `stream` methods are experimental/rejected in Lab (`D-KCS-13`). | [`languages/kretlink/`](languages/kretlink/README.md) | [`examples/kretlink/`](examples/kretlink/) *(spec example)* |
| 19 | **KretUniversal** | `.kret` | Core | **Planned / Approved Foundations.** Intended to combine sections of specialized Kret languages in one source; no confirmed combined compiler/runtime. | *Planned* | *None* |
| 20 | **KretFlow** | `.kflow` | Automation | **Planned / Approved Design.** Automation workflow role defined (`KretDevice -> KretFollow -> KretSignal -> KretFlow`); no current end-to-end execution proof. | *Planned* | *None* |
| 21 | **KretTemp** | `.ktd` | Data | **Planned / Direction Set.** Temporary/TTL state direction and file format assumptions defined; no confirmed runtime. | *Planned* | *None* |
| 22 | **KretTest** | `.ktest` | Core | **Planned / Approved Design.** Existing KretOS Lab tests are written in C#/.NET and Rust — they are **not** evidence of a `.ktest` runner. | *Planned* | *None* |
| 23 | **KretLocale** | `.klang` | UI | **Planned / Direction Set.** Localization & formatting direction linked to KretUI; no confirmed runtime or syntax. | *Planned* | *None* |

### Related technologies

- **KretTheme** is a related theming technology cooperating with `KretUI` and `KretStyle`, not a standalone programming language in the 23-language KLANG catalog.
- Other KretOS ecosystem components (`KretCore`, `KretEngine`, `KCS`, `KretFS`, `KretPackage` / `KPV`, `KretConnect`, `KretPanel`) may be referenced in integration notes; their own implementations and availability are governed separately.

---

## Repository Structure

Current repository layout (reflecting files that actually exist today):

```text
Kret-Languages/
├── README.md                 # Catalog overview, maturity tiers, rules, licensing
├── AGENTS.md                 # Strict grounding rules for AI coding assistants
├── llms.txt                  # Machine-readable index for LLMs and agents
├── LICENSE                   # CC BY 4.0 documentation license notice
├── LICENSE-CODE              # MIT license for code examples in examples/
├── languages/                # Specifications & Lab reference (12 FC05-02-backed languages)
│   ├── kretdb/README.md
│   ├── kdql/README.md
│   ├── kretscript/README.md
│   ├── kretconfig/README.md
│   ├── kretshell/README.md
│   ├── kretm/README.md
│   ├── kretfollow/README.md
│   ├── kretsignal/README.md
│   ├── kretl/README.md
│   ├── kretpolicy/README.md
│   ├── kretmod/README.md
│   └── kretlink/README.md    # Design/spec reference (no confirmed production runtime)
└── examples/                 # MIT-licensed examples strictly sourced from FC05-02
    ├── README.md
    ├── kretdb/
    ├── kdql/
    ├── kretscript/
    ├── kretconfig/
    ├── kretshell/
    ├── kretm/
    ├── kretfollow/
    ├── kretsignal/
    ├── kretl/
    ├── kretpolicy/
    ├── kretmod/
    └── kretlink/
```

Planned future directories (not yet created): `integrations/`, `tutorials/`, `sdk/`, `compatibility/`, `schemas/`.

---

## For AI Coding Assistants

AI assistants (including ChatGPT, Codex, Claude, Gemini, and other coding agents) should read [`AGENTS.md`](AGENTS.md) and [`llms.txt`](llms.txt) before generating or reviewing any Kret code.

When working with KLANG languages:

1. Identify the **language**, **maturity tier** (`Windows Lab`, `Partial Lab`, `Prototype`, or `Planned / Design`), **target runtime**, and **version**.
2. Prefer the matching documented specification in `languages/` over assumptions from similar languages (e.g., SQL, TOML, Rust, TypeScript).
3. Treat planned, prototype, or `NOT_IMPLEMENTED` frontends (including `.kui`, `.kuis`, `.kdev`, `.ktest`, `.kflow`, `.krmp`, `.kret`, `.ktd`, `.klang`, `.kbridge`, `.krai`) as **unverified** — never claim their syntax is executable or finalized.
4. **Never invent keywords, APIs, types, permissions, or syntax.**
5. Clearly distinguish **FC05-02 Lab-verified examples** (`examples/`) from specification-only examples (`examples/kretlink/calc.klink`) and conceptual sketches.
6. Cite the exact repository file and source version (e.g., `FC05-02`) where possible.

---

## Contributing

Contributions, issue reports, technical corrections, and verified examples are welcome. Please identify the relevant language, maturity tier, and source/Lab version, and label any unverified or illustrative snippet clearly.

---

## Licensing

This repository uses **two separate licenses**, unless a file clearly states otherwise:

- **Documentation** (Markdown, textual specifications, `README.md`, `AGENTS.md`, `llms.txt`, `languages/**`, explanatory material): **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See [`LICENSE`](LICENSE) and the [complete legal code](https://creativecommons.org/licenses/by/4.0/legalcode).
- **Executable / sample code** in `examples/`, where authored and distributed by this project: **MIT License**. See [`LICENSE-CODE`](LICENSE-CODE). A third-party example may have different terms and should be explicitly identified.

**Scope:** These licenses do **not** automatically license the KretCore / KretEngine implementation, KretOS applications, compilers, SDK implementations, or other separately distributed projects. Their licenses must be checked independently. Trademark rights and official endorsement are not granted by the documentation license.

**Attribution suggestion:** “Kret Languages documentation contributors, *Kret Languages*, CC BY 4.0”, with a link to this repository, the license, and a note describing changes when applicable.

---

## Project Ecosystem

Kret Languages is documentation associated with the **KretOS ecosystem**. Product interfaces, compatibility requirements, implementation status, and release decisions should always be verified against the relevant version-specific source.

## AI-Assisted Development

The KretOS Ecosystem is developed with the assistance of artificial intelligence tools.

AI is used to support code improvement, code optimization, documentation, testing, debugging, and technical analysis.

Project requirements, architectural decisions, security policies, and final implementation approvals remain under human control.

AI-assisted modifications are reviewed and validated before being accepted into the project.

**Development approach:** Human-directed, AI-assisted software engineering.
