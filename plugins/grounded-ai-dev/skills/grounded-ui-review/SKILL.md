---
name: grounded-ui-review
description: >
  Cross-cutting UI/UX and accessibility checklist for Grounded AI engagements. Use on any build
  with a user interface — during Specify (UX requirements) and Verify (usability and
  accessibility pass). Trigger when designing or reviewing screens, flows, forms, dashboards, or
  any user-facing surface, or when checking accessibility.
---

# Cross-Cutting — UI / UX & Accessibility Review

Run during Specify (capture UX requirements) and Verify (usability and accessibility pass).
Record findings in `ui-review.md`. Apply AAA brand voice to all copy.

## Flows & states
- Primary task flows are defined, including the unhappy paths.
- Every view has empty, loading, error, and success states.
- Destructive actions require confirmation and are reversible where possible.
- Latency is masked: skeletons, optimistic updates, visible progress.

## Inputs & feedback
- All inputs validated with inline, human-readable error messages.
- Errors say what went wrong and how to fix it — never raw codes.
- Forms preserve user input on error.

## Accessibility (target WCAG 2.1 AA)
- Full keyboard navigation; logical focus order; visible focus.
- Color contrast meets AA; color is never the only signal.
- Screen-reader labels on controls, images, and dynamic regions.
- Respects reduced-motion preferences.

## Responsiveness & copy
- Works across target devices and breakpoints.
- Microcopy reviewed against brand voice — lead with the verb, be specific, stay warm.
