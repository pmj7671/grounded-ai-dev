---
name: grounded-challenge
description: >
  Phase 2 of Grounded AI — CHALLENGE. Use after a Requirements Document exists and before any
  tests or code, to stress-test the specification for gaps, ambiguities, and edge cases. Trigger
  when grounded-specify completes or when the user asks to review or pressure-test requirements.
  Produces a Specification Review Report and an updated Requirements Document (v2).
---

# Phase 2 — CHALLENGE: Find the Holes

Test the specification before testing the code. This phase often uncovers the most valuable
insights of the engagement — before any development cost is incurred. Save the output as
`02-spec-review.md`.

## Systematically interrogate the spec

Ask and answer, in writing:
- What edge cases does this spec not handle?
- Are there contradictions or ambiguities?
- What could a user do that we have not anticipated?
- What security or data-integrity risks do these requirements imply?
- What happens when each external dependency is slow, down, or returns bad data?
- Which requirements are not yet testable?

## Produce the Specification Review Report

1. **Identified gaps, ambiguities, and edge cases** — numbered list.
2. **Recommended resolution** for each item.
3. **Client decisions required** before proceeding.
4. **Updated Requirements Document (v2)** incorporating accepted resolutions.

## Method

- Use adversarial AI review plus practitioner judgment. Consider running a subagent to attack
  the spec independently.
- Pull `grounded-security-review` for the threat-surface pass and `grounded-ai-guardrails` if
  the system has generative features.

## Gate A

Present v2 and request written client approval. No code, no tests until Gate A passes.
