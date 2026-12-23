# Jenkins Drawback Interview Questions

## 1. What are the main drawbacks of Jenkins?

Jenkins is flexible, but the organization is responsible for operating it. Common
drawbacks are controller maintenance, plugin management, security patching, backups,
agent management, inconsistent pipelines, and UI complexity.

These are manageable engineering costs, not reasons that Jenkins is always a bad
choice.

## 2. Why can Jenkins plugins become a problem?

Plugins can depend on specific Jenkins core or other plugin versions. A careless
upgrade may introduce incompatibility, security risk, or changed behavior.

Use only necessary plugins, review security advisories, test upgrades outside
production, back up before upgrading, and remove unused plugins.

## 3. What maintenance does self-hosted Jenkins require?

The team must maintain:

- Jenkins core and plugins
- Controller and agent operating systems
- Java versions and build tools
- TLS certificates and authentication
- Storage, build retention, and backups
- Monitoring, logs, and disaster recovery

This gives control but creates operational responsibility.

## 4. What Jenkins security risks should you understand?

Pipelines execute repository code, often with network access and credentials. A
Docker socket gives powerful host access. Old plugins and broad administrator rights
also increase risk.

Separate trusted and untrusted workloads, apply least privilege, isolate agents,
restrict credentials, patch regularly, and do not expose Jenkins directly without
proper HTTPS and authentication.

## 5. Why can Jenkins pipelines become difficult to maintain?

Large Jenkinsfiles may contain duplicated Groovy, shell scripts, environment rules,
and deployment logic. Too much UI configuration also makes behavior invisible in
code review.

Keep the Jenkinsfile readable, move substantial shell logic into tested repository
scripts, and use versioned Shared Libraries for genuinely common behavior.

## 6. Is the Jenkins controller a single point of failure?

In a basic installation, yes. If the controller or its storage fails, scheduling and
management stop even if agents are healthy.

Use reliable storage, tested backups, configuration as code where appropriate, and
a documented restoration process. High availability options depend on the Jenkins
distribution and architecture in use.

## 7. What is the drawback of permanent static agents?

Their installed tools and files change over time, so two agents with the same label
may behave differently. Old workspaces also consume disk and can affect later builds.

Containerized tools and ephemeral agents improve consistency, although they require
image maintenance and a system that can create agents dynamically.

## 8. When might a managed CI platform be better than Jenkins?

A managed platform may be better when a team wants tight integration with its Git
provider, does not need Jenkins-specific plugins, and wants to avoid running CI
infrastructure. Jenkins may be better when the team needs strong customization,
on-premises execution, specialized networks, or existing Jenkins expertise.

Choose based on security, integrations, operational capacity, cost, and workload—not
only on tool popularity.
