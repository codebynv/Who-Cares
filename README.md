# Who-Cares

A small personal GitHub sandbox created while learning Git and GitHub.

## Purpose

This repository is used for experimenting with:

- Git basics and repository workflows
- Markdown and README structure
- Small learning experiments

## Author

**Nirav Vala**

> Learning, experimenting, and improving one commit at a time.

## Git practice checklist

Use this sandbox to rehearse Git operations without risking a production project:

- Create a short-lived branch for each experiment.
- Make one focused change and inspect it with `git diff` before committing.
- Use a commit message that describes the change, not just the file name.
- Practice opening and reviewing a pull request before merging.
- Delete temporary branches after confirming the experiment is complete.

Keep credentials, personal tokens, and generated build folders out of this repository.

## Safe experiment reset

For experiments that change Git configuration or repository state, keep a known-good recovery point:

- Check the active branch and working tree with `git status` before starting.
- Save unfinished work before switching branches or resetting files.
- Prefer reverting a specific experimental commit over rewriting shared history.
- Review the staged patch with `git diff --cached` before creating the commit.
- After the experiment, confirm the branch and working tree are in the expected state.

## Small-change review checklist

Before considering an experiment complete:

- Keep one learning objective per change so the diff is easy to understand.
- Compare the working tree before and after the experiment with `git diff`.
- Check that temporary files and editor settings have not been added accidentally.
- Write down the command or steps needed to reproduce the result.
- If the experiment fails, record what was learned without hiding the failed attempt.

## Experiment log template

For each experiment, record the goal, starting branch, commands used, expected result, actual result, and cleanup performed. A short record makes it easier to repeat useful exercises and understand mistakes later.

## Branch recovery practice

Practice recovery on a disposable branch: create a temporary change, inspect the commit history, and use `git revert` to undo the change without rewriting shared history. Compare the resulting history with a reset-based workflow and note when each approach is appropriate.

## Branch recovery practice

Practice recovery on a disposable branch: create a temporary change, inspect the commit history, and use `git revert` to undo the change without rewriting shared history. Compare the resulting history with a reset-based workflow and note when each approach is appropriate.

## Commit message quality

A useful commit message explains the intent of a change. Keep the subject concise, start with an action, and add a short body when the reason or trade-off is not obvious from the diff. Avoid messages such as `update` or `changes` that provide no review context.

## Commit provenance checklist

When documenting a learning change, capture enough context to understand it later:

- Record the repository state and branch before the change.
- Note the exact files intentionally included in the commit.
- Summarize the reason for the change in the commit body when the title is not sufficient.
- Keep generated artifacts separate from source notes unless they are part of the exercise.
- Revisit the commit history after a session to identify repeated mistakes or useful patterns.

## Merge conflict rehearsal

Use a disposable branch to understand how Git handles competing edits:

- Create two branches from the same starting commit.
- Edit the same small section differently on each branch.
- Merge one branch, then inspect the conflict markers in the other merge.
- Resolve the file by preserving the intended meaning rather than choosing a side blindly.
- Run `git diff` and inspect the final file before staging the resolution.
- Complete the merge and review the resulting history to understand the merge commit.

## Rebase safety exercise

Practice rebasing only on a disposable branch:

- Create a feature branch and make two small, separate commits.
- Add a new commit to the base branch to simulate parallel work.
- Rebase the feature branch and inspect how its commit history changes.
- Resolve any conflict deliberately and verify the resulting file contents.
- Use `git log --oneline --graph` to compare the history before and after.
- Avoid rewriting a branch that other contributors are already using.


## Git Reflog Recovery Drill

Practice recovering a commit or branch after an accidental reset or deletion. Record the starting branch, create a disposable change, move the reference, inspect `git reflog`, and restore the intended commit. Verify the recovered history before continuing; use a temporary branch for recovery rather than rewriting shared history.


## Branch Naming and Cleanup

Use short, descriptive branch names that identify the work area, such as `fix/login-validation` or `docs/setup-guide`. Keep branches focused on one change, delete merged local and remote branches after confirming the merge, and avoid reusing a branch name for unrelated work.


## Git Bisect Investigation

Use `git bisect` to locate the commit that introduced a regression. Start from a known-bad revision and a known-good revision, test each suggested midpoint, and mark it good or bad until the range is narrowed. Record the reproducing steps and the first failing commit so the issue can be fixed and regression-tested.


## Cherry-Pick Conflict Recovery

When a cherry-pick conflicts, inspect the conflicted files and understand both versions before editing. Resolve only the intended conflict, run the relevant checks, and continue with `git cherry-pick --continue`. If the change should be abandoned, use `git cherry-pick --abort` and verify the branch is back in its expected state.


## Interactive Rebase Safety

Use interactive rebase to clean up a local feature branch before sharing it. Review the todo list carefully, preserve the intent of each commit when reordering or squashing, and avoid rewriting commits that others may already depend on. If a rebase becomes confusing, use `git rebase --abort` and restart from a known state.


## Tag Creation and Verification

Use annotated tags for releases that need a message and traceable metadata. Before publishing a tag, confirm it points to the intended commit and follows the repository's naming convention. After pushing, verify the remote tag resolves to the same commit so release references remain reliable.


## Detached HEAD Recovery

A detached HEAD means the repository is checked out at a commit rather than a branch. Before switching away, preserve any new work by creating a branch with `git switch -c <branch-name>`. If commits were already created, locate them with `git reflog` and attach them to a branch before they become difficult to find.


## Reflog-Based Branch Recovery

Use `git reflog` to inspect recent movements of `HEAD` when a branch tip or commit seems to have disappeared after a reset, rebase, or branch operation. Identify the correct commit by its message and history, then create a recovery branch with `git branch <recovery-name> <commit>`. Verify the recovered files before continuing; reflog entries are local and can expire.


## Git Worktree Basics

Use `git worktree` when you need to work on two branches at the same time without repeatedly switching the main working directory. Create a worktree with a separate path and branch, confirm which branch is checked out in each directory, and remove the extra worktree after its work is complete. Avoid deleting a worktree directory manually before pruning its Git metadata.


## Bisect Log and Reproduction Notes

When using `git bisect`, keep a short record of each tested revision and whether it is good, bad, or untestable. Save the exact reproduction command and environment assumptions so another developer can confirm the result. If a midpoint cannot be tested, mark it skipped and explain why rather than assigning a guess.


## Release Tag Cleanup

Before deleting an obsolete tag, confirm whether it is referenced by a release, deployment, or downstream automation. Prefer moving or correcting a tag only with team coordination, and communicate any change to published references. Verify both local and remote tag lists after cleanup.


## Worktree Pruning and Maintenance

After removing a linked worktree, run `git worktree prune` if stale metadata remains. Before pruning, inspect `git worktree list` and confirm that no active worktree contains uncommitted changes. Keep worktree paths documented when multiple contributors share a repository so cleanup does not affect another developer's workspace.
