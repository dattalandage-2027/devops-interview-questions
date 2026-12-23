# Advanced Jenkins Interview Questions

## 1. What is a good production Jenkins architecture?

Use the controller for orchestration and separate agents for execution.

```text
GitHub -> Jenkins controller -> Linux/Docker/Kubernetes agents
                           -> Artifact and image registries
                           -> SonarQube and security tools
```

Protect Jenkins with HTTPS, authentication, role-based authorization, backups,
restricted network access, and monitored storage. Prefer temporary agents when
the platform supports them.

## 2. Why should builds not run on the controller?

Application build commands can consume controller CPU, memory, and disk. They may
also execute untrusted repository code near Jenkins configuration and credentials.

In production, set the controller's built-in node executors to `0` and run builds
on agents. This improves security, stability, and scalability.

## 3. How do you scale Jenkins?

Add agents with the labels and resources required by the workload. For variable
demand, dynamically create agents with Docker, Kubernetes, or a cloud provider and
remove them after the build.

Before adding agents, check whether the real limit is controller performance,
queue configuration, external services, Docker registry bandwidth, or agent disk.

## 4. What is an ephemeral agent?

An ephemeral agent is created for a build and removed afterward. Each build starts
from a controlled environment, reducing tool drift and cleanup problems.

Benefits include isolation and elastic scaling. Tradeoffs include startup time,
image management, and the need to store artifacts outside the temporary agent.

## 5. What is a Jenkins Shared Library?

A Shared Library stores reusable pipeline code in a separate Git repository.

```groovy
@Library('company-ci@v2') _

nodeServicePipeline()
```

It can standardize testing, scanning, notifications, and deployment across many
projects. Version the library and keep project-specific behavior visible; a large
hidden library can make pipelines difficult to debug.

## 6. How do you secure Jenkins credentials?

- Store them in the Jenkins credential store or an external secret manager.
- Limit credentials by folder, job, environment, and service account.
- Use short-lived credentials where possible.
- Never print secrets or pass them in command-line arguments unnecessarily.
- Prevent untrusted pull-request code from accessing production credentials.
- Rotate secrets and audit their usage.

Jenkins masking reduces accidental log exposure, but it is not a complete security
boundary against malicious pipeline code.

## 7. How do you make a pipeline resilient?

Use timeouts for the full pipeline and long external operations. Use retry only for
temporary failures, not for deterministic test failures.

```groovy
options {
    timeout(time: 30, unit: 'MINUTES')
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '20'))
}
```

Also make deployment steps idempotent, preserve useful reports, and provide clear
failure messages.

## 8. What is build once, promote many?

The pipeline builds one immutable artifact, identifies it by a version or commit
SHA, and promotes the same artifact through environments.

```text
Commit abc123 -> image food-api:abc123 -> dev -> staging -> production
```

Rebuilding separately for production can create a different artifact from the one
that was tested.

## 9. When should stages run in parallel?

Run independent checks in parallel to reduce total pipeline time.

```groovy
stage('Checks') {
    parallel {
        stage('Unit Test') { steps { sh 'npm test' } }
        stage('Lint') { steps { sh 'npm run lint' } }
    }
}
```

Do not parallelize stages that modify the same files, consume the same fixed
environment, or depend on one another.

## 10. What must be backed up for Jenkins disaster recovery?

Back up and test restoration of Jenkins configuration, job configuration,
credentials and their encryption keys, plugin list, user configuration, and any
required build metadata.

Keep Jenkinsfiles and Shared Libraries in Git and application artifacts in proper
registries. A backup is only trustworthy after a restore test succeeds.
