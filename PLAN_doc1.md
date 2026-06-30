# Plan — Doc 1: "Using AI Agents to Accelerate Engineering Work (Concepts & Principles)"

> Carried over from a prior local Claude Code session for Ultraplan refinement.
> This is the agreed, locked plan for **Doc 1** plus the already-approved prose for the
> core principles (Section 5). Refine freely.

## Context
A manager wants a general guide on **how to utilize AI to facilitate engineering work**,
using an agentic helper built on the `ast_diag` hardware-diagnostic repo as the worked
example. The deliverable is **two documents**:
- **Doc 1 (this plan):** a **project-independent general guideline** — the core ideas of
  harness / AI-centered tool design, distilled from the harness-engineering articles +
  the broader talks/videos that inspired the project's structure. For **hands-on
  engineers** applying these ideas to *their own* goal.
- **Doc 2 (later):** the project-specific layer — a detailed, step-by-step demonstration
  of the diag SDK assistant.

**Why the split:** the *detailed* harness structure varies greatly by what a project
wants to achieve, so it can't be generalized — Doc 1 captures the project-independent
core ideas; Doc 2 shows one concrete realization.

**Workflow:** iterate the content in markdown first, finalize, then turn the finished
content into a **polished web page (Artifact)**. This plan covers Doc 1's markdown only.

## Decisions locked
- **Voice/framing:** **neutral best-practices guide** — "when building an AI-facilitated
  tool, do X because Y." Impersonal, reusable by any team. NOT a project retrospective.
  The diag helper is *occasional, optional* illustration, never the spine.
- **Grounding:** general doc; the detailed diag story stays in Doc 2.
- **Sources:** Further Reading lists the 4 articles + a one-line note acknowledging the
  broader harness-engineering talks/videos that informed the ideas (no specific video
  titles). One article (OpenAI "harness engineering") couldn't be fetched — included only
  if its text/URL is supplied.
- **Principles:** keep all **10** as named principles; the cost-vs-quality idea folds
  into 5.10 (don't make it an 11th).
- **Sensitivity:** internal dev notes are non-shippable — draw lessons/structure from
  them, but do NOT carry internal content into Doc 1 (no commit hashes, auth notes,
  colleague names, IPs).

## Deliverable
Single markdown file: `doc1_concepts.md` in this repo (skeleton already drafted; this
fills it to full prose).

## Structure (9 sections)
1. **Who this is for & what you'll get** — concept-first promise; Doc 2 = the build.
2. **The mental model: chatbot → agent → harness** — the thesis; the harness is the leverage.
3. **The four building blocks** — model / tools / loop / context, 1–2 lines each.
4. **When to build an agentic helper — and when not to** — decision filter; good fit =
   repetitive, judgment-laden, has a ground-truth check; bad fit = one-off / fully deterministic.
5. **Core design principles (5.1–5.10)** — the heart; prose drafted + approved below.
6. **How do you know it's working? (evaluation)** — blind tests, planted failures,
   real-environment validation; the "n=1 strong signal ≠ validated tool" humility.
7. **Honest limitations & failure modes** — confident-wrong, ungrounded hallucination,
   retrieval/RAG grounding limits, false confidence from mocks; where to keep a human in.
8. **Getting started: a pragmatic on-ramp** — smallest useful first helper; iterate;
   prompt/skill-driven vs code-driven harness at concept level; pointer to Doc 2.
9. **The throughline + Further reading** — one-paragraph close restating the arc;
   reference list (the OpenAI data-agent piece, the two Anthropic harness pieces; the
   OpenAI "harness engineering" page if its text is supplied; + generic talks note).

## Section 5 — approved principle prose (general voice; diag echo optional/light)

**5.1 — Trust the source of truth: humans and artifacts, never the model's memory.**
A model's built-in memory is confident and often wrong on *your* specifics — it will
invent a plausible-looking value or API. Ground every claim in something verifiable, and
make "not found" an acceptable answer.

**5.2 — Give the agent goals, not a script.**
Over-detailed step-by-step instructions *degrade* a capable model: it follows the letter
and loses the intent. State the objective and the hard constraints; let it reason about
the how.

**5.3 — Separate the maker from the checker.**
A model grading its own work is systematically lenient — it rationalizes. The single
strongest quality lever is an *independent* evaluator, in a fresh context, that never sees
the maker's reasoning and is tuned to be skeptical.

**5.4 — Make isolation and structured hand-offs a feature.**
Give each role only what it needs, and pass results between roles as explicit files, not
shared conversation. You gain structural *independence* (the checker can't be swayed by
the maker's argument) and structural *blindness* (a failure-triager judges only facts,
not a cause it might guess).

**5.5 — Define a capability envelope: safe / ask-first / never.**
An agent that can do anything is a liability. Decide up front what it may do unattended
(read, draft, analyze), what needs human confirmation (anything that changes state), and
what it must never do. Enforce the dangerous tiers in *code*, not just the prompt.

**5.6 — Verify against ground truth, not the agent's self-report.**
"The agent says it passed" is not a pass. Tie success to something external and real — a
test exit code, a running app, the actual hardware — and validate in the *real*
environment, because a mock hands you false confidence.

**5.7 — Fewer, sharper tools.**
Models choose badly among near-duplicate, overlapping tools. A small set of distinct,
well-named tools beats a big catalog.

**5.8 — Give it a memory of failures.**
A fresh agent will happily re-walk a dead end you already hit. Record what was tried and
why it failed; have the agent read it before the next attempt.

**5.9 — Manage context for long runs.**
A long task outlives one context window. Don't let the window silently fill (the model
starts wrapping up early) — use clean resets with structured handoff artifacts (progress
files, plans, logs) so a fresh session resumes exactly where the last stopped.

**5.10 — Stress-test your own scaffolding; harden what proves stable into code.**
Every piece of harness encodes an assumption about what the model *can't* do alone — and
those expire as models improve. Re-test them; delete dead scaffolding; move proven
model-driven steps into deterministic code. (Cost-vs-quality lives here too: accept
higher token cost when a task sits at the edge of what the model can do unaided, but keep
simplifying as it gets easier.)

## Verification / review
Editorial, not code. Read through `doc1_concepts.md`, mark edits (or iterate
section-by-section), finalize the content, THEN build the polished web-page Artifact from
the finalized markdown. Doc 2 is a separate future task.
