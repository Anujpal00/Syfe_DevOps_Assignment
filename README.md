# Production-Grade WordPress on Kubernetes (Helm-Based)

## 📌 Assignment Overview

This repository contains the solution for **running a production-grade WordPress application on Kubernetes** along with **monitoring and alerting** using Prometheus and Grafana.

The primary focus of this assignment is **infrastructure, scalability, observability, and best practices**, not WordPress UI or content development.

---

## 🎯 Objectives Covered

### Objective 1: WordPress on Kubernetes

* Dockerized **WordPress**, **MySQL**, and **Nginx**
* Nginx acts as a **reverse proxy** to WordPress
* Nginx image built using **OpenResty with Lua support**
* Persistent storage using **PersistentVolumeClaim (ReadWriteMany)**
* Application deployed using **Helm chart**
* Supports horizontal scaling of WordPress pods

### Objective 2: Monitoring & Alerting

* Deployed **Prometheus and Grafana** using Helm
* Monitored Kubernetes and application metrics
* Visualized metrics using Grafana dashboards
* Alerting for CPU usage and HTTP errors

---

## 🏗️ Architecture Overview

```
User
  |
  v
Nginx (OpenResty + Lua)
  |
  v
WordPress Pods (Apache + PHP)
  |
  v
MySQL Database

Persistent Storage (RWX PVC)
```

---

## 📁 Repository Structure

```
wordpress-k8s-assignment/
├── docker/
│   ├── wordpress/     # WordPress Dockerfile
│   ├── mysql/         # MySQL Dockerfile
│   └── nginx/         # OpenResty + Lua Nginx Dockerfile
│
├── helm/
│   └── wordpress/     # Helm chart for application deployment
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│
├── docs/
│   ├── metrics.md     # Required metrics documentation
│   └── alerts.md      # Alerting rules
│
└── README.md
```

---

## 🔧 Prerequisites

* Kubernetes cluster (Minikube / Kind / EKS)
* Docker
* Helm v3+
* kubectl
* DockerHub account (or any container registry)

---

## 🐳 Docker Image Build & Push

```bash
# WordPress
docker build -t <dockerhub-username>/wp-app docker/wordpress

# MySQL
docker build -t <dockerhub-username>/wp-mysql docker/mysql

# Nginx (OpenResty + Lua)
docker build -t <dockerhub-username>/wp-nginx docker/nginx

# Push images
docker push <dockerhub-username>/wp-app
docker push <dockerhub-username>/wp-mysql
docker push <dockerhub-username>/wp-nginx
```

> ⚠️ Note: Credentials are hardcoded only for demonstration purposes.

---

## ☸️ Helm Deployment

### Install Application

```bash
helm install my-release helm/wordpress
```

### Verify Deployment

```bash
kubectl get pods
kubectl get svc
```

Access WordPress using the **Nginx Service NodePort or LoadBalancer IP**.

### Cleanup

```bash
helm delete my-release
```

---

## 💾 Persistent Storage

* WordPress uses **PersistentVolumeClaim** with `ReadWriteMany` access mode
* RWX enables multiple WordPress replicas to share the same storage
* Essential for horizontal scaling

---

## 📊 Monitoring & Observability

### Install Prometheus & Grafana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack
```

### Metrics Collected

#### Kubernetes Metrics

* Pod CPU usage
* Memory usage
* Pod restarts

#### Nginx Metrics

* Total HTTP request count
* HTTP 5xx error count

#### WordPress / Apache Metrics

* Request latency
* Error rate

Refer to `docs/metrics.md` for full details.

---

## 🚨 Alerting

Alerts configured for:

* High CPU utilization
* Application errors (5xx responses)

Refer to `docs/alerts.md` for alert rules.

---

## 🧪 Testing

* Access WordPress homepage
* Verify Nginx reverse proxy functionality
* Scale WordPress deployment and confirm RWX volume behavior
* Validate metrics in Grafana dashboards

---

## 🧹 Cleanup

```bash
helm delete my-release
helm delete monitoring
```

---

## 📌 Notes

* This project intentionally avoids WordPress UI customization
* Focus is on **production-grade infrastructure and observability**
* All components follow Kubernetes and DevOps best practices

---

## ✅ Assignment Completion Checklist

* [x] Kubernetes-based deployment
* [x] Helm chart usage
* [x] OpenResty + Lua Nginx build
* [x] RWX Persistent Volumes
* [x] Prometheus & Grafana monitoring
* [x] Documentation & clean repo structure

---

## 👤 Author

**Anuj Pal**
DevOps Engineer (Fresher)

---

## 📎 Public Repository

> Share only the **public GitHub repository URL** for evaluation.
