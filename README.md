# AWS EC2 Monitoring with Prometheus and Python

This repository demonstrates a robust, pull-based monitoring architecture deployed on AWS using Amazon Linux 2023. It showcases the configuration of a central Prometheus server tracking system-level metrics via Node Exporter and custom application metrics from a Flask-based Python web application.

## 📸 Project Screenshots

### Prometheus Target Health
*All configured targets (Node Exporter and Python App) successfully connected and being scraped by the central Prometheus server.*
![Prometheus Targets Health](assets/targets-health.png)

### Python Application Metrics
*The Flask application exposing standard metrics on port 8000.*
![Python App Metrics](assets/web-app.png)

---

## 🏗️ Architecture

* **Prometheus Server:** Centralized monitoring server running on an EC2 instance.
* **Target Instances:** Additional EC2 instances instrumented with Node Exporter to track CPU, RAM, and disk utilization.
* **Python Application:** A custom Flask API utilizing the `prometheus-client` library to expose HTTP request metrics.

## 🛠️ Technology Stack

* **Cloud Provider:** Amazon Web Services (AWS)
* **OS:** Amazon Linux 2023 (AL2023)
* **Monitoring:** Prometheus v3.12.0, Node Exporter
* **Application:** Python 3, Flask

## 🚀 Deployment Instructions

### 1. Application Setup
Ensure Python 3 is installed on your target EC2 instance, then set up the virtual environment:

\`\`\`bash
cd app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 app.py
\`\`\`
*The app metrics will be exposed at `http://<EC2_IP>:8000/metrics`.*

### 2. Prometheus Setup
A sample configuration file is provided in the `prometheus/` directory. Ensure your AWS Security Groups allow inbound traffic on:
* `TCP 9090`: Prometheus UI
* `TCP 9100`: Node Exporter targets
* `TCP 8000`: Python Application metrics

## 👤 Author
**Badr Eldin Wael**