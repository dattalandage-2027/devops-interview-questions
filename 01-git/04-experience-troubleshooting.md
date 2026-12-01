# Git Troubleshooting Scenarios

In a Git emergency, slow down first:

```text
stop -> git status -> save useful commit IDs -> choose the safest recovery
```

## 1. You committed on the wrong branch. What do you do?

First copy the commit ID so it cannot get lost. Then move or copy the change based
on whether it was shared.

- **Not pushed:** create the correct branch at that commit, then repair the old branch.
- **Already pushed:** cherry-pick it to the correct branch and revert it on the wrong one.

**Example:** A database fix reached shared `main` instead of the hotfix branch.
Revert it on `main`, cherry-pick it to the hotfix branch, test, and open a PR.

## 2. A secret was pushed. Is deleting the file enough?

**No.** The secret still exists in older commits and may already have been copied.

1. Revoke or rotate the secret immediately.
2. Check logs for suspicious use.
3. Remove it from the current code.
4. Clean Git history using the team's approved process.
5. Add secret scanning and ignore rules to prevent a repeat.

**Example:** If a database password is committed, treat it as stolen even if the
repository is private.

## 3. Reset or rebase removed a commit. How do you recover it?

Use reflog, find the last good commit ID, and create a branch at it before doing
anything else.

```bash
git reflog
git switch -c recovery/cart 7ab12cd
```

Creating the recovery branch gives the lost commit a safe name again.

## 4. Push is rejected as non-fast-forward. What do you do?

This usually means the remote branch has commits you do not have. Do not solve it
with a blind force-push.

```bash
git fetch origin
git log --oneline --graph --all
```

Inspect the difference, merge or rebase according to team rules, test, then push.

## 5. One production fix is needed on another branch. What do you do?

Cherry-pick the reviewed fix commit onto the target release branch. Resolve any
conflict carefully, run that release's tests, and open a separate PR.

**Example:** Copy only the input-validation security fix from `main` to
`release/1.3`; do not merge unrelated new features into the old release.

## 6. A large binary made the repository huge. What do you do?

Deleting it in a new commit is not enough; the large file remains in old history.
Use an approved history-cleaning tool, coordinate the rewrite with the team, and
store future binaries in Git LFS or an artifact repository.

**Example:** Release ZIP files belong in artifact storage. Git should contain the
source and build instructions, not every generated ZIP.
