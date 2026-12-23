# Intermediate Jenkins Interview Questions

## 1. What is the difference between Declarative and Scripted Pipeline?

Declarative Pipeline has a structured syntax using blocks such as `pipeline`,
`agent`, `stages`, and `post`. It is easier to read, validate, and maintain.

Scripted Pipeline uses Groovy code and provides more flexibility, but complex
pipelines can become harder to understand.

Use Declarative Pipeline for most projects. Add small `script` blocks only where
normal Declarative syntax is insufficient.

## 2. How does a GitHub webhook trigger Jenkins?

1. A developer pushes code to GitHub.
2. GitHub sends an HTTP POST request to the Jenkins webhook URL.
3. Jenkins checks which configured job matches that repository and event.
4. Jenkins places the job in its build queue.
5. A matching agent executes the Jenkinsfile.

Typical endpoint:

```text
https://jenkins.example.com/github-webhook/
```

The Jenkins job must enable the GitHub hook trigger, and GitHub must be able to
reach the Jenkins URL.

## 3. How should credentials be used in a pipeline?

Store secrets in **Manage Jenkins -> Credentials**, give each credential a clear
ID, and use that ID in the Jenkinsfile.

```groovy
withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
    sh '''
        sonar-scanner -Dsonar.token="$SONAR_TOKEN"
    '''
}
```

Do not hard-code tokens in Git. Single-quoted Groovy shell blocks also avoid
Groovy expanding the secret before the shell runs.

## 4. Which credential types are commonly used?

| Credential type | Example use |
|---|---|
| Username and password | Private registry login |
| Secret text | API or SonarQube token |
| SSH username with private key | Private Git or server access |
| Secret file | Service account or configuration file |
| Certificate | Client certificate authentication |

Grant a job only the credentials it actually requires.

## 5. What are agent labels?

A label describes an agent capability, such as `docker`, `linux`, or `java-21`.
The pipeline requests the required capability:

```groovy
agent { label 'docker' }
```

Jenkins then schedules the pipeline on an online agent with that label. Labels
prevent a Docker build from running on a machine without Docker.

## 6. Why use a Docker agent in Jenkins?

A Docker agent supplies a predictable tool version without permanently installing
that tool on every agent.

```groovy
agent {
    docker {
        image 'oven/bun:1.2.23'
        reuseNode true
    }
}
```

The Bun commands run inside the container. `reuseNode true` keeps the selected
Jenkins node and mounts the existing workspace into the container.

## 7. What is the difference between `stash` and `archiveArtifacts`?

`stash` temporarily transfers files between stages or agents in the same pipeline
run. It is not intended as permanent artifact storage.

`archiveArtifacts` stores selected files with the completed Jenkins build so they
can be downloaded later, subject to build retention.

For large production artifacts, use an artifact or container registry instead of
the Jenkins controller.

## 8. What does the `post` section do?

The `post` section runs actions after stages complete.

```groovy
post {
    success {
        echo 'Pipeline passed'
    }
    failure {
        echo 'Pipeline failed'
    }
    always {
        cleanWs()
    }
}
```

It is useful for notifications, reports, cleanup, and actions that must run even
after a failure.

## 9. How is SonarQube normally integrated with Jenkins?

The pipeline runs SonarScanner using a project key, server URL, and token. Jenkins
then waits for the SonarQube quality gate result.

```text
Scanner uploads analysis -> SonarQube processes it -> Quality Gate returns status
```

The SonarQube webhook must point back to Jenkins for `waitForQualityGate` to finish
without long polling.

## 10. How do you stop overlapping builds of the same job?

Use this Declarative Pipeline option:

```groovy
options {
    disableConcurrentBuilds(abortPrevious: true)
}
```

This is useful when builds share a fixed resource or when only the latest commit
matters. Do not disable concurrency automatically when independent builds can run
safely in parallel.
