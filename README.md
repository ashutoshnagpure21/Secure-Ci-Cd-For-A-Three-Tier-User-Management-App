# 3-Tier User Management on Amazon EKS

A portfolio project showing a web client, API, and relational database on Kubernetes, with QA and production delivery workflows. The committed repository includes Docker packaging, GitHub Actions scans and image workflows, AWS Secrets Manager references through External Secrets Operator, EKS storage, and ALB Ingress manifests.

> **Security and accuracy:** This guide omits personal details, account IDs, live hostnames, role ARNs, credentials, tokens, and private key contents. It distinguishes repository-verified configuration from AWS/GitHub prerequisites and optional examples.

## Repository structure

This tree reflects the committed main branch. A local Monitoring folder also existed during the audit, but it is untracked and absent from the committed branch. See the [observability runbook](docs/observability-runbook.md).

~~~text
.
├── .github/workflows/
│   ├── qa-cicd.yml
│   └── prod-cicd.yml
├── client/
│   ├── public/                 # HTML, styles, browser bundle
│   └── src/                    # React application source
├── k8-manifest/
│   ├── qa/
│   │   ├── database/           # MySQL StatefulSet and Service
│   │   ├── external-secrets/   # SecretStore and ExternalSecret
│   │   ├── nodejs/             # App Deployment, Service, Ingress
│   │   └── policy/
│   ├── prod/
│   │   ├── database/
│   │   ├── external-secrets/
│   │   ├── nodejs/
│   │   └── policy/
│   └── shared/storage/
│       └── Storage-Class.yaml  # EBS CSI gp3 StorageClass
├── server/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── server.js               # Express API and static-file serving
├── .dockerignore
├── .gitignore
├── Dockerfile
├── iam_policy.json             # AWS Load Balancer Controller policy
├── sonar-project.properties
└── README.md
~~~

## Architecture and request flow

~~~mermaid
flowchart LR
  Browser -->|HTTPS| ALB[Application Load Balancer]
  ALB --> Ingress[Kubernetes Ingress]
  Ingress --> Service[ClusterIP Service]
  Service --> API[Node.js / Express]
  API -->|SQL| DBService[MySQL Service]
  DBService --> DB[MySQL StatefulSet]
  DB --> PVC[EBS gp3 persistent volume]
  ESO[External Secrets Operator] --> SM[AWS Secrets Manager]
  Actions[GitHub Actions] -->|OIDC| EKS[Amazon EKS]
  Actions -->|build, scan, publish| Registry[Container registry]
~~~

Express serves the client assets and the same-origin /api/users API. The API connects to MySQL through the namespace-local Service. MySQL stores data under /var/lib/mysql on a 5 GiB claim using the ebs-sc StorageClass. External Secrets Operator syncs environment-specific values from AWS Secrets Manager into Kubernetes Secrets.

## Capabilities

- React 17 client, Node.js/Express API, and MySQL 8.
- API routes to list, create, update, and delete users.
- Docker image built from the repository root; the client is bundled and the server runs as a non-root user.
- QA and production Kubernetes manifests, with EBS-backed MySQL StatefulSets.
- Secrets Manager and External Secrets Operator resource definitions.
- ALB Ingress manifests with ACM certificate reference and HTTPS redirect.
- QA workflow for source/image scans, build, publish, and app deployment.
- Production workflow that promotes the immutable QA image SHA and deploys production manifests.
- Local untracked Prometheus/Loki/Alloy/Grafana values; use only after reading the [observability runbook](docs/observability-runbook.md).

## Scope and security limits

This is a learning/portfolio application, not a production identity system. The API does not implement authentication or authorization; use synthetic data only. The inspected UI lists and adds users. Edit/Delete buttons appear but are not wired in App.js, although API routes exist.

The server source contains fallback database credential defaults. Provide explicit local/Kubernetes configuration and do not rely on defaults. The local observability installer contains a hard-coded Grafana admin credential and prints credential material. Do not run or publish it unchanged; rotate that credential before use. No credential values are reproduced here.

Several CI checks are report-only or can continue after failures. Review scan artifacts; a green workflow alone does not certify a clean or secure release.

## Technology

| Area | Components |
|---|---|
| Frontend / API | React, Webpack, Node.js, Express |
| Database | MySQL |
| Packaging / orchestration | Docker, Kubernetes, Amazon EKS |
| Cloud integration | EBS CSI, AWS Load Balancer Controller, ALB, ACM |
| Secrets | AWS Secrets Manager, External Secrets Operator |
| CI/CD | GitHub Actions, OIDC |
| Security analysis | Gitleaks, Checkov, Trivy, SonarQube |
| Local observability files | Prometheus, Grafana, Loki, Grafana Alloy |
| Tracing | Tempo setup was not found; tracing is not verified |

## Guides

- [Architecture and configuration map](docs/architecture.md)
- [Deployment runbook](docs/deployment-runbook.md)
- [Observability runbook](docs/observability-runbook.md)

## Environments

| Environment | Namespace | Image flow | Secret identifier |
|---|---|---|---|
| QA | qa | Workflow builds and tags a commit-SHA image | qa/mysql-secret |
| Production | prod | Workflow promotes the immutable QA image SHA | prod/mysql-secret |

Secret identifiers and Kubernetes key names are labels; their values belong in Secrets Manager, never Git. The repository contains no Terraform or EKS cluster provisioning definition.
