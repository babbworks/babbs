# Open Questions

The live threads in the Babb conception. Nothing here is a problem; everything
here is a decision that hasn't been made yet. Concrete candidates to react to
live in [`proposals/`](proposals/).

---

## Q1 — The character and service questions (owner-flagged under-articulation)

Owner's own phrasing (2026-12-01): *"tons about who he is and where and how we
can be of great service remain under-articulated."*

Four sub-questions, each a real decision. Candidates to react to are in
[`proposals/character-and-service.md`](proposals/character-and-service.md); the
voice samples in [`proposals/voice-samples-v0.md`](proposals/voice-samples-v0.md).

### Q1a — The register
How does Babb address a person? First-person or third? Does Babb say its own
name? What's the tonal anchor (dispatcher vs diary vs mentor)? Prior art in
`babb-state/personality.md` proposes first-person present, short sentences,
*"Hey. I'm Babb."* — kept as reference, not yet adopted for Babb Personal
Intelligence.

### Q1b — The daily shape
When does Babb appear? Does Babb greet, interrupt, or only answer? Is there a
morning move, an end-of-day move? Is the `capture → reflect → nudge` loop the
daily beat, and if so what are its wall-clock anchors?

### Q1c — The service signature
What is the one thing Babb does that nothing else does — the thing a user would
miss most in a week off? Candidates: the "where we left off" line; the
honest-brief answer that flags its own lossiness; sheer presence under adverse
conditions. **Not yet chosen.**

### Q1d — The relationship topology
One Babb per person, or per project? Does the bookkeeper's Babb *introduce
itself* to yours when you pair, or is pairing silent at the human layer? Does
Babb refer to other Babbs in third person, or speak as if it were the only one?

---

## Q2 — The interaction loop

**Capture → reflect → nudge** was proposed in v1 as Babb's reason for existing;
owner response was *"not sure yet, deliberately left open."* Still open. A
nearby alternative worth naming: **record → recall → recommend** (less
psychological, more clerical). Not yet decided which — if either — Babb is for.

---

## Q3 — The one real design seam (codebook vocabularies)

The ww lens names (Burroughs / Bundy / Pacioli / …) and the ZAKO/STREAM
task_code names describe the same events with different words.
[`codebook-reconciliation.md`](codebook-reconciliation.md) proposes STREAM as
canonical and ww's letters as a derived view. The *direction* has been endorsed
in dialogue. Three concrete items remain:

1. Which ww profile files get rewritten against STREAM, and in what order.
2. How a mixed log (some ZAKO-encoded, some legacy ww-encoded) is read —
   likely: the legacy mapping is bound as a Pack.
3. Whether ww continues to speak the letter vocabulary to users who prefer it
   (with STREAM underneath) or migrates to STREAM's verb names at the UI.

---

## Q4 — What belongs in Babb's own Pack (`babb@1.pack`)

If `.babbrc` is a Pack (per STREAM's Pack format), and personal customization is
a Pack, and trade packs are Packs, then **Babb-itself** should also be a Pack:
the base vocabulary and declarations Babb-the-agent contributes. English sketch
in [`proposals/pack-shape-sketch.md`](proposals/pack-shape-sketch.md).

Open items:
- Does Babb own a **profile** letter (e.g. `B:` the way STREAM has `R:` for
  agent runs)?
- What verbs does Babb bind beyond the Learning band already in STREAM?
- What **resolution budgets** does Babb want as declared units? (160-char,
  USSD-session, QR-frame, 1-screen …)
- What **nudge rules** (which Learning verbs trigger under which Observe
  conditions) belong in the base Babb pack vs trade packs?

---

## Q5 — How public Babb relates to private Babb

`heybabb` has an X/Twitter handle. `babb-state` has a voice. Those make **a
public Babb** that already speaks. Open: whether the private companion (your
Babb, keeping your logs) uses the same voice, a related voice, or a distinct
voice. And whether the public Babb *is* your Babb speaking in public, or a
different instance that happens to share a name.

---

## Q6 — First-day experience

Owner candidate (v1 §7): *"what a first day with Babb feels like before any
depth exists."* The intimacy-as-compression claim says Babb gets more useful
over time; a first day has no history yet. How does Babb be useful on day one
without pretending to a relationship that hasn't happened?

Candidates to react to in
[`proposals/character-and-service.md`](proposals/character-and-service.md).

---

## Q7 — Public / open questions about the merge mechanics

Grants, authority, and the Island / sub-entity model exist in STREAM and ZAKO.
The **human-layer merge experience** does not. Open:

- How does Babb present a scoped grant to the user ("pair with the bookkeeper's
  Babb on Q3 books only")? Click? Sentence? QR?
- What does Babb *say* when two Babbs reconcile — silence, a brief log line, a
  summary? Who gets to see what?
- Under what conditions does Babb *refuse* to merge (contradictory grants,
  unverified identity, unauthorized scope)?

---

## Q8 — Learning engine canvas (deferred from Boundaryless phase)

Candidate move from v1 §7: run the Boundaryless **Learning Engine canvas** on
Babb for a single user-role, mapping the four parts (input · inference · action
· feedback) across onboarding, getting-better, catching-new-opportunities. Not
yet done. Would be the natural follow-up when character decisions give a role
to anchor to.

---

## How to use this file

- When a thread acquires an owner decision, move it (or its resolved part) to
  [`decisions.md`](decisions.md) with the date.
- When a thread acquires a concrete candidate, add it to
  [`proposals/`](proposals/) and link from here.
- If something is retired without being decided, leave a one-line note; do not
  silently drop.
