---
name: grounded-security-review
description: >
  Cross-cutting security and data-handling checklist for Grounded AI engagements. Use on EVERY
  build that touches user data, authentication, payments, secrets, or external networks — during
  Specify (threat surface), Implement (build review), and Verify (sign-off). Trigger when
  reviewing security, threat modeling, handling sensitive data, or signing off a build. Mandatory
  on every project.
---

# Cross-Cutting — Security & Data Handling Review

Run this checklist at three points: Specify (define the threat surface), Implement (review the
build), and Verify (sign off). Record findings in `security-review.md`. Mark each item Pass,
Fail, or N/A with a reason. Silence is not an answer.

## Threat surface (Phase 1)
- Who are the actors, including malicious ones? What can each do?
- What data is sensitive? Where does it enter, rest, and leave the system?
- What external networks, APIs, and dependencies are trusted?

## Build review (Phase 4)
- **AuthN** — identity verified; sessions managed and expired correctly.
- **AuthZ** — least privilege; every protected action checks the actor's role.
- **Input validation** — all inputs validated; injection, XSS, SSRF, path traversal blocked.
- **Output encoding** — context-aware encoding on all rendered or returned data.
- **Secrets** — none in code or logs; loaded from environment; rotatable.
- **Encryption** — TLS in transit; sensitive data encrypted at rest.
- **Dependencies** — scanned for known vulnerabilities; versions pinned.
- **Rate limiting & abuse** — limits on expensive and sensitive endpoints.
- **Audit logging** — security-relevant events logged without leaking PII.

## Sign-off (Phase 5)
- Threat model matches what was actually built.
- No high-severity finding left unresolved or unaccepted.
- Data retention, deletion, and access controls match the spec and compliance scope.
