# Cloud-Native DevOps Pipeline

A small Flask API that is automatically tested, security-scanned, published to Docker Hub and monitored.

## How it works

```mermaid
flowchart LR
  A[Code push] --> B[GitHub Actions] --> C[Tests] --> D[Docker build] --> E[Trivy scan] --> F[Docker Hub]
  G[Flask app] --> H[Prometheus] --> I[Grafana]
```

## Run it locally

    docker compose -f docker/docker-compose.yml up -d --build

App: localhost:5000, Prometheus: localhost:9090, Grafana: localhost:3000

## CI/CD pipeline
![Pipeline](screenshots/pipeline.png)

## Monitoring
![Grafana](screenshots/grafana.png)

## What I fixed
The Trivy scan found HIGH vulnerabilities in the Python build tools. I removed those tools from the final image.

## Not included
Cloud deployment to AWS with Terraform is not done yet. Monitoring runs locally.

