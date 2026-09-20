# Linkding

## Namespace
```bash
kubectl apply -f namespace.yaml
```

## Persistent Volume
```bash
kubectl apply -f linkding-pv.yaml
```

## Persistent Volume Claim
```bash
kubectl apply -f linkding-pvc.yaml
```

## Deployment
```bash
kubectl apply -f linkding-deployment.yaml
```

## Service
```bash
kubectl apply -f linkding-svc.yaml
```

## HTTP Route
```bash
kubectl apply -f linkding-route.yaml
```

## User setup
[Source](https://linkding.link/installation/)
```bash
kubectl exec -n linkding -it linkding -- python manage.py createsuperuser --username=admin --email=admin@example.com
```
The command will prompt you for a secure password. After the command has completed you can start using the application by logging into the UI with your credentials.
