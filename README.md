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

## Using This Test Strategy in an AI-Native SDLC

In an AI-native software development lifecycle (SDLC), AI is part of how the software is built and part of what ships. Coding agents write code and tests. The product itself may include models, prompts, retrieval data, and MCP tools. This changes what testing has to cover:

- **Behavior is probabilistic.** The same input can give different outputs, so one passing run proves little. Tests need repeated runs and pass-rate thresholds.
- **Prompts, models, and data are code.** A prompt edit, a model upgrade, or a knowledge-source update can break behavior with no code change. Version them and test them like code.
- **AI-generated code and tests need review.** A coding agent can write a test that passes without checking anything useful. Humans approve both.
- **Testing continues after release.** Model drift, tool changes, and new user behavior appear in production, so monitoring is part of the test strategy.

The Lean Canvas keeps these concerns on one page. Each SDLC phase reads from and updates specific blocks, and each phase ends with a quality gate.

### Where the canvas fits in each phase

| SDLC phase | Canvas blocks used | Testing activities | Quality gate |
| --- | --- | --- | --- |
| 1. Plan and define requirements | Problem, Customer Segments | Rank the top quality risks. Write acceptance criteria as evaluation rubrics. | Every top risk has an owner and a planned test. |
| 2. Design agents, tools, and data | Solution, Unfair Advantage | Threat-model the agent. Define MCP/API tool contracts and permission boundaries. | Each tool has a contract. Each high-risk action needs approval or can be undone. |
| 3. Build with AI coding agents | Solution, Channels | Generate unit and contract tests with human review. Keep prompts and model settings in version control. | AI-generated code and tests are reviewed and pass in CI. |
| 4. Evaluate and test | Key Metrics | Score a versioned gold dataset. Repeat runs to measure variation. Run adversarial, safety, and fault-injection tests. | Critical scenarios meet the agreed pass rate. No high-severity safety failure. |
| 5. Release | Channels, Key Metrics | Hold a release-readiness review with the stored evidence. Roll out in stages and rehearse rollback. | Evidence is signed off. Rollback has been tested. |
| 6. Operate and monitor | Revenue Streams / Impact, Cost Structure | Track drift, incidents, tool errors, and running costs in production. | Alerts have owners. Incidents become new test cases. |

The canvas's continuous loop runs across these phases: **Discover** in phase 1, **Specify** in phase 2, **Generate** in phase 3, **Execute** in phases 4 and 5, and **Improve** in phase 6, which feeds back into phase 1.

### Steps to adopt it in your team

