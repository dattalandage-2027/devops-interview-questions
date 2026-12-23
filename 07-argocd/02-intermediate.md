# Intermediate Argo CD Interview Questions

## 1. How does an Application identify what to deploy?

`spec.source.repoURL` selects the repository, `targetRevision` selects a
branch, tag, or commit, and `path` selects the manifest directory. The
destination names a cluster API server and namespace. A wrong path can make
the application render no resources or the wrong resources.

## 2. How does Argo CD use Kustomize?

If the selected path contains `kustomization.yaml`, Argo CD renders it with
Kustomize. A `base` can hold common resources and an environment overlay can
select that base and set its own image tags, replicas, or patches. Point the
Application at the overlay directory.

## 3. What do `prune` and `selfHeal` mean?

`prune: true` lets an automated sync delete managed resources removed from
Git. `selfHeal: true` lets Argo CD reapply Git state after a live cluster
change with no new Git commit. Both are separate from enabling automated
sync and should be chosen deliberately.

## 4. How do you connect a private Git repository?

Add repository credentials in Argo CD using HTTPS, SSH, or another supported
method. Give Argo CD read access to the GitOps repository. The CI pipeline
that updates manifests needs separate write access; Argo CD does not need
that write credential to deploy.

## 5. What is an AppProject?

An AppProject groups Applications and can limit their allowed repositories,
destination clusters and namespaces, and resource kinds. It is useful for
separating teams or environments and reducing the effect of a mistaken
Application configuration.

## 6. What is an ApplicationSet?

An ApplicationSet generates multiple Applications from a template and a
generator, such as a list of clusters or repository directories. It avoids
copying nearly identical Application manifests. For a single application,
one Application is often simpler.

## 7. How do CI and Argo CD divide work?

CI tests code, builds an image, pushes it to a registry, and updates a GitOps
manifest with its immutable tag. Argo CD reads that Git commit and deploys
the declared image. CI does not need cluster credentials for this flow.

## 8. Does Argo CD need a Git webhook?

No. Argo CD periodically checks the source repository. A webhook can make
refreshes faster, but it is not required for automated sync. A successful
webhook also does not prove that a sync succeeded; check the Application.

## 9. Where should application secrets live?

Do not commit plaintext passwords or database URLs to Git. Use a secret
manager and a Kubernetes integration such as External Secrets Operator, or
an approved encryption workflow. Argo CD can sync the references and
configuration without exposing plaintext secrets in the repository.
