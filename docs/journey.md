# Journey — how we got here

A narrative of the Babb conception dialogue in eight phases, from the opening
brief (2026-11-21) to the point of consolidation (2026-12-06). Each phase is a
turn of the thinking, not a project milestone. Honest about what moved and what
was discovered to already exist.

---

## Phase 1 — Framing (2026-11-21)

The owner's brief: *"starting to conceptualize the design of a unique kind of
'AI' for our company named Babb."* The AI shares the company name for now.
Dialogue, not specification. Low-tech / low-resource framing explicit from the
first sentence.

That framing produced the shape of the whole arc:
- Babb is a **very personal agent** for anyone doing consequential work.
- Classical in angle, business-buddy in origin.
- Four primitives as the spine of human activity: **tasks, notes, time, money**.
- Must serve *"through thick and thin at the highest and lowest resolution
  available"* — rich CLI, browser, offline, 2G, intermittent, USSD-eventually,
  Nokia candybar / Android Go / KaiOS / ESP32-class.

The **five pillars** emerged and were owner-confirmed as all roughly equally
critical: presence/continuity, scarcity-as-personality, many-Babbs-that-reconcile,
keeper-of-working-life, brain-you-can-open.

---

## Phase 2 — The reframe (2026-11-22)

The pivotal reframe the whole log pivots on:

> **"Babb is not the model — Babb is the continuity that borrows a model when
> one is available."**

Identity, memory, the four-primitive spine, and the personality all persist
*below* both the channel and the engine. *"Highest and lowest resolution"* is not
a feature list; it is the architecture.

Owner refinement: there is **no clean line between "scripts" and "AI"** — it is
a continuum (regex+lookup → compressed heuristics → sub-100M model → frontier
model). Where any given Babb sits on that curve is an implementation detail set
by the device and channel.

Consequence: **Babb is defined by an invariant contract; each resolution tier is
a different engine that satisfies the same contract.** Swappable engines; the
contract is the thing that is actually Babb. First sketch of the loop:
**capture → reflect → nudge.**

---

## Phase 3 — Compression as the hard problem (2026-11-22)

Owner named the real test:

> *"Compress a reply about one aspect of a balance sheet into a USSD line while
> the full books sit behind it."*

That gave the conception its center of gravity:
- **"Store facts, render words"** — prose is a projection, not storage.
- Three muscles: **relevance, honest lossiness, reachability.**
- **"Compute when you can, answer when you must"** — expensive engines pre-bake
  nuggets; thin channels select them. Babb *time-shifts* intelligence.
- **Intimacy as compression** — a growing shared private codebook. The longer
  you work together, the more Babb can say in 160 chars.
- **`.babbrc`** — user-authored shortcodes, *"akin to customizing bashrc"*; trade
  packs as the shared-codebook distribution form.
- Knowing *not* to be brief — the resolution the channel affords vs the
  resolution the message demands.

---

## Phase 4 — heybabb as the living seed (2026-11-22)

Owner clarification: today `heybabb` is *"mostly a window into Babb-company
repos/resources"* — but it is the **sensible "babb character" repo and name to
lead with**, and there is already an X / Twitter handle for it. heybabb has the
skeleton: offline-first CLI, compiled JSON knowledge, optional model, a name,
a repo, a character with a voice.

The pivot from heybabb-today to Babb-at-large is small: today `character`
compiles a knowledge pack from a **GitHub org**; tomorrow it compiles a
**cognition pack from the user's own tasks/notes/time/ledger**, and the same
heybabb serves *the user* instead of *"about Babb the company."* Same machinery,
turned to face the user.

---

## Phase 5 — The Boundaryless / Platform Design parallel (2026-11-22)

Prior exercises had applied Simone Cicero's **Platform Design Toolkit** to
HeavyMap. That methodology turned out to be direct fuel for Babb (while kept
cleanly separate from HeavyMap's own registers at the owner's instruction).

