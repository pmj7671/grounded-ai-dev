# Grounded AI — Development Framework

Active AI Advisors' standard for building AI-powered software with the speed of AI tooling and the discipline of engineering. This repo holds the Grounded AI development standard and an installable plugin marketplace that runs the standard on every build.

## What's here

| Path | What it is |
|------|------------|
| `.claude-plugin/marketplace.json` | Marketplace manifest — install the plugin from this repo |
| `plugins/grounded-ai-dev/` | The plugin: 10 skills enforcing the six-phase, gated process |
| `docs/` | The Software Development Standards & Protocol (Markdown + authoritative .docx) |

## The method

Every build moves through six phases, each with a concrete artifact and a sign-off gate:

**Specify -> Challenge -> Test First -> Implement -> Verify -> Document**

Three cross-cutting reviews — security, UI/UX, and AI guardrails — run inside the phases. Five gates (A Spec Approved, B Tests Approved, C Build Complete, D Verified, E Delivered) stop the work until each is signed off. Prime directive: no code until the spec is written, challenged, and approved in writing.

## Install the plugin

Add this repo as a plugin marketplace in the Claude desktop app, then install **grounded-ai-dev**. The `grounded-ai` controller then takes over any build request and walks it through the phases.

Active AI Advisors · paul@activeaiadvisors.com · Confidential
