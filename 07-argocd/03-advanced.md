# Advanced Argo CD Interview Questions

## 1. How would you promote one tested image through environments?

Build the image once with an immutable tag or digest. After testing, change
the staging overlay to that reference, review its result, then update the
production overlay to the same reference. Separate Applications can track
the two overlays. Avoid rebuilding a different image for production.

## 2. How do you roll back when automated sync is enabled?

Revert or change the Git manifest to the last known-good image and let Argo
CD sync the new Git revision. A cluster-only rollback can be undone by
reconciliation; a Git revert leaves the desired state and live state aligned.
The exact Argo CD rollback command behavior depends on the auto-sync policy.

## 3. How do sync waves and hooks differ?

Sync waves order groups of resources using the `argocd.argoproj.io/sync-wave`
annotation. Hooks run tasks at lifecycle points such as `PreSync` or
`PostSync`, often as Jobs. Use them for a real dependency, such as a safe
schema migration, and plan what happens if the hook fails.

## 4. How would you avoid granting one team access to every namespace?

Restrict Application destinations and resource kinds with AppProjects,
restrict user actions with Argo CD RBAC, and scope Argo CD's Kubernetes
permissions to the namespaces it needs. Repository access and registry
pull permissions are separate concerns.

## 5. Why might Git show a change but the Application remain Synced?

The commit may change a file outside the Application's source path, a
Kustomize resource may not include the changed file, or rendering may
produce the same Kubernetes manifests. Check repo URL, target revision,
path, rendered manifests, and the compared Git revision.

## 6. How should image updates be automated?

One clear pattern is for CI to push a SHA-tagged image, edit the selected
manifest or Kustomize image value, and push a Git commit. Argo CD then
deploys that commit. Argo CD Image Updater is another tool for registry
driven updates when its policy and write-back method are configured.

## 7. What does Argo CD own in a cluster?

It tracks resources belonging to an Application and compares them with the
rendered source. If a resource is managed by several controllers or edited
manually, ownership and defaulted fields can create repeated diffs. Use
clear ownership and investigate the exact diff before ignoring fields.

## 8. How would you make Argo CD itself recoverable?

Keep its installation version and Application manifests documented in Git,
back up repository credentials and relevant settings securely, and test
restoration. The workloads in Git can be recreated, but losing Git access
or cluster credentials can stop reconciliation.
