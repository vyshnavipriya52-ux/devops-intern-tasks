#  Prometheus Monitoring Setup

## Objective

The objective of this task is to set up a monitoring solution using Prometheus, Node Exporter, and Grafana on an AWS EC2 instance. This setup helps monitor system resources such as CPU, memory, disk, and network usage in real time.

---

## Concepts Covered

* Node Exporter Installation
* Prometheus Installation and Configuration
* Metrics Collection and Scraping
* PromQL Queries
* Grafana Integration
* Dashboard Visualization

---

## Monitoring Architecture

```text
Linux Server
      |
      v
Node Exporter
      |
      v
Prometheus
      |
      v
Grafana
      |
      v
Monitoring Dashboard
```

### Architecture Explanation

* **Node Exporter** collects system-level metrics from the Linux server.
* **Prometheus** scrapes and stores metrics as time-series data.
* **Grafana** visualizes the collected metrics using dashboards.

---

## Step 1: Launch AWS EC2 Instance

Created an Amazon EC2 Linux instance to host the monitoring stack.

### Why?

The EC2 instance acts as the monitoring server where Prometheus, Node Exporter, and Grafana are installed.

### Outcome

A monitoring environment was successfully provisioned.

---

## Step 2: Connect to EC2 Instance

```bash
ssh -i key.pem ec2-user@EC2-PUBLIC-IP
```

### Why?

Allows remote access to install and configure monitoring tools.

### Outcome

Successfully connected to the server.

---

## Step 3: Install Node Exporter

Node Exporter is responsible for exposing Linux system metrics.

### Installation

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v*/node_exporter*.tar.gz

tar -xvf node_exporter*.tar.gz

mv node_exporter*/ /opt/node_exporter

cd /opt/node_exporter

./node_exporter
```

### Why?

Node Exporter collects:

* CPU Usage
* Memory Usage
* Disk Usage
* Network Statistics
* Filesystem Information
* System Load

### Outcome

Node Exporter started exposing metrics on port 9100.

Access:

```text
http://EC2-PUBLIC-IP:9100/metrics
```

---

## Step 4: Install Prometheus

Prometheus is used to collect and store monitoring metrics.

### Installation

```bash
wget https://github.com/prometheus/prometheus/releases/download/v*/prometheus*.tar.gz

tar -xvf prometheus*.tar.gz

mv prometheus*/ /opt/prometheus

cd /opt/prometheus
```

### Why?

Prometheus continuously collects metrics from configured targets and stores them for analysis.

### Outcome

Prometheus was installed successfully.

Access:

```text
http://EC2-PUBLIC-IP:9090
```

---

## Step 5: Configure Prometheus

Configuration file:

```text
/opt/prometheus/prometheus.yml
```

### Why?

The configuration file defines monitoring targets and scraping intervals.

### Configuration Used

```yaml
- Scrape interval: 15 seconds
- Prometheus self-monitoring target (localhost:9090)
- Node Exporter monitoring target (localhost:9100)
```

### Outcome

Prometheus was configured to monitor itself and Node Exporter.

---

## Step 6: Verify Monitoring Targets

Open:

```text
http://EC2-PUBLIC-IP:9090/targets
```

Expected Status:

```text
node_exporter → UP
```

### Why?

Confirms successful communication between Prometheus and Node Exporter.

### Outcome

Metrics collection was verified successfully.

---

## Step 7: Prometheus Scraping Process

Prometheus follows a pull-based model.

Workflow:

```text
Prometheus
      |
      v
Node Exporter
      |
      v
System Metrics
```

Every 15 seconds Prometheus requests metrics from Node Exporter and stores them as time-series data.

### Outcome

System metrics became available for monitoring and analysis.

---

## Step 8: PromQL Queries

PromQL is the query language used by Prometheus.

### CPU Usage

```promql
rate(node_cpu_seconds_total[1m])
```

### CPU Usage Percentage

```promql
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
```

### Memory Available

```promql
node_memory_MemAvailable_bytes
```

### Disk Usage

```promql
node_filesystem_size_bytes
```

### Network Traffic

```promql
node_network_receive_bytes_total
```

### Why?

PromQL helps analyze and visualize monitoring data.

### Outcome

Real-time system performance metrics were available.

---

## Step 9: Install Grafana

Grafana is used for dashboard creation and visualization.

Access:

```text
http://EC2-PUBLIC-IP:3000
```

Default Login:

```text
Username: admin
Password: admin
```

### Why?

Grafana provides interactive dashboards for monitoring system performance.

### Outcome

Grafana was successfully installed and accessible.

---

## Step 10: Connect Grafana to Prometheus

Navigate to:

```text
Settings → Data Sources → Prometheus
```

Configure:

```text
URL: http://localhost:9090
```

Click:

```text
Save & Test
```

### Why?

Grafana requires Prometheus as a data source to retrieve monitoring metrics.

### Outcome

Grafana successfully connected to Prometheus.

---

## Step 11: Import Dashboard

Imported Node Exporter Full Dashboard.

Dashboard ID:

```text
1860
```

### Dashboard Displays

* CPU Usage
* Memory Usage
* Disk Usage
* Network Traffic
* System Load

### Outcome

Comprehensive monitoring dashboard was successfully created.

---

## Learning Outcomes

* Understood monitoring architecture using Prometheus and Grafana.
* Installed and configured Node Exporter.
* Configured Prometheus scraping targets.
* Learned PromQL query language basics.
* Connected Grafana with Prometheus.
* Created dashboards for infrastructure monitoring.
* Monitored CPU, memory, disk, and network metrics in real time.
