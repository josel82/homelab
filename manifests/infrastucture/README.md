# Infrastructure

### Install Gateway Controller

1. Install of CRDs
```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.1/standard-install.yaml
```

2. Install the controller [Docs](https://github.com/traefik/traefik-helm-chart/blob/master/EXAMPLES.md)
```bash
helm upgrade --install --namespace traefik traefik traefik/traefik -f traefik-gw-values.yaml
```

### Create a GatewayClass

```bash
kubectl apply -f gateway-class.yaml
```

### Create a Gateway

Initially I will have one central `gateway` to which all routes in the clusters will attach to
```bash
kubectl apply -f 01-gateway.yaml
```
