# Cloudflare deployment

## namespace

Make sure you have created the namespace 
```bash
kubectl apply -f cloudflare-namespace.yaml
```

## Secret

Before deploying the `cloudflared` agent we need to create a secret in order to provide the Cloudflare token:
```bash
kubectl create secret generic cloudflare \
  --namespace=cloudflare \
  --from-literal=token=<tunnel token here> \  
  --dry-run=client -o yaml > cloudflare-secret.yaml
```

## Deployment

Deploy the `cloudflared` agent 
```bash
kubectl apply -f cloudflare-deployment.yaml
```
