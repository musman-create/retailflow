# RetailFlow Monitoring and Observability

## 1. Overview

RetailFlow uses Prometheus and Grafana to monitor the production application and its supporting infrastructure on AWS.

The monitoring stack collects application, host, and Docker container metrics. Grafana provides dashboards for visualizing system performance and alerting when important services become unavailable.

The monitoring environment runs on the AWS EC2 instance as a separate Docker Compose project from the application and database.

## 2. Monitoring Architecture

The monitoring implementation includes four main components:

| Component | Purpose |
|---|---|
| Prometheus | Collects and stores metrics |
| Grafana | Provides dashboards and alerting |
| Node Exporter | Collects EC2 host metrics |
| cAdvisor | Collects Docker container metrics |

Spring Boot Actuator exposes application metrics through the Prometheus endpoint.

### Monitoring Flow

```text
RetailFlow Spring Boot Application
              |
              v
Spring Boot Actuator
              |
              v
/actuator/prometheus
              |
              v
         Prometheus
              |
              v
           Grafana
              |
              v
      Dashboards and Alerts


EC2 Host Metrics
       |
       v
  Node Exporter
       |
       v
   Prometheus


Docker Container Metrics
       |
       v
     cAdvisor
       |
       v
   Prometheus
```

## 3. Prometheus Configuration

Prometheus is responsible for collecting and storing metrics from the application and infrastructure.

It runs in a Docker container using the official Prometheus image.

### Prometheus Configuration

| Setting | Configuration |
|---|---|
| Image | `prom/prometheus:v2.55.1` |
| Container | `retailflow-prometheus` |
| Host binding | `127.0.0.1:9090` |
| Scrape interval | 15 seconds |
| Data retention | 15 days |
| Storage | `prometheus_data` Docker volume |

Prometheus uses a configuration file located at:

`prometheus/prometheus.yml`

### Scrape Targets

The configuration includes the following monitoring targets:

| Target | Metrics Source |
|---|---|
| `prometheus:9090` | Prometheus itself |
| `node-exporter:9100` | EC2 host metrics |
| `cadvisor:8080` | Docker container metrics |
| `retailflow-aws-app:9091` | RetailFlow application metrics |

The application target uses the following metrics path:

`/actuator/prometheus`

Prometheus scrapes the application through the shared `retailflow_default` Docker network using the container name and private management port `9091`.

Prometheus collects metrics every 15 seconds.

## 4. Spring Boot Application Metrics

The RetailFlow backend uses Spring Boot Actuator to expose application health and metrics information.

The application exposes the following management endpoints on a dedicated management server listening on port `9091`:

| Endpoint | Purpose |
|---|---|
| `http://retailflow-aws-app:9091/actuator/health` | Application health information |
| `http://retailflow-aws-app:9091/actuator/prometheus` | Prometheus-formatted metrics |

The management server is separate from the main application server on port `8085`. Port `9091` is not published to the public host interface.

The Prometheus metrics endpoint is enabled through the Micrometer Prometheus registry dependency.

Health details are hidden using `management.endpoint.health.show-details=never`.

### Metrics Collection

Prometheus can collect application metrics such as:

- JVM memory usage.
- JVM garbage collection activity.
- HTTP request metrics.
- Application process information.
- Other available Micrometer metrics.

These metrics help provide visibility into application performance and resource usage.

## 5. Node Exporter

Node Exporter collects system-level metrics from the EC2 host.

It runs as a Docker container using:

`prom/node-exporter:v1.8.2`

### Monitoring Responsibilities

Node Exporter provides metrics related to:

- CPU usage.
- Memory utilization.
- Filesystem capacity.
- Disk activity.
- System load.
- Network activity.

Prometheus scrapes Node Exporter through the monitoring Docker network on port `9100`.

These metrics help identify resource pressure and infrastructure performance issues.

## 6. cAdvisor

cAdvisor provides visibility into Docker container resource usage.

It runs using:

`gcr.io/cadvisor/cadvisor:v0.49.1`

### Container Metrics

cAdvisor collects information about:

- Container CPU usage.
- Container memory consumption.
- Container network activity.
- Container filesystem usage.
- Container resource statistics.

Prometheus scrapes cAdvisor through the monitoring Docker network on port `8080`.

This allows the monitoring environment to track the resource usage of individual Docker containers.

## 7. Grafana Dashboards

Grafana provides the visualization layer for the monitoring environment.

It uses Prometheus as its metrics data source.

### Grafana Configuration

