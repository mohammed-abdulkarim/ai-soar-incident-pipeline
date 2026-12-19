Automated AI SOAR Incident Response Pipeline

An end-to-end Security Orchestration, Automation, and Response (SOAR) pipeline hosted on Microsoft Azure. This project automates security alert triage, local AI threat analysis using DeepSeek-R1, executive PDF report generation, cloud artifact storage, and real-time visualization via a custom SOC Analyst Web Dashboard.

Overview

Security Operations Centers (SOCs) often face alert fatigue and spend valuable time manually investigating incidents and drafting reports. This pipeline automates the entire Tier-1 to Tier-3 triage and reporting workflow:
1. Real-Time Alert Ingestion: Receives JSON security alerts via an n8n Webhook endpoint from Wazuh SIEM (or simulated attack payloads).
2. Automated Severity Triage: Filters out low-priority noise using conditional logic (If node), routing only High and Critical severity alerts for deep investigation.
3. Private AI Threat Analysis: Processes alert telemetry locally on an Azure Virtual Machine using Ollama running DeepSeek-R1 (1.5b), generating structured Executive Summaries, Threat Analyses, Indicators of Compromise (IoCs), and Remediation Steps with zero external API data exposure.
4. Incident State & Audit Logging: Persists structured incident metadata and analysis records inside an n8n Data Table.
5. Executive PDF Report Generation: Transforms the AI output into a styled HTML5/CSS3 security report and renders a print-ready A4 PDF via a containerized Gotenberg (headless Chromium) engine.
6. Cloud Storage & SOC Dashboard Delivery: Uploads each generated PDF (INC-XXXX.pdf) to Azure Blob Storage, updates the database record with the download link, and exposes a REST API (GET) consumed by a dark-mode SOC Web Dashboard for one-click PDF downloads.

Tech Stack & Components


Component	Technology	Role in Pipeline
Cloud Infrastructure
	Microsoft Azure VM (Ubuntu Linux)	Hosts Docker containers, orchestration engine, and local LLM runtime
Orchestration Engine
	n8n (Self-Hosted Docker)	Manages event triggers, branching logic, data transformations, and APIs
SIEM / Alert Source
	Wazuh SIEM / REST Webhook	Generates and pushes real-time JSON security alerts via HTTP POST
AI Threat Intelligence
	Ollama + DeepSeek-R1 (1.5b)	Performs offline, privacy-preserving threat analysis and remediation drafting
PDF Rendering Engine
	Gotenberg (Docker)	Converts HTML5/CSS3 templates into executive A4 PDF reports
Cloud Object Storage
	Azure Blob Storage	Stores generated .pdf incident reports with direct HTTPS download access
Frontend Dashboard
	HTML5, CSS3, Vanilla JavaScript	Displays live incidents from n8n API with one-click PDF report downloads


Repository Structure

├── assets/
│   └── architecture.png          # System architecture diagram
├── dashboard/
│   └── dashboard.html            # Dark-mode SOC Analyst Web Dashboard
├── workflows/
│   ├── soar-alert-ingest.json    # Main n8n SOAR automation workflow
│   └── dashboard-api.json        # n8n GET API endpoint for dashboard data
└── README.md                     # Project documentation


Show Code
Download diagram SVG

Setup & Deployment Guide


1. Azure Virtual Machine & Services Setup

Provision an Ubuntu VM on Microsoft Azure (minimum 4GB–8GB RAM recommended for local LLM inference) and ensure inbound ports 5678 (n8n) and 22 (SSH) are configured in your Network Security Group (NSG).
Install and start Ollama and Gotenberg:
bash

# Install Ollama and configure it to listen for Docker bridge connections

curl -fsSL https://ollama.com | sh
sudo mkdir -p /etc/systemd/system/ollama.service.d
printf "[Service]\nEnvironment=\"OLLAMA_HOST=0.0.0.0\"\n" | sudo tee /etc/systemd/system/ollama.service.d/override.conf
sudo systemctl daemon-reload
sudo systemctl restart ollama

# Pull the DeepSeek-R1 model
ollama pull deepseek-r1:1.5b


# Start Gotenberg container for HTML-to-PDF rendering

docker run -d --name gotenberg --restart unless-stopped -p 3000:3000 gotenberg/gotenberg:8
Use code with caution.

2. Azure Blob Storage Configuration

1. Create an Azure Storage Account and a Blob container named security-reports.
2. Enable Blob anonymous read access (or configure a read-only SAS token) so analysts can download reports directly from the dashboard.
3. Copy your Storage Account Name and Access Key into the n8n Azure Storage node credentials.

3. n8n Workflow Configuration

1. Main SOAR Pipeline (POST /webhook/soar-alert-ingest):
	• Webhook: Listens for incoming JSON security alerts (alert_id, severity, src_ip, rule_name).
	• If Node: Filters where severity equals High or Critical.
	• Basic LLM Chain + Ollama Chat Model: Connects to http://172.17.0.1:11434 (deepseek-r1:1.5b) to generate structured incident reports.
	• Data Table (Insert row): Saves incident metadata into Soar_Automation_Project.
	• Edit Fields + Convert to File: Wraps the AI report in an executive HTML/CSS template and outputs index.html.
	• HTTP Request: Sends index.html (multipart/form-data) to http://172.17.0 to generate the PDF.
	• Azure Storage (Create blob): Uploads {{ Incident_ID }}.pdf to the security-reports container.
	• Data Table (Update row): Attaches the live Azure PDF_URL to the corresponding Incident_ID record.
2. Dashboard API (GET /webhook/get-reports):
	• Queries all rows from Soar_Automation_Project and returns them as JSON with CORS (*) enabled.

4. Running the SOC Dashboard

1. Open dashboard/dashboard.html and set VM_IP to your Azure VM's Public IP address.
2. Open dashboard.html in any modern web browser to monitor incoming incidents and download generated PDF reports.

Testing the Pipeline

Simulate a high-severity security alert from PowerShell or terminal:

powershell

$ip = "<YOUR_AZURE_VM_IP>"
$body = '{"alert_id":"INC-9046","severity":"High","src_ip":"185.220.101.4","rule_name":"Suspicious Outbound C2 Beacon Traffic"}'

Invoke-RestMethod -Method Post -Uri "http://$ip:5678/webhook/soar-alert-ingest" -ContentType "application/json" -Body $body

Use code with caution.
Once processed, the incident appears on the SOC Analyst Web Dashboard alongside a Download PDF button linking directly to the styled executive report hosted on Azure Blob Storage.

Key Takeaways & Security Design Choices

• Data Privacy: By running DeepSeek-R1 locally via Ollama rather than sending logs to external third-party AI APIs, sensitive internal IP addresses and security telemetry remain within the Azure Virtual Network.
• Decoupled Microservices: Separating orchestration (n8n), AI inference (Ollama), PDF rendering (Gotenberg), and artifact storage (Azure Blob) ensures each component can scale or be upgraded independently.
