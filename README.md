# Secure CI/CD for a Three-Tier User Management App

A portfolio project showing a web client, API, and relational database on Kubernetes, with QA and production delivery workflows. The committed repository includes Docker packaging, GitHub Actions scans and image workflows, AWS Secrets Manager references through External Secrets Operator, EKS storage, and ALB Ingress manifests.

> **Security and accuracy:** This guide omits personal details, account IDs, live hostnames, role ARNs, credentials, tokens, and private key contents. It distinguishes repository-verified configuration from AWS/GitHub prerequisites and optional examples.

## QA rollback drill

**Status — planned.** Recovery time and user-visible impact have yet to be measured.

1. In a disposable QA namespace, record the release commit, running image digest, Deployment revision and the result of a synthetic `GET /api/users` request. Confirm the previous ReplicaSet is available for rollback.
2. In the QA copy of `deployment/nodejs-app`, introduce a readiness probe that fails on the new revision. Record the UTC start time, ready replica count and rollout status. Keep a synthetic read request running to observe whether the previous replicas continue serving traffic.
3. Restore the known-good revision, wait for the Deployment to become available, and repeat the same request. Check the running image and reconcile the QA manifest with the restored configuration.
4. Attach redacted rollout events and HTTP results to the run record. Report recovery time from rollback initiation to the first successful request served by the restored revision. Record failed requests separately, since a stalled rollout can leave the previous revision serving traffic.

| Release / run | Baseline image and revision | Rollback initiated (UTC) | Restored revision verified (UTC) | Failed / total requests | Evidence |
| --- | --- | --- | --- | --- | --- |
| Pending QA run | — | — | — | — | — |

## Repository structure

This tree reflects the committed main branch. Monitoring/ is now committed and contains Prometheus, Loki, Alloy, Grafana, and installer files. Review the [observability runbook](docs/observability-runbook.md) before use.

~~~text
.
├── .github/workflows/
│   ├── qa-cicd.yml
│   └── prod-cicd.yml
├── Monitoring/
│   ├── 01-prometheus-values.yaml
│   ├── 02-loki-values.yaml
│   ├── 03-alloy-values.yaml
│   ├── 04-grafana-values.yaml
│   ├── 05-loki-s3-iam-policy.json
│   └── deploy.ps1├── client/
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
- Tracked Prometheus/Loki/Alloy/Grafana configuration; address the security blockers in the [observability runbook](docs/observability-runbook.md) before use.

## Scope and security limits

This is a learning/portfolio application, not a production identity system. The API does not implement authentication or authorization; use synthetic data only. The inspected UI lists and adds users. Edit/Delete buttons appear but are not wired in App.js, although API routes exist.

The server source contains fallback database credential defaults. Provide explicit local/Kubernetes configuration and do not rely on defaults. The committed observability files contain a hard-coded Grafana admin credential and the installer prints credential material. Do not deploy unchanged; rotate the credential and review Git history before any public release. No credential values are reproduced here.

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
| Observability configuration | Prometheus, Grafana, Loki, Grafana Alloy |
| Tracing | Tempo setup was not found; tracing is not verified |

## Guides

- [Complete End-to-End Execution Guide](docs/end-to-end-execution-guide.md)
- [IAM Roles, Trust, and Permissions](docs/iam-roles-trust-and-permissions.md)
- [Architecture and configuration map](docs/architecture.md)
- [Deployment runbook](docs/deployment-runbook.md)
- [Observability runbook](docs/observability-runbook.md)

## Environments

| Environment | Namespace | Image flow | Secret identifier |
|---|---|---|---|
| QA | qa | Workflow builds and tags a commit-SHA image | qa/mysql-secret |
| Production | prod | Workflow promotes the immutable QA image SHA | prod/mysql-secret |

Secret identifiers and Kubernetes key names are labels; their values belong in Secrets Manager, never Git. The repository contains no Terraform or EKS cluster provisioning definition.
