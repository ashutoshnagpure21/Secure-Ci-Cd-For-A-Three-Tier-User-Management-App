# IAM Roles, Trust Policies, and Permissions

This guide explains which AWS roles the project needs, who is allowed to use each role, and what each role is allowed to do. The examples use placeholders; no account IDs, role ARNs, credentials, tokens, or private details are included.

## 1. Trust policy and permission policy: the simple difference

Think of an AWS role as a locked room:

- **Trust policy:** who is allowed to enter the room and use the role.
- **Permission policy:** what that role is allowed to do after it enters.

A trust policy does not grant AWS service permissions by itself. A permission policy does not decide who may assume the role. Both must be correct.

For Kubernetes, there is one more step: after AWS recognizes an IAM role, EKS must allow that role to talk to the Kubernetes API. EKS access entries or Kubernetes RBAC provide that cluster access. This is separate from IAM permission to call AWS APIs.

## 2. Role and policy map in this repository

| Caller / role purpose | Trust configuration found | Permission configuration found | What it is for |
|---|---|---|---|
| GitHub Actions QA deployment role | Not included in the tracked policy files | QA workflow expects an AWS role setting; its complete IAM permission policy is not included | Lets the QA workflow obtain short-lived AWS credentials and deploy to EKS |
| GitHub Actions production deployment role | Production GitHub OIDC trust policy is included; it is restricted to the repository's main branch | Production EKS policy grants eks:DescribeCluster for one cluster | Lets the production workflow configure kubectl. Kubernetes access must also be granted through EKS access/RBAC |
| External Secrets Operator QA role | Trust policy/service-account role binding not included | QA ESO policy allows Secrets Manager GetSecretValue and DescribeSecret for its configured QA secret | Lets the QA ESO service account read QA database configuration |
| External Secrets Operator production role | Trust policy/service-account role binding not included | Production ESO policy allows Secrets Manager GetSecretValue and DescribeSecret for its configured production secret | Lets the production ESO service account read production database configuration |
| AWS Load Balancer Controller role | No trust policy or role binding included with the policy file | iam_policy.json contains controller permissions for ELB, EC2, ACM and related integrations | Lets the controller create and update ALBs and target groups for Kubernetes Ingress |
| Loki S3 access | No dedicated workload trust policy is included | Monitoring/05-loki-s3-iam-policy.json grants S3 object read/write/delete and bucket list/location actions for the configured bucket | Lets Loki store and manage log chunks in S3 |

This table describes the tracked files and workflow references. Role creation, policy attachment, EKS access mappings, and some service-account bindings are account-side setup, not fully managed by this repository.

## 3. GitHub Actions uses OIDC

The GitHub workflows request an OIDC token and AWS STS exchanges it for temporary role credentials. This avoids storing long-lived AWS access keys in GitHub.

The intended flow is:

1. A push or manual run starts the appropriate GitHub Actions workflow.
2. The workflow requests a short-lived token from GitHub's OIDC provider.
3. AWS checks the role trust policy: the token audience and repository/branch subject must match.
4. If the trust conditions match, AWS issues temporary credentials for that role.
5. The workflow calls EKS to fetch cluster connection details.
6. EKS then checks whether that IAM role is mapped to Kubernetes and what Kubernetes actions it may perform.
7. The workflow applies the environment's manifests.

### Production trust policy

A production trust policy exists in k8-manifest/prod/policy/github-oidc-trust-prod.json. It trusts GitHub's OIDC provider, expects the AWS STS audience, and restricts the subject to this repository's main branch.

The file contains account/repository-specific identifiers in the actual repository. Keep those values out of public documentation. If adapting the policy, verify the exact repository and subject in your own GitHub/AWS setup.

### QA trust policy

The QA workflow expects the AWS role setting AWS_ROLE_TO_ASSUME, but a matching QA GitHub OIDC trust policy is not present in the tracked policy directory. Create one in AWS and restrict the subject to the QA branch used by the workflow. Do not copy the production subject unchanged.

