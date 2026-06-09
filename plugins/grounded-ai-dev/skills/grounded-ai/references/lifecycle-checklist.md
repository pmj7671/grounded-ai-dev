# Grounded AI — Full-Lifecycle Considerations Checklist

The complete list of what every Active AI Advisors build must consider. Each domain maps to one
or more of the six phases. Use it as a gate checklist: nothing on this list passes to delivery
unanswered. "N/A — out of scope" is an acceptable answer; silence is not.

## 1. Requirements & Specification (Phase 1–2)
- Inputs: every data source, user action, and external trigger the system receives.
- Outputs: every artifact, response, side effect, and notification the system produces.
- Invariants: what must always be true, regardless of input or state.
- Edge cases: empty, maximum, malformed, duplicate, concurrent, and out-of-order inputs.
- Exclusions: what is explicitly out of scope, stated as plainly as what is in scope.
- Success criteria: how "done" is measured, in terms a non-technical client can approve.
- Assumptions and open questions: flagged for client decision before build.
- Non-functional requirements: performance, availability, scale, latency, cost ceilings.
- Compliance and regulatory scope: GDPR, CCPA, HIPAA, SOC 2, PCI — whichever apply.

## 2. Architecture & Design (Phase 3–4)
- System decomposition: components, services, and their boundaries.
- Data model: entities, relationships, sources of truth, retention.
- Integration points: every external API, webhook, queue, and third-party dependency.
- Failure modes: what happens when each dependency is slow, down, or returns garbage.
- State and concurrency: race conditions, idempotency, transactions.
- Scalability path: known limits and the plan for when they are hit.
- Build vs. buy vs. vendor lock-in: documented trade-offs.
- Cost model: infrastructure and per-transaction cost, including AI inference cost.

## 3. UI / UX (Phase 1, 4–5) — see `grounded-ui-review`
- User flows for the primary tasks and the unhappy paths.
- Empty, loading, error, and success states for every view.
- Input validation and inline, human-readable error messages.
- Accessibility: keyboard navigation, contrast, screen-reader labels, focus order (WCAG 2.1 AA).
- Responsive behavior across target devices and breakpoints.
- Copy and microcopy reviewed against brand voice.
- Latency perception: skeletons, optimistic updates, progress feedback.

## 4. Security (Phase 1, 4–5) — see `grounded-security-review`
- Authentication and session management.
- Authorization: least privilege, role checks on every protected action.
- Input validation and output encoding (injection, XSS, SSRF).
- Secrets management: no credentials in code, rotation, environment isolation.
- Transport and storage encryption.
- Dependency and supply-chain scanning.
- Rate limiting, abuse prevention, and audit logging.
- Threat model documented for the actual data and actions in scope.

## 5. Data & Privacy (Phase 1, 4–6)
- Data inventory: what is collected, why, where it lives, how long it is kept.
- Minimization: collect only what the spec requires.
- PII and sensitive-data handling, masking, and access controls.
- Consent, retention, and deletion paths.
- Backups, recovery, and data portability for the client.
- For AI: what data enters prompts, context windows, training, or vendor logs.

## 6. Testing & QA (Phase 3, 5)
- Unit tests for individual functions and components.
- Integration tests for system-level behavior.
- Edge-case and boundary tests for every Phase 2 finding.
- Acceptance criteria mapped one-to-one to requirements.
- Plain-English description for each test (the client's definition of done).
- Coverage reviewed; gaps documented, not hidden.
- Regression suite that protects future changes.
- For AI: eval sets and scored behavior tests (see `grounded-ai-guardrails`).

## 7. Code Review & Quality (Phase 4)
- Every AI-generated line reviewed against the spec before acceptance.
- No code delivered that the team cannot explain in plain English.
- Inline assertions enforce invariants at runtime.
- Consistent style, linting, and static analysis.
- Complexity and duplication kept in check.
- Review notes record key decisions and trade-offs.

## 8. CI/CD & Release (Phase 4–5)
- Automated build and test on every change.
- Reproducible builds and pinned dependencies.
- Environment parity: dev, staging, production.
- Release process: versioning, changelog, rollback plan.
- Migration and data-change safety.
- Feature flags or staged rollout for risky changes.

## 9. Observability & Operations (Phase 4–6)
- Structured logging without leaking secrets or PII.
- Metrics for the behaviors the client cares about.
- Alerting on the failure modes identified in architecture.
- Error tracking and a triage path.
- Runbook for common incidents.
- For AI: token cost, latency, and output-quality monitoring.

## 10. Documentation (Phase 6)
- Requirements Document reflecting what was actually built.
- Test Suite as a permanent verification record.
- Known Limitations Document — honest, nothing omitted.
- Maintenance & Evolution Guide at the client's technical level.
- Architecture Overview in plain English.
- All documents in editable formats the client owns.

## 11. Maintenance & Handover (Phase 6)
- Client can operate, modify, and extend the system independently.
- Ownership of code, data, credentials, and infrastructure transferred.
- Update and dependency-patching guidance.
- Support and escalation terms stated.
- Sunset and migration path if the client chooses to leave.

## 12. AI / LLM-Specific Risks (cross-cutting) — see `grounded-ai-guardrails`
- Eval harness: scored test sets for accuracy, safety, and regressions.
- Hallucination control: grounding, retrieval, citation, refusal behavior.
- Prompt and context versioning, treated as governed artifacts.
- Guardrails: input and output filtering, allow/deny lists, human-in-the-loop for high-risk actions.
- Non-determinism: how tests tolerate variability without losing rigor.
- Model and vendor risk: version pinning, deprecation, fallback, cost volatility.
- Sensitive data in prompts, logs, and vendor retention.