| Setting | Configuration |
|---|---|
| Image | `grafana/grafana:11.4.0` |
| Container | `retailflow-grafana` |
| Host binding | `127.0.0.1:3000` |
| Data storage | `grafana_data` Docker volume |
| Metrics source | Prometheus |

Grafana dashboards provide a visual representation of the metrics collected by Prometheus.

### Monitoring Areas

The dashboards can be used to observe:

- Application availability.
- CPU and memory usage.
- Host filesystem utilization.
- Docker container resource usage.
- JVM performance.
- HTTP request activity.

Persistent Grafana storage helps preserve dashboards and configuration when the container is recreated.

## 8. Application Availability Monitoring

The RetailFlow application is monitored through its Spring Boot health and Prometheus metrics endpoints.

The application health endpoint is:

```text
| `http://retailflow-aws-app:9091/actuator/health` | Application health information |
```

Prometheus monitors the application scrape target.

The following PromQL query can be used to check whether Prometheus can successfully scrape the application:

```promql
up{job="retailflow-app"}
```

A value of `1` indicates that the scrape target is reachable and responding successfully.

A value of `0` indicates that Prometheus cannot successfully scrape the target.

This provides a useful signal for application availability monitoring.

## 9. Grafana Alerting and Email Notifications

Grafana alerting is configured to notify the administrator when monitored conditions require attention.

Email notifications are configured through Gmail SMTP.

### Alerting Configuration

The monitoring environment uses SMTP settings supplied through environment variables.

Sensitive email credentials are kept outside the committed monitoring configuration.

### Alert Testing

Alert notifications have been tested successfully.

The tests included:

- Sending a test email through Grafana.
- Stopping the RetailFlow application container.
- Confirming that an application-down alert was generated.
- Receiving the alert notification through email.

These tests demonstrate that the alerting configuration can notify the administrator when the application becomes unavailable.

## 10. Docker Compose Monitoring Deployment

The monitoring services are managed through a separate Docker Compose project.

The monitoring configuration is maintained in:

`~/retailflow-monitoring/docker-compose.yml`

The Prometheus configuration is maintained in:

`~/retailflow-monitoring/prometheus/prometheus.yml`

The monitoring project includes:

- Prometheus.
- Grafana.
- Node Exporter.
- cAdvisor.

The monitoring containers use a separate Docker network:

`retailflow-monitoring_default`

The application and database use a different Docker network.

Prometheus reaches the application metrics endpoint through the EC2 private IP address rather than relying on a shared application and monitoring Docker network.

### Persistent Storage

Docker named volumes are used to retain monitoring data:

| Volume | Purpose |
|---|---|
| `prometheus_data` | Prometheus metrics storage |
| `grafana_data` | Grafana dashboards and configuration |

## 11. Monitoring Security

The monitoring environment includes several security considerations:

- Prometheus is bound to `127.0.0.1:9090`.
- Grafana is bound to `127.0.0.1:3000`.
- Monitoring services are not directly published through the EC2 public interface.
- SMTP credentials are supplied through environment configuration.
- Monitoring containers use a separate Docker network.
- Persistent monitoring data is stored in Docker volumes.

Binding Prometheus and Grafana to the loopback interface limits direct external access to their host ports.

Remote administration and dashboard access can be performed through an appropriately secured connection, such as an SSH tunnel.

## 12. Monitoring Validation

The monitoring environment has been tested to verify that its components operate correctly.

Validation activities have included:

- Checking that monitoring containers are running.
- Confirming that Prometheus can scrape the application.
- Checking the application target using the Prometheus `up` query.
- Accessing Grafana dashboards.
- Sending Grafana test email notifications.
- Stopping the application to test application-down alerting.
- Confirming receipt of alert emails.

The application scrape target has returned a value of `1` when the application is running.

These checks demonstrate that application and infrastructure monitoring are integrated with the production environment.

## 13. Future Improvements

Potential improvements to the monitoring environment include:

- Creating additional application-specific Grafana dashboards.
- Adding database performance monitoring.
- Introducing more detailed application latency alerts.
- Monitoring backup job success and failure.
- Improving alert severity levels and notification routing.
- Configuring centralized log collection.
- Adding long-term metrics storage.
- Reviewing monitoring container security and resource limits.

## 14. Summary

The RetailFlow monitoring environment combines Prometheus, Grafana, Node Exporter, cAdvisor, and Spring Boot Actuator.

Prometheus collects application and infrastructure metrics, while Grafana provides dashboards and email alerting.

The monitoring stack runs independently from the application containers and uses persistent Docker volumes for its data.

This implementation demonstrates practical application monitoring, infrastructure observability, container monitoring, and alert management in an AWS-hosted DevOps environment.
