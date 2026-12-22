# AGENTS.md — Instructions for AI Coding Assistants

> **Documentation license:** CC BY 4.0 ([`LICENSE`](LICENSE)). Code samples in `examples/` are licensed under MIT ([`LICENSE-CODE`](LICENSE-CODE)).
> **Source baseline:** KretOS 23-language KLANG catalog + **RuntimeLab FC05-02**.

This file defines mandatory rules for AI assistants (Codex, Claude, Gemini, ChatGPT, IDE agents, and automated reviewers) reading, explaining, or generating code for the **Kret Languages (KLANG)** ecosystem.

---

## 1. Non-Negotiable Grounding Rules

1. **Never invent syntax, keywords, types, operators, APIs, CLI flags, or KCS permissions.** If a construct is not documented in `languages/<id>/README.md` or demonstrated in `examples/<id>/`, state explicitly that it is **unverified / not documented in FC05-02**.
2. **Always state the maturity tier** before answering or generating code:
   - `Windows Lab` — verified Lab scope in FC05-02 (not yet frozen / production-accepted).
   - `Partial Lab` — partial runtime/parser scope in FC05-02.
   - `Prototype` — isolated/virtual Lab adapter proof; no approved standalone syntax.
   - `Planned / Design` — approved design or contract specification; no confirmed production runtime.
3. **Never confuse specification-only or conceptual examples with executable Lab code.**
4. **Never assume compatibility with mainstream languages.** For example:
   - `KDQL` is **not** arbitrary PostgreSQL/SQLite SQL (strict 10-type system, no implicit casts, `USING MODEL RELATIONAL|PARTITIONED`, `0 | [1-9][0-9]*` numbers without exponents or leading zeros).
   - `KretConfig` (`.kcfg`) is **not** TOML or INI (no root assignments, no implicit variable interpolation, no quoted keys, no `+` sign on numbers, no `NaN`/`Inf`, parent sections must be declared before child sections).
   - `KretShell` (`.ksh`) uses the single-line Lab profile (`KSH-1.0-SYN-LAB-PROFILE-01`: literal `\n`/`\r` rejected), `;` statement separators, `@cmd` / `cmd: args`, and `|>` pipelines, and rejects chained comparisons (`a == b == c`) and pipelines inside expressions (`let x = a |> b`).
   - `KretMod` (`.kmod`) in FC05-02 uses strict JSON with `"format": "kretmod/1"` (camelCase, no unmapped properties, no duplicate properties, mandatory 64-hex `sha256` and exact `id@version` contracts).
   - `KretFollow` uses `.krfo` in the KretOS catalog, while the FC05-02 Lab compiler (`FollowCompiler.cs`) checks `.kfr` filenames.
5. **Preserve KCS (Zero Trust) security semantics.** Never suggest bypassing `default: deny`, reusing revoked sessions, or treating declarative permission names inside `.klink` contracts as self-granting permissions in Core.
6. **Cite exact files** in this repository (`languages/<id>/README.md`, `examples/<id>/<file>`) and clearly flag `FC05-02` Lab boundaries.

---

## 2. Language Truth Matrix (23 KLANG Languages)

### Documented & Backed by Real FC05-02 Sources (`12`)

Only these 12 languages have `languages/<id>/README.md` and `examples/<id>/`:

