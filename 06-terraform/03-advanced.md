# Advanced Terraform Interview Questions

## 1. How do you safely rename a resource address without replacing it?

Add a `moved` block mapping old and new addresses, then inspect the plan.
This tells Terraform that the same real object has a new address. Example:

```hcl
moved {
  from = aws_instance.this
  to   = aws_instance.ubuntu
}
```

Confirm the plan shows a move, not a destroy and create.

## 2. When would you import a resource?

When an AWS object already exists and you want Terraform to manage it.
Write matching configuration, import or use an `import` block, then review
the plan. Importing only attaches an object to state; it does not guarantee
the configuration matches all of its settings.

## 3. How would you split one large state?

Define clear ownership boundaries and distinct backend keys. Plan each move,
back up/version state, move or import objects deliberately, and verify both
the old and new plans. Never just copy a state file into two projects; both
would believe they own the same resources.

## 4. What is the risk of `-target`?

It plans a partial dependency graph. That can leave the rest of the
configuration out of sync. Use it for exceptional recovery, then run a full
plan and apply if needed. It is not a normal deployment workflow.

## 5. How do you handle secrets in Terraform?

Use a secret manager or CI credential store, restrict state access, and avoid
printing values. A `sensitive` output hides normal CLI display but the value
can still exist in state or plans. Saved plans and backend configuration may
contain sensitive information; do not commit or publish them.

## 6. Why can a saved plan become stale?

If the state changes after planning, Terraform may reject the saved plan.
Re-run `plan` against the current state and review the new result. State
locking and serialized CI jobs reduce this risk, but external AWS changes
can still affect a run.

## 7. How do you structure environments?

Use separate state keys and AWS permissions for dev and production. A
separate root configuration or carefully designed reusable modules can
make environment differences explicit. Terraform workspaces change state
selection but are not a full security boundary.

## 8. How would you protect an automated apply pipeline?

Run format and validation checks, plan the exact commit, review the saved
plan, require an authorized approver, use least-privilege AWS access,
protect Git branches, and serialize applies to one state. Keep logs free of
secrets and set a practical approval timeout.

## 9. What is drift, and should `ignore_changes` always hide it?

Drift is a difference caused by changes outside Terraform. `ignore_changes`
can be suitable when another controller intentionally owns a specific
attribute. It can also hide mistakes, so document ownership and avoid
ignoring whole resources as a quick fix.

## 10. How do provider upgrades differ from Terraform CLI upgrades?

The CLI version interprets configuration and state, while provider versions
implement resource APIs and behavior. Pin and test both deliberately.
Run `terraform init -upgrade` when you intend to update allowed provider
versions, review the new lock file and plan, then promote the change.

