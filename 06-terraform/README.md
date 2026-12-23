# Terraform Interview Preparation

Questions move from fundamentals to real incidents. Answers use an AWS EC2
example but the ideas apply to other providers. Practice explaining the
**plan**, the **state**, and the expected effect of each command before
memorizing syntax.

## Sections

1. [Basic](01-basic.md)
2. [Intermediate](02-intermediate.md)
3. [Advanced](03-advanced.md)
4. [Experience-based scenarios](04-experience-based.md)
5. [Troubleshooting](05-troubleshooting.md)
6. [Drawbacks and trade-offs](06-drawbacks.md)
7. [Hands-on exercises and interview points](07-practical.md)

## Example workflow

```text
Git change -> fmt/validate -> init -> saved plan -> review/approval -> apply
                         shared remote state + state lock
```

[Terraform documentation](https://developer.hashicorp.com/terraform/docs)

