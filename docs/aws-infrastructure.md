
# RetailFlow AWS Infrastructure

## 1. Overview

RetailFlow uses Amazon Web Services (AWS) to host its production application and supporting services.

The infrastructure is deployed on an Amazon EC2 instance running Amazon Linux 2023. Docker and Docker Compose are used to manage the application, database, and monitoring containers.

Terraform manages the EC2 infrastructure, while Jenkins automates application deployment from the local development environment.

## 2. EC2 Infrastructure

The production environment uses an Amazon EC2 virtual machine.

### Instance Configuration

| Setting | Configuration |
|---|---|
| Cloud provider | Amazon Web Services |
| Service | Amazon EC2 |
| Operating system | Amazon Linux 2023 |
| Instance type | `m7i-flex.large` |
| Region | `us-east-1` |
| Root volume | 30 GB |
| Volume type | General Purpose SSD (`gp3`) |
| Container runtime | Docker |
| Deployment tool | Docker Compose |

### Instance Responsibilities

The EC2 instance hosts the following services:

- RetailFlow Spring Boot application
- PostgreSQL 16 database
- Prometheus metrics collection
- Grafana dashboards and alerting
- Node Exporter host monitoring
- cAdvisor container monitoring

The application is accessible through HTTP on port `80`.

The Spring Boot application listens on port `8085` inside its Docker container. Docker maps host port `80` to container port `8085`.

## 3. Networking

The RetailFlow production environment runs inside an AWS Virtual Private Cloud (VPC).

The EC2 instance is deployed in a public subnet and uses a public IP address for external access.

The instance also has a private IP address used for communication within the VPC.

### Network Configuration

| Component | Purpose |
|---|---|
| VPC | Provides network isolation |
| Public subnet | Hosts the EC2 instance |
| Public IP | Allows external application access |
| Private IP | Supports internal AWS communication |
| Docker bridge networks | Connect application and monitoring containers |

### Docker Networking

The production application and monitoring services use separate Docker networks.

**Application network: `retailflow_default`**

- `retailflow-aws-app`
- `retailflow-aws-postgres`

**Monitoring network: `retailflow-monitoring_default`**

- `retailflow-prometheus`
- `retailflow-grafana`
- `retailflow-node-exporter`
- `retailflow-cadvisor`

The application communicates with PostgreSQL through the application Docker network.

Prometheus scrapes application metrics through the EC2 instance's private IP address on port `80`.

## 4. Security Groups and Access

The EC2 instance uses an AWS security group to control inbound network traffic.

The security group is configured to allow the network traffic required for administration and application access.

### Application Access

- HTTP traffic uses port `80`.
- SSH administration uses port `22`.
- The application is exposed through the EC2 public interface.

### Monitoring Access

Prometheus and Grafana are bound to the EC2 loopback interface:

- Prometheus: `127.0.0.1:9090`
- Grafana: `127.0.0.1:3000`

These services are not directly exposed through the public EC2 interface.

Node Exporter and cAdvisor provide metrics to Prometheus through the monitoring Docker network.

## 5. Storage Configuration

The production environment uses Amazon EBS and Docker volumes for persistent storage.

### EC2 Root Volume

The EC2 instance uses an Elastic Block Store (EBS) root volume.

| Setting | Configuration |
|---|---|
| Volume type | `gp3` |
| Volume size | 30 GB |
| IOPS | 3000 |
| Throughput | 125 MiB/s |
| Delete on termination | Enabled |

The root volume stores the operating system, Docker installation, application files, and container-related data.

### Docker Volumes

Docker named volumes provide persistent storage for application services.

| Volume | Purpose |
|---|---|
| `retailflow_aws_postgres_data` | PostgreSQL database files |
| `prometheus_data` | Prometheus metrics |
| `grafana_data` | Grafana dashboards and configuration |

These volumes allow important service data to persist when containers are recreated.

## 6. IAM Configuration

The EC2 instance uses an IAM instance profile associated with the `RetailFlowEC2BackupRole` IAM role.

The role provides permissions required by the automated database backup process to upload backup files to Amazon S3.

Using an instance profile allows applications running on EC2 to obtain temporary AWS credentials without storing long-term access keys in application configuration files.

### IAM Responsibilities

The instance role supports:

- Access to the configured S3 backup bucket
- Uploading database backup files
- Supporting automated off-instance backup storage

IAM permissions should follow the principle of least privilege, granting only the actions required by the backup process.

## 7. Infrastructure Management with Terraform

Terraform is used to manage the existing AWS EC2 infrastructure.

The Terraform configuration defines the EC2 instance and its associated infrastructure settings.

### Terraform Configuration

The infrastructure configuration includes:

- AWS provider and region
- EC2 instance configuration
- AMI and instance type
- Subnet and security group references
- IAM instance profile
- Root EBS volume settings
- EC2 metadata options

### Remote State Management

Terraform state is stored remotely in an Amazon S3 bucket.

The backend configuration uses:

- S3 remote state storage
- State encryption
- S3-based state locking using `use_lockfile`

This allows Terraform state to be stored outside the local development environment.

### Resource Protection

The EC2 instance resource uses Terraform's `prevent_destroy` lifecycle rule.

This helps reduce the risk of accidental instance deletion through Terraform.

## 8. Deployment and Operations

Jenkins runs in the local development environment and connects to the AWS EC2 instance through SSH.

The deployment pipeline builds and tests the application before transferring the Docker image and deploying it to the production server.

Docker Compose manages the production application and database containers.

The monitoring stack runs as a separate Docker Compose project.

### Service Management

The production containers use restart policies to help services recover after container or host restarts.

Health checks are used to verify PostgreSQL readiness and application availability.

### Database Backups

A scheduled backup script runs daily on the EC2 instance.

Database backup files are uploaded to Amazon S3 for off-instance storage.

A database restore test has been performed to verify backup recovery.

See [Backup and Restore](backup-and-restore.md) for more information.

## 9. Infrastructure Security and Future Improvements

The infrastructure uses several security controls:

- SSH access is used for remote administration.
- The application is exposed through HTTP on port `80`.
- The database is not directly published to the public interface.
- Monitoring dashboards are bound to the EC2 loopback interface.
- IAM instance roles are used for AWS service access.
- EC2 metadata access requires IMDSv2.
- Terraform state is stored remotely in S3.

### Future Improvements

The following improvements are planned:

- Configure HTTPS using a domain and TLS certificate.
- Enable EBS encryption for the root volume.
- Review and restrict inbound security group rules.
- Introduce more granular IAM permissions where necessary.
- Improve infrastructure security scanning and validation.
- Consider a more highly available production architecture.

## 10. Summary

The RetailFlow AWS infrastructure provides a production environment for the application using EC2, Docker, PostgreSQL, and supporting monitoring services.

Terraform manages the infrastructure, Jenkins automates application deployment, and IAM provides controlled access to AWS services.

Amazon S3 provides remote Terraform state storage and off-instance database backup storage.

This setup demonstrates practical AWS infrastructure management and the integration of cloud services with DevOps automation.
