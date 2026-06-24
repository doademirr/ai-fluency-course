# AI Fluency Learning Modules for HealthTech PMs

An interactive, personalised AI-fluency tutoring framework that is uniquely
built for HealthTech Product Managers.

Every session starts with Claude researching the current state of the field,
so you are always learning what is true now, not what was written into a
static course months ago.

This course is hands-on, encourages dialogue, and explores real case-studies.
You will finish with a real portfolio of 11 hands-on artefacts, not a
certificate.

---

## What you need

- A **Claude subscription** — Claude.ai Pro or Team, or Anthropic API access
- **Claude Code** — the CLI that runs the 3 skills in this framework

---

## Setting up Claude Code

If you haven't used Claude Code before:

1. Install it from the terminal:
   ```
   npm install -g @anthropic-ai/claude-code
   ```
2. Run `claude` to open your first session and authenticate with your
   Anthropic account
3. Create a folder for your learning files and navigate to it:
   ```
   mkdir ~/ai-fluency-learning && cd ~/ai-fluency-learning
   ```
4. Clone this repo into that folder:
   ```
   git clone https://github.com/doademirr/ai-fluency-course.git .
   ```
5. Start a Claude Code session in that folder:
   ```
   claude
   ```

The 3 skills are now available. Type `/ai-fluency-setup` to begin.

---

## Get started

```
/ai-fluency-setup
```

Run this once before anything else. Claude will ask a few questions about
your background, goals, and what you might want to build. It creates your
personal profile and sets up your progress tracker. Takes about 5–10 minutes.

---

## The 3 commands

| Command | When to use it |
|---|---|
| `/ai-fluency-setup` | Once, before anything else |
| `/ai-fluency-teach` | Every learning session — Claude picks up where you left off |
| `/ai-fluency-quiz [module number]` | After a module, to revise and assess your learning |

---

## The 11 modules

| # | Module | What you will cover |
|---|---|---|
| 1 | How AI Works | The origin story, how transformers work, and the vocabulary every subsequent module builds on |
| 2 | Context Engineering | What LLMs see and why context quality drives output quality — system prompts and RAG |
| 3 | The LLM Landscape | Which model, when, and why — comparative analysis and model selection as a PM skill |
| 4 | Evals | How to define "good enough" and measure it — the PM's quality gate for AI products |
| 5 | Agent Architecture | How agents differ from workflows, the common patterns, and how to design human oversight |
| 6 | MCP & Tool Design | How agents act in the world — tool design, the Model Context Protocol, and permission boundaries |
| 7 | Vibe Coding | Building a working prototype with AI — from spec to shipped artefact |
| 8 | Building Your First Agent | Writing a working agent using the Claude API directly — tool-call loop, structured output, testing |
| 9 | Multi-Agent Systems | When to add agents, orchestration patterns, autonomous flows, and reliability at scale |
| 10 | Production AI & Safety | Observability, guardrails, CI/CD for evals, and regulatory safety context |
| 11 | HealthTech AI | Regulatory pathways, clinical validation, FHIR, responsible AI, and go-to-market strategy |

The curriculum is research-driven. Claude searches for current developments
before every session — the content reflects what is true today, not what was
written into a static file.

---

## How sessions work

Each session runs through theory interactively — Claude teaches, asks
questions, and pushes you to apply what you are learning. At the end of
every session, Claude agrees a hands-on component with you (a homework
exercise or a project build) and saves two files: a theory file covering
what was taught, and a homework or project file you work through between
sessions.

---

## What you will build

- An AI-human analogy table — a personal reference card for key concepts
- A system prompt written and evaluated against your own quality criteria
- An LLM comparison matrix from hands-on testing across models
- An eval suite designed for a real feature in your project
- An agent architecture map with HITL gates and failure modes identified
- An MCP tool integration assessment
- A working prototype built with Claude Code
- A working agent built directly on the Claude API
- A multi-agent system or autonomous flow
- A production readiness review
- A regulatory assessment of your own product

---

## Not in HealthTech?

Modules 1–10 adapt to any industry — specify your sector during
`/ai-fluency-setup` and Claude will tailor all examples and projects
accordingly. Module 11 covers regulatory and go-to-market strategy: Claude
will adapt this to your industry and location, both of which are captured
during setup.

---

## Licence

MIT
