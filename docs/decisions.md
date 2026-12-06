# Decisions — confirmed vs open

ADR-style log of what has been decided in the Babb conception dialogue vs what
remains proposal. Decisions are cheap to add; move items here from
`open-questions.md` and `proposals/` only when the owner confirms.

Each entry: date — decision — who — status.

---

## Confirmed (owner approval given)

### D-01 · 2026-11-21 — Babb is a very personal agent for anyone doing consequential work
Status: **owner intent, stated plainly.**
> Not just business owners — anyone doing work that matters, day to day: tasks,
> notes, time, resources. Business buddy is the originating framing, not the
> ceiling.

### D-02 · 2026-11-21 — Babb must serve across the full resolution continuum
Status: **owner intent.**
> Rich CLI, browser, offline, 2G, intermittent/async, eventually USSD, down to
> candybar/KaiOS/ESP32-class devices. Non-negotiable. This is the architecture,
> not a feature list.

### D-03 · 2026-11-21 — The four primitives (tasks, notes, time, resources/money) are Babb's spine
Status: **owner intent.**
> Workwarrior, BitPads and BitLedger are already tangible expressions of these.

### D-04 · 2026-11-22 — All five pillars are equally critical
Status: **owner confirmation** (*"all 5 of those points are almost equally all
critical to our conception of Babb honestly"*).
> See [`pillars.md`](pillars.md). Removing any one leaves something that is not
> Babb.

### D-05 · 2026-11-22 — Babb is the continuity that borrows a model when available
Status: **owner endorsed** (continuum reframe; *"neither here nor there if we
define Babb in those states as having AI or not"*).
> Identity, memory, four-primitive spine and personality persist below both the
> channel and the engine.

### D-06 · 2026-11-22 — There is no clean line between "scripts" and "AI"
Status: **owner intent.**
> Continuum from regex+lookup → heuristics → sub-100M → frontier. Which engine
> runs is set by device and channel.

### D-07 · 2026-11-22 — Babb is defined by an invariant contract; engines are swappable
Status: **owner endorsed** (follows from D-05 / D-06).
> Engine is implementation detail; contract is Babb.

### D-08 · 2026-11-22 — `.babbrc` user-authored shortcodes, trade packs as the shared form
Status: **owner confirmation** (*"enabling users to create and assign shortcodes
and symbols is akin to customizing bashrc"*).
> Realized by STREAM Packs; see `codebook-reconciliation.md` and `concept-v2.md`.

### D-09 · 2026-11-22 — heybabb is the already-living seed to lead with
Status: **owner clarification** (*"the sensible 'babb character' repo and name
to lead with"*; X handle exists).

### D-10 · 2026-11-22 — HeavyMap platform-design work is separate from Babb's
Status: **owner instruction** (*"heavymap work for platform design is
separate"*).
> Babb references Boundaryless material from the raw sources; it does not touch
> HeavyMap's restricted registers.

### D-11 · 2026-11-21 — WORK / Tasktivity + repo-owned registers are authoritative; Linear is optional
Status: **owner decision** (per global instructions updated 2026-11-21).
> No Linear ticket is a prerequisite for Babb work.

### D-12 · 2026-12-06 — Consolidate Babb Personal Intelligence conception into `github.com/babbworks/babbs`
Status: **owner approval given** (*"putting it all in babbs for now sounds
good"*).
> This repo. Local-only until the owner pushes.

### D-13 · 2026-12-06 — Nothing is to be built from this brainstorm until a design doc is approved
Status: **owner-aligned** (follows D-05, D-07; superpowers brainstorming gate).
> Covers code, specs, protocol artifacts, pitch copy, roadmaps-as-plans.

---

## Proposals pending (assistant, owner has not confirmed)

### P-01 · 2026-11-23 — Interaction loop is `capture → reflect → nudge`
Source: [`concept-v1.md`](concept-v1.md) §7.
Owner note: *"not sure yet — deliberately left open."*
Status: **open**; see `open-questions.md`.

### P-02 · 2026-11-30 — Babb's architecture is a narrow-waist hourglass
Source: [`concept-v2.md`](concept-v2.md) §11.
Status: **proposal**; not objected to; not yet explicitly approved.

### P-03 · 2026-11-30 — The waist's API is three operations: `capture`, `project`, `reconcile`
Source: [`concept-v2.md`](concept-v2.md) §11.
Status: **proposal**; STREAM provides concrete names (`append`, `view`,
`seal+chain`).

### P-04 · 2026-12-01 — STREAM (= ZAKO Codebook) is Babb's canonical record format
Source: [`concept-v2.md`](concept-v2.md) §12;
[`codebook-reconciliation.md`](codebook-reconciliation.md).
Status: **proposal**; aligns with prior work (STREAM already implements this);
owner has not explicitly ratified "one codebook, not two."

### P-05 · 2026-12-01 — ww op letters become a derived view on STREAM task_codes
Source: [`codebook-reconciliation.md`](codebook-reconciliation.md).
Status: **proposal**; the direction has been endorsed in dialogue but no
migration decision has been made.

### P-06 · 2026-12-01 — Babb adds three fields over STREAM: `codebook_version`, `budget_consumed`, `engine_id`
Source: [`concept-v2.md`](concept-v2.md) §11.
Status: **proposal**; STREAM already has partial coverage (pack version pinning,
conserved token units, run profiles). May be redundant in part.

### P-07 · 2026-12-06 — `babbs` repo description is rededicated from BASICS Personal Business System
Source: this consolidation.
Status: **proposal**; local-only until owner pushes / edits GitHub settings.

---

## Retired / Superseded

*(none yet)*

---

## How to update this file

- Move an item from P- to D- only on explicit owner approval. Note the date and
  the owner's own words when short enough.
- Never silently change a D- entry. Strike through in place and add a new
  entry with the new decision.
- If an item is retired without a replacement, move it to **Retired / Superseded**
  with a date and a one-line reason.
