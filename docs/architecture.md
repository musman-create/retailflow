
# RetailFlow System Architecture

## 1. Overview

RetailFlow is a full-stack inventory and order management application built with Spring Boot, React, and PostgreSQL.

The project uses Docker to package and run the application. AWS EC2 hosts the production application and database, while Jenkins automates testing and deployment. Prometheus and Grafana provide monitoring and alerting.

The architecture is divided into five main areas:

- Frontend and backend application
- Database and persistent storage
- AWS production infrastructure
- CI/CD automation
- Monitoring and alerting

## 2. Technology Stack

| Area | Technology |
|---|---|
| Frontend | React 19, Vite |
| Backend | Java 17, Spring Boot |
| Build tool | Maven |
| Database | PostgreSQL 16 |
| Containerization | Docker, Docker Compose |
| Cloud infrastructure | AWS EC2 |
| Infrastructure as Code | Terraform |
| CI/CD | Jenkins |
| Metrics collection | Prometheus |
| Dashboards and alerting | Grafana |
| Host monitoring | Node Exporter |
| Container monitoring | cAdvisor |
| Database backups | PostgreSQL tools, Amazon S3 |


## 3. High-Level Architecture

The following diagram shows how the main components work together.

```text
                    USERS
                      |
                      v
             +-------------------+
             |      AWS EC2      |
             |                   |
             |   Port 80         |
             |       |           |
             |       v           |
             |  RetailFlow App   |
             |  Spring Boot      |
             |  React Frontend   |
             |       |           |
             |       v           |
             |  PostgreSQL 16    |
             +-------------------+
                      |
                      v
                 Prometheus
                      |
                      v
                   Grafana

       Node Exporter       cAdvisor
       Host Metrics     Container Metrics
```

## 4. Application Architecture

RetailFlow follows a frontend/backend architecture.

### Frontend

The frontend is built with React and Vite.

It provides the user interface for managing:

- Products and inventory
- Customers
- Orders
- Order status

The frontend is built into static assets and packaged with the backend application for production deployment.

### Backend

The backend uses Java 17 and Spring Boot.

It provides REST API functionality for:

- Product management
- Customer management
- Order processing
- Inventory management
- Application health and metrics

Spring Data JPA handles database persistence, while PostgreSQL stores application data.

The backend listens on port `8085` inside its Docker container.

### Database

PostgreSQL 16 is used as the relational database.

The production database runs in its own Docker container and uses a named Docker volume for persistent storage.

The application connects to PostgreSQL through the internal Docker network using the database service name:

`postgres:5432`

The database port is not published as a public EC2 service.

## 5. AWS Production Architecture

The production environment runs on an AWS EC2 instance using Amazon Linux 2023.

The instance hosts:

- RetailFlow Spring Boot application
- PostgreSQL database
- Prometheus
- Grafana
- Node Exporter
- cAdvisor

The application is published on EC2 port `80`, which maps to port `8085` inside the application container.

### Docker Networks

The production environment uses two separate Docker networks.

**Application network: `retailflow_default`**

Contains:
- `retailflow-aws-app`
- `retailflow-aws-postgres`

The application communicates with PostgreSQL through this network.

**Monitoring network: `retailflow-monitoring_default`**

Contains:
- `retailflow-prometheus`
- `retailflow-grafana`
- `retailflow-node-exporter`
- `retailflow-cadvisor`

The monitoring services communicate with one another through this network.

Prometheus reaches the application metrics endpoint through the EC2 instance's private address on port `80`.

### Persistent Storage

Docker named volumes are used to preserve important data:

- PostgreSQL data volume
- Prometheus metrics data volume
- Grafana data volume

Prometheus is configured to retain metrics for 15 days.

## 6. CI/CD Architecture

Jenkins runs locally in the development environment rather than on the production EC2 instance.

The Jenkins pipeline automates the application delivery process.

The general deployment flow is:

