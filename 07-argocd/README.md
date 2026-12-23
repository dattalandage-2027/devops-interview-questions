# Argo CD Interview Preparation

These questions move from GitOps fundamentals to real deployment incidents.
Use a simple flow when answering:

```text
Code commit -> CI builds and pushes image -> CI updates image tag in Git
            -> Argo CD compares Git with Kubernetes -> sync -> health check
```

Argo CD deploys the image named in Git. Building and pushing an image alone
does not change the desired Kubernetes state.

## Sections

1. [Basic questions](01-basic.md)
2. [Intermediate questions](02-intermediate.md)
3. [Advanced questions](03-advanced.md)
4. [Experience-based questions](04-experience-based.md)
5. [Troubleshooting questions](05-troubleshooting.md)
6. [Drawbacks and trade-offs](06-drawbacks.md)
7. [Hands-on exercises](07-practical.md)

## Reference documentation

- [Argo CD core concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts/)
- [Automated sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Kustomize integration](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/)
- [Private repositories](https://argo-cd.readthedocs.io/en/stable/user-guide/private-repositories/)

Use generic examples in interviews. Describe only work you actually performed.
