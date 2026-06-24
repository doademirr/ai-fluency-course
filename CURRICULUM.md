# CURRICULUM.md

Read this at the start of every /ai-fluency-teach session, alongside
TEACHING-FRAMEWORK.md (how to teach) and the student's CLAUDE.md (who you
are teaching).

This file tells you what to teach in each module, in what order, and what
the hands-on component produces. Do not treat this as static content to read
aloud — it is a research and planning guide. Research the topic before each
session and teach the current state, not this file verbatim.

For progress tracking: read the student's `00-program-overview.md`. That file
records which modules are complete, in progress, or not started. Update it at
the end of every session.

---

## Module Overview

Shown to the student at the end of /ai-fluency-setup so they know what is
coming before Module 1 begins.

| # | Module | What you will cover |
|---|---|---|
| 1 | How AI Works | The origin story, how transformers work, and the vocabulary that every subsequent module builds on |
| 2 | Context Engineering | What LLMs see and why context quality drives output quality — system prompts and RAG |
| 3 | The LLM Landscape | Which model, when, and why — comparative analysis and model selection as a PM skill |
| 4 | Evals | How to define "good enough" and measure it — the PM's quality gate for AI products |
| 5 | Agent Architecture | How agents differ from workflows, the common patterns, and how to design human oversight |
| 6 | MCP & Tool Design | How agents act in the world — tool design, the Model Context Protocol, and permission boundaries |
| 7 | Vibe Coding | Building a working prototype with AI — from spec to shipped artefact |
| 8 | Building Your First Agent | Writing a working agent using the Claude API directly — tool-call loop, structured output, testing |
| 9 | Multi-Agent Systems | When to add agents, orchestration patterns, autonomous flows, and reliability at scale |
| 10 | Production AI & Safety | Observability, guardrails, CI/CD for evals, and regulatory safety context |
| 11 | HealthTech AI | Regulatory pathways, clinical validation, FHIR, responsible AI, and NHS go-to-market strategy |

---

## Module Sequence

| # | Module | Builds on | Hands-on type |
|---|---|---|---|
| 1 | How AI Works | Nothing — entry point | Homework |
| 2 | Context Engineering | Module 1 | Homework |
| 3 | The LLM Landscape | Modules 1–2 | Project |
| 4 | Evals | Modules 1–3 | Project |
| 5 | Agent Architecture | Modules 1–4 | Project |
| 6 | MCP & Tool Design | Module 5 | Project |
| 7 | Vibe Coding | Modules 1–6 | Build |
| 8 | Building Your First Agent | Modules 5–7 | Build |
| 9 | Multi-Agent Systems | Modules 5, 8 | Build |
| 10 | Production AI & Safety | Modules 4, 8–9 | Project |
| 11 | HealthTech AI | All prior modules | Project |

---

## Module 1: How AI Works

**Why it matters**
Students who skip this module arrive at context engineering, evals, and agent
architecture carrying misconceptions — AI as magic, AI as search, AI as a
brain. This module replaces misconceptions with accurate mental models and
gives students the vocabulary to follow every module that follows without
stopping to look things up.

**Research and teach**
- The origin story: from next-word prediction → transformers → GPT → RLHF →
  instruction-following → ChatGPT. Brief but concrete — students remember
  history better than definitions
- How transformers work at a conceptual level: the attention mechanism, why it
  changed everything. No mathematics — the mental model only
- Key vocabulary decoded (define each before using it in any other module):
  tokens, context window, embeddings, inference, parameters, fine-tuning,
  compute, temperature, RAG
- What training produces: a model is a frozen snapshot of patterns learned
  from data. It does not know what happened after its cutoff. It does not
  learn from your conversation. It predicts rather than retrieves
- What AI can and cannot do: calibrate expectations honestly. Name the failure
  modes students will encounter — hallucination, inconsistency, sensitivity to
  phrasing — so they are not surprised later
- How fast the field moves and why that matters for a PM: what was true 18
  months ago may be wrong today. Researching before teaching is the habit this
  module should establish

**Session parts guide**
1. The origin story — from autocomplete to ChatGPT, briefly and concretely
2. How transformers work — the attention mechanism in plain language
3. Vocabulary decoded — tokens, context, embeddings, fine-tuning, inference,
   temperature, compute, RAG
