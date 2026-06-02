---
name: vc-task-finish
id: vc-task-finish
description: |
  Task Finish Orchestrator — end-to-end task closure workflow that runs docs sync, system
  context update, changelog prepend, PR generation, PR push, and merge cleanup. This skill is
  the canonical trigger point for finishing work and preparing durable artifacts for review and
  release.
triggers:
  - "finish task"
  - "task finish"
  - "close task"
  - "wrap up"
  - "ship this"
  - "submit PR"
  - "merge branch"
  - "/r-task-finish"
usage: |
  Invoke when a task is ready to be closed and merged into dev. The orchestrator runs a
  six-stage safe workflow and will stop for manual confirmation on blocking conditions
  (uncommitted changes, merge conflicts, remote deletion consent, or merge confirmation).
---

This SKILL.md is a lightweight wrapper and registration for the full orchestrator spec.

Full implementation spec and operational guidance live at:

- .claude/skills/task-finish.md

Behavior summary:

- Pre-flight checks: confirms current branch and clean worktree
- Stage 1: Docs Sync (updates docs when migrations, DTOs, or API resources change)
- Stage 2: System Context Update (marks task done in system-context.md)
- Stage 3: Changelog (prepends an entry to CHANGELOG.md)
- Stage 4: PR Generate (creates a standardized PR description and saves it under knowledge/)
- Stage 5: PR Request (pushes branch and opens draft PR when gh is available, otherwise prints the ready-to-open PR block)
- Stage 6: Merge (waits for explicit user confirmation before merging into dev and cleaning up branch)

See .claude/skills/task-finish.md for the full, verbatim orchestrator text and usage notes.
