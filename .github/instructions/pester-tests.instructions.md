---
name: Pester Test Structure
description: "Use when creating or updating PowerShell Pester tests, especially *.Tests.ps1 files."
applyTo: "**/*.Tests.ps1"
---

# Pester Test Structure

## Scope and naming

- Use exactly one dedicated test file and one `Describe` block per public function.
- Name the test file and `Describe` block after the unprefixed source function. For example, use `Get-Thing.Tests.ps1` and `Describe Get-Thing` for `function Get-Thing`.
- For modules with `DefaultCommandPrefix` in the `.psd1` manifest, call the prefixed exported command in tests, such as `Get-AdfThing`. Do not add that prefix to the source filename or `Describe` name.
- Never rename a function or file solely because test call sites use the manifest-prefixed command.
- Do not test private or internal functions directly.
- Test observable behavior through public commands. Mock external dependencies without bypassing the behavior under test.
- Add focused cases for changed behavior and its failure paths, including parameter-set choices and caller-controlled errors when relevant.
- Prefer the smallest set of tests covering distinct behavior. Reuse existing coverage and combine equivalent cases; avoid testing the same lifecycle through redundant mock layers or locking in unrelated pre-existing behavior.
- Prioritize realistic or consequential failure cases; do not add tests solely for remote theoretical edge cases unless the contract or safety requires them.
- Avoid refactoring unrelated tests solely for consistency.

## Test organization

- Put tests in appropriate nested `Context` blocks. Do not create empty blocks.
- Use at most one `UnitTests` context per `Describe`; nest meaningfully named contexts within it when different fixtures or mock scopes are needed.
- Use concise comment blocks to explain complex test strategies, fixtures, prerequisites, and cleanup. Do not restate the code.
- Keep test helper functions in a helper subdirectory, one function per file, and load them in the appropriate Pester setup block.
- Within each `Describe` or `Context` block, place all `BeforeAll`, `BeforeEach`, `AfterEach`, and `AfterAll` blocks before that scope's `It` blocks.
- Use the unquoted `Context UnitTests -Tag UnitTest {` form for fast tests that do not depend on external services or Docker.
- Use the unquoted `Context IntegrationTests -Tag IntegrationTest {` form for tests that exercise Docker, external services, or other system-level integrations.
- Nest backend-specific integration tests under `IntegrationTests` and tag each backend context.
- Tag tests requiring user interaction `Interactive`, and document how to exclude them from unattended runs.
- Do not add untagged Pester tests.

## Setup and cleanup

- Evaluate discovery-time skip conditions in `BeforeDiscovery`, and apply shared prerequisite skips to the relevant context.
- Do not use `Import-Module -Force` in test setup or test files.
- Do not pass `-Verbose` in test files or test helpers. Leave verbose output to the user, for example with `Invoke-Pester -Verbose` or `$VerbosePreference`. Helpers and commands under test may emit `Write-Verbose` diagnostics.
- When testing verbose or diagnostic output, mock `Write-Verbose` in the module under test and verify it with `Should -Invoke -ParameterFilter`; do not pass `-Verbose` to trigger it.
- For module-qualified mocks, use `-ModuleName` consistently on `Mock`, `Should -Invoke`, and parameter filters.
- Cover early returns and failure paths in focused cases, including that downstream operations remain uncalled.
- Clean up test resources on success and failure, including resources produced before a pipeline error.

## Test case format

- Give every `It` block a short name that describes the behavior or scenario, such as `'returns filtered users when matching criteria provided'` or `'throws error when required parameter missing'`.
- Follow this order inside every `It` block:

  ```powershell
  # Arrange
  # Act
  # Assert
  ```

- Include a phase heading only when that phase has statements in the `It` block. Omit empty headings. For example, if test data is prepared in `BeforeEach`, do not add an empty `# Arrange` inside `It`.
- Put test data, dependencies, and mocks under `# Arrange`.
- Put the behavior under test under `# Act`.
- Put assertions under `# Assert`.
- Keep each test focused on one behavior and keep the three sections clearly separated.
