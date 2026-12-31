---
name: git-squash
description: Rewrite a local feature branch into atomic commits. Use when asked to squash, split, or regroup existing commits before review, including branches with OpenSpec tasks.
---

# Squash a feature branch

Group the branch's net changes into specs, implementation, and independent tests, in that order. Preserve the feature tip's exact Git tree.

## Identify the range

1. Use the named local feature branch, defaulting to the current branch. Identify its integration target from the request, PR base, or repository conventions. A feature branch's tracking remote often points to the feature itself. Ask if the target is ambiguous or the selected branch is protected.
2. Record the short branch name as `feature` and resolve `old` with `git rev-parse --verify "refs/heads/$feature^{commit}"`. Use `git merge-base --all "$target" "$old"` to find the fork point, `base`. Start the replacement history there, even if the integration target has advanced. Resolve a missing or ambiguous fork point before rewriting.
3. Stop if `base` and `old` are the same commit. Otherwise inspect `git log --graph --oneline "$base..$old"` and `git diff --stat "$base" "$old"`, then read the patches. Check merge parents for another branch's history before flattening a merge. Clarify any history that must retain its ancestry.

## Group the changes

Plan commits from the net diff (`git diff "$base" "$old"`). Omit reverted edits and keep only the final form of each surviving change. For example, a rename from A through B to C needs only the A-to-C rename. Keep any independent changes made along the way.

By default, make one commit per nonempty group in this order. Classify hunks by purpose, even within one file or across nonadjacent commits.

| Group | What belongs here | Typical commit type |
| --- | --- | --- |
| `spec` | Final proposals, specs, designs, and initial task lists | `docs` |
| `implementation` | Behavior, callers, configuration, fixups, examples, usage docs, and required tests | `feat`, `fix`, `refactor` |
| `testing` | Independently reviewable tests, evaluation data, and acceptance checks with their results | `test` |

Keep a test change with the implementation if deferring it would break imports or existing checks. Keep a fix and its regression test together. For example, update existing test imports in the commit that moves a module. Put new cross-module acceptance tests in `testing` and identify their prerequisites. Keep dedicated fixtures with their tests and shared fixtures with the first commit that needs them.

Use `<type>(<scope>): <subject>` and include the root cause in bug-fix messages.

## Map OpenSpec tasks when present

Read each change's proposal, specs, and task list alongside the implementation diff.

- In `spec`, preserve task states inherited from `base` and introduce new tasks unchecked.
- Match each task by relative file path and full task number. Put each new checkmark and its verification record in the first commit that completes the work and passes the required checks. Leave unfinished tasks open. If a new checkmark lacks supporting work or verification, report the file and task number and stop without moving the branch.
- Reconstruct intermediate versions of `tasks.md` only when its edits span commits. Never add a progress-only commit.

For example, check off 1.1 and record its passing checks in `implementation`. If 1.2 requires the integration test, check it off in `testing` with the passing result. Leave unfinished task 1.3 unchecked.

## Check the boundaries

Honor the user's explicit boundaries first. Within each group, split only for a concrete reason to keep or revert a change independently. Order splits by dependency. File names, commit types, original commits, and task numbers alone do not justify a split.

Give each independent fix and its regression test their own `implementation` commit, even if that takes more than three commits. For example, reverting a new feature must leave an unrelated duplicate detection fix in the same file intact.

Compare the complete plan with the original history. If the contents, order, boundaries, commit messages, and task states already satisfy these rules, leave the branch and commit IDs unchanged. If you cannot verify a required split, report the gap and keep the original history.

## Rebuild and verify

1. Inspect the feature worktree for a merge, rebase, or other Git operation in progress. Defer moving its branch until the operation finishes. Create a uniquely named local backup with `git branch "$backup" "$old"` and a detached scratch worktree with `git worktree add --detach "$scratch" "$base"`. Leave the user's index, working files, and untracked files alone.
2. Build each planned commit in the scratch worktree. Restore whole paths from `old` when they belong to one commit. For shared paths, reconstruct only the current commit's hunks. Review `git diff --cached`, run the relevant checks against that snapshot, and commit. Keep later tasks' changes out of the scratch worktree until their turn. If all edits cancel out, the candidate tip is `base` with zero new commits.
3. Record the candidate tip as `new`. Inspect `git log --reverse -p "$base..$new"` for commit boundaries and task ticks. Require identical tree IDs from `git rev-parse "$old^{tree}"` and `git rev-parse "$new^{tree}"`. On any mismatch or failed required check, report the failure and stop without updating the branch.
4. After verification, run `git update-ref -m "squash feature commits" "refs/heads/$feature" "$new" "$old"`. The expected old tip protects concurrent commits. If the update fails, stop and inspect the branch. After success, remove the clean scratch worktree and retain the backup.

Report the base, rewritten commits, checks, and backup branch. Rewriting changes commit IDs. Leave remotes alone unless the user explicitly requests a push.
