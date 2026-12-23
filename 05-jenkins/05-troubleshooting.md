# Jenkins Troubleshooting Interview Questions

## 1. A build stays in the queue. What do you check?

1. Read the queue message shown by Jenkins.
2. Confirm an online agent has the requested label.
3. Check that the agent has a free executor.
4. Check job concurrency restrictions and locked resources.
5. Check whether all agents are busy or temporarily offline.
6. Review controller and agent health if scheduling still fails.

Do not restart Jenkins before reading the queue reason.

## 2. An agent is offline. How do you troubleshoot it?

Check network connectivity, DNS, agent logs, Java compatibility, available disk,
and the configured launch method. If it connects through SSH, verify its credential,
host key, user, and remote root directory permissions. The remote root is the agent
directory where Jenkins stores workspaces and agent files; it is not the repository
directory.

## 3. GitHub webhook returns HTTP 403. What can cause it?

Common causes include:

- GitHub sends the request to `/` instead of `/github-webhook/`.
- A reverse proxy or tunnel changes or blocks the request.
- Jenkins security rejects the endpoint or method.
- The public URL reaches a different service.
- The required GitHub integration/plugin is not configured.

Check the GitHub delivery response and Jenkins access log. Do not disable CSRF
protection globally as a quick fix.

## 4. Manual build works, but webhook build fails. Why?

First confirm whether the webhook successfully triggered the correct job and branch.
Then compare environment variables, parameters, checked-out commit, credentials,
workspace state, and user permissions. A webhook may expose a cleanup failure from
the previous run even though the trigger itself succeeded.

## 5. Jenkins cannot run Docker commands. What do you check?

Check that Docker is installed and running on the agent, the pipeline is scheduled
on the correct labeled agent, and the Jenkins agent user can access the Docker
daemon.

```bash
id
docker version
ls -l /var/run/docker.sock
```

Access to the Docker socket is effectively root-level host access. Grant it only to
trusted agents and trusted pipelines.

## 6. Jenkins reports `Operation not permitted` while cleaning the workspace.

A container probably created root-owned or restricted files in the mounted
workspace.

```bash
ls -lan "$WORKSPACE"
```

Fix the cause by running the container with the agent UID/GID or by writing temporary
files outside the mounted workspace. Changing permissions after every build hides
the ownership problem.

## 7. Jenkins says a credential ID cannot be found. What do you check?

Verify the exact credential ID, credential type, credential scope, folder location,
and whether the job is allowed to see it. The human-readable description is not the
same as the credential ID.

## 8. `waitForQualityGate` never finishes. What do you check?

Confirm that the SonarQube analysis completed and that SonarQube has a webhook to:

```text
https://jenkins.example.com/sonarqube-webhook/
```

Check webhook delivery history, Jenkins reachability from the SonarQube server, and
whether the pipeline has the correct analysis task context. Add a timeout around the
quality gate wait.

## 9. Tests fail but Jenkins shows no test result page. Why?

Console output alone is not a structured Jenkins test report. Configure the test
tool to generate JUnit XML and publish it even when tests fail.

```groovy
post {
    always {
        junit testResults: 'reports/junit.xml', allowEmptyResults: true
    }
}
```

This keeps the pipeline failure and also shows test counts and history.

## 10. A pipeline hangs for a long time. What should you do?

Identify the exact stage and command, inspect the related process or external
service, and add a realistic timeout.

```groovy
timeout(time: 10, unit: 'MINUTES') {
    sh 'npm ci'
}
```

Retry only errors that are temporary, such as a short network interruption.

## 11. Jenkins or Docker disk usage keeps growing. How do you diagnose it?

```bash
df -h
du -sh /var/lib/jenkins/*
docker system df
docker image ls
```

Use Jenkins build retention for old build history and a separate Docker retention
policy for images and build cache. Confirm which images are in use before deleting
anything.

## 12. A pipeline works on one agent but fails on another. Why?

Compare labels, operating system, CPU architecture, tool versions, environment
variables, file permissions, network access, credentials, and available disk. Move
tools into versioned container agents where practical so the execution environment
is consistent.
