# Production Incident Report – Gunicorn Control Socket Permission Error

**Project:** End-to-End DevOps CI/CD Pipeline
**Environment:** Ubuntu WSL2, Docker, Minikube Kubernetes
**Namespace:** `devops-cicd`
**Application:** Flask + Gunicorn
**Incident:** Gunicorn control socket permission error
**Resolution:** Successfully deployed and initially verified
**Deployment Revision:** 11

---

## 1. Incident Summary

The production Flask application was generating Gunicorn control server permission errors.

The observed error was:

```text
[ERROR] Control server error:
[Errno 13] Permission denied: '/home/appuser'
```

The application was running as a non-root user named `appuser` (UID 999). Gunicorn attempted to access an optional control socket location under `/home/appuser`, but the corresponding home directory was not available.

## 2. Root Cause

Investigation identified the following:

- The Docker container ran as non-root user `appuser`.
- The container environment defined `HOME=/home/appuser`.
- The home directory was not created.
- Gunicorn 27.0.1 attempted to create or access its optional control socket.
- The operation failed because the expected directory was unavailable.

The application did not require this optional control socket for its normal operation.

## 3. Resolution Implemented

Updated `gunicorn.conf.py` with:

```python
# Disable optional Gunicorn control socket.
control_socket_disable = True
```

The configuration was validated using:

```bash
./.venv/bin/gunicorn --check-config --config gunicorn.conf.py app:app
```

Configuration validation completed successfully.

## 4. Git Version Control

The fix was committed and pushed to the main branch.

**Commit:**

```text
973c3ac fix: disable optional Gunicorn control socket
```

Only `gunicorn.conf.py` was intentionally changed.

## 5. Docker Validation

Built the candidate Docker image:

```text
end-to-end-devops-cicd:monitoring-v2-test
```

Validated:

- Gunicorn startup.
- Two worker processes.
- Non-root container execution.
- Application health endpoint.
- Readiness endpoint.
- Prometheus metrics endpoint.
- Container health status.
- Absence of the original permission error in the observed startup logs.

## 6. Kubernetes Pre-production Validation

Created an isolated test Deployment:

```text
devops-gunicorn-v2-test
```

The test application successfully passed:

- Kubernetes rollout.
- Pod readiness.
- Health endpoint.
- Readiness endpoint.
- Metrics endpoint.
- Non-root execution.
- Resource usage inspection.
- Kubernetes warning-event inspection.

The isolated test workload was kept separate from the production Deployment.

## 7. Production Deployment

Before deployment:

- Inspected the existing production Deployment.
- Checked Service endpoints.
- Captured the previous Deployment configuration as a reference.
- Recorded monitoring baselines.
- Confirmed the existing rollback revision.

Promoted the validated image using:

```bash
kubectl set image deployment/end-to-end-devops-cicd \
devops-app=end-to-end-devops-cicd:monitoring-v2-test \
-n devops-cicd
```

Verified the rollout:

```bash
kubectl rollout status deployment/end-to-end-devops-cicd \
-n devops-cicd --timeout=120s
```

Result:

```text
deployment successfully rolled out
```

## 8. Post-deployment Validation

### Kubernetes

- Production replicas: 2/2 Ready.
- Available replicas: 2.
- Updated replicas: 2.
- Both new production pods had zero restarts at the time of verification.
- Service endpoints pointed to the new production pods.

### Application endpoints

Both production pods returned HTTP 200 for:

| Endpoint | Result |
|---|---|
| `/health` | 200 |
| `/ready` | 200 |
| `/metrics` | 200 |

### Prometheus

The following targets were UP:

- Production pod 1: `10.244.0.146:5000`
- Production pod 2: `10.244.0.147:5000`
- Prometheus itself: `localhost:9090`

Flask scrape pool: 2/2 UP.

### Application metrics

| Metric | Before deployment | After deployment |
|---|---:|---:|
| Request rate | 0.3290 req/s | 0.3245 req/s |
| p95 latency | 4.75 ms | 4.75 ms |

The observed request rate and latency remained close to their pre-deployment baselines.

The HTTP status query returned status 200 only. The 5xx query returned no matching time series; this does not independently prove that the error count was zero.

### Logs

Both production pods were checked for:

- Permission denied.
- Control server error.
- Traceback.
- Error.

No matching log entries were found in the inspected 15-minute windows.

### Resource usage

