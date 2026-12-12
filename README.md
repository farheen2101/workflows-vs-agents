# Workflows vs AI Agents: Design Document

A short design document comparing fixed workflows and AI agents: when a simple
step-by-step automation should be used instead of a free-running agent.

## What's inside

- **Design document** (Word file in this repo) with three business examples,
  each with a clear recommendation.

## Summary of recommendations

| Example | Recommendation | Main reason |
|---|---|---|
| Leave request approval | Fixed workflow | Fixed rules, needs consistency and an audit trail |
| Software troubleshooting support | AI agent with guardrails | Next step depends on what is discovered |
| Sales lead qualification | Workflow with one AI step | Mostly fixed steps, only one language task |

## Key takeaway

Start with the simplest design that works. Add a model call to a single step
if language understanding is needed. Use a full agent only when the path to
the goal cannot be known in advance, and limit its tools and steps.

---

Author: Farheen Begum
Nexlevr Agentic AI Developer Internship, Quest 3
