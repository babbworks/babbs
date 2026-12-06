---
title: "Babb — For the World and the Universe"
subtitle: "A companion for anyone doing consequential work, everywhere, for as long as it matters"
author: "Babb Works"
date: "2026-12-06"
version: "v1"
status: "visionary white paper · active brainstorm"
---

# Babb

## For the World and the Universe

*A visionary white paper · v1 · 2026-12-06 · Babb Works*

---

> **About this document.** This is a visionary white paper, not a specification
> or a product announcement. It describes **what Babb could be** across the
> full range of circumstances in which people do consequential work — from
> fibre-connected offices to intermittent rural villages, from field crews at
> the edge of infrastructure to astronauts and settlers off-world, down to the
> extreme case of a programmable calculator. Where the text makes architectural
> claims, those claims are grounded in work already underway at Babb Works but
> are stated in general terms so the vision outlives any particular
> implementation.[^1]

[^1]: The architectural pieces this vision rests on are a sovereign mobile OS
with conservation enforced at the wire level, an append-only act-log with a
closed 64-verb codebook, and a Rust kernel targeting both WebAssembly and
Cortex-M microcontrollers. They have their own names and repositories inside
the Babb Works organisation; the vision is prior.

---

## 1. A short promise

Imagine an agent whose first promise is not to be clever, but to be **present**.

It remembers where you left off — not approximately, but exactly, and across
every device you have ever touched it with. It speaks as plainly as a ship's
radio on a calm night, and briefly as a telegraph clerk on a stormy one. It
never forgets what you did on Tuesday, and never pretends to know what you
didn't. When the connection drops it doesn't go with it; it waits where you
left it, and when you come back it says *back; Thu 14:02; you were on the
third of five open questions.*

That is **Babb**.

Babb is a very personal agent for anyone doing consequential work. Its job is
to help a person **make progress and learn effectively, day to day**, across
whatever they are undertaking — their tasks, their notes, their hours, the
resources they spend and take in. In the wide world this means school
students in cities, nurses on rural rounds, operators at steel plants,
accountants at kitchen tables, founders in co-working spaces, and farmers in
greenhouses. In the deeper world this also means medics on expeditions, crews
on rigs, maintainers in substations, teachers in refugee camps, and every
version of *someone trying to do something that matters with less infrastructure
than they would prefer*. In the universe this means pilots, settlers, and
observers on the Moon, Mars, and the long quiet between planets.

The claim of this paper is that **one agent can serve all of them**, not by
being enormous and running everywhere, but by being **the same small thing**
that composes down to a calculator and up to a frontier model in a browser.
Babb is not the model. Babb is the continuity that borrows a model when one is
available, and keeps serving faithfully when none is.

That single move — separating the identity, memory, and discipline of the
agent from the engine that momentarily speaks for it — is what lets Babb reach
from an astronaut's wrist to a schoolchild's second-hand phone to a
mechanic's programmable calculator without pretending any of those cases is
the exception.

---

## 2. Four primitives, one shape

Across all of human work, there are four nouns. They have different names in
different trades, but their underlying shape is remarkably stable:

- **Actions.** Things done or to do. Tasks, assignments, operations, chores.
- **Notes.** Things observed or thought. Readings, journals, remarks,
  marginalia.
- **Time.** How long things took, when they began, what fell in which window.
- **Resources.** What was used, earned, owed, or paid. Money, fuel, bytes,
  calories, concrete, consent.

An accountant's ledger, a captain's log, a nurse's chart, a mechanic's job
sheet, a researcher's notebook — each is a specific arrangement of those four
primitives. Office software, if we strip the branding away, is largely an
attempt to render them on a screen. The four primitives are the **eternal
shape of work**, and any agent that aspires to serve a person's working life
must respect them.

Babb takes the four primitives as its spine and refuses to go broader. It is
not a messaging platform, not a social network, not a document store. It is a
**keeper of a working life**, and it earns that title by doing exactly four
things well:

- recording an action as it happens,
- capturing a note as it is observed,
- bracketing a span of time with a beginning and an end,
- and posting a resource flow against the account it affects.

Over months and years those four streams accrete into a ship's log, a ledger,
a commonplace book, and a timesheet — and because Babb keeps them under one
roof, it can also speak across them. *You hit this wall in March; here is
what you wrote then.* That cross-reference is where Babb stops being storage
and starts being a companion.

---

## 3. The resolution continuum

The great design claim of Babb is that there is **no clean line between
scripts and AI**. There is a continuum, and Babb lives on it from end to end.