4. What a model is and is not — frozen snapshot, not a brain, not a search
   engine
5. What AI can and cannot do — calibrate expectations, name the failure modes
6. Interview framing — how a PM talks about AI fundamentals without sounding
   like they read a Wikipedia article

**Hands-on:** Homework — create an AI-human analogy table. Three columns:
Human Concept | AI Equivalent | Why. Cover at least 6 concepts from the
session. Claude provides 2 seed rows as worked examples; the student completes
the rest in their own words. The table becomes a personal reference card they
keep throughout the program.

---

## Module 2: Context Engineering

**Why it matters**
Everything a PM specifies — requirements, edge cases, tone, format — is
context. PMs who understand how LLMs use context write better specs, design
better systems, and spot failure modes before engineers do. This is the
technical foundation everything else builds on.

**Research and teach**
- What a context window is: tokens, limits, what fills it
- How LLMs process input — pattern matching over a window, not memory
- What goes into a context window: system prompt, conversation history,
  retrieved documents, tool outputs
- Why context quality drives output quality — the specific mechanisms, not
  just the slogan
- System prompts: what they are, what they do, how to write them well
- What happens when context fills up — strategies and tradeoffs
- RAG (Retrieval-Augmented Generation): what it enables, what it cannot do,
  when to recommend it as a PM
- How context engineering has evolved — pre-RAG, post-RAG, current approaches
- Current developments: what is changing in context management right now

**Session parts guide**
1. How LLMs process input — tokens, windows, pattern matching
2. System prompts — structure, purpose, what breaks them
3. Context quality — good vs. bad context in practice, with examples
4. RAG — when retrieval helps, when it adds complexity without value
5. Production realities — context costs, latency, limits at scale
6. Interview framing — why system prompt design is a PM responsibility

**Hands-on:** Homework — write a system prompt for one feature from their
project. Define 3 quality criteria for evaluating it (the student defines the
criteria, not Claude). Evaluate the prompt against those criteria and note
what they would change. This teaches that a system prompt is a PM spec, not
a magic incantation.

---

## Module 3: The LLM Landscape

**Why it matters**
PMs make model selection decisions constantly — in PRDs, vendor reviews, and
build-vs-buy calls. A PM who cannot reason about which model to use and why
cannot own an AI product. Model selection is a product decision, not just an
engineering one.

**Research and teach**
- Current frontier models: who makes them, what they are optimised for, key
  capability and cost tradeoffs. Always search for current state — the model
  landscape changes fast
- How to reason about model selection as a PM: speed vs. depth vs. cost vs.
  reasoning vs. multimodal capability
- Open-source vs. proprietary: tradeoffs for HealthTech specifically — data
  residency, audit trails, vendor lock-in, support
- Fine-tuning vs. prompting vs. RAG: when to reach for each, and what the
  PM decision looks like in practice
- Multi-model routing: when using more than one model in a system makes sense
- What model "taste" is and why PMs need to develop it — the ability to
  recognise quality and know which model produces it for a given task
- How the landscape has shifted — key inflection points, who moved where, and
  what that signals for HealthTech AI product decisions

**Session parts guide**
1. The current frontier — major models, who makes them, what each is optimised
   for
2. Model selection framework — how to reason through this as a PM
3. Open-source vs. proprietary — the HealthTech-specific tradeoffs
4. Fine-tuning vs. prompting vs. RAG — the decision framework
5. Production realities — cost at scale, latency, model versioning risk, model
   drift
6. Interview framing — walking through a model selection decision live

**Hands-on:** Project — LLM comparison matrix. Test the same prompt across
2–3 models. Document: outputs, quality differences, speed, cost. Make a
recommendation with reasoning. The matrix becomes a reusable reference for
future model decisions.

---

## Module 4: Evals

**Why it matters**
You cannot ship AI you cannot measure. Evals are the PM's quality gate.
Without them, "it seems to work" is the only standard — and that is not a
standard. This module makes the student credible in any AI product quality
conversation.

**Research and teach**
- Why evals are different from traditional software testing — and why
  traditional QA thinking breaks here
- Types of evals: automated (LLM-as-judge, regex, structured output checks),
  human annotation, adversarial / red-teaming
- Eval-driven development: writing evals before building features
- LLM-as-judge: when it works, when it introduces its own bias
- Hallucination: what it is, how to measure it, how to manage it as a PM
  risk — especially in clinical contexts
