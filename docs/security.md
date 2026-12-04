# RetailFlow Security Documentation

## 1. Overview

Security is an important part of the RetailFlow application and its AWS production environment.

The project uses security controls across the application, database, cloud infrastructure, CI/CD pipeline, monitoring environment, and backup process.

These controls help protect application data, restrict infrastructure access, and reduce the risk of unauthorized changes.

This document describes the security measures currently implemented and identifies areas for future improvement.

## 2. Security Architecture

RetailFlow uses multiple layers of security across its infrastructure.

The main security areas include:

| Area | Security Responsibility |
|---|---|
| Application | Protects application functionality and data |
| PostgreSQL | Restricts direct database exposure |
| AWS networking | Controls inbound network traffic |
| IAM | Manages AWS permissions |
| EC2 | Provides secure instance access |
| Jenkins | Protects deployment credentials |
| Terraform | Protects infrastructure state |
| Monitoring | Restricts access to monitoring services |
| Backups | Protects database backup files |

A layered security approach helps reduce reliance on a single security control.

## 3. AWS Network Security

RetailFlow runs inside an AWS Virtual Private Cloud (VPC).

The production EC2 instance is deployed in a public subnet to allow external access to the application.

An AWS security group controls inbound traffic to the instance.

### Application Access

The application is exposed through HTTP on port `80`.

Docker maps host port `80` to the Spring Boot application port `8085` inside the application container.

SSH on port `22` is used for remote administration.

SSH access should be restricted to trusted source IP addresses rather than being publicly accessible from all networks.

### Database Network Security

PostgreSQL runs in a separate Docker container.

The database is accessible to the application through the internal application Docker network.

The PostgreSQL port is not directly published to the public EC2 interface.

This reduces direct external exposure of the production database.

## 4. EC2 Instance Security

The production application runs on an Amazon Linux 2023 EC2 instance.

Security-related configuration includes:

- SSH access for remote administration.
- AWS security groups for network traffic control.
- Docker container isolation.
- IAM instance profile for AWS service access.
- EC2 Instance Metadata Service Version 2 (IMDSv2).

### IMDSv2

The EC2 instance requires IMDSv2 for metadata access.

IMDSv2 uses a token-based request process to access instance metadata.

Requiring IMDSv2 provides an additional layer of protection against certain metadata service access risks.

### EBS Storage

The EC2 root volume uses a 30 GB General Purpose SSD (`gp3`) volume.

Root volume encryption is not currently enabled and is identified as a future security improvement.

## 5. IAM and AWS Permissions

RetailFlow uses AWS IAM to control access to cloud resources.

The EC2 instance has an associated IAM instance profile using the `RetailFlowEC2BackupRole` role.

The role provides permissions required by the automated database backup process to upload backup files to Amazon S3.

### IAM Security Practices

The implementation uses:

- An EC2 instance profile for AWS service access.
- Temporary AWS credentials supplied through the instance role.
- IAM policies to control access to AWS resources.
- A least-privilege approach for backup permissions.

Using an instance role avoids the need to store long-term AWS access keys directly in the database backup script.

IAM policies should grant only the permissions required by the associated workload.

## 6. Application and Database Security

The RetailFlow application uses Spring Boot and PostgreSQL.

The application communicates with the database through the internal Docker network.

The database is not directly exposed through a public EC2 port.

### Database Security

The database uses configured credentials for authentication.

Database passwords should be supplied through environment configuration rather than committed to the Git repository.

Access to production database credentials should be limited to authorized administrators and application services.

### Application Configuration

Application configuration values and sensitive environment variables should be managed separately from source code.

The production application should not expose internal configuration or database credentials through public endpoints.

Application-level authentication and authorization should be reviewed and strengthened as the application evolves.

## 7. Jenkins CI/CD Security

Jenkins runs locally in the WSL development environment inside a Docker container.

It connects to the AWS EC2 production instance through SSH.

### Jenkins Security Controls

The Jenkins environment uses:

- Jenkins' own user database for authentication.
- Authorization controls for access to Jenkins.
- CSRF protection.
- Jenkins credentials for SSH authentication.
- SSH host verification for the deployment connection.

The SSH private key is configured through Jenkins credentials instead of being hardcoded into the pipeline script.

### Pipeline Security Considerations

The CI/CD pipeline should follow these practices:

- Avoid printing secrets in build logs.
- Do not commit private keys or passwords to GitHub.
- Restrict access to Jenkins credentials.
- Protect the Jenkins dashboard from unauthorized access.
- Review pipeline changes before production deployment.