1. **Fill in the canvas at kickoff.** Use the [QA/Test Engineer steps](#qatest-engineer-steps-lean-canvas-for-test-strategy-in-the-ai-agentic-era), or ask the `qa-manager` agent for a first draft and have the QA Manager review it.
2. **Turn each top risk into a test and a gate.** For example, the risk "agent confirms orders it cannot fulfill" becomes a tool-timeout test plus the gate "no false confirmations."
3. **Version everything the AI depends on.** Store prompts, model names and settings, evaluation datasets, and tool schemas next to the code, so a test failure can be traced to the change that caused it.
4. **Add evaluations to CI.** Run deterministic contract tests on every pull request. Run the slower scored evaluations on a schedule and before each release.
5. **Keep a human in the loop.** Review AI-generated tests, label unclear or high-risk evaluation results, and require sign-off for release decisions.
6. **Record evidence.** Save model outputs, scores, and test reports with each build, so release reviews and audits can see why a release was approved.
7. **Monitor in production and feed back.** Watch the Key Metrics after release. Turn every incident or drift signal into a new test case.
8. **Update the canvas every sprint or release.** Re-rank risks, adjust thresholds, and remove tests that no longer protect against anything.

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
- QA skills and a QA Manager agent for test strategy creation, usable with any AI coding assistant

## AI Assistant QA Skills and Agent

The repository includes two QA skills and one agent role for test strategy work. They are plain Markdown, so they work with GitHub Copilot, Claude Code, OpenAI Codex, Cursor, Gemini CLI, Windsurf, Aider, and other AI coding assistants.

| File | What it does |
| --- | --- |
| `.agents/skills/qa-test-strategy/SKILL.md` | QA Manager skill: turns product context, risks, and release goals into an evidence-based test strategy. |
| `.agents/skills/qa-automation-engineer/SKILL.md` | QA Automation Engineer skill: turns strategy priorities into maintainable automated tests, CI quality gates, and failure diagnostics. |
| `.github/agents/qa-manager.agent.md` | Agent role that leads the strategy workshop and coordinates the QA Manager and QA Automation Engineer perspectives. |
| `AGENTS.md` | Shared instructions that tell any AI assistant when to use each file above. |
| `CLAUDE.md`, `GEMINI.md`, `.aider.conf.yml` | One-line pointers that load `AGENTS.md` in Claude Code, Gemini CLI, and Aider. |

The skills follow the open [Agent Skills](https://agentskills.io) format, a folder with a `SKILL.md` file, and live in `.agents/skills/`, the shared folder that most assistants search.

### How to use them with different AI code generators

| AI assistant | What it picks up from this repository | How to start |
| --- | --- | --- |
| **GitHub Copilot** (VS Code, CLI, cloud agent) | Skills in `.agents/skills/` and the `qa-manager` agent in `.github/agents/` | Pick `qa-manager` from the agent list in Copilot Chat, or ask for a test strategy and Copilot loads the matching skill. |
| **Claude Code** | `CLAUDE.md`, which imports `AGENTS.md` | Ask: *"Act as the qa-manager agent and create a test strategy for …"*. `AGENTS.md` tells Claude which files to read. To load the skills as native Claude Code skills, copy the two skill folders into `.claude/skills/`. |
| **OpenAI Codex** (CLI, IDE, cloud) | `AGENTS.md` and the skills in `.agents/skills/` | Ask for a test strategy or test automation plan. Codex loads the matching skill. |
| **Cursor** | `AGENTS.md` and the skills in `.agents/skills/` | Ask in Agent chat. Cursor loads the matching skill. |
| **Gemini CLI** | `GEMINI.md`, which imports `AGENTS.md`, and the skills in `.agents/skills/` | Ask for a test strategy. Run `/memory show` to confirm `AGENTS.md` loaded. |
| **Windsurf, Zed, and other tools that support AGENTS.md** | `AGENTS.md` | Ask for a test strategy. The assistant reads the skill file that `AGENTS.md` names. |
| **Aider** | `AGENTS.md`, through `.aider.conf.yml` | Add the skill you need with `/read .agents/skills/qa-test-strategy/SKILL.md`, then ask your question. |
| **Chat assistants without repository access** (ChatGPT, Claude, Gemini, and others in the browser) | Nothing automatically | Upload or paste `.github/agents/qa-manager.agent.md` and the skill file you need, then ask your question. |

Folder locations change as tools evolve. If an assistant doesn't find a skill, check its documentation for the skill folders it reads.

### Use them in your own project

1. Copy `.agents/skills/` and `.github/agents/qa-manager.agent.md` into your repository, keeping the same paths.
2. Copy the "QA test strategy assistants" section of [`AGENTS.md`](AGENTS.md) into your project's `AGENTS.md`, or create one.
3. For Claude Code or Gemini CLI, add a `CLAUDE.md` or `GEMINI.md` containing the import line from this repository, or add the line to the file you already have.

### How a QA Manager uses them

In your AI assistant, ask for the `qa-manager` agent. Give it:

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
- `AGENTS.md` — shared instructions for AI coding assistants
- `CLAUDE.md`, `GEMINI.md`, `.aider.conf.yml` — pointers that load `AGENTS.md` in Claude Code, Gemini CLI, and Aider
- `.agents/skills/` — QA test strategy and QA automation skills
- `.github/agents/qa-manager.agent.md` — QA Manager agent role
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

### Can I use it if my team builds software with AI coding agents?

Yes. That is the AI-native SDLC case. See [Using This Test Strategy in an AI-Native SDLC](#using-this-test-strategy-in-an-ai-native-sdlc) for where the canvas fits in each phase and the steps to adopt it.

### Which AI assistants can I use?

Any of them. The skills and the `qa-manager` agent are plain Markdown. GitHub Copilot, Claude Code, OpenAI Codex, Cursor, Gemini CLI, Windsurf, and Aider pick them up from this repository, and you can paste them into any chat assistant. See [How to use them with different AI code generators](#how-to-use-them-with-different-ai-code-generators). The canvas and the case studies need no AI assistant at all.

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
