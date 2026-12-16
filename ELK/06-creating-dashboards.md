# Kibana – Creating a Log Monitoring Dashboard

## 1. Introduction

In this exercise, we will create a Kibana dashboard using the logs already collected by Fluent Bit and stored in Elasticsearch.

We will use the following data:

- Data View: `k8s-logs`
- Elasticsearch index: `logstash-*`
- Log source: Kubernetes Python logger application
- Visualization tool: Kibana Lens

Our dashboard will include:

1. Total Log Records
2. Total Errors
3. Total Warnings
4. Logs Over Time
5. Logs by Pod
6. Logs by Namespace
7. Log Details Table

---

# Part 1 – Create Individual Visualizations

Each visualization must be created and saved before adding it to the dashboard.

## 2. Create Total Log Records

This visualization displays the total number of log records collected by Elasticsearch.

### Steps

1. Open Kibana.
2. Navigate to **Analytics → Visualize Library**.
3. Click **Create visualization**.
4. Select **Lens**.
5. Select the `k8s-logs` Data View.
6. Open the visualization type dropdown.
7. Search for and select **Metric** (under Goal and single value, if available).
8. Select or drag **Records** into the metric configuration.
9. The visualization should display the total number of log records.

### Save

- Click **Save to library**.
- Name: `Total Log Records`
- Save the visualization.

---

## 3. Create Total Errors

This visualization displays the total number of error logs.

### Steps

1. Open **Visualize Library**.
2. Click **Create visualization → Lens**.
3. Select the `k8s-logs` Data View.
4. Select **Metric**.
5. Use **Records** as the metric.
6. In the KQL search bar, enter:

```kql
log : "*ERROR*"
```

7. Apply the filter.

The metric should now display only records containing ERROR in the log message.

### Save

- Name: `Total Errors`
- Click **Save to library**.

---

## 4. Create Total Warnings

This visualization displays the total number of warning logs.

### Steps

1. Create another Lens visualization.
2. Select the `k8s-logs` Data View.
3. Select **Metric**.
4. Use **Records** as the metric.
5. Enter this KQL filter:

```kql
log : "*WARNING*"
```

6. Apply the filter.

### Save

- Name: `Total Warnings`
- Click **Save to library**.

---

## 5. Create Logs Over Time

This visualization displays how log volume changes over time.

### Steps

1. Create a new Lens visualization.
2. Select the `k8s-logs` Data View.
3. Select **Line** as the visualization type.
4. Drag `@timestamp` to the horizontal axis.
5. Set the horizontal axis interval to automatic or daily.
6. Set the vertical axis to **Count of records**.

You should now see the number of log records generated over time.

### Save

- Name: `Logs Over Time`
- Click **Save to library**.

---

## 6. Create Logs by Pod

This visualization shows which Kubernetes pods are generating logs.

### Steps

1. Create a new Lens visualization.
2. Select the `k8s-logs` Data View.
3. Select **Bar vertical**.
4. Drag `kubernetes.pod_name` to the horizontal axis.
5. Use **Count of records** for the vertical axis.
6. If available, use the `.keyword` version of the pod field for the category.

### Save

- Name: `Logs by Pod`
- Click **Save to library**.

---

## 7. Create Logs by Namespace

This visualization shows the distribution of logs across Kubernetes namespaces.

### Steps

1. Create a new Lens visualization.
2. Select the `k8s-logs` Data View.
3. Select **Donut** as the visualization type.
4. Drag `kubernetes.namespace_name` into the slice or breakdown dimension.
5. Use **Count of records** as the metric.
6. If available, use the `.keyword` version of the namespace field.

### Save

- Name: `Logs by Namespace`
- Click **Save to library**.

---

## 8. Create Log Details Table

This visualization displays log information in a table.

### Steps

1. Create a new Lens visualization.
2. Select the `k8s-logs` Data View.
3. Select **Table**.
4. Add `kubernetes.pod_name` as a row dimension.
5. Add `kubernetes.namespace_name` as another row dimension, if desired.
6. Add **Count of records** as the metric.

