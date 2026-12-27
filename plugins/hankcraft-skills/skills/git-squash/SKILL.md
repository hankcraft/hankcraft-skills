---
name: git-squash
description: Rewrite a local feature branch into atomic commits. Use when asked to squash, split, or regroup existing commits before review, including branches with OpenSpec tasks.
---

# Squash a feature branch

Preserve the feature tip's exact Git tree. Aim for one atomic commit per independently reviewable outcome.

## Identify the range

1. Use the named local feature branch, defaulting to the current branch. Identify its integration target from the request, PR base, or repository conventions. A feature branch's tracking remote often points to the feature itself. Ask if the target is ambiguous or the selected branch is protected.
2. Record the short branch name as `feature` and resolve `old` with `git rev-parse --verify "refs/heads/$feature^{commit}"`. Use `git merge-base --all "$target" "$old"` to find the fork point, `base`. Start the replacement history there, even if the integration target has advanced. Resolve a missing or ambiguous fork point before rewriting.
3. Stop if `base` and `old` are the same commit. Otherwise inspect `git log --graph --oneline "$base..$old"` and `git diff --stat "$base" "$old"`, then read the patches. Check merge parents for another branch's history before flattening a merge. Clarify any history that must retain its ancestry.

## Group the changes

Plan commits from the net diff (`git diff "$base" "$old"`). Omit reverted edits and keep only the final form of each surviving change. For example, a rename from A through B to C needs only the A-to-C rename. Keep any independent changes made along the way.

Name what each change lets a user or maintainer do. Group its implementation, callers, fixups, tests, fixtures, examples, documentation, and verification records together, even across nonadjacent commits. Split hunks in a shared file when they serve independent outcomes. Order the groups by dependency. Use `<type>(<scope>): <subject>` and include the root cause in bug-fix messages.

## Map OpenSpec tasks when present

Read each change's proposal, specs, and task list alongside the implementation diff.

- Combine new and revised plans in one commit before implementation. Preserve task states inherited from `base` and introduce new tasks unchecked.
- Match tasks by file path and task number. Stage all `[ ]` to `[x]` edits for an outcome with the commit that delivers and verifies it. Leave unfinished tasks open. If a newly checked task lacks supporting work or verification, report the gap and stop without moving the branch.
- Reconstruct intermediate versions of `tasks.md` only when tasks belong to different commits. Check off an integration task and record its results in the commit that supplies the last prerequisite and passes the check.

For example, if tasks 6.1–6.4 cover authorization, issue lookup, worktree reuse, and recovery for one worktree command, check all four in the command's commit. A pre-existing duplicate detection bug in the same file can be fixed independently. Give that fix its own commit with its regression test.

## Check the boundaries

Keep OpenSpec planning separate and honor commit boundaries the user requested. For every other split, name a concrete reason to review, keep, or revert one outcome independently. File names, commit types, original commits, and task numbers alone do not justify a split. Combine related groups without such a reason and repeat the check across the whole plan. Never merge independent outcomes to meet a commit count or reduction target.

Only now compare the plan with the original history. If it already satisfies these rules, leave the branch and commit IDs unchanged.

## Rebuild and verify

1. Inspect the feature worktree for a merge, rebase, or other Git operation in progress. Defer moving its branch until the operation finishes. Create a uniquely named local backup with `git branch "$backup" "$old"` and a detached scratch worktree with `git worktree add --detach "$scratch" "$base"`. Leave the user's index, working files, and untracked files alone.
2. Build each planned commit in the scratch worktree. Restore whole paths from `old` when they belong to one commit. For shared paths, reconstruct only the current commit's hunks. Review `git diff --cached`, run the relevant checks against that snapshot, and commit. Keep later tasks' changes out of the scratch worktree until their turn. If all edits cancel out, the candidate tip is `base` with zero new commits.
3. Record the candidate tip as `new`. Inspect `git log --reverse -p "$base..$new"` for commit boundaries and task ticks. Require identical tree IDs from `git rev-parse "$old^{tree}"` and `git rev-parse "$new^{tree}"`. On any mismatch or failed required check, keep the feature ref at its original tip.
4. After verification, run `git update-ref -m "squash feature commits" "refs/heads/$feature" "$new" "$old"`. The expected old tip protects concurrent commits. If the update fails, stop and inspect the branch. After success, remove the clean scratch worktree and retain the backup.

Report the base, rewritten commits, checks, and backup branch. Rewriting changes commit IDs. Leave remotes alone unless the user explicitly requests a push.
