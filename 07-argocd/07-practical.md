# Argo CD Hands-On Exercises and Interview Points

## Exercise 1. Trace a release

CI pushes `api:abc123` to a registry but the GitOps Deployment still says
`api:old456`. Predict the outcome: Argo CD keeps the desired Git image.
Update the manifest to `api:abc123`, commit it, and then verify sync and
health.

## Exercise 2. Read an Application source

Given this fragment, explain which files Argo CD renders:

```yaml
spec:
  source:
    repoURL: https://github.com/example/platform-gitops.git
    targetRevision: main
    path: environments/production
```

Expected answer: Argo CD reads the `main` branch at
`environments/production`. If that path has `kustomization.yaml`, it renders
the resources listed by Kustomize, including any referenced base.

## Exercise 3. Explain automated sync settings

```yaml
syncPolicy:
  automated:
    enabled: true
    prune: false
    selfHeal: false
```

Expected answer: Git changes can sync automatically. Resources removed
from Git are not automatically pruned, and a live-only edit does not trigger
self-healing. Explain when you might change each flag.

## Exercise 4. Diagnose a failed rollout

An Application is `Synced` and `Degraded`; the Pod shows `ImagePullBackOff`.
Explain how to check the image URI, immutable tag, registry permissions,
and Pod events. State why retrying Sync alone will not fix a missing image.

## Exercise 5. Recover from an incorrect production release

The new image starts but fails requests. Describe how to identify the last
known-good image, revert the GitOps image reference, review and commit the
revert, then confirm Argo CD sync, Pod rollout, and application health.

## Useful checks

```bash
kubectl -n argocd get applications
kubectl -n argocd describe application <app-name>
kubectl -n <app-namespace> get deployments,pods,services,ingresses
kubectl -n <app-namespace> describe pod <pod-name>
kubectl kustomize environments/production
```

Explain what each check can prove and what it cannot prove.
