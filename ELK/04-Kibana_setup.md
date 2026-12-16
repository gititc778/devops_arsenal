# Kibana Installation



## 2. Add Helm Repositories and Instal Kibana

```bash
helm repo add elastic https://helm.elastic.co
helm repo update
helm pull elastic/kibana --untar
kubectl create namespace logging
helm upgrade --install kibana . -n logging -f values-custom.yaml

```


# 11. Search Pod Logs in Kibana

Once Fluent Bit forwards logs to Elasticsearch, you can search for them using Kibana Query Language (KQL).

### Find logs from a specific pod

```text
kubernetes.pod_name : python-logger
```

### Filter by namespace

```text
kubernetes.namespace : logging
```

### Combine both conditions

```text
kubernetes.pod_name : python-logger AND kubernetes.namespace : logging
```

You can also use the keyword field:

```text
kubernetes.pod_name.keyword : python-logger
```

---

# 12. Create a Data View in Kibana

Once everything is configured and Elasticsearch has received logs:

1. Open Kibana in your browser.
2. Go to **Stack Management → Data Views**.
3. Click **Create data view**.
4. Enter the index pattern.

Fluent Bit with `Logstash_Format On` generally creates indexes using date-based names.

For example:

```text
logstash-*
```

For the second output, which uses `Logstash_Prefix node`, the index pattern may be:

```text
node-*
```

5. Select the timestamp field if prompted.
6. Save the Data View.
7. Open **Discover** to view and search the logs.

If Elasticsearch has received logs, you can inspect its index names and use the matching pattern when creating the Data View.