At one end, Babb is a handful of regular expressions and lookup tables that
turn a keyboard entry into a record. At the next step up, a compressed
heuristic engine answers common questions by interpolation over the user's own
recent past. Further up, a sub-hundred-million-parameter model, running on
the same phone the user already owns, reads the log and talks back in prose.
At the far end, a frontier model in a browser — or on a sovereign node the
user controls — composes answers of the kind that only a very large model
can.

All four of these are **the same Babb**, because they satisfy the same tiny
contract. Each of them can:

- **capture** an event (a verb, a domain, a quantity, an account pair, a
  payload);
- **project** the history as a view bounded by whatever budget the channel
  can carry;
- **reconcile** two divergent logs when devices next touch.

The engine running inside Babb at any moment is chosen by what the device and
the network can afford right now, not by what Babb *is*. Where your Babb sits
on the ladder is an **implementation detail**, not a change in identity. Your
Babb on a plane with no connection is still your Babb. The regex-and-lookup
Babb on a candybar phone has the same memory shape as the frontier-model Babb
on a laptop, and the record it writes today will be read without translation
by the frontier model next week.

This means a person's relationship with Babb does not break when circumstances
change. A nurse whose village gets a cellular tower installed does not lose
her old records; they simply become legible to a larger engine. An astronaut
whose high-bandwidth link to Earth falters still has a Babb at hand that can
log, measure, recall, and reason within its own station. The resolution
collapses; the agent does not.

The practical consequence is a different one from the usual "offline mode"
story. Offline mode assumes online is the real case and offline is degraded.
Babb inverts this. **The low-resolution Babb is the real case**, because the
whole universe is mostly thin-channel — in space, outdoors, underground, in
institutions, in poverty, in motion. The rich-channel Babb is the amplified
case. The thin case is the honest one, and the test of the architecture.

---

## 4. The impossible edge — three cases that define correctness

To state what Babb must be is to name the circumstances in which it must still
work. Three cases — the space traveller, the remote Earth, and the
programmable calculator — stake out the edge of the design.

### 4.1 The space traveller

On the International Space Station the communications budget is scheduled,
limited, and intermittent. On a lunar surface mission it is intermittent in
different ways — direct line-of-sight to Earth, lost when the Moon rotates,
restored when it rotates back, degraded by storms and solar weather. On a
Mars transit the one-way light-time ranges from four to twenty-four minutes;
there is no synchronous dialogue with Earth at all.

A traveller in any of these places still has a working life. They log their
hours, they journal their observations, they post their resource expenditures
(oxygen, water, propellant, calories, battery), they schedule their work,
they report findings. They also learn — learn the behaviour of equipment,
learn their crewmates, learn new procedures as mission plans change. The
primitives do not change; the channel does.

A Babb for this traveller lives on the hardware in hand — a tablet, a
space-rated laptop, an EVA wristpad, a piece of embedded instrumentation. It
captures continuously. It projects answers at whatever resolution is
available: a full timeline on the tablet, one line on the wristpad, a single
glyph on a status LED. It does its most expensive thinking when the vehicle
is in a solar-power surplus and down-links the compressed form of what it has
learned when the link next opens. When Earth's Babbs and the traveller's
Babbs next touch, they reconcile — **not a sync** in the brittle sense where
one database overwrites another, but a **merge**, the way two notebooks are
merged by a careful editor. Conflicts become marked amendments; no act is
erased. The log before the storm and the log after the storm sit beside each
other in the final record.

This case is not science fiction. The engineering tradition Babb draws from is
the discipline of spacecraft avionics, where power is rationed on radioactive
budgets and every byte must earn its passage. A Babb designed for the
traveller is a Babb designed for anyone else who must live inside a budget.

### 4.2 The remote Earth

Most of the remote Earth is not at the edge of anything; it is the ordinary
world in less infrastructure. A midwife reaches a village over a dirt road
and carries a phone that holds a 2G signal for maybe an hour a day. A field
agronomist walks a maize block with a feature phone whose only reliable
channel is SMS. A community nurse in a highland clinic serves a hundred
families on a laptop that has not reached a network in two weeks. A
smallholder farmer in a highland region keeps the family books on a
third-hand Android device where the camera still works but the Play Store
does not.

