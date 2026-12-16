# Elastic Search Installation 

## 1. Connect to Minikube

Configure the Kubernetes configuration file:

```bash
export KUBECONFIG=/home/danish/kubeconfig/config.yaml
```

## 2. Add Helm Repositories and Install Elastic Search

```bash
helm repo add elastic https://helm.elastic.co
helm repo update
helm pull elastic/elasticsearch --untar
kubectl create namespace logging
helm upgrade --install elasticsearch . -n logging -f values-custom.yaml
```
### Custom Values File
```yaml
replicas: 1
minimumMasterNodes: 1

resources:
  requests:
    memory: "512Mi"
    cpu: "100m"
  limits:
    memory: "1Gi"
    cpu: "500m"

antiAffinity: "none"

persistence:
  enabled: false

clusterHealthCheckParams: "wait_for_status=yellow&timeout=50s"
```


### Configuration Explanation

Both methods configure Elasticsearch with the same settings:

- Runs one Elasticsearch replica.
- Sets minimum master nodes to one.
- Memory request: 512Mi.
- Memory limit: 1Gi.
- CPU request: 100m.
- CPU limit: 500m.
- Disables pod anti-affinity.
- Disables persistent storage.
- Allows the cluster to become healthy with at least yellow status.

**Note:** Option 1 uses `--set` to pass values directly through the command line. Option 2 stores the same values in a reusable YAML file.