| Language | Ext | Maturity Tier | Can Generate Verified Syntax? | Primary Reference |
| --- | --- | --- | --- | --- |
| **KretDB** | `.kdb` | Windows Lab | Yes — DDL & transactions via KDQL | [`languages/kretdb/README.md`](languages/kretdb/README.md) |
| **KDQL** | `.kdql` | Windows Lab | Yes — strict 10-type KDQL 1.0 subset | [`languages/kdql/README.md`](languages/kdql/README.md) |
| **KretScript** | `.krs` | Windows Lab (Dev Preview) | Yes — verified `.krs` grammar & examples | [`languages/kretscript/README.md`](languages/kretscript/README.md) |
| **KretConfig** | `.kcfg` | Windows Lab | Yes — strict `.kcfg` grammar | [`languages/kretconfig/README.md`](languages/kretconfig/README.md) |
| **KretShell** | `.ksh` | Windows Lab | Yes — `KretShell.Syntax` grammar | [`languages/kretshell/README.md`](languages/kretshell/README.md) |
| **KretM** | `.kmap` | Windows Lab | Yes — `kmap "1.0"` grammar | [`languages/kretm/README.md`](languages/kretm/README.md) |
| **KretFollow** | `.krfo` *(Lab `.kfr`)* | Windows Lab | Yes — `kretfollow "1.0"` grammar | [`languages/kretfollow/README.md`](languages/kretfollow/README.md) |
| **KretSignal** | `.ksig` | Windows Lab | Yes — `kretsignal "1.0"` grammar | [`languages/kretsignal/README.md`](languages/kretsignal/README.md) |
| **KretL** | `.kretl` | Partial Lab | Yes — `manifestVersion "2.0"` structure | [`languages/kretl/README.md`](languages/kretl/README.md) |
| **KretPolicy** | `.krules` | Partial Lab | Yes — verified embedded policy snippet only | [`languages/kretpolicy/README.md`](languages/kretpolicy/README.md) |
| **KretMod** | `.kmod` | Partial Lab | Yes — `kretmod/1` JSON manifest format | [`languages/kretmod/README.md`](languages/kretmod/README.md) |
| **KretLink** | `.klink` | **Design / Spec** | **Spec syntax only (`klink "1.0"`)** — no confirmed production runtime; `stream` experimental/rejected in Lab | [`languages/kretlink/README.md`](languages/kretlink/README.md) |

### Do NOT Generate Claimed-Real Syntax for These Languages (`11`)

These 11 languages have **no verified text-language parser/syntax in FC05-02**. If a user asks for code in any of them, explain their exact status and only provide clearly labeled conceptual pseudocode if explicitly requested:

| Language | Ext | Maturity Tier | Why Syntax Must NOT Be Presented as Verified |
| --- | --- | --- | --- |
| **KretUI** | `.kui` | Partial Lab | Runtime/presentation/KPIR/FFI crates exist in Lab (`LAB_PROVISIONAL`), but `frontend-kretui` (text `.kui` parser) is `NOT_IMPLEMENTED` in FC05-02. |
| **KretStyle** | `.kuis` | Partial Lab | Cascade rules & property registry exist in Lab, but `frontend-kretstyle` (text `.kuis` parser) is `NOT_IMPLEMENTED` in FC05-02. |
| **KretBridge** | `.kbridge` | Prototype | Lab has `KcsBridgeBroker` (isolated C# worker over `KretLink` RPC), not a verified `.kbridge` source language. |
| **KretDevice** | `.kdev` | Prototype | Virtual/simulated `KcsDeviceGate` only; FC05-02 explicitly states the `.kdev` language does not exist until owner rules are approved. |
| **KretAI** | `.krai` | Prototype | Controlled adapter prototype in cloud Lab; no `.krai` parser/runtime in FC05-02. |
| **KretMapping** | `.krmp` | Planned / Design | Approved design & audit scope only; no parser or runtime. |
| **KretUniversal** | `.kret` | Planned / Design | Approved architectural foundations only; no combined execution runtime. |
| **KretFlow** | `.kflow` | Planned / Design | Approved automation design only; no end-to-end execution proof. |
| **KretTemp** | `.ktd` | Planned / Design | Direction & format assumptions only; no confirmed runtime. |
| **KretTest** | `.ktest` | Planned / Design | Approved design only; KretOS Lab tests are written in C#/.NET and Rust, not a `.ktest` runner. |
| **KretLocale** | `.klang` | Planned / Design | Direction accepted; no confirmed runtime or syntax. |

Also note: **KretTheme** is a related theming technology paired with KretUI/KretStyle, not a standalone language in the 23-language catalog.

---

## 3. Repository Maintenance Rules

When updating this repository:

- Keep **dual licensing** intact: CC BY 4.0 (`LICENSE`) for documentation, MIT (`LICENSE-CODE`) for `examples/`.
- Only add files to `examples/` if they are verified against real Kret runtime/parser sources (or explicitly labeled as specification-only, like `examples/kretlink/calc.klink`).
- Whenever a language moves between tiers (e.g., `frontend-kretui` gets implemented or a Lab contract is frozen by the owner), update `README.md`, `AGENTS.md`, `llms.txt`, and the relevant `languages/<id>/README.md` together.
- Never claim `FROZEN`, `STABLE`, or `PRODUCTION` unless explicitly stated in the authoritative owner acceptance record.