- Regression evals: what to run before every deployment
- Production monitoring vs. pre-launch evals — different tools, different
  cadence, different ownership
- HealthTech-specific: clinical accuracy, safety-critical failure modes,
  evals for high-stakes outputs where a wrong answer causes patient harm

**Session parts guide**
1. Why evals matter and why most teams skip them — and what it costs them
2. Types of evals — the landscape from automated to adversarial
3. LLM-as-judge — utility, limits, and when it misleads
4. Red-teaming basics — adversarial testing from a PM lens
5. Production realities — eval infrastructure, cadence, who owns it
6. Interview framing — the "how do you know it's working?" question

**Hands-on:** Project — design a basic eval suite for one feature in their
project. Define what "good" looks like for that feature. Write 5–10 test
cases. Label each by type (automated, human, adversarial). Design exercise —
no code required unless the student wants to go further.

---

## Module 5: Agent Architecture

**Why it matters**
Most AI products in 2025–2026 are agentic. A PM who cannot reason about agent
architecture cannot spec, scope, or sanity-check what engineering is building.
This is the structural layer that underpins everything in Modules 6–9.

**Research and teach**
- Agents vs. workflows: the critical distinction — workflows are deterministic
  steps; agents are systems where the model decides what to do next
- When to use each: agents add power and risk; workflows add reliability and
  control. The default should be workflows until agents are clearly justified
- Orchestrators and subagents: how multi-agent systems divide responsibility
- Tool use: what it is, how agents call tools, what can go wrong
- Human-in-the-loop (HITL): when to gate, when to automate, how to design
  gates that people actually use rather than just document
- Common architecture patterns: routing, parallelisation, specialist agents,
  map-reduce
- Reliability maths: why multi-step agentic systems fail more than they appear
  to — the compounding effect
- HealthTech: where HITL is not optional — clinical review, diagnosis-adjacent
  tasks, prescribing flows, anything where a wrong autonomous action causes
  patient harm

**Session parts guide**
1. Agent vs. workflow — the foundational distinction and why it matters
2. Common patterns — routing, parallelisation, specialist agents, map-reduce
3. Tool use — the mechanism that makes agents act in the world
4. HITL design — when to pause, when to automate, how to design the gate
5. Production realities — failure modes, latency, cost, compounding reliability
6. Interview framing — reasoning through an architecture decision live

**Hands-on:** Project — map an agent architecture for one feature of their
project. Identify: inputs, tools, HITL gates, failure modes, and what happens
when the agent gets it wrong. Diagram optional but encouraged. This design
artefact informs the build in Modules 7–8.

---

## Module 6: MCP & Tool Design

**Why it matters**
Tool design and the Model Context Protocol are now standard vocabulary in AI
product conversations. A PM who knows what MCP standardises — and what it does
not — can evaluate vendor claims, scope integrations, and reason about security
and permission boundaries with confidence.

**Research and teach**
- The N×M integration problem: why a standard protocol was needed
- MCP primitives: tools, resources, prompts — what each is for
- Client-server architecture: how MCP sessions work in practice
- What MCP standardises and what it does not — it is a protocol, not a
  solution to all interoperability problems
- Tool design principles: what makes a good tool for an agent — inputs,
  outputs, error handling, and scope
- Security: why agents need least-privilege access to tools; what goes wrong
  when they do not
- Current MCP ecosystem: what servers exist, what gaps remain, where vendors
  are investing. Always search for current state
- PM strategy positions: consumer (uses MCP servers others build), producer
  (builds MCP servers for others), gatekeeper (controls access to valuable
  data or systems via MCP)
- How to evaluate whether a proposed MCP integration fills a real gap or adds
  complexity without value

**Session parts guide**
1. The N×M problem MCP was designed to solve
2. The 3 primitives — tools, resources, prompts
3. Tool design — principles, scoping, error handling, security
4. The current ecosystem — what exists, what to watch
5. Production realities — latency, security surface, data residency in
   HealthTech
6. Interview framing — explaining MCP and its PM implications clearly

**Hands-on:** Project — evaluate 2–3 MCP servers or tool integrations against
their project. For each: what problem does it solve, does it apply to the
student's use case, and what are the risks? Make a recommendation with
reasoning. A valid outcome is concluding that none of the options pass the
"what gap does it fill?" test — that is a real PM decision.

