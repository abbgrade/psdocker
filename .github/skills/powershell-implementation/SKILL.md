---
name: powershell-implementation
description: "Use when implementing new PowerShell requirements or an approved implementation increment."
---

# PowerShell Implementation

Implement the requested requirement or approved plan, following applicable project instructions.

1. Map the requested behavior to the existing commands and dependent call sites. Identify the intended contract changes and preserve behavior outside the requested scope.
2. Resolve material ambiguities with the user rather than inventing requirements. Apply the user's latest corrections to the plan; do not reinstate rejected changes.
3. For a staged plan, implement only the requested increment and keep it independently usable. Keep dependent creation, connection, and cleanup paths consistent when the increment changes them.
4. Make the smallest cohesive change across implementation, directly related tests, and documentation. Reuse existing project functionality. Use common provider handling where behavior is the same; let provider results and errors pass through unless the contract requires distinct handling.
5. Validate the increment with the relevant existing tests and focused cases for changed behavior. Report results, unrun checks, and any remaining limitations.
