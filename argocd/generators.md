# ArgoCD ApplicationSet Generators

## 1. What are Generators?

Normally, in ArgoCD, you create one Application at a time.

An **ApplicationSet Generator** allows you to define multiple Applications using a single template.

It takes inputs such as:
- Kubernetes clusters
- Namespaces
- Git repository paths
- Application names

It then dynamically generates ArgoCD Applications based on those inputs.

Instead of manually creating multiple Application manifests, you define one ApplicationSet.

### Why use Generators?

For example, imagine you have:

- 5 applications
- 3 environments (Dev, QA, Production)
- 2 Kubernetes clusters

Creating every Application manually would be time-consuming.

ApplicationSet generators automate this process.

---

## 2. Types of Generators

ArgoCD provides different generators depending on where the application information comes from.

| Generator | Purpose |
|---|---|
| List | Creates Applications from manually defined values. |
| Git | Creates Applications based on directories or files in a Git repository. |
| Cluster | Creates Applications for registered Kubernetes clusters. |
| Matrix | Combines multiple generators to create all possible combinations. |

---

## 3. List Generator

The List Generator uses manually defined values.

You provide a list of clusters, URLs, environments or other values. ArgoCD creates one Application for each list entry.

### Example

```yaml
generators:
  - list:
      elements:
        - cluster: dev
          url: https://kubernetes.default.svc

        - cluster: prod
          url: https://prod.example.com
```

**Explanation:**

The generator contains two entries:

- First entry: Dev cluster.
- Second entry: Production cluster.

The ApplicationSet can use these values in an Application template to generate two Applications.

---

## 4. Git Generator

The Git Generator creates Applications based on directories or files in a Git repository.

For example, imagine your Git repository has the following structure:

```text
gitops/
│
├── environments/
│   ├── dev/
│   ├── qa/
│   └── prod/
│
└── applications/
    ├── app1/
    ├── app2/
    └── app3/
```

You can use the Git Generator to discover directories automatically.

### Example

```yaml
generators:
  - git:
      repoURL: https://github.com/org/repo.git
      revision: main
      directories:
        - path: environments/*
```

**Explanation:**

- ArgoCD connects to the Git repository.
- It looks for directories matching `environments/*`.
- It discovers `dev`, `qa` and `prod`.
- The ApplicationSet can generate an Application for each discovered directory.

---

## 5. Cluster Generator

The Cluster Generator creates Applications for Kubernetes clusters registered in ArgoCD.

You do not need to manually provide cluster URLs.

ArgoCD gets the registered cluster information automatically.

### Example

```yaml
generators:
  - clusters: {}
```

**Explanation:**

- ArgoCD checks its registered clusters.
- It retrieves their cluster information.
- It generates an Application for each matching cluster.
- The Application template uses the cluster information to determine where to deploy.

For example, if ArgoCD has three registered clusters:

- Dev
- QA
- Production

The generator can create three Applications.

---

## 6. Matrix Generator

The Matrix Generator combines two generators and creates all possible combinations of their results.

For example:

- 2 clusters: Dev and Production.
- 2 applications: App1 and App2.

The Matrix Generator creates four combinations.

### Example

```yaml
generators:
  - matrix:
      generators:
        - list:
            elements:
              - cluster: dev
                url: https://dev.example.com

              - cluster: prod
                url: https://prod.example.com

        - list:
            elements:
              - app: app1
              - app: app2
```

**Expected combinations:**

| Cluster | Application |
|---|---|
| Dev | App1 |
| Dev | App2 |
| Production | App1 |
| Production | App2 |

This is useful when deploying multiple applications across multiple Kubernetes clusters.

---

## 7. How ApplicationSet Works

Generators are used inside an **ApplicationSet** resource.

The ApplicationSet has two main sections:

1. **Generators:** Define where the application information comes from.
2. **Template:** Defines how the generated ArgoCD Applications should look.

The generator provides values, and the template uses those values to create Applications.

### Basic Structure

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet

metadata:
  name: sample-appset
  namespace: argocd

spec:
  generators:
    - list:
        elements:
          - cluster: dev
            url: https://kubernetes.default.svc

          - cluster: prod
            url: https://prod.example.com

  template:
    metadata:
      name: 'sampleapp-{{cluster}}'

    spec:
      project: default

      source:
        repoURL: https://github.com/org/repo.git
        targetRevision: main
        path: sampleapp

      destination:
        server: '{{url}}'
        namespace: default
```

**Note:** This example uses a List Generator to generate two Applications from one template. The production cluster must be registered in ArgoCD.

---

## 8. Summary

| Generator | Input | Output |
|---|---|---|
| List | Manually defined values | One Application per list entry |
| Git | Git directories or files | Applications based on discovered Git paths |
| Cluster | Registered ArgoCD clusters | Applications targeting matching clusters |
| Matrix | Results from multiple generators | Applications for all combinations |

**Key takeaway:**

ApplicationSets and generators help automate Application creation in ArgoCD. Instead of maintaining multiple Application YAML files, you define one ApplicationSet with generators and a reusable template.
