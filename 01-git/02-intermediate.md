# Intermediate Git Interview Questions

## 1. What is the difference between merge and rebase?

Both bring branches together, but they tell the story differently.

- **Merge** joins two histories and keeps the real branch history.
- **Rebase** moves your commits onto a new starting point, creating new commit IDs.

```text
Before:             After merge:         After rebase:
A---B---C main      A---B---C---M         A---B---C---D'---E'
     \                   \     /
      D---E feature       D---E
```

**Easy rule:** Merge shared branches. Rebase your own unpublished branch when the
team allows it. Never casually rebase a branch other people are using.

**Example:** `main` received a checkout fix while you built the cart feature.
Rebase your private cart branch onto the updated `main`, test it, then open a PR.

## 2. What is the difference between reset, restore, and revert?

| Command | Simple meaning | Best used for |
|---|---|---|
| `restore` | Put file content back | Discarding an unwanted file edit |
| `reset` | Move local history or unstage changes | Fixing work that has not been shared |
| `revert` | Make a new commit that undoes an old one | Safely undoing a shared commit |

**Easy rule:** If the bad commit is already on a shared branch, use `revert`.

**Example:** A broken CORS change reached `main`. Revert it so the undo is visible
to everybody; do not reset shared history.

## 3. When do you use stash?

**Short answer:** Stash temporarily puts unfinished changes aside so you can switch
to another task with a clean working tree.

```bash
git stash push -m "unfinished menu changes"
# fix the urgent issue
git stash pop
```

**Example:** You are halfway through a menu page when checkout breaks in
production. Stash the menu work, make the hotfix, then bring the menu work back.

Do not use stash as long-term storage. Small, meaningful commits are easier to find.

## 4. When do you use cherry-pick?

**Short answer:** Cherry-pick copies one specific commit onto your current branch.

```bash
git switch release/1.3
git cherry-pick <fix-commit-id>
```

**Example:** `main` has a security fix plus several unfinished features. The old
release needs only the security fix, so you cherry-pick that one reviewed commit.

## 5. How do you resolve a merge conflict safely?

Do not blindly choose “ours” or “theirs.” Read both changes and decide what the
final code should do.

1. Run `git status` to find conflicted files.
2. Open each file and combine the correct logic.
3. Remove the conflict markers.
4. Run tests.
5. Stage the resolved files and continue the merge or rebase.

**Example:** Two developers changed database validation in the same function. The
correct answer may need parts of both changes, not just one side.

## 6. What are `HEAD` and detached HEAD?

**Short answer:** `HEAD` tells Git what you currently have checked out. It normally
points to your branch. In detached HEAD mode, it points directly to an old commit.

Detached HEAD is fine for looking around. If you want to keep new work, create a
branch first:

```bash
git switch -c hotfix/v1.3-payment
```

**Example:** You open tag `v1.3.0` to reproduce an old payment bug. Create a hotfix
branch before committing the solution, or the new commit may be hard to find later.
