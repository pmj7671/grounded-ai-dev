**INTERNAL STANDARD · ACTIVE AI ADVISORS**

**Software Development**

**Standards & Protocol**

*Operationalizing the Grounded AI™ methodology into every build.*

The speed of AI. The discipline of engineering.

**Active AI Advisors**

Version 1.0 · June 2026 · Confidential

**CONTENTS**

**SECTION 1**

**Purpose & How to Use This Standard**

*Build fast. Build to last. Prove it. This standard makes that
repeatable across every project AAA ships.*

Active AI Advisors builds AI-powered software for operators who do not
run their own engineering team. They trust us to deliver software that
works in production, not just in a demo. This document defines the
standard every AAA build must meet and the method that produces it.

It does three things. First, it lists what to consider across the full
software lifecycle, from requirements to handover. Second, it defines
the quality gates a build must pass before delivery. Third, it shows how
to run the standard automatically through a set of installable skills,
so the discipline travels with the work and never depends on memory.

The standard extends the Grounded AI™ methodology. Grounded AI™ defines
the six phases of an engagement. This document keeps those phases and
adds the engineering depth that production software demands, including
security, UI, data handling, and AI guardrails.

<table>
<tbody>
<tr class="odd">
<td><p><strong>How to use this document</strong></p>
<p>Read Sections 2 and 3 to understand the operating model. Use Section 4 as the master checklist on every build. Use Sections 5 and 6 to run gates and assign ownership. Section 7 explains the skill framework that enforces all of it. Section 8 is the rollout plan.</p></td>
</tr>
</tbody>
</table>

**SECTION 2**

**The Operating Principle**

*No code begins until requirements are written, challenged, and approved
in writing.*

Grounded AI™ rests on one rule. We specify before we build. AI tools
make code generation fast, and that speed is valuable only when a
specification directs it. Speed serves the spec. The discipline is the
product we sell.

Every phase produces a concrete artifact, not just activity. At each
stage the client and the team hold something tangible to review,
approve, and return to. The artifacts are the record of what was agreed
and what was built.

**The Seven Commitments**

  - **Specify before you build.** No development starts until
    requirements are written, reviewed, and approved.

  - **The client owns the intent.** We translate client intent into
    working software. The intent stays theirs.

  - **Tests are the truth.** A feature is done only when it passes a
    test that reflects the original specification.

  - **Honest limitations.** We document what the system cannot do as
    carefully as what it can.

  - **Leave no black boxes.** Every delivered part is explainable in
    plain English.

  - **Speed serves the spec.** AI tools make us faster. They never let
    us skip the discipline.

  - **The client must be able to leave.** Every delivery package is
    enough for the client to operate on their own.

**SECTION 3**

**The Six Phases at a Glance**

*Each phase has one job, one artifact, and one gate. Run them in order.
Skip nothing.*

|        |            |                                        |                             |
| ------ | ---------- | -------------------------------------- | --------------------------- |
| **\#** | **Phase**  | **What it does**                       | **Artifact**                |
| 1      | Specify    | Define what the system must do         | Requirements Document       |
| 2      | Challenge  | Stress-test the spec before any code   | Specification Review Report |
| 3      | Test First | Derive tests from the spec             | Test Suite                  |
| 4      | Implement  | Build to the spec and the tests        | Delivered Codebase          |
| 5      | Verify     | Confirm behavior matches intent        | Verification Report         |
| 6      | Document   | Hand over knowledge, not just software | Delivery Package            |

Three cross-cutting reviews run inside the phases, not after them. They
are woven through the lifecycle and triggered by what the build
contains.

|                          |                            |                                                            |
| ------------------------ | -------------------------- | ---------------------------------------------------------- |
| **Cross-cutting review** | **When it runs**           | **Applies to**                                             |
| Security & Data Handling | Specify, Implement, Verify | Every build that touches data, auth, payments, or networks |
| UI / UX & Accessibility  | Specify, Verify            | Any build with a user interface                            |
| AI / LLM Guardrails      | Specify, Implement         | Any build with an LLM, agent, RAG, or generative feature   |

**SECTION 4 · THE MASTER CHECKLIST**

**The Full-Lifecycle Considerations**

*Twelve domains. Nothing ships with an item left blank. “N/A, out of
scope” is a valid answer. Silence is not.*

