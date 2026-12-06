---
description: "Use when writing or editing PowerShell functions. Covers function design, validation, and documentation."
applyTo: "**/*.ps1, **/*.psm1"
---
# PowerShell Function Guidelines

## Function design

- Prefer simple, direct functions and existing cmdlets over defensive checks or intermediate variables that are not required by the contract.
- Before adding a command for configuration or management, check whether existing commands or documented manual configuration already meet the requirement; add a new public command only when it provides a needed capability.
- Share genuinely common operations, but keep caller-specific policy in the caller when a generic helper would otherwise need modes or extra parameters solely to reconcile different contracts.
- Handle providers uniformly when their behavior is the same; avoid separate branches solely for diagnostic wording.
- Have a helper return the result its callers need, and call it directly rather than adding a pass-through wrapper. Avoid parameters for values the helper can derive from existing inputs.
- Prefer PowerShell-native syntax and commands over .NET methods when they are shorter or clearer and preserve the required behavior.
- Rely on output guarantees enforced by called commands instead of repeating type or count checks; handle missing output and errors when needed.
- Prefer direct casts and simple truthiness checks when they meet the contract; add stricter validation only when invalid values must be rejected.
- Use parameter validation attributes for explicit input requirements, preferring built-in attributes when sufficient. Do not add domain-specific validation beyond the requested contract.
- Use parameter sets for incompatible parameters; when a function also supports a parameterless invocation, make its default parameter set explicit. Preserve existing call forms, and require an explicit choice before introducing resource creation into a previously non-creating invocation. Use a `switch` on `$PSCmdlet.ParameterSetName` when it clarifies handling of distinct sets.
- When explicit parameters and ambient configuration are alternatives, prefer explicitly supplied parameters unless the contract specifies another order.
- Prefer returning a command pipeline directly when no further processing is needed. Let cmdlets report their own errors; do not add `-ErrorVariable` or catch blocks unless the function needs to handle the failure explicitly.
- Reuse existing connection commands and provider capabilities rather than constructing client objects or duplicating connection logic.
- Do not add defensive status checks for simple commands when success can reasonably be assumed. Do not rely on `$?` to detect all non-terminating errors from functions that also return output.
- Do not add automatic rollback solely because a command creates resources. Preserve existing failure behavior unless the task requires a change; document resources that may remain after resource-creation errors and require manual removal.

## Output and errors

- Document behavior users need to know; omit boilerplate that merely repeats standard common-parameter behavior.
- Avoid specifying `-ErrorAction` or using `throw` in functions. When a function cannot continue after a failure, report it with `Write-Error` without specifying `-ErrorAction`, then `return`. Use terminating errors only when an exceptional case requires them; consider errors that can accompany partial output.
- Do not pass `-ErrorAction $ErrorActionPreference` to a command that already inherits that preference. Verify inheritance across relevant scopes and module boundaries before removing forwarding or relying on it; enforce termination when a contract requires a failure to stop further processing.

## Documentation

- Document every function with comment-based help.
- For PlatyPS-generated help, make the first `.LINK` in every public function's help the hosted command page URL (`https://<project-owner>.github.io/<project>/docs/<ExportedCommandName>.html`). Derive the project URL from repository/module metadata and use the actual exported command name, including any manifest `DefaultCommandPrefix`. PlatyPS uses this first link for the generated `online version` metadata; put Microsoft or other reference links in subsequent `.LINK` entries.
- Document each parameter only at its declaration in the `param` block, using a concise comment immediately above that parameter. Do not repeat parameter descriptions in `.PARAMETER` comment-based-help sections or elsewhere in source.
- Write useful `.SYNOPSIS` and `.DESCRIPTION` sections and at least one runnable `.EXAMPLE` where appropriate. In every `.EXAMPLE`, include any setup or context commands a reader needs to reproduce the example, use the module's exported command name (including any manifest `DefaultCommandPrefix`), and put the primary command on its own line with its explanation on the following line. Include cleanup for resources the example creates when practical, and state external prerequisites such as Docker, network access, or a running service. Show the expected output after the explanation. When practical, run the exact example end-to-end and use captured output rather than inventing values. Replace or redact personal information such as account names, machine-specific paths, and temporary identifiers; identify any redactions. If an example cannot be run, label its output as illustrative rather than captured. For variable or environment-dependent values, indicate which values may vary; when a command has no output, state that explicitly.

## Generated help

- Before editing generated Markdown, inspect the repository's help-generation task and use its narrow documentation-update task (such as `Doc.Update`) rather than a broader build that may clean docs. Review the rendered pages for accurate syntax, parameter descriptions, examples, and valid related links. If PlatyPS does not surface parameter-definition comments, do not duplicate them in `.PARAMETER` help to work around it; investigate a compatible generation approach and report the limitation if none exists.
- Generate or refresh Markdown help with the repository's existing documentation task (prefer its narrow Invoke-Build target) in place. Do not generate help in a temporary directory. Do not hand-copy parameter descriptions into generated pages when that would create a second source of truth.
- Inspect documentation-task output for non-terminating errors even if the task reports success. Compare affected pages with current source help after generation: update tools can retain stale prose. If needed, use a supported command-specific help-generation option in place, preserving unrelated pages and existing edits; report any unresolved errors or generator limitations.
- Search affected generated pages for unresolved `{{ Fill` or `{{ Add` placeholders before finishing. Do not overwrite or reformat unrelated generated pages.
- Avoid `.LINK` entries unless the generated Markdown links have been verified as valid.

## Change management

- After any change to a public function, update the changelog to document the modification.
