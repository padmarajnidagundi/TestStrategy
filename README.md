# Test Strategy - Software Testing in AI SDLC (AI-native or agentic software development lifecycle)

A public-facing Lean Canvas test strategy for AI agents and MCP-enabled systems.

[![Animation: the nine Lean Canvas blocks fill in, then the Discover, Specify, Generate, Execute, Improve loop runs](assets/test-strategy-animation.svg)](https://padmarajnidagundi.github.io/TestStrategy/)

## Live Demo

- https://padmarajnidagundi.github.io/TestStrategy/

## Overview

This repository hosts a one-page Lean Canvas that turns AI agent quality risks into test scenarios, measurable quality gates, and a continuous improvement loop.

## QA/Test Engineer Steps: Lean Canvas for Test Strategy in the AI Agentic Era

Based on the thesis document (`PD_Nidagundi_FINAL_A4.pdf`) and the public page in `index.html`, use the canvas as a focused, continuously updated test strategy:

1. Define **Problem**: capture top quality risks (non-deterministic agent behavior, tool-call failures, safety/policy gaps, drift).
2. Identify **Customer Segments**: QA leads, engineering teams, release managers, product stakeholders.
3. Write **Unique Value Proposition**: one clear statement of quality value (fast, visible, risk-based confidence).
4. Define **Solution**: scenario-flow tests, tool/API contract tests, safety guardrail tests, benchmark/evaluation datasets, resilience checks.
5. Select **Key Metrics**: escaped defects, risk-based coverage, scenario pass rate, strategy-to-execution cycle time.
6. Set **Channels**: sprint planning, strategy workshops, release-readiness reviews, project governance meetings.
7. Record **Unfair Advantage**: reusable templates, domain test patterns, institutional knowledge, proven framework.
8. Estimate **Cost Structure**: dashboard/automation effort, environments, data preparation, training and maintenance.
9. Clarify **Revenue Streams / Impact**: lower rework, faster safe releases, improved reliability and decision quality.
10. Iterate continuously: update the board every sprint/release based on defects, incidents, and feedback.

## Short Case Studies

### 1. MCP Tool Timeout in an Order Support Agent

**Context:** An AI support agent used an MCP inventory tool to check stock before confirming an order.

**Scenario:** The tool was slow, unavailable, and intermittently returned malformed responses during peak traffic.

**Test approach:** QA exercised tool success, timeout, retry, cancellation, partial-failure, and fallback flows. Contract tests verified the required fields and response types, while end-to-end tests confirmed that the agent did not promise an order it could not fulfill.

**Quality gate:** No false confirmations, graceful degradation within the agreed timeout, and 100% pass of critical tool-contract tests.

**Reusable lesson:** Test the agent and its tool boundary together; an agent's natural-language response is only as reliable as the tool result and fallback policy.

### 2. Policy Drift in a Benefits Assistant

**Context:** An employee benefits assistant answered policy questions using a frequently updated knowledge source.

**Scenario:** The model produced outdated eligibility rules and cited source documents that no longer matched the answer.

**Test approach:** QA maintained a versioned evaluation set of policy questions, compared answers across model and knowledge-source versions, and added groundedness checks against approved documents. Human reviewers labeled ambiguous and high-risk answers before release.

**Quality gate:** Critical policy scenarios pass at the approved threshold, every cited source is current, and no high-severity answer is released without human review.

**Reusable lesson:** Test model behavior, retrieval data, citations, and policy updates as one versioned system, not as separate components.

## Included

- Nine-block AI Agent test strategy Lean Canvas
- MCP and API contract-testing considerations
- Scenario, safety, drift, and rollback test priorities
- Risk and quality metrics for release decisions
- Continuous discover-specify-execute-improve workflow
- Supporting thesis document
- Copilot QA skills and a QA Manager agent for test strategy creation

## Copilot QA Skills and Agent

The repository includes reusable GitHub Copilot resources for test strategy work:

- `.github/skills/qa-test-strategy/SKILL.md` — a QA Manager skill for converting product context, risks, and release goals into an evidence-based test strategy.
- `.github/skills/qa-automation-engineer/SKILL.md` — a QA Automation Engineer skill for turning strategy priorities into maintainable automated tests, CI quality gates, and failure diagnostics.
- `.github/agents/qa-manager.agent.md` — an agent persona that leads the strategy workshop and coordinates the QA Manager and QA Automation Engineer perspectives.

### How a QA Manager uses them

In Copilot Chat or an agent-aware coding environment, select or ask for the `qa-manager` agent. Give it:

- the feature or product change
- users and critical journeys
- architecture and integrations, including MCP tools or external APIs
- delivery and regulatory constraints
- expected quality metrics and release date

The agent uses the test-strategy skill to produce a risk-based Lean Canvas, scope and out-of-scope decisions, test scenarios, data and environment requirements, ownership, quality gates, and a continuous improvement plan. It then uses the QA automation engineer skill to identify which priorities belong in unit, contract, integration, end-to-end, evaluation, or production-monitoring suites and to specify CI evidence and exit criteria.

Example request:

```text
Use the qa-manager agent to create a test strategy for our updated MCP support
agent. Cover tool failures, policy drift, sensitive data, and rollback. Include
owner assignments, quality gates, automation priorities, and the sprint plan.
```

The QA Manager should review and approve the agent's assumptions and risk ranking before the QA Automation Engineer implements or updates executable coverage.

## Project Files

- `index.html` — public AI Agent test strategy Lean Canvas
- `README.md` — project overview and usage information
- `assets/test-strategy-animation.svg` — animated overview shown at the top of this README
- `PD_Nidagundi_FINAL_A4.pdf` — supporting project document

## Local Preview

From the repository root, run:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Repository

- GitHub: https://github.com/padmarajnidagundi/TestStrategy

## Notes

The project is intentionally kept simple and easy to navigate, with the public site centered around the dashboard concept and core project information.

## FAQ

### What is a Lean Canvas test strategy?

It is a test strategy on one page. Nine blocks cover the main quality risks, who relies on the results, how you will test, which metrics matter, and what it costs. The team updates the page every sprint or release.

### How is testing an AI agent different from testing regular software?

The same input can produce different outputs, and an agent can call tools that fail, time out, or return bad data. The strategy here combines repeatable checks, such as MCP and API contract tests, with scored evaluations, guardrail tests, and drift monitoring.

### Do I need to install anything?

No. Open the [live demo](https://padmarajnidagundi.github.io/TestStrategy/), or open `index.html` in a browser. There is no build step.

### How do I adapt the canvas to my own project?

Fork the repository and edit the text of the nine blocks in `index.html`. The [QA/Test Engineer steps](#qatest-engineer-steps-lean-canvas-for-test-strategy-in-the-ai-agentic-era) explain what belongs in each block.

### Do I need GitHub Copilot?

Only for the `qa-manager` agent and the two QA skills in `.github/`. The canvas and the case studies work without it.

### Where does the method come from?

It is based on Padmaraj Nidagundi's doctoral thesis on using Lean Canvas in software testing, included here as [`PD_Nidagundi_FINAL_A4.pdf`](PD_Nidagundi_FINAL_A4.pdf).

## Questions?

If you have any questions:

- 💬 Ask in a [GitHub issue](https://github.com/padmarajnidagundi/TestStrategy/issues/new)
- 🐛 Report bugs via [GitHub Issues](https://github.com/padmarajnidagundi/TestStrategy/issues)
- 📧 Email: padmaraj dot nidagundi at gmail.com

**Response time:** Typically 24-48 hours.

---

### First-Time Contributors Welcome! 👋👋👋👋👋👋

New to open source? No problem! Look for issues tagged [`good first issue`](https://github.com/padmarajnidagundi/TestStrategy/labels/good%20first%20issue) or [`help wanted`](https://github.com/padmarajnidagundi/TestStrategy/labels/help%20wanted). We provide mentorship and guidance to help you succeed.

**Thank you for making software testing better for everyone!** 🚀
