---
name: session-instruction-updates
description: "Use when asked to update skills or instruction files from a session's experience, user feedback, and corrections."
argument-hint: "Optional scope, target files, or corrections to incorporate"
---

# Update Skills and Instructions from a Session

Use this workflow when the user asks to improve existing skills or instructions based on a session. Make focused updates rather than recording the session as a transcript.

## 1. Gather evidence

- Inspect the available session history and relevant checkpoints, including the latest user requests, corrections, rejected changes, and any user-undone edits.
- Identify the skills actually invoked and the instruction files actually applicable to the work. Read their current contents and inspect the worktree before editing; preserve staged, unstaged, and unrelated changes.
- Distinguish explicit user decisions from assistant assumptions, proposed plans, and test results. Later corrections supersede earlier decisions. If history is incomplete, do not infer missing decisions.

## 2. Select durable improvements

- Extract actionable, generalizable guidance supported by the session. Prefer recurring corrections or a clear explicit preference; keep one-off implementation decisions and accepted edge cases scoped to their original task unless the user generalizes them.
- Distinguish simplification from loss of coverage: retain tests of distinct public contracts, important failure paths, and generated outputs. Do not remove tests solely because their setup or dependency calls look similar; respect user-restored tests.
- Preserve the user's chosen scope and complexity. Do not turn optional recommendations, skipped work, or superseded requirements into mandatory future work.
- Compare each candidate with existing guidance. Update the most relevant existing skill or instruction, avoiding duplication, contradictions, and new rules without evidence. If nothing needs changing, say so.
- Never copy secrets, sensitive data, private session details, or unnecessary paths into persistent guidance.

## 3. Apply changes

- Honor any scope or target specified by the user. Otherwise, update relevant workspace files only; ask before modifying user-level or other shared instructions.
- Keep each change concise and actionable, following the target file's conventions and applicable instruction hierarchy. Do not edit unrelated skills, instructions, code, tests, or session artifacts.
- When a correction's intended general scope or a conflict with existing guidance is material and unclear, ask the user instead of inventing a rule.

## 4. Verify and report

- Review the complete diff for accuracy, consistency, scope, and preservation of existing changes. Check skill frontmatter and invocation descriptions when changed, and run any applicable documentation checks.
- Summarize the files updated and the guidance added or changed. Call out unresolved ambiguities, unavailable session evidence, and any requested updates not made.
