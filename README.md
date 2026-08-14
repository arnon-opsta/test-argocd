# Argo CD

## Installation

```
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

## Authentication

```
argocd admin initial-password -n argocd
```

## Access audit log

```
kubectl logs -n argocd deployment/argocd-server --since=24h | \
  grep -o '{.*}' | jq 'select(.msg | contains("delete"))'
```
