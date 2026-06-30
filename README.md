# AiMe — An AI Operating System

**One mind, 25 specialists, mostly running on local hardware.**

Most AI assistants are a single large model behind a prompt. AiMe is built like an *operating system*: a governing kernel that schedules and coordinates **25 purpose-built specialists** — a fleet of small, mostly-local models and deterministic modules — into one coherent, bounded-authority cognition.

The headline isn't any single model. It's the **orchestration**: running 25 cooperating components as one reliable system, with a hard guarantee that none of them is ever allowed to fabricate.

This repository is a public overview of the architecture. The code itself is private.

---

## Why "operating system"?

Because the interesting engineering is the same engineering an OS solves: how do you take many independent components, give each a narrow job, schedule them, let them share memory safely, and compose their output into one trustworthy result — without any one of them going rogue?

| OS concept | In AiMe |
|---|---|
| **Kernel** | The Self-Bounded Authority spine — every user-facing word passes through it; nothing reaches you unsanctioned. |
| **Scheduler / dispatch** | Intent routing decides, per turn, which specialists run and in what order. |
| **Processes** | The 25 specialists — each a bounded service that owns exactly one cognitive job. |
| **Memory subsystem** | Living Memory: a deterministic, evidence-ledger-backed store. Same inputs always yield the same memory. |
| **IPC / system calls** | Structured typed packets passed between stages — not free-form text. |
| **Drivers** | Perception specialists (vision, ambient audio, world-events) that turn raw signal into structured observation. |
| **Permissions & safety** | A compliance gate, provenance-by-id, and a non-fabrication guarantee enforced in the plumbing, not requested in a prompt. |

---

## The fleet: 25 specialists

Each specialist is narrow on purpose. **24 of the 25 run live today** — one (Expression) is intentionally held in reserve. Grouped by subsystem:

**Sensing & understanding** *(per turn)*
- **Intent** — routes the turn and decides which other specialists fire
- **Value**, **Resistance**, **Concern**, **Imprint** — read what a turn reveals about the person
- **Significance** — scores how much a moment matters

**Memory & recall** *(the evidence layer)*
- **Recall Search** and **File Task** — retrieve real, evidence-linked spans on demand
- **Five Living Memory lenses** — Work, Family, Ambient (overheard), Vision (seen), and World (current events) — each surfacing relevant memory *proactively*, grounded to immutable source records

**Perception** *(the drivers)*
- **Presence Vision** and the **ImagePad** dataset builder — understand what AiMe sees
- **Ambient Extraction** — structures what AiMe overhears
- A deterministic **Vision memory** wrapper — recognition-free, no model at all

**Cognition & initiative**
- **Thought Formation (DMN loop)** — bounded proactive noticing, driven by signal convergence rather than a prompt
- **Conversation Summary** and **System State** — keep AiMe oriented in the moment

**Governed generation** *(the output kernel)*
- **Reasoning → Expression → Response** — three bounded stages: one decides what's true, one decides how to say it, one renders the words blindly without re-deciding truth

**Self-improvement**
- **Codebase Analysis** and **Plan Generation** — AiMe reasoning about its own system, off the live path

---

## Owned cognition

The point of the fleet is **independence from rented intelligence**. Of the 25 specialists, the majority run *locally*:

- **6 run on custom, in-house models** — small open bases (encoder heads and a few billion-parameter LLMs) distilled from multiple frontier teachers, then measured head-to-head against the very models they replace.
- **Most of the rest run on shared local models** on the operator's own hardware — fast, private, and free at the point of use.
- **Cloud models are strictly fallbacks** — a safety net for a cold start or a local hiccup, never the default path.

This is a privately-owned cognitive stack, not a thin client over someone else's API.

---

## The bet — and where it stands

The wager behind AiMe is simple: **coordination can stand in for raw parameters.** Do the sensing, recall, grounding, and composition in the *architecture* — hand the language model a context that's already coherent and evidence-linked — and the model itself doesn't need to be enormous. It needs to render well over good context. A frontier model carries that scaffolding implicitly, baked into weights you rent; AiMe externalizes it.

In daily use, the bet is bearing out: the system holds grounded, connected, self-aware conversation — recalling the right memory, citing the real source, picking up threads from weeks ago — on a **local ~12B model running on the operator's own hardware.** No API, no rate limit, no rented frontier.

It's an honest work in progress. The next step is to **measure** that interaction quality against frontier baselines the same way the individual specialists already were — a local 4B value model scored F1 0.91 against human labels; a local resistance model reproduced its cloud target at 86.6% agreement. The felt result is here; the numbers are the next chapter.

---

## The non-negotiables

The whole system is organized around guarantees that hold *by construction*, not by good behavior:

- **Every user-facing output passes through the governing spine. No exceptions.**
- **Truth lives in an immutable, append-only evidence ledger** — models render it, they don't invent it.
- **Every recalled fact cites its source by id.** A claim that can't point back to a real record is dropped before it's ever said. *Provenance is the non-fabrication backstop.*
- **Memory derivation is deterministic** — no model inside the memory refinery.
- **Tasks and self-generated thoughts can't bypass authority.**
- **Side-effecting actions require confirmation.**
- **The safe fallback is always to say less, never to invent more.**

---

## In one line

A real-time operating system for a single artificial mind — 25 governed specialists, coordinated by a kernel that makes fabrication structurally impossible, running mostly on hardware its operator owns.

---

*Built by John Canady Jr. The code is private; this is a public overview of how the system is designed.*
