# Firefly III on Kubernetes

This deploys Firefly III, PostgreSQL, and the data importer into the `firefly` namespace using the official Helm chart.

## Prerequisites

- `kubectl` connected to your cluster
- Helm 3
- Gateway API CRDs and a Gateway already installed
- NFS directories exported and writable by the pods
- A `values.yaml` configured for this installation

Do not commit passwords, app keys, or cloud credentials to Git. Keep any Secret manifests containing real values out of version control.

## Namespace

```bash
kubectl create namespace firefly
```

## Persistent Volumes

PersistentVolumes are cluster-scoped, so their manifests should not set `metadata.namespace`.

```bash
kubectl apply -f postgres-pv.yaml
kubectl apply -f backup-pv.yaml
kubectl apply -f attachments-pv.yaml
```

## Persistent Volume Claims

```bash
kubectl apply -f postgres-pvc.yaml
kubectl apply -f backup-pvc.yaml
kubectl apply -f attachments-pvc.yaml
```

Confirm that all claims are bound before continuing:

```bash
kubectl -n firefly get pvc
```

## Secrets

Create a strong database password and use the same password for PostgreSQL and Firefly III. Replace the placeholder locally; do not commit the resulting Secret manifest.

```bash
kubectl create secret generic firefly-db \
  --namespace=firefly \
  --from-literal=DBHOST=firefly-iii-firefly-db \
  --from-literal=DBNAME=firefly \
  --from-literal=DBUSER=firefly \
  --from-literal=DBPORT=5432 \
  --from-literal=PGPASSWORD='<database-password>' \
  --from-literal=POSTGRES_HOST_AUTH_METHOD=scram-sha-256 \
  --from-literal=POSTGRES_PASSWORD='<database-password>' \
  --from-literal=POSTGRES_USER=firefly
```

Create the Firefly III application Secret with the same database password:

```bash
kubectl create secret generic firefly-app \
  --namespace=firefly \
  --from-literal=DB_PASSWORD='<database-password>'
```

Create a stable Laravel `APP_KEY`. Keep it safe and do not change it after Firefly III is initialized.

```bash
KEY="base64:$(openssl rand -base64 32 | tr -d '\n')"
kubectl create secret generic firefly-iii-app-key \
  --namespace=firefly \
  --from-literal=APP_KEY="$KEY"
unset KEY
```

Ensure `values.yaml` references the Secret names `firefly-db`, `firefly-app`, and `firefly-iii-app-key`, and the PVC names `postgres-pvc`, `backup-pvc`, and `attachments-pvc`. Keep plaintext credentials out of `values.yaml`.

## Install the Helm chart

```bash
helm repo add firefly-iii https://firefly-iii.github.io/kubernetes/
helm repo update

helm upgrade --install firefly-iii firefly-iii/firefly-iii-stack \
  --namespace firefly \
  --version 0.10.2 \
  -f values.yaml
```

The chart's pre-upgrade backup hook can block later upgrades if the backup job fails. Check the release and backup job output before retrying an upgrade.

## HTTP Routes

Apply the routes after the chart has created the Services:

```bash
kubectl apply -f http-route.yaml
kubectl apply -f http-route-importer.yaml
```

## Verify

```bash
kubectl -n firefly get pods,svc,pvc,cronjob
```

