# ArgoCD ApplicationSet – Git Generator

## 1. What is a Git Generator?

The Git Generator creates ArgoCD Applications automatically based on directories or files found in a Git repository.

Instead of manually defining each application in a List Generator, ArgoCD discovers application directories directly from Git.

For example, if your repository contains three application directories, ArgoCD can automatically generate three Applications.

---

## 2. Example Git Repository Structure

Consider the following repository:

```text
microservices/
│
└── apps/
    ├── orders/
    ├── payments/
    └── users/
```

Each directory contains the Kubernetes manifests or Helm chart for an application.

| Directory | Application |
|---|---|
| `apps/orders` | Orders |
| `apps/payments` | Payments |
| `apps/users` | Users |

---

## 3. ApplicationSet YAML

The following configuration uses the Git Generator to discover application directories.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet

metadata:
  name: git-generator-example
  namespace: argocd

spec:
  generators:
    - git:
        repoURL: https://github.com/example-org/microservices.git
        revision: main
        directories:
          - path: apps/*

  template:
    metadata:
      name: '{{path.basename}}'

    spec:
      project: default

      source:
        repoURL: https://github.com/example-org/microservices.git
        targetRevision: main
        path: '{{path}}'

      destination:
        server: https://kubernetes.default.svc
        namespace: '{{path.basename}}'

      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

---

## 4. Understanding the Configuration

### Git Generator

```yaml
generators:
  - git:
      repoURL: https://github.com/example-org/microservices.git
      revision: main
      directories:
        - path: apps/*
```

- `repoURL`: Git repository containing the application directories.
- `revision`: Git branch to monitor.
- `directories`: Specifies which directories ArgoCD should discover.
- `apps/*`: Matches all directories directly under `apps`.

### Application Template

```yaml
template:
  metadata:
    name: '{{path.basename}}'
```

`{{path.basename}}` extracts the directory name.

For example:

- `apps/orders` → `orders`
- `apps/payments` → `payments`
- `apps/users` → `users`

ArgoCD uses these values as Application names.

### Source Configuration

```yaml
source:
  repoURL: https://github.com/example-org/microservices.git
  targetRevision: main
  path: '{{path}}'
```

`{{path}}` represents the full discovered directory path.

For example:

- `apps/orders`
- `apps/payments`
- `apps/users`

ArgoCD uses each path to locate the corresponding application manifests.

### Destination Configuration

```yaml
destination:
  server: https://kubernetes.default.svc
  namespace: '{{path.basename}}'
```

- `server`: Specifies the target Kubernetes cluster.
- `namespace`: Uses the discovered directory name as the Kubernetes namespace.

---

## 5. Expected Applications

Based on the repository structure, ArgoCD automatically generates the following Applications:

| Application Name | Git Path | Kubernetes Namespace |
|---|---|---|
| orders | apps/orders | orders |
| payments | apps/payments | payments |
| users | apps/users | users |

Each Application uses the same Git repository and branch but deploys manifests from a different directory.

---

## 6. How It Works

```text
             Git Repository
             microservices/
                    |
                    v
                 apps/
                    |
          +---------+---------+
          |         |         |
          v         v         v
        orders   payments   users
          |         |         |
          v         v         v
       orders    payments    users
      Application Application Application
          |         |         |
          v         v         v
       orders    payments    users
       Namespace Namespace Namespace
```

The Git Generator periodically checks the repository for matching directories.

When a new matching directory is added, the ApplicationSet controller can automatically generate another Application.

For example, adding:

```text
apps/inventory/
```

can generate a new Application named `inventory`.

---

## 7. Apply and Verify

Save the configuration as:

```bash
git-generator.yaml
```

Apply the ApplicationSet:

```bash
kubectl apply -f git-generator.yaml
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

The Git Generator automatically discovers application directories in a Git repository and creates an ArgoCD Application for each matching directory.

Unlike the List Generator, you do not need to manually define every application.

**Example:**

One Git repository containing three application directories can automatically generate three ArgoCD Applications using a single ApplicationSet.
