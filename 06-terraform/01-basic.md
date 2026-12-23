# Basic Terraform Interview Questions

## 1. What is Terraform?

Terraform is an infrastructure as code tool. You declare resources in
configuration files, and Terraform plans and applies changes through
providers such as AWS. For example, an `aws_instance` resource declares an
EC2 instance.

## 2. What does declarative mean?

You describe the **desired result** rather than each click or API call. If the
code requests two EC2 instances and one is missing, the next plan can propose
creating the missing one.

## 3. What is a provider?

A provider is a plugin that lets Terraform read and manage resources through
an API. `hashicorp/aws` handles AWS resources. `terraform init` downloads the
selected provider version.

## 4. What are resources, data sources, and outputs?

`resource` manages an object, such as `aws_instance`. `data` reads an existing
object, such as an Ubuntu AMI. `output` exposes a useful result, such as the
instance ID or public IP. A data source is normally read-only.

## 5. What do `init`, `fmt`, `validate`, `plan`, and `apply` do?

| Command | Meaning |
| --- | --- |
| `terraform init` | Prepares backend, modules, and provider plugins |
| `terraform fmt` | Formats Terraform files |
| `terraform validate` | Checks configuration structure and references |
| `terraform plan` | Previews changes against current state and real infrastructure |
| `terraform apply` | Makes the proposed changes |

`validate` does not verify that AWS will accept your EC2 request. `init`,
`fmt`, `validate`, and `plan` do not create the instance.

## 6. What is Terraform state?

State records which real objects correspond to resource addresses in the
configuration, plus their known attributes. For example,
`aws_instance.ubuntu` may map to EC2 ID `i-...`. State is essential for
update and destroy decisions, and it may contain sensitive data.

## 7. What are local and remote state?

Local state is usually `terraform.tfstate` in the working directory. Remote
state is stored in a shared backend such as S3. Teams and CI normally use
remote state with locking and access control.

## 8. What is a variable and where can its value come from?

A `variable` declares an input. Values can come from a default,
`terraform.tfvars`, `*.auto.tfvars`, `-var-file`, `-var`, or `TF_VAR_name`.
Avoid placing secrets in Git or terminal history. Explicit CLI values have
their own precedence rules; check the official docs when sources overlap.

## 9. What is an execution plan?

It lists actions Terraform intends to take, including create, update,
replace, and destroy. A saved plan from `terraform plan -out=tfplan` can later
be passed to `terraform apply tfplan`, so the reviewed plan is the one applied.

## 10. What does idempotent mean in Terraform?

After a successful apply, running a fresh plan against unchanged code and
unchanged infrastructure should report **no changes**. It does not mean
every API call is repeated. If someone changes AWS outside Terraform, the
next plan may show drift.

## 11. What does `terraform destroy` do?

It plans and removes resources tracked by the selected state and described
for that operation. Review the destroy plan carefully; do not use it as a way
to fix a failed `apply` without understanding what remains live.

