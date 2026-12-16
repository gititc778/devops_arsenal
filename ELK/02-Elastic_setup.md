# Elastic Search Installation 


## 1. Add Helm Repositories and Install Elastic Search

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