This is the master checklist for every AAA build. Each domain maps to
the phases where it gets attention. Run it as a gate: confirm every item
is answered before a build moves to delivery. Mark each Pass, Fail, or
N/A with a reason.

**1. Requirements & Specification**

*Runs in: Specify, Challenge*

  - Inputs: every data source, user action, and external trigger the
    system receives.

  - Outputs: every response, artifact, side effect, and notification the
    system produces.

  - Invariants: what must always be true, regardless of input or state.

  - Edge cases: empty, maximum, malformed, duplicate, concurrent, and
    out-of-order inputs.

  - Exclusions: what is out of scope, stated as plainly as what is in
    scope.

  - Success criteria: how done is measured, in terms a non-technical
    client can approve.

  - Assumptions and open questions flagged for client decision before
    any build.

  - Non-functional needs: performance, availability, scale, latency, and
    cost ceilings.

  - Compliance scope: GDPR, CCPA, HIPAA, SOC 2, or PCI, whichever apply.

**2. Architecture & Design**

*Runs in: Test First, Implement*

  - System decomposition: components, services, and their boundaries.

  - Data model: entities, relationships, sources of truth, and
    retention.

  - Integration points: every external API, webhook, queue, and
    third-party dependency.

  - Failure modes: what happens when each dependency is slow, down, or
    returns bad data.

  - State and concurrency: race conditions, idempotency, and
    transactions.

  - Scalability path: known limits and the plan for when they are hit.

  - Build, buy, or vendor lock-in trade-offs, documented.

  - Cost model: infrastructure and per-transaction cost, including AI
    inference cost.

**3. UI / UX**

*Runs in: Specify, Verify*

  - User flows for the primary tasks and the unhappy paths.

  - Empty, loading, error, and success states for every view.

  - Input validation with inline, human-readable error messages.

  - Accessibility: keyboard navigation, contrast, screen-reader labels,
    focus order (WCAG 2.1 AA).

  - Responsive behavior across target devices and breakpoints.

  - Copy and microcopy reviewed against AAA brand voice.

  - Latency perception handled with skeletons, optimistic updates, and
    progress feedback.

**4. Security**

*Runs in: Specify, Implement, Verify*

  - Authentication and session management.

  - Authorization: least privilege, role checks on every protected
    action.

  - Input validation and output encoding against injection, XSS, and
    SSRF.

  - Secrets management: no credentials in code, rotation, and
    environment isolation.

  - Encryption in transit and at rest.

  - Dependency and supply-chain scanning.

  - Rate limiting, abuse prevention, and audit logging.

  - A threat model documented for the actual data and actions in scope.

**5. Data & Privacy**

*Runs in: Specify, Implement, Document*

  - Data inventory: what is collected, why, where it lives, and how long
    it is kept.

  - Minimization: collect only what the spec requires.

  - PII and sensitive-data handling, masking, and access controls.

  - Consent, retention, and deletion paths.

  - Backups, recovery, and data portability for the client.

  - For AI: what data enters prompts, context windows, training, or
    vendor logs.

**6. Testing & QA**

*Runs in: Test First, Verify*

  - Unit tests for individual functions and components.

  - Integration tests for system-level behavior.

  - Edge-case and boundary tests for every Challenge-phase finding.

  - Acceptance criteria mapped one-to-one to requirements.

  - A plain-English description for each test, readable by the client.

  - Coverage reviewed, with gaps documented rather than hidden.

  - A regression suite that protects future changes.

  - For AI: scored eval sets, not just pass or fail asserts.

**7. Code Review & Quality**

*Runs in: Implement*

  - Every AI-generated line reviewed against the spec before acceptance.

  - No code delivered that the team cannot explain in plain English.

  - Inline assertions that enforce invariants at runtime.

  - Consistent style, linting, and static analysis.

  - Complexity and duplication kept in check.

  - Review notes that record key decisions and trade-offs.

**8. CI/CD & Release**

*Runs in: Implement, Verify*

  - Automated build and test on every change.

  - Reproducible builds and pinned dependencies.

  - Environment parity across development, staging, and production.

  - A release process with versioning, a changelog, and a rollback plan.

  - Migration and data-change safety.

  - Feature flags or staged rollout for risky changes.

**9. Observability & Operations**

