# Monitoring Stack

Infrastructure monitoring stack built with **Prometheus, Grafana, Node Exporter and Docker Compose**.

The project provides real-time monitoring of Linux infrastructure with metrics collection, visualization and alerting.

## Features

* CPU monitoring
* Memory monitoring
* Disk usage monitoring
* Filesystem monitoring
* Network traffic monitoring
* System load monitoring
* Prometheus metrics collection
* Grafana dashboards
* Infrastructure alerts
* Docker Compose deployment
* Persistent Prometheus storage
* Persistent Grafana storage
* Automatic Grafana datasource provisioning
* Automatic dashboard provisioning

## Tech Stack

* Prometheus (Metrics collection and storage)
* Grafana (Metrics visualization)
* Node Exporter (Linux system metrics)
* Docker (Containerization)
* Docker Compose (Stack orchestration)
* PromQL (Metrics querying)
* GitHub Actions (CI)

## Requirements

* Docker
* Docker Compose
* Linux host

Check installation:

```bash
docker --version
docker compose version
```

## Installation

Clone the repository:

```bash
git clone https://github.com/<username>/monitoring-stack.git
cd monitoring-stack
```

Start the stack:

```bash
docker compose up -d
```

Check containers:

```bash
docker compose ps
```

Expected result:

```text
NAME             STATUS
prometheus       Up
node-exporter    Up
grafana          Up
```

## Services

### Prometheus

Prometheus is available at:

```text
http://localhost:9090
```

Metrics targets can be checked at:

```text
http://localhost:9090/targets
```

The following targets are configured:

```text
prometheus:9090
node-exporter:9100
```

### Node Exporter

Node Exporter exposes Linux system metrics:

```text
http://localhost:9100/metrics
```

Examples of collected metrics:

```text
node_cpu_seconds_total
node_memory_MemAvailable_bytes
node_memory_MemTotal_bytes
node_filesystem_avail_bytes
node_filesystem_size_bytes
node_network_receive_bytes_total
node_network_transmit_bytes_total
```

### Grafana

Grafana is available at:

```text
http://localhost:3000
```

Default credentials:

```text
Username: admin
Password: admin
```

The Prometheus datasource is configured automatically.

## Monitoring

The Grafana dashboard provides an infrastructure overview with:

* CPU utilization
* Memory utilization
* Load average
* Filesystem usage
* Network traffic
* Disk statistics
* Node availability

## Alerting

The project includes several Prometheus alert rules.

### High CPU

Triggered when CPU utilization remains above 80% for 5 minutes.

```text
HighCPUUsage
```

### High Memory

Triggered when memory utilization remains above 80% for 5 minutes.

```text
HighMemoryUsage
```

### Low Disk Space

Triggered when available filesystem space falls below 15%.

```text
LowDiskSpace
```

### Node Exporter Down

Triggered when Prometheus cannot scrape Node Exporter for 2 minutes.

```text
NodeExporterDown
```

## Useful PromQL Queries

CPU utilization:

```promql
100 - (
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

Memory utilization:

```promql
(
  1 -
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
) * 100
```

Filesystem utilization:

```promql
(
  1 -
  node_filesystem_avail_bytes /
  node_filesystem_size_bytes
) * 100
```

Network receive traffic:

```promql
rate(node_network_receive_bytes_total[5m])
```

Network transmit traffic:

```promql
rate(node_network_transmit_bytes_total[5m])
```

## Testing Alerts

CPU stress test:

```bash
stress --cpu 2 --timeout 300
```

Memory stress test:

```bash
stress --vm 1 --vm-bytes 80% --timeout 300
```

After the configured threshold is exceeded, Prometheus will fire the corresponding alert.

## Data Persistence

Prometheus data is stored in:

```text
prometheus_data
```

Grafana data is stored in:

```text
grafana_data
```

Therefore, restarting or recreating containers does not remove the monitoring database.

## Useful Commands

Start:

```bash
docker compose up -d
```

Stop:

```bash
docker compose down
```

View logs:

```bash
docker compose logs -f
```

View Prometheus logs:

```bash
docker compose logs -f prometheus
```

View Grafana logs:

```bash
docker compose logs -f grafana
```

Restart the stack:

```bash
docker compose restart
```

Remove containers and volumes:

```bash
docker compose down -v
```

## DevOps Skills Demonstrated

This project demonstrates practical experience with:

* Linux infrastructure monitoring
* Prometheus
* Grafana
* Node Exporter
* PromQL
* Alerting
* Docker
* Docker Compose
* Infrastructure as Code principles
* Configuration management
* Observability
* Git
* GitHub Actions
