# `babb@1.pack` — shape sketch (English, not the real pack)

**Candidate for discussion. Nothing here is decided or built.**
This is **English**, not a STREAM `.pack` file. Writing the actual pack would
commit to specific verbs at the wire level; that crosses the brainstorm gate.
This document is a proposal of what such a pack *would need to carry*.

Context: in STREAM, a pack is a hashed bundle of declarations adopted into a log
with one `BIND` entry. `si-units@1.pack` and `agent-ops@1.pack` already exist
and show the shape. The question: what would **Babb itself** contribute as its
own base pack?

---

## 1. A profile letter for Babb

STREAM already has `R:` for agent/machine run spans. Babb may want its own
profile to distinguish *Babb speaking* from *any agent run*.

- Candidate: **`B:`** — Babb's own records (QUERY/RESPOND/DEFER/RECOMMEND
  issued by the Babb conduit, as distinct from lower-level tool runs).
- Phases: `(` begin, `)` end, `*` sample, instant. A nudge could be an instant
  `B:RECOMMEND`; a reflective session could be `B:REFLECT(` / `B:REFLECT)`.
  (`REFLECT` is not a STREAM verb today — see §4.)

Open: does Babb want a profile at all, or is the existing `R:` sufficient with
a payload `kind:"babb"` marker?

---

## 2. Units Babb wants declared

STREAM's `si-units@1` and `agent-ops@1` cover time, money, bytes, energy, mass,
counts, and token-based accounting. Babb adds a small set of **channel-budget**
units:

| Unit | Dimension | Base? | Notes |
|---|---|---|---|
| `char` | characters | base | the atomic unit of a text channel |
| `sms_frame` | 160 chars | derived (`= 160 char`) | USSD / SMS single frame budget |
| `qr_frame` | bytes | base | QR-encodable payload budget |
| `ble_mtu` | bytes | base | BLE channel MTU |
| `turn` | async turns | base | one request/response round |
| `screen` | screens | base | one display's worth of rendered output |
| `attention_s` | seconds of attention | base | user-attention economy |

Reasoning: Babb needs to **price** its responses against a channel budget. Units
make `project(query, budget)` not a fuzzy hint but a deterministic constraint.

Open: are `attention_s` and `turn` real conserved quantities, or vocabulary
without conservation? (In the sense STREAM uses `conserved: true`.)

---

## 3. Views Babb wants declared

STREAM declares views like `view:balances@1` and `view:attribution@1`. Babb's
candidate base views:

| View | What it folds | Shows |
|---|---|---|
| `view:where-we-left-off@1` | last N records across all bands, filtered to open loops | the greeting line and its 1-4 options |
| `view:thin-channel@1` | parameterized by `budget` (chars/frame/turn) | the honest-lossy projection; obeys `budget_consumed` |
| `view:nudges@1` | folds Observe `ALERT` + rules in trade pack | list of pending nudges |
| `view:deferrals@1` | folds Learning `DEFER` records | things Babb refused to decide and why |
| `view:reconcile-report@1` | folds a merge event | the "merged with Sam" line + counts |
| `view:brain-why@1` | traces a nudge/recommend record to the rule that triggered it | the "why Babb nudged" output for pillar 5 |

Reasoning: these are the renderings that make the pillars visible. Each is a
pure fold; none is novel storage.

---

## 4. Verbs Babb may want to add beyond the standard 64

STREAM's position (via ZAKO Codebook Standard §8.1) is that *the task_code space
is fully allocated*. New verbs come only in minor-version additions. Distributions
needing new semantics use a custom domain.

Candidate Babb-specific needs that do *not* fit the 64:

| Need | Candidate handling |
|---|---|
| **REFLECT** — Babb pausing to re-read its own recent records | fits `Learning:LEARN` (0x3C) with a `kind: "reflect"` payload — **no new verb** |
| **PROMPT_USER** — Babb nudging unprompted | fits `Learning:RECOMMEND` (0x3E) — **no new verb** |
| **DRAFT** — Babb preparing a response that is held back | fits `Learning:DEFER` (0x3B) — **no new verb** |
| **PAIR_WITH** — Babb initiating a merge with another Babb | fits `Structural:JOIN` (0x12) with a scoped grant from `Identity:GRANT` (0x08) — **no new verb** |

**Conclusion:** no new verbs. Babb's needs decompose into the 64 cleanly. This
matters because it means the pack carries only declarations (units, views,
profile, rules), never a widening of the vocabulary.

---

## 5. Nudge rules (the heuristics that make Babb legible)

STREAM's unfolding kernel direction allows rules as declared, authorized
expressions: `head <- body` under four relation families (IN · IS · MAY · TO).
Babb's candidate base rules (English, not STREAM syntax):

- **R-greeting:** on session OPEN, project `view:where-we-left-off` within the
  channel's budget.
- **R-thin-channel-refusal:** on `CAPTURE` with a `kind: "decision"` whose
  payload has `magnitude > user.threshold` AND current channel budget `<=
  sms_frame`, DEFER with reason `"over thin-channel threshold"`.
- **R-stale-nudge:** on Observe `ALERT` older than `user.alert_ttl` without an
  ACT, RECOMMEND once; after that, silence.
- **R-pair-introduction:** on Structural `JOIN` from another Island with a
  scoped Identity `GRANT`, emit an `A`nnotation (NOTE) describing the scope.
- **R-brain-why:** on request `QUERY {kind:"why", ref:<record>}`, project
  `view:brain-why` returning the rule chain.

These are the kind of rules that a **trade pack** (`accountant@1.pack`,
`machinist@1.pack`) extends — the base `babb@1.pack` ships the shape; trade
packs ship the thresholds and the verb-specific triggers.

---

## 6. What the pack explicitly does *not* contain

- No **voice strings** — voice lives in a separate `voice@1.pack` or in config
  that isn't a pack at all. Voice changes faster than codebooks and shouldn't
  pollute shared vocabulary.
- No **personal data** — a user's `.babbrc` is a separate pack bound on top of
  `babb@1`.
- No **model-specific configuration** — the engine is swappable; the pack
  doesn't know which engine is running.
- No **UI code**. Views declare shape; rendering is downstream.

---

## 7. Size estimate and shape

STREAM's bundled packs are small text files. `si-units@1.pack` has ~15
declarations; `agent-ops@1.pack` has ~6. `babb@1.pack` candidate size:

- ~7 units (§2)
- ~6 views (§3)
- ~1 profile (§1)
- ~5 rules (§5)

**~19 declarations, likely well under 4 KB.** A design virtue, not a goal in
itself.

---

## 8. Questions for the owner

1. Does the **`B:` profile** earn its byte, or should Babb just use `R:` with a
   payload marker?
2. Are the **channel-budget units** (§2) the right set? Missing anything?
   Over-specified?
3. Which **nudge rules** (§5) belong in the base pack vs in a trade pack?
   Everything configurable probably belongs in trade packs / `.babbrc`.
4. Is **"no new verbs"** (§4) the right discipline, or should Babb propose a
   minor-version addition to the ZAKO Codebook (which would be a cross-repo
   decision, not a this-repo one)?

---

## 9. What happens when this is reacted to

If the owner greenlights the shape, the real artifact (a STREAM `.pack` file)
would be written in the `stream` repo's `packs/` directory, not here. That is a
build step, gated.

Until then this document lets us *talk about* what Babb-itself contributes
without pretending to have written it.
