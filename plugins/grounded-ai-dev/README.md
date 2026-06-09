# Grounded AI — Development Framework (plugin)

Operationalizes Active AI Advisors' **Grounded AI** methodology so every piece of software AAA
produces follows the same spec-driven, quality-gated process: the speed of AI tooling with the
discipline of engineering.

## What it does

When any request would produce running code, the `grounded-ai` controller takes over and routes
the work through six phases, each with a concrete artifact and a sign-off gate. Cross-cutting
checklists for security, UI/UX, and AI guardrails run inside the phases.

## Skills

| Skill | Role |
|-------|------|
| `grounded-ai` | Master controller — enforces the six phases and the quality gates |
| `grounded-specify` | Phase 1 — Requirements Document |
| `grounded-challenge` | Phase 2 — Specification Review Report |
| `grounded-test-first` | Phase 3 — Test Suite from the spec |
| `grounded-implement` | Phase 4 — Build to the spec and tests |
| `grounded-verify` | Phase 5 — Verification Report |
| `grounded-document` | Phase 6 — Delivery Package |
| `grounded-security-review` | Cross-cutting — security & data handling (mandatory) |
| `grounded-ui-review` | Cross-cutting — UI/UX & accessibility |
| `grounded-ai-guardrails` | Cross-cutting — AI/LLM evals & guardrails |

The full lifecycle considerations checklist lives in
`skills/grounded-ai/references/lifecycle-checklist.md`.

## Quality gates

A (Spec approved) → B (Tests approved) → C (Build complete) → D (Verified) → E (Delivered).
No gate is passed without sign-off.

## How to use

Just start a build request. The controller opens at Phase 1 and walks the engagement. To run a
single phase or review, name its skill.

Active AI Advisors · paul@activeaiadvisors.com
