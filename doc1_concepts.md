# Using AI Agents to Accelerate Engineering Work
## Document 1 — Concepts & Principles

> **Audience:** hands-on engineers who may build their own domain helper.
> **Companion:** Document 2 walks the ast_diag SDK assistant end-to-end as the worked example.

---

### 1. Who this is for & what you'll get

This guide is for engineers who want to put AI to work on real engineering tasks — not
to watch a demo, but to build something they'll actually rely on. The promise here is
deliberately modest and, for that reason, achievable: not "AI writes your code while you
watch," but "you can wire a domain-aware helper that does real, checkable work inside your
own workflow."

The distinction matters. A general chat assistant is impressive in the abstract and
unreliable on your specifics. A helper you build — one that knows your repo, talks to your
tools, and checks its results against something real — is narrower, less magical, and far
more useful. The work of getting there is mostly engineering, not prompting, and that work
is what this document is about.

It is **concept-first** on purpose. The detailed structure of a good helper varies enormously
with what you're trying to accomplish, so it doesn't generalize cleanly — what generalizes
are the core ideas and the design principles. Document 2 takes those ideas and shows one
concrete realization: a diagnostic assistant built on the `ast_diag` hardware repo, step by
step. Read this document to understand *why*; read Document 2 to see *how* on a specific build.

### 2. The mental model: chatbot → agent → harness

Almost everything in this guide hangs on one progression.

A **chatbot** is a single model call. You send text, you get text back. It reasons well and
knows a lot, but it can't *do* anything — it can't run your tests, read your files, or check
its own answer against reality. Each call starts cold.

An **agent** adds a loop and tools. The model can now call a tool, observe the result, and
decide what to do next — act, observe, decide, repeat. That loop is what lets it pursue a goal
across several steps instead of answering in one shot. This is a real jump in capability, and
it's where most people stop.

A **harness** is the engineered scaffolding around the agent: the gates that decide what it may
do unattended, the hand-offs that pass work between roles, the checks that confirm a result is
real, the memory that keeps it from repeating mistakes, the context management that lets it run
longer than a single window. **This is where the engineering value lives.** The model is a
reasoning engine you rent and that keeps improving on its own; the harness is the part you
design, and it's what turns a clever loop into a tool you can trust.

Keep this arc in mind. The rest of the document is, in effect, a set of principles for building
the harness well.

### 3. The four building blocks

Everything in a harness is assembled from four pieces. The later sections refer back to these
by name.

- **The model** — the reasoning engine. It interprets goals, makes decisions, and writes the
  language and code. Treat it as a capable generalist with no reliable memory of *your*
  specifics.
- **Tools** — the actions it can take in your world: read a file, run a test, query a board,
  call an API. Tools are how the agent reaches outside its own text.
- **The loop** — act → observe → decide, repeated. The loop is what lets the model use a tool's
  result to choose its next move, turning a single answer into multi-step work.
- **Context** — what the model can see at this moment: the instructions, the conversation so
  far, retrieved files, tool outputs. Context is finite and precious; managing it well is a
  recurring theme below.

### 4. When to build an agentic helper — and when not to

An agentic helper is worth building when three things are true at once:

- **The work repeats.** You'll run it many times, so the effort of building the harness pays back.
- **It takes judgment.** A plain script can't do it, because the steps depend on what's found
  along the way — there's real interpretation involved.
- **There's a ground-truth check.** Something external can tell you whether the result is right:
  a passing test, a hardware board's response, a spec to validate against. This is the
  non-negotiable one — without an objective check, you can't tell a good run from a confident
  wrong one, and you'll be back to trusting the model's word.

Be just as honest about the cases that *don't* fit:

- **One-off tasks.** If you'll do it once, do it by hand or with a throwaway script. Building a
  harness is overhead you won't recoup.
- **Fully deterministic work.** If the steps are fixed and known, a plain script is faster,
  cheaper, and more reliable than a model. Don't add a reasoning engine to a problem that
  doesn't need reasoning.
- **No way to verify.** If nothing can check the output, an agent will produce plausible results
  you can't trust — which is worse than no tool, because it *looks* finished.

The sharpest fit is repetitive, judgment-laden work sitting on top of a real check. When you're
not in that zone, the right answer is often "don't build an agent for this."

### 5. Core design principles

These are the heart of the document. Each principle is a lesson plus the reason it matters.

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

