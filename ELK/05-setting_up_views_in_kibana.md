# Create a Data View in Kibana

A Data View allows Kibana to identify which Elasticsearch indexes contain the logs you want to explore.

## Step 1: Create a Data View

Navigate to:

**☰ → Stack Management → Data Views**

Fill in the following:

| Field | Value |
|---|---|
| Name | `Pod Logs` |
| Index pattern | `logstash-*` |
| Timestamp field | `@timestamp` |

Save the Data View.

## Step 2: View Logs

Navigate to:

**☰ → Analytics → Discover**

Select the `Pod Logs` Data View to view the collected logs.

## Step 3: Filter Logs Using KQL

Show logs from the Python application:

### Find all Error logs

```text
log : "*ERROR*"
```

### Find all warning logs

```text
log : "*WARN*"
```

### Find all Failure logs

```text
log : "*failed*"
```

### Show Logs from Monitoring namespace

```text
kubernetes.namespace_name :  monitor
```

### Show only Warning Logs from Monitoring namespace 

```text
kubernetes.namespace_name : "monitor" AND log : "*WARN*"
```

### Show all Logs of a specific pod 

```text
kubernetes.pod_name : "python-logger"
kubernetes.pod_name : "python-logger" AND log : "*ERROR*"
```

---

# 13. Running Fluent Bit on a Linux VM

Fluent Bit can also run directly on a Linux virtual machine to collect and forward its system logs to Elasticsearch.

## Step 1: Install Fluent Bit

Run:

```bash
curl https://raw.githubusercontent.com/fluent/fluent-bit/master/install.sh | sh
sudo apt install fluent-bit -y
```

## Step 2: Configure the Input

Edit the Fluent Bit configuration file:

```bash
sudo nano /etc/fluent-bit/fluent-bit.conf
```

For example, to collect `/var/log/syslog`, add:

```ini
[INPUT]
    Name tail
    Path /var/log/syslog
    Tag linux.syslog
    Read_from_Head On
```

**Explanation:**

- `Name tail`: Reads log files.
- `Path`: Specifies the log file to monitor.
- `Tag`: Assigns a tag to collected logs.
- `Read_from_Head On`: Reads existing logs from the beginning.

## Step 3: Configure the Elasticsearch Output

Add the following output configuration:

```ini
[OUTPUT]
    Name es
    Match *
    Host <ELASTIC_IP>
    Port 9200
    HTTP_User elastic
    HTTP_Passwd <PASSWORD>
    Logstash_Format On
    TLS On
    TLS.Verify Off
```

Replace:

- `<ELASTIC_IP>` with the Elasticsearch server IP.
- `<PASSWORD>` with the Elasticsearch password.

## Step 4: Start Fluent Bit

Enable and restart the service:

```bash
sudo systemctl enable fluent-bit
sudo systemctl restart fluent-bit
sudo systemctl status fluent-bit
```

Fluent Bit will now collect logs from the Linux VM and forward them to Elasticsearch.

---

# 14. Log Forwarding from Another Kubernetes Cluster

You can also forward logs from another Kubernetes cluster to the same centralized Elasticsearch instance.

## Basic Setup

1. Install Fluent Bit on the other Kubernetes cluster using Helm.
2. Configure Fluent Bit to collect container logs.
3. Configure its Elasticsearch output.
4. Provide the IP address or hostname of the centralized Elasticsearch server.
5. Configure the Elasticsearch username and password.
6. Deploy Fluent Bit.

## Architecture

```text
Kubernetes Cluster 1          Kubernetes Cluster 2
        |                             |
        v                             v
    Fluent Bit                    Fluent Bit
        |                             |
        |                             |
        +-------------+---------------+
                      |
                      v
               Elasticsearch
               (Centralized)
                      |
                      v
                   Kibana
                      |
                      v
                   Browser
```

**Key Point:**

You do not need a separate Elasticsearch and Kibana installation for every Kubernetes cluster. Multiple clusters can forward their logs to one centralized Elasticsearch instance, provided network connectivity and authentication are configured correctly.
