Kubernetes Cluster Monitoring with Prometheus & Grafana


1. High-Level Architecture

This project implements end-to-end observability for a Kubernetes cluster running on Minikube (hosted on an AWS EC2 Ubuntu instance) using Prometheus for metric collection/storage and Grafana for real-time visualization.

```
+-----------------------------------------------------------------------------------+
|                        AWS EC2 Instance (Ubuntu 24.04)                            |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  |                     Minikube Kubernetes Cluster (Docker Driver)             |  |
|  |                                                                             |  |
|  |  +--------------------------+      +-------------------------------------+  |  |
|  |  |   kube-state-metrics     |      |        Prometheus Node Exporter     |  |  |
|  |  |  (Pod, Node, Deployment  |      |   (CPU, Memory, Disk, Network OS    |  |  |
|  |  |    state via K8s API)    |      |         hardware metrics)           |  |  |
|  |  +------------+-------------+      +------------------+------------------+  |  |
|  |               |                                       |                     |  |
|  |               +-------------------+-------------------+                     |  |
|  |                                   | HTTP Pull (/metrics)                    |  |
|  |                                   v                                         |  |
|  |                    +--------------+--------------+                          |  |
|  |                    |      Prometheus Server      |                          |  |
|  |                    |  - Scrapes targets          |                          |  |
|  |                    |  - Time-Series DB (TSDB)    |                          |  |
|  |                    |  - Alertmanager             |                          |  |
|  |                    +--------------+--------------+                          |  |
|  |                                   | PromQL Queries                          |  |
|  |                                   v                                         |  |
|  |                    +--------------+--------------+                          |  |
|  |                    |       Grafana Server        |                          |  |
|  |                    |  - Data Source: Prometheus  |                          |  |
|  |                    |  - Dashboards (ID: 315)     |                          |  |
|  |                    +--------------+--------------+                          |  |
|  +-----------------------------------|-----------------------------------------+  |
|                                      | kubectl port-forward (0.0.0.0:3000)        |
+--------------------------------------|--------------------------------------------+
                                       v
                        Browser Access (http://<EC2-IP>:3000)


How Data Flows Through the Stack

1. Exporters (kube-state-metrics & node-exporter) collect raw cluster object states and host OS hardware utilization, exposing them as plain-text metrics on /metrics endpoints.
2. Prometheus Server periodically scrapes (pulls) those /metrics endpoints over HTTP and stores the data in its internal Time-Series Database (TSDB).
3. Grafana connects to Prometheus's internal Kubernetes ClusterIP (http://prometheus-server) and executes PromQL queries to render real-time graphs and dashboards.

2. Step-by-Step Commands & Architectural Breakdown


Step 1: Provision Local Kubernetes Cluster

bash
minikube start --driver=docker
Use code with caution.
• What it does: Launches a single-node Kubernetes cluster inside a Docker container, configuring the API server, etcd, scheduler, controller manager, and ~/.kube/config.

Step 2: Add Helm Repositories

bash
helm repo add prometheus-community https://github.io
helm repo add grafana https://github.io
helm repo update
Use code with caution.
• What it does: Registers the official community chart repositories and downloads the latest package metadata indexes locally.

Step 3: Deploy Prometheus Stack

bash
helm install prometheus prometheus-community/prometheus
Use code with caution.
• What it does: Deploys the complete Prometheus monitoring suite into the default namespace, including:
	• prometheus-server: Core scraper and TSDB engine.
	• prometheus-kube-state-metrics: Listens to the Kubernetes API server and generates metrics about deployments, pods, and nodes.
	• prometheus-prometheus-node-exporter: Runs as a DaemonSet to collect host-level CPU, RAM, and disk metrics.
	• prometheus-alertmanager: Handles alert deduplication, grouping, and routing.

Step 4: Deploy Grafana

bash
helm install grafana grafana/grafana
Use code with caution.
• What it does: Deploys the Grafana visualization server along with persistent configuration secrets and a ClusterIP service on port 80.

Step 5: Retrieve Grafana Admin Credentials

bash
kubectl get secret --namespace default grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
Use code with caution.
• What it does: Queries the Kubernetes Secret automatically generated by the Grafana Helm chart and decodes the Base64-encoded admin password.

Step 6: Expose Services & Port-Forward for External Access

bash
kubectl expose service prometheus-server --type=NodePort --target-port=9090 --name=prometheus-server-ext
kubectl expose service grafana --type=NodePort --target-port=3000 --name=grafana-ext
kubectl expose service prometheus-kube-state-metrics --type=NodePort --target-port=8080 --name=prometheus-kube-state-metrics-ext

# Forward ports on EC2 public interface
kubectl port-forward --address 0.0.0.0 svc/prometheus-server 9090:80 &
kubectl port-forward --address 0.0.0.0 svc/grafana 3000:80 &
kubectl port-forward --address 0.0.0.0 svc/prometheus-kube-state-metrics 8080:8080 &
Use code with caution.
• What it does: Creates external NodePort services and binds local EC2 ports (9090, 3000, 8080) to internal Kubernetes ClusterIP services so the UIs are reachable from an external browser.

Step 7: Connect Data Source & Import Dashboard

1. In Grafana (http://<EC2-PUBLIC-IP>:3000), navigate to Connections -> Data sources -> Add data source -> Prometheus.
2. Set Prometheus server URL to http://prometheus-server (internal Kubernetes DNS resolves this directly to Prometheus's ClusterIP).
3. Click Save & test, then navigate to Dashboards -> Import and load Dashboard ID 315 (or 6417).

3. Kubernetes & Monitoring Interview Questions


Q1. Does Prometheus use a Push or Pull model to collect metrics, and why?

• Answer: Prometheus primarily uses a Pull (HTTP scrape) model, where the Prometheus server periodically sends HTTP GET requests to target /metrics endpoints. Pulling prevents targets from overwhelming the monitoring server during traffic spikes and makes it easy to detect whether a service is down (up == 0). (For short-lived batch jobs, Prometheus offers the Pushgateway.)

Q2. What is the difference between node-exporter and kube-state-metrics?

• Answer:
	• node-exporter monitors host/machine-level hardware and OS metrics (CPU usage, RAM, disk I/O, network traffic) and runs as a DaemonSet on every node.
	• kube-state-metrics monitors Kubernetes API object states (number of desired vs. available pod replicas, pod restart counts, node readiness, pending deployments).

Q3. Why did Grafana connect to http://prometheus-server instead of the EC2 public IP?

• Answer: Both Grafana and Prometheus run as Pods inside the same Kubernetes cluster (default namespace). Kubernetes CoreDNS automatically resolves service names (prometheus-server) to their internal ClusterIP, keeping traffic fast, private, and independent of external firewalls or changing public IPs.

Q4. What is the difference between a ClusterIP and a NodePort service in Kubernetes?

• Answer:
	• ClusterIP (default) exposes a service on an internal cluster IP reachable only from inside the cluster.
	• NodePort opens a static port (30000–32767) on every cluster node's IP address and forwards external traffic to the underlying ClusterIP service.

Q5. What happens to Prometheus metric data if the prometheus-server pod restarts without persistent storage?

• Answer: By default, Prometheus writes time-series data to local container storage (emptyDir), so historical metrics are lost if the pod is deleted or rescheduled. In production, a PersistentVolumeClaim (PVC) backed by cloud block storage (such as AWS EBS) is attached to retain TSDB data across pod restarts.

Q6. Why do we use Helm to install Prometheus and Grafana instead of plain YAML manifests?

• Answer: A full monitoring stack requires dozens of tightly coupled resources (Deployments, DaemonSets, StatefulSets, ConfigMaps, Secrets, RBAC Roles, ClusterRoleBindings, and Services). Helm packages these into versioned, parameterized charts that can be installed, upgraded, and rolled back with a single command.

### How Data Flows Through the Stack
1. **Exporters (`kube-state-metrics` & `node-exporter`)** collect raw cluster object states and host OS hardware utilization, exposing them as plain-text metrics on `/metrics` endpoints.
2. **Prometheus Server** periodically scrapes (pulls) those `/metrics` endpoints over HTTP and stores the data in its internal Time-Series Database (TSDB).
3. **Grafana** connects to Prometheus's internal Kubernetes ClusterIP (`http://prometheus-server`) and executes **PromQL** queries to render real-time graphs and dashboards.

