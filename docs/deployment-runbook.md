# Deployment Runbook

All examples use placeholders. This document contains no personal details, account IDs, hostnames, role ARNs, passwords, tokens, or private keys.

## 1. Prerequisites

Install Git, Docker, AWS CLI v2, kubectl, and Helm. eksctl is optional for creating a cluster. You need AWS/EKS access, a container registry, and DNS/ACM only if enabling public Ingress.

The repository has no cluster provisioning code or tested cluster sizing/network settings. This illustrative command creates billable resources; choose VPC/subnet design, endpoint access, version, node size, and budget first:

~~~bash
eksctl create cluster --name <CLUSTER_NAME> --region <AWS_REGION> --nodes 2 --node-type <INSTANCE_TYPE>
~~~

## 2. Clone and inspect

~~~bash
git clone https://github.com/<OWNER>/<REPOSITORY>.git
cd <REPOSITORY>
git switch main
~~~

QA delivery listens to qa; production promotion uses main. The local Monitoring folder is not included in a clean clone unless deliberately sanitized and added.

## 3. Local Docker

Dockerfile expects the repo root, builds the React client, installs server dependencies, and starts Express on port 5000. No Compose file is present; MySQL must be reachable separately.

Create an ignored local .env.local and replace placeholders on your machine. Never commit it:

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

Start the network, development volume, MySQL, and app:

~~~bash
docker network create user-mgmt
docker volume create user-mysql-data
docker run -d --name user-mysql --network user-mgmt --env-file .env.local -v user-mysql-data:/var/lib/mysql mysql:8.0
docker build -t user-management:local .
docker run --rm --name user-management --network user-mgmt --env-file .env.local -p 5000:5000 user-management:local
~~~

Wait for MySQL initialization before starting the app. Check logs without sharing secret-bearing environment output:

~~~bash
docker logs user-mysql
curl http://localhost:5000/api/users
~~~

Use synthetic records. Stop containers with docker stop user-management user-mysql. Remove the volume only when its data is disposable. Do not use production credentials locally.

## 4. Configure AWS/EKS

1. Authenticate using an approved method such as IAM Identity Center/SSO; avoid long-lived IAM user keys.
2. Select profile/region and check identity locally with aws sts get-caller-identity. Do not paste the result publicly.
3. Configure and verify kubectl:

~~~bash
aws eks update-kubeconfig --region <AWS_REGION> --name <CLUSTER_NAME>
kubectl config current-context
kubectl get nodes
~~~

4. Map the deployment role into EKS with namespace-scoped Kubernetes permissions. This is not defined in the repo.
5. Install/verify EBS CSI and AWS Load Balancer Controller. The shared StorageClass uses ebs-sc and ebs.csi.aws.com. ALB needs suitable subnet tags and controller IAM permissions.
6. Install/verify ESO and CRDs. Create service accounts and IAM trust referenced by manifests: eso-qa-sa and eso-prod-sa.
7. Create namespaces and the cluster-scoped StorageClass:

~~~bash
kubectl create namespace qa --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace prod --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f k8-manifest/shared/storage/Storage-Class.yaml
~~~

## 5. OIDC, registry, and Secrets Manager

### GitHub OIDC

- Register the GitHub OIDC provider if needed.
- Create separate QA/production roles, restricting trust to the intended repository and branch/environment. The tracked production example is main-scoped; QA trust policy is not included.
- Scope permissions to the intended EKS cluster and deployments. Do not use a cluster-admin role.
- Configure workflow settings in GitHub. Secret names include AWS_ROLE_TO_ASSUME, AWS_ROLE_TO_ASSUME_PROD, DOCKERHUB_TOKEN, SONAR_TOKEN, and SONAR_HOST_URL; Docker Hub username is a repository variable. Store values only in GitHub settings.
- Verify production Environment protection/reviewer rules; a workflow reference does not prove they are configured.
- Review hard-coded cluster name/region in workflow YAML for your environment.

### Registry pull Secret

Deployments expect regcred in each namespace. Create it from a protected local Docker config or approved secret manager; do not place credentials in YAML or shell history. Verify metadata only:

~~~bash
kubectl get secret regcred -n qa
kubectl get secret regcred -n prod
~~~

### Database secrets

Create distinct QA/production Secrets Manager entries matching identifiers and properties referenced by ExternalSecret files. Required values cover DB name, app username/password, root password, and connection URL. Use unique strong values per environment.

Tracked ESO policies contain account-specific resource ARNs. Replace them locally and scope to the intended secrets before use. Apply sync resources and check status without printing Secret values:

~~~bash
kubectl apply -f k8-manifest/qa/external-secrets/ -n qa
kubectl apply -f k8-manifest/prod/external-secrets/ -n prod
kubectl get secretstore,externalsecret -n qa
kubectl get secretstore,externalsecret -n prod
kubectl get secret mysql-secret -n qa
kubectl get secret mysql-secret -n prod
~~~

