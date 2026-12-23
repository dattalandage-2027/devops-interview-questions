# Intermediate Terraform Interview Questions

## 1. Why use an S3 backend and state locking?

S3 lets operators and CI share one state. Locking prevents simultaneous
writes to the same state. Enable S3 bucket versioning, encryption, block
public access, and restrict IAM access. Current Terraform supports S3
`use_lockfile = true`; DynamoDB locking is deprecated.

## 2. What is the difference between `backend.tf` and `terraform.tfvars`?

Backend settings tell Terraform **where state lives** and are consumed by
`terraform init`. Variables configure the **resources** and are consumed by
planning. Backend settings cannot refer to `var.*`, because Terraform needs
the backend before it can evaluate the normal configuration.

## 3. Why commit `.terraform.lock.hcl`?

It records selected provider versions and checksums, making local and CI
runs more reproducible. It is different from `terraform.tfstate`, which must
be protected and normally excluded from Git.

## 4. How do you pass a non-default variable file?

```bash
terraform plan -var-file=dev.tfvars -out=tfplan
terraform apply tfplan
```

The saved plan contains the selected variable values, so `apply tfplan` does
not need `-var-file` again. `terraform.tfvars` is loaded automatically.

## 5. How do you manage two similar EC2 instances?

You can declare two named resources, use `count` for simple numbered copies,
or use `for_each` for instances keyed by stable names. `for_each` often makes
individual changes easier to understand because addresses use meaningful
keys. Review any refactor: changing resource addresses without a `moved`
block can cause replacement.

## 6. What is a module?

A module is a collection of Terraform files used as one unit. The root
directory is the root module. Reusable child modules can standardize EC2,
networking, tags, and outputs across projects. Keep modules small enough
that callers can understand their inputs and effects.

## 7. What are explicit and implicit dependencies?

Referencing `aws_security_group.ssh.id` in an EC2 resource creates an
implicit dependency: Terraform creates the group first. Use `depends_on`
only when a real dependency exists but no value reference expresses it.

## 8. What happens when a managed EC2 instance is deleted in the AWS console?

During refresh, Terraform detects that the object in state is missing. If
the resource remains in code, the plan normally proposes creating it again.
The replacement can have a different instance ID and public IP.

## 9. What does `create_before_destroy` do?

It changes replacement ordering for a resource where the provider and AWS
allow it: create the new object before deleting the old one. It does not
guarantee zero downtime, spare capacity, or preservation of the same public
IP. Unique name constraints can also prevent this sequence.

## 10. What is the difference between `terraform state list` and `plan`?

`state list` displays addresses recorded in the selected state. `plan`
refreshes real objects and calculates actions to reconcile code and reality.
A state entry alone does not prove the AWS object still exists.

