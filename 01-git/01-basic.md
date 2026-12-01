# Basic Git Interview Questions

Think of Git as a save system for code:

```text
edit -> choose changes -> save them -> share them
       git add          git commit   git push
```

## 1. What is Git, and how is it different from GitHub?

**Short answer:** Git tracks changes on your computer. GitHub stores Git
repositories online so a team can share and review code.

You can use Git without GitHub. GitHub adds pull requests, issues, permissions,
and CI checks.

**Example:** You build a new order API, commit it with Git, push it to GitHub, and
open a pull request for your teammate to review.

## 2. What are the working tree, staging area, and repository?

Imagine packing a delivery order:

- **Working tree:** everything currently on the kitchen counter—your edited files.
- **Staging area:** the items chosen for this order—changes selected by `git add`.
- **Repository:** completed orders in the record—changes saved by `git commit`.

```text
edited files -> git add -> staged changes -> git commit -> saved history
```

**Example:** You changed `app.ts` and `README.md`, but only the API is ready. Add
`app.ts` to staging and commit it. The README change stays on your computer.

## 3. What is a commit?

**Short answer:** A commit is a named save point in the project's history.

It records the selected changes, author, time, and message. A good commit contains
one logical change, which makes review and rollback easier.

```bash
git add src/health.ts
git commit -m "Add health-check endpoint"
```

**Example:** Keep the new `/health` endpoint in its own commit. If it causes a
problem, the team can undo that change without touching other work.

## 4. What is a branch?

**Short answer:** A branch is a separate line of work. It lets you build a feature
without disturbing the stable code.

```text
main:       A---B-------E
                 \     /
feature:          C---D
```

```bash
git switch -c feature/payment-validation
```

**Example:** You develop payment validation on a feature branch while `main`
continues to serve production releases.

## 5. What is the difference between `git fetch` and `git pull`?

**Short answer:** `fetch` downloads information about remote changes but leaves
your files alone. `pull` downloads the changes and immediately adds them to your
current branch.

Use `fetch` when you want to look before changing your branch:

```bash
git fetch origin
git log --oneline HEAD..origin/main
```

**Example:** Before updating a release branch, fetch first and inspect the three
new commits. Pull only after you are happy to combine them with your work.

## 6. What is the difference between a branch and a tag?

**Short answer:** A branch moves forward as new commits are added. A tag normally
stays fixed on one commit.

- Branch: “work continues here”
- Tag: “this exact commit is version 1.4.0”

```bash
git tag -a v1.4.0 -m "Release v1.4.0"
```

**Example:** `main` keeps changing every day, but `v1.4.0` always points to the
exact code used for that release.
