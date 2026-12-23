# Terraform Troubleshooting Interview Questions

## 1. `terraform init` cannot access the S3 backend. What do you check?

Confirm the bucket name, region, AWS identity, S3 permissions, network
access, and the selected backend key. Run `aws sts get-caller-identity` to
verify identity. Do not put access keys in `backend.tf` as a quick fix.

## 2. Terraform says it cannot acquire the state lock. What do you do?

Find whether another plan/apply is still active. Wait for it to finish or
resolve that run. Do not delete the lock or use `-lock=false` while a writer
may still be working. Only investigate `force-unlock` after confirming the
lock is stale and understanding who owns the state.

## 3. `terraform plan` says `No valid credential sources found`. Why?

The AWS provider or backend cannot find usable credentials. Verify the
profile, environment, CI credential binding, role session, and account using
`aws sts get-caller-identity`. Backend and provider authentication may occur
at different steps.

## 4. A plan unexpectedly says `2 to add` after instances already existed.

Check the backend bucket/key, workspace, account, region, and `terraform
state list`. You might be pointing at a new/empty state, or the real objects
may have been deleted. Do not apply until you know which case it is.

## 5. EC2 creation fails with an invalid key pair or AMI. What do you check?

Key pairs and AMIs are regional. Confirm `aws_region`, the EC2 key pair name,
and whether the AMI query matches an available image for the architecture.
Also inspect IAM permissions, instance quota, and subnet/VPC availability.

## 6. Terraform says the saved plan is stale. What next?

Re-run `terraform plan -out=tfplan`, review the new plan, and apply that
plan. Do not bypass the check by editing state. Serialize CI jobs against
the same state.

## 7. Terraform completed, but SSH times out. What do you check?

Check instance status, its current public IP, route and public subnet,
security group inbound TCP 22 from your current public IP `/32`, local
network egress, and whether a host firewall blocks SSH. A timeout differs
from `Permission denied (publickey)`, which points to username/key access.

## 8. `Permission denied (publickey)` appears. What do you check?

Use `ubuntu` for the Ubuntu AMI, the private key matching EC2 `key_name`,
and `chmod 600` on the key file. Never paste or commit the private key to
troubleshoot. Confirm whether the instance was replaced and now uses a
different key pair.

## 9. Jenkins build waits forever before any Terraform command. Why?

Read the queue reason. Check the Pipeline agent label, online agents, and
free executors. For example, a job requesting `terraform-aws` cannot start
on an agent labeled only `docker-ci`.

## 10. A Git push does not start Jenkins. What do you check?

Inspect GitHub webhook delivery status and URL, Jenkins GitHub Hook Log,
job trigger, repository/branch setting, and whether GitHub can reach Jenkins.
A successful webhook delivery does not prove the correct job was triggered.

## 11. Jenkins is paused after a plan. Is Terraform stuck?

No: an `input` step is waiting for approval. Open the build's **Paused for
Input** page, review the plan, then approve or abort. A global build timeout
can abort the waiting run; start and review a fresh plan if that happens.

