# tkt-21027-gitops

GitOps configuration repository for the tkt-21027 DevOps with Kubernetes course project.

This repository contains Kubernetes manifests and configurations managed by ArgoCD.

## Structure

```
.
├── base/                   
├── overlays/
│   ├── staging/            
│   └── production/         
├── cluster-resources/      
├── argocd-staging.yaml     
└── argocd-production.yaml  
```

## Deployment Flow

1. Application code changes are pushed to [tkt-21027](https://github.com/kottinov/tkt-21027)
2. GitHub Actions builds Docker images and pushes to Google Artifact Registry
3. GitHub Actions updates kustomization files in this repository
4. ArgoCD detects changes and syncs to Kubernetes clusters

## Environments

- **Staging**: Auto-deploys from main branch commits
- **Production**: Auto-deploys from version tags (v*)

## Source Code

Application source code is maintained in: https://github.com/kottinov/tkt-21027