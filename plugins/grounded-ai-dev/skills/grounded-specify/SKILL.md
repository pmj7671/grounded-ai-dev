---
name: grounded-specify
description: >
  Phase 1 of Grounded AI — SPECIFY. Use when starting a new software build, feature, or product
  and you need to define what the system must do before any code. Trigger when the user describes
  something to build, or when grounded-ai routes here. Produces a plain-English Requirements
  Document the client can review and approve.
---

# Phase 1 — SPECIFY: Define the What

Write precise, plain-English requirements before any code. The document must be readable and
approvable by a non-technical client. Save it to the project folder as `01-requirements.md`,
versioned (v1).

## Produce the Requirements Document with these sections

1. **Purpose** — one paragraph: what this system is for and who uses it.
2. **Inputs** — every data source, user action, and external trigger.
3. **Outputs** — every response, artifact, side effect, and notification.
4. **Behaviors** — for each feature, a plain-English statement of what it does.
5. **Invariants** — what must always be true, no matter what.
6. **Edge cases** — empty, max, malformed, duplicate, concurrent, out-of-order inputs.
7. **Exclusions** — what the system will explicitly NOT do.
8. **Non-functional requirements** — performance, scale, availability, cost, compliance.
9. **Open questions** — every assumption flagged for client decision.

## Rules

- Every requirement must be testable. If it cannot be tested, rewrite it.
- Scope exclusions must be as explicit as inclusions.
- Write for a smart non-technical reader. No jargon without a plain-English gloss.
- Version the document. Do not start any build until the client approves it in writing (Gate A).

## Hand-off

When the draft is ready, do not proceed to code. Load `grounded-challenge` to stress-test the
spec. If the project has a UI, also pull UX requirements via `grounded-ui-review`; if it has an
AI/LLM feature, capture AI requirements via `grounded-ai-guardrails`; always note the security
surface via `grounded-security-review`.
