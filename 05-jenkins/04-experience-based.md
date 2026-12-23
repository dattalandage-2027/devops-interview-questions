# Experience-Based Jenkins Interview Questions

These answers are examples. In an interview, describe only work you actually did.

## 1. Explain a Jenkins pipeline you implemented.

**Sample answer:**

I created a Declarative Pipeline stored as a Jenkinsfile in the application
repository. A GitHub push to `dev` triggered Jenkins through a webhook. Jenkins
checked out the exact commit, ran dependency installation, unit tests and type
checks inside a Docker agent, sent code analysis to SonarQube, built the application
image, and scanned it with Trivy. The pipeline failed on test, quality-gate, or
critical image vulnerabilities.

This answer explains the trigger, major stages, execution environment, and gates.

## 2. Why did you keep the pipeline in Git?

**Sample answer:**

The Jenkinsfile changed together with the application. Pull requests reviewed CI
changes, Git kept the history, and we could reproduce the pipeline after rebuilding
Jenkins. The UI contained the job connection and credentials, not the main build
logic.

## 3. Why did you use Docker agents?

**Sample answer:**

The application required a specific Bun version. A Docker agent gave each build the
same Bun environment and avoided installing several runtime versions directly on
the Jenkins machine. Docker image building still used an agent that had controlled
access to the Docker daemon.

## 4. How did you manage secrets?

**Sample answer:**

I stored tokens in Jenkins Credentials and referenced credential IDs from the
Jenkinsfile. I scoped each secret to the jobs that needed it and used separate
credentials for separate environments. Secrets and real `.env` files were not
committed to Git.

## 5. How did you handle SonarQube and Trivy failures?

**Sample answer:**

SonarScanner uploaded code analysis and Jenkins waited for the configured quality
gate. For the container image, Trivy printed a short severity count. The agreed
policy failed the build on CRITICAL findings while HIGH findings remained visible
for remediation. Security policy was explicit instead of failing on every warning.

## 6. How did you prevent Docker storage from filling?

**Sample answer:**

Images used a commit or build tag instead of only `latest`. We retained the images
needed by current deployments and removed older CI-generated images by a scheduled,
reviewed retention process. We monitored `docker system df` and disk usage. Jenkins
build retention and Docker image retention were managed separately.

## 7. Describe a Jenkins workspace permission issue you fixed.

**Sample answer:**

A Docker stage wrote files as root into the mounted Jenkins workspace. The next
build failed while Jenkins tried to remove those files. I confirmed ownership with
`ls -lan`, then ran the container with the Jenkins agent's UID and GID. New workspace
files were owned by Jenkins, so cleanup succeeded.

## 8. Describe a SonarScanner Docker permission issue.

**Sample answer:**

The scanner tried to create `.scannerwork` under a location that the container user
could not write. I mounted the project at `/usr/src`, set the working directory to
that path, and set `sonar.working.directory` to `/usr/src/.scannerwork`. I also made
the container UID match the Jenkins agent where necessary.

## 9. How did you reduce repeated pipeline work?

**Sample answer:**

I used one runtime container for related validation commands when they needed the
same workspace and dependencies. I also checked the multistage Dockerfile before
keeping a separate application build stage. If the Dockerfile already performed the
production build, I kept the earlier stage only when it provided an intentional CI
validation result.

## 10. What would you improve before production?

**Sample answer:**

I would run no builds on the controller, use isolated agents, protect Jenkins with
HTTPS and role-based access, back up and test restore of Jenkins, use immutable
artifact tags, add notifications and timeouts, centralize reusable pipeline logic,
and deploy the already-tested image through controlled environments.
