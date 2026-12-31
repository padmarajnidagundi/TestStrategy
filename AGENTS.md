# AGENTS.md

Instructions for AI coding assistants working in this repository. Codex, Cursor, GitHub Copilot, Windsurf, and other tools that support AGENTS.md read this file. Claude Code and Gemini CLI read it through `CLAUDE.md` and `GEMINI.md`.

## About this repository

- A static site: `index.html` is the Lean Canvas test strategy for AI agents and MCP-enabled systems. There is no build step and no package manager.
- Preview locally with `python3 -m http.server 8000` and open `http://localhost:8000`.
- `README.md` is the main documentation. Update it when you add, move, or rename files.
- Keep the page dependency-free. Do not add frameworks, build tools, or external scripts.

## QA test strategy assistants

This repository includes two skills and one agent role for test strategy work. They are plain Markdown, so any AI assistant can follow them.

| When the user asks for | Read and follow |
| --- | --- |
| A test strategy, test plan, release-readiness review, quality gates, or a Lean Canvas strategy | `.agents/skills/qa-test-strategy/SKILL.md` |
| Test automation, CI quality gates, contract tests, agent evaluations, or test diagnostics | `.agents/skills/qa-automation-engineer/SKILL.md` |
| The `qa-manager` agent, or a QA Manager who leads the strategy and hands off automation | `.github/agents/qa-manager.agent.md`, which uses both skills |

Rules for all three:

- Read the file before you answer, and return the output sections it lists, in its order.
- Label assumptions as assumptions. Do not present them as facts.
- Use the repository's nine-block Lean Canvas format: Problem, Customer Segments, Unique Value Proposition, Solution, Key Metrics, Channels, Unfair Advantage, Cost Structure, Revenue Streams / Impact.
- A human QA Manager reviews risk ranking and quality gates before automation is implemented.