```text
Developer
    |
    v
GitHub Repository
    |
    v
Local Jenkins Controller
    |
    v
Checkout Source Code
    |
    v
Backend Tests
    |
    v
Frontend Tests
    |
    v
Frontend Lint and Build
    |
    v
Docker Image Build
    |
    v
Transfer Image to AWS EC2
    |
    v
Deploy Application Container
    |
    v
Application Health Check
    |
    +------ Success ------> Deployment Complete
    |
    +------ Failure ------> Rollback
```

Jenkins connects to the EC2 instance using SSH credentials stored in Jenkins.

The pipeline performs application validation before deployment and uses a health check to verify the deployed application.

A rollback mechanism is included to restore the previous application image when deployment health checks fail.


## 7. Monitoring Architecture

RetailFlow uses Prometheus and Grafana to monitor application and infrastructure performance.

### Prometheus

Prometheus collects metrics every 15 seconds.

The configured scrape targets are:

| Target | Purpose |
|---|---|
| Prometheus | Monitors Prometheus itself |
| Node Exporter | Collects EC2 host metrics |
| cAdvisor | Collects Docker container metrics |
| RetailFlow App | Collects Spring Boot application metrics |

The application metrics endpoint is:

`/actuator/prometheus`

Prometheus stores its metrics in a persistent Docker volume and retains them for 15 days.

### Grafana

Grafana connects to Prometheus as its metrics data source.

It provides dashboards for visualizing application and infrastructure metrics.

Grafana is configured with Gmail SMTP to send alert notifications.

### Node Exporter

Node Exporter collects host-level metrics, including CPU, memory, filesystem, and system activity.

### cAdvisor

cAdvisor collects Docker container metrics, helping monitor container resource usage and performance.

### Monitoring Access

Prometheus and Grafana are bound to the EC2 loopback interface:

- Prometheus: `127.0.0.1:9090`
- Grafana: `127.0.0.1:3000`

They are not directly published on the EC2 public interface.

## 8. Backup Architecture

PostgreSQL data is backed up using an automated backup script on the EC2 instance.

A scheduled cron job runs the backup process daily.

Database backups are uploaded to an Amazon S3 bucket for off-instance storage.

A restore test has also been performed to verify that backed-up database data can be recovered.

See [Backup and Restore](backup-and-restore.md) for the detailed procedure.

## 9. Infrastructure as Code

Terraform manages the existing AWS EC2 infrastructure.

The Terraform configuration uses an S3 remote backend for state storage and S3 state locking.

The infrastructure configuration includes:

- EC2 instance configuration
- Instance type and AMI
- Network and security group references
- IAM instance profile
- Root EBS volume configuration
- Instance metadata options

The EC2 resource has a `prevent_destroy` lifecycle rule to reduce the risk of accidental deletion through Terraform.

See [Terraform Infrastructure](terraform.md) for further details.

## 10. Security Considerations

The architecture includes several security controls:

- Database access is restricted to the application Docker network.
- Prometheus and Grafana are bound to the EC2 loopback interface.
- Jenkins uses stored SSH credentials for remote deployment.
- Database and Grafana passwords are supplied through environment variables.
- Terraform requires IMDSv2 for EC2 instance metadata access.
- Application health and monitoring endpoints are used to verify service availability.

Production secrets and private infrastructure identifiers are not included in this document.

Further security improvements are tracked in the project documentation.

## 11. Architecture Summary

RetailFlow combines a full-stack application with cloud infrastructure and DevOps automation.

React provides the frontend, Spring Boot provides the backend REST APIs, and PostgreSQL stores application data.

Docker packages the application and supporting services. AWS EC2 hosts the production environment, while Jenkins automates testing and deployment from the local development environment.

Prometheus, Grafana, Node Exporter, and cAdvisor provide application and infrastructure monitoring. Automated PostgreSQL backups are stored in Amazon S3.

This architecture demonstrates application development, containerization, cloud deployment, infrastructure management, CI/CD automation, monitoring, and backup practices in one integrated project.