### Workflow settings

The workflows refer to role ARNs through GitHub settings:

- QA uses the repository secret named AWS_ROLE_TO_ASSUME.
- Production uses the repository secret named AWS_ROLE_TO_ASSUME_PROD.
- Both workflows use a Docker Hub token secret and a Docker Hub username variable.
- QA also uses SonarQube token and host URL secrets.
- GitHub's built-in GITHUB_TOKEN is supplied by Actions; do not replace it with a personal token.

Only the names are documented here. Store actual values in protected GitHub settings, never in YAML, logs, or README files.

## 4. GitHub role permissions and EKS access are different

The production policy file k8-manifest/prod/policy/eks-describe-cluster-prod-policy.json grants eks:DescribeCluster for the configured cluster. This AWS permission lets the workflow retrieve EKS cluster connection information.

It does **not** by itself give permission to create Kubernetes Deployments, Services, or Ingresses. The IAM role also needs to be recognized by EKS and granted Kubernetes permissions through an EKS access entry/policy association or Kubernetes RBAC. That mapping is not represented by the policy file.

The exact permissions should match the workflow's actions and namespaces. Do not give a deployment role cluster-admin access just to make a workflow pass. The QA workflow's matching IAM permission policy is not included in the repository and must be reviewed in AWS.

## 5. External Secrets Operator roles

The QA and production SecretStore resources refer to separate Kubernetes service accounts:

- QA service account: eso-qa-sa in namespace qa.
- Production service account: eso-prod-sa in namespace prod.

The permission files are:

- k8-manifest/qa/policy/eso-secrets-policy.json
- k8-manifest/prod/policy/eso-secrets-prod-policy.json

Each policy grants only two Secrets Manager read actions and scopes its Resource to an environment-specific secret ARN. The actual ARNs contain account-specific values; they are intentionally not reproduced here.

For each environment, the AWS role trust must match the correct EKS OIDC provider and the exact Kubernetes service-account subject. The controller must use that service account/role when reading the secret. The trust documents, service-account annotations/associations, and ESO installation are not included in the repository.

A safe design uses separate QA and production roles. That way, a QA workload cannot use the production secret role.

### Suggested trust-condition shape

This is a template to adapt, not a file currently supplied by the repository. Replace every placeholder locally:

~~~json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "<EKS_OIDC_PROVIDER_ARN>"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "<EKS_OIDC_ISSUER_HOSTPATH>:aud": "sts.amazonaws.com",
      "<EKS_OIDC_ISSUER_HOSTPATH>:sub": "system:serviceaccount:qa:eso-qa-sa"
    }
  }
}
~~~

For production, use the production namespace and production service account in the subject. Do not use a wildcard subject across namespaces or service accounts.

## 6. AWS Load Balancer Controller permissions

iam_policy.json is a controller policy, not an app policy. It includes permissions to:

- Discover VPCs, subnets, security groups, instances, and existing load balancer resources.
- Create/update ALBs, listeners, listener rules, target groups, and security-group rules.
- Register app targets and read ACM certificate information.
- Integrate with optional WAF and Shield features.

Some statements use broad Resource values and rely on tag conditions for specific operations. Review the policy against the AWS Load Balancer Controller version you actually install; use the matching official policy version and attach it only to the controller's identity.

The policy file alone does not create a role or establish trust. The repository does not contain a complete controller OIDC/IRSA role binding. Avoid giving these controller permissions to the application Pods.

## 7. Loki S3 access

Monitoring/05-loki-s3-iam-policy.json grants these actions:

- Object actions: s3:GetObject, s3:PutObject, and s3:DeleteObject.
- Bucket actions: s3:ListBucket and s3:GetBucketLocation.

The resources are scoped to a specific bucket and its objects in the checked file. The Monitoring installer currently attaches the policy to an EKS node role. That means other Pods using the same node identity may be able to inherit the S3 access.

Safer setup:

