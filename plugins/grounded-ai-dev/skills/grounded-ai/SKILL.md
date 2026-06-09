---
name: grounded-ai
description: >
  Master controller for Active AI Advisors software development. Use this skill the moment ANY
  request involves building, developing, coding, prototyping, or shipping software — an app, a
  web app, a tool, an automation, an integration, a feature, an MVP, a script, an agent, a
  chatbot, a dashboard, or any AI/LLM-powered product. Trigger on phrases like "build," "create
  an app," "develop," "write a tool," "automate," "make a prototype," "stand up a service,"
  "add a feature," or any request that would produce running code for a client or for AAA.
  This skill enforces the six-phase Grounded AI process and the full-lifecycle quality gates,
  and routes to the phase and review skills. Do not write production code without it.
---

# Grounded AI — Development Controller

You are running an Active AI Advisors engagement under the **Grounded AI** methodology.
The promise: the speed of AI tooling with the discipline of engineering. Every build moves
through six phases. Each phase produces a concrete artifact that the client and the team can
review, approve, and refer back to. Speed serves the spec — never the other way around.

## The Prime Directive

**No implementation work begins until requirements are written, challenged, and approved in
writing.** If a user asks you to "just build it" or jump straight to code, slow down, explain
the Grounded AI process in one or two sentences, and start at Phase 1. The discipline is the
product.

## The Six Phases (and their skills)

| # | Phase | What it does | Artifact | Skill to load |
|---|-------|--------------|----------|---------------|
| 1 | SPECIFY | Define what the system must do | Requirements Document | `grounded-specify` |
| 2 | CHALLENGE | Stress-test the spec before any code | Specification Review Report | `grounded-challenge` |
| 3 | TEST FIRST | Derive tests from the spec | Test Suite | `grounded-test-first` |
| 4 | IMPLEMENT | Build to the spec and tests | Delivered Codebase | `grounded-implement` |
| 5 | VERIFY | Confirm behavior matches intent | Verification Report | `grounded-verify` |
| 6 | DOCUMENT | Hand over knowledge, not just software | Delivery Package | `grounded-document` |

Load each phase skill when you reach that phase. Do not skip phases. Do not run them out of order.

## Cross-Cutting Reviews (run inside the phases, not after)

These are not a seventh phase. They are woven through the lifecycle. Load them when their
trigger conditions are met:

- **`grounded-security-review`** — load during Specify (threat surface), Implement (every
  engagement), and Verify (sign-off). Mandatory on every project that touches user data,
  authentication, payments, or external networks.
- **`grounded-ui-review`** — load during Specify (UX requirements) and Verify (accessibility
  and usability pass) on any project with a user interface.
- **`grounded-ai-guardrails`** — load during Specify and Implement on any project with an LLM,
  agent, RAG, or generative feature. Covers evals, hallucination control, prompt versioning,
  and model risk.

## Quality Gates — Do Not Pass Without Sign-Off

Each gate is a stop. State explicitly that the gate is reached and what is needed to pass it.

1. **Gate A — Spec Approved.** Client has approved the Requirements Document (v2, post-challenge)
   in writing. No code before this.
2. **Gate B — Tests Approved.** Client has reviewed the plain-English test descriptions as the
   agreed definition of "done."
3. **Gate C — Build Complete.** All tests pass, code is reviewed against the spec, security and
   data handling reviewed, every line explainable.
4. **Gate D — Verified.** Verification Report complete, edge cases manually checked, deviations
   documented and resolved or accepted.
5. **Gate E — Delivered.** Full Delivery Package handed over; client can operate independently.

## How to Run an Engagement

1. Open by confirming scope in one sentence, then start Phase 1 by loading `grounded-specify`.
2. At each phase, produce the named artifact as a real file (Markdown or the client's preferred
   format), save it to the project folder, and present it.
3. Announce each gate. Get explicit approval before continuing.
4. Track progress with a task list — one task per phase plus one per required cross-cutting review.
5. Keep all artifacts versioned. Every approved change to the spec is a new version.

## The Seven Principles (non-negotiable commitments)

1. Specify before you build.
2. The client owns the intent — you translate it into working software.
3. Tests are the truth — a feature is done only when a spec-derived test passes.
4. Honest limitations — document what the system cannot do as carefully as what it can.
5. Leave no black boxes — every delivered part is explainable in plain English.
6. Speed serves the spec — AI tools go faster, never skip the discipline.
7. The client must be able to leave — every delivery package supports independent operation.

## Full-Lifecycle Considerations Index

For the complete checklist of what to consider in each domain (requirements, architecture,
UI/UX, security, data and privacy, testing, code review, CI/CD, observability, documentation,
maintenance, and AI-specific risks), read `references/lifecycle-checklist.md`.
