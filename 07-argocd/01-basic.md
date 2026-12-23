# Basic Argo CD Interview Questions

## 1. What is Argo CD?

Argo CD is a Kubernetes continuous delivery controller. It reads the desired
application configuration from Git, compares it with the live cluster, and can
apply changes to bring the cluster in line with Git.

## 2. What is GitOps?

GitOps keeps the desired deployment state in version-controlled files. Changes
are reviewed and committed to Git; a controller then reconciles the cluster
against that state. Git history shows who changed the deployment and why.

## 3. What is an Argo CD Application?

An `Application` is a Kubernetes custom resource that connects a source
(repository, revision, and path) to a destination cluster and namespace. It
also defines how the resources are synchronized.

## 4. What are desired and live state?

Desired state is the manifests rendered from Git. Live state is what currently
exists in Kubernetes. A difference between them is drift, which Argo CD shows
as `OutOfSync`.

## 5. What is the difference between Sync and Health status?

`Synced` means the live resources match the desired manifests. `Healthy`
means Argo CD's health checks consider those resources operational. An
Application can be `Synced` but `Degraded`, for example when a Deployment
has the expected specification but its Pods cannot start.

## 6. What does a sync operation do?

A sync applies the desired manifests to the destination cluster. It may also
delete resources removed from Git when pruning is enabled. A refresh only
rechecks Git and live state; it does not itself apply changes.

## 7. What is manual versus automated sync?

Manual sync waits for an operator to start the operation. Automated sync
starts when Argo CD detects an eligible `OutOfSync` state. Auto sync does not
build application images.

## 8. Does pushing a new image tag to ECR or Docker Hub deploy it?

No. A normal Argo CD Application follows the image reference in Git. Update
the Deployment or Kustomize image tag in Git to the new immutable tag, then
Argo CD can sync that change.

## 9. Why use an image tag based on a commit SHA?

A SHA tag identifies the exact image produced from a source commit. The
deployment is easier to audit and roll back than one using a mutable `latest`
tag. The registry image and Git manifest should refer to the same build.

## 10. What is the role of the Argo CD UI?

The UI shows applications, resource trees, differences, sync history, and
health. Operators can also start a manual sync or edit an Application if
their Argo CD permissions allow it.