1. Create a dedicated IAM role for Loki.
2. Trust only the Loki Kubernetes service account using EKS OIDC/IRSA or the cluster's approved workload identity method.
3. Scope the policy to only the Loki bucket and required actions.
4. Configure Loki's service account to use that role.
5. Remove the S3 policy from the broad node role after confirming nothing else depends on it.

The Monitoring installer also contains account-specific role/bucket settings. Do not copy those values into documentation or public tickets.

## 8. How the roles connect to the project

~~~mermaid
flowchart TD
  GHA[GitHub Actions] -->|OIDC trust| DeployRole[QA or production deploy role]
  DeployRole -->|AWS API: describe cluster| EKS[Amazon EKS]
  DeployRole -->|EKS access entry or RBAC| K8sAPI[Kubernetes API]
  K8sAPI -->|apply manifests| App[App and database workloads]
  ESO[ESO service account] -->|workload identity trust| EsoRole[Environment-specific ESO role]
  EsoRole -->|secret read permissions| SM[AWS Secrets Manager]
  SM -->|secret sync| K8sSecret[Kubernetes Secret]
  LBC[AWS Load Balancer Controller] -->|controller role| ALB[AWS load balancer resources]
  Loki[Loki workload identity] -->|bucket-scoped S3 permissions| S3[S3 log bucket]
~~~

The app itself should not receive the GitHub deployment role, ESO role, Load Balancer Controller role, or Loki S3 role. Give each workload only the identity it needs.

## 9. Review checklist before enabling a role

For every role, check both sides:

### Trust

- Is the trusted principal the correct GitHub provider or EKS service account?
- Is the audience restricted to AWS STS?
- Is the branch/environment/namespace/service-account subject exact?
- Is any wildcard necessary? Remove it if not.
- Are QA and production separated?

### Permissions

- Are only required actions allowed?
- Are resource ARNs narrowed to the intended cluster, secret, or bucket?
- Are wildcard resources constrained by conditions/tags where required?
- Does the role grant only AWS permissions, or does it also need a separate EKS access entry/RBAC rule?
- Is the policy attached to the intended workload identity, rather than every node or application Pod?

### Repository safety

- Do not commit real account IDs, role ARNs, policy outputs, credentials, or secret values into examples.
- Review changes to policy JSON before applying.
- Rotate any credential that has been committed. Deleting it in a later commit does not erase Git history.

## 10. Safe verification and common errors

Use AWS/Kubernetes commands locally. Review their output before sharing; identity output can include account and role details.

~~~bash
aws sts get-caller-identity
kubectl auth can-i get pods -n qa
kubectl auth can-i create deployments -n qa
kubectl auth can-i create ingresses.networking.k8s.io -n qa
kubectl auth can-i create deployments -n prod
~~~

Common failures:

| Error | Meaning / first check |
|---|---|
| GitHub cannot assume role | OIDC provider, audience, branch subject, and role trust policy |
| AWS says eks:DescribeCluster is denied | IAM permission policy and target cluster resource |
| AWS identity works but kubectl is Unauthorized | EKS access entry, access policy association, or Kubernetes RBAC |
| ESO reports AccessDenied | Workload identity trust, service-account subject, secret ARN scope, and region |
| ALB creation is denied | Controller role identity and matching Load Balancer Controller policy |
| Loki cannot access S3 | Workload role association, bucket/object resource scope, and required S3 actions |

Do not debug by printing credentials or Kubernetes Secret data.

## 11. Verified gaps to close

The current repository contains permission policies for ESO, the AWS Load Balancer Controller, Loki S3, and production cluster description, plus a production GitHub OIDC trust policy. It does not contain:

- A QA GitHub OIDC trust policy.
- The full QA deployment IAM permission policy.
- EKS access entries or Kubernetes RBAC for deployment roles.
- ESO QA/production trust policies and complete service-account role bindings.
- A dedicated Load Balancer Controller trust/role binding.
- A dedicated Loki workload trust/role binding; the installer attaches S3 access to the node role.

These gaps must be completed and reviewed in AWS before treating a fresh environment as reproducible.