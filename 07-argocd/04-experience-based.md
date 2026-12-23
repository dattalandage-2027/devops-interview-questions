# Experience-Based Argo CD Interview Questions

These are sample answers. Describe only work you actually performed.

## 1. Describe an end-to-end deployment you implemented.

**Sample answer:** CI tested the application, built a container image tagged
with the commit SHA, pushed it to a registry, and committed that image tag
to a GitOps repository. Argo CD tracked the production Kustomize overlay and
synced the changed Deployment to Kubernetes. I checked both the image
running in Pods and the Application's Sync and Health status.

## 2. Why did you separate the application and GitOps repositories?

**Sample answer:** Application source changes and deployment promotion had
different review paths. CI could publish an artifact, then update a small
manifest change in GitOps. The deployment repository showed exactly which
image each environment should run.

## 3. Describe a deployment that was Synced but not Healthy.

**Sample answer:** Argo CD applied the desired Deployment, so Sync showed
`Synced`, but the Pods failed readiness checks. I inspected the Deployment,
Pod events, and logs, fixed the runtime configuration, and verified that
the Application became `Healthy`.

## 4. How did you handle a failed image pull?

**Sample answer:** I checked the exact image URI and tag in Git, confirmed
that the registry contained that tag, and inspected Pod events. For a
private registry I also checked the node or workload's pull permission.
After correcting the cause, I verified that a new Pod pulled the intended
image.

## 5. How did you protect production from accidental deletion?

**Sample answer:** I enabled automated sync only after the Git manifests
matched the live resources. I left automatic pruning disabled until the team
had a reviewed deletion process. I checked diffs before enabling any
additional automation such as self-healing.

## 6. Describe a DNS or HTTPS incident during an Argo CD rollout.

**Sample answer:** The Application controller and UI Pods were healthy, but
the UI did not load. I checked DNS resolution, Ingress routing, certificate
readiness, and the upstream protocol. An HTTPS redirect loop can occur if
an Ingress proxies HTTP to a backend that redirects every request to HTTPS.
I corrected the upstream protocol and tested the public URL again.
