# RetailFlow Terraform Infrastructure

## 1. Overview

Terraform is used to manage the AWS infrastructure that hosts the RetailFlow production environment.

The project uses Infrastructure as Code (IaC) to define and manage cloud resources through configuration files rather than relying entirely on manual AWS console operations.

Terraform manages the existing Amazon EC2 infrastructure and helps maintain consistency between the declared configuration and the deployed environment.

## 2. Terraform Technology

The infrastructure configuration uses the following tools and services:

| Technology | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| AWS Provider | Connects Terraform to AWS |
| Amazon EC2 | Hosts the production application |
| Amazon EBS | Provides persistent block storage |
| Amazon S3 | Stores Terraform remote state |
| S3 State Locking | Helps prevent concurrent state operations |
| AWS IAM | Controls access to AWS resources |

## 3. Project Structure

The Terraform configuration is maintained in the project's `terraform/` directory.

The directory contains the configuration and supporting files used to manage the AWS infrastructure.

Typical Terraform files include:

- `main.tf` – Defines the AWS infrastructure resources.
- `provider.tf` – Configures the AWS provider and region.
- `variables.tf` – Declares configurable input variables.
- `outputs.tf` – Defines useful Terraform outputs.
- `backend.tf` – Configures remote Terraform state storage.
- `.gitignore` – Excludes local Terraform files and sensitive artifacts from version control.

The exact files in the directory depend on the current project configuration.

## 4. AWS Provider Configuration

Terraform uses the AWS provider to communicate with AWS services.

The provider is configured for the `us-east-1` region.

AWS credentials are supplied through the AWS CLI credential chain rather than being hardcoded into Terraform configuration files.

This keeps authentication details separate from infrastructure definitions.

## 5. EC2 Infrastructure Management

Terraform manages the existing EC2 instance used by RetailFlow.

The infrastructure configuration defines important instance properties, including:

- Amazon Machine Image (AMI)
- EC2 instance type
- AWS region
- VPC subnet
- Security group association
- IAM instance profile
- Root EBS volume configuration
- EC2 metadata service settings

The existing production instance is managed through Terraform rather than being replaced with a newly created instance.

### Root EBS Volume

The root volume configuration includes:

| Setting | Configuration |
|---|---|
| Volume type | `gp3` |
| Volume size | 30 GB |
| IOPS | 3000 |
| Throughput | 125 MiB/s |
| Encryption | Not currently enabled |
| Delete on termination | Enabled |

Enabling EBS encryption is identified as a future infrastructure security improvement.

## 6. Remote Terraform State

Terraform state records the resources managed by Terraform and their relationship with the configuration.

RetailFlow uses an Amazon S3 backend to store Terraform state remotely.

Remote state storage provides a central location for the infrastructure state instead of relying only on a local state file.

### Remote State Configuration

The backend uses:

- Amazon S3 for remote state storage.
- Server-side state encryption.
- S3-based state locking through `use_lockfile`.

State locking helps prevent multiple Terraform operations from modifying the state simultaneously.

The remote backend also allows Terraform operations to access the shared infrastructure state from the configured development environment.

### State File Security

Terraform state may contain sensitive infrastructure information.

The state bucket should therefore have restricted access, and its contents should not be committed to the Git repository.

AWS credentials and sensitive values should also be kept out of source control.

## 7. Infrastructure Protection

The EC2 instance resource uses Terraform's `prevent_destroy` lifecycle rule.

This protection helps prevent accidental destruction of the production instance through Terraform operations.

It is particularly important because the instance hosts the live application and its supporting services.

Infrastructure changes should be reviewed carefully before applying them.

## 8. Terraform Workflow

The Terraform workflow is performed from the project's `terraform/` directory.

### Initialize Terraform

```bash
terraform init
```

Initializes the Terraform working directory and configures the required provider and remote backend.

### Validate Configuration

```bash
terraform validate
```

Checks whether the Terraform configuration is syntactically valid and internally consistent.

### Review Infrastructure Changes

```bash
terraform plan
```

Compares the declared configuration with the existing infrastructure and displays the proposed changes.

### Apply Infrastructure Changes

```bash
terraform apply
```

Applies approved infrastructure changes to AWS.

Terraform changes should only be applied after reviewing the execution plan.

For routine verification, `terraform plan` can be used to confirm whether the deployed infrastructure matches the declared configuration.

## 9. Terraform and Jenkins Integration

Terraform infrastructure management is separate from the application deployment pipeline.

Jenkins runs in the local development environment and connects to AWS using configured credentials.

The RetailFlow Jenkins pipeline can include infrastructure planning and controlled deployment stages.

The infrastructure workflow supports reviewing proposed changes before applying them.

Manual approval can be used to prevent unreviewed infrastructure changes from reaching the AWS environment.

## 10. Infrastructure Validation

Terraform validation has been performed to confirm that the configuration is valid.

The infrastructure plan has also been used to compare the Terraform configuration with the existing AWS resources.

A successful plan reporting no changes indicates that Terraform found no differences between the declared configuration and the infrastructure it manages at the time of the check.

Validation and planning should be repeated after infrastructure configuration changes.

## 11. Security Considerations

The Terraform implementation follows several infrastructure security practices:

- AWS credentials are not hardcoded in Terraform files.
- Terraform state is stored remotely in Amazon S3.
- Remote state encryption is configured.
- S3-based state locking is enabled.
- The EC2 instance uses an IAM instance profile.
- EC2 metadata access requires IMDSv2.
- The EC2 resource uses `prevent_destroy`.
- Infrastructure changes are reviewed through Terraform plans.

### Future Improvements

Potential improvements include:

- Enable encryption for the EC2 root EBS volume.
- Further restrict IAM permissions.
- Review and strengthen security group rules.
- Introduce automated Terraform security scanning.
- Improve infrastructure testing and policy validation.
- Extend infrastructure automation and approval controls.

## 12. Summary

Terraform provides a repeatable and controlled way to manage the AWS infrastructure supporting RetailFlow.

The implementation manages the existing EC2 environment, stores state remotely in Amazon S3, uses state locking, and protects the production instance against accidental destruction.

Combined with Jenkins CI/CD, Terraform demonstrates practical Infrastructure as Code practices and cloud infrastructure automation.