### 6. How do you know it's working? (evaluation)

Building the helper is the easy half; knowing it actually works is the hard half, and it's
where discipline pays off. A demo that goes well proves the demo went well — nothing more.

Evaluate the way you'd evaluate any system you don't fully trust:

- **Blind tests.** Run the helper on cases whose answers you already know but it doesn't, and
  compare. Don't let it see the answer key.
- **Planted failures.** Seed inputs with known faults and confirm the helper catches them. A
  checker that never finds a problem isn't reassuring — it's untested.
- **Real-environment validation.** Per principle 5.6, validate against the real thing — the
  actual board, the real test suite — not a mock. Mocks pass too easily and hand you false
  confidence.

And keep the humility line front and center: **a strong single success is a positive signal,
not a validated tool.** One impressive run is n=1. Say "n=1" when it's n=1, and don't promote a
helper to "trusted" until it has cleared enough varied, checkable cases that you'd stake real
work on it.

### 7. Honest limitations & failure modes

AI is genuinely useful and genuinely not reliable at certain things yet. Naming the failure
modes is how you decide where to keep a human firmly in the loop.

- **Confident and wrong.** The model's failure mode isn't hesitation, it's fluent certainty. A
  wrong answer arrives with the same polish as a right one, so wrongness doesn't announce
  itself — only an external check does.
- **Hallucination when ungrounded.** Ask for a specific value, API, or fact it doesn't actually
  have, and it will often invent a plausible one rather than say "I don't know." This is the
  direct reason for principle 5.1.
- **Retrieval / RAG grounding limits.** Grounding the model in your documents helps, but it's
  not a cure. If retrieval pulls the wrong passage, a stale one, or nothing relevant, the model
  fills the gap confidently. Grounding narrows the failure surface; it doesn't close it.
- **False confidence from mocks and easy cases.** A helper that sails through simplified or
  mocked conditions can fail the moment it meets real-world messiness. Easy passes inflate trust
  you haven't earned.

Where any of these bites hard — irreversible actions, safety-relevant calls, judgments with no
external check — keep a human in the loop by design, not as an afterthought.

### 8. Getting started: a pragmatic on-ramp

Don't try to build the whole harness on day one. Start with the **smallest useful helper**: one
task, one or two tools, one real check. Get that working end to end and trustworthy on its
narrow job before you widen the scope. A small thing that genuinely works beats an ambitious
thing that mostly does.

From there, **iterate.** Add a capability, test it against ground truth, keep what survives, and
revisit your scaffolding as the model improves (principle 5.10). The harness grows in response
to observed gaps, not speculation about them.

It helps to know the rough landscape of how harnesses get built, at a concept level:

- **Prompt- and skill-driven harnesses** encode behavior in natural-language instructions,
  reusable prompts, and lightweight skills. They're fast to write, easy to change, and the right
  starting point for most teams.
- **Code-driven harnesses** encode behavior in actual program logic — gates, orchestration, and
  checks written as code. They're more work but give you deterministic control over the parts
  that must not drift, which is exactly where principle 5.5's dangerous tiers belong.

Most real systems mix the two, starting prompt-driven and hardening the proven, stability-critical
parts into code over time. Document 2 walks one such build — the `ast_diag` SDK assistant — from
smallest-useful-helper through a working harness, so you can see these choices made concretely.

### 9. The throughline + Further reading

If you take one thing from this document, take the arc: **chatbot → agent → harness.** The model
is a reasoning engine that keeps getting better on its own, with no effort from you. Your leverage
isn't in the model — it's in the harness you build around it: the grounding, the independent
checks, the capability gates, the memory, the context management. That scaffolding is the
engineering, and it's what turns a capable model into a helper you can actually trust with real
work. Build that well, keep it honest with ground-truth checks, and revisit it as the ground
shifts beneath you.

**Further reading**

- How OpenAI built its data agent — https://blog.bytebytego.com/p/how-openai-built-its-data-agent
- OpenAI — Harness engineering — https://openai.com/index/harness-engineering/
- Anthropic — Harness design for long-running apps — https://www.anthropic.com/engineering/harness-design-long-running-apps
- Anthropic — Effective harnesses for long-running agents — https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

A number of broader harness-engineering talks and conference videos also informed the ideas here;
the articles above are the most direct written entry points.
