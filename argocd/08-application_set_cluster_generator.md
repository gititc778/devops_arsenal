# ArgoCD ApplicationSet – Cluster Generator

## 1. What is a Cluster Generator?

The Cluster Generator automatically creates ArgoCD Applications for Kubernetes clusters registered with ArgoCD.

Instead of manually specifying cluster names and URLs, ArgoCD retrieves this information from its registered cluster configurations.

For example, if you have two clusters registered in ArgoCD, the Cluster Generator can automatically create:

- One Application for Cluster 1.
- One Application for Cluster 2.

---

## 2. ApplicationSet YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet

metadata:
  name: sampleapp-clusters
  namespace: argocd

spec:
  generators:
    - clusters: {}

  template:
    metadata:
      name: 'nginx-{{name}}'

    spec:
      project: default

      source:
        repoURL: git@github.com:gititc778/argocd.git
        targetRevision: main
        path: nginx

      destination:
        server: '{{server}}'
        namespace: dev

      syncPolicy:
        automated: {}
```

---

## 3. How It Works

The Cluster Generator:

1. Checks the Kubernetes clusters registered in ArgoCD.
2. Retrieves information about each registered cluster.
3. Passes the cluster information to the Application template.
4. Generates one Application for each matching cluster.

For example, if two clusters are registered, ArgoCD generates two Applications automatically.

---

## 4. Variables Provided by the Cluster Generator

The Cluster Generator automatically provides variables that can be used in the Application template.

| Variable | Description |
|---|---|
| `{{name}}` | Registered cluster name. |
| `{{server}}` | Kubernetes API server URL. |
| `{{metadata.labels.*}}` | Cluster labels. |
| `{{metadata.annotations.*}}` | Cluster annotations. |

### Example: Cluster 1

Suppose the first registered cluster has the following information:

```yaml
name: in-cluster
server: https://kubernetes.default.svc
```

The generated Application name becomes:

```text
nginx-in-cluster
```

The destination server becomes:

```text
https://kubernetes.default.svc
```

### Example: Cluster 2

Suppose the second registered cluster has the following information:

```yaml
name: stage-cluster
server: https://192.168.1.10:6443
```

The generated Application name becomes:

```text
nginx-stage-cluster
```

The destination server becomes:

```text
https://192.168.1.10:6443
```

---

## 5. Expected Applications

If you have two clusters registered in ArgoCD:

| Cluster Name | Generated Application | Destination |
|---|---|---|
| in-cluster | nginx-in-cluster | Local cluster |
| stage-cluster | nginx-stage-cluster | Staging cluster |

Both Applications use the same Git repository and Nginx manifests but deploy to different clusters.

---

## 6. How It Works – Diagram

```text
              ArgoCD
                 |
                 v
          Cluster Generator
                 |
          +------+------+
          |             |
          v             v
      Cluster 1     Cluster 2
      in-cluster    stage-cluster
          |             |
          v             v
    nginx-in-cluster  nginx-stage-cluster
          |             |
          v             v
      Local K8s      Staging K8s
```

---

## 7. Apply and Verify

Save the configuration as:

```bash
cluster-generator.yaml
```

Apply the ApplicationSet:

```bash
kubectl apply -f cluster-generator.yaml
```

List registered clusters:

```bash
argocd cluster list
```

List ApplicationSets:

```bash
kubectl get applicationsets -n argocd
```

List generated Applications:

```bash
argocd app list
```

Alternatively:

```bash
kubectl get applications -n argocd
```

---

## 8. Key Takeaway

The Cluster Generator automatically discovers Kubernetes clusters registered in ArgoCD and creates an Application for each matching cluster.

Unlike the List Generator, you do not need to manually define cluster names or API server URLs.

**Example:** If you register another Kubernetes cluster with ArgoCD, the Cluster Generator can automatically generate another Application for it.
