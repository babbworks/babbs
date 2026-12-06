# Codebook Reconciliation — ww ↔ ZAKO ↔ STREAM

**Status: proposal (assistant), to be ratified by the owner. 2026-12-06.**

This is the design seam identified in both concept-v1 and concept-v2: two
parallel vocabularies for the same events. This file states the reconciliation
and gives the concrete mapping table.

---

## The situation

Three codebooks exist:

| Codebook | Width | Slots | Purpose |
|---|---|---|---|
| **ww op codes** | 1 letter (ASCII byte) | 7 in use (T · B · F · D · H · S · A) | A **router**: which lens this record belongs under |
| **ZAKO task_codes** | 6 bits | **64, all defined** | A **dictionary**: what verb happened |
| **STREAM verbs** | 6 bits + 2-bit phase | 64, adopted from ZAKO with 2 name collisions resolved | The working implementation of the ZAKO codebook |

They are **not competing**. They live at different altitudes of the same stack.
ww pushes semantics *down* into the free `action`/`object` string fields that
follow the letter; ZAKO pulls the same semantics *up* into the enum. STREAM is
ZAKO's enum made executable.

---

## The recommendation

**STREAM (= ZAKO) is canonical. ww op letters become a derived view on top.**

- The stored record is a STREAM entry with a 6-bit task_code plus a 2-bit phase
  (the one byte that packs `phase << 6 | code`).
- Any lens that wants the ww-familiar stream.log line renders the op letter
  **from the task_code at display time**. The letter is a projection, not a
  field.
- The seven ww lenses (Burroughs, Bundy, Pacioli, Dey, Hollerith, Frick, Board)
  become **selectors over task_code bands**, not independent namespaces.

Reasoning: the wire needs to be dense (STREAM's job); the stream needs to be
human-readable (ww's job). They were never disagreeing — they were answering
different questions. One canonical representation + a rendering function is the
right shape.

---

## The mapping table

Each ww op corresponds to a **band** of ZAKO/STREAM task_codes, not a single one.

| ww op | ww meaning | ZAKO/STREAM band | Primary verbs that fit |
|---|---|---|---|
| **T** | Task state transition | **Work 0x20–0x27** | ASSIGN, PROGRESS, FINISH, INSPECT, REPORT |
| **B** (Bundy) | Punch in/out | **Work 0x20–0x27** | START (0x21) begin-phase · FINISH (0x23) end-phase. In STREAM a punch is **one verb in two phases**, not two records. |
| **F** (Frick) | Measurement | **Observe 0x28–0x2F** | MEASURE (0x2C), ESTIMATE (0x2D), COMPARE (0x2E) |
| **D** (Dey) | Journal entry | **Observe 0x28–0x2F** | NOTE (0x29), JOURNAL (0x2A) *(RESTRICT_FORWARD=1 required)* |
| **H** (Hollerith) | Ledger posting | **Exchange 0x18–0x1F** (+ account_pair) | SEND, RECEIVE, PAY, INVOICE, QUOTE, AGREE, COMPLETE, ACK |
| **S** | System event | **System 0x00–0x07** | POWER_CHANGE, MODE_CHANGE, GATE, RESTORE, CALIBRATE, ASSIGN_CLASS, SUSPEND, RESUME |
| **A** | Annotation | **Observe 0x28–0x2F** | NOTE (0x29) |
| *(no ww op)* | — | **Learning 0x38–0x3F** | QUERY, RESPOND, ACT, DEFER, LEARN, TEACH, RECOMMEND, AUTOMATE — **Babb's own band** |
| *(no ww op)* | — | **Identity 0x08–0x0F** | GRANT, REVOKE, DELEGATE, EXPIRE, CREATE, BIND, ATTEST, VERIFY |
| *(no ww op)* | — | **Structural 0x10–0x17** | OPEN, CLOSE, JOIN, LEAVE, REMOVE, COMMIT, AMEND, DISPUTE |
| *(no ww op)* | — | **Schedule 0x30–0x37** | SCHEDULE, RESCHEDULE, CANCEL, REMIND, TRIGGER, RECUR, ATTEND, DELEGATE_EVENT |

## The ww lenses as selectors over bands

| ww lens | Inventor | Selects task_codes | Renders as |
|---|---|---|---|
| **Burroughs** | arithmetic rollups | reads `legs` + `use` across bands | aggregated totals |
| **Baldwin / Felt** | calculators | same | per-category subtotals |
| **Bundy** | time clocks | Work 0x21 (`START`) ↔ Work 0x23 (`FINISH`) pairs | timesheet / punch log |
| **Dey** | journal | Observe 0x29 `NOTE`, 0x2A `JOURNAL` | journal / commonplace book |
| **Grant** | cost accounts | Exchange 0x18–0x1F with account_pair cost-side | cost ledger |
| **Cooper** | shift schedules | Schedule 0x30–0x37 | shift roster |
| **Hollerith** | tabulating | Exchange 0x18–0x1F + Work 0x26 `EXPENSE` | general ledger |
| **Pacioli** | double-entry | Exchange + Financial domain pairs; balance invariants | balance sheet / P&L |
| **Board / Frick** | measurement | Observe 0x28 `OBSERVE`, 0x2C `MEASURE` | readings / dashboards |

---

## Notes and caveats

- **ZAKO has two name collisions**, which STREAM has already resolved:
  `ASSIGN` 0x05 (system resource-class assign) → `ASSIGN_CLASS` in STREAM;
  `DELEGATE` 0x37 (schedule event delegation) → `DELEGATE_EVENT` in STREAM.
  **Mapping across systems is by code, never by name.**
- **Phase (2 bits)** is a STREAM contribution: `(` begin / `)` end / `*` sample
  / instant. The ww five-field format did not have phases — it used separate op
  codes for open vs close. Phase is why STREAM is 4 fields, not 5.
- **The `A` annotation op** is **not** a ZAKO verb; it is a ww-local convention.
  In STREAM/ZAKO it collapses into `NOTE` (0x29) with a `linked_to` pointer in
  the payload.
- **Universal account_pair reservations** (`1101` Tally, `1110` Correction/Void,
  `1111` Compound Continuation) are domain-independent and apply to every lens.

---

## What this unlocks

- **One source of truth.** The log stores one shape; every lens renders.
- **The ww v1 importer can be deterministic.** For any legacy ww entry, the
  importer maps `(op, action, object)` → `(task_code, phase, object)` using this
  table.
- **Pairing stays tractable.** Two Babbs merge records at the task_code level;
  each renders them in whatever lens vocabulary they prefer locally.
- **Agent records join the stream natively.** Learning band 0x38–0x3F has no ww
  analogue because ww never recorded agent reasoning. Under STREAM, Babb's own
  actions are on the same wire as the human's actions, co-equal.

---

## Open items

1. Which ww profile files get rewritten against STREAM, and in what order
   (`workwarrior/services/stream` already exists on disk).
2. How a mixed log (some entries ZAKO-encoded, some ww-encoded legacy) is read:
   the kernel's rule is *entries are read under the declarations in force at
   their position*, so an importer binds the legacy mapping as a pack.
3. Whether the ww Workwarrior app continues to speak the letter vocabulary to
   users who prefer it, with STREAM underneath — likely yes.
