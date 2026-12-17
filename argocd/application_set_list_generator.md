# ArgoCD ApplicationSet – List Generator

## 1. What is a List Generator?

The List Generator allows you to provide a manually defined list of values and generate one ArgoCD Application for each item.

For example, instead of creating separate Application YAML files for Dev, Staging and Production, you can define them in one ApplicationSet.

You can use it to deploy:
- One application to multiple namespaces.
- One application to multiple Kubernetes clusters.
- Multiple applications using a common template.

---

## 2. Deploy to Multiple Namespaces in One Cluster

In this example, we deploy the same Nginx application to two namespaces: `dev` and `stage`.

### ApplicationSet YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet

metadata:
  name: nginx-appset
  namespace: argocd

spec:
  generators:
    - list:
        elements:
          - namespace: dev
            appName: nginx-dev

          - namespace: stage
            appName: nginx-stage

  template:
    metadata:
      name: "{{appName}}"

    spec:
      project: default

      source:
        repoURL: git@github.com:gititc778/argocd.git
        targetRevision: main
        path: nginx

      destination:
        server: https://kubernetes.default.svc
        namespace: "{{namespace}}"

      syncPolicy:
        automated: {}
```

### Explanation

The List Generator contains two entries:

| Namespace | Application Name |
|---|---|
| dev | nginx-dev |
| stage | nginx-stage |

ArgoCD uses the template to generate two Applications:

- `nginx-dev` → Deploys to the `dev` namespace.
- `nginx-stage` → Deploys to the `stage` namespace.

Both Applications use the same Git repository and Nginx manifests.

### Adding More Namespaces

If you want to deploy to another namespace, simply add another entry under `elements`.

For example:

```yaml
          - namespace: prod
            appName: nginx-prod
```

ArgoCD will generate another Application named `nginx-prod`.

---

## 3. Deploy to Multiple Kubernetes Clusters

You can also use the List Generator to deploy the same application to multiple Kubernetes clusters.

In this example:
- Dev application deploys to the local cluster.
- Staging application deploys to a remote cluster.

### ApplicationSet YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet

metadata:
  name: nginx-appset
  namespace: argocd

spec:
  generators:
    - list:
        elements:
          - namespace: dev
            appName: nginx-dev
            cluster: https://kubernetes.default.svc

          - namespace: stage
            appName: nginx-stage
            cluster: https://192.168.111.132:8443

  template:
    metadata:
      name: "{{appName}}"

    spec:
      project: default

      source:
        repoURL: git@github.com:gititc778/argocd.git
        targetRevision: main
        path: nginx

      destination:
        server: "{{cluster}}"
        namespace: "{{namespace}}"

      syncPolicy:
        automated: {}
```

### Explanation

The List Generator now contains an additional property called `cluster`.

| Application | Cluster | Namespace |
|---|---|---|
| nginx-dev | Local cluster | dev |
| nginx-stage | Remote cluster | stage |

ArgoCD uses the `cluster` value to determine the destination Kubernetes cluster.

**Important:** The remote cluster must already be registered with ArgoCD.

---

## 4. Deploy Sample Application to Multiple Clusters

This is another example using the `sampleapp` application.

Both Applications use:
- The same Git repository.
- The same branch (`master`).
- The same Git directory (`sampleapp`).

However, they deploy to different Kubernetes clusters.

### ApplicationSet YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet

metadata:
  name: sampleapp-appset
  namespace: argocd

spec:
  generators:
    - list:
        elements:
          - cluster: https://kubernetes.default.svc
            appName: sampleapp-dev

          - cluster: https://192.168.111.132:8443
            appName: sampleapp-stage

  template:
    metadata:
      name: "{{appName}}"

    spec:
      project: default

      source:
        repoURL: https://github.com/gititc778/gitops
        targetRevision: master
        path: sampleapp

      destination:
        server: "{{cluster}}"
        namespace: dev

      syncPolicy:
        automated:
          selfHeal: true
          prune: true

      syncOptions:
        - CreateNamespace=true
        - ApplyOutOfSyncOnly=true
```

### Explanation

| Property | Dev | Staging |
|---|---|---|
| Application name | sampleapp-dev | sampleapp-stage |
| Cluster | Local cluster | Remote cluster |
| Namespace | dev | dev |
| Git repository | Same | Same |
| Git branch | master | master |
| Git path | sampleapp | sampleapp |

### Understanding the Sync Policy

- `automated`: Automatically synchronizes changes from Git.
- `selfHeal: true`: Automatically corrects manual changes made directly in the cluster.
- `prune: true`: Deletes resources removed from Git.
- `CreateNamespace=true`: Creates the destination namespace if it does not exist.
- `ApplyOutOfSyncOnly=true`: Applies only resources that are out of sync.

---

## 5. How the List Generator Works

```text
             ApplicationSet
                   |
                   |
             List Generator
                   |
          +--------+--------+
          |                 |
          v                 v
       Element 1         Element 2
          |                 |
          v                 v
       nginx-dev         nginx-stage
          |                 |
          v                 v
      Dev Cluster       Stage Cluster
```

The generator reads the list entries and passes their values to the Application template.

The template creates an ArgoCD Application for each entry.

---

## 6. Apply and Verify the ApplicationSet

Save the configuration in a file:

```bash
applicationset.yaml
```

Apply it:

```bash
kubectl apply -f applicationset.yaml
```

List generated Applications:

```bash
argocd app list
```

Alternatively, use kubectl:

```bash
kubectl get applications -n argocd
```

Check the ApplicationSet:

```bash
kubectl get applicationsets -n argocd
```

Get details of an Application:

```bash
argocd app get nginx-dev
```

---

## 7. Important Notes

- An ApplicationSet is a Kubernetes resource managed by the ArgoCD ApplicationSet controller.
- The List Generator creates Applications based on manually defined entries.
- Each entry generates one Application using the common template.
- You can use the same Git repository and application path for multiple Applications.
- Destination clusters must be registered with ArgoCD.
- If you want different application configurations for each environment, use separate Git directories, Helm values files or Kustomize overlays.
- With `CreateNamespace=true`, ArgoCD can create the destination namespace automatically.

## 8. Key Takeaway

The List Generator helps you create multiple ArgoCD Applications from one ApplicationSet.

You define the values in `elements`, and ArgoCD uses the common template to generate the Applications.

This reduces repetitive YAML and makes deploying applications across multiple namespaces and clusters easier.
