# Architecture and Configuration Map

This page describes the committed app/Kubernetes configuration and separately identifies local-only observability files.

## Application tiers and request path

1. **Presentation:** React assets are built into the Docker image and served by Express.
2. **Application:** Express serves static assets and implements the user API.
3. **Data:** MySQL 8 runs as a one-replica StatefulSet with an EBS claim.

The browser reaches an Internet-facing ALB Ingress. The manifests configure HTTPS and redirect HTTP to HTTPS through an ACM certificate reference. The ALB targets the app Service on port 5000. Express serves the client and handles /api/users and /api/users/:id operations. The API uses mysql2 to query the namespace-local mysql Service. At startup it creates the users table if absent.

MySQL stores data at /var/lib/mysql on a 5 GiB StatefulSet claim using ebs-sc (EBS CSI, gp3). One replica is suitable for a demonstration, not high availability. Persistent storage is not a backup.

## Secrets and AWS identities

QA and production ExternalSecret resources map database properties from separate Secrets Manager identifiers into a Kubernetes Secret named mysql-secret. MySQL consumes it with envFrom; the app maps individual keys to environment variables.

The repo does not install External Secrets Operator or define its service accounts/IAM trust. These must exist per environment. Do not commit Kubernetes Secret values.

GitHub Actions assumes AWS roles using OIDC. The tracked production trust example is main-branch scoped. A QA role is expected by the workflow, but a QA trust-policy file is absent from the tracked tree. EKS access mapping/RBAC for the deployment role is also an account-side prerequisite.

iam_policy.json is for AWS Load Balancer Controller, not the app. Review it against the controller version and installation method.

## QA delivery

The QA workflow runs for pushes to qa when client/server code or the workflow changes. It runs Gitleaks, Checkov, Trivy, npm lint/test commands, SonarQube, image scans, and SBOM generation. It publishes a commit-SHA image and latest, updates the QA Deployment manifest, then applies the QA app directory using OIDC.

It does not bootstrap the cluster, namespace, database, StorageClass, ESO, or database Secret. Manifest-only changes outside its path filter do not start the workflow. Several scans/tests are report-only or soft-fail.

## Production promotion

The production workflow runs for selected prod manifest/workflow changes on main and supports manual dispatch. It reads the QA Deployment image, checks for an immutable 40-character SHA, retags the same image for production, pins that image in the prod manifest, then deploys production database and app directories.

It references a GitHub Environment named production. Required reviewers/protection rules must be checked in GitHub settings. The deploy job does not apply ExternalSecret resources or shared StorageClass; ensure those and mysql-secret exist first.

## Not encoded in the repository

EKS/VPC/subnets, cluster RBAC, EBS CSI, AWS Load Balancer Controller, ESO installation and IAM roles, Secret values, registry pull Secrets, GitHub secret values, SonarQube service, DNS/ACM validation, Terraform, and backup/restore are not provisioned by tracked files. Treat them as prerequisites or optional additions, not already verified resources.

## Local observability

A local Monitoring folder existed but was untracked and absent from committed main. It contains Prometheus, Loki, Alloy, Grafana values and a PowerShell installer. The installer contains a hard-coded Grafana admin credential, configures public HTTP access, and disagrees with Alloy's namespace selection. Do not run or publish unchanged; see [Observability Runbook](observability-runbook.md).

No Tempo chart, manifest, trace pipeline, instrumentation, or datasource was found. Distributed tracing is not verified.
