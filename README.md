# AWS EC2 Multi-Runtime Monitoring with Prometheus

This repository demonstrates a robust, pull-based monitoring architecture deployed on AWS using Amazon Linux 2023. It showcases the configuration of a central Prometheus server tracking system-level metrics, container metrics, and custom application metrics across multiple runtimes (Python, Java, and Node.js).

## 📸 Project Screenshots

### Prometheus Target Health
*All configured targets (Node Exporter, cAdvisor, and multi-runtime applications) successfully connected and being scraped by the central Prometheus server.*
![Prometheus Targets Health](assets/targets-health.png)

### Python Application Metrics
*The Flask application exposing standard metrics.*
![Python App Metrics](assets/web-app.png)

---

## 🏗️ Architecture

* **Prometheus Server:** Centralized monitoring server running on an EC2 instance.
* **Infrastructure Metrics:** Node Exporter tracking system-level CPU, RAM, and disk utilization.
* **Container Metrics:** Google cAdvisor deployed via Docker Compose to monitor container resource usage.
* **Application Metrics (Multi-Runtime):**
  * **Python (Flask):** Custom API utilizing the `prometheus-client` library.
  * **Java (Spring Boot):** Application exposing JVM metrics via Micrometer (`/actuator/prometheus`).
  * **Node.js:** Application exposing runtime metrics.

## 🛠️ Technology Stack

* **Cloud Provider:** Amazon Web Services (AWS)
* **OS:** Amazon Linux 2023 (AL2023)
* **Monitoring:** Prometheus v3.12.0, Node Exporter, cAdvisor
* **Containerization:** Docker, Docker Compose
* **Languages/Frameworks:** Python 3 (Flask), Java 17 (Spring Boot, Maven), Node.js (npm)

## 🚀 Deployment Instructions

### 1. Prometheus Setup
A complete configuration file is provided in the `prometheus/` directory. Ensure your AWS Security Groups allow inbound traffic on:
* `TCP 9090`: Prometheus UI
* `TCP 9100`: Node Exporter
* `TCP 8080`: Java Application & cAdvisor
* `TCP 8000`: Python Application
* `TCP 3000`: Node.js Application

### 2. Application Setup (Target EC2)
Ensure Python 3, Java 17, Node.js, and Docker are installed on your target instance.

**Run the Python App:**
\`\`\`bash
cd app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 app.py
\`\`\`

**Run the Java App:**
\`\`\`bash
git clone https://github.com/HaythamMohamd/spring-prometheus-demo.git
cd spring-prometheus-demo
mvn spring-boot:run
\`\`\`

**Run the Node.js App:**
\`\`\`bash
git clone https://github.com/HaythamMohamd/nodejs-app-for-prometheus.git
cd nodejs-app-for-prometheus
npm install
node index.js
\`\`\`

### 3. cAdvisor Setup (Target EC2)
Use the provided Docker Compose file to spin up container monitoring:
\`\`\`bash
cd cadvisor
docker compose up -d
\`\`\`

## 👤 Author
**Badr Eldin Wael**