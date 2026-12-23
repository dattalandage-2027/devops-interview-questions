# Terraform Drawbacks and Trade-offs

## 1. Why is state a responsibility?

State can contain sensitive values and is needed to map code to real
resources. Losing, corrupting, or exposing it is serious. Use a private,
versioned remote backend with locking and controlled access.

## 2. Does a successful apply mean the application is healthy?

No. Terraform knows that the provider accepted infrastructure changes. It
does not automatically prove an application is serving traffic or that an
SSH login works. Add separate health checks and deployment verification.

## 3. Can Terraform prevent every out-of-band AWS change?

No. It detects many changes at the next refresh/plan, but it does not
continuously enforce configuration by itself. IAM, policy, monitoring, and
team process help reduce unwanted changes.

## 4. Why can a small code edit cause disruption?

Some resource properties cannot be changed in place. A provider may plan a
replacement, producing a new EC2 ID/IP and possible downtime or data loss.
Always read `-/+` replacement actions and related outputs before approval.

## 5. What makes multi-team use difficult?

Shared state creates coordination, access, and ownership problems. Large
states make plans slower and increase the impact of mistakes. Split state by
clear ownership boundaries and avoid multiple independent pipelines writing
the same state.

## 6. Why is provider behavior a limitation?

Terraform depends on cloud APIs and provider implementations. New AWS
features may appear in providers later; API eventual consistency or quotas
can cause failures even when syntax is valid. Pin versions and test upgrades.

## 7. When is Terraform a poor fit?

It is less suitable for fast, continuous runtime reconciliation or detailed
in-guest software configuration. Use it to provision infrastructure, then
use application deployment or configuration tools for ongoing software
changes.

## 8. What is the risk of automatic apply?

A webhook-triggered auto-apply can create or destroy resources immediately
after a mistaken commit. For consequential environments, review the saved
plan and require approval. Dev environments may allow more automation when
their cost and downtime risk are understood.

