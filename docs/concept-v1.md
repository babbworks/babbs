# Babb (the agent) — conception log v1

> **Rescue note (2026-12-06):** This file is the Nov 21–22 concept log as it stood
> on 2026-11-22, rescued intact from `~/make/babb-home/docs/babb-agent-concept-v1.md`
> after the `babb-home` repo was moved to Trash on 2026-11-29. Content below is
> **unchanged** from the rescued original; only this rescue note has been added.
> The continuation covering Nov 23 – Dec 6 is in [`concept-v2.md`](concept-v2.md).

---

Status: **active brainstorm, nothing decided or approved.** This is a running
capture of an exploratory dialogue, not a design doc and not a set of
commitments. Owner intent is marked as such; assistant proposals are marked as
proposals with their reasoning. Started 2026-11-21, updated 2026-11-22.

Related: `products/heybabb/` (already-shipped seed), the mascot in
`_includes/sysbar.html`, Workwarrior / BitPads / BitLedger (the four-primitive
tools), and the Platform Design (Boundaryless) material — see §6.

---

## 1. What Babb is (owner intent)

Babb is a **very personal agent** for owners of businesses and projects — and,
more broadly, for any person doing consequential work. Its job is to help people
**make progress and learn effectively, day to day**, as they carry out tasks,
explorations, experiments and obligations.

- "Business buddy" is the **originating** concept, but the real angle is
  **classical and timeless**: almost any human undertaking reduces to four
  primitives — **actions (tasks), notes, time spent, and resources/money**.
  Workwarrior, BitPads and BitLedger are already tangible expressions of this.
- Mirroring the company (operating across the harshest conditions and vastest
  distances), Babb must **serve a person through thick and thin, at the highest
  and lowest resolution available given the user's circumstances**: rich CLI,
  browser, offline, 2G, intermittent/async transmission, eventually USSD, even
  simple devices (Nokia candybar, Android Go, KaiOS, ESP32-class).
- Babb is the **personality-based conduit** for accessing and interacting with a
  growing suite of fundamental tools (Assemble, Warrior [possibly just "Warrior"],
  Pitch, Pairs, …). It may become a fairly **scriptable "AI"** that **uses and
  celebrates** various low-parameter LLMs as a companion to a person as they work
  and learn.

