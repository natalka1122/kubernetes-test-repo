# Hello ArgoCD - GitOps Demo

Simple web application for testing ArgoCD deployments.

## Structure

```
my-own-repo/
├── k8s/                    # Kubernetes manifests
│   ├── configmap.yaml      # HTML content
│   ├── deployment.yaml     # Nginx deployment (2 replicas)
│   ├── service.yaml        # ClusterIP service
│   └── ingress.yaml        # ALB ingress
├── application.yaml        # ArgoCD Application manifest
└── README.md
```

## Deploy to ArgoCD

1. Push this folder to GitHub:
```bash
cd /workspaces/Bosch/my-own-repo
git init
git add .
git commit -m "Initial commit: Hello ArgoCD app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/my-own-repo.git
git push -u origin main
```

2. Update `application.yaml` with your GitHub repo URL

3. Apply the ArgoCD application:
```bash
kubectl apply -f application.yaml
```

4. Access the app at: http://hello.eks.etas-aws-playground.com

## Test Changes

Edit `k8s/configmap.yaml`, commit and push. ArgoCD will automatically sync the changes.

## Branches

Create different branches for environments:
```bash
git checkout -b dev
# Modify version in configmap.yaml to "Version: 1.0.0-dev"
git commit -am "Dev version"
git push origin dev

git checkout -b staging
# Modify version to "Version: 1.0.0-staging"
git commit -am "Staging version"
git push origin staging
```

Then create separate ArgoCD applications pointing to different branches.
