# RetailFlow Jenkins CI/CD Pipeline

## 1. Overview

RetailFlow uses Jenkins to automate application testing, building, and deployment to AWS.

The CI/CD pipeline helps ensure that application changes are tested before deployment and provides a repeatable process for releasing new versions.

Jenkins runs locally in a Docker container in the development environment and connects to the AWS EC2 production server through SSH.

The pipeline integrates Git, Maven, Node.js, Docker, SSH, and AWS EC2.

## 2. CI/CD Architecture

The deployment workflow follows these main stages:

1. Developer makes changes to the RetailFlow source code.
2. Changes are pushed to the GitHub repository.
3. Jenkins retrieves the source code.
4. Backend tests are executed using Maven.
5. Frontend tests, linting, and production build are executed.
6. A Docker image is built.
7. The image is transferred to the AWS EC2 instance.
8. The production application is deployed.
9. Application health is verified.
10. The previous application image can be restored if deployment fails.

### Pipeline Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Local Jenkins
    |
    v
Checkout Source Code
    |
    v
Backend Tests (Maven)
    |
    v
Frontend Tests, Lint and Build
    |
    v
Docker Image Build
    |
    v
Transfer Image to AWS
    |
    v
Deploy on EC2
    |
    v
Application Health Check
    |
    v
Successful Deployment
    |
    +------ Failure ------> Rollback
```

## 3. Jenkins Environment

Jenkins is deployed as a Docker container in the local WSL development environment.

It is not hosted on the AWS EC2 production instance.

### Jenkins Configuration

| Component | Configuration |
|---|---|
| CI/CD tool | Jenkins |
| Deployment environment | Local WSL |
| Container runtime | Docker |
| Jenkins container | `jenkins` |
| Jenkins image | `jenkins-lab-jenkins` |
| Host access | `127.0.0.1:8082` |
| Container port | `8080` |
| Deployment target | AWS EC2 |
| Remote connection | SSH |

Docker allows Jenkins to run independently of the application containers.

The Jenkins container has access to the Docker socket for Docker-related pipeline operations.

## 4. Source Code Management

The RetailFlow source code is maintained in GitHub.

Repository:

`https://github.com/musman-create/retailflow`

The pipeline checks out the application source code from the configured Git repository.

The `main` branch is used for the project development and deployment workflow.

Git provides version control and allows changes to be tracked across development and deployment.

## 5. Backend Testing

The backend is built using Spring Boot and Maven.

The pipeline executes the backend test suite before building the production application image.

The Maven test command is:

```bash
mvn test
```

The backend tests validate application functionality and help identify problems before deployment.

The project has previously completed a backend test run with 39 passing tests.

If backend tests fail, the pipeline should stop before the deployment stage.

## 6. Frontend Testing and Build

The frontend is built using React and Vite.

The pipeline uses Node.js to install dependencies, execute automated tests, run lint checks, and create the production build.

The frontend pipeline commands include:

```bash
npm ci
npm test -- --run
npm run lint
npm run build
```

These stages perform the following tasks:

- `npm ci` installs dependencies using the lockfile.
- `npm test -- --run` executes the frontend test suite.
- `npm run lint` checks code quality.
- `npm run build` generates production frontend assets.

The frontend test suite has previously completed with two passing tests.

## 7. Docker Image Build

After the application tests and quality checks pass, Docker is used to build the application image.

The RetailFlow Dockerfile uses a multi-stage build.

The build process uses:

- Node.js 22 for frontend dependency installation and production asset generation.
- Eclipse Temurin 17 for the Java application build and runtime.

The resulting image contains the packaged Spring Boot application and frontend production assets.

The Docker image is transferred to the EC2 server for deployment.

## 8. AWS Deployment Through SSH

Jenkins connects to the AWS EC2 production instance using SSH.

SSH authentication is configured through Jenkins credentials rather than storing private keys directly in the pipeline script.

The deployment process includes:

1. Establishing an SSH connection to EC2.
2. Transferring the Docker image from the Jenkins environment.
3. Loading the image on the EC2 instance.
4. Stopping the previous application container.
5. Starting the new application container.
6. Checking application availability.

The production application runs inside Docker and is exposed through HTTP on port `80`.

The Spring Boot application listens on port `8085` inside its container.

PostgreSQL runs as a separate Docker container and is not directly exposed to the public interface.

## 9. Health Checks and Deployment Verification

After deploying a new application image, Jenkins checks whether the application is responding successfully.

The Spring Boot Actuator health endpoint is used for verification:

```text
http://retailflow-aws-app:9091/actuator/health
```

The health check helps determine whether the new application deployment has started successfully.

The pipeline also checks the running Docker containers to verify that the application container is active.

A successful health check allows the deployment pipeline to report a successful release.

## 10. Deployment Rollback

The deployment pipeline includes rollback handling to reduce the impact of an unsuccessful release.

Before replacing the running application, the previous production image is identified.

If the new deployment fails its health check, the pipeline can restore the previous image.

The rollback process includes:

1. Detecting an unsuccessful deployment.
2. Stopping the failed application container.
3. Starting the previous production image.
4. Verifying application availability.

This approach helps reduce downtime caused by an unsuccessful application release.

Rollback protects the application deployment process, but it does not automatically reverse database schema changes or data modifications.

## 11. Pipeline Security

Security is considered throughout the CI/CD process.

The implementation uses the following practices:

- Jenkins credentials are used for SSH authentication.
- Private SSH keys are not hardcoded in pipeline scripts.
- SSH host verification is configured for the deployment connection.
- The Jenkins dashboard is accessed through the local development environment.
- AWS access is performed through the configured SSH connection.
- Application and database configuration values are supplied through environment configuration.
- Database passwords and other secrets should not be committed to GitHub.

Jenkins security configuration includes its own user database, authorization controls, and CSRF protection.

## 12. Pipeline Reliability

The pipeline uses automated tests and deployment verification to reduce the risk of releasing faulty application changes.

Important reliability features include:

- Backend automated testing.
- Frontend automated testing.
- Frontend linting.
- Production build verification.
- Docker image transfer.
- Remote deployment.
- Application health checks.
- Rollback handling.
- Docker restart policies on production services.

These controls help make the deployment process more consistent and easier to troubleshoot.

## 13. CI/CD Validation

The RetailFlow pipeline has been used to validate the application build and deployment workflow.

Previous pipeline runs have demonstrated:

- Successful backend test execution.
- Successful frontend test execution.
- Successful frontend linting and production build.
- Docker image creation and transfer.
- Deployment to AWS EC2.
- Application health verification.

The pipeline is an important part of the project's end-to-end DevOps implementation.

## 14. Future Improvements

The following improvements can extend the CI/CD implementation:

- Add GitHub webhook integration for automatic pipeline triggers.
- Introduce image vulnerability scanning.
- Add automated deployment notifications.
- Introduce a staging environment before production releases.
- Improve deployment strategies to reduce downtime.
- Add automated infrastructure validation.
- Strengthen pipeline approval and access controls.

## 15. Summary

Jenkins automates the RetailFlow application testing, building, and deployment workflow.

The pipeline combines GitHub, Maven, Node.js, Docker, SSH, and AWS EC2 to provide an end-to-end CI/CD process.

Running Jenkins locally while deploying to AWS demonstrates how a development environment can automate application releases to a cloud-hosted production server.

Automated testing, health checks, and rollback handling improve deployment reliability and demonstrate practical DevOps engineering skills.
