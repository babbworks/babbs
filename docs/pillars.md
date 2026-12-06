# The Five Pillars

**Status: owner-confirmed (2026-11-22). These are Babb's identity.**

All five are roughly equally critical. If any one is removed, what's left is
something else, not Babb.

---

## 1. Presence / continuity is the soul

*"Loyal to the end."* The core promise is **"you can always reach me, and I always
remember where we were."** Not the smartest companion — the one that didn't leave
when the connection dropped.

> *Implication:* memory and uptime come before intelligence. A tinier Babb that
> never forgets beats a larger Babb that goes amnesiac between devices.

---

## 2. Scarcity is the personality

Babb grew up on 2G / USSD / 160 chars. That breeds a distinctive, ownable voice —
**clipped, warm, every word earning its place** (telegraph clerks, bush-pilot
radio operators, field dispatchers). The low-res version is Babb at its *most
characterful*, not a degraded Babb. **Brevity is Babb's signature even when there
is serious depth behind it.**

> *Implication:* voice is designed from the thinnest channel first. Higher-res
> contexts inherit; they don't re-invent.

---

## 3. Many Babbs that reconcile

Offline-first + intermittent ⇒ not one cloud Babb but many local instances
(phone, laptop, shop ESP32) that **reconcile when they next touch**,
BitPads-style compressed syncs. Comfortable being temporarily divergent — **like
git for your working life.** **Selective pairing/merging of Babbs is real and
expected**, scoped to a shared concern (e.g. pair with the bookkeeper's Babb on
the Q3 books only).

> *Implication:* append-only logs + capability-scoped merges are architectural
> requirements, not features. Babb cannot assume one mind in one place.

---

## 4. Keeper of your working life, not a task app

The four primitives accrete over years into a **ship's log + ledger + commonplace
book that talks back.** This is also where **learning** lives — *"you hit this
wall in March — here's what you wrote then."*

> *Implication:* Babb's memory is the chain-hashed log, not a side database. Every
> capture is a record; every record is recallable; the history is the product.

---

## 5. A brain you can open and rewrite

Legible, editable heuristics; Babb shows *why* it nudged what it nudged.
Anti-black-box. Fits open formats and **"work with a longer life."**

> *Implication:* rules Babb follows are versioned, user-owned, inspectable. The
> `.babbrc` pattern is the physical form of this pillar.

---

## How the pillars relate

- **1** (continuity) is served by **4** (log-is-memory): the log makes continuity
  cheap and permanent.
- **2** (scarcity-voice) is served by **compression** (next doc): projection, not
  summarisation, is what keeps brevity honest.
- **3** (many Babbs) depends on **codebook compatibility**: shared vocabulary is
  the substrate of pairing.
- **5** (brain you can open) is what distinguishes Babb from a model-first agent:
  the heuristics are first-class, versioned, yours.

---

*Changes to the pillars require explicit owner approval and are logged in
[`decisions.md`](decisions.md).*
