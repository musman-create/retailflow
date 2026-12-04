# RetailFlow – Inventory and Order Management System

RetailFlow is a full-stack inventory and order management application built with Java, Spring Boot, React and PostgreSQL.

The project combines application development with an end-to-end Cloud and DevOps implementation. It is deployed on AWS EC2 using Docker, with Terraform for infrastructure management and Jenkins for automated CI/CD.

The deployment includes application health checks, automated rollback, Prometheus and Grafana monitoring, email alerting, and scheduled PostgreSQL backups to Amazon S3.
## Application Dashboard

![RetailFlow Dashboard](docs/images/retailflow-dashboard.png)

## Project Highlights

- **Full-stack development:** REST API and responsive React frontend for managing products, customers, inventory and orders.
- **AWS deployment:** Containerized application and PostgreSQL database running on AWS EC2.
- **Infrastructure as Code:** Terraform manages AWS infrastructure with remote state stored in Amazon S3.
- **Automated CI/CD:** Jenkins pipeline runs backend and frontend tests, builds Docker images and deploys application updates.
- **Deployment reliability:** Application health checks and rollback handling.
- **Monitoring and alerting:** Prometheus collects application and infrastructure metrics, while Grafana provides dashboards and email alerts.
- **Database recovery:** Scheduled PostgreSQL backups stored in Amazon S3, with a tested restoration procedure.

## Project Objectives

The main objectives of this project are to:

- Build a functional inventory and order management application.
- Develop a REST API using Spring Boot.
- Create a responsive frontend using React.
- Containerize the application and database using Docker.
- Deploy the application to AWS EC2.
- Manage existing AWS infrastructure using Terraform.
- Automate testing and deployment with Jenkins.
- Monitor application and infrastructure health.
- Implement database backup and restoration procedures.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 4.1.2 |
| Frontend | React 19, Vite |
| Database | PostgreSQL 16 |
| Build tools | Maven, npm |
| Containerization | Docker, Docker Compose |
| Cloud platform | AWS |
| Infrastructure as Code | Terraform |
| CI/CD | Jenkins |
| Monitoring | Prometheus, Grafana |
| Infrastructure metrics | Node Exporter, cAdvisor |
| Testing | JUnit, Spring Boot Test, Vitest |
| Version control | Git, GitHub |

## Application Features

### Product Management
- Create and manage products.
- Track product information and inventory.
- Archive products instead of permanently deleting them.
- Prevent archived products from being added to new orders.

### Customer Management
- Register new customers.
- Retrieve and update customer information.
- Maintain unique customer email addresses and phone numbers.

### Order Management
- Create and retrieve customer orders.
- Retrieve orders by customer.
- Update order status.
- Support order cancellation and inventory restoration.
- Prevent invalid order operations.

### Inventory Management
- Track stock levels.
- Record inventory movements.
- Maintain inventory consistency during order processing.

## Project Architecture

The application uses a React frontend integrated with a Spring Boot backend. PostgreSQL provides persistent data storage.

The production environment runs on AWS EC2 using Docker containers.

### Application architecture

```mermaid
flowchart TD
    U[Users] --> F[React Frontend]
    F --> API[Spring Boot REST API]
    API --> DB[(PostgreSQL Database)]
```

### DevOps architecture

```mermaid
flowchart TD
    GH[GitHub Repository] --> J[Jenkins CI/CD Pipeline]
    J --> BT[Backend Tests]
    J --> FT[Frontend Tests]
    J --> TF[Terraform Validate and Plan]
    BT --> BUILD[Build Docker Image]
    FT --> BUILD
    BUILD --> DEPLOY[SSH Deployment]
    DEPLOY --> EC2[AWS EC2]
    EC2 --> APP[Spring Boot Application]
    EC2 --> DB[(PostgreSQL Database)]
    APP --> PROM[Prometheus]
    PROM --> GRAF[Grafana]
    GRAF --> ALERT[Email Alerts]
    DB --> BACKUP[Scheduled Database Backups]
    BACKUP --> S3[Amazon S3]
```

## Local Development Setup

### Prerequisites

Install the following tools:

- Java 17
- Maven 3.9 or later
- Node.js 22
- npm
- Docker
- Docker Compose
- Git

### 1. Clone the repository

```bash
git clone https://github.com/musman-create/retailflow.git
cd retailflow
```

### 2. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

Open `.env` and replace the placeholder password with a secure password:

```bash
nano .env
```

The environment file contains the following variables:

```env
POSTGRES_DB=retailflow
POSTGRES_USER=retailflow
POSTGRES_PASSWORD=replace_with_a_secure_password
```

Do not commit the `.env` file or expose database credentials. The `.env` file is excluded from Git through `.gitignore`.

### 3. Build the Docker image

The Dockerfile uses a multi-stage build to:

1. Build the React frontend.
2. Build the Spring Boot backend.
3. Create a lightweight Java runtime image.

Run:

```bash
docker build -t retailflow:1.0 .
```

### 4. Start the application

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

View application logs:

```bash
docker compose logs -f app
```

### 5. Access the application

| Service | Address |
|---|---|
| RetailFlow application | http://localhost:8085 |
| PostgreSQL | localhost:5434 |

The PostgreSQL container uses a persistent Docker volume to retain database data.

### 6. Stop the application

```bash
docker compose down
```

To remove the database volume as well, use:

```bash
docker compose down -v
```

**Warning:** Removing the volume deletes the local PostgreSQL data.

## Running Tests

### Backend tests

From the project root:

