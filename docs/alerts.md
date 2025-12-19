# Alerting Strategy for WordPress on Kubernetes

## 📌 Overview

This document describes the **alerting rules and strategy** used for monitoring the WordPress application, Nginx reverse proxy, and Kubernetes workloads.

Alerts are designed to detect **performance degradation, application errors, and resource exhaustion** early, following production best practices.

Prometheus is used for metrics collection and alert evaluation, while Alertmanager handles alert notifications.

---

## 🚨 Alert Categories

1. Kubernetes Resource Alerts
2. Application (WordPress / Apache) Alerts
3. Nginx Reverse Proxy Alerts

---

## 1️⃣ Kubernetes Resource Alerts

### 🔴 High Pod CPU Utilization

**Purpose:** Detect pods consuming excessive CPU, which may indicate traffic spikes or inefficient processing.

**Metric Used:**

```
container_cpu_usage_seconds_total
```

**Alert Condition:**

* CPU usage > 80% for 5 minutes

**Alert Rule (Example):**

```yaml
- alert: HighPodCPUUsage
  expr: sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod) > 0.8
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "High CPU usage detected"
    description: "Pod {{ $labels.pod }} is using more than 80% CPU"
```

---

### 🔴 Pod Restart Count Increase

**Purpose:** Identify crashing or unstable pods.

**Metric Used:**

```
kube_pod_container_status_restarts_total
```

**Alert Condition:**

* Restart count > 3 within 10 minutes

**Alert Rule:**

```yaml
- alert: PodFrequentRestarts
  expr: increase(kube_pod_container_status_restarts_total[10m]) > 3
  for: 2m
  labels:
    severity: critical
  annotations:
    summary: "Pod restarting frequently"
    description: "Pod {{ $labels.pod }} restarted multiple times in last 10 minutes"
```

---

## 2️⃣ WordPress / Apache Application Alerts

### 🔴 High Error Rate

**Purpose:** Detect increased application errors impacting end users.

**Metric Used:**

```
apache_requests_total
```

**Alert Condition:**

* HTTP 5xx error rate > 5% for 5 minutes

**Alert Rule (Conceptual):**

```yaml
- alert: WordPressHighErrorRate
  expr: rate(apache_requests_total{status=~"5.."}[5m]) / rate(apache_requests_total[5m]) > 0.05
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "High WordPress error rate"
    description: "WordPress is returning more than 5% 5xx errors"
```

---

### 🟠 High Request Latency

**Purpose:** Identify slow application responses.

**Metric Used:**

```
apache_request_duration_seconds
```

**Alert Condition:**

* P95 latency > 2 seconds

**Alert Rule (Conceptual):**

```yaml
- alert: WordPressHighLatency
  expr: histogram_quantile(0.95, rate(apache_request_duration_seconds_bucket[5m])) > 2
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "High request latency"
    description: "WordPress request latency exceeds 2s"
```

---

## 3️⃣ Nginx Reverse Proxy Alerts

### 🔴 High HTTP 5xx Errors (Nginx)

**Purpose:** Detect backend failures visible at the ingress layer.

**Metric Used:**

```
nginx_http_requests_total
```

**Alert Condition:**

* 5xx responses > 10 per minute

**Alert Rule:**

```yaml
- alert: NginxHigh5xxErrors
  expr: rate(nginx_http_requests_total{status=~"5.."}[1m]) > 10
  for: 2m
  labels:
    severity: critical
  annotations:
    summary: "High Nginx 5xx error rate"
    description: "Nginx is returning high number of 5xx responses"
```

---

### 🟠 Sudden Drop in Traffic

**Purpose:** Detect outages or routing issues.

**Metric Used:**

```
nginx_http_requests_total
```

**Alert Condition:**

* Request rate drops to zero for 2 minutes

**Alert Rule:**

```yaml
- alert: NginxNoTraffic
  expr: rate(nginx_http_requests_total[2m]) == 0
  for: 2m
  labels:
    severity: critical
  annotations:
    summary: "No traffic detected"
    description: "Nginx is receiving no traffic"
```

---

## 🔔 Alert Severity Levels

| Severity | Meaning                  |
| -------- | ------------------------ |
| warning  | Performance degradation  |
| critical | Service impact or outage |

---

## 📌 Notes

* Alert thresholds are selected conservatively for demo purposes
* In production, thresholds should be fine-tuned based on traffic patterns
* Alerts can be routed via Alertmanager to Slack, Email, PagerDuty, etc.

---

## ✅ Summary

This alerting strategy ensures:

* Early detection of resource exhaustion
* Visibility into WordPress and Nginx health
* Faster troubleshooting and reduced downtime

---

**End of Document**
