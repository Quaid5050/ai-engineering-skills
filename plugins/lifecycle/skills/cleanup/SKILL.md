---
name: cleanup
description: "Tidy up after a pull request is merged or abandoned — confirm its state, close or update the issue and the epic checklist, delete the local and remote branch, remove the worktree from another checkout, stop local services, emulators and dev servers started for the work, and delete the build caches and test leftovers it kept outside the worktree, without touching other projects' containers or a shared stash. Use when a PR is merged or a branch is dead. Trigger on /cleanup, 'clean up', 'PR is merged, tidy up', 'remove the worktree', 'delete the branch', 'stop the services', 'clear the cache', 'free disk space'."
argument-hint: "[PR or branch]"
license: MIT
metadata:
  version: "2.2.0"
---

# Cleanup

Tidy up after the work on `$ARGUMENTS` (a PR or branch; default the current branch).

## 0. Read the project

Reuse the current task context and risk tier from `work-context` (foundation plugin); refresh only changed or missing facts. Load only relevant references. Task authorization and `safe-agent-execution` apply before tool actions.

From `AGENTS.md`: the tracker and its CLI, where worktrees live, how local services are started and stopped (the project's compose file or scripts), and whether the remote deletes merged branches automatically.

## 1. Confirm the state

```bash
gh pr view <PR|branch> --json number,state,mergedAt,headRefName,closingIssuesReferences
```

- **Merged** → continue.
- **Open** → stop; nothing to clean yet.
- **Closed without merge** → ask whether the work is abandoned before deleting anything: unmerged commits are lost with the branch.

**Gate:** the PR is merged, or the user confirmed the work is abandoned.

## 2. Issues

These change the shared board, so ask once for the batch:

- The issue closes automatically when the PR said `Closes #<issue>`; otherwise close it with a comment naming the PR.
- Remove workflow labels (in-progress).
- A sub-issue → check the epic's remaining sub-issues; when all are closed, tell the user the epic can close and the spec can be marked shipped.

## 3. Local git

Stop the work's services first (step 4): their configuration may live in the worktree.

```bash
git fetch --prune origin
git worktree list
```

- You cannot delete the branch checked out in the current worktree: leave it first (`git switch --detach origin/main`).
- `git branch -d <branch>` (refuses unmerged work). A squash-merged branch looks unmerged: confirm the PR is merged, then `-D` only with the user's OK.
- Worktrees get reused. Remove one only if it still holds this work's branch and no session is working there.
- Remove a worktree **from another checkout**: `git -C <main checkout> worktree remove <path>` — it refuses when there are uncommitted changes; then ask.
- Remote branch: delete it only if the host did not (`git push origin --delete <branch>`), with the user's OK.
- **Never use `git stash`** in a repository shared by several worktrees or sessions: the stash is shared. Commit or discard instead, with the user's OK.

## 4. Local services

Stop what was started **for this work** and is no longer needed; ask first if unsure who started it:

- The project's local services (stop without deleting data volumes; deleting volumes only on request, except those of a throwaway test stack).
- Emulators/simulators started for the work, dev servers, background test runners from this session.
- **Never touch other projects' containers, services or volumes** on the same machine.

## 5. Caches and leftovers

Removing a worktree does not remove what its builds and tests kept elsewhere on the machine. Do this after step 3, and note the free disk space before and after.

1. **List** what the finished work left: build caches stored outside the checkout, containers of dead test runs, idle build daemons, device or simulator copies made by tests, temp files. Where each tool keeps them: [references/build-caches.md](references/build-caches.md).
2. **Prove the owner of each item**: the path recorded in the cache, the container's project label, the process's working directory. A cache belongs to finished work when its recorded checkout was one of this repository's worktrees and no longer exists. A check that fails with an error proves nothing: treat the item as in use.
3. **Print the list, read it, then delete only those items.** Stop a process by its id, and only when it is idle.
4. **Keep shared package caches.** Every checkout uses them and the next build has to download them again. Clear them only when disk space is short and nothing is building.

**Gate:** every item to delete is tied to this project and to finished work. Shared leftovers that rebuild themselves (test device copies, idle build daemons) may go only when nothing on the machine is using them. If the owner is unclear, leave it and report it.

## Rules

- Nothing is deleted that is not merged without the user's OK.
- Never delete a cache, container or process that a running session or another project uses. No machine-wide prune, and no stopping processes by name pattern.
- Never delete the user's own files.
- Never force-delete, prune volumes or reset branches others may use.

## Composition

| From | This skill | To |
|---|---|---|
| `merge` | A tidy machine and board | `start-issue` for the next issue |

## Report

What was closed, deleted and stopped, the disk space before and after, and anything left on purpose.
