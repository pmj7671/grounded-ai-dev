---
name: grounded-verify
description: >
  Phase 5 of Grounded AI — VERIFY. Use before delivery to confirm the built system behaves the
  way the client actually needs, beyond just running tests. Trigger when implementation is
  complete or when the user asks to verify, validate, or sign off a build. Produces a
  Verification Report and a delivery sign-off checklist.
---

# Phase 5 — VERIFY: Confirm Behavior Matches Intent

Go beyond running tests. Ask the higher-order question: does this solution behave the way the
client actually needs it to behave? Save the output as `04-verification-report.md`.

## Verification pass

- All tests pass and are reviewed for coverage completeness.
- Every Phase 2 edge case is tested manually, not just by automated assertion.
- The solution is demonstrated against the original Requirements Document.
- Any deviation from the spec is documented and either resolved or formally accepted with rationale.
- Performance, security, and data handling are reviewed (`grounded-security-review`).
- Accessibility and usability pass for any UI (`grounded-ui-review`).
- Eval scores reviewed for any AI feature (`grounded-ai-guardrails`).

## Produce the Verification Report

1. Test results summary with pass/fail status.
2. Manual verification notes for each edge case.
3. List of accepted deviations from spec, with rationale.
4. Sign-off checklist for delivery.

## Gate D

Verification is complete when the report is done, edge cases are manually checked, and deviations
are resolved or accepted. Then proceed to `grounded-document`.
