# Prometheus Stack

## Installing the release
```bash
helm install kube-prometheus-stack oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack -n monitoring --create-namespace --values values
```

## Set resource limits for prometheus:
```bash
kubectl patch prometheus -n monitoring kube-prometheus-stack-prometheus --type='json' -p='[
  {"op": "add", "path": "/spec/resources", "value": {
    "requests": {"cpu": "100m", "memory": "1Gi"},
    "limits": {"cpu": "500m", "memory": "2Gi"}
  }}
]'
```

## Upgrade the deployment
```bash
helm upgrade kube-prometheus-stack oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack -n monitoring --values values.yaml
```
## Notes:
kube-prometheus-stack has been installed. Check its status by running:

```bash
kubectl --namespace monitoring get pods -l "release=prometheus-stack"
kubectl --namespace monitoring get pods -l "release=prometheus-stack"
```

## Get Grafana 'admin' user password by running:

```bash
kubectl --namespace monitoring get secrets kube-prometheus-stack-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo
```

## Access Grafana local instance:

```bash
export POD_NAME=$(kubectl --namespace monitoring get pod -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=prometheus-stack" -oname)
kubectl --namespace monitoring port-forward $POD_NAME 3000
```

## Get your grafana admin user password by running:

```bash
kubectl get secret --namespace monitoring -l app.kubernetes.io/component=admin-secret -o jsonpath="{.items[0].data.admin-password}" | base64 --decode ; echo
```

Visit https://github.com/prometheus-operator/kube-prometheus for instructions on how to create & configure Alertmanager and Prometheus instances using the Operator.

## Grafana dashboard
I am using a pre-made grafana dashboard which is available at:
https://github.com/mischavandenburg/lab/blob/main/kubernetes/grafana/dashboards/simple-namespace-overview.json