The current Jenkins authorization configuration allows logged-in users broad permissions. Restricting permissions through role-based access control is a recommended improvement.

## 8. Terraform State Security

Terraform manages the AWS infrastructure using Infrastructure as Code.

The Terraform state is stored remotely in an Amazon S3 backend.

### State Protection

The remote state configuration uses:

- S3 remote state storage.
- State encryption.
- S3-based state locking through `use_lockfile`.

Terraform state can contain sensitive infrastructure information and potentially sensitive values.

Access to the state bucket should therefore be restricted to authorized users and automation processes.

Terraform state files should not be committed to GitHub.

Sensitive values should also be excluded from Terraform output and pipeline logs where possible.

## 9. Monitoring Security

RetailFlow uses Prometheus and Grafana to monitor the production environment.

The monitoring services run separately from the application and database containers.

### Monitoring Access Restrictions

The following services are bound to the EC2 loopback interface:

| Service | Local Address |
|---|---|
| Prometheus | `127.0.0.1:9090` |
| Grafana | `127.0.0.1:3000` |

The Spring Boot management endpoints run on a separate management port (`9091`), rather than the public application port. This port is not published on the EC2 host. Prometheus and Jenkins access the endpoints internally through the production Docker network. Health endpoint details are disabled to avoid exposing sensitive application information.

This prevents direct access to these host ports through the public EC2 interface.

Remote dashboard access can be provided through an appropriately secured connection, such as an SSH tunnel.

SMTP credentials used by Grafana are supplied through environment configuration rather than being included directly in the committed monitoring configuration.

## 10. Database Backup Security

RetailFlow performs scheduled PostgreSQL database backups.

The backup script runs on the EC2 instance and uploads backup files to Amazon S3.

### Backup Security Measures

The backup implementation uses:

- Amazon S3 for off-instance backup storage.
- An EC2 IAM instance role for AWS access.
- Database credentials supplied through the production environment.
- Separation between the production database and backup storage.

The S3 backup bucket should restrict access to authorized identities.

Encryption, bucket versioning, retention policies, and backup integrity checks are important additional protections.

## 11. Secrets Management

Sensitive configuration values must be protected throughout development and deployment.

Examples include:

- Database passwords.
- Jenkins SSH credentials.
- SMTP credentials.
- AWS authentication details.
- Application environment variables.

### Secrets Handling Practices

The project follows these practices:

- Avoid hardcoding credentials in application source code.
- Use Jenkins credentials for deployment authentication.
- Use an EC2 IAM instance role for AWS backup access.
- Supply service credentials through environment configuration.
- Keep environment files containing secrets out of Git.
- Avoid exposing sensitive values in terminal output and pipeline logs.

A dedicated secrets management service, such as AWS Secrets Manager, is a potential future improvement.

## 12. Security Validation

Security controls should be checked regularly to confirm that they remain correctly configured.

Relevant validation activities include:

- Reviewing EC2 security group rules.
- Confirming that PostgreSQL is not publicly exposed.
- Checking monitoring service bind addresses.
- Verifying IMDSv2 requirements.
- Reviewing IAM permissions.
- Checking that Terraform state is stored remotely.
- Confirming Jenkins SSH credential handling.
- Reviewing repository files for accidentally committed secrets.

Security validation should be repeated whenever infrastructure or deployment configuration changes.

## 13. Known Security Gaps and Future Improvements

The current environment provides several security controls, but additional improvements are needed before considering it a fully hardened production platform.

Planned improvements include:

- Configure HTTPS using a domain and TLS certificate.
- Enable EBS encryption for the EC2 root volume.
- Review and restrict all inbound security group rules.
- Introduce more granular IAM permissions.
- Configure role-based access control in Jenkins.
- Consider AWS Secrets Manager for sensitive configuration.
- Introduce automated container image vulnerability scanning.
- Add automated dependency security scanning.
- Review application authentication and authorization.
- Strengthen S3 backup bucket encryption and retention controls.
- Introduce regular security reviews and infrastructure scanning.

These improvements will help strengthen the security posture of the application and its supporting cloud infrastructure.

## 14. Summary

RetailFlow uses a layered security approach across its application, AWS infrastructure, database, CI/CD pipeline, monitoring services, and backup process.

The implementation includes IAM instance roles, SSH-based deployment authentication, restricted database exposure, IMDSv2, remote Terraform state, and loopback-bound monitoring services.

Security improvements such as HTTPS, EBS encryption, more granular IAM permissions, and automated vulnerability scanning remain important future priorities.

This demonstrates practical cloud security awareness and the integration of security considerations into a DevOps workflow.