The interaction model is **not yet decided** ("I'm not sure yet what interacting
with Babb looks like").

---

## 2. The reframe we converged on (assistant proposal, owner endorsed)

**Babb is not the model — Babb is the continuity that borrows a model when one is
available.** Identity, memory, the four-primitive spine and the personality
persist *below* both the channel and the LLM. "Highest and lowest resolution"
isn't a feature list; it's the whole architecture.

Refinement from the owner: there is **no clean line between "scripts" and "AI."**
It is a **continuum** — regex + lookup tables → compressed heuristics → a sub-100M
model → a frontier model in a browser. Where a given Babb sits on the curve is an
**implementation detail set by the device and channel**, not a change in what Babb
is. At small scale a tiny model and "an elaborate set of scripts + compressed
heuristics" are the same animal; whether it is "AI" is neither here nor there.

Consequence: **Babb is defined by an invariant contract; each resolution tier is a
different engine that satisfies the same contract.** The engine is swappable; the
contract is the thing that is actually Babb.

---

## 3. The five pillars (all roughly equally critical — owner confirmed)

1. **Presence / continuity is the soul.** "Loyal to the end." The core promise is
   *"you can always reach me, and I always remember where we were."* Not the
   smartest companion — the one that didn't leave when the connection dropped.
2. **Scarcity is the personality.** Babb grew up on 2G / USSD / 160 chars. That
   breeds a distinctive, ownable voice — clipped, warm, every word earning its
   place (telegraph clerks, bush-pilot radio operators, field dispatchers). The
   low-res version is Babb at its *most characterful*, not a degraded Babb.
   **Brevity is Babb's signature even when there is serious depth behind it.**
3. **Many Babbs that reconcile.** Offline-first + intermittent ⇒ not one cloud
   Babb but many local instances (phone, laptop, shop ESP32) that **reconcile when
   they next touch**, BitPads-style compressed syncs. Comfortable being temporarily
   divergent — like git for your working life. **Selective pairing/merging of
   Babbs is real and expected**, scoped to a shared concern (e.g. pair with the
   bookkeeper's Babb on the Q3 books only).
4. **Keeper of your working life, not a task app.** The four primitives accrete
   over years into a ship's log + ledger + commonplace book that talks back. This
   is also where **learning** lives ("you hit this wall in March — here's what you
   wrote then").
5. **A brain you can open and rewrite.** Legible, editable heuristics; Babb shows
   *why* it nudged what it nudged. Anti-black-box. Fits open formats and
   "work with a longer life."

---

## 4. Center of gravity: honest compression over thin channels (owner: "the tough art and science")

The hard core: **compress a reply about (say) one aspect of a balance sheet into a
USSD line while the full books sit behind it.** Framing:

- Babb is **not compressing the knowledge — it is projecting it.** The ledger stays
  full-fidelity and local; only the *expression* thins.
- Three muscles: **relevance** (say the one number that changes a decision now —
  this is where "where we left off" memory earns its rent); **honest lossiness**
  (a short answer must be true at the resolution given and must flag its own
  caveats — meaning-preserving even when lossy, echoing BitLedger's
  balance-preserving property); **reachability** (depth is always one cheap turn
  away).
- The low-res UI is a **navigable outline over async turns** (teletext / phone
  trees / Gopher) — depth reached by traversal, not volume. Worked sketch:

  ```
  >  cash position?
  <  cash 42k, ↓8k vs last mo. tight but ok.
     1=why down  2=runway  3=who's owed  4=full
  >  2
  <  runway ~2.6mo at current burn. *assumes Q4 invoices land.
     1=if they slip  2=cut scenarios  3=back
  ```

- **Compute when you can, answer when you must.** Expensive cognition (digesting
  the books into ready-to-serve nuggets) happens when resources allow (plugged in,
  wifi, overnight, big model). The thin channel then just *selects* a pre-baked
  nugget. This is the `character` → `heybabb` lineage generalized: compile richly
  when you can, serve cheaply forever. Babb **time-shifts** its intelligence.
- **Intimacy as compression (candidate secret weapon).** The longer you work
  together, the *more* Babb can say in 160 chars, via a growing shared private
  codebook. Brevity *deepens* as the relationship does; unfakeable — a fresh Babb
  can't do it, *your* Babb can.

### User-authored shorthand = `.babbrc` (owner analogy: "akin to customizing bashrc")

- Your shortcodes, symbols, nudge thresholds and escalation rules as **legible,
  versioned config you own**.
- Solves cold-start for intimacy: ship **trade packs** (machinist, accountant,
  founder); fork and diverge — "oh-my-zsh for your working life." Candidate home:
  Workwarrior's existing `community` shared-collections space.
- Makes **merging tractable**: shared codebook = shared compression dictionary =
  clean reconcile. **Codebook compatibility is the substrate of pairing.**

### Knowing when *not* to be brief (owner: "we'll need to figure out when Babb points user toward longer communications")

- Babb tracks two different things and never confuses them: **the resolution the
  channel affords** vs **the resolution the message demands.**
- When demand exceeds what the channel can safely carry (irreversible, large,
  legally final, genuinely ambiguous), Babb's move is to **withhold and flag**:
  *"won't decide this at 160 chars — here's the one-line why, open the laptop."*
- Partly heuristic (magnitude, irreversibility), partly `.babbrc` ("never finalize
  >$5k on thin channels"), partly learned. That rare long pause *is* the loyalty.

---

## 5. The on-ramp: heybabb is the already-living seed (owner clarification)

- Today `heybabb` is **mostly a window into Babb-company repos/resources** — but it
  is the **sensible "babb character" repo and name to lead with**, and there is an
  **X / Twitter handle** for it already.
- It already has the skeleton: offline-first CLI, compiled knowledge pack, optional
  model on top, a name, a repo, a character with a voice.
- The pivot is small conceptually: today `character` compiles a knowledge pack from
  a **GitHub org**; tomorrow it compiles a **cognition pack from the user's own
  tasks/notes/time/ledger**, and the same heybabb serves *the user* instead of
  "about Babb the company." Same machinery, turned to face the user. The X handle
  means Babb can also keep a public voice in the same terse register.

---

## 6. Parallel insights: Platform Design (Boundaryless / Simone Cicero)

Prior exercises applied the Boundaryless **Platform Design Toolkit** to HeavyMap.
That methodology is unexpectedly direct fuel for Babb.

**Where the material lives (file map):**
- Raw sources: `~/making/research-sources/boundaryless/` — New Foundations white
  paper (PDF), three Cicero essays (Remixing the Principles; Engines of Learning;
  Reducing Transaction Cost), official canvas PNGs.
- Digest/library: `heavymap-restricted/research/boundaryless/` — `understanding.md`,
  `techniques.csv` (24 techniques), `canvases.csv` + `canvases-official-manifest.csv`
  (28 canvases), `legacy-pdt-and-canvas-howto.md`, `commentary.md`,
  `further-reading*.md`.
- Applied-to-HeavyMap: `heavymap-restricted/research/boundaryless-applied-to-heavymap/`
  (`platform-design-plan-shape.md`, `canvas-sessions-plan.md`, `relation.md`,
  `proposals.md`, `primary-sources-implications.md`) and
  `heavymap-restricted/docs/2026-11-15-how-platform-design-changes-our-approach.md`.
- Executed exercises: `heavymap-restricted/platform-design/` (`01-ecosystem`,
  `02-entity-portraits`, `03-motivations-matrix`, `05-transactions-boards`,
  `eventstorming/`, `registry/`); tracker `project/canvas-exercises.csv`
  (CX-01…CX-14).

**The transfer (assistant proposals):**
- **The two essential jobs of a platform map directly onto Babb.** (1) *Reduce the
  cost of transactions between participants* = Babb's **compression mission**
  (projecting deep state into thin channels is transaction-cost reduction for a
  person interacting with their own work). (2) *Be an engine of learning* = the
  **learning** Babb is for. Cicero's "all about reducing Transaction Cost" essay is
  effectively Babb's north-star essay, already in the sources.
- **Learning-engine structure is reusable off the shelf:** four parts
  (**input · inference · action · feedback**) across three moments
  (**onboarding · getting better · catching new opportunities**).
- **Three social layers map onto Babb-plurality:** *individual* (single Babb),
  *relational* (paired/merged Babbs — trust, non-zero-sum), *ecosystem* (community
  codebook packs; many Babbs reconciling).
- **Outside-in, not from our capabilities.** Design Babb from the person's recurring
  **transactions with their own work**, treating the tools (Warrior, BitPads,
  Pitch…) as the **channels** that make those transactions cheaper — the same
  correction already made for HeavyMap.
- **Roles not named entities** → the `.babbrc` trade packs are role-shaped.

---

## 7. Open threads / where we paused

- Which of capture → reflect → nudge is Babb's reason for existing (owner: not sure
  yet — deliberately left open).
- Candidate next moves offered: (a) run the **Learning Engine canvas** on Babb for a
  single user-role; (b) a **ecosystem/roles** pass (who the "participants" are: the
  user, the user's tools, other people's Babbs, model/heuristic providers);
  (c) keep spitballing and return to canvases later; (d) what a *first day* with
  Babb feels like before any depth exists.
- Not yet touched: concrete interaction surface(s); the merge/reconcile mechanics in
  detail; how the public X voice relates to the private companion.

---

## 8. Security note (unrelated, logged for traceability)

A background review flagged two HIGH DOM-XSS findings in
`workpads/webapp-plain-jane/viewer.html` (innerHTML interpolation of
action/notes/export fields and of decompress error `message`/`method`). Not fixed;
captured as tasks 1–2 in the `babb-home` Workwarrior profile
(`+security +xss +bug`, project:workpads). Fix recipe: build nodes with
`textContent` / escape interpolated values; allowlist the decompression method.
