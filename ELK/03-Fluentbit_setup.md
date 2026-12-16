# Fluent Bit Installation and Configuration

## 1. Connect to Minikube

Configure the Kubernetes configuration file:

```bash
export KUBECONFIG=/home/danish/kubeconfig/config.yaml
```

## 2. Add Helm Repositories and Install Fluent Bit

```bash
helm repo add elastic https://helm.elastic.co
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update
helm pull fluent/fluent-bit --untar
kubectl create namespace logging
helm upgrade --install fluent-bit . -n logging

```

---


# 3. Configure Fluent Bit Output

Modify the Fluent Bit `outputs` section in its Helm values file.

**Important:** You must configure the correct Elasticsearch password in the Fluent Bit values file. Otherwise, Fluent Bit will receive HTTP 401 authentication errors when trying to send logs to Elasticsearch.

## Step 1: Retrieve the Elasticsearch Password

Run:

```bash
kubectl get secret elasticsearch-master-credentials \
  -n logging \
  -o jsonpath='{.data.password}' | base64 -d
```

Copy the password returned by the command.

## Step 2: Configure the Fluent Bit Output

Use the retrieved password in the `HTTP_Passwd` field.

```yaml
outputs: |
  [OUTPUT]
      Name es
      Match kube.*
      Host elasticsearch-master
      Port 9200
      Logstash_Format On
      Suppress_Type_Name On
      HTTP_User elastic
      HTTP_Passwd <ELASTICSEARCH_PASSWORD>
      tls On
      tls.verify Off

  [OUTPUT]
      Name es
      Match host.*
      Host elasticsearch-master
      Port 9200
      Logstash_Format On
      Suppress_Type_Name On
      Logstash_Prefix node
      HTTP_User elastic
      HTTP_Passwd <ELASTICSEARCH_PASSWORD>
      tls On
      tls.verify Off
      Retry_Limit False
```

Replace `<ELASTICSEARCH_PASSWORD>` with the actual password retrieved in Step 1.

**Output explanation:**

- `Match kube.*`: Matches Kubernetes container logs.
- `Match host.*`: Matches host-level logs.
- `Host`: Elasticsearch service name.
- `Port`: Elasticsearch HTTP port.
- `Logstash_Format On`: Uses Logstash-compatible index naming.
- `HTTP_User`: Elasticsearch username.
- `HTTP_Passwd`: Elasticsearch password.
- `tls On`: Enables TLS.
- `tls.verify Off`: Disables TLS certificate verification.

## Step 3: Upgrade Fluent Bit

After updating the values file, apply the configuration.

Installed from the local chart directory:

```bash
helm upgrade --install fluent-bit . -n logging
```

## Step 4: Check Fluent Bit Logs

Run:

```bash
kubectl logs -n logging daemonset/fluent-bit --tail=100
```

Check for errors such as:

```text
HTTP status=401
unable to authenticate user [elastic]
```

- A `401` error means Elasticsearch is rejecting the supplied username or password.
- Once authentication is correct, Fluent Bit should successfully forward logs to Elasticsearch.
- **Important:** Until Fluent Bit successfully authenticates with Elasticsearch and sends logs, Elasticsearch will not create the expected indexes. Consequently, you will not be able to create a matching Data View in Kibana.
- Make sure the logs no longer show authentication errors before proceeding to Kibana.
- **Security note:**
  - Avoid committing Elasticsearch passwords directly to Git repositories.
  - For production, store credentials in Kubernetes Secrets and reference them securely in the Fluent Bit configuration.
  - `tls.verify Off` disables certificate verification; use proper TLS certificate verification in production.
