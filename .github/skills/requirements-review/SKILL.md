---
name: requirements-review
description: 'Use when reviewing, critiquing, clarifying, or assessing requirements documents for correctness, completeness, ambiguity, compatibility, safety, and testability.'
argument-hint: 'Optional requirement or design document paths, issue context, and review scope'
---

# Requirements Document Review

Use this workflow for review-only tasks focused on the requirements themselves: requirement documents, acceptance criteria, or proposed requirement changes. For reviewing a design or implementation proposal against existing requirements and agreed clarifications, use the `design-review` skill (`.github/skills/design-review/SKILL.md`) instead. Do not implement code, change the repository, or rewrite the reviewed document unless the user separately requests changes.

## 1. Establish scope

- Read the requirement document named by the user.
- Read supporting documents referenced by the request or explicitly tagged in context.
- Inspect applicable repository instructions, existing behavior, public command contracts, tests, and directly related documentation when those sources are needed to assess the requirement.
- Distinguish the requested requirement from implementation proposals and from unrelated existing behavior.
- If scope is materially ambiguous, ask a focused question before reviewing; otherwise state the narrow scope assumption.

## 2. Assess the requirement, not a preferred implementation

Review for:

- goal and intended users;
- explicit and implicit scope;
- ambiguous, contradictory, or untestable terms;
- missing default behavior;
- error and failure paths;
- precedence and explicit override rules;
- compatibility with existing public contracts;
- security, credentials, authentication, authorization, privacy, and trust boundaries;
- cost, external prerequisites, network access, and destructive operations;
- lifecycle, ownership, rollback, cleanup, and retry behavior;
- observability, return values, confirmation, `-WhatIf`, and error reporting;
- local and unattended/CI execution;
- preservation of unaffected behavior;
- acceptance criteria and focused automated test coverage;
- documentation requirements needed to operate the feature safely.

Do not add requirements merely because an implementation could become more configurable or comprehensive. Separate genuinely missing behavior from optional implementation choices.

## 3. Inspect implementation context only when relevant

For PowerShell features:

- inspect existing signatures, parameter sets, defaults, aliases, pipeline binding, output shapes, module prefix, and exported command names;
- identify whether existing helpers can resolve the behavior;
- inspect relevant Pester tests and public help;
- preserve existing behavior unless a requirement explicitly proposes a change;
- distinguish a compatibility change from a defect fix.

For cloud or other consequential operations:

- verify whether discovery or availability checks can provision or delete resources;
- verify ownership and provenance assumptions;
- identify authentication and subscription or account scoping;
- identify permissions and network prerequisites;
- document costs and manual recovery risks;
- verify that opt-in, backend selection, tracking, and cleanup remain separate where the requirement requires it.

## 4. Classify findings

Use the following classifications:

- **Blocking**: prevents implementation or acceptance from being safe or unambiguously correct.
- **Clarification**: an implementation choice or precedence rule that materially affects API shape, compatibility, security, lifecycle, cost, or behavior.
- **Gap**: missing behavior, documentation, acceptance criterion, or test coverage required by the stated goal.
- **Recommendation**: nonessential improvement that may reduce risk or ambiguity.
- **Strength**: an aspect of the document that is already clear or complete.

Order findings by severity. Mark assumptions explicitly. Do not invent evidence or claim that code behavior has been validated unless it was inspected or tested.

## 5. State decisions and questions

For each unresolved choice that materially affects implementation:

- explain why it matters;
- identify affected commands or workflows;
- present a preferred narrow option when appropriate;
- ask only the question needed to resolve it;
- avoid bundled or leading alternatives.

State nonessential recommendations separately from blocking decisions.

## 6. Produce a forwardable review

By default, provide a concise answer in Markdown suitable for forwarding to a maintainer or author.

Use this structure:

```markdown
# Review: <document name>

## Summary

## Blocking issues

## Clarifications needed

## Gaps

## Recommendations

## Strengths

## Focused acceptance criteria or test additions

## Suggested next decision

```

Include only sections with findings. Keep quoted source text brief. Link existing workspace files when referencing them. Do not rewrite the full requirement document.

If the user asks for a file, create a focused Markdown artifact in the session workspace or a location they specify. Do not place a review artifact in the repository unless the user asks.

## 7. Guardrails

- Be critical of ambiguity and safety, but do not broaden into a general audit.
- Preserve unrelated existing behavior and pre-existing changes.
- Do not substitute implementation preferences for requirements.
- Do not claim provider behavior or test results are verified unless the available evidence establishes it.
- Do not provide a compliant answer if a material ambiguity remains; surface it explicitly.
- Do not silently treat assumptions as decisions.
- Avoid repeating large portions of the source document.
