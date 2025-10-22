# Part 9: GitOps in Action - Deploying Production-Ready Applications

> **From Theory to Practice: Building Real Systems**

## Overview

This part takes everything you've learned and applies it to a real-world production deployment. We're building a weather API service that fetches real data, runs on Azure AKS, auto-scales based on traffic, and uses GitOps for deployment.

📖 **[Read the full article](./article.md)** for detailed step-by-step instructions!

## Quick Links

- 📄 [Full Tutorial Article](./article.md)
- 💻 [Application Code](./app/)
- 🏗️ [Infrastructure (Terraform)](./terraform/)
- ☸️ [Kubernetes Manifests](./k8s/)
- 🔄 [CI/CD Pipeline](./.github/workflows/)
- 📊 [Monitoring Setup](./monitoring/)

## What You'll Build

A production-ready weather API with:

- ✅ Real external API integration (OpenWeatherMap)
- ✅ Azure AKS infrastructure (provisioned with Terraform)
- ✅ Automated CI/CD with GitHub Actions
- ✅ GitOps deployment with Argo CD
- ✅ Horizontal Pod Autoscaling (1-10 pods)
- ✅ Monitoring with Prometheus & Grafana
- ✅ Security best practices (RBAC, Network Policies)

## Quick Start

```bash
# 1. Clone and navigate
git clone https://github.com/Salwan-Mohamed/gitops-mastery-tutorial.git
cd gitops-mastery-tutorial/part-09-production-deployment

# 2. Read the full tutorial
cat article.md
# Or view online: https://github.com/Salwan-Mohamed/gitops-mastery-tutorial/blob/main/part-09-production-deployment/article.md

# 3. Follow the step-by-step guide in the article!
```

## Prerequisites

- Azure account (with AKS permissions)
- OpenWeatherMap API key (free tier)
- kubectl, Azure CLI, Docker
- GitHub account
- Docker Hub account

## Architecture

```
GitHub → GitHub Actions (CI) → Docker Hub + Azure AKS
                                        ↓
                                   Argo CD (CD)
                                        ↓
                              Weather API Service
                                   (Auto-scaling)
                                        ↓
                                Public Internet
```

## Directory Structure

```
part-09-production-deployment/
├── README.md                  # Quick start guide (you are here)
├── article.md                 # Full tutorial (read this!)
├── app/                       # Flask application
├── terraform/                 # Infrastructure as Code
├── k8s/                      # Kubernetes manifests
├── .github/workflows/        # CI/CD pipeline
├── monitoring/               # Prometheus & Grafana
├── rbac/                     # Security policies
└── scripts/                  # Helper scripts
```

## Testing the Deployment

### Get the Service URL

```bash
kubectl get svc weather-api-service -n weather-app
EXTERNAL_IP=$(kubectl get svc weather-api-service -n weather-app -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "http://$EXTERNAL_IP"
```

### Test the API

```bash
# Get weather for any city
curl "http://$EXTERNAL_IP/weather?city=london"
curl "http://$EXTERNAL_IP/weather?city=tokyo"
curl "http://$EXTERNAL_IP/weather?city=paris"
```

### Watch Auto-Scaling

```bash
# Terminal 1: Run load test
./scripts/load-test.sh

# Terminal 2: Watch HPA
kubectl get hpa -n weather-app -w

# Terminal 3: Watch pods
watch kubectl get pods -n weather-app
```

## Key Features

### 1. Production-Ready Application
- Health checks (liveness & readiness)
- Resource limits and requests
- Graceful shutdown
- Error handling

### 2. GitOps Deployment
- Argo CD automatic synchronization
- Self-healing infrastructure
- Complete audit trail
- Easy rollbacks

### 3. Auto-Scaling
- Horizontal Pod Autoscaler (HPA)
- Scales 1-10 pods based on CPU
- Fast scale-up, gradual scale-down
- Cost-effective resource usage

### 4. Comprehensive Monitoring
- Prometheus metrics collection
- Grafana visualization
- Custom dashboards
- Alerting setup

### 5. Security
- RBAC for access control
- Network policies
- Pod security standards
- Sealed Secrets

## Cost Estimate

**Azure Resources:**
- AKS Cluster: ~$150-200/month
- Load Balancer: ~$20/month
- Public IP: ~$5/month

**Total: ~$175-225/month**

*Delete resources when done learning to avoid charges!*

## Cleanup

```bash
# Delete application
kubectl delete application weather-api -n argocd

# Destroy infrastructure
cd terraform
terraform destroy
```

## Troubleshooting

See the [Troubleshooting section](./article.md#troubleshooting) in the full article for common issues and solutions.

## Next Steps

After completing this tutorial:

1. ✨ Add a frontend (React/Vue calling the API)
2. 🔄 Implement caching with Redis
3. 🌍 Deploy to multiple regions
4. 🔀 Add Istio service mesh
5. 💰 Optimize costs with spot instances

## Support

- 🐛 [Report issues](https://github.com/Salwan-Mohamed/gitops-mastery-tutorial/issues)
- 💬 [Ask questions](https://github.com/Salwan-Mohamed/gitops-mastery-tutorial/discussions)
- ⭐ Star the repo if this helps!

---

**📖 [Read the full article for detailed instructions →](./article.md)**

---

*Part of the [GitOps Mastery](https://github.com/Salwan-Mohamed/gitops-mastery-tutorial) tutorial series*