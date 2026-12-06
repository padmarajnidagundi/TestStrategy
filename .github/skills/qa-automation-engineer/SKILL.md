---
name: qa-automation-engineer
description: Implement and improve QA automation from a test strategy. Use for test architecture, executable scenarios, CI pipelines, contracts, agent evaluations, reliable locators, diagnostics, quality gates, and test maintenance.
---

# QA Automation Engineer

Use this skill to translate approved test priorities into executable, maintainable automation.

## Workflow

1. Trace strategy to automation.
   - Map critical risks and scenarios to test layers.
   - Prefer fast feedback: unit and contract checks first, then integration and end-to-end coverage.
   - Reserve full journey tests for workflows with the highest release impact.
2. Inspect existing conventions.
   - Reuse framework, naming, fixtures, data, configuration, reporting, and CI patterns already in the repository.
   - Do not introduce a new tool when the existing stack can express the required check reliably.
3. Automate stable, observable behavior.
   - Assert user-visible outcomes and explicit contracts rather than implementation details.
   - Use deterministic seeds or fixed fixtures where possible and isolate nondeterministic failures.
   - Add retries only for clearly transient infrastructure operations, not as a substitute for diagnosis.
4. Produce actionable evidence.
   - Capture scenario version, environment, model/tool versions, request and response metadata with secrets redacted, traces, logs, screenshots, and relevant diffs.
   - Make failures distinguish assertion, data, environment, dependency, and product defects.
5. Integrate quality gates.
   - Configure CI stages and thresholds for blocking critical scenarios.
   - Publish non-blocking trends for metrics that need observation before promotion to a gate.
   - Add cleanup and rollback-safe test behavior.

## AI Agent Automation

Use versioned evaluation datasets and compare behavior across model, prompt, tool, and knowledge-source versions. Test MCP/API contracts independently, then test end-to-end agent behavior.

For policy and safety checks, define pass criteria explicitly. Include human adjudication for ambiguous or high-severity outcomes and record reviewer decisions. Track groundedness, citation validity, refusal and fallback behavior, tool authorization, malformed responses, timeout, retry, cancellation, and partial failure.

## Implementation Rules

- Keep tests independent, repeatable, and isolated.
- Use stable selectors or public contracts.
- Avoid sleeps; synchronize on observable conditions.
- Keep credentials out of source and redact sensitive values from reports.
- Define test data lifecycle and cleanup.
- Avoid brittle snapshots and overly broad assertions.
- Document why a check exists and which risk it protects.
- Add focused tests only for behavior the change introduces or fixes.

## Handoff

Before implementation, report:

- approved risk or scenario being covered
- test layer and framework
- owner and maintenance expectations
- test data and environment requirements
- CI stage and execution budget
- blocking quality gate
- evidence and failure diagnostics

After implementation, report changed files, scenario coverage, local or CI validation, known gaps, and remaining rollout or monitoring work.
