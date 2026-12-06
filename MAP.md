# MAP — Where Babb's parts live

One page so the question *"where's the Babb AI project?"* has a direct answer.
Updated 2026-12-06.

## The conception (this repo)

| Repo | Role |
|---|---|
| `github.com/babbworks/babbs` | **Design home for Babb Personal Intelligence.** Brainstorm archive. Nothing built here. |

## The protocol / waist

| Repo | Role |
|---|---|
| `github.com/babbworks/stream` | **Working Rust kernel** that implements the append-only act-log at Babb's narrow middle. 64 verbs (adopted from ZAKO), phases on the type byte, canonical JSON payloads, chain-hashed seals, `no_std` target for microcontrollers, WASM for the browser. `main` at `588886f` as of 2026-12-01. |
| `github.com/babbworks/bitpads` + `bitpads-standard` | The compact wire protocol family that preceded STREAM; still the source of the Universal Domain archetypes referenced by STREAM's account-pair codebook. |
| `github.com/babbworks/bitledger` + `bitledger-standard` | Double-entry / conservation-invariant protocol. BitLedger's balance-preserving property is referenced by STREAM's domain=00 (Financial) and in Books views. |

## The character surface (already shipped)

| Repo | Role |
|---|---|
| `github.com/babbworks/heybabb` | **Offline-first CLI companion.** Python/Typer, compiled JSON knowledge, optional Claude mode. The already-living seed of Babb. |
| `github.com/babbworks/character` | The producer: scans a GitHub org and compiles the knowledge pack heybabb consumes. Portable to any org, not just Babb's. |
| `github.com/babbworks/babb-state` | **Current character layer** for heybabb: `personality.md`, `NOW.md`, `roadmap.md`, `response-templates.yml`. Greeting: *"Hey. I'm Babb."* Prior art for the character question in this repo. |

## The data substrate (four primitives)

| Repo | Role |
|---|---|
| `github.com/babbworks/warrior` | **Mobile and desktop work management.** Upstream of Workwarrior. Task/time/note/ledger as the Babb-facing surface. |
| Workwarrior (`ww`) | The bash-wrapped composition of Taskwarrior + Timewarrior + jrnl + hledger that today supplies the four primitives. The weight (~164 MB across 4 toolchains) STREAM aims to replace. |
| `github.com/babbworks/picowarrior` | ESP32-class target in the Warrior family. Lives in the direction Babb needs to serve at the low-resolution end of the continuum. |

## The composed OS

| Repo | Role |
|---|---|
| `github.com/babbworks/mobileos/ZAKO` | **Sovereign mobile OS** (June 2026 Standard) that composes BitPads/BitLedger and names *Babb Cat* as a distribution. The ZAKO Codebook Standard supplies STREAM's 64 verbs. Island/sub-entity addressing, Outstack power governance, Telux identity daemons. |
| `github.com/babbworks/outstack` | The five-mode power governance (FULL / NORMAL / CONSERVE / CRITICAL / EMERGENCY) referenced by ZAKO. |

## Company and site

| Repo | Role |
|---|---|
| `github.com/babbworks/Babb` | The Babb Works **Developer Index** — technical status log for all active repos. Not the agent project. |
| `github.com/babbworks/company-site` | Public site. Dispatches, product pages, catalogue. |
| `github.com/babbworks/Team` | Internal tooling: `newent`, services, meta. |
| (trashed 2026-11-29) `~/make/babb-home` | The former homepage; held `docs/babb-agent-concept-v1.md`. Rescued into this repo. Live copy still in Trash at `~/.local/share/Trash/files/babb-home/`. |

## Research sources Babb builds on

| Where | What |
|---|---|
| `~/making/research-sources/boundaryless/` | Simone Cicero's Platform Design Toolkit — the two engines (transaction cost + learning) and three social layers that map onto Babb. |
| `heavymap-restricted/research/boundaryless/` | Digest and applied-to-HeavyMap. Platform Design work for HeavyMap is separate from Babb's use of the same methodology. |

## Cross-references

- **`stream`'s** 64 verbs = **`ZAKO`'s** 64 task_codes = the vocabulary this repo expects to use for Babb's record format.
- **`babb-state`'s** `personality.md` = prior art for `docs/proposals/voice-samples-v0.md` in this repo.
- **`warrior`'s** four primitives = Babb's four-primitive spine.
- **`heybabb`'s** compiled-JSON offline pattern = the "compute when you can, answer when you must" move in miniature.

---

*If you add a Babb-adjacent repo, update this file in the same change.*