| Workload | CPU | Memory |
|---|---:|---:|
| Production pod 1 | 1m | 55 MiB |
| Production pod 2 | 1m | 55 MiB |
| Grafana | 5m | 338 MiB |
| Prometheus | 4m | 117 MiB |

No obvious resource spike was observed.

## 9. Rollback Plan

Previous production revision: 10.

New production revision: 11.

Rollback command:

```bash
kubectl rollout undo deployment/end-to-end-devops-cicd \
-n devops-cicd --to-revision=10
```

The rollback command was documented but not executed because the new deployment passed the initial verification checks.

## 10. Final Outcome

**Outcome: Successfully resolved and initially verified.**

The Gunicorn control socket permission error was addressed by disabling the unnecessary optional control socket.

The validated image was promoted through a controlled Kubernetes rolling deployment.

Both production replicas passed the application endpoint checks, Prometheus monitoring was healthy, and no matching errors were found in the inspected logs.

## 11. Further Recommendations

1. Continue monitoring production logs.
2. Observe application performance over a longer period.
3. Perform controlled load testing.
4. Configure meaningful application alerts.
5. Add a deployment change-cause annotation for future releases.
6. Document and periodically test the rollback procedure.
7. Review whether the temporary test Deployment and test container can be safely removed after explicit approval.

**Engineering note:** Initial post-deployment verification does not guarantee performance under every workload. Continued monitoring and load testing are recommended before declaring long-term production stability.

## 12. Evidence Index

Screenshots are stored in the evidence/task-3-gunicorn directory.

### Application and Kubernetes verification

| Evidence | Description |
|---|---|
| [Incident resolution and production verification](evidence/task-3-gunicorn/incident-resolution-production-verification.png) | Incident resolution summary and production verification |
| [Production pods and Service endpoints](evidence/task-3-gunicorn/production-pods-service-endpoints.png) | Kubernetes pod and Service endpoint checks |
| [Application health endpoint](evidence/task-3-gunicorn/application-health-endpoint.png) | HTTP health endpoint response |
| [Application health and readiness checks](evidence/task-3-gunicorn/application-health-readiness-checks.png) | Health and readiness endpoint responses |
| [Production Deployment and resource verification](evidence/task-3-gunicorn/production-deployment-resource-verification.png) | Deployment status and workload resource checks |

### Prometheus and monitoring

| Evidence | Description |
|---|---|
| [Application Prometheus metrics](evidence/task-3-gunicorn/application-prometheus-metrics.png) | Application metrics endpoint and exported counters/histograms |
| [Prometheus target health](evidence/task-3-gunicorn/prometheus-target-health.png) | Prometheus scrape target health |
| [Prometheus HTTP status query](evidence/task-3-gunicorn/prometheus-http-status-query.png) | HTTP status metric query |
| [Prometheus request-rate query](evidence/task-3-gunicorn/prometheus-request-rate-query.png) | Request-rate query |
| [Prometheus p95 latency query](evidence/task-3-gunicorn/prometheus-p95-latency-query-1.png) | Query used to calculate p95 request latency |
| [Additional p95 latency query screenshot](evidence/task-3-gunicorn/prometheus-p95-latency-query-2.png) | Additional screenshot of the latency query |
| [Prometheus targets overview](evidence/task-3-gunicorn/prometheus-targets.png) | Earlier Prometheus targets/metrics view; retained as historical supplementary evidence |
| [Grafana alert management](evidence/task-3-gunicorn/grafana-alert-management.png) | Grafana alert-management interface; does not by itself establish that an alert rule was configured or firing |

### Logs and operational troubleshooting

| Evidence | Description |
|---|---|
| [Production log checks and port-forward troubleshooting](evidence/task-3-gunicorn/production-log-checks-port-forward-troubleshooting.png) | Production log inspection and a duplicate port-forward attempt; the port conflict was caused by an already occupied local port |
| [Production logs and resource usage](evidence/task-3-gunicorn/production-logs-resource-usage.png) | Log checks and Kubernetes resource usage |

### Supplementary repository context

[GitHub portfolio repository](evidence/task-3-gunicorn/github-portfolio-repository.png) shows the project repository and its CI/CD and monitoring work. It is supplementary project context, not direct proof of the Gunicorn fix commit.

**Evidence scope:** Screenshots are point-in-time records of the commands, interfaces, and results visible when captured. They should be interpreted alongside the validation details and limitations documented in this report.