---

## 2. Step-by-Step Commands & Architectural Breakdown

### Step 1: Provision Local Kubernetes Cluster
```bash
minikube start --driver=docker
• What it does: Launches a single-node Kubernetes cluster inside a Docker container, configuring the API server, etcd, scheduler, controller manager, and ~/.kube/config.

Step 2: Add Helm Repositories

bash
helm repo add prometheus-community https://github.io
helm repo add grafana https://github.io
helm repo update
Use code with caution.
• What it does: Registers the official community chart repositories and downloads the latest package metadata indexes locally.

Step 3: Deploy Prometheus Stack

bash
helm install prometheus prometheus-community/prometheus
Use code with caution.
• What it does: Deploys the complete Prometheus monitoring suite into the default namespace, including:
	• prometheus-server: Core scraper and TSDB engine.
	• prometheus-kube-state-metrics: Listens to the Kubernetes API server and generates metrics about deployments, pods, and nodes.
	• prometheus-prometheus-node-exporter: Runs as a DaemonSet to collect host-level CPU, RAM, and disk metrics.
	• prometheus-alertmanager: Handles alert deduplication, grouping, and routing.

Step 4: Deploy Grafana

bash
helm install grafana grafana/grafana
Use code with caution.
• What it does: Deploys the Grafana visualization server along with persistent configuration secrets and a ClusterIP service on port 80.

Step 5: Retrieve Grafana Admin Credentials

bash
kubectl get secret --namespace default grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
Use code with caution.
• What it does: Queries the Kubernetes Secret automatically generated by the Grafana Helm chart and decodes the Base64-encoded admin password.

Step 6: Expose Services & Port-Forward for External Access

bash
kubectl expose service prometheus-server --type=NodePort --target-port=9090 --name=prometheus-server-ext
kubectl expose service grafana --type=NodePort --target-port=3000 --name=grafana-ext
kubectl expose service prometheus-kube-state-metrics --type=NodePort --target-port=8080 --name=prometheus-kube-state-metrics-ext

# Forward ports on EC2 public interface
kubectl port-forward --address 0.0.0.0 svc/prometheus-server 9090:80 &
kubectl port-forward --address 0.0.0.0 svc/grafana 3000:80 &
kubectl port-forward --address 0.0.0.0 svc/prometheus-kube-state-metrics 8080:8080 &
Use code with caution.
• What it does: Creates external NodePort services and binds local EC2 ports (9090, 3000, 8080) to internal Kubernetes ClusterIP services so the UIs are reachable from an external browser.

Step 7: Connect Data Source & Import Dashboard

1. In Grafana (http://<EC2-PUBLIC-IP>:3000), navigate to Connections -> Data sources -> Add data source -> Prometheus.
2. Set Prometheus server URL to http://prometheus-server (internal Kubernetes DNS resolves this directly to Prometheus's ClusterIP).
3. Click Save & test, then navigate to Dashboards -> Import and load Dashboard ID 315 (or 6417).

3. Kubernetes & Monitoring Interview Questions


Q1. Does Prometheus use a Push or Pull model to collect metrics, and why?

• Answer: Prometheus primarily uses a Pull (HTTP scrape) model, where the Prometheus server periodically sends HTTP GET requests to target /metrics endpoints. Pulling prevents targets from overwhelming the monitoring server during traffic spikes and makes it easy to detect whether a service is down (up == 0). (For short-lived batch jobs, Prometheus offers the Pushgateway.)

Q2. What is the difference between node-exporter and kube-state-metrics?

• Answer:
	• node-exporter monitors host/machine-level hardware and OS metrics (CPU usage, RAM, disk I/O, network traffic) and runs as a DaemonSet on every node.
	• kube-state-metrics monitors Kubernetes API object states (number of desired vs. available pod replicas, pod restart counts, node readiness, pending deployments).

Q3. Why did Grafana connect to http://prometheus-server instead of the EC2 public IP?

• Answer: Both Grafana and Prometheus run as Pods inside the same Kubernetes cluster (default namespace). Kubernetes CoreDNS automatically resolves service names (prometheus-server) to their internal ClusterIP, keeping traffic fast, private, and independent of external firewalls or changing public IPs.

Q4. What is the difference between a ClusterIP and a NodePort service in Kubernetes?

• Answer:
	• ClusterIP (default) exposes a service on an internal cluster IP reachable only from inside the cluster.
	• NodePort opens a static port (30000–32767) on every cluster node's IP address and forwards external traffic to the underlying ClusterIP service.

Q5. What happens to Prometheus metric data if the prometheus-server pod restarts without persistent storage?

• Answer: By default, Prometheus writes time-series data to local container storage (emptyDir), so historical metrics are lost if the pod is deleted or rescheduled. In production, a PersistentVolumeClaim (PVC) backed by cloud block storage (such as AWS EBS) is attached to retain TSDB data across pod restarts.

Q6. Why do we use Helm to install Prometheus and Grafana instead of plain YAML manifests?

• Answer: A full monitoring stack requires dozens of tightly coupled resources (Deployments, DaemonSets, StatefulSets, ConfigMaps, Secrets, RBAC Roles, ClusterRoleBindings, and Services). Helm packages these into versioned, parameterized charts that can be installed, upgraded, and rolled back with a single command.

---
