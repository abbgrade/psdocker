---
name: design-review
description: 'Use when reviewing a design or implementation proposal against existing requirements, acceptance criteria, and agreed clarifications.'
argument-hint: 'Design document, requirements, and any agreed clarifications'
---

# Requirements-Based Design Review

Review the proposed design against its requirements and relevant existing behavior. This is a review-only workflow: do not implement or rewrite the design unless separately requested.

## 1. Establish the baseline

- Read the design, the identified or tagged requirements, and relevant agreed clarifications. Treat the requirements as the baseline, not the design's summary of them.
- Identify the intended consumer workflow, acceptance criteria, constraints, and explicitly excluded behavior. Distinguish requirements from optional examples and implementation suggestions.
- Inspect existing contracts, implementation, callers, tests, and documentation as needed to verify compatibility and the feasibility of the proposal. Do not claim code behavior or validation that has not been inspected or tested.
- If the requirements or their relationship to the design cannot be determined, ask for the missing context. Surface conflicts between requirements and later clarifications rather than silently choosing one.

## 2. Trace requirements to the design

- Check each substantive requirement and acceptance criterion against the proposed behavior and tests, including the complete consumer workflow and its required output shapes.
- Identify omitted, contradictory, ambiguous, or untestable behavior, and changes that exceed or conflict with the requirements. Do not require an implementation detail merely because another approach is possible.
- Check defaults, explicit overrides and precedence, public API and pipeline compatibility, error reporting, and preservation of unaffected behavior where relevant.
- For resource or connection lifecycles, follow successful and failed setup, use, removal, and partial creation. Check ownership of the exact resources or object references involved, caller-supplied overrides, cleanup, recovery, and whether original and cleanup failures remain observable.
- Where relevant, verify consent, authorization, credentials, cost, external prerequisites, destructive operations, confirmation, and no-side-effect preview behavior against the baseline. Do not impose rollback or tracking if the requirements do not call for them.
- Check that implementation stages do not expose an unsafe or broken intermediate contract, and that focused tests cover the required behavior, compatibility, and consequential failure paths.

## 3. Report actionable findings

- Give a clear verdict: fits, fits with specified clarifications, or does not yet fit. Qualify it when evidence is incomplete.
- Order material findings by severity. For each, cite the affected requirement and design location, explain the concrete consequence, and suggest the smallest correction or decision needed.
- Separate missing requirements, design defects, unresolved requirement ambiguities, and optional recommendations. Do not present preferences as requirements or speculate about unverified behavior.
- Include focused acceptance or test additions only where needed to verify a finding. Mention significant strengths or coverage briefly when useful; avoid repeating the design.
- Produce a concise, forwardable Markdown review with links to relevant files. Do not create a review file unless requested.
