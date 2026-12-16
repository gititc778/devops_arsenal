# Prometheus on Kubernetes with Helm — Beginner Step-by-Step Guide

| Item | Value |
|---|---|
| Chart | `kube-prometheus-stack` (downloaded locally) |
| Release name | `monitor` |
| Namespace | `monitor` |
| Values file | `values-custom.yaml` |
| Access | NodePort — Grafana `30080`, Prometheus `30090`, Alertmanager `30093` |

## Contents

1. [What Is Prometheus](#1-what-is-prometheus)
2. [Prerequisites](#2-prerequisites)
3. [What kube-prometheus-stack Installs](#3-what-kube-prometheus-stack-installs)
4. [Create values-custom.yaml](#4-create-values-customyaml)
5. [Helm Charts: Download and Install](#5-helm-charts-download-and-install)
6. [Access the UIs](#6-access-the-uis)
7. [Install Exporters on VMs](#7-install-exporters-on-vms)
8. [Configure Scrape Targets](#8-configure-scrape-targets)
9. [PromQL Queries](#9-promql-queries)
10. [Grafana Dashboards and Variables](#10-grafana-dashboards-and-variables)
11. [Alerting](#11-alerting)
12. [Prometheus Outside Kubernetes](#12-prometheus-outside-kubernetes)
13. [Quick Reference](#13-quick-reference)

---

## 1. What Is Prometheus

Prometheus is an open-source monitoring system. It collects metrics from servers and applications at a fixed interval, stores them with a timestamp, and lets you query them and raise alerts.

- **Problem it solves:** without monitoring you find out about high CPU, full disks, crashed pods or down servers only when users complain.
- **Collection model:** pull. Prometheus calls an HTTP endpoint (usually `/metrics`) on each target. Targets do not push data.
- **Equivalent agents:** Azure uses AMA, AWS uses SSM Agent, Prometheus uses **exporters**.

### Components

| Component | What it does |
|---|---|
| Prometheus Server | Scrapes targets, stores metrics, evaluates alert rules, answers PromQL queries |
| Exporter | Agent on a target that exposes metrics over HTTP. Node Exporter (Linux, `9100`), Windows Exporter (`9182`) |
| TSDB | Time Series Database inside Prometheus. Stores metric name + labels + timestamp + value |
| PromQL | Query language used in the Prometheus UI, Grafana and alert rules |
| Alertmanager | Receives alerts from Prometheus, groups them, sends email / Teams / Slack |
| Grafana | Dashboards using Prometheus as a data source |
| Prometheus Operator | Manages Prometheus and Alertmanager through Kubernetes resources such as `PrometheusRule` |
| kube-state-metrics | Exposes Kubernetes object state: pods, deployments, nodes, replicas |

### How a time series is stored

```text
2025-09-18 12:00:00  node_cpu_usage{instance="server1"}  0.65
2025-09-18 12:00:10  node_cpu_usage{instance="server1"}  0.72
```

| Part | Example | Meaning |
|---|---|---|
| Timestamp | `2025-09-18 12:00:00` | When the sample was scraped |
| Metric name | `node_cpu_usage` | What is measured |
| Labels | `{instance="server1"}` | Identify server / job / pod; used for filtering |
| Value | `0.65` | The number at that moment |

### Flow

```text
Linux VM (Node Exporter :9100)   Windows VM (Windows Exporter :9182)   Kubernetes (kubelet, kube-state-metrics)
              \                              |                                  /
               \_____________________________|_________________________________/
                                             |  scrape (pull)
                                             v
                                   Prometheus (TSDB + rules)
                                     |                    |
                               PromQL queries       firing alerts
                                     v                    v
                                  Grafana           Alertmanager --> Email / Teams
```

---

## 2. Prerequisites

| Requirement | Why |
|---|---|
| Kubernetes cluster | Prometheus, Grafana and Alertmanager run as pods (Minikube, kind, AKS, EKS, kubeadm) |
| `kubectl` | Talk to the cluster |
| `helm` v3 | Install the whole stack from one chart |
| Network access | Prometheus must reach VM exporters on `9100` / `9182`; your browser must reach node ports `30080` / `30090` / `30093` |

```bash
kubectl version --client     # kubectl installed
kubectl get nodes            # connected to the right cluster; nodes must be Ready
helm version                 # helm installed
```

---

## 3. What kube-prometheus-stack Installs

| Component | Role |
|---|---|
| Prometheus | Collects and stores metrics |
| Prometheus Operator | Watches `PrometheusRule` resources and updates Prometheus automatically |
| Alertmanager | Routes and sends alerts |
| Grafana | Dashboards; Prometheus data source and default dashboards pre-configured |
| Node Exporter (DaemonSet) | Node CPU, memory, disk, network on every Kubernetes node |
| kube-state-metrics | Pod phase, replicas, restarts |

Scraped automatically with no extra config: kubelet / cAdvisor, kube-state-metrics, node-exporter, API server, etcd, scheduler, controller manager (where the platform exposes them).

---

## 4. Create values-custom.yaml

- **What:** your own file with only the settings you change. Helm merges it over the chart's default `values.yaml`.
- **Why:** one small file you re-apply on every upgrade and keep in Git.
- **Solves:** editing the chart's own `values.yaml` (thousands of lines) is error-prone and lost when you download a newer chart.

**`values-custom.yaml`** — complete file

```yaml
prometheus:

  service:
    type: NodePort
    nodePort: 30090

  ingress:
    enabled: false

  prometheusSpec:
    additionalScrapeConfigs:

      - job_name: windows-vm
        static_configs:
          - targets:
              - 192.168.133.1:9182
      - job_name: linux-vm
        static_configs:
          - targets:
              - 192.168.133.128:9100

grafana:
  service:
    type: NodePort
    nodePort: 30080

  ingress:
    enabled: false

  persistence:
    enabled: false

alertmanager:
  service:
    type: NodePort
    nodePort: 30093

  ingress:
    enabled: false

  config:
    global:
      smtp_smarthost: smtp.office365.com:587
      smtp_from: alerts@company.com
      smtp_auth_username: alerts@company.com
      smtp_auth_password: <password>
      smtp_require_tls: true

    route:
      receiver: default
      group_by:
        - alertname
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h

      routes:
        - matchers:
            - severity="critical"
          receiver: teams

    receivers:
      - name: default
        email_configs:
          - to: admin@company.com
            send_resolved: true

      - name: teams
        webhook_configs:
          - url: https://<your-teams-webhook>
            send_resolved: true
```

Replace the VM IPs, email addresses, `<password>` and `<your-teams-webhook>` with your own values.

### Prometheus, Grafana, Alertmanager — service settings

| Key | What it does / why |
|---|---|
| `*.service.type: NodePort` | Exposes the UI on a fixed port on every node. Default `ClusterIP` is reachable only inside the cluster |
| `*.service.nodePort` | Fixes the port (`30090` / `30080` / `30093`). Without it Kubernetes picks a random port (30000–32767) |
| `*.ingress.enabled: false` | No Ingress; NodePort is used, so no ingress controller or DNS needed |
| `grafana.persistence.enabled: false` | No disk for Grafana. Dashboards created in the UI are lost if the pod is recreated |

> No persistent storage is configured. Prometheus keeps metrics for the chart default of 10 days, but data is lost when the pod is recreated.

### Prometheus — scrape targets

| Key | What it does / why |
|---|---|
| `prometheusSpec.additionalScrapeConfigs` | Scrape jobs for machines outside Kubernetes. Prometheus does not discover VMs by itself |
| `job_name` | Becomes the `job` label on every metric (`up{job="linux-vm"}`) |
| `static_configs.targets` | `IP:port` to scrape. `9182` = Windows Exporter, `9100` = Node Exporter |

### Alertmanager — notifications

Without `alertmanager.config`, the chart sends every alert to a `"null"` receiver and nothing is delivered. This block replaces it.

| Key | What it does / why |
|---|---|
| `global.smtp_smarthost` | SMTP server and port |
| `smtp_from` | Sender address |
| `smtp_auth_username` / `smtp_auth_password` | SMTP login |
| `smtp_require_tls` | Encrypted SMTP (required by Office 365 on 587) |
| `route.receiver: default` | Alerts matching no sub-route go to the `default` (email) receiver |
| `group_by: [alertname]` | One notification per alert name instead of one per server |
| `group_wait: 30s` | Wait before the first notification so related alerts arrive together |
| `group_interval: 5m` | Wait before notifying about new alerts added to an existing group |
| `repeat_interval: 4h` | Resend if the alert is still firing |
| `routes.matchers: severity="critical"` | Critical alerts go to `teams` instead of email. Add `continue: true` to send to both |
| `email_configs.to` | Email recipient |
| `webhook_configs.url` | Endpoint that receives the alert as JSON |
| `send_resolved: true` | Also notify when the alert clears |

Email only: remove the `routes:` block and the `teams` receiver.
The Teams endpoint must accept Alertmanager's JSON. Standard Teams Workflow webhooks may need an adapter, or a newer Alertmanager with `msteamsv2_configs`.

---

## 5. Helm Charts: Download and Install

All Helm commands are in this section. Run them from the folder that contains `values-custom.yaml`.

### 5.1 Add the repository and download the chart

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm pull prometheus-community/kube-prometheus-stack --untar     # creates ./kube-prometheus-stack
```

| Command | What it does / why |
|---|---|
| `helm repo add` | Registers the chart repository as `prometheus-community`. Helm cannot find the chart without it |
| `helm repo update` | Refreshes the chart index so you do not download an outdated version |
| `helm pull ... --untar` | Downloads the chart and extracts it into `./kube-prometheus-stack`. You get a fixed chart version and can read its full `values.yaml` to look up key names |

### 5.2 Install

```bash
helm upgrade --install monitor ./kube-prometheus-stack \
  -n monitor \
  --create-namespace \
  -f values-custom.yaml
```

| Part | What it does / why |
|---|---|
| `helm upgrade --install` | Installs if missing, upgrades if present. The same command is used for the first install **and** every later change to `values-custom.yaml` |
| `monitor` | Release name. Prefixes resources (`monitor-grafana`) and adds the label `release: monitor` |
| `./kube-prometheus-stack` | The downloaded chart folder |
| `-n monitor` | Installs into the `monitor` namespace |
| `--create-namespace` | Creates the namespace if missing |
| `-f values-custom.yaml` | Applies your settings over the chart defaults |

### 5.3 Verify

```bash
helm list -n monitor                               # STATUS: deployed
helm get values monitor -n monitor                 # values currently applied
kubectl get pods -n monitor                        # all Running: prometheus, alertmanager, grafana, operator, kube-state-metrics, node-exporter
kubectl get svc -n monitor                         # NodePort 30080 / 30090 / 30093
kubectl get pods -n monitor | grep alertmanager    # Alertmanager Running
```

### 5.4 kube-state-metrics chart (Prometheus outside Kubernetes)

Used only when Prometheus runs on a VM instead of in the cluster — see [Section 12](#12-prometheus-outside-kubernetes).

```bash
helm pull prometheus-community/kube-state-metrics --untar        # creates ./kube-state-metrics

helm upgrade --install kube-state-metrics ./kube-state-metrics \
  -n monitoring \
  --create-namespace
```

- **What:** deploys only kube-state-metrics (port `8080`), which exposes pod, deployment and node state.
- **Why:** an external Prometheus cannot read Kubernetes object state by itself.

### 5.5 Remove

```bash
helm uninstall monitor -n monitor      # removes the stack; CRDs stay and are deleted separately if needed
```

---

## 6. Access the UIs

| Service | URL |
|---|---|
| Grafana | `http://NODE-IP:30080` |
| Prometheus | `http://NODE-IP:30090` |
| Alertmanager | `http://NODE-IP:30093` |

```bash
# Node IP (INTERNAL-IP / EXTERNAL-IP column). On Minikube: minikube ip
kubectl get nodes -o wide

# Grafana admin password (user: admin). Not set in values file, so chart default prom-operator is used
kubectl get secret monitor-grafana -n monitor \
  -o jsonpath="{.data.admin-password}" | base64 -d ; echo

# Fallback if node ports are blocked: port-forward to localhost
# (check exact service names with: kubectl get svc -n monitor)
kubectl port-forward svc/monitor-grafana 3000:80 -n monitor                              # http://localhost:3000
kubectl port-forward svc/monitor-kube-prometheus-st-prometheus 9090:9090 -n monitor      # http://localhost:9090
```

If a page does not open, allow the node port range in the network firewall (cloud NSG / security group).

---

## 7. Install Exporters on VMs

Kubernetes nodes are monitored automatically. VMs outside the cluster need an exporter.

| Machine | Exporter | Port | Metric prefix |
|---|---|---|---|
| Linux VM | Node Exporter | `9100` | `node_` |
| Windows VM | Windows Exporter | `9182` | `windows_` |

### 7.1 Node Exporter on Linux (Ubuntu)

**Step 1 — Download and install the binary**

```bash
uname -m      # architecture: x86_64 -> amd64 build, aarch64 -> arm64 build

wget https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-amd64.tar.gz
tar xvfz node_exporter-1.13.1.linux-amd64.tar.gz
cd node_exporter-1.13.1.linux-amd64

sudo cp node_exporter /usr/local/bin/
which node_exporter       # /usr/local/bin/node_exporter
```

**Step 2 — Create the systemd service**

```bash
sudo nano /etc/systemd/system/node_exporter.service
```

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

| Line | What it does |
|---|---|
| `After=network.target` | Start only after networking is up |
| `Type=simple` | Process runs in the foreground; systemd tracks it |
| `ExecStart` | Command that starts the exporter |
| `WantedBy=multi-user.target` | Start at boot |

- **Solves:** running `./node_exporter` by hand stops on logout or reboot. As a service it starts on boot.

Save in nano: `CTRL+O`, `ENTER`, `CTRL+X`.

**Step 3 — Start, verify, open firewall**

```bash
sudo systemctl daemon-reload            # read the new service file
sudo systemctl enable node_exporter     # start at boot
sudo pkill node_exporter                # stop any manually started copy holding port 9100
sudo systemctl start node_exporter
sudo systemctl status node_exporter     # active (running)

curl http://localhost:9100/metrics      # metrics are served
sudo ss -tulnp | grep 9100              # listening on 9100

sudo ufw allow from <PROMETHEUS-IP> to any port 9100 proto tcp   # allow only Prometheus
```

### 7.2 Windows Exporter on Windows

Download and run the MSI:

```text
https://github.com/prometheus-community/windows_exporter/releases/download/v0.30.1/windows_exporter-0.30.1-amd64.msi
```

- **What:** installs Windows Exporter as a Windows service on port `9182`.
- **Verify:** open `http://localhost:9182/metrics` on the VM.
- **Firewall:** allow inbound TCP `9182` from the Prometheus IP.

---

## 8. Configure Scrape Targets

All jobs go under `prometheus.prometheusSpec.additionalScrapeConfigs` in `values-custom.yaml`. After any change, re-run the install command from [5.2](#52-install).

### 8.1 Static targets with labels

```yaml
prometheus:
  prometheusSpec:
    additionalScrapeConfigs:

      - job_name: local_ubuntu_vm
        static_configs:
          - targets:
              - 192.168.81.132:9100
            labels:
              server: krypton
              os: Linux

      - job_name: local_windows_vm
        static_configs:
          - targets:
              - 192.168.81.135:9182
            labels:
              server: appserver
              os: Windows
```

| Key | What it does / why |
|---|---|
| `labels.server` | Friendly server name on every metric, instead of only an IP |
| `labels.os` | Operating system, so queries can filter `os="Linux"` |

### 8.2 Several servers in one job + relabeling

```yaml
prometheus:
  prometheusSpec:
    additionalScrapeConfigs:

      - job_name: web
        static_configs:
          - targets:
              - "192.168.81.130:9100"
            labels:
              name: devtron
              role: web
              location: North Europe

          - targets:
              - "192.168.81.132:9100"
            labels:
              name: krypton
              role: web
              location: North Europe

        relabel_configs:
          - source_labels: [__address__]
            target_label: instance
            regex: '([^:]+):9100'
            replacement: '${1}'

          - source_labels: [name]
            target_label: instance
```

| Key | What it does / why |
|---|---|
| Multiple `targets` blocks | Servers with the same role in one job; `up{job="web"}` shows the whole tier |
| `relabel_configs` | Rewrites labels before metrics are stored (same level as `static_configs`) |
| `__address__` | Built-in label holding the target `IP:port` |
| `source_labels` / `target_label` | Label to read / label to create or overwrite |
| `regex: '([^:]+):9100'` + `replacement: '${1}'` | Rule 1: `instance` = IP without port |
| `source_labels: [name]` | Rule 2: overwrites `instance` with the friendly name |

- **Solves:** default `instance` = `192.168.81.132:9100`, hard to read in legends and dropdowns. Rules run in order.

| Server | IP | Role | Location |
|---|---|---|---|
| devtron | 192.168.81.130 | web | North Europe |
| krypton | 192.168.81.132 | web | North Europe |

### 8.3 Verify targets

Open `http://NODE-IP:30090` → **Status → Targets**. Every job must show **UP**. Or query:

```promql
up                    # 1 = reachable, 0 = down
up{job="linux-vm"}
```

| If a target is DOWN, check | How |
|---|---|
| Exporter running | `systemctl status node_exporter` / Windows Services |
| Network path | `curl http://VM-IP:9100/metrics` from a node |
| Firewall | ufw / Windows Firewall / NSG allows `9100` or `9182` |
| Scrape config | IP, port and YAML indentation |

---

## 9. PromQL Queries

Run in Prometheus UI → **Graph**, or in a Grafana panel.

### 9.1 Kubernetes

```promql
up                                                        # every target: 1 up / 0 down
kube_node_info                                            # one series per node
kube_pod_info                                             # one series per pod
kube_pod_status_phase                                     # pod phase
count(kube_node_info)                                     # total nodes
count(kube_pod_info)                                      # total pods
count(kube_pod_status_phase{phase="Running"} == 1)        # running pods
count by (namespace, phase) (kube_pod_status_phase)       # pods per namespace and phase
kubelet_node_name{instance="192.168.49.2:10250"}          # filter by label
increase(kube_pod_container_status_restarts_total[1h])    # restarts in last hour
```

### 9.2 Linux (Node Exporter)

```promql
# CPU usage % per instance
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage %
100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))

# Root disk usage %
100 * (1 - (
  node_filesystem_avail_bytes{fstype!="tmpfs",mountpoint="/"}
  /
  node_filesystem_size_bytes{fstype!="tmpfs",mountpoint="/"}
))

# Used memory in bytes (Grafana unit: Data -> bytes)
node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes

# Available memory in GB
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024

# Uptime in seconds
node_time_seconds - node_boot_time_seconds
```

CPU query breakdown: `rate(...idle[5m])` = idle fraction per core over 5 min → `avg by (instance)` = average of all cores per server → `100 -` = used %.

### 9.3 Windows (Windows Exporter)

```promql
# CPU usage %
100 - (avg by (instance) (rate(windows_cpu_time_total{mode="idle"}[5m])) * 100)

# Memory usage %
100 * (1 - (windows_os_physical_memory_free_bytes / windows_cs_physical_memory_bytes))

# C: drive usage %
100 * (1 - (windows_logical_disk_free_bytes{volume="C:"} / windows_logical_disk_size_bytes{volume="C:"}))

# Incoming network, bytes/second
rate(windows_net_bytes_received_total[5m])

# Free memory in GB
windows_os_physical_memory_free_bytes / 1024 / 1024 / 1024
```

### 9.4 Function reference

| Function | Purpose | Example |
|---|---|---|
| `count()` | Number of series | `count(kube_pod_info)` |
| `sum()` | Add values | `sum(kube_pod_info)` |
| `avg()` | Average | `avg(node_memory_MemTotal_bytes)` |
| `min()` / `max()` | Lowest / highest | `max(node_memory_MemTotal_bytes)` |
| `rate()` | Per-second increase of a counter | `rate(node_cpu_seconds_total[5m])` |
| `increase()` | Total increase over a range | `increase(kube_pod_container_status_restarts_total[1h])` |
| `by (label)` | One result per label value | `avg by (instance) (...)` |

| Metric | Linux | Windows |
|---|---|---|
| CPU | `node_cpu_seconds_total` | `windows_cpu_time_total` |
| Memory | `node_memory_MemTotal_bytes` | `windows_cs_physical_memory_bytes` |
| Disk | `node_filesystem_size_bytes` | `windows_logical_disk_size_bytes` |

If a query returns nothing, type the metric name alone to check it exists; names vary by exporter version.

---

## 10. Grafana Dashboards and Variables

Prometheus is added as a data source automatically. Default dashboards: **Dashboards → Browse** (*Kubernetes / Compute Resources*, *Node Exporter / Nodes*).

### 10.1 Server dropdown variable

Dashboard → **Settings** → **Variables** → **Add variable**

| Setting | Value |
|---|---|
| Name / Label | `server` / `Server` |
| Type | Query |
| Data source | Prometheus |
| Query type | Label values |
| Metric / Label | `up` / `instance` |
| Refresh | On Dashboard Load |
| Multi-value / Include All | Enable to select several or all servers. Custom all value: `.*` |

Classic query editor equivalent:

```promql
label_values(up, instance)
```

- **Solves:** one dashboard for every server instead of copying panels per machine.

### 10.2 Job → Instance (cascading) variables

```promql
label_values(node_uname_info, job)                       # variable "job": Node Exporter jobs only
label_values(node_uname_info{job="$job"}, instance)      # variable "instance": machines in selected job
```

`node_uname_info` exists only for Node Exporter, so jobs like `apiserver` or `windows-vm` are excluded.

### 10.3 Use variables in a panel

```promql
100 - (
  avg by(instance) (
    rate(node_cpu_seconds_total{job="$job", instance=~"$instance", mode="idle"}[5m])
  ) * 100
)
```

| Setting | Value / why |
|---|---|
| Legend | `{{instance}}` |
| Unit | Percent (0–100) |
| `=~` not `=` | Regex match; required when Multi-value or All makes the variable `a\|b\|c` |

The built-in *Node Exporter / Nodes* dashboard filters `job="node-exporter"`, so external VMs (`linux-vm`) do not appear there. Use your own dashboard with these variables.

---

## 11. Alerting

```text
Exporters --> Prometheus (evaluates PrometheusRule: expr + for)
                  |  firing alert
                  v
             Alertmanager (route --> receiver) --> Email / Teams
```

| Where | Configures | Applied with |
|---|---|---|
| `PrometheusRule` files | **When** an alert fires | `kubectl apply` |
| `alertmanager.config` in `values-custom.yaml` ([Section 4](#alertmanager--notifications)) | **Where / how** it is sent | Helm install command ([5.2](#52-install)) |

The chart already includes default alert rules for Kubernetes, nodes and Prometheus. The steps below add rules for your own VMs.

### Step 1 — Create custom alert rules

**`high-cpu-rule.yaml`** — Linux CPU above 80% for 5 minutes

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: custom-node-alerts
  namespace: monitor
  labels:
    release: monitor
spec:
  groups:
    - name: custom-node-alerts
      rules:
        - alert: HighCPUUsage
          expr: |
            100 - (
              avg by(instance) (
                rate(node_cpu_seconds_total{mode="idle"}[5m])
              ) * 100
            ) > 80
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High CPU usage"
            description: "{{ $labels.instance }} CPU usage is above 80%."
```

**`windows-memory-rule.yaml`** — Windows memory above 90% for 5 minutes

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: windows-memory-alerts
  namespace: monitor
  labels:
    release: monitor
spec:
  groups:
    - name: windows-alerts
      rules:
        - alert: WindowsHighMemoryUsage
          expr: |
            (
              1 -
              (
                windows_os_physical_memory_free_bytes
                /
                windows_cs_physical_memory_bytes
              )
            ) * 100 > 90
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High memory usage on {{ $labels.instance }}"
            description: "Memory utilization is above 90% for more than 5 minutes."
```

| Key | What it does / why |
|---|---|
| `kind: PrometheusRule` | Rule resource loaded by the Operator. No file paths, no Helm upgrade |
| `labels.release: monitor` | Prometheus loads only rules carrying the Helm release label. Without it the rule is created but ignored |
| `groups.name` | Rules in a group are evaluated together |
| `alert` | Alert name shown in Prometheus, Alertmanager and notifications |
| `expr` | PromQL condition; alert is active for every series it returns |
| `for: 5m` | Must stay true 5 min before firing; ignores short spikes. Until then: **Pending** |
| `labels.severity` | Alert label; Alertmanager routes on it (`critical` → Teams) |
| `annotations` | Notification text. `{{ $labels.instance }}` inserts the server |

### Step 2 — Apply and verify rules

```bash
kubectl apply -f high-cpu-rule.yaml
kubectl apply -f windows-memory-rule.yaml

kubectl get prometheusrules -n monitor
kubectl get prometheusrules -n monitor -o yaml | grep "alert:"
kubectl describe prometheusrule custom-node-alerts -n monitor
kubectl describe prometheusrule windows-memory-alerts -n monitor
```

| Where | What to see |
|---|---|
| Prometheus → Status → Rules | `HighCPUUsage`, `WindowsHighMemoryUsage` listed |
| Prometheus → Alerts | Inactive → **Pending** (waiting for `for`) → **Firing** (sent to Alertmanager) |

### Step 3 — Keep the SMTP password out of the values file

```bash
kubectl create secret generic alertmanager-smtp \
  --from-literal=password='<password>' -n monitor
```

In `values-custom.yaml`, replace `smtp_auth_password` with `smtp_auth_password_file` and mount the Secret:

```yaml
alertmanager:
  alertmanagerSpec:
    secrets:
      - alertmanager-smtp
  config:
    global:
      smtp_auth_password_file: /etc/alertmanager/secrets/alertmanager-smtp/password
```

- **What:** stores the password in a Kubernetes Secret, mounts it into Alertmanager, reads it from file.
- **Solves:** `values-custom.yaml` is usually in Git; a plain-text password there is a leak.

Apply with the install command from [5.2](#52-install).

### Step 4 — Verify end to end

| # | Where | Check |
|---|---|---|
| 1 | Prometheus → Status → Rules | Custom rules loaded |
| 2 | Prometheus → Alerts | Pending → Firing |
| 3 | Alertmanager → Alerts | Alert received |
| 4 | Alertmanager → Status | Config shows your receivers and routes |
| 5 | Email / Teams | Notification delivered |

Quick test: temporarily set the threshold to `> 10` and `for: 1m`, `kubectl apply`, watch it fire, then restore.

---

## 12. Prometheus Outside Kubernetes

When Prometheus runs on a VM and must monitor a cluster, install the kube-state-metrics chart in the cluster ([5.4](#54-kube-state-metrics-chart-prometheus-outside-kubernetes)), then add it to `prometheus.yml` on the external Prometheus:

```yaml
scrape_configs:
  - job_name: kube-state-metrics
    static_configs:
      - targets:
          - <aks-ip-or-dns>:8080
```

- **Requirement:** expose kube-state-metrics (port `8080`) with a LoadBalancer or NodePort service so the VM can reach it.

---

## 13. Quick Reference

### What needs which action

| Change | Apply with |
|---|---|
| Service type, ports | Helm install command ([5.2](#52-install)) |
| `additionalScrapeConfigs` | Helm install command ([5.2](#52-install)) |
| Alertmanager receivers and routes | Helm install command ([5.2](#52-install)) |
| `PrometheusRule` (alert rules) | `kubectl apply -f <rule>.yaml` |

### Ports

| Component | Port |
|---|---|
| Prometheus (cluster / NodePort) | `9090` / `30090` |
| Grafana (cluster / NodePort) | `80` (3000 in pod) / `30080` |
| Alertmanager (cluster / NodePort) | `9093` / `30093` |
| Node Exporter | `9100` |
| Windows Exporter | `9182` |
| kube-state-metrics | `8080` |
