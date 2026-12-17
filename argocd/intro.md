# ArgoCD and GitOps

## 1. What is GitOps?

GitOps means using Git as the source of truth for all your Kubernetes manifests.

All Kubernetes configurations are stored in a Git repository.  
ArgoCD monitors the repository and ensures that the Kubernetes cluster matches the configuration stored in Git.

---

## 2.Before Argo CD  
 
Teams typically deployed applications using CI/CD pipelines that connected directly to Kubernetes and ran commands such as kubectl apply or helm upgrade.

This created some challenges:
- Manual deployments: Someone might need to run deployment commands.
- Configuration drift: Someone could manually change resources in Kubernetes without updating Git.
- Lack of visibility: It was harder to see whether the cluster matched the configuration in Git.
- Consistency: Managing deployments across multiple clusters and environments became difficult.

---

## 2. Why ArgoCD?

- Easy to deploy applications across environments, namespaces, and clusters.
- Makes it easier to keep track of what has been deployed.
- Provides drift detection.
- Gives clear visibility into what is running and what is expected.
- Provides self-healing.
- Improves Continuous Deployment (CD) alongside CI/CD pipelines.

---

## 3. How ArgoCD Works

ArgoCD consists of several components:

- **ArgoCD Server:** Provides the web UI.
- **Repository Configuration:** Allows you to connect Git repositories.
- **Cluster Configuration:** Allows you to register Kubernetes clusters.
- **Application Controller:** Tracks the state of applications and compares the desired state with the live state.
- **Repo Server:** Fetches application manifests from Git and prepares them for deployment.

---

## 4. ArgoCD Workflow

### Step 1: Store application manifests in Git

Application manifests are stored in a Git repository.

Supported formats include:
- Helm
- Kustomize
- Kubernetes YAML

**Basic flow:**

```text
Git Repository --> ArgoCD --> Kubernetes Cluster
```

### Step 2: ArgoCD Repo Server

The ArgoCD Repo Server fetches application manifests from the Git repository.

### Step 3: Application Controller

The Application Controller compares two states:

- **Desired State:** What is defined in Git.
- **Live State:** What is currently running in the Kubernetes cluster.

### Step 4: Drift Detection

If the desired state and live state do not match, ArgoCD detects the difference (drift).

The application is marked as **Out of Sync**.

### Step 5: Synchronization

ArgoCD can synchronize the application in two ways:

- **Automatic Sync:** Automatically applies changes from Git to the cluster.
- **Manual Sync:** Waits for an administrator to approve and trigger synchronization.

With self-healing enabled, ArgoCD can automatically correct changes made directly in the cluster.

### Step 6: Manage Applications

ArgoCD provides three ways to manage applications:

- Web UI
- CLI
- API

You can:
- View applications.
- Synchronize applications.
- Roll back applications.

### Step 7: Deployment

The application workloads run in the target Kubernetes cluster.

---

## 5. Sample Application Location

Our sample application Helm chart is located at:

```text
/home/danish/sampleapphelmchart/sampleapp
```

---

## 6. Get the Default ArgoCD Password

Run the following command to retrieve the initial admin password:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

---

## 7. Install ArgoCD Command-Line Tool

Download and install the ArgoCD CLI:

```bash
curl -sSL -o argocd-linux-amd64 \
https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64

sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd

rm argocd-linux-amd64
```

Verify the installation:

```bash
argocd version --client
```

---

## 8. Add a Kubernetes Cluster

Register another Kubernetes cluster with ArgoCD:

```bash
argocd cluster add <context-name> --name <FRIENDLY_NAME>
```

List registered clusters:

```bash
argocd cluster list
```

**Note:** The cluster where ArgoCD is running is added automatically as the default local cluster.

---

## 9. Login to ArgoCD

Login using the ArgoCD server address:

```bash
argocd login 192.168.81.134:30080
```

Check registered clusters:

```bash
argocd cluster list
```

List configured Git repositories:

```bash
argocd repo list
```

---

## 10. Add a Git Repository

Connect your Git repository to ArgoCD using an SSH private key:

```bash
argocd repo add git@github.com:gititc778/gitops.git \
  --ssh-private-key-path /home/danish/.ssh/id_ed25519
```

Verify the repository:

```bash
argocd repo list
```

---

## 11. Application Management

### List Applications

```bash
argocd app list
```

### Delete an Application

```bash
argocd app delete sampleapp
```

### Delete Using kubectl

```bash
kubectl delete application sampleapp -n argocd
```

### Delete Application and Its Kubernetes Resources

```bash
argocd app delete argocd/sampleapp
```

**Important:** Deleting an ArgoCD Application with resource deletion enabled also deletes the Kubernetes resources managed by that application.

---

## 12. Create Your First ArgoCD Application

Create a file named `application.yaml`.

Add the following configuration:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: sampleapp
  namespace: argocd

spec:
  project: default

  source:
    repoURL: git@github.com:gititc778/gitops.git
    targetRevision: master
    path: sampleapp

  destination:
    server: https://kubernetes.default.svc
    namespace: default

  syncPolicy:
    automated:
      prune: true
      selfHeal: true

    syncOptions:
      - CreateNamespace=true
```

### Understanding the Configuration

| Property | Description |
|---|---|
| `apiVersion` | ArgoCD Application API version. |
| `kind` | Defines this resource as an ArgoCD Application. |
| `metadata.name` | Application name. |
| `metadata.namespace` | Namespace where the ArgoCD Application resource is created. |
| `spec.project` | ArgoCD project to which the application belongs. |
| `source.repoURL` | Git repository containing application manifests. |
| `source.targetRevision` | Git branch, tag, or commit to deploy. |
| `source.path` | Directory inside the repository containing the manifests or Helm chart. |
| `destination.server` | Target Kubernetes cluster API server. |
| `destination.namespace` | Namespace where application resources will be deployed. |
| `automated.prune` | Deletes resources that were removed from Git. |
| `automated.selfHeal` | Automatically corrects changes made directly to the cluster. |
| `CreateNamespace=true` | Creates the destination namespace if it does not exist. |

### Apply the Application

```bash
kubectl apply -f application.yaml
```

### Check Application Status

```bash
argocd app list
```

Get detailed application information:

```bash
argocd app get sampleapp
```

Synchronize manually if automatic sync is not enabled:

```bash
argocd app sync sampleapp
```

---

## 13. Important GitOps Concepts

| Concept | Meaning |
|---|---|
| Desired State | Configuration stored in Git. |
| Live State | Current state of resources in Kubernetes. |
| Drift | Difference between desired and live state. |
| Out of Sync | Desired and live states do not match. |
| Sync | Applies the desired configuration from Git. |
| Self-Healing | Automatically corrects manual changes in the cluster. |
| Pruning | Removes resources that no longer exist in Git. |
| Rollback | Returns an application to a previous revision. |

---

## 14. Final Workflow Summary

```text
Developer updates Kubernetes manifests
              |
              v
       Push changes to Git
              |
              v
       ArgoCD Repo Server
              |
              v
     Application Controller
              |
              v
 Compare Desired State with Live State
              |
       +------+------+
       |             |
       v             v
  In Sync        Out of Sync
                     |
                     v
               Synchronization
                     |
                     v
             Kubernetes Cluster
                     |
                     v
              Application Running
```

**Key takeaway:** Git is the source of truth. ArgoCD continuously monitors Git and helps ensure that the Kubernetes cluster matches the desired configuration.