- **The two essential platform jobs** = Babb's two engines:
  (1) reduce transaction cost (Babb's compression mission);
  (2) be an engine of learning (Babb's learning side).
- **Learning-engine structure** — four parts (**input · inference · action ·
  feedback**) across three moments (onboarding · getting better · catching new
  opportunities) — reusable off the shelf.
- **Three social layers** — individual / relational / ecosystem — map onto
  **single / paired / many Babbs**.
- **Outside-in, not from capabilities.** Design from the user's recurring
  transactions with their own work.

---

## Phase 6 — Discovering the stack was already built (2026-11-24 onward)

The pivotal phase. Instead of inventing, we found the pieces:

- **Workwarrior already holds the four primitives** (task/time/journal/ledger),
  wrapping ~164 MB of foreign toolchains that Babb needs to shed.
- **ww's `stream.log` is already the right spine** — a frozen 5-field
  append-only log with seven op codes (T/B/F/D/H/S/A) and inventor-named lenses
  (Burroughs/Bundy/Pacioli…), each a pure projection over the event set.
- **BitPads / BitLedger** already encode records on the wire at bit level —
  conservation enforced at the wire, Universal Domain for any conserved scalar,
  4-bit binary pictography shipping concepts rather than words.
- **ZAKO** (sovereign mobile OS, June 2026 Standard) composes all of this and
  **already names Babb Cat** as a distribution. ZAKO gives every entity —
  human, machine, **AI**, or service — a self-sovereign identity.

The ZAKO **Codebook Standard** defined the full ontology we were about to try
to build: **64 task_codes in 8 bands**, 2-bit domain + custom extension, 6-bit
quantity types per domain, 4-bit account_pair archetypes, universal
`1101/1110/1111` reservations (Commit / Void / Compound-Continue).

Critical findings:
- **Babb's four primitives are literally verb bands**: Work (0x20–0x27),
  Observe (0x28–0x2F), Exchange (0x18–0x1F) — and Babb's own actions get their
  own band: **Learning (0x38–0x3F): QUERY · RESPOND · ACT · DEFER · LEARN ·
  TEACH · RECOMMEND · AUTOMATE.**
- **"Store facts, render words" is the ZAKO wire format.** Prose only survives
  in `NOTE` / `JOURNAL` payloads.
- **"Compute when you can, answer when you must" is Outstack.** Five power
  modes (FULL → EMERGENCY) govern when the Learning Engine fires.
- **Offline-first over SMS/QR/BLE/IP** is ZAKO §2.4, non-negotiable.
- **Many-Babbs-that-reconcile** is the Island + capability-grant model.

---

## Phase 7 — The waist-band architecture (2026-11-30 — 2026-12-01)

With the pieces in hand, we drew Babb as a **narrow-waist hourglass**: channels
and engines swappable above; identity, codebook, storage, reconciler below;
three operations as the contract across the middle.

Spine: **Store / Codebook / Identity.** Contract: **capture / project /
reconcile.** Edges: **Lenses / Engines / Channels / Reconciler.**

The waist proposal then made two further concrete calls:
1. Adopt ZAKO's codebook as the **canonical record format** — one codebook,
   not two.
2. Define the waist's API as **three operations only** (capture, project,
   reconcile), with three Babb-specific additions above what ZAKO specifies
   (`codebook_version`, `budget_consumed`, `engine_id`).

The one acknowledged design seam: **ww lens names (Burroughs/Bundy/Pacioli) vs
ZAKO task_codes** — clean fix is to make ww's letters a *derived view* on
ZAKO's codes.

---

## Phase 8 — STREAM is the waist (2026-12-01)

A later look at `github.com/babbworks/stream` turned up the biggest finding of
the whole arc: **the waist is not a thing to design. It exists, as working Rust
code.** `main` clean, `origin` in sync, 34 tests passing, `no_std` kernel
targeting `thumbv7em-none-eabihf` (Cortex-M) and WASM.

STREAM has already made the architectural calls — 64 verbs adopted from ZAKO
(with name collisions resolved), 4 fields not 5, phases on the type byte, packs
for `.babbrc`-style installation, agent records first-class with conserved
token units, a run-form codec for wire compression, chain-hashed seals, a
versioned design register, a formal labs discipline.

STREAM has also gone **past** the dialogue in three places: an unfolding-kernel
direction (eight forms: relation / rule / action / activate / invoke / fresh /
emit / retire; four relation families IN / IS / MAY / TO), a labs system with
`record.py` tooling, and a design register that inventories every file by
sha256.

### What this changed

- Babb's waist question → answered. The waist is `github.com/babbworks/stream`.
- `capture / project / reconcile` → already named in STREAM as `append / view /
  seal+chain`.
- `.babbrc` → already a format: **Packs**.
- Agent budget, engine id, codebook version → partly in STREAM already as
  `profile:R`, conserved token units, pack name/version pinning.

### What the owner noted remains thin

> *"Tons about who he is and where and how we can be of great service remain
> under-articulated."*

Correct. STREAM is the biology, not the person. **Voice, daily shape, service
signature, relationship topology** — all live above the waist and all are open.
Four structured questions were posed; concrete candidates to react to are drafted
in [`proposals/character-and-service.md`](proposals/character-and-service.md).

---

## Where we are (2026-12-06)

- **Protocol floor:** set, in STREAM.
- **Record ontology:** set, in ZAKO's Codebook.
- **Conception:** captured in `concept-v1.md` and `concept-v2.md`.
- **Journey:** this file.
- **Open work:** the character/service questions, the single design seam (ww
  lens names ↔ STREAM verb names), and the candidate next moves.
- **Built:** nothing — this is still a brainstorm archive.
