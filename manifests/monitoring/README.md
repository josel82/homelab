# Monitoring Stack

As a monitoring stack for my cluster I have deployed [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/README.md)

1. Create the namespace
```bash
kubectl apply -f monitoring-namespace.yaml
```

2. Install the helm chart
```bash
helm install kube-prometheus-stack \
oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
--namespace monitoring \
--values values.yaml
```
to apply changes in the `values.yaml` file
```bash
helm upgrade --namespace monitoring kube-prometheus-stack oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack --values values.yaml
```

3. Create HTTP route for Grafana svc
```bash
 apply -n monitoring -f 01-routes.yaml
```
