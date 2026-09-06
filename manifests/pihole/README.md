# Pihole

## File tree

```plaintext
pihole/
├── 01-routes.yaml
├── pihole-cm.yaml
├── pihole-deployment.yaml
├── pihole-namespace.yaml
├── pihole-pv.yaml
├── pihole-pvc.yaml
├── pihole-route.yaml
├── pihole-secret.yaml
├── pihole-svc.yaml
└── pihole-tls.yaml
```

The following resources are required for the deployment:
## Namespace

```bash
kubectl apply -f pihole-namespace.yaml
```
## Persistent Volume

```bash
kubectl apply -f pihole-pv.yaml
```

## Persistent Volume Claim
```bash
kubectl apply -f pihole-pvc.yaml
```

## Secrets

Used for passing the WebUI login password.
```bash
kubectl create secret generic pihole-secret \
--namespace=pihole \
--from-literal=webserver_pw=<password-here> \
-o yaml > pihole-secret.yaml
```

The Pihole pod shares the same network namespace with the host; Therefore, I have decided to only allow HTTPS for accessing the WebUI, use a self-signed TLS certificate, and terminate the TLS connection at the application level. For this I am going to have to pass the TLS certificate to the pod by means of a secret.
```bash
kubectl create secret generic pihole-tls \
  --namespace pihole \
  --from-file=tls.pem=./tls.pem > pihole-tls.yaml
```

```bash
kubectl apply -f pihole-secret.yaml
kubectl apply -f pihole-tls.yaml
```

## Configmap

```bash
kubectl apply -f pihole-cm.yaml 
```

Now we can apply the deployment.
## Deployment

```bash
kubectl apply -f pihole-deployment.yaml
```

## Service
Used for accessing the WebUI via the Gateway

```bash
kubectl apply -f pihole-svc.yaml
```

## TLSRoute

```bash
kubectl apply -f 01-routes.yaml 
```



