---
name: powershell-function-design
description: "Use when designing or proposing new or changed PowerShell functions, command signatures, or module APIs."
---

# PowerShell Function Design

Use this workflow for design discussions and proposals involving PowerShell functions or public commands. Focus on the smallest change that satisfies the stated requirements. This skill is for design; implement only when the user asks for implementation.

## 1. Establish context

- Read the applicable repository and user instructions before proposing changes.
- Inspect the relevant functions, callers, module manifest and command exports, and tests. Search for existing commands or patterns that can be reused.
- Identify current behavior and public contracts before suggesting a change, including defaults, parameter sets, pipeline binding, aliases, output shape, and cleanup responsibilities.
- Treat user requirements and existing repository behavior as distinct. Do not infer extra requirements from a possible implementation.

## 2. Minimize the public API

- Prefer extending existing commands and reusing existing helpers over adding new functions or abstractions.
- Before proposing a configuration-management command, consider whether an existing command or documented manual configuration is sufficient for the stated requirement.
- Share common lookup or processing where it simplifies the design, but avoid general-purpose modes added only to combine callers with different policies. Preserve each caller's contract and keep policy-specific validation at the appropriate boundary.
- Add a parameter only when callers need to control something they cannot derive from existing inputs, returned objects, or established defaults, or when a stated requirement explicitly calls for it.
- When callers need a test or discovery command to use the same selection as another command, match the relevant parameters and their semantics.
- Do not duplicate provider-specific settings in a generic command when the provider already has a suitable default.
- Avoid passing metadata separately when the command can obtain it from an existing pipeline object.
- Preserve existing defaults and behavior unless the requested design requires a change. State any intentional compatibility change explicitly.
- Keep separate lifecycle operations separate when their responsibilities differ; for example, do not make resource creation silently create additional resources.
- Preserve established output contracts, including Boolean-only results from `Test-*` functions.
- Do not include unchanged functions in a change proposal unless needed to explain a dependency or call flow.

## 3. Describe each function's delta

Organize the proposal function by function. For each changed function:

- Label whether it is a new function, a signature change, a behavior change, or both. If the signature is unchanged, say so when the behavior changes.
- Show the existing signature when needed to establish the baseline, and show the proposed signature for changed or new commands.
- Explicitly list which parameters are added, removed, retained, or whose requiredness or meaning changes. Do not present a target signature without identifying its delta.
- Describe only the behavior that changes, while recording relevant existing behavior that must be preserved.
- Include a concise **Why** for every proposed signature and behavior change. Tie the reason to a requirement, compatibility need, lifecycle concern, or caller use case. If no concrete reason supports a change, omit it.
- Keep rationale separate from implementation detail. Explain why the capability is needed, not merely how it might be coded.

## 4. Check behavior and lifecycle

For changes that create, connect to, or remove resources, verify the proposal addresses:

- Ownership and provenance: what the function created, what it may remove, and what must remain untouched.
- Failure paths: partial creation, resources that may remain, manual cleanup, and preservation of the original failure. Propose automatic rollback only when required or requested, not by default.
- Connection and other disposable-object ownership: who opens, retains, closes, and disposes each object.
- Cost, authentication, permissions, networking, and other external prerequisites where relevant.
- `-WhatIf`, `-Confirm`, pipeline use, and error reporting where supported by existing commands.
- Safe defaults and explicit opt-in for costly or consequential behavior.

Use returned objects and existing context as the source of truth where possible. Do not add independent ownership flags or duplicate metadata unless the current object shape cannot represent the required distinction.

## 5. Resolve uncertainty and present the proposal

- Ask the user when unresolved choices materially affect API shape, compatibility, security, cost, or lifecycle. Otherwise state a narrow assumption and proceed.
- Keep the design focused on the requested scope. Do not add adjacent cleanup, configurability, documentation sections, or tests without a direct reason.
- In a design document, use function-by-function sections and include a concise rationale beside every proposed change.
- When a user asks to create or persist a design for this repository, save it under `designs/` by default. Honor a user-specified location; use the session workspace for transient artifacts, not repository design documents.
- Include acceptance criteria or focused tests only for behavior introduced or changed. Do not imply validation has occurred when the proposal is design-only.
- If implementation is requested later, follow the repository's PowerShell refactoring, testing, help-generation, and changelog instructions in addition to this design guidance.

## 6. Order implementation incrementally

For designs involving multiple dependent changes, include a suggested implementation order:

- Establish a baseline with focused tests for current behavior and public contracts.
- Order work by dependency, beginning with internal/provider foundations and proceeding to generic commands and end-to-end integration.
- Split work into small, independently testable stages. State each stage's prerequisite, outcome, and focused validation.
- Keep each stage buildable and working. Preserve existing call shapes and defaults; add opt-in paths alongside existing paths before routing callers to them.
- Implement normal removal and ownership checks before enabling resource-creation paths. Where failure rollback is not required, document that resources may remain after errors and explain manual removal.
- Run focused tests after each stage, retaining regression coverage for unaffected providers. Leave cloud-dependent integration tests opt-in and run them only at the end when authorized and configured.
- Avoid splitting changes where doing so would expose a broken public contract or unsafe partial lifecycle; keep such dependent changes in one cohesive stage.
