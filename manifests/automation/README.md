# Workflow automation apps

I have grouped my **Expense Uploader** app with **n8n** in the same namespace

## Namespace
Create the namespace
```
kubectl apply -f automation-namespace.yaml
```
---

## n8n
### Secrets
Before deploying the helm chart you need to create a secret
```bash
kubectl create secret generic n8n-secrets \
  --namespace=automation \
  --from-literal=N8N_ENCRYPTION_KEY=<Encryption Key> \ # $(openssl rand -hex 32) set it to this subshell if deploying for the first time
  --from-literal=N8N_HOST=n8n.kernelcloud.work \
  --from-literal=N8N_PORT=5678 \
  --from-literal=N8N_PROTOCOL=https \
  --dry-run=client -o yaml > n8n/n8n-secrets.yaml
```

```bash
kubectl apply -f n8n-secrets.yaml
```

### Persistent Storage

These resources will bind to an existing NFS share.
Create the PersistentVolume 
```bash
kubectl apply -f n8n/n8n-pv.yaml
```
Create the PersistentVolumeClaim
```bash
kubectl apply -f n8n/n8n-pvc.yaml
```

### Deployment

Deploy with the helm chart
```bash
helm install n8n oci://ghcr.io/n8n-io/n8n-helm-chart/n8n -f n8n/n8n-values.yaml --namespace automation
```

To apply any changes 
```bash
helm upgrade n8n oci://ghcr.io/n8n-io/n8n-helm-chart/n8n -f n8n/n8n-values.yaml --namespace automation
```
---

## Expense-tracker

### n8n-token

To be able to connect to n8n's webhook, you need to set an authorisation method. I have set a JWT token and use it as an authentication method. 

In the Webhook node, select `JWT Auth` in the `Authentication` field, then set the credential by providing a passphrase. Then, with that passphrase generate a JWT token in [jwt.io](https://www.jwt.io/) 

## Secret

We need to pass the JWT token and the Webhook URL to the expense-tracker pod. We will do that with a secret.

```bash
kubectl create secret generic expense-tracker-secret \
  --namespace=automation \
  --from-literal=VITE_N8N_WEBHOOK_URL=https://hooks.kernelcloud.work/webhook/upload-transactions \
  --from-literal=VITE_N8N_AUTH_TOKEN=<tunnel token here> \  
  --dry-run=client -o yaml > expense-tracker-secret.yaml
```

```bash
kubectl apply -f expense-tracker-secret.yaml
```

## Deployment

```yaml
kubectl apply -f expense-tracker-deployment.yaml
```

## Service

```bash
kubectl apply -f expense-tracker-svc.yaml
```