For each of them Babb is the same four-primitive companion, with the engine
set by what the device will actually run. The midwife's Babb captures a
hundred visits a month and uploads only the delta when the tower is
reachable. The agronomist's Babb speaks in 160-character replies, with a
numbered menu to go one level deeper on demand. The nurse's Babb runs a small
model locally and answers patient-recall questions from memory, not the
cloud. The farmer's Babb speaks the trade vocabulary she set up, in her
language, with glyphs she chose — a brief tap turns in to out, a longer tap
flags a question to ask her cousin the next time he visits.

Each of these Babbs is the same agent as the astronaut's. The architecture
does not have a "developing-world edition" or a "field edition"; it has the
same contract and lets the engine vary. This matters not only for fairness
but for correctness: a single codebook across devices means the midwife's
log merges with the hospital's without a reformatting pass. **Interoperability
across budgets is identity of format.** Babb earns its place by making that
format the simplest thing it can be while still being faithful to the four
primitives.

### 4.3 The programmable calculator

Here is the case that most tests the architecture: **can Babb run on a cheap
programmable calculator — say a Casio fx-9750GII or a Texas Instruments
TI-83/84 — using the simplest program that still allows logging and recall of
number-related phenomena?**

The answer is yes, and the sketch is short.

A calculator-class Babb reserves its small program memory for three things: a
**codebook** (eight to sixteen verb numbers; eight to sixteen unit numbers;
a small table of account pairs), an **append-only list** that stores each
record as one encoded integer or one row of a matrix, and three tiny
**programs** named `LOG`, `VIEW`, and `RECALL`.

```
PROGRAM LOG
  INPUT "VERB  :", V
  INPUT "UNIT  :", U
  INPUT "QTY   :", Q
  dim(L1) → N
  N+1 → dim(L1)
  V*1000000 + U*10000 + Q → L1(N+1)

PROGRAM VIEW
  INPUT "VERB  :", V
  0 → S
  For(I, 1, dim(L1))
    If int(L1(I)/1000000) = V
    Then
      (L1(I) - int(L1(I)/10000)*10000) → q
      S + q → S
    End
  End
  Disp "SUM:", S

PROGRAM RECALL
  INPUT "N     :", N
  For(I, max(1, dim(L1) - N + 1), dim(L1))
    Disp L1(I)
  End
```

That is a complete Babb. It accepts a logged act (verb · unit · quantity),
appends it to a durable list, projects a sum under a chosen verb, and recalls
the last *n* records. On a cheap calculator with four kilobytes of program
memory, a learner can track insulin doses, a farmer can track yields per
block, a mechanic can track torque readings per fastener, a student can
track hours per subject. The codebook — a card the user keeps near the
calculator — encodes the verbs and units. Expansion is a matter of
remembering a few more numbers.

Two qualities distinguish this from a scratch program:

