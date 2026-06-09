---
name: grounded-test-first
description: >
  Phase 3 of Grounded AI — TEST FIRST. Use after the spec is approved (Gate A) to derive a test
  suite from the specification before any implementation. Trigger when grounded-challenge
  completes and the client has approved requirements, or when the user asks to write tests from
  the spec. Produces a Test Suite with plain-English descriptions.
---

# Phase 3 — TEST FIRST: Define Done Before Building

Write tests from the specification, not from the code. This is the discipline heart of Grounded
AI. The test suite is the agreed, objective definition of "done." Save plain-English test
descriptions as `03-test-plan.md` and the test code in the project's test directory.

## Build the Test Suite

- **Unit tests** for individual functions and components.
- **Integration tests** for system-level behavior.
- **Edge-case and boundary tests** — one for every item surfaced in Phase 2.
- **Acceptance criteria** mapped one-to-one to requirements.
- **Plain-English description** for each test: what it verifies, in client-readable language.

## Rules

- Every invariant in the spec has at least one corresponding test.
- Every Phase 2 edge case has a test.
- Tests derive from the spec, never from anticipated code.
- For AI/LLM features, build scored eval sets, not just pass/fail asserts — see
  `grounded-ai-guardrails`.

## Gate B

Present the plain-English test descriptions to the client as the definition of "done." Get
review and approval before implementation begins.
