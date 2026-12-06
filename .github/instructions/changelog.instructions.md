---
description: "Use when creating or editing CHANGELOG.md files or recording user-facing changes. Covers Unreleased entries, Keep a Changelog sections, and release versioning."
name: "Changelog Guidelines"
applyTo: "**/CHANGELOG.md"
---
# Changelog Guidelines

- Follow the existing changelog format and Keep a Changelog conventions. Preserve historical release entries and wording unless correcting an error or the current branch's release policy places notes in a versioned section.
- Determine release placement from the current Git branch. On `release/<version>` or `hotfix/<version>` branches, use the matching version section; on other branches, use `## [Unreleased]`.
- Use concise bullets that describe user impact, not implementation details.
- Name affected commands, functions, workflows, documentation, or other components when known, and summarize what changed; avoid generic entries that identify only a broad subsystem.
- On a `release/<version>` or `hotfix/<version>` branch, use the exact version from the branch. If the section is missing, create it in the repository format; ask rather than guessing if a required release date is unknown.
- Group entries under relevant `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, or `Security` headings. Add only headings that have entries; do not add empty categories or placeholder entries.
- Keep `## [Unreleased]` at the top, followed by released versions in descending order.
- Preserve existing version headings and dates. A release/hotfix branch authorizes creating its matching changelog section if missing, but not changing project version metadata or taking other release actions. Keep an `Unreleased` section at the top.
- Add an entry only for a meaningful user-facing change. Do not log routine maintenance, internal-only changes, or documentation edits that do not affect users.
- Omit obscure edge cases unless their impact is meaningful to users.
