# Argo CD Drawbacks and Trade-Offs

## 1. What operational work does Argo CD add?

Teams must run and upgrade the controller, secure its UI and credentials,
monitor reconciliation, and manage Git repository structure. For one small
service, a simpler deployment process may require less maintenance.

## 2. Can automated sync deploy a bad change quickly?

Yes. Once an incorrect manifest reaches the tracked branch, auto sync can
apply it. Use reviews, validation, environment promotion, and health checks.
Keep deletion behavior explicit with the `prune` setting.

## 3. What is the risk of automatic pruning?

Removing a resource from Git can remove it from the cluster on the next
sync. A path or Kustomize mistake can therefore delete live resources.
Review diffs and deletion intent before enabling automatic pruning.

## 4. What is the risk of self-healing?

Argo CD can overwrite an emergency live change when it differs from Git.
Record a lasting fix in Git, or use a controlled process to pause or alter
reconciliation while responding to an incident.

## 5. Why can GitOps complicate secrets?

Plaintext secrets do not belong in Git, but workloads still need them at
runtime. An external secrets or encryption system adds dependencies and
access policy that must be monitored and recovered.

## 6. Does Argo CD replace CI, testing, or monitoring?

No. It deploys declared resources and reports Kubernetes health. CI still
builds and tests artifacts; monitoring still detects application failures
that Kubernetes health checks may miss.

## 7. When can reconciliation become confusing?

Manual edits, mutating webhooks, multiple controllers managing one field,
or generated manifests that vary between runs can cause repeated diffs.
Clear ownership and reproducible rendering make incidents easier to debug.
