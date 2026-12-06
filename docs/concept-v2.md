# Babb (the agent) — conception log v2

Status: **active brainstorm, nothing decided or approved.** Continues
[`concept-v1.md`](concept-v1.md). Covers the arc from 2026-11-23 through
2026-12-06. Owner intent is marked; assistant proposals are marked.

The v1 log left Babb framed as a continuum of engines satisfying an invariant
contract, with compression over thin channels as the hard core. v2 is the story
of discovering that **most of the architecture Babb needs has already been
built** under other names, and of beginning to say more precisely what sits where.

---

## 9. The realization: the stack already exists

A sustained look across the Babb Works repos turned up a harder claim than any
proposal in v1: **Babb's data substrate, binary encoding, and sovereign composition
are already specified, and one of them already has a working Rust implementation.**
Nothing in this log invents the following; it recognises them.

- **Workwarrior** already holds the four primitives (task/time/journal/ledger), today
  by wrapping Taskwarrior + Timewarrior + jrnl + hledger (~164 MB across four
  toolchains). The weight is what Babb must shed; the shape is correct.
- **ww's `stream.log`** is already Babb-shaped — a frozen 5-field append-only log
  (`<ts> <OP> <action> <object> <ctx_json>`) with seven op codes
  (T/B/F/D/H/S/A), decomposed into "one record, four lenses" with the lenses
  named after the inventors of the instruments they emulate (Burroughs, Bundy,
  Dey, Hollerith, Pacioli …). Every lens is a pure projection; the log is the
  truth, the views are regenerable.
- **BitPads / BitLedger** already encode records on the wire — a Meta-byte protocol,
  40-bit double-entry, **conservation enforced at the wire level**, a Universal
  Domain for any conserved scalar, and a 4-bit binary pictography that ships
  concepts instead of words.
- **ZAKO** (the sovereign mobile OS, June 2026 Standard) **composes BitPads /
  BitLedger / Telux / Outstack into a working OS**, and — the finding that
  reframes this whole project — **ZAKO names Babb inside it**:

  > *"A ZAKO distribution — such as **Babb Cat** — is a specific expression of
  > this Standard on specific hardware."* (ZAKO Standard §1)

  > *"every entity — human, machine, **AI**, or service — [has] a self-sovereign
  > identity."* (ZAKO Standard §2.3)

**Consequence:** Babb-the-agent is not a thing to invent on top of the stack; it
is a first-class actor inside a composition the company is already building. The
dialogue's job shifts from *design a new system* to *reconcile what exists into
one coherent conception and fill the under-articulated parts*.

---

## 10. The ZAKO Codebook answers the encoding question

The ZAKO Codebook Standard supplies a **four-table intersection** that is
sufficient to represent any Babb record without a schema:

- **task_code** (6 bits, 64 verbs, all defined) — the verb.
- **domain** (2 bits + optional extension byte for Health, Academy, Location,
  Social, Agreement, Schedule, Media, Environment) — the context.
- **quantity_type** (6 bits per domain) — the unit.
- **account_pair** (4 bits per domain) — the relationship archetype.

The 64 task_codes are **eight bands of eight**, and the bands are exactly what
Babb is for:

| Band | Verbs (0–7 in each) |
|---|---|
| **System** 0x00–0x07 | POWER_CHANGE · MODE_CHANGE · GATE · RESTORE · CALIBRATE · ASSIGN_CLASS · SUSPEND · RESUME |
| **Identity** 0x08–0x0F | GRANT · REVOKE · DELEGATE · EXPIRE · CREATE · BIND · ATTEST · VERIFY |
| **Structural** 0x10–0x17 | OPEN · CLOSE · JOIN · LEAVE · REMOVE · COMMIT · AMEND · DISPUTE |
| **Exchange** 0x18–0x1F | SEND · RECEIVE · ACK · INVOICE · PAY · QUOTE · AGREE · COMPLETE |
| **Work** 0x20–0x27 | ASSIGN · START · PROGRESS · FINISH · INSPECT · REPORT · EXPENSE · TRAVEL |
| **Observe** 0x28–0x2F | OBSERVE · NOTE · JOURNAL · CAPTURE · MEASURE · ESTIMATE · COMPARE · ALERT |
| **Schedule** 0x30–0x37 | SCHEDULE · RESCHEDULE · CANCEL · REMIND · TRIGGER · RECUR · ATTEND · DELEGATE |
| **Learning** 0x38–0x3F | QUERY · RESPOND · ACT · DEFER · LEARN · TEACH · RECOMMEND · AUTOMATE |

Two normative details earn calling out:

