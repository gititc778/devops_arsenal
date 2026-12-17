# ArgoCD Applications – With and Without Automatic Sync

## 1. Application Without Automatic Sync

By default, an ArgoCD Application does not automatically synchronize changes from Git.

You must manually trigger synchronization using the ArgoCD UI or CLI.

### Application YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: sampleapp-dev
  namespace: argocd

spec:
  project: default

  source:
    repoURL: git@github.com:gititc778/argocd.git
    targetRevision: main
    path: nginx

  destination:
    server: https://kubernetes.default.svc
    namespace: dev
```

### Understanding the Git Repository Path

The `path` property specifies the directory containing the Kubernetes manifests or Helm chart.

For example, if your Git repository has this structure:

```text
argocd/
│
├── nginx/
│   ├── deployment.yaml
│   └── service.yaml
│
├── sampleapp/
│   ├── deployment.yaml
│   └── service.yaml
│
└── monitoring/
    ├── deployment.yaml
    └── service.yaml
```

You can specify:

```yaml
path: nginx
```

ArgoCD will deploy the manifests from the `nginx` directory.

Similarly:

```yaml
path: sampleapp
```

ArgoCD will deploy the manifests from the `sampleapp` directory.

**If your YAML files are directly in the root of the Git repository, use:**

```yaml
path: .
```

### Best Practice

Create separate folders for different applications in your Git repository and point each ArgoCD Application to its respective folder.

Otherwise, if you point an Application to the repository root (`.`), ArgoCD may deploy all supported manifests found there.

---

## 2. List ArgoCD Applications

You can list registered ArgoCD Applications using either command.

### Using ArgoCD CLI

```bash
argocd app list
```

### Using kubectl

```bash
kubectl get applications -n argocd
```

---

## 3. Delete an ArgoCD Application

There are two ways to delete an ArgoCD Application.

### Option 1: Using kubectl

```bash
kubectl delete application sampleapp-dev -n argocd
```

This deletes the ArgoCD Application resource.

By default, deleting the Application resource directly with kubectl does not trigger ArgoCD's cascading deletion of the managed Kubernetes resources. Those resources can remain in the cluster.

### Option 2: Using ArgoCD CLI

```bash
argocd app delete sampleapp-dev
```

This normally prompts you to confirm whether the managed resources should also be deleted.

To delete the Application and its managed resources, confirm cascading deletion when prompted.

**Important:** Check the deletion confirmation carefully before proceeding, especially in production environments.

---

## 4. Application With Automatic Sync

You can enable automatic synchronization by adding `syncPolicy` to the Application specification.

### Application YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: sampleapp-dev
  namespace: argocd

spec:
  project: default

  source:
    repoURL: git@github.com:gititc778/argocd.git
    targetRevision: main
    path: nginx

  destination:
    server: https://kubernetes.default.svc
    namespace: dev

  syncPolicy:
    automated:
      selfHeal: true
```

### Explanation

```yaml
syncPolicy:
  automated:
    selfHeal: true
```

- `syncPolicy`: Defines how ArgoCD synchronizes the application.
- `automated`: Enables automatic synchronization when changes are detected in Git.
- `selfHeal: true`: Automatically corrects manual changes made directly to the Kubernetes cluster.

For example:

1. Git defines a Deployment with 2 replicas.
2. Someone manually changes the Deployment to 3 replicas.
3. ArgoCD detects the difference.
4. With self-healing enabled, ArgoCD restores the replica count to 2.

---

## 5. Difference Between Both Applications

| Feature | Without Automatic Sync | With Automatic Sync |
|---|---|---|
| Detect Git changes | Yes | Yes |
| Automatic deployment | No | Yes |
| Manual sync required | Yes | No |
| Self-healing | No | Yes, when configured |
| Drift detection | Yes | Yes |

**Key takeaway:** Without automatic sync, you must manually deploy changes from Git. With automatic sync, ArgoCD deploys changes automatically. Adding `selfHeal: true` also allows it to correct manual changes made directly in the cluster.