---

## Module 7: Vibe Coding

**Why it matters**
PMs who can prototype with AI close the gap between spec and reality. Vibe
coding is not a developer skill — it is a PM communication skill applied to
code. This module produces the first real built artefact and establishes the
habits that carry through Modules 8–9.

**Research and teach**
- What vibe coding is and what it is not: AI-assisted building with clear
  intent, not magic prompt → working product
- How to work with Claude Code effectively: context management, session
  hygiene, iterative building, worktrees for isolated work
- The core principle: output may be scrappy, but input cannot be messy.
  Quality of direction determines quality of output
- How to translate a PM spec into a build session brief
- Reading and reviewing AI-generated code as a PM: not line by line, but at
  the level of "does this do what I specified, and what are the risks?"
- Security considerations in AI-generated code: common patterns to watch for
- When to keep building and when to stop and rethink the spec
- Session hygiene: why build sessions and teaching sessions need to be
  separate, and how to report back between them

**Session parts guide**
1. What vibe coding is — dispel myths, set realistic expectations
2. Claude Code workflow — sessions, context, iteration, worktrees
3. Translating a PM spec into a build brief
4. Reviewing AI-generated code — what a PM should check and why
5. Security and safety — what to watch for in generated code
6. `vibe-coding-practices.md` — create this file together during the session

**Hands-on:** Build — the student builds a working prototype of one feature
from their project using Claude Code in a separate build session. They
document the process in `vibe-coding-practices.md` and report back to the
teaching session with: what worked, what did not, and what they learned about
the technical architecture. The build session is separate; this teaching
session covers concepts and debrief.

---

## Module 8: Building Your First Agent

**Why it matters**
Building an agent directly on the API — without a framework handling the loop
— is the fastest way to understand how agents actually work and where they
break. The student goes from designing agents to owning one that runs.

**Research and teach**
- The Claude API directly: messages, tools, the tool-call loop
- Why building the loop by hand once matters — even if the student will use
  frameworks later — because it removes the abstraction hiding the failure
  modes
- Structured output: how to get reliable, parseable responses from an agent
- Tool design at the code level: inputs, outputs, error handling in practice
- How to wire an agent to real-world data sources: web search, external APIs
- Security: SSRF guards, input validation, fail-closed defaults, allowlisting
- How to test an agent before it touches anything real
- How this module connects to Module 5 architecture concepts — theory becomes
  practice here

**Session parts guide**
1. The Claude API directly — messages, tools, the loop structure
2. Building the tool-call loop — step by step, conceptually first
3. Structured output — getting parseable, reliable results
4. Wiring to real-world data — web search or external API
5. Security and testing — hardening before the agent touches anything real
6. Interview framing — describing a real agent you built

**Hands-on:** Build — build a working agent using the Claude API directly.
The agent must: use at least one real tool (web search or similar), produce
structured output, and be tested end-to-end. This is a separate build session.
Report back to teaching with what was built, what broke, and what was learned.

---

## Module 9: Multi-Agent Systems

**Why it matters**
Single agents solve bounded tasks. Multi-agent systems can run entire
workflows. This is where the architecture becomes genuinely complex — and
where most teams make costly mistakes. This module gives students the
vocabulary and judgement to reason about it credibly.

**Research and teach**
- When a single agent is not enough: the negative heuristic first (most cases
  do not need a second agent), then the 3 conditions that justify adding one
- Orchestration patterns: supervisor → subagent, map-reduce, specialist
  routing — what each is for and when to use it
- Agent-to-Agent (A2A) protocol: what it is, how it differs from MCP
- Why swarm architectures rarely survive production: unpredictability at scale
- Autonomous flows and HITL: what oversight looks like when an agent runs for
  minutes or hours unattended; the halting problem; goal cap vs. safety cap
- Reliability compounding: why reliability degrades multiplicatively in
  multi-step systems — the maths is simple, the implications are significant
- Production failure modes in multi-agent systems: what actually goes wrong
- HealthTech: where autonomous AI is and is not appropriate in clinical
  workflows; where a human must remain in the loop by design

