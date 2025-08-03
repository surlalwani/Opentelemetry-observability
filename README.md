# Kubernetes Observability with SigNoz & OpenTelemetry

## 📋 Overview
This project demonstrates how to set up comprehensive Kubernetes observability using OpenTelemetry Collector and SigNoz Cloud. It includes automatic discovery of Kubernetes resources using the k8s observer extension.

## �� What You'll Learn
- Deploy OpenTelemetry Collector in Kubernetes
- Configure automatic discovery of K8s resources
- Send metrics, logs, and traces to SigNoz Cloud
- Monitor pod phases, node metrics, and cluster health

## 🏗️ Architecture
[Diagram showing: Minikube → OTEL Collector → SigNoz Cloud]

## 📦 Prerequisites
- Minikube cluster running
- SigNoz Cloud account
- kubectl configured

## 🚀 Quick Start
1. Clone this repository
2. Update your SigNoz ingestion key
3. Deploy all manifests
4. Access SigNoz dashboard

## 📁 Manifest Files Explained
- **RBAC**: Service account, cluster roles for K8s API access
- **Secrets**: SigNoz authentication
- **OpenTelemetry**: Collector deployment with k8s observer
- **Test Apps**: Sample workloads for testing

## 📊 What Metrics Are Collected
- Pod phases (Running, Pending, Failed, etc.)
- Node metrics (CPU, Memory, Disk)
- Container resource usage
- Kubernetes events
- Cluster-level metrics

## 🔧 Configuration Details
- K8s Observer for dynamic discovery
- Automatic pod/container monitoring
- Multi-namespace event collection
- Resource attribution and labeling

## �� Dashboard Examples
- Pod Phase Distribution
- Node Resource Usage
- Container Metrics
- Cluster Health Overview

## 🛠️ Troubleshooting
Common issues and solutions

## 📚 Additional Resources
Links to documentation