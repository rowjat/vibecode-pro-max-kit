---
name: task-finish
description: >
  Full task closure orchestrator. Runs every step required to safely ship a completed task:
  syncs documentation, updates system context, generates and prepends the changelog entry,
  produces a standardized PR description, opens (or outputs) the GitHub PR, and merges the
  branch into dev with cleanup. Use this skill whenever the user says "finish task",
  "task finish", "close task", "wrap up", "ship this", "submit PR", "merge branch",
  "/r-task-finish", or asks to complete / finalize a development task. Also trigger when
  the user completes a task-review and asks what to do next. This skill MUST be used instead
  of manually running doc-sync, pr-generator, or branch operations individually.
---

# Task Finish Orchestrator

End-to-end task closure following the Softograph AI Engineering Git Workflow.
Runs 6 stages in sequence. Each stage must pass before moving to the next.

---

## Pre-Flight

Before starting, gather two things if not already known:

1. **Current branch** → `git branch --show-current`
2. **Project structure** → check for `backend/` + `frontend/` (Multi-Repo) or unified root (Monolith)

If the working directory is dirty (uncommitted changes), **STOP** and prompt:
> "There are uncommitted changes. Please commit or stash them before running task-finish."

---

## Stage 1 — Docs Sync

**Goal**: Align all documentation with the actual code changes in this branch.

```bash
git diff dev..HEAD --stat
git diff dev..HEAD -- database/migrations/ app/Http/Resources/ app/DTOs/ routes/api.php
```

**Actions**:
- If migrations changed → update `docs/architecture/database.md` (tables, columns, relationships).
- If DTOs / API Resources changed → update `docs/api/contracts.md`.
- If a PRD feature is now fully implemented → mark it complete in `docs/prd/PRD.md` or `docs/features/`.
- If no documentation-relevant files changed → note "No doc changes required" and continue.

**Output**: `✅ Docs Sync` or a list of files updated.

---

## Stage 2 — System Context Update

**Goal**: Mark the task as done in `system-context.md`.

**Actions**:
1. Read `system-context.md`.
2. Move the current task from **"In Progress"** to **"Completed"**.
3. Update **"Next Steps"** with the next pending task (from `.ai/playbook/PROGRESS.md` if available).
4. Append a one-line entry to the **"Session History"** section:
   ```
   - [YYYY-MM-DD] Completed: [branch-name] — [one-line summary]
   ```

**Output**: `✅ System Context Updated`

---

## Stage 3 — Changelog

**Goal**: Prepend a human-readable entry to `CHANGELOG.md`.

**Format**:
```markdown
## [YYYY-MM-DD] — [Branch Prefix Upper]: [Feature/Fix Name]

**What Changed**: [1–2 sentence summary of what was built or fixed]
**Files Affected**: [comma-separated list of major files]
**Type**: `feature` | `fix` | `refactor` | `hotfix`
```

**Actions**:
1. Derive the date, prefix, and name from the branch: `prefix/feature-name-TID-YYYY-MM-DD`.
2. Build the entry using `git log dev..HEAD --oneline` as source material.
3. Prepend (not append) the entry to `CHANGELOG.md` in the project root.
   - If `CHANGELOG.md` does not exist, create it with a header and this first entry.

**Output**: `✅ Changelog Updated` — show the entry that was written.

---

## Stage 4 — PR Generate

**Goal**: Produce a standardized, ready-to-use GitHub PR description.

Use the template in [`references/pr-template.md`](references/pr-template.md).

**Data Sources**:
- `git log dev..HEAD --oneline` → commit list
- `git diff dev..HEAD --stat` → files changed
- `system-context.md` → feature context
- `docs/prd/PRD.md` → acceptance criteria (if available)

**Actions**:
1. Fill in the PR template (Title, Summary, Changes, Testing Steps, Checklist).
2. Determine save path:
   - **Multi-Repo (backend)**: `knowledge/backend/source-control-logs/[filename].md`
   - **Multi-Repo (frontend)**: `knowledge/frontend/source-control-logs/[filename].md`
   - **Monolith**: `knowledge/source-control-logs/[filename].md`
3. Filename convention: `[prefix]-[feature-name]-[TID]-[YYYY-MM-DD].md`
4. Save the PR description to that path.
5. Also update `.ai/playbook/PROGRESS.md` — mark the current task `[x]` and add a session note.

**Output**: `✅ PR Description Saved` — print the full PR title and the save path.

---

## Stage 5 — PR Request

**Goal**: Push the branch and open (or output) the GitHub Pull Request.

### Option A — GitHub CLI available (`gh` detected)
```bash
git push origin HEAD
gh pr create \
  --title "[title from Stage 4]" \
  --body-file "[path from Stage 4]" \
  --base dev \
  --draft
```
> Creates a **draft** PR by default. Prompt the user: "Mark as ready for review?" before removing draft status.

### Option B — GitHub CLI not available
```bash
git push origin HEAD
```
Then output a ready-to-paste block:

```
─────────────────────────────────────────────
  📋 PULL REQUEST — READY TO OPEN
  URL: https://github.com/[org]/[repo]/compare/dev...[branch]

  [Full PR description from Stage 4]
─────────────────────────────────────────────
```

**Output**: `✅ PR Pushed` + branch URL or PR link.

---

## Stage 6 — Merge

**Goal**: Merge the task branch into `dev` and clean up.

> ⚠️ Only proceed if the user explicitly confirms: "Ready to merge?" — do not auto-merge.

**Actions**:
1. Checkout `dev`:
   ```bash
   git checkout dev
   git pull origin dev
   ```
2. Merge the task branch (no fast-forward, preserve history):
   ```bash
   git merge --no-ff [branch-name] -m "Merge [branch-name] into dev"
   ```
3. Push `dev`:
   ```bash
   git push origin dev
   ```
4. Delete local task branch:
   ```bash
   git branch -d [branch-name]
   ```
5. Optionally delete remote branch:
   ```bash
   git push origin --delete [branch-name]
   ```
   > Prompt: "Delete remote branch [branch-name]?" before running.

**Conflict Handling**: If merge conflict detected, **STOP** immediately:
> "Merge conflict in [files]. Please resolve manually, then run `git merge --continue`."

**Output**: `✅ Merged & Cleaned Up`

---

## Completion Summary

After all 6 stages pass, print:

```
╔══════════════════════════════════════════════╗
║          ✅  TASK FINISH COMPLETE             ║
╠══════════════════════════════════════════════╣
║  1. Docs Sync          ✅                     ║
║  2. System Context     ✅                     ║
║  3. Changelog          ✅                     ║
║  4. PR Generated       ✅  → [save path]      ║
║  5. PR Pushed          ✅  → [PR URL]         ║
║  6. Merged to dev      ✅                     ║
╠══════════════════════════════════════════════╣
║  Branch: [branch-name]  →  dev               ║
║  Next task: [next task from PROGRESS.md]     ║
╚══════════════════════════════════════════════╝
```

Then suggest: `Run /r-task-init "[next task name]" to start your next task.`

---

## Error Handling

| Condition | Action |
|---|---|
| Uncommitted changes | STOP — prompt to commit or stash |
| `CHANGELOG.md` missing | Create it with header + first entry |
| `gh` CLI not found | Fall back to Option B (paste-ready output) |
| Merge conflict | STOP — output conflicting files, instruct manual resolution |
| `dev` ahead of branch | Warn — suggest rebasing task branch before merge |
| PRD not found | Skip PRD references in PR template, note the gap |

---

## Usage

```
/r-task-finish
```

No arguments required. All data is derived from git state, branch name, and project docs.
