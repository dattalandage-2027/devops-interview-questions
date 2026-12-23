# Terraform Hands-On Exercises and Interview Points

## Exercise 1. Explain a first run

Given a directory with one `aws_security_group` and one `aws_instance`, say
what each command does:

```bash
terraform fmt -check
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform output
```

Expected explanation: format check, provider/backend setup, structural
validation, saved preview, execution of that preview, and output display.
Only `apply` creates resources.

## Exercise 2. Predict a drift plan

Code asks for one EC2 instance. State records its ID. Someone terminates the
instance in AWS. Predict the next plan: Terraform notices the missing object
and proposes creating an instance because the resource still exists in code.

## Exercise 3. Read a plan before approval

Explain what each summary means:

```text
1 to add, 0 to change, 0 to destroy
0 to add, 1 to change, 0 to destroy
1 to add, 0 to change, 1 to destroy
```

The last line may represent a replacement or separate create/destroy actions;
inspect the detailed resource lines. Do not approve from the summary alone.

## Exercise 4. Diagnose a wrong backend

A plan wants to recreate every EC2 instance. State was expected in S3.
Describe checks for bucket, key, workspace, AWS account, region, and `state
list`. Do not apply until you find the cause.

## Exercise 5. Design a simple Jenkins workflow

Describe Git push → checkout → `fmt`/`validate` → `init` → saved `plan` →
approval → `apply` → outputs. State who may edit code, who may approve, where
AWS credentials live, and how concurrent runs are prevented.

## Useful commands to know

```bash
terraform version
terraform fmt -check -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform output
terraform state list
terraform plan -destroy
```

Explain the expected result and the risk of each command rather than
reciting them without context.

