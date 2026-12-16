# EFK Stack – Log Collection and Monitoring

## Training Location

**Saved at:** `/home/danish/efk`  
**VM:** `hp-infra`  
**User:** `danish@ubuntu`

---

# 1. Fluent Bit vs Fluentd

Fluent Bit and Fluentd are related, but they have different purposes.

## Fluent Bit

- Fast and lightweight.
- Uses less memory.
- Mainly used for log collection and forwarding.
- Created later as a lightweight alternative to Fluentd.
- Commonly used as a log collector on Kubernetes nodes.

**Purpose:** Lightweight log collector and forwarder.

## Fluentd

- Heavier than Fluent Bit.
- Supports advanced log processing.
- Uses more memory.
- Can be used as a centralized log aggregator.
- Suitable for more complex log processing and routing.

**Purpose:** Advanced log processor and router.

---

# 2. Understanding the ELK Stack

## Logstash

**The Log Collector**

- Collects logs from servers and applications.
- Processes and transforms log data.
- Sends the data to other destinations.

## Elasticsearch

**The Storage and Search Engine**

- Stores all logs.
- Indexes log data to make searching extremely fast.
- Can find results within seconds, even among billions of logs.

**Indexing:** Organising data so that it can be searched quickly.

## Kibana

**The Dashboard and Visualization Tool**

Connects to Elasticsearch and provides:

- Graphs
- Charts
- Dashboards
- Alerts
- Live monitoring

---

# 3. Simple ELK Flow

```text
Application / Server
        |
        v
     Logstash
 (Collect + Process Logs)
        |
        v
  Elasticsearch
  (Store + Search Logs)
        |
        v
     Kibana
 (View Dashboards)
```

---

# 4. Why Companies Replace Logstash with Fluent Bit

Many companies use Fluent Bit instead of Logstash because:

- Logstash is heavier.
- Logstash consumes more memory.
- Fluent Bit is faster and lightweight.
- Fluent Bit works well in Kubernetes environments.

You can also replace Logstash with Fluent Bit on virtual machines.

---

# 5. How to Configure Log Collection

Log collection is configured inside the log collector's configuration files.

For example, you configure inputs in Fluent Bit, Fluentd or Logstash.

## Fluent Bit on a Virtual Machine

If Fluent Bit is installed directly on a VM, configure it in:

```bash
/etc/fluent-bit/fluent-bit.conf
```

## Fluent Bit on Kubernetes Using Helm

If Fluent Bit is installed on Kubernetes using Helm, modify the inputs section in the Helm values file.

Example:

```yaml
inputs: |
  [INPUT]
      Name tail
      Path /var/log/containers/*.log
      Tag kube.*
```

This tells Fluent Bit to collect container logs from the specified path.

---

# 6. Understanding EFK

EFK stands for:

- **E** – Elasticsearch
- **F** – Fluent Bit
- **K** – Kibana

EFK is commonly used for centralized log collection and monitoring in Kubernetes.

## Why EFK Is Useful in Kubernetes

When pods restart or terminate, their container logs may no longer be available locally.

EFK helps by collecting and forwarding logs to Elasticsearch, where they can be stored and searched.

Fluent Bit is commonly preferred over Logstash in Kubernetes because it is lightweight and consumes fewer resources.

## Components of EFK

### Elasticsearch

A search and analytics engine that stores and indexes logs.

Indexing means organising data to make it searchable quickly.

### Fluent Bit

A lightweight log collector and forwarder.

It runs as a **DaemonSet** in Kubernetes, meaning an instance runs on each eligible node.

### Kibana

A visualization and dashboard tool for Elasticsearch.

Users can search and visualize logs through Kibana.

---

# 7. How Fluent Bit Collects Kubernetes Logs

Fluent Bit collects logs from Kubernetes nodes.

By default, container logs are commonly available under:

```text
/var/log/containers/
```

Another location is:

```text
/var/log/pods/
```

Fluent Bit can also collect system logs from the nodes themselves.

Examples:

```text
/var/log/syslog
/var/log/messages
```

After collecting logs, Fluent Bit forwards them to Elasticsearch.

## EFK Flow

```text
Pod generates logs
        |
        v
Fluent Bit collects logs
        |
        v
Elasticsearch stores logs
        |
        v
Users visualize logs in Kibana
```

---

# 8. Complete Architecture – How Logs Are Processed

The following example shows how logs from a Python application running in Kubernetes reach Elasticsearch and become available in Kibana.

```text
       Python Application
               |
               v
             stdout
               |
               v
           Kubernetes
               |
               v
          Container Log
               |
               v
           Fluent Bit
               |
               v
          Elasticsearch
               |
               v
             Kibana
               |
               v
             Browser
```

## Architecture Explanation

1. **Python Application:** Generates application logs.
2. **stdout:** The application writes logs to standard output.
3. **Kubernetes:** Captures the container output.
4. **Container Log:** Kubernetes makes the container logs available on the node.
5. **Fluent Bit:** Collects and forwards the logs.
6. **Elasticsearch:** Stores and indexes the logs.
7. **Kibana:** Allows users to search, analyse and visualize the logs.
8. **Browser:** Users access Kibana through a web browser.

---

# 9. Quick Reference

| Component | Purpose |
|---|---|
| Logstash | Collects and processes logs |
| Fluent Bit | Lightweight log collector and forwarder |
| Fluentd | Advanced log processor and router |
| Elasticsearch | Stores, indexes and searches logs |
| Kibana | Visualizes and displays logs |
| EFK | Elasticsearch + Fluent Bit + Kibana |
| ELK | Elasticsearch + Logstash + Kibana |

**Remember:**

- Fluent Bit is lightweight and mainly used for log collection and forwarding.
- Fluentd provides advanced log processing and routing.
- Elasticsearch stores and searches logs.
- Kibana provides dashboards and visualization.
- Fluent Bit commonly runs as a DaemonSet in Kubernetes.
