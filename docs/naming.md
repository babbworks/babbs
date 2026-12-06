# Naming — the seven near-names and what each is

Seven names in orbit of "Babb" already exist. Each has a different scope and
status. Keep them distinct in writing and conversation; conflating them will
cost us time.

| Name | What it is | Where it lives | Status |
|---|---|---|---|
| **Babb Works** | The company. | Legal, public-facing. | Operating. |
| **Babb** (the agent / Babb Personal Intelligence) | The agent conception this repo is for: *the continuity that borrows a model when one is available*. | `github.com/babbworks/babbs` (this repo). | Brainstorm. Nothing built. |
| **Babb Cat** | A named **ZAKO distribution** on specific hardware. ZAKO Standard §1 names it explicitly. The handset-class incarnation of Babb-the-agent on top of the ZAKO OS. | `github.com/babbworks/mobileos/ZAKO/` (referenced); `BabbCat-Implementation-Plan.md` exists but hasn't been read in this dialogue yet. | Spec-stage. |
| **heybabb** | The already-shipped **CLI companion**: Python/Typer, compiled JSON knowledge, optional Claude mode. The seed of the Babb character. | `github.com/babbworks/heybabb` | Shipped, v0.1.0 ACTIVE. |
| **babb-state** | The **current character data** for heybabb: `personality.md`, `NOW.md`, `roadmap.md`, `response-templates.yml`. Greeting *"Hey. I'm Babb."* | `github.com/babbworks/babb-state` | Live. Prior art for this repo's character question. |
| **Babb** (the Developer Index repo) | The company's **technical status log** for all active Babb Works repos. Not the agent. | `github.com/babbworks/Babb` | Operating. Confusingly named. |
| **babbs** (this repo) | The **design home for Babb Personal Intelligence**. Named ambiguously — was "Personal Business System based on the BASICS Protocol"; now rededicated as the brainstorm archive. | `github.com/babbworks/babbs` | Brainstorm. |

## Related names that are *not* Babb

- **character** (`github.com/babbworks/character`) — the knowledge-pack
  **producer** that scans a GitHub org. heybabb consumes what character produces.
- **Workwarrior / warrior** — the four-primitive data substrate Babb sits over.
- **STREAM** (`github.com/babbworks/stream`) — the protocol / waist. Babb is
  above; STREAM is beneath.
- **ZAKO** — the sovereign mobile OS that composes BitPads / BitLedger / Telux /
  Outstack. Babb Cat is a distribution of ZAKO.
- **BitPads / BitLedger** — the compact wire protocols that preceded STREAM and
  are referenced by its codebook.

## How to refer to things in writing

- **"Babb"** (unqualified) = Babb-the-agent, the subject of this repo.
- **"Babb Cat"** when referring specifically to the ZAKO-OS incarnation on
  specific hardware.
- **"heybabb"** when referring specifically to the already-shipped CLI.
- **"the Babb character"** or **"babb-state's voice"** when discussing the
  shipped persona vs this repo's broader conception.
- **"Babb Works"** when referring to the company.

## How not to refer to things

- Don't call `github.com/babbworks/Babb` "the Babb repo" — call it the
  **Developer Index**.
- Don't call `babbs` "the BASICS project" — that was the former framing.
- Don't call `babb-state` "the Babb personality" — it is specifically the
  heybabb-era character layer; this repo may propose a broader conception that
  supersedes or extends it (not decided).

## Pending

- Owner may want to formally retire the "babbs = BASICS Personal Business
  System" framing on the repo description. Not done here; this doc clarifies
  intent without touching GitHub settings.
- The *public voice* (heybabb X / Twitter handle) and the *private companion
  voice* may or may not be the same Babb. Open.
