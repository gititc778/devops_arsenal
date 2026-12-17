# Installing ArgoCD Using Helm

## 1. Add the ArgoCD Helm Repository

```bash
helm repo add argo https://argoproj.github.io/argo-helm

helm repo update
```

Search for available ArgoCD charts:

```bash
helm search repo argo
```

## 2. Create the ArgoCD Namespace

```bash
kubectl create namespace argocd
```

## 3. Download the ArgoCD Helm Chart

```bash
helm pull argo/argo-cd --untar
```

This downloads and extracts the chart into the current directory.

## 4. Install ArgoCD

```bash
helm install argocd argo/argo-cd --namespace argocd
```

**Note:** If you are installing from the extracted chart directory, use:

```bash
helm install argocd ./argo-cd --namespace argocd
```

## 5. Verify the Installation

```bash
kubectl get all -n argocd
```

Check the Helm release:

```bash
helm list -n argocd
```

## 6. Get the Initial Admin Password

**Default username:** `admin`

Retrieve the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 --decode
```

---

# Installing ArgoCD CLI

## 7. Download and Install ArgoCD CLI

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

# Managing Kubernetes Clusters Using ArgoCD CLI

## 8. Login to ArgoCD

```bash
argocd login <argocd-server>
```

Example:

```bash
argocd login 192.168.163.132:31006
```

Here:
- `192.168.163.132` is the Kubernetes node IP.
- `31006` is the NodePort of the ArgoCD server service.

## 9. Add a Kubernetes Cluster

```bash
argocd cluster add <context-name>
```

ArgoCD uses your local kubeconfig to authenticate with Kubernetes.

List available contexts:

```bash
kubectl config get-contexts
```

Add a cluster using its context name:

```bash
argocd cluster add minikube
```

**Note:** The cluster where ArgoCD is running is automatically registered as the local cluster.

## 10. Add a Cluster with a Friendly Name

You can assign a friendly name to a registered cluster:

```bash
argocd cluster add minikube --name dev-cluster
```

List registered clusters:

```bash
argocd cluster list
```

---

# Managing Git Repositories Using ArgoCD CLI

## 11. Add a Git Repository Using SSH

First, login to ArgoCD:

```bash
argocd login 192.168.163.132:31006
```

Add the Git repository:

```bash
argocd repo add git@github.com:danish21385/gitops.git \
  --ssh-private-key-path /home/danish/.ssh/id_rsa
```

List configured repositories:

```bash
argocd repo list
```

## 12. Add a Git Repository Using HTTPS

If you are using HTTPS, you do not need to specify an SSH private key.

```bash
argocd repo add https://github.com/danish21385/gitops.git
```

For a private repository, you must provide the required authentication credentials, such as a GitHub Personal Access Token.

---

# Removing a Kubernetes Cluster

## 13. Remove a Registered Cluster

```bash
argocd cluster rm <cluster-name>
```

Example:

```bash
argocd cluster rm dev-cluster
```

Verify the remaining clusters:

```bash
argocd cluster list
```

**Important:** Removing a cluster from ArgoCD removes its registration from ArgoCD. It does not delete the Kubernetes cluster itself.