```bash
./mvnw test
```

### Frontend tests

```bash
cd frontend
npm ci
npm test -- --run
```

### Frontend linting

```bash
npm run lint
```

### Frontend production build

```bash
npm run build
```

## AWS Infrastructure

RetailFlow is deployed to Amazon Web Services using an EC2 instance running Amazon Linux 2023.

The production environment includes:

- Amazon EC2 for application hosting.
- Docker for containerized application services.
- PostgreSQL running in a Docker container.
- An EC2 IAM instance profile for database backup access to S3.
- Amazon S3 for database backups.
- Amazon S3 for remote Terraform state storage.

The existing EC2 infrastructure is managed through Terraform.

## Infrastructure as Code with Terraform

Terraform is used to manage the existing RetailFlow EC2 infrastructure.

The configuration includes:

- AWS provider configuration.
- EC2 instance configuration.
- Instance type and storage settings.
- Security group association.
- IAM instance profile association.
- EC2 metadata service configuration.
- S3 remote state backend.
- State encryption and locking.

The Terraform configuration also uses `prevent_destroy` to help protect the managed EC2 instance against accidental destruction.

### Terraform commands

Navigate to the Terraform directory:

```bash
cd terraform
```

Initialize Terraform:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Review infrastructure changes:

```bash
terraform plan
```

Apply approved infrastructure changes:

```bash
terraform apply
```

Always review the Terraform plan before applying changes.

Terraform state and sensitive configuration files must not be committed to Git.

## CI/CD with Jenkins

Jenkins automates the RetailFlow build, testing and deployment process.

The pipeline includes:

1. Source code retrieval from GitHub.
2. Backend testing using Maven.
3. Frontend automated testing.
4. Frontend linting and production build.
5. Docker image creation.
6. Secure transfer and deployment to AWS EC2.
7. Application health verification.
8. Deployment rollback handling if health verification fails.

The Jenkins controller runs locally, while the production application runs on AWS EC2.

SSH credentials are used for secure deployment communication.

## Monitoring and Observability

RetailFlow uses Prometheus and Grafana to monitor the production environment.

The monitoring stack includes:

| Component | Purpose |
|---|---|
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards and visualization |
| Node Exporter | EC2 host metrics |
| cAdvisor | Docker container metrics |
| Spring Boot Actuator | Application health and metrics |

### Application monitoring endpoints

Spring Boot Actuator runs on a separate internal management port (`9091`), isolated from the public application port (`8085`).

Prometheus collects application metrics through the Docker network using the `/actuator/prometheus` endpoint. Jenkins uses the internal `/actuator/health` endpoint to verify application availability during deployment.

The management port is not publicly published. Health details are hidden to prevent exposure of sensitive application information.

## Database Backup and Recovery

Automated PostgreSQL database backups are configured on the AWS EC2 environment.

The backup implementation includes:

- Scheduled database backups.
- PostgreSQL database dumps.
- Backup storage in Amazon S3.
- Automated execution through cron.
- Database restoration procedures.
- Restore verification.

Database recovery has been tested to verify that application data can be restored.

## Security

Security measures implemented in the project include:

- Jenkins authentication using its own user database.
- Jenkins authorization restricted to logged-in users.
- Jenkins CSRF protection enabled.
- Jenkins access restricted to localhost.
- SSH-based deployment authentication.
- AWS IAM instance profile for backup permissions.
- Terraform remote state encryption.
- Terraform state exclusion through `.gitignore`.
- Environment variables for database credentials.
- EC2 metadata service requiring IMDSv2 tokens.

Security configurations are reviewed as the project develops.
## Technical Documentation

Detailed technical documentation is available in the `docs/` directory.

| Document | Description |
|---|---|
| [System Architecture](docs/architecture.md) | Application components, system design and architecture. |
| [AWS Infrastructure](docs/aws-infrastructure.md) | AWS environment, EC2 deployment and infrastructure configuration. |
| [Terraform](docs/terraform.md) | Infrastructure as Code, remote state and resource management. |
| [Jenkins CI/CD](docs/jenkins-cicd.md) | Automated testing, Docker builds and deployment pipeline. |
| [Monitoring](docs/monitoring.md) | Prometheus, Grafana, metrics collection and alerting. |
| [Database Backup and Restore](docs/backup-and-restore.md) | Automated PostgreSQL backups, S3 storage and recovery procedures. |
| [Security](docs/security.md) | Application, AWS, Jenkins, IAM and infrastructure security. |

## Repository Structure

```text
retailflow/
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── src/
│   ├── main/
│   │   ├── java/com/sanni/retailflow/
│   │   │   ├── customer/
│   │   │   ├── inventory/
│   │   │   ├── order/
│   │   │   ├── product/
│   │   │   └── exception/
│   │   └── resources/
│   │
│   └── test/
│
├── terraform/
│   ├── main.tf
│   ├── provider.tf
│   ├── versions.tf
│   └── .terraform.lock.hcl
│
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

## Future Improvements

Potential areas for further improvement include:

- HTTPS and domain configuration.
- Encryption of EC2 root EBS storage.
- More granular Jenkins role-based authorization.
- Additional infrastructure security checks.
- Expanded automated integration and deployment testing.
- Further improvements to application observability.

## Project Status

RetailFlow has progressed from application development to AWS deployment and DevOps automation.

The project demonstrates practical experience with full-stack development, cloud infrastructure management, CI/CD automation, monitoring, security and database recovery.

## Author

**Musman Sanni**

GitHub: https://github.com/musman-create
