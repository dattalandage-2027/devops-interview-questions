# Basic Jenkins Interview Questions

## 1. What is Jenkins?

Jenkins is an open-source automation server. It is commonly used to build, test,
scan, package, and deploy applications after developers push code.

```text
Developer push -> Jenkins pipeline -> Test -> Build -> Scan -> Deploy
```

Jenkins does not replace Git, Docker, or testing tools. It connects these tools
and executes them in the required order.

## 2. What is continuous integration?

Continuous integration, or CI, means developers merge changes frequently and an
automated pipeline checks every change.

For example, after a push to `dev`, Jenkins can check out the code, install exact
dependencies, run unit tests, and build a Docker image. A failed check gives fast
feedback before the code reaches production.

## 3. What is a Jenkins job?

A job is a configured unit of work in Jenkins. Common job types are:

- **Freestyle project:** steps are mainly configured in the Jenkins UI.
- **Pipeline:** steps are defined as pipeline code.
- **Multibranch Pipeline:** Jenkins discovers branches that contain a Jenkinsfile.
- **Folder:** groups related Jenkins jobs.

For application CI, Pipeline or Multibranch Pipeline is normally preferred.

## 4. What is a Jenkinsfile?

A Jenkinsfile is a text file stored with the application source code. It defines
the CI/CD pipeline using Groovy-based Jenkins Pipeline syntax.

```groovy
pipeline {
    agent any

    stages {
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }
}
```

Keeping it in Git gives change history, code review, and the same pipeline after
Jenkins is rebuilt.

## 5. What are stages and steps?

A **stage** is a visible phase such as Checkout, Test, or Docker Build. A **step**
is an action inside that stage.

```groovy
stage('Docker Build') {
    steps {
        sh 'docker build -t food-api:${BUILD_NUMBER} .'
    }
}
```

Here, `Docker Build` is the stage and the shell command is the step.

## 6. What is the Jenkins controller?

The controller manages Jenkins configuration, jobs, credentials, plugins, the
build queue, and agent scheduling. It should coordinate builds, not perform heavy
application builds in a production setup.

## 7. What is a Jenkins agent?

An agent is a machine or container that executes pipeline work assigned by the
controller. An agent needs the tools required by its jobs, such as Git, Docker, or
Java. Docker-based agents can provide a clean tool environment for each build.

## 8. What is an executor?

An executor is one concurrent build slot on a Jenkins node. An agent with two
executors can normally run two tasks at the same time. Too many executors can make
builds slow because the tasks compete for CPU, memory, and disk.

## 9. How can a Jenkins build start?

A build can start through:

- A manual **Build Now** action
- A GitHub webhook after a push
- SCM polling
- A schedule such as a nightly build
- Another Jenkins job
- An API request

For fast GitHub push events, use a webhook instead of frequent polling.

## 10. What is the difference between build and deployment?

A build creates and verifies an artifact. A deployment releases that artifact to
an environment.

```text
Build: source code -> tested Docker image
Deploy: tested Docker image -> development or production environment
```

A CI pipeline may end after creating and scanning the image. Deployment can be a
separate controlled pipeline.