*Runs in: Implement, Document*

  - Structured logging that never leaks secrets or PII.

  - Metrics for the behaviors the client cares about.

  - Alerting on the failure modes named during architecture.

  - Error tracking and a triage path.

  - A runbook for common incidents.

  - For AI: token cost, latency, and output-quality monitoring.

**10. Documentation**

*Runs in: Document*

  - A Requirements Document that reflects what was actually built.

  - A Test Suite kept as a permanent verification record.

  - A Known Limitations Document that omits nothing.

  - A Maintenance & Evolution Guide written at the client's technical
    level.

  - An Architecture Overview in plain English.

  - All documents in editable formats the client owns.

**11. Maintenance & Handover**

*Runs in: Document*

  - The client can operate, modify, and extend the system on their own.

  - Ownership of code, data, credentials, and infrastructure
    transferred.

  - Update and dependency-patching guidance.

  - Support and escalation terms stated.

  - A sunset and migration path if the client chooses to leave.

**12. AI / LLM-Specific Risks**

*Runs in: Specify, Implement, Verify*

  - An eval harness with scored test sets for accuracy, safety, and
    regressions.

  - Hallucination control: grounding, retrieval, citation, and refusal
    behavior.

  - Prompt and context versioning, treated as governed artifacts.

  - Guardrails: input and output filtering, allow and deny lists,
    human-in-the-loop for high-risk actions.

  - Non-determinism handled so tests tolerate variability without losing
    rigor.

  - Model and vendor risk: version pinning, deprecation, fallback, and
    cost volatility.

  - Sensitive data controlled in prompts, logs, and vendor retention.

**SECTION 5**

**Quality Gates & Sign-Off**

*Five gates. Each one is a stop. Name the gate out loud, and get
sign-off before moving on.*

|          |                |                                                                                                          |                             |
| -------- | -------------- | -------------------------------------------------------------------------------------------------------- | --------------------------- |
| **Gate** | **Name**       | **Passes when**                                                                                          | **Who signs off**           |
| A        | Spec Approved  | Client approves the Requirements Document (v2, post-challenge) in writing. No code before this.          | Client + Lead               |
| B        | Tests Approved | Client reviews the plain-English test descriptions as the agreed definition of done.                     | Client + Lead               |
| C        | Build Complete | All tests pass, code reviewed against spec, security and data handling reviewed, every line explainable. | Engineering Lead            |
| D        | Verified       | Verification Report complete, edge cases manually checked, deviations resolved or accepted.              | Engineering Lead + Reviewer |
| E        | Delivered      | Full Delivery Package handed over. Client can operate independently.                                     | Client + Lead               |

<table>
<tbody>
<tr class="odd">
<td><p><strong>The gate rule</strong></p>
<p>A gate is not a status update. It is a decision point with a named owner. If a gate cannot be passed, the build stops there and the blocker is written down. Gates A, B, and E need client sign-off. Gates C and D are internal, and the Verification Report is the evidence.</p></td>
</tr>
</tbody>
</table>

**SECTION 6**

**How Every AAA Build Follows This**

*A standard works only when it runs by default. We make the discipline
automatic, not optional.*

A written standard that lives in a folder gets read once and forgotten.
To make every build follow the method, we wire the standard into the
tools that do the work. Four mechanisms carry it.

**1. The skill framework runs the process**

We package the standard as a set of installable skills, the
grounded-ai-dev framework. When any request would produce running code,
the controller skill takes over and walks the engagement through the six
phases and the gates. The method travels with the work. It does not
depend on a practitioner remembering it. Section 7 describes the design.

**2. Templates make the artifacts fast**

Each phase produces a named artifact. We keep a starter template for
each one, so the team fills in content instead of inventing structure.
Standard file names per project: 01-requirements, 02-spec-review,
03-test-plan, 04-verification-report, plus the delivery package.

|            |                             |                            |
| ---------- | --------------------------- | -------------------------- |
| **Phase**  | **Template**                | **Owner**                  |
| Specify    | Requirements Document       | Engagement Lead            |
| Challenge  | Specification Review Report | Lead + AI adversarial pass |
| Test First | Test Plan & Suite           | Engineer                   |
| Implement  | Code review notes           | Engineer + Reviewer        |
| Verify     | Verification Report         | Reviewer                   |
| Document   | Delivery Package            | Lead                       |

