# Observability Runbook

This runbook reflects the committed Monitoring folder on current main. It describes the checked-in settings and install flow, then lists security/correctness blockers. It contains no account-specific values, hostnames, passwords, tokens, or private key material.

## Repository files

~~~text
Monitoring/
├── 01-prometheus-values.yaml
├── 02-loki-values.yaml
├── 03-alloy-values.yaml
├── 04-grafana-values.yaml
├── 05-loki-s3-iam-policy.json
└── deploy.ps1
~~~

## Verified configuration

| Component | Committed settings |
|---|---|
| kube-prometheus-stack | Chart 67.4.0; Grafana disabled in this release; Prometheus and Alertmanager enabled |
| Prometheus | 15-day or 10 GB retention; remote-write receiver enabled; 20 GiB EBS claim using ebs-sc |
| Alertmanager | Enabled with a 2 GiB EBS claim |
| Node Exporter / kube-state-metrics | Enabled |
| Loki | Chart 6.29.0; single-binary; authentication disabled; 30-day retention; 10 GiB WAL claim; S3 object storage |
| Grafana Alloy | Chart 0.12.0; Kubernetes API log collection and Prometheus remote-write |
| Grafana | Chart 8.10.4; separate release; 5 GiB persistence; Ingress enabled |
| S3 policy | Bucket-scoped object read/write/delete and bucket list/location actions |
| Tracing | No Tempo, OpenTelemetry instrumentation, trace pipeline, or Tempo datasource found |

These are repository values, not proof of what is running in AWS.

## Data flow

- Alloy discovers Pods in qa, labels streams with Kubernetes metadata, and sends logs to the Loki gateway.
- Alloy also discovers QA metrics and remote-writes them to Prometheus in monitoring.
- Prometheus scrapes selected Kubernetes targets; its selectors include monitoring and qa.
- Loki stores chunks in S3 and uses an EBS-backed claim for its write-ahead log.
- Grafana is a separate Helm release with Prometheus/Loki data sources.

The installer targets prod for the app namespace while Alloy discovers qa. Those settings disagree, so production logs/metrics will not be collected as the installer suggests.

## Security blockers

**Rotate the Grafana admin credential before using this stack.** A hard-coded credential is present in both the Grafana values and installer. The installer creates a Kubernetes Secret from a literal, decodes the Secret, and prints the password. The value is omitted here. Since it is committed, changing the latest file does not erase Git history; rotate it and review history cleanup before any public release.

Also fix these issues before deployment:

1. Grafana Ingress is Internet-facing HTTP on port 80; the inspected values have no TLS configuration. Restrict access or make it internal and enable HTTPS.
2. Loki authentication is disabled. Keep Loki and its gateway internal.
3. The installer attaches Loki S3 access to the EKS node role. Prefer a dedicated workload IAM role/IRSA scoped to this bucket and workload.
4. Public-access blocking and lifecycle setup are in the bucket-creation branch. For an existing bucket, verify those controls separately.
5. The installer does not configure S3 server-side encryption. Confirm encryption and other required bucket controls yourself.
6. The installer patches bucket/region values into YAML and JSON in place. Review diffs and never commit account IDs, bucket names, role names, or credentials.
7. The PowerShell installer passes a Linux-style /dev/stdin path to AWS CLI for lifecycle configuration. Verify in the actual Windows shell; use a protected temporary JSON file if needed.
8. Review Grafana health-check and ALB annotations against the chart/controller versions you install.

Do not run deploy.ps1 unchanged. Never print Secret data, decoded credentials, AWS identity output, or sensitive log records.

## Installer sequence

After remediation, deploy.ps1 is intended to check local tools/context, ask for confirmation, create monitoring and application namespaces, create the Grafana Secret, prepare an S3 bucket/lifecycle, patch and attach an IAM policy, add Helm repositories, install the AWS Load Balancer Controller if missing, and install/upgrade Prometheus, Loki, Alloy, and Grafana with pinned chart versions.

Its final section displays Pod/Ingress state and prints the Grafana password. Remove the password-output behavior. Align the app namespace with Alloy and Prometheus selectors before trusting telemetry.

## Safe deployment preparation

### AWS and cluster

Use an approved AWS identity and verify the intended profile, region, and EKS context locally. Replace the installer's fixed cluster/region/role/bucket settings locally; do not copy real values into docs or public tickets.

Confirm the cluster has EBS CSI and the ebs-sc StorageClass, AWS Load Balancer Controller, enough node capacity/EBS quota, and an approved private Grafana access path.

### S3 and IAM