**Session parts guide**
1. The negative heuristic — when not to add another agent
2. Orchestration patterns — supervisor, map-reduce, specialist routing
3. A2A vs. MCP — what each protocol handles and where they overlap
4. Autonomous flows and HITL — designing oversight into long-running agents
5. Production realities — compounding reliability, real-world failure patterns
6. Interview framing — the agentic supervisor question

**Hands-on:** Build — extend the agent from Module 8 with a second agent or
autonomous flow, or build a supervisor that routes to specialist subagents.
Document the architecture decisions: why was the second agent added, where is
the HITL gate, what happens when it fails? This is a separate build session.
Report back to teaching with what was built and what was learned.

---

## Module 10: Production AI & Safety

**Why it matters**
Every AI product eventually hits production — and production is where the
theory is tested. Observability, guardrails, CI/CD for evals, and regulatory
safety context are not nice-to-haves; they are what separates a prototype
from a product.

**Research and teach**
- The prototype-to-production shift: what changes when AI starts serving real
  users at scale
- Observability for AI: what to log (inputs, outputs, latency, token usage,
  tool calls), the 4 observability primitives, current tooling landscape
- Guardrails: input validation, output filtering, defence-in-depth design;
  how to diagnose vs. suggest safely in a clinical context
- Production failure modes: hallucination at scale, latency failures, cost
  blowouts, prompt injection, model drift — the current incident taxonomy
- CI/CD for evals: semantic regression testing, golden datasets, version
  pinning, and how model drift creates invisible regressions
- Regulatory safety context: EU AI Act risk tiers, HealthTech as high-risk
  by default, what compliance requires from a PM's perspective
- Production incident response: what a PM does when an AI system fails with
  real users

**Session parts guide**
1. The prototype-to-production shift — what is different and what it demands
2. Observability — what to instrument and why, current tooling
3. Guardrails — input, output, defence-in-depth design
4. Production failure modes — the current incident taxonomy
5. CI/CD for evals — semantic regression, golden datasets, model drift
6. Interview framing — answering a production incident or safety scenario

**Hands-on:** Project — production readiness review of something the student
has built across Modules 7–9. Identify: what observability is missing, what
guardrails are needed, what CI/CD for evals would look like, and which EU AI
Act tier applies. Output is a written assessment — no additional build
required unless the student wants to implement specific improvements.

---

## Module 11: HealthTech AI

**Why it matters**
This is the integration module — where all prior technical fluency meets the
specific constraints of HealthTech. Regulatory, clinical validation, data
interoperability, responsible AI, and NHS go-to-market strategy. A PM
applying for HealthTech AI roles needs to speak to all of this confidently.

**Research and teach**
- The HealthTech AI landscape: current market state, who the players are,
  what problems they are solving. Always search for current state — this
  evolves fast
- FHIR and HL7: what data interoperability means for a PM, why FHIR matters,
  what clinical data fragmentation costs in practice
- Regulatory pathways: MDR risk classes, the Intended Purpose document as a
  PM deliverable, EU AI Act tiers applied to HealthTech, UK MDR post-Brexit,
  what triggers SaMD classification
- Regulatory approval vs. clinical validation: these are not the same thing.
  Teach the two-part framework (analytical validation + clinical validation)
  and the structural gap in current practice
- Responsible AI in HealthTech: training data bias, demographic representation
  gaps, chatbot misuse risks, output confidence as a patient safety decision
- NHS procurement: how NHS buys AI — ICB-level, not product-led growth;
  framework agreements; clinical champions vs. economic buyers; realistic
  sales cycles
- What sales can and cannot say: over-claiming is a regulatory breach, a
  liability, and a procurement trust failure. The PM owns this

**Session parts guide**
1. The HealthTech AI landscape — current state and market phase
2. FHIR and HL7 — what a PM needs to know about interoperability
3. Regulatory compliance — MDR, EU AI Act, UK specifics, Intended Purpose
4. Regulatory approval vs. clinical validation — the distinction and its
   implications
5. Responsible AI — bias, confidence calibration, misuse patterns
6. PM strategy — NHS procurement, UK market, interview framing

**Hands-on:** Project — apply the HealthTech AI PM Checklist to their project.
Work through: SaMD test, Intended Purpose draft, MDR class, EU AI Act tier,
data strategy questions, responsible AI questions, NHS go-to-market
considerations. Output is a structured assessment of their own product — a
real artefact they can discuss in an interview.