- **JOURNAL invariant.** Any record with `task_code = 0x2A` (JOURNAL) **must**
  set `RESTRICT_FORWARD = 1`. A malformed JOURNAL is refused. Privacy becomes a
  wire property, not an application policy.
- **Agent records are first-class.** The Learning band (0x38–0x3F) exists so
  Babb's own actions — querying, responding, deferring, acting autonomously,
  recommending, automating — are records of their own, co-equal with Work and
  Observe. `DEFER` makes *"Babb knowing when not to be brief"* a protocol state,
  not a UI habit.

**This answers the v1 encoding question** (*"avoid note-text storage by using
words/concepts from tables for task entries and accounting"*): **the four tables
are the record.** Only `NOTE` (0x29) and `JOURNAL` (0x2A) ever carry prose, and
JOURNAL is unforwardable by construction.

---

## 11. The waist-band architecture (hourglass)

Babb is best drawn as a narrow-waist hourglass — one shape that composes down to
a candybar and up to a browser without the middle ever changing:

```
  CHANNELS      CLI · browser · SMS/USSD · QR · BLE · paper       ← swappable
  ────────
  ENGINES       regex+lookup → heuristics → sub-100M → frontier   ← swappable
                (which one runs is chosen by power + channel budget)
  ────────
  LENSES        task list · timesheet · journal · balance         ← pure projections,
                (ww Burroughs/Bundy/Pacioli — rendered, never stored)   regenerable
 ══════╪══════  THE CONTRACT:  capture(event) · project(query,budget) · reconcile(log)
  ╔════╧════╗
  ║  WAIST  ║   append-only log of CODEBOOK records = the four primitives as FACTS,
  ║ (Babb)  ║   chain-hashed. This is "where we left off." Prose never lives here.
  ╚════╤════╝
  ────────
  CODEBOOK      ZAKO task_code·domain·quantity·account  +  .babbrc personal shortcodes
  IDENTITY      ed25519 / DID / Island  (the per-person root)
  STORAGE       one append-only file + hashes
  RECONCILE     git-like merge of logs across instances (scoped by capability grant)
```

**Seven parts.** Three in the spine (invariant), one contract, three on the edges (swappable):

### Spine (identical everywhere)

1. **The Store / waist.** One append-only event log of ZAKO-codebook records.
   Facts, not words. Append-only → corrections are new events; chain-hash gives
   integrity and is literally the memory.
2. **The Codebook.** ZAKO's task/domain/quantity/account tables, extended by
   user-authored `.babbrc` shortcodes. Simultaneously the compression dictionary
   *and* the merge dictionary. Intimacy (a growing shared codebook) and pairing
   (a compatible one) are the **same** mechanism.
3. **Identity.** Ed25519 / DID / Island. Each person's Babb is a sovereign root;
   this is what makes *your* Babb unfakeable.

### The contract

Three operations. An engine is "a Babb" if and only if it satisfies them:

```
  capture(verb, domain, quantity, account_pair, payload) → frame_hash
    write one record to the local log; return its hash.

  project(lens, query, budget) → bytes
    read records; render a view bounded by the channel's budget;
    optionally emit a STATE_COMMIT nugget back into the log.

  reconcile(other_log) → merge_record
    merge a foreign log; emit AMEND records for anything corrected;
    respect capability grants.
```

### Edges (swappable)

4. **Lenses.** Pure functions `events → view`. A balance sheet is derived on
   demand, never stored. Regenerable, so they cost nothing to keep and cannot
   drift from the log.
5. **Engines.** The resolution ladder. Outstack power modes choose which engine
   runs. *"Compute when you can, answer when you must"* = expensive engines
   pre-bake nuggets into the log when plugged in; thin channels just *select*
   them.
6. **Channels.** CLI, browser, SMS, USSD, QR, BLE. A channel carries a *budget*
   (160 chars, one turn) into `project()`; resolution is a property of the
   channel, not of Babb.
7. **Reconciler.** Merges two logs when instances touch. Tractable *because*
   records are append-only hashed codebook facts. Pairing with the bookkeeper's
   Babb = a capability grant scoped to an Island sub-entity.

### Why this composes down

- **ESP32 / Nokia:** Store + Codebook + Lenses + regex engine + one channel. No
  model, no reconciler. Still a real Babb.
- **Phone (ZAKO):** add a heuristics/tiny-model engine + reconciler + more channels.
- **Laptop / browser:** add the frontier engine and the pre-baking step.

Same log, same codebook, same contract — so a record captured on the candybar
merges cleanly into the laptop's Babb months later.

---

## 12. STREAM is the waist (the second realization)

A separate and bigger discovery: **the waist is not a thing to design. It
exists, as working Rust code, at `github.com/babbworks/stream`.** STREAM is a
sister project that has already made nearly every architectural call sketched
above, and gone past us in three places.

### What STREAM already is

- A **~1-page hash-anchored kernel** (`spec/kernel.descriptor`,
  `sha256:fed5b36e…`). Every log's first line is literally
  `STREAM/1 kernel=sha256:<hash>`. Change a byte → different kernel.
- **Six Rust crates:** `stream-kernel` (`no_std`, builds for servers, WASM, and
  `thumbv7em-none-eabihf` — **i.e. microcontrollers today**), `stream-log`,
  `stream-books`, `stream-codec`, `stream-cli`, `stream-wasm`.
- **64 verbs adopted from the ZAKO Codebook**, with the two ZAKO name collisions
  resolved (`ASSIGN_CLASS` for 0x05 vs `ASSIGN` for 0x20; `DELEGATE_EVENT` for
  0x37 vs `DELEGATE` for 0x0A). Mapping back to ZAKO is **by code, not by name**.
- **Four fields, not five.** `<time> <type> <object> <payload>` where `type` is
  `[profile:]verb[phase]`. The old five-field ww `stream.log` enters through an
  importer, not unchanged.
- **Phases on the type byte.** `(` begin, `)` end, `*` sample, instant. A punch
  is one verb in two phases, not two records. The `type` byte packs
  `phase << 6 | code`.
- **Packs** (`packs/si-units@1.pack`, `packs/agent-ops@1.pack`): hashed bundles
  of declarations, adopted into a log with one `BIND` entry. *"A pack is how a
  log is set up and how an application is installed."* This is the `.babbrc`
  idea from v1 — in concrete, working form.
- **Agent records in use already.** A `profile:R` for "agent and machine run
  spans"; conserved units `tokens-in`, `tokens-out`, `tokens-cache-read`,
  `tokens-cache-write` already modeled in `agent-ops@1.pack`.
- **Run-form codec** (`stream-codec`): shared context once, deltas after.
  *"A meter reading drops from 110 bytes to 4; a mixed workload shrinks about
  half."* The one normative rule: `decode(encode(lines)) == lines` byte-for-byte.
- **Chain-hashed seals.** `chain = sha256(prev_chain || sha256_of_segment)`;
  first prev is 64 zeros.
- **34 tests passing** on a reference trial where incumbent tooling silently
  dropped a shift.

### How STREAM maps onto our architecture

| Our sketch | Where it already lives in STREAM |
|---|---|
| Waist record format | `spec/kernel.descriptor` |
| `capture` / `project` / `reconcile` | `append` / `view` / `seal`+chain |
| "Store facts, render words" | *"Balances, boards, traces and the applications themselves are functions of that log."* |
| `.babbrc` trade packs | **Packs** — real: hashed bundle + one `BIND` entry adopts it |
| Agent records | `profile:R`, `token-*` conserved units |
| Chain-hash + seals | Implemented; byte-level checked |
| Compression on the wire | `stream-codec` run form |
| Browser parity | `stream-wasm` |
| Nothing ever erased | Append-only; `AMEND` supersedes by reference |

### Where STREAM goes past v1

Three places where STREAM's current design is **ahead of this dialogue**:

1. **The unfolding-kernel direction.** Rather than a fixed 64-verb vocabulary as
   the whole language, the current proposal (`docs/overview/current-design-vision.md`,
   `docs/creation/review/15`) is a **finite relational evaluator** of eight forms
   (`relation · rule · action · activate · invoke · fresh · emit · retire`) that
   lets the reader acquire new vocabulary via recorded, checked, authorized
   definitions. Four relation families — **IN · IS · MAY · TO** — carry
   containment, typed claims, authority, and directed effects. The kernel is the
   smallest thing that can safely accept new rules; packs are the unfolding
   substrate.
2. **A labs discipline.** `labs/` is a formal experimentation system with
   `lab.json`, `engages`, `evidence`, per-lab `AGENTS.md`, and
   `design/tools/record.py` tooling. The most recent lab (2026-11-30, muse)
   re-asked all 128 matrix positions one by one for the right verb; agree 51,
   fills open 65, differ 7, split 3, rename 2 vs ZAKO — and separately assessed
   provenance of core concepts (24 seed rows; 17 retrospective resonance, 1
   direct lineage [Laws of Form], 1 independent reinvention [event sourcing],
   1 unearned projection kept on record as retracted).
3. **A versioned design register.** `design/` is the standard's own ledger —
   `inventory.json` (sha256 per file), `register/elements.csv`, `plans/`,
   `tools/record.py`. The project eats its own dog food; the design of the
   standard is itself a logged, inventoried, dispositioned thing.

### What this changes for Babb

**The waist is set.** Babb's narrow middle is the STREAM kernel. The question
*"what is Babb's waist?"* has a concrete answer, and the answer is not in this
repo — it is in `babbworks/stream`, with tests passing and WASM targets built.

**Babb's `capture / project / reconcile` are already named.** They're `append`,
`view`, and `seal`+chain, with semantics richer than our sketch.

**Agent budget is already typed.** The fields we proposed (`engine_id`,
`budget_consumed`, `codebook_version`) are already partly there as conserved
token units, run profiles, and pack version pinning.

**`.babbrc` has a working format.** It's a Pack. Trade packs become literal
`packs/accountant@1.pack`, `packs/machinist@1.pack`, each hashed, shareable,
stackable, with conflicts refused.

---

## 13. What remains under-articulated (owner, 2026-12-01)

Owner observation: *"tons about who he is and where and how we can be of great
service remain under-articulated."* Confirmed by reading STREAM. STREAM answers
**how** with precision but does not speak to **who Babb is as a companion**:

- **Voice, persona, scarcity-as-personality** — not a protocol concern. Nothing
  in STREAM touches this. (`babbworks/babb-state` has a prior-art voice spec for
  the heybabb-era Babb: *"Hey. I'm Babb. First person, present tense. Short
  sentences. No filler."* — kept as reference, not adopted.)
- **The USSD/160-char projection discipline.** `stream-codec` compresses the
  *wire*; Babb addressing a human at 160 chars is a different compression
  (relevance, honest lossiness, reachability) that lives above the waist.
- **"Where we left off" as a felt experience.** The log has it as data; Babb has
  to make it a greeting.
- **Many-Babbs merging as a human experience.** Grants and authority exist in
  STREAM; the *pair with the bookkeeper scoped to Q3* UX, and how two Babbs
  introduce themselves, are open.
- **`.babbrc` as *your* customization.** Packs are the format; what belongs in a
  *personal* pack (as distinct from a trade pack) is undecided.
- **Capture → reflect → nudge** as the daily loop. STREAM gives `CAPTURE`
  (0x2B) and `RECOMMEND` (0x3E); the beat between them is Babb's responsibility,
  not the protocol's.

See [`open-questions.md`](open-questions.md) for the four structured questions
and [`proposals/character-and-service.md`](proposals/character-and-service.md)
for concrete candidates to react to under each.

---

## 14. The honest state of things

**Design state:**
- Framing, pillars, reframe, compression thesis — captured in v1.
- Architecture (hourglass, waist, contract) — sketched above.
- ZAKO Codebook — fully read; confirmed as the right spine.
- STREAM — fully read; confirmed as the waist's working implementation.
- Dependency map (~164 MB of 4 foreign toolchains) — understood; STREAM already
  targets its removal.

**What is built:**
- **Workwarrior** (bash wrapping four tools) — real and in daily use.
- **heybabb v0.1.0** — real; Python CLI, compiled JSON, optional model.
- **BitPads v2 / BitLedger v3** — specs rich, implementation partial.
- **STREAM** — working Rust kernel, 34 tests, two packs, WASM + Cortex-M targets.
- **ZAKO** — specs comprehensive; daemons design-stage.
- **`babb-state`** — current heybabb character layer (voice/personality/templates).

**One real design seam:**
- The ww lens namespace (Burroughs/Bundy/Pacioli) vs the ZAKO/STREAM task_code
  names. Reconciled in principle (STREAM is canonical; ww letters become a view
  on top). The concrete table is [`codebook-reconciliation.md`](codebook-reconciliation.md).

**Nothing has been built or decided as a result of this dialogue.** This repo is
a brainstorm archive. The gate to any implementation remains closed.

---

## 15. What the next moves look like (candidates, none chosen)

See [`proposals/next-order-options.md`](proposals/next-order-options.md) for the
three natural follow-ons with pros/cons. In brief:

1. **Read `BabbCat-Implementation-Plan.md`** and the two `ACCOUNTING/` bridge
   docs — to learn how much of Babb-as-ZAKO-distribution is spec vs built.
2. **Produce a `babb@1.pack` sketch** (English, not the real `.pack`) — to
   concretize what verbs/declarations Babb itself contributes.
3. **Address the character question** — with voice samples and proposals under
   the four structured sub-questions.

Any order. Owner picks.