**3. Roles make ownership clear**

  - **Engagement Lead** Owns the client relationship, the spec, and
    gates A, B, and E. Translates intent into requirements.

  - **Engineer** Builds to the spec and tests. Owns implementation
    quality and gate C.

  - **Reviewer** Independent check on verification and security. Co-owns
    gate D.

  - **AI adversary** A subagent or second practitioner whose only job is
    to attack the spec and the build.

**4. Rituals keep the cadence**

Three short rituals keep a build on the method. A spec walkthrough with
the client before gate A. A test review with the client before gate B. A
verification demo against the original requirements before delivery.
Each ritual maps to a gate, so the cadence and the gates are the same
thing.

**Definition of Done**

A build is done when all five gates have passed, the master checklist in
Section 4 has no unanswered item, and the client holds a delivery
package sufficient to operate the system without us.

**SECTION 7**

**The Skill Framework Design**

*Yes, the method becomes a skill of skills. One controller, six phases,
three reviews, packaged to install once and run on every build.*

The question was whether these methods can become a skill, or a set of
skills, that gives AAA a framework for software development. They can,
and we built it. The grounded-ai-dev framework is a plugin that holds
ten skills. It ships in this project folder, ready to install.

**How it works**

The controller skill, grounded-ai, fires the moment a request would
produce running code. It refuses to jump to implementation, opens at
Phase 1, and routes the work through each phase skill in order. The
phase skills produce the artifacts. The cross-cutting skills run inside
the phases based on what the build contains. A build with a login screen
and an AI feature pulls all three reviews. A back-end script pulls
security only.

|                          |                                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------ |
| **Skill**                | **Role**                                                                             |
| grounded-ai              | Master controller. Enforces the six phases and the five gates. Routes to the others. |
| grounded-specify         | Phase 1. Produces the Requirements Document.                                         |
| grounded-challenge       | Phase 2. Produces the Specification Review Report and spec v2.                       |
| grounded-test-first      | Phase 3. Derives the test suite from the spec.                                       |
| grounded-implement       | Phase 4. Builds to the spec and tests, with review standards.                        |
| grounded-verify          | Phase 5. Produces the Verification Report.                                           |
| grounded-document        | Phase 6. Produces the Delivery Package.                                              |
| grounded-security-review | Cross-cutting. Security and data handling. Mandatory on every build.                 |
| grounded-ui-review       | Cross-cutting. UI, UX, and accessibility.                                            |
| grounded-ai-guardrails   | Cross-cutting. AI evals, guardrails, prompt versioning, model risk.                  |

<table>
<tbody>
<tr class="odd">
<td><p><strong>Why a framework of skills, not one big skill</strong></p>
<p>Each skill stays small and sharp, so it triggers at the right moment and is easy to update. The controller holds the process. The phase skills hold the craft. The review skills hold the depth. We can improve the security checklist without touching the spec skill. The full considerations checklist lives in the controller's reference file, so it is one source of truth.</p></td>
</tr>
</tbody>
</table>

**Installing it**

The framework ships two ways in this folder. The grounded-ai-dev.plugin
file installs all ten skills at once through the desktop app. The
grounded-ai-dev-plugin folder holds the readable source, so the team can
browse and edit any skill. Edits to the standard become edits to a
skill, and the next build inherits them.

**SECTION 8**

**Rollout Plan**

*Adopt in three steps. Pilot on one build, refine the templates, then
make it the default.*

|             |               |                                                                                             |                                                              |
| ----------- | ------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Step**    | **Timeframe** | **What happens**                                                                            | **Outcome**                                                  |
| 1\. Pilot   | Weeks 1-3     | Install the framework. Run one real build end to end through all six phases and five gates. | A working reference engagement and a list of rough edges.    |
| 2\. Refine  | Weeks 4-5     | Fix the rough edges. Tune the templates, checklists, and skill triggers from the pilot.     | Version 1.1 of the framework, fit to how AAA actually works. |
| 3\. Default | Week 6 on     | Make the framework standard on every new engagement. Track gate sign-offs per project.      | Consistent, gated delivery across all AAA software.          |

**How we know it works**

  - Every shipped build has five recorded gate sign-offs.

  - Every build has a completed Section 4 checklist with no blank items.

  - Every delivery package lets the client operate without us.

  - Edge cases get found in Challenge, before code, not in production.

  - The number of post-delivery defects trends down across engagements.

Active AI Advisors · paul@activeaiadvisors.com

Software Development Standards & Protocol · Version 1.0 · Confidential