Never use kubectl get secret with yaml/json output or decode Secret data.

## 6. Ingress preparation

Replace account-specific ACM references and hosts locally with your own region/DNS values. Verify certificate status and hostname coverage; point DNS to the ALB after provisioning.

Ingress is Internet-facing. The API has no authentication; do not use real personal data or present it as a protected identity service.

## 7. Deploy database and app

ESO must sync the Secret before MySQL starts. Apply shared storage once, then database and app per environment:

~~~bash
kubectl apply -f k8-manifest/shared/storage/Storage-Class.yaml
kubectl apply -f k8-manifest/qa/database/ -n qa
kubectl rollout status statefulset/mysql -n qa --timeout=300s
kubectl apply -f k8-manifest/qa/nodejs/ -n qa
kubectl rollout status deployment/nodejs-app -n qa --timeout=180s

kubectl apply -f k8-manifest/prod/database/ -n prod
kubectl rollout status statefulset/mysql -n prod --timeout=300s
kubectl apply -f k8-manifest/prod/nodejs/ -n prod
kubectl rollout status deployment/nodejs-app -n prod --timeout=180s
~~~

QA workflow applies only the QA app directory. Production workflow applies production database and app folders, not ESO or shared StorageClass. Bootstrap these first.

## 8. CI/CD flow

**QA:** Push app changes to qa. Current path filter covers client, server, and QA workflow; Dockerfile-only/manifest-only changes do not trigger it. Review Gitleaks, Checkov, Trivy, npm, SonarQube reports. Some checks are report-only/soft-fail. Workflow builds/scans the image, uploads source/image SBOMs, publishes SHA and latest tags, updates the QA manifest, and deploys the QA app with OIDC.

**Production:** Ensure main has reviewed manifests and QA manifest references the intended immutable SHA. Dispatch the production workflow or make an included production path change. Review configured Environment protections. Workflow tags the same QA image for prod, updates manifest, and deploys from the pinned commit. It promotes the QA build rather than rebuilding it.

## 9. Validate safely

~~~bash
kubectl get pods,services,ingress -n qa
kubectl get pods,services,ingress -n prod
kubectl get statefulset,pvc -n qa
kubectl get statefulset,pvc -n prod
kubectl logs -n qa deployment/nodejs-app --tail=100
kubectl logs -n prod deployment/nodejs-app --tail=100
kubectl get events -n qa --sort-by=.lastTimestamp
kubectl get events -n prod --sort-by=.lastTimestamp
~~~

Review output before sharing. Do not print environment variables, Secret objects, connection URLs, or real user records.

## 10. Rollback

~~~bash
kubectl rollout history deployment/nodejs-app -n qa
kubectl rollout undo deployment/nodejs-app -n qa
kubectl rollout status deployment/nodejs-app -n qa --timeout=180s
~~~

Use prod instead of qa for production. This causes Git drift; revert the bad manifest change through the reviewed workflow and pin a known-good immutable image. Deployment history does not roll back database changes.

## 11. Troubleshooting

| Symptom | Checks |
|---|---|
| Secret missing / ESO not Ready | SecretStore/ExternalSecret status, namespace, IAM trust, region, identifier, property names. Never dump values. |
| MySQL Pod Pending | PVC, StorageClass, EBS CSI, AZ placement, quota, events. |
| MySQL fails startup | Secret exists before StatefulSet; required keys match. |
| App cannot connect | Same namespace, DB_HOST=mysql, Service/endpoints, Secret refs. |
| ImagePullBackOff | regcred in namespace, image tag, registry access. |
| Ingress has no address | Controller, subnet tags, IAM, class, certificate region, events. |
| OIDC fails | Provider, aud/sub conditions, branch/environment, role secret, workflow permissions. |
| Wrong prod image | Verify QA manifest SHA before dispatch. |
| Green CI with findings | Review artifacts; soft-fail/zero exit codes are not clean-scan proof. |

## 12. Cleanup and cost

Confirm AWS profile/account and kubectl context before cleanup. Decide whether database/log data must be retained.

1. Stop traffic and back up required database/log data.
2. Delete Ingress resources; verify ALBs and target groups are removed.
3. Inspect StatefulSets, PVC/PV, and reclaim policies. EBS may persist and bill after Pods stop.
4. Uninstall monitoring releases only after exporting required dashboards/data.
5. Delete S3 logs only after verifying retention/backups; lifecycle expiry is not immediate.
6. Detach IAM policies only after checking dependencies.
7. Delete EKS last, after checking shared VPC, NAT, EBS, ALB, and S3 resources.

Inventory helpers:

~~~bash
kubectl get ingress -A
kubectl get pvc -A
kubectl get pv
kubectl get svc -A
helm list -A
aws eks list-clusters --region <AWS_REGION>
~~~

Review ownership and billing before deletion. Avoid force/recursive deletion until backups and dependencies are verified.