Use a dedicated Loki bucket. Verify public-access blocking, lifecycle, encryption, region, and ownership for existing as well as newly created buckets. Do not assume the script secured a pre-existing bucket.

The policy is bucket-scoped and includes object read/write/delete plus bucket list/location actions. Review whether all actions are needed for your Loki/compactor configuration. Prefer a dedicated workload identity over node-role permissions. Do not configure static AWS keys in Loki, Alloy, or Kubernetes.

### Namespace alignment

Choose qa or prod, then align:
- Application namespace created by the installer.
- Namespace selectors in 01-prometheus-values.yaml.
- Kubernetes discovery namespaces in 03-alloy-values.yaml.
- Any app ServiceMonitor/PodMonitor resources.

Currently Alloy discovers qa while the installer variable named QA_NS is set to prod. Correct this before installing.

### Grafana credential and network

Remove the literal password from 04-grafana-values.yaml and deploy.ps1. Source the replacement through an approved secret manager/External Secrets workflow and configure Helm to reference the Secret. Remove commands that decode or print it. Rotate the committed credential before any use.

Check Secret existence without displaying data:

~~~bash
kubectl get secret grafana-admin-secret -n monitoring
~~~

Disable public Grafana access or restrict it to a trusted network. If Ingress is needed, configure an issued TLS certificate, authentication, and network rules. Keep Loki's unauthenticated gateway internal.

### Helm install/upgrade

Review the pinned chart versions and corrected values before applying. These PowerShell commands assume secrets, IAM, bucket, and namespace have already been prepared:

~~~powershell
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add eks https://aws.github.io/eks-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack --namespace monitoring --values Monitoring/01-prometheus-values.yaml --version 67.4.0 --wait --timeout 10m
helm upgrade --install loki grafana/loki --namespace monitoring --values Monitoring/02-loki-values.yaml --version 6.29.0 --wait --timeout 10m
helm upgrade --install alloy grafana/alloy --namespace monitoring --values Monitoring/03-alloy-values.yaml --version 0.12.0 --wait --timeout 10m
helm upgrade --install grafana grafana/grafana --namespace monitoring --values Monitoring/04-grafana-values.yaml --version 8.10.4 --wait --timeout 10m
~~~

Install AWS Load Balancer Controller separately only if needed. Do not blindly attach policy to the node role.

## Validate privately

~~~bash
helm list -n monitoring
kubectl get pods,services,pvc,ingress -n monitoring
kubectl get pods -n qa
kubectl get pods -n prod
~~~

Port-forward Grafana locally rather than opening a public dashboard:

~~~bash
kubectl port-forward -n monitoring svc/grafana 3000:80
~~~

Confirm Grafana's Prometheus and Loki data sources are healthy. Inspect Prometheus targets and Alloy endpoints. Check Alloy status and logs, but redact operational details before sharing:

~~~bash
kubectl get pods -n monitoring -l app.kubernetes.io/name=alloy
kubectl logs -n monitoring -l app.kubernetes.io/name=alloy --tail=100
~~~

In Grafana Explore, confirm namespace labels match the intended environment. Use synthetic data; do not share logs containing real user details.

## Troubleshooting

| Symptom | Checks |
|---|---|
| No QA logs | Alloy Pod, discovery namespace, Loki gateway DNS, Loki readiness. |
| Prod logs/metrics missing | Align installer target namespace with Alloy and Prometheus selectors; current Alloy values target QA. |
| Loki write failures | Loki readiness, Alloy endpoint, internal service DNS, network. |
| No Alloy metrics in Prometheus | Remote-write receiver, service DNS, Alloy health, Prometheus readiness. |
| PVC Pending | ebs-sc, EBS CSI, AZ placement, EBS quota. |
| Grafana is publicly reachable | Remove/restrict Ingress and check ALB scheme/listeners. |
| Grafana login fails | Rotate/recreate through secret manager; do not print Secret data. |
| Installer fails on S3 lifecycle | Check PowerShell/AWS CLI handling of /dev/stdin; use a protected temporary JSON file. |

## Retention, cleanup, and cost

Prometheus values specify 15 days or 10 GB. Loki specifies 30 days; the installer configures a 35-day S3 lifecycle when it creates a new bucket. Verify live Loki compactor behavior and S3 lifecycle; expiration is not immediate deletion.

Prometheus, Alertmanager, Loki, and Grafana request EBS claims. Before uninstalling, export dashboards/data, inspect S3 retention/backups, inspect PV reclaim policies and orphaned EBS volumes, and confirm the namespace is not shared. Delete buckets or IAM resources only after checking dependencies. EBS, ALBs, S3 storage/requests, and EKS nodes can continue to incur cost after Pods stop.