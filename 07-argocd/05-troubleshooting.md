# Argo CD Troubleshooting Interview Questions

## 1. Jenkins pushed an image, but Argo CD did nothing. What do you check?

Check whether the GitOps manifest changed and was pushed to the tracked
branch. Verify the Application's repo URL, revision, and path. Argo CD does
not deploy solely because a new tag appeared in the registry.

## 2. The Application is `OutOfSync` and does not deploy. Why?

Check whether sync policy is manual, whether automated sync is enabled,
whether a sync window blocks it, and whether an earlier sync failed for
the same revision. Read the Application conditions and operation history.

## 3. The Application is `Synced` but `Degraded`. What next?

Inspect the unhealthy resource and its events. For a Deployment, check
ReplicaSet and Pod status, logs, readiness probes, image pulls, Secret
references, and resource limits. Sync and runtime health answer different
questions.

## 4. Argo CD cannot read a private repository. What do you check?

Verify repository URL and `.git` suffix when required by the Git host,
credential type and scope, token expiry, TLS/SSH trust, and network access
from the repo-server. Keep the token out of logs and Git.

## 5. A Kustomize application reports a render error. How do you debug it?

Check that `spec.source.path` contains `kustomization.yaml`, every listed
resource path exists, patches match their targets, and the manifests are
valid. Reproduce locally with `kubectl kustomize <overlay-directory>`.

## 6. A Secret exists in Git but a Pod says it is missing. Why?

Check whether the Secret was actually applied in the Pod's namespace, has
the exact referenced name, and contains the expected key. Kubernetes
Secret references are namespaced. Also confirm that a secrets controller
has finished creating any externally managed Secret.

## 7. The new image tag is in Git, but old Pods remain. What do you check?

Compare the rendered Deployment image to the live Deployment and Pod
images. Check whether the changed file is included by Kustomize, whether
sync succeeded, and whether rollout is blocked by readiness, quota, or
scheduling. An immutable tag change should update the Pod template.

## 8. Argo CD keeps showing the same difference after sync. What can cause it?

A mutating webhook, defaulted field, another controller, or an incorrect
manifest may keep changing the live resource. Inspect the exact diff and
resource events before adding an ignore rule.

## 9. The Argo CD UI domain does not load. What do you check?

Check public DNS, load balancer address, Ingress class and host, TLS Secret
in the Ingress namespace, certificate readiness, and the backend Service
port. If the browser reports too many redirects, compare the Ingress
upstream protocol with the Argo CD server's HTTPS behavior.

## 10. A Certificate stays `READY=False`. What do you check?

Describe the Certificate, CertificateRequest, Order, and Challenge. Check
the issuer status, DNS-01 permissions and hosted zone, and whether DNS TXT
records propagate. A TLS Secret for another namespace cannot be referenced
directly by this Ingress.
