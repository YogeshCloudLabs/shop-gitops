# shop-gitops (deployment repo)
Source of truth for what runs on EKS. Jenkins edits `image.tag` in `apps/<service>/values.yaml`; ArgoCD syncs the change.

    shop-gitops/
    ├── charts/microservice/   one Helm chart shared by all services
    ├── apps/{user,product,order}/values.yaml   per-service settings and image tag
    └── argocd/                ArgoCD Application per service

Before use, replace `<aws-account-id>` in apps/*/values.yaml and `<your-username>` in argocd/*.yaml.
