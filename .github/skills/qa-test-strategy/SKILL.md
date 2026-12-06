---
name: qa-test-strategy
description: Create risk-based test strategies for software and AI agent features. Use for test planning, release readiness, Lean Canvas strategy, quality gates, test scope, ownership, and continuous improvement.
---

# QA Test Strategy

Use this skill when a QA Manager needs to turn product goals and quality risks into a decision-ready test strategy.

## Workflow

1. Establish context.
   - Identify users, critical journeys, release scope, constraints, and success criteria.
   - Identify the system boundary, dependencies, MCP tools, APIs, models, retrieval sources, and environments.
   - Record unknowns as assumptions and do not present them as facts.
2. Build a risk register.
   - Assess each risk by impact and likelihood.
   - Include functional, integration, performance, reliability, security, privacy, safety, fairness, compliance, observability, and AI-specific risks.
   - Prioritize risks that can cause false success, unsafe action, data loss, policy drift, or release rollback.
3. Define strategy.
   - Decide what to verify in unit, contract, integration, end-to-end, exploratory, evaluation, resilience, and production-monitoring layers.
   - Distinguish in-scope, deferred, and out-of-scope items.
   - Specify data, environments, reviewers, entry criteria, exit criteria, and ownership.
4. Set measurable quality gates.
   - Use pass thresholds, defect severity limits, coverage limits only when meaningful, time budgets, and rollback triggers.
   - Separate blocking gates from advisory trends.
5. Plan execution and evidence.
   - Sequence critical risks before broad coverage.
   - Define when QA starts, who reviews results, where evidence is stored, and how defects feed back into strategy.

## AI Agent Considerations

Test determinism and nondeterminism separately. Include prompt and model variations, tool success and malformed/slow/unavailable responses, retries and cancellation, partial failure, retrieval freshness, citations, policy changes, data leakage, hallucination, unsafe actions, guardrail bypass, and rollback.

For MCP-enabled systems, test the agent, tool contract, authorization, timeout behavior, and fallback policy together.

## Required Output

Present the strategy in this order:

1. **Context and assumptions**
2. **Risk register** with impact, likelihood, priority, and rationale
3. **Test scope** with in, deferred, and out-of-scope items
4. **Test approach** by test layer and owner
5. **Scenario matrix** with scenario, risk, data, expected evidence, and exit criteria
6. **Quality gates** with blocking and non-blocking thresholds
7. **Environments and test data**
8. **Schedule, ownership, and dependencies**
9. **Lean Canvas summary** using Problem, Customer Segments, Value Proposition, Solution, Metrics, Channels, Unfair Advantage, Cost Structure, and Impact
10. **Traceability and review decisions**

Mark any missing information and provide a recommended default only when the result remains explicitly labeled as an assumption.