1. It is the **same shape** as every other Babb. The record format is a
   compact projection of the four-field act (verb, domain inferred from the
   codebook card, quantity, account pair implicit in the user's conventions).
   The calculator log is not a toy; it is a legitimate Babb log, and could in
   principle be dictated into a larger Babb and merged.
2. It respects the **append-only** discipline. Corrections are new rows that
   supersede, by convention, the latest row with the same verb and unit; they
   are not edits. The list is a ledger, not a sheet.

A calculator Babb will never speak in prose, never run a model, never nudge,
never pair. It cannot. But it can hold a true record of a working life at the
resolution the calculator affords, and that record is portable upward the
moment better hardware becomes available. That is the whole proposition at
its smallest.

---

## 5. The architecture that lets Babb be any of these

Behind the three cases is a short list of design choices, each of which earns
its place by making one or more of the cases possible.

**Store facts, render words.** Prose is a projection, not storage. The log
stores a verb, a domain, a quantity, and an account pair — concepts from
tables, not strings. Whatever a human reads on a screen or hears on a
channel is **rendered** from that record at the budget the channel can
carry. The same event becomes a full paragraph on a laptop, three words on
an SMS, one glyph on a status row, and a numbered line on a USSD menu —
because they are all projections of one truth. No translation layer, no
schema negotiation; just a shared codebook and a rendering function.

**Append-only.** Nothing written is ever changed or removed. Corrections are
new events that supersede old ones by reference; the history remains intact.
This is what makes reconcile tractable when two devices meet after a month
apart: there is no conflict about which copy is authoritative, because both
are. The merge is the sum of the events; the integrity is a chain of hashes.

**One codebook, closed.** The vocabulary of verbs is fixed and small enough
to fit on a card. New domains are added through extension; new verbs are not.
This is why the midwife's log and the astronaut's log merge: the rows mean
the same things. It is also why a calculator can take part — the codebook is
small enough to remember.

**A contract, not a codebase.** Any engine that can capture, project, and
reconcile against the codebook is Babb. Regex on a candybar is Babb. A
frontier model in a browser is Babb. The engine is swappable; the contract
is not. This is how one agent spans the continuum without fragmenting into
editions.

**Compute when you can, answer when you must.** Expensive thinking — digesting
a quarter's books into ready answers, summarising a thousand field notes —
happens when the device is plugged in, cool, and connected. The thin-channel
Babb then **selects** a pre-baked nugget rather than computing one on demand.
A small battery on a long mission chooses wisely which questions to answer
expensively and which to answer by lookup. This is why a USSD-line answer is
not a degraded answer: the hard work was done earlier, under better
conditions.

**Intimacy as compression.** The longer a person works with Babb, the more
Babb can say in 160 characters, because a growing private codebook makes the
same brief answer carry more meaning. Brevity **deepens** over time, instead
of thinning. A fresh Babb cannot do this; *your* Babb can.

**Many Babbs that reconcile.** There is no single cloud Babb somewhere in a
data centre. There is your Babb, which happens to live on several of your
devices and reconciles them when they touch. When you work with someone else
— the bookkeeper, the field crew, the physician — you grant their Babb a
**scoped capability** against a shared concern, and the two Babbs merge
records inside that scope only. Pairing is a social act expressed as a
cryptographic one.

**A brain you can open and rewrite.** The heuristics Babb follows are
versioned, user-owned, and inspectable. You can read why Babb nudged what it
nudged. You can change the threshold. You can share your settings as a trade
pack — *the accountant's defaults* — with someone starting out. Nothing in
Babb is magical; everything is legible.

Taken together, these choices mean the astronaut, the midwife, the nurse,
and the calculator user are using **the same companion**. Not metaphorically
— the same records, the same vocabulary, the same contract, and when they
pair, the same mergeable logs.

---

## 6. Who Babb serves

Three sketches of people Babb is for. None is unusual. Each is a case the
architecture is designed around from the start.

### 6.1 The learner

A seventeen-year-old in a city with intermittent internet is studying for an
entrance examination. She has a feature phone with a decent battery and a
small Android tablet that works only at the library. Her study plan, her
practice problem logs, her timed sessions, her weekly confidence ratings —
all live in Babb.

In the morning, on her feature phone, Babb greets her: *back; Tue 06:12; 2
subjects due, mathematics first*. She taps 1. Babb shows her the three
problems she got wrong yesterday. She rates each by hand, times a practice
block, logs a journal line in her own shorthand. By noon the phone has
captured forty records. In the afternoon at the library, the tablet syncs
by Bluetooth with the phone; nothing is overwritten; the log is longer. The
larger engine on the tablet runs that evening and digests the week into a
study plan nugget: *your weakest band this week is geometry word problems;
try these*. When the phone-first morning comes again, that nugget is the
greeting.

Babb does not teach her mathematics. It keeps the ship's log of her study
so faithfully that she can see her own progress, and so briefly that she can
act on it in the thin windows her day affords. The learner's Babb is in the
most ordinary circumstances in the world, and it is the most consequential
case for whether Babb earns its place.

### 6.2 The solo operator

A sole proprietor runs a small industrial repair business out of a converted
garage. He bills for parts and hours, keeps a running ledger of what is
owed and owing, journals observations about the machines he works on, and
schedules his week around the three sites he serves. He used to track all of
this across a paper calendar, a shoebox of receipts, a time clock app that
updates when he remembers, and a spreadsheet he opens on Sundays.

His Babb accepts hour punches at the start and end of each visit, resource
postings for parts used and invoiced, and short journal notes dictated into
the phone on the drive home. End of day, Babb says *today: 7h, 2 jobs done,
1 open; carry: reorder bearing 6204*. End of month, Babb produces his
invoices, because invoicing is a projection of the log under the trade
pack's invoice view. He never forgets to bill for hours because the hours
are already in the log.

When his accountant's Babb pairs with his — scoped to the books, the
quarter, nothing else — the merge is clean, because both logs speak the same
vocabulary. Disagreement becomes a marked amendment, not an argument.

### 6.3 The field crew

A three-person maintenance crew services signal infrastructure along a
railway line through terrain with no cellular coverage for hours at a
stretch. Each crew member has a rugged phone and a shared tablet. Each phone
holds a local Babb. The tablet holds the crew Babb, which is a paired
instance scoped to the crew's work.

Over the course of a shift, each phone captures punches, measurements,
expenses, and journal notes. At rest breaks the phones share records with
the tablet by Bluetooth or QR. At the end of the shift, when the vehicle
returns to a signal, the tablet uplinks a digest to the dispatcher's Babb in
the office. Nothing is lost. Nothing is argued about. The record is the
record, under one codebook, and the dispatcher gets back a day's worth of
honest data that would have taken an evening to reconstruct from memory.

The crew's Babb is not glamorous. It is the agent that doesn't leave when
the signal does. That is the promise, and this is the shape of it in
ordinary working life.

---

## 7. What Babb is not

Enumerating what an agent isn't is sometimes the clearest way to say what it
is.

**Babb is not a messaging product.** It doesn't centralise conversations, it
doesn't build an inbox, it doesn't carry the social cost of another
notification stream. When Babb speaks, it speaks about work. Conversation
with other people is a human act Babb records, not a surface Babb inhabits.

**Babb is not a cloud service that ships an offline mode as a courtesy.**
Babb's natural case is thin-channel; the rich-channel case is amplification.
A deployment that requires a server to be reachable to function is not Babb,
regardless of what it calls itself.

**Babb is not a model with a wrapper.** The model that happens to run inside
Babb at a given moment is replaceable, and will be, several times, over the
decades Babb intends to serve. The identity of Babb survives the swapping of
every engine ever placed inside it. This is the essence of the resolution
continuum.

**Babb is not a productivity app.** The four primitives are not a productivity
framework; they are the eternal shape of work. Babb's loyalty is not to
productivity but to the honest record and the faithful recall. A person using
Babb to slow down and reflect is as served as one using Babb to move faster.

**Babb is not a surveillance surface.** The private journal verb is
cryptographically unforwardable at the wire level; no implementation that
respects the standard can transmit a private entry. What Babb records about
you belongs to you, and what Babb records about *itself* — what it did on
your behalf, what engine it used, what rule it followed — is visible to you
by construction.

**Babb is not finished.** This is a vision and a design in progress. Several
of the architectural pieces this paper refers to exist; others are still in
specification. The honest state of the project is given in the closing
section.

---

## 8. Where we are — and the wager

The Babb of this paper is not a product on a shelf. It is a conception and an
architecture under active development inside Babb Works, standing on top of
specific, named, open pieces of infrastructure — a sovereign mobile OS, a
compact wire protocol, an append-only Rust kernel with microcontroller and
WebAssembly targets, a four-primitive data substrate — each in a different
stage of maturity. Some of those pieces are shipped; some are specified; some
are drafts. The right phrase is **underway**.

What the company is willing to stake is a particular wager:

> *That a very small, very disciplined agent, defined by what it preserves
> rather than by what it can generate, is the kind of agent most people
> actually need — and the only kind that can serve them across the full
> range of circumstances in which people do work that matters.*

Everything in the design flows from that wager. Choose the agent's identity
to live below the engine, and the engine becomes replaceable. Choose the
record format to encode concepts from tables rather than words, and the
record becomes portable to a calculator and an astronaut alike. Choose
append-only, and corrections stop being overwrites and merges stop being
conflicts. Choose one closed codebook, and interoperability becomes identity
of format instead of a translation layer. Choose a contract, not a codebase,
and an agent on a Cortex-M microcontroller is the same agent as the one in a
browser tab.

Each of these choices is unglamorous in isolation. Together they add up to a
companion of unusual range. A learner in a city who is studying for her
exams, a midwife in a village who is seeing her tenth patient of the day, a
mechanic in a repair garage who is tired, a crew leader on a dark railway
cutting, a nurse on a highland round, a technician on a space station — all
served by the same small faithful agent, each in the resolution their day
affords. That is the vision. The architecture is how it becomes real. The
work is already underway.

Babb is the agent that stays when the connection drops. That is its first
promise, and the one everything else serves. Whether a person is bound by a
thin signal from a thatched roof, a classroom with no air conditioning, a
trench in a utility corridor, or a quiet orbit around another world — if
they are doing work that matters, Babb is for them.

Good work deserves a faithful record. That is a universal claim, and a
companion that honours it is a companion for the world and the universe.

---

*v1 — 2026-12-06. This is a living document. Successive versions will
correct, extend, and in places retract. The honest state of the underlying
work is tracked in the Babb Personal Intelligence design repository
(`babbworks/babbs`) and in the sibling implementation repositories named in
the footnote above.*
