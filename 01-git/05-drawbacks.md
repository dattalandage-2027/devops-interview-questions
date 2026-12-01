# Git Drawbacks

Git is excellent for source code, but it is not perfect for everything.

## 1. Large files make Git slow

Git keeps file history, so large binaries can make every clone heavy.

**Example:** Do not store every 200 MB release ZIP in Git. Put releases in an
artifact repository and keep only the source code in Git.

## 2. Rewriting shared history is risky

Commands such as rebase, reset, and force-push can remove teammates' work when
used on shared branches.

**Safer habit:** Protect `main`, use pull requests, and revert shared mistakes.

## 3. Secrets can survive deletion

A password removed today may still be visible in yesterday's commit.

**Safer habit:** Keep secrets in a secret manager, enable scanning, and rotate any
secret that enters Git.

## 4. Long-lived branches create painful conflicts

The longer branches stay apart, the more their files and assumptions differ.

**Safer habit:** Use small branches, integrate often, and keep pull requests focused.

## 5. Git is not a package or image registry

Container images, build packages, backups, and database dumps need storage made
for large generated artifacts.

**Example:** Push the backend image to ECR. Keep its Dockerfile and deployment
configuration in Git so the image can be rebuilt.

## Interview-ready summary

“Git is best for versioned text files such as source code. Its main drawbacks are
large-file performance, risky history rewriting, possible secret leakage, and
merge conflicts on long-lived branches.”
