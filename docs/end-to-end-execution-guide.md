# Complete Project Execution Guide

This guide connects the whole project in easy steps: how a browser request reaches the database, how GitHub Actions builds and deploys the app, how QA is promoted to production, and where monitoring fits.

Commands and examples use placeholders. Replace them on your own machine. This guide contains no personal details, AWS account identifiers, live domains, passwords, tokens, role ARNs, or private key content.

## 1. First understand the project

The project has three application parts:

- **Frontend:** React page shown in the browser.
- **Backend:** Node.js and Express API.
- **Database:** MySQL stores user records.

Amazon EKS runs the backend and database as Kubernetes workloads. An AWS Application Load Balancer (ALB) receives browser traffic. GitHub Actions builds and scans the Docker image, then deploys it to QA. A separate production workflow promotes the same QA image.

~~~mermaid
flowchart LR
  User[Browser] -->|HTTPS request| ALB[Application Load Balancer]
  ALB --> Ingress[Kubernetes Ingress]
  Ingress --> AppSvc[App ClusterIP Service]
  AppSvc --> App[Node.js and Express Pod]
  App -->|SQL query| DbSvc[MySQL Service]
  DbSvc --> Db[MySQL StatefulSet]
  Db --> PVC[EBS persistent volume]
  App -. reads config from .-> K8sSecret[Kubernetes Secret]
  ESO[External Secrets Operator] -->|syncs secret| K8sSecret
  ESO --> SM[AWS Secrets Manager]
  GitHub[GitHub Actions] -->|OIDC temporary AWS access| EKS[Amazon EKS]
  GitHub -->|build, scan, publish image| Registry[Container registry]
  Alloy[Grafana Alloy] -->|logs| Loki[Loki]
  Alloy -->|metrics| Prometheus[Prometheus]
  Grafana[Grafana] --> Loki
  Grafana --> Prometheus
~~~

### What happens when someone opens the app

1. Browser requests the application address.
2. DNS points the address to the AWS ALB.
3. ALB uses the Ingress rules to send the request to the app Service.
4. The Service selects a healthy Node.js Pod.
5. Express returns the React page and static files.

### What happens when someone adds a user

1. The browser sends a same-origin request to the Express API at /api/users.
2. Express reads the request fields and runs a MySQL insert.
3. The app connects to the MySQL Service using the environment variables in its Pod.
4. MySQL writes the record to its data directory, which is mounted from a persistent EBS volume.
5. Express returns a response to the browser.

The API also defines routes to list, update, and delete users. In the checked UI, list and add are connected; the visible Edit/Delete buttons do not have working handlers. The app has no authentication or authorization. Use synthetic records and do not treat it as a secure identity system.

## 2. Know what the repository does and does not create

The repository contains:

- React and Express source code.
- Dockerfile for building the combined app image.
- QA and production Kubernetes manifests.
- MySQL StatefulSets and Services.
- EBS gp3 StorageClass.
- ExternalSecret and SecretStore definitions.
- QA and production GitHub Actions workflows.
- Prometheus, Loki, Alloy, Grafana values and installer under Monitoring/.

The repository does **not** provision the AWS account, VPC, EKS cluster, node groups, EBS CSI driver, AWS Load Balancer Controller, External Secrets Operator, GitHub OIDC provider, DNS zone, ACM certificate, or required GitHub secret values. Those must be prepared in AWS/GitHub first.

There is no Terraform/CloudFormation for cluster creation. Cluster creation settings shown elsewhere are examples only, not a tested standard for this project.

## 3. Prepare your workstation and account

You need Git, Docker, AWS CLI v2, kubectl, Helm, and access to the target AWS account and EKS cluster. Install eksctl only if you plan to create a new cluster.

Authenticate using an approved method such as IAM Identity Center/SSO. Avoid long-lived IAM user keys. Confirm the AWS profile and Kubernetes context locally:

~~~bash
aws sts get-caller-identity
aws eks update-kubeconfig --region <AWS_REGION> --name <CLUSTER_NAME>
kubectl config current-context
kubectl get nodes
~~~

Do not paste identity output into a public issue or documentation.

Before app deployment, an administrator must prepare:

1. EKS cluster networking and node capacity.
2. EBS CSI driver and the ebs-sc StorageClass.
3. AWS Load Balancer Controller and its IAM permissions.
4. External Secrets Operator and its CRDs.
5. Environment service accounts and narrowly scoped IAM trust for ESO.
6. EKS access mapping/RBAC for the GitHub deployment role.
7. QA and production namespaces.
8. Registry pull Secret named regcred in each namespace.
9. AWS Secrets Manager entries for QA and production.
10. DNS/ACM configuration if the app will use an Internet-facing Ingress.

