# ArgoCD Sync Policy

## 1. What is syncPolicy?

`syncPolicy` tells ArgoCD how an application should stay synchronized with the Git repository.

It controls whether ArgoCD should:
- Automatically deploy changes from Git.
- Detect and correct manual changes in the cluster.
- Delete resources removed from Git.
- Create namespaces automatically.
- Apply only resources that are out of sync.

---

## 2. Automated Sync

```yaml
syncPolicy:
  automated: {}
```

**Explanation:**

- `syncPolicy`: Defines how synchronization should behave.
- `automated`: Enables automatic synchronization.
- With automatic sync enabled, ArgoCD automatically applies changes from Git to the Kubernetes cluster.
- Without it, you need to trigger synchronization manually through the UI or CLI.

### Example: Automatic Sync

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: my-auto-sync-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/gititc778/gitops
    targetRevision: main
    path: deploy

  destination:
    server: https://kubernetes.default.svc
    namespace: default

  syncPolicy:
    automated: {}
```

---

## 3. Self-Healing

```yaml
syncPolicy:
  automated:
    selfHeal: true
```

**Explanation:**

`selfHeal` tells ArgoCD to automatically correct manual changes made directly in the Kubernetes cluster.

Drift occurs when someone changes a resource in the cluster without making the same change in Git.

For example:

- Git defines a Deployment with 2 replicas.
- Someone manually changes the Deployment to 3 replicas.
- ArgoCD detects the difference.
- With `selfHeal: true`, ArgoCD automatically restores the replica count to 2.

Without self-healing, ArgoCD can detect the drift, but it will not automatically correct it.

### Example: Automatic Sync and Self-Healing

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: my-auto-sync-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/gititc778/gitops
    targetRevision: main
    path: deploy

  destination:
    server: https://kubernetes.default.svc
    namespace: default

  syncPolicy:
    automated:
      selfHeal: true
```

---

## 4. Pruning

```yaml
syncPolicy:
  automated:
    prune: true
```

**Explanation:**

Pruning allows ArgoCD to delete Kubernetes resources that are no longer defined in Git.

### Example

Imagine your Git repository contains:

```text
deploy/
├── deployment.yaml
└── service.yaml
```

Both resources are deployed to Kubernetes.

Now, you delete `service.yaml` from Git.

**Without pruning:**

- ArgoCD detects that the Service is no longer in Git.
- The Service remains in the Kubernetes cluster.

**With `prune: true`:**

- ArgoCD detects that the Service is no longer in Git.
- ArgoCD deletes the Service from the Kubernetes cluster during synchronization.

### Example: Automatic Sync, Self-Healing and Pruning

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: my-auto-sync-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/gititc778/gitops
    targetRevision: main
    path: deploy

  destination:
    server: https://kubernetes.default.svc
    namespace: default

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## 5. Sync Options

`syncOptions` provides additional settings that modify how synchronization behaves.

### CreateNamespace=true

```yaml
syncOptions:
  - CreateNamespace=true
```

Automatically creates the target namespace if it does not exist.

For example, if your destination namespace is `dev`, ArgoCD creates the `dev` namespace before deploying the application resources.

Without this option, synchronization can fail if the destination namespace does not exist.

### ApplyOutOfSyncOnly=true

```yaml
syncOptions:
  - ApplyOutOfSyncOnly=true
```

ArgoCD applies only resources that are identified as out of sync during synchronization.

This can reduce unnecessary resource applications, especially when an application contains many resources.

---

## 6. Complete Example

This example combines:

- Automatic synchronization
- Self-healing
- Pruning
- Automatic namespace creation
- Applying only out-of-sync resources

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: my-auto-sync-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/gititc778/gitops
    targetRevision: main
    path: deploy

  destination:
    server: https://kubernetes.default.svc
    namespace: default

  syncPolicy:
    automated:
      prune: true
      selfHeal: true

    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
```

---

## 7. Drift Detection Demo

This demo shows how ArgoCD detects manual changes made directly to Kubernetes resources.

### Step 1: Check the Current Deployment

```bash
kubectl get deployments -n default
```

Assume your Deployment currently has 2 replicas.

### Step 2: Manually Scale the Deployment

```bash
kubectl scale deployment <deployment-name> --replicas=3 -n <namespace>
```

### Step 3: Check the Deployment

```bash
kubectl get deployment <deployment-name> -n <namespace>
```

You should now see 3 replicas.

### Step 4: Check ArgoCD

Open the ArgoCD UI.

ArgoCD compares:
- Desired state: 2 replicas in Git.
- Live state: 3 replicas in Kubernetes.

The application has drifted from its desired state.

### Step 5: Observe Self-Healing

If `selfHeal: true` is enabled, ArgoCD automatically changes the Deployment back to 2 replicas.

Verify:

```bash
kubectl get deployment <deployment-name> -n <namespace>
```

The replica count should return to 2.

---

## 8. Summary

| Setting | Purpose |
|---|---|
| `automated: {}` | Enables automatic synchronization. |
| `selfHeal: true` | Automatically corrects manual changes in the cluster. |
| `prune: true` | Deletes resources removed from Git. |
| `CreateNamespace=true` | Creates the target namespace if missing. |
| `ApplyOutOfSyncOnly=true` | Applies only resources that are out of sync. |

### Key Takeaway

Git is the source of truth.

ArgoCD continuously compares the desired state in Git with the live state in Kubernetes. Its synchronization policies help keep the cluster aligned with Git.