You can also add other available fields to provide more information.

**Note:** The `log` field may not be suitable for table aggregation if it is a text field. If it cannot be added, use Discover to inspect individual log messages.

### Save

- Name: `Log Details`
- Click **Save to library**.

---

# Part 2 – Create the Dashboard

## 9. Create a New Dashboard

Now that all visualizations have been saved, we can bring them together.

### Steps

1. Navigate to **Analytics → Dashboard**.
2. Click **Create dashboard**.
3. You will see an empty dashboard.
4. Click **Add from library**.

## 10. Add Saved Visualizations

The Add from library panel displays your previously saved visualizations.

Search for and add the following:

- `Total Log Records`
- `Total Errors`
- `Total Warnings`
- `Logs Over Time`
- `Logs by Pod`
- `Logs by Namespace`
- `Log Details`

Click each visualization to add it to the dashboard.

**Important:** If a visualization does not appear here, check that you saved it to the library rather than only saving it to the dashboard.

---

## 11. Arrange the Dashboard

Arrange the panels to create a clean monitoring dashboard.

Suggested layout:

### Top Row – Summary Metrics

| Visualization | Purpose |
|---|---|
| Total Log Records | Total number of logs |
| Total Errors | Number of error logs |
| Total Warnings | Number of warning logs |

### Second Row – Log Analysis

| Visualization | Purpose |
|---|---|
| Logs Over Time | Log volume over time |
| Logs by Namespace | Log distribution by namespace |

### Third Row – Kubernetes Analysis

| Visualization | Purpose |
|---|---|
| Logs by Pod | Log volume by pod |

### Bottom Row – Log Details

| Visualization | Purpose |
|---|---|
| Log Details | Summary of logs by pod and namespace |

Resize and move the panels by dragging them into position.

---

## 12. Configure the Time Range

At the top-right of the dashboard, you will find the time picker.

For example:

- Last 15 minutes
- Last 1 hour
- Last 24 hours
- Last 7 days

Select **Last 24 hours** for a general monitoring view.

Click **Refresh** to update the dashboard.

Remember that the selected time range affects all visualizations that use the dashboard's time filter.

---

## 13. Save the Dashboard

1. Click **Save** at the top-right.
2. Enter the dashboard name:

   `Kubernetes Log Monitoring`

3. Save the dashboard.

You can now reopen it from **Analytics → Dashboard**.

---

# Part 3 – Useful KQL Filters

You can use the KQL search bar at the top of the dashboard to filter all compatible panels.

### Show all logs

```kql
*
```

### Show logs from the Python application

```kql
kubernetes.pod_name : "python-logger"
```

### Show logs from a specific namespace

```kql
kubernetes.namespace_name : "default"
```

### Show error logs

```kql
log : "*ERROR*"
```

### Show warning logs

```kql
log : "*WARNING*"
```

### Show errors from the Python application

```kql
kubernetes.pod_name : "python-logger" AND log : "*ERROR*"
```

### Show errors from a specific namespace

```kql
kubernetes.namespace_name : "default" AND log : "*ERROR*"
```

---

# Part 4 – Final Dashboard Overview

Your completed dashboard should contain:

| No. | Visualization | Type |
|---|---|---|
| 1 | Total Log Records | Metric |
| 2 | Total Errors | Metric |
| 3 | Total Warnings | Metric |
| 4 | Logs Over Time | Line |
| 5 | Logs by Pod | Vertical Bar |
| 6 | Logs by Namespace | Donut |
| 7 | Log Details | Table |

## Important Notes

- Fluent Bit collects the logs and sends them to Elasticsearch.
- Elasticsearch stores and indexes the log records.
- Kibana Lens creates visualizations from the indexed data.
- Kibana Dashboards combine multiple visualizations into one monitoring interface.
- The dashboard does not collect logs itself.
- The time picker controls the time range displayed in the visualizations.
- The KQL filters help narrow down the logs you want to investigate.

**Result:** You now have a centralized Kubernetes log monitoring dashboard using Elasticsearch, Fluent Bit and Kibana.
