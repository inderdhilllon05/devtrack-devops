# DevTrack PPT - TODO

## Step 1: Gather repo facts
- Identify core components: frontend, backend, MongoDB, webhooks, SSE, S3(LocalStack), Terraform, Jenkins, Docker Compose, Kubernetes, Prometheus.

## Step 2: Produce 8–9 slide PPT structure
- Draft slide titles + bullet content per slide.

## Step 3: Provide copy-ready PPT text
- Output final slide-by-slide content with concise wording.

## Step 4: Provide final recommendation
- Keep slides to 8–9 with speaker notes (1–2 lines each).


## Step 4: (Optional) Provide demo script
- Add a 1-slide end-to-end demo flow if space allows.

## Status
- Not started

Title

DevTrack: DevOps Evaluation Presentation
Your Name | Roll No | Date
Project Goal (DevOps lens)

Automate task tracking from GitHub events
Provide real-time updates (SSE) for operational visibility
Deliver full deployment lifecycle:
Containers (Docker)
Infrastructure (Terraform)
CI/CD (Jenkins)
Orchestration (Kubernetes)
Monitoring (Prometheus)
Solution Architecture (Operational view)

GitHub Webhook → Backend → SSE broadcast to UI
Storage: S3 (LocalStack for local) for attachments
Data layer: MongoDB (persistent state)
Monitoring: Prometheus scrapes cluster/local endpoints
Deployment paths:
Docker Compose (local)
Kubernetes (manifests)
AWS deployment (Terraform + Jenkins)
Docker Compose Environment (LocalStack + Observability + CI)

localstack/local AWS mock (S3/EC2/Lambda/IAM endpoints)
Prometheus container + mounted monitoring/prometheus.yml
Grafana container for dashboards
Jenkins container mounted with project for pipeline runs
MongoDB container for persistence
Infrastructure as Code: Terraform (LocalStack + S3)

AWS provider configured to point to LocalStack (localhost:4566)
Terraform provisions S3 bucket used by application uploads
Output: bucket name injected into app runtime (via env/config)
Benefit for evaluation:
repeatable environment setup
avoids manual setup for testing
CI/CD Pipeline: Jenkinsfile (End-to-end automation)

Stages:
Checkout
DevSecOps/SAST scan stage (Trivy/Sonar referenced; simulated in this repo)
Build & (optionally push) Docker images for frontend/backend
Provision infra using terraform-aws
Extract EC2 IP + S3 bucket + SSH key outputs
Deploy to EC2 via SSH and docker-compose up -d
Outcome:
one pipeline run builds + provisions + deploys
Kubernetes Deployment (Prod-style orchestration)

Kubernetes manifests:
backend-deployment.yaml
frontend-deployment.yaml
mongo-deployment.yaml
Backend exposes GET /health to support readiness/liveness checks
Prometheus is configured to discover pods/nodes using k8s service discovery
Monitoring & Observability (Prometheus)

prometheus.yml:
scrape interval 15s
discovery for k8s nodes and pods
pod scraping via annotations (prometheus.io/scrape, prometheus.io/path, prometheus.io/port)
Benefit:
visibility into runtime health across environments
Security + Demo (DevOps evaluation checklist)

Webhook security:
HMAC SHA256 signature verification for GitHub webhooks (when secret configured)
fallback behavior in dev mode if secret not set
Demo checklist:
Start local stack + Jenkins + Prometheus via Docker Compose
Create task with DEV-#### token
Trigger webhook simulation
Confirm task status update + SSE live broadcast
Verify deployment reachability (Docker/K8s) and monitoring discovery