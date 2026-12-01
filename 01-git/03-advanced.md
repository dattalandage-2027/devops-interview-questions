# Advanced Git Interview Questions

## 1. What is reflog?

**Short answer:** Reflog is Git's local “where was I before?” record. It remembers
where `HEAD` and your branches recently pointed, even after a reset or rebase.

```bash
git reflog
git switch -c recovery/order-api <commit-id>
```

**Example:** You reset your branch and an important commit disappears from the
normal log. Find its ID in reflog and immediately create a recovery branch.

> Reflog is local. It is not a team backup and old entries eventually expire.

## 2. Why use `--force-with-lease` instead of `--force`?

**Short answer:** Both rewrite the remote branch, but `--force-with-lease` stops if
someone else pushed work you have not seen.

```bash
git fetch origin
git push --force-with-lease
```

**Example:** You rebase your own PR branch. Meanwhile, a teammate pushes a fix to
it. A normal force-push could erase that fix; `--force-with-lease` refuses instead.

It is safer, not harmless. Use it only when rewriting the branch is agreed upon.

## 3. What is interactive rebase?

**Short answer:** Interactive rebase lets you clean your local commit history. You
can reorder, edit, combine, or remove commits.

```bash
git rebase -i HEAD~3
```

**Example:** Your branch contains “add form,” “fix typo,” and “really fix typo.”
Before sharing it, combine them into one clear reservation-form commit.

Do this before others start using those commits because rebase changes commit IDs.

## 4. How do you protect the main branch?

I would prevent direct pushes and require:

- a pull request;
- at least one approval;
- passing tests and security checks;
- resolved review comments;
- no force-push or deletion.

**Example:** The food backend can enter `main` only after its test job passes and a
reviewer approves the pull request. This turns quality rules into automatic gates.

## 5. How do commits connect to releases?

**Short answer:** Every release should point back to one exact commit. That makes
the deployed source easy to trace and rebuild.

```text
commit a1b2c3d -> CI build -> image digest -> release v1.4.0
```

**Example:** When production reports a bug in `v1.4.0`, the tag and build record
show exactly which source commit and container image are running.
