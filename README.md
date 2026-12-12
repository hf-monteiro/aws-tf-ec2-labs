# AWS EC2 Terraform Labs

[![CI](https://github.com/hf-monteiro/aws-tf-ec2-labs/actions/workflows/ci.yml/badge.svg)](https://github.com/hf-monteiro/aws-tf-ec2-labs/actions/workflows/ci.yml)

Three Terraform labs that build EC2-based workloads on AWS from one set of shared modules. Each lab is self-contained and has its own README.

| Lab | Tooling | What it builds |
|-----|---------|----------------|
| [`ec2-alb-rds/`](ec2-alb-rds) | Terragrunt | Two Windows EC2 instances behind an internal ALB, and a PostgreSQL 16 RDS master with a read replica; one Terragrunt stack per component |
| [`ansible-tower/`](ansible-tower) | Terraform | An EC2 instance that installs Ansible Automation Platform from user data, plus example playbooks for Windows hosts |
| [`chocolatey/`](chocolatey) | Terraform | A Windows EC2 instance running IIS and Chocolatey.Server as a private package repository |

```mermaid
flowchart LR
    MOD["modules/\nec2_instance · sg_security_group\ndb_instance · db_subnet_group"]
    MOD --> A["ec2-alb-rds/\n(Terragrunt)"]
    MOD --> B["ansible-tower/"]
    MOD --> C["chocolatey/"]
```

These are lab examples: values such as VPC, subnet and AMI IDs are placeholders, security groups open SSH or RDP to `0.0.0.0/0`, and nothing here is deployed.

## Repository Structure

```
├── modules/            # Shared modules, referenced with relative paths
│   ├── ec2_instance/
│   ├── sg_security_group/
│   ├── db_instance/
│   └── db_subnet_group/
├── ec2-alb-rds/        # Terragrunt: ALB, EC2 pair, RDS master + replica
├── ansible-tower/      # Terraform: Ansible Automation Platform server
└── chocolatey/         # Terraform: Chocolatey.Server package repository
```

## Checks

CI runs `terraform fmt -check`, `terraform validate` for each of the seven root stacks, and `tflint` with the recommended preset. To run them locally:

```shell
terraform fmt -check -recursive
(cd chocolatey && terraform init -backend=false && terraform validate)
tflint --recursive --config "$PWD/.tflint.hcl"
```

## History

This repository combines three earlier repositories, which are archived with their full history: [aws-tf-ec2-simple](https://github.com/hf-monteiro/aws-tf-ec2-simple) (now `ec2-alb-rds/`), [aws-tf-ansible-tower](https://github.com/hf-monteiro/aws-tf-ansible-tower) and [aws-tf-chocolatey](https://github.com/hf-monteiro/aws-tf-chocolatey).

## License

Released under the [MIT License](LICENSE). The modules in `modules/` are adapted from [terraform-aws-modules](https://github.com/terraform-aws-modules) and remain under the Apache License 2.0; see the `LICENSE` file in each module folder.
