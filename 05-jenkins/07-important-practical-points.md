# Important Jenkins Practical Points

## 1. Explain the architecture clearly.

```text
Jenkins controller -> schedules and coordinates
Jenkins agent      -> executes pipeline commands
Executor           -> one concurrent work slot on a node
Docker container   -> controlled tool environment used by an agent
```

Do not say that the Docker agent replaces the Jenkins controller.

## 2. Keep the Jenkinsfile in the application repository.

This provides version control, review, rollback, and traceability between application
code and pipeline changes. Keep credentials in Jenkins, not in the Jenkinsfile.

## 3. Use a clear CI stage order.

An effective order for a Node.js application is:

```text
Checkout
-> Install locked dependencies
-> Unit tests
-> Lint and type check
-> SonarQube analysis and quality gate
-> Docker build
-> Trivy image scan
```

Run cheaper checks before expensive image builds so failures return quickly.

## 4. Never store secrets in the Jenkinsfile.

Use Jenkins Credentials or an external secret manager. Refer to the credential by ID
and expose it only for the step that needs it. Do not print environment variables
containing secrets.

## 5. Prefer a webhook over frequent SCM polling.

A webhook sends the push event immediately and avoids repeated Git polling. SCM
polling is useful only when the Git provider cannot reach Jenkins or no webhook
integration is available.

## 6. Understand `reuseNode true`.

With a stage-level Docker agent, `reuseNode true` uses the current Jenkins node and
workspace rather than allocating a different workspace. The commands still run
inside the Docker container.

## 7. Tag images with an immutable identifier.

```bash
docker build -t food-api:"$GIT_COMMIT" .
```

A commit SHA or unique build version shows exactly which source produced the image.
`latest` alone is not enough for reliable promotion or rollback.

## 8. Add pipeline timeouts.

```groovy
options {
    timeout(time: 30, unit: 'MINUTES')
}
```

A timeout prevents a stuck download, test, scanner, or deployment from occupying an
executor indefinitely.

## 9. Build retention and Docker retention are different.

`buildDiscarder` removes old Jenkins build history. It does not remove Docker images
from the agent. Docker images and build cache need a separate, safe retention policy.

## 10. Know the difference between failed and unstable.

**Failed** means a required step did not succeed. **Unstable** means the build
completed but has problems such as test failures or quality warnings, depending on
the pipeline policy. Teams must define which findings block delivery.

## 11. Use a consistent troubleshooting order.

```text
Trigger -> Queue -> Agent -> Checkout -> Command -> External service -> Report
```

Read the first meaningful error and confirm where the command ran. The last error in
the console may only be a consequence of the earlier failure.

## 12. Mention production controls in architecture answers.

A strong production answer includes isolated agents, zero builds on the controller,
HTTPS, role-based access, scoped credentials, backups with restore tests, timeouts,
retention, monitoring, immutable artifacts, and controlled deployment approvals.

## 13. Know useful Jenkins and agent health checks.

```bash
hostname
nproc
free -h
df -h
docker ps
docker system df
```

These commands show where the build is running and whether CPU, memory, disk, or
Docker storage may be causing a problem.

## 14. Give a strong answer to “Why Jenkins?”

**Sample answer:**

We used Jenkins because it supported our self-hosted environment, GitHub webhooks,
Docker-based build tools, credentials, SonarQube, Trivy, and pipeline code in Git.
The tradeoff was that our team had to maintain Jenkins, plugins, agents, security,
storage, and backups.

## 15. Be precise about your own responsibility.

Explain what you personally configured, why you chose it, what failed, how you
diagnosed it, and what result improved. For example:

> I added the GitHub webhook and dev-branch job, moved Bun validation into a Docker
> agent, fixed workspace ownership by matching the agent UID, added SonarQube and
> Trivy gates, and introduced pipeline and image retention controls.

Do not claim production deployment experience if your current pipeline ends after
building and scanning the image.
