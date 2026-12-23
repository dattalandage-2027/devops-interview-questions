# Jenkins Interview Preparation

This guide contains practical Jenkins questions and direct answers from beginner
to experienced level. Examples use a normal application CI flow:

```text
GitHub push
  -> Jenkins webhook
  -> Checkout
  -> Unit tests and type check
  -> SonarQube quality check
  -> Docker image build
  -> Trivy image scan
```

## Sections

1. [Basic questions](01-basic.md)
2. [Intermediate questions](02-intermediate.md)
3. [Advanced questions](03-advanced.md)
4. [Experience-based questions](04-experience-based.md)
5. [Troubleshooting questions](05-troubleshooting.md)
6. [Jenkins drawbacks](06-drawbacks.md)
7. [Important practical points](07-important-practical-points.md)

## Terminology

Use **Jenkins controller** and **Jenkins agent** in interviews. Older material may
call them master and slave or worker. The controller schedules and coordinates
work. Agents execute pipeline steps.
