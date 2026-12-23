# Terraform Experience-Based Interview Scenarios

Use these as prompts for a real **situation → action → result** explanation.
Do not claim production experience you do not have.

## 1. A requester needs one more Ubuntu EC2 instance. What do you do?

Clarify environment, region, size, owner, access method, and cost expectation.
Add the instance in reviewed Terraform code, run format/validation/plan, and
confirm the plan adds only the expected resources. After approval and apply,
return the instance ID/IP and arrange the requester's own SSH access. Never
share your private key.

## 2. Someone deleted an instance directly in AWS. What happened?

Terraform found the state entry but not the real instance. Because the code
still requested it, the plan proposed creating a replacement. I checked the
plan before approving because the new instance would have a new ID/IP and
any data on its old root disk might be lost.

## 3. A Jenkins job passed `plan` but waited at an input step. What did you do?

I opened the specific build's **Paused for Input** page, reviewed the plan,
then used the approval button. I watched the console until `Finished:
SUCCESS` and checked `terraform output`. I did not delete EC2 resources to
unblock a Jenkins approval.

## 4. A pull request changed `instance_type`. How would you review it?

Check whether the plan shows an in-place change or replacement, the effect
on capacity and cost, and whether the chosen type is available in the region.
Confirm the requested instance is the only target before approving.

## 5. You are moving local state into S3. What checks matter?

Create the private, versioned bucket first; configure a unique state key and
locking; run `terraform init -migrate-state`; then check `terraform state list`
and a fresh plan. A plan to recreate all resources is a stop signal.

## 6. Another team wants to use your Terraform project. What would you share?

Share the Git repository, documented inputs/outputs, and review process.
Give them permissions appropriate to their role. Do not copy AWS credentials,
state files, saved plans, or a private `.pem` key. For independent ownership,
use separate state and AWS access rather than two teams applying one state.

## 7. The approved plan is two hours old. Would you apply it?

Check whether the state and cloud resources changed since planning. Prefer a
new plan for substantial delays, especially before production changes. A
saved plan can be rejected if state changed, and a stale review may miss
operational changes outside Terraform.

