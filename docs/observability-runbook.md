# Observability Runbook

## What exists

The committed main tree has no monitoring manifests. A local, untracked Monitoring folder existed and contained Prometheus, Loki, Grafana Alloy, Grafana values, a PowerShell installer, and a Loki S3 IAM policy. A clean clone does not contain it unless it is deliberately sanitized and added.

No Tempo chart, manifests, trace pipeline, OpenTelemetry instrumentation, or datasource were found. Distributed tracing is not verified or implemented in the inspected files.

## Local settings observed

| Component | File settings observed locally |
|---|---|
| Prometheus stack | Chart 67.4.0; 15-day/10 GB retention; 20 GiB EBS claim |
| Alertmanager | Enabled; 2 GiB EBS claim |
| Loki | Chart 6.29.0; single-binary, S3 chunks, 30-day retention, 10 GiB WAL claim |
| Alloy | Chart 0.12.0; discovers QA Pods for logs and metrics |
| Grafana | Chart 8.10.4; intended to use Kubernetes Secret for admin credential |

These are file settings, not proof of live deployment or chart versions.

## Blockers before use

Do not run or publish the local folder unchanged:

1. The installer contains a hard-coded Grafana admin password and prints credential material. Treat it as exposed: rotate it, remove the literal/output code, and use an approved secret store. No value is reproduced here.
2. Grafana Ingress is Internet-facing HTTP port 80 without TLS in inspected values. Restrict access and configure TLS before deployment.
3. The installer variable named for QA is set to prod, while Alloy discovers only qa Pods; Prometheus selectors also include monitoring and qa. Align target namespaces.
4. Loki S3 permissions are attached to the EKS node role by the installer. Prefer a dedicated workload role/IRSA limited to the required bucket/actions.
5. Loki authentication is disabled. Keep its gateway internal.
6. The installer patches bucket/region values in files. Review diffs and never commit account-specific bucket, role, or credential values.

Treat the local stack as an unaudited draft until corrected.

## Intended flow

Prometheus scrapes Kubernetes targets and retains metrics on EBS. Alloy discovers selected Pods, adds Kubernetes metadata labels, forwards logs to the in-cluster Loki gateway, and remote-writes metrics to Prometheus. Loki stores chunks in S3 and uses an EBS claim for its write-ahead log. Grafana should query internal Prometheus and Loki services.

The checked local Alloy values target QA, but the installer targets prod, so production collection will not match intended selection until corrected.

## Prepare safely

The installer expects AWS CLI, kubectl, Helm, a valid EKS context, namespace/Helm/IAM permissions, and an S3 bucket. Before using a corrected version:

- Review namespaces, chart versions, retention, PVC sizes, bucket ownership, and cost.
- Remove hard-coded secret/password output; source Grafana credential from Secrets Manager/ESO or approved secret handling.
- Restrict Grafana and enable TLS.
- Use a dedicated workload role for S3.
- Align QA/prod selectors.
- Review every file change made by installer patching.

Because the folder is untracked, a clean clone cannot run it.

## Verify privately

~~~bash
kubectl get pods,services,ingress,pvc -n monitoring
helm list -n monitoring
kubectl get svc -n monitoring
~~~

Use port-forwarding for local Grafana access. Discover the actual service name first:

~~~bash
kubectl port-forward -n monitoring svc/<GRAFANA_SERVICE> 3000:80
~~~

Choose the actual Prometheus Service from kubectl get svc and forward its service port. Confirm data sources are healthy. Avoid public dashboards without authentication and network restrictions.

Inspect Alloy status/logs, reviewing and redacting output before sharing:

~~~bash
kubectl get pods -n monitoring -l app.kubernetes.io/name=alloy
kubectl logs -n monitoring -l app.kubernetes.io/name=alloy --tail=100
~~~

Use Grafana Explore to inspect namespace, pod, container, and app labels. Confirm they match the intended environment. Do not expose logs or real user data in screenshots.

## Retention and cleanup

Local Prometheus values specify 15 days or 10 GB. Loki specifies 30 days and the installer configures 35-day S3 lifecycle expiry. Prometheus, Alertmanager, and Loki request EBS claims. Verify live Helm values, Loki compactor behavior, S3 lifecycle, and PV reclaim policy before assuming data is deleted.

Before uninstalling, export dashboards and preserve required data. Check S3 retention/backups, reclaim policies, and orphaned EBS volumes. Remove releases only if the namespace is not shared. Delete S3 or IAM resources only after checking ownership/dependencies. EBS, ALBs, S3 storage/requests, and EKS nodes can keep incurring charges after workloads stop.