These steps are account-side prerequisites; the GitHub workflow does not create them.

## 4. Run the app locally with Docker

The Dockerfile builds the React client, adds it to the server image, and starts Express on port 5000. The repository has no Docker Compose file, so run MySQL as a separate container.

Create an ignored local .env.local file. Replace the placeholders on your machine; never commit this file:

~~~dotenv
MYSQL_ROOT_PASSWORD=<LOCAL_ONLY_ROOT_PASSWORD>
MYSQL_DATABASE=<LOCAL_DATABASE_NAME>
MYSQL_USER=<LOCAL_DATABASE_USER>
MYSQL_PASSWORD=<LOCAL_ONLY_DATABASE_PASSWORD>
DB_HOST=user-mysql
DB_NAME=<LOCAL_DATABASE_NAME>
DB_USER=<LOCAL_DATABASE_USER>
DB_PASSWORD=<LOCAL_ONLY_DATABASE_PASSWORD>
~~~

Create a Docker network, start MySQL with a named data volume, build the image from the repository root, then start the app:

~~~bash
docker network create user-mgmt
docker volume create user-mysql-data
docker run -d --name user-mysql --network user-mgmt --env-file .env.local -v user-mysql-data:/var/lib/mysql mysql:8.0
docker build -t user-management:local .
docker run --rm --name user-management --network user-mgmt --env-file .env.local -p 5000:5000 user-management:local
~~~

Wait until MySQL has initialized before starting the app. Then open localhost:5000 in a browser or query the API:

~~~bash
curl http://localhost:5000/api/users
~~~

The server creates the users table when it starts. Keep local data synthetic. The server source has fallback database defaults; always provide explicit local settings rather than relying on those defaults.

## 5. Build the AWS and Kubernetes foundation

Use the AWS/Kubernetes administrator process for your account. At a high level, connect the pieces in this order:

1. Create or select the VPC and subnets for EKS nodes and the ALB.
2. Create/select the EKS cluster and node group.
3. Install EBS CSI. Confirm it can create gp3 volumes.
4. Apply the shared StorageClass:

~~~bash
kubectl apply -f k8-manifest/shared/storage/Storage-Class.yaml
~~~

5. Install AWS Load Balancer Controller and confirm its IAM permissions and subnet discovery.
6. Install External Secrets Operator and CRDs.
7. Create the qa and prod namespaces.
8. Configure ESO service-account trust to read only the intended environment secret.
9. Configure GitHub OIDC. Create separate deployment roles for QA and production. The production trust example is main-branch scoped; the QA workflow expects its own role, but a QA trust policy is not included in the repository.
10. Map the workflow roles into EKS with only the namespace permissions they require.

### GitHub Actions settings

In the repository's Actions settings, configure the following names. Enter real values only in the protected GitHub settings; never put them in this document or a YAML file:

- Repository secrets used by QA: AWS_ROLE_TO_ASSUME, DOCKERHUB_TOKEN, SONAR_TOKEN, and SONAR_HOST_URL.
- Repository secrets used by production: AWS_ROLE_TO_ASSUME_PROD and DOCKERHUB_TOKEN.
- Repository variable: DOCKERHUB_USERNAME.
- GITHUB_TOKEN is created by GitHub Actions for the workflow. Do not paste a personal token into the workflow.

The production workflow references an Environment named production. Configure required reviewers/protection rules in GitHub settings if approval is part of your release process.
Do not use a cluster-admin role for application deployment.

## 6. Connect AWS Secrets Manager to Kubernetes

The manifests expect separate secret records for QA and production. Each record must contain the properties referenced by the ExternalSecret files: database name, app username, app password, root password, and connection URL.

The flow is:

1. Values are stored in AWS Secrets Manager.
2. ESO uses its Kubernetes service account and AWS role to read the environment's secret.
3. SecretStore tells ESO which AWS provider and region to use.
4. ExternalSecret maps the named properties into a Kubernetes Secret called mysql-secret.
5. MySQL and the app read that Kubernetes Secret when their Pods start.

Apply the ExternalSecret resources only after ESO and service-account IAM trust are ready:

~~~bash
kubectl apply -f k8-manifest/qa/external-secrets/ -n qa
kubectl apply -f k8-manifest/prod/external-secrets/ -n prod
kubectl get secretstore,externalsecret -n qa
kubectl get secretstore,externalsecret -n prod
kubectl get secret mysql-secret -n qa
kubectl get secret mysql-secret -n prod
~~~

These commands show Secret metadata/status only. Never request YAML/JSON output or decode the Secret.

## 7. Start the database tier

Each environment has its own MySQL StatefulSet and headless Service. The StatefulSet creates a 5 GiB claim using ebs-sc and mounts it at /var/lib/mysql.

Create the environment-specific Secret first, then apply the database files:

~~~bash
kubectl apply -f k8-manifest/qa/database/ -n qa
kubectl rollout status statefulset/mysql -n qa --timeout=300s
kubectl get pods,pvc -n qa

kubectl apply -f k8-manifest/prod/database/ -n prod
kubectl rollout status statefulset/mysql -n prod --timeout=300s
kubectl get pods,pvc -n prod
~~~

Checkpoint: MySQL Pod should be Ready and its PVC Bound before expecting the app to connect. One replica is configured; EBS persistence does not replace backups or provide database high availability.

## 8. Prepare the app network and image pull access

The app Deployment listens on port 5000. The app Service is ClusterIP, so it is reachable inside Kubernetes but not directly from the public internet. The Ingress and ALB provide the external route.

The Deployment references regcred to pull the image. Create this Kubernetes Secret separately in both qa and prod using an approved registry credential workflow. Do not place a token in YAML, this guide, or shell history.

Before applying each Ingress:

- Replace the account-specific ACM reference and example host in your local manifest with your own.
- Confirm the certificate is issued in the cluster's region and covers the host.
- Confirm ALB subnets and controller permissions are ready.
- Understand that the app Ingress is internet-facing and the app has no login/authentication.

The app Service connects to MySQL using DB_HOST=mysql. Since app and database are in the same namespace, Kubernetes DNS resolves the mysql Service name.

## 9. Deploy and validate QA

The QA workflow runs on pushes to the qa branch when client/server files or the QA workflow change. It does not run for every file change: Dockerfile-only and Kubernetes manifest-only changes are outside the current path filter.

Before QA CI can deploy, bootstrap the namespace, registry Secret, ESO/DB Secret, StorageClass, and MySQL. The workflow itself applies only the QA app directory.

### What the QA workflow does

1. Checks out the source.
2. Runs Gitleaks and Checkov scans.
3. Runs Trivy scans on client/server filesystems.
4. Runs available npm lint/test scripts and SonarQube analysis.
5. Builds the app Docker image.
6. Scans the image and generates source/image SBOM reports.
7. Pushes the immutable commit-SHA image and a latest tag to the registry.
8. Updates the QA Deployment manifest to use the commit-SHA image.
9. Assumes the QA AWS role through GitHub OIDC.
10. Applies k8-manifest/qa/nodejs and waits for the Deployment rollout.

Some scans are report-only, and lint/test steps can continue after failure. Read artifacts and logs; a green workflow is not proof that no security findings exist.

Watch the GitHub Actions run, then validate the cluster:

~~~bash
kubectl get pods,services,ingress -n qa
kubectl rollout status deployment/nodejs-app -n qa --timeout=180s
kubectl logs deployment/nodejs-app -n qa --tail=100
kubectl get events -n qa --sort-by=.lastTimestamp
~~~

Review logs before sharing them. Do not expose environment values, database URLs, Secret contents, or real user records.

## 10. Promote the tested image to production

Production does not rebuild a different image. The production workflow reads the image SHA from the QA branch, checks that it is immutable, copies/tags that exact image for production, updates the prod manifest, and deploys the pinned manifest revision.

1. Confirm the QA version passed review and is the SHA recorded in the QA Deployment manifest.
2. Confirm main has the reviewed production Kubernetes files.
3. Configure GitHub production environment protections/reviewers if a human approval is expected. The workflow references an environment, but GitHub settings determine whether approvals are required.
4. Start the production workflow manually or change a path included by its main-branch trigger.
5. Review the workflow's resolved image and production deployment.
6. Check the production rollout:

~~~bash
kubectl get pods,services,ingress -n prod
kubectl rollout status deployment/nodejs-app -n prod --timeout=180s
kubectl get statefulset,pvc -n prod
kubectl get events -n prod --sort-by=.lastTimestamp
~~~

The production workflow applies database and app directories. It does not apply the ExternalSecret directory or shared StorageClass, so those must already be ready.

## 11. Connect monitoring to the running workloads

Monitoring/ contains Helm values for Prometheus, Loki, Alloy, Grafana, an S3 policy, and a PowerShell installer. The intended flow is:

1. Prometheus collects cluster metrics and stores them on EBS.
2. Alloy discovers selected Pods and sends logs to Loki.
3. Alloy also sends metrics to Prometheus.
4. Loki stores log chunks in S3 and uses EBS for its write-ahead log.
5. Grafana queries Prometheus and Loki so you can view metrics and logs together.

**Do not run Monitoring/deploy.ps1 or publish/use the current Grafana settings unchanged.** The committed files have a hard-coded Grafana admin credential, and the installer prints it. Rotate it before use. Grafana is configured with an internet-facing HTTP Ingress, Loki authentication is disabled, and S3 access is attached to the EKS node role. Secure these first.

There is also a namespace mismatch: the installer targets prod, while Alloy's discovery is set to qa and Prometheus selectors include monitoring and qa. Choose the environment and make every namespace selector agree before installation. The installer also patches files in place; review the diff afterward.

After correcting secrets, network exposure, IAM, bucket controls, and namespace settings, install the pinned chart versions as documented in the [Observability Runbook](observability-runbook.md). Verify the actual Services before port-forwarding:

~~~bash
helm list -n monitoring
kubectl get pods,services,pvc,ingress -n monitoring
kubectl logs -n monitoring -l app.kubernetes.io/name=alloy --tail=100
kubectl port-forward -n monitoring svc/grafana 3000:80
~~~

No Tempo configuration or tracing instrumentation was found, so distributed tracing is not part of the verified execution flow.

## 12. Roll back an application release

For an immediate app rollback, inspect and undo the latest Deployment revision:

~~~bash
kubectl rollout history deployment/nodejs-app -n qa
kubectl rollout undo deployment/nodejs-app -n qa
kubectl rollout status deployment/nodejs-app -n qa --timeout=180s
~~~

Use prod instead of qa for production. Then restore the known-good immutable image in Git through the normal reviewed workflow. A kubectl-only rollback creates a difference between Git and the cluster. Deployment rollback does not restore database data or undo a schema change.

## 13. Clean up and control cost

Before cleanup, confirm the AWS profile and Kubernetes context. Decide what database records, dashboards, and logs must be preserved.

1. Export or back up any data you need.
2. Remove Ingress resources and verify their ALBs/target groups are gone.
3. Inspect PVCs/PVs and reclaim policies. EBS volumes may remain and cost money after Pods stop.
4. Uninstall monitoring Helm releases only if the namespace is not shared.
5. Keep or remove Loki S3 data based on retention/backup requirements.
6. Remove IAM policies only after checking other workloads do not use them.
7. Delete the EKS cluster last, after reviewing VPC/NAT, ALB, EBS, and S3 resources.

Useful inventory commands:

~~~bash
kubectl get ingress -A
kubectl get pvc -A
kubectl get pv
helm list -A
aws eks list-clusters --region <AWS_REGION>
~~~

Do not use force/recursive deletion until resource ownership, backups, and dependencies are clear.

## 14. Troubleshooting in execution order

| Problem | Check this first |
|---|---|
| GitHub workflow cannot assume AWS role | OIDC provider, trust branch/subject, role name configured in GitHub, EKS access mapping |
| ESO cannot create mysql-secret | ESO Pod/CRDs, service account, IAM trust, secret identifier/property names, AWS region |
| MySQL PVC stays Pending | EBS CSI, ebs-sc, AZ placement, available EBS quota |
| MySQL Pod is not Ready | Secret exists before startup, MySQL logs/events, PVC binding |
| App has ImagePullBackOff | regcred in the same namespace and image tag exists |
| App cannot connect to database | mysql Service/endpoints, same namespace, DB_HOST=mysql, Secret key references |
| ALB Ingress has no address | Load Balancer Controller, subnet tags, IAM permissions, certificate, Ingress events |
| QA deploy works but production fails | prod namespace prerequisites, production OIDC role, mysql-secret, registry Secret |
| No logs/metrics in Grafana | Alloy namespace selection, Loki/Prometheus readiness, data source, current namespace mismatch |

## 15. Security reminders

- Do not include personal information, passwords, AWS keys, account IDs, private key content, or real hostnames in portfolio documentation.
- A Grafana admin credential is hard-coded in committed monitoring files and printed by the installer. Rotate it before use; removing it from the latest file does not remove old Git history.
- The sample app has no authentication/authorization and stores names/emails; use only synthetic data.
- Never display Kubernetes Secret values or paste raw AWS identity/role output into public issues.
- Keep Grafana private and Loki internal unless you have added appropriate authentication, TLS, and network restrictions.
- Review scan reports; the current workflow has non-blocking scans/tests.
