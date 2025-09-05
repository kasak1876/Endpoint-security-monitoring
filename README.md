Endpoint Security & Monitoring – Internee.pk Project

This project implements Endpoint Security & Monitoring to protect devices and servers from malware, unauthorized access, and suspicious activities.
It is powered by Wazuh (EDR), Sysmon, File Integrity Monitoring (FIM), and Threat Intelligence integration with MalwareBazaar.

🎯 Objectives

Deploy EDR (Endpoint Detection & Response) using Wazuh

Monitor file integrity and user activity for anomalies

Automate alerts and active response for suspicious behavior

Enrich detections with Threat Intelligence (MalwareBazaar)

📦 Features & Deliverables

✅ Dockerized Wazuh stack (Manager, Indexer, Dashboard)
✅ Agent installation scripts for Windows & Linux
✅ Sysmon configuration for deep process & network monitoring
✅ File Integrity Monitoring (FIM) on sensitive directories
✅ Threat Intelligence integration (hashes from MalwareBazaar)
✅ Detection rules for brute-force, after-hours logons, RDP usage
✅ Automated alerts via Email/Slack + Active Response (IP blocking)

🗂️ Project Structure
endpoint-security-monitoring/
│── docker-compose.yml          # Wazuh Manager/Indexer/Dashboard
│── ossec.local.conf            # Manager configuration
│── rules/local_rules.xml       # Custom rules
│── active-response/block-ip.sh # Active response script
│── ti/malwarebazaar_pull.py    # Threat intelligence fetcher
│── sysmon/sysmon.xml           # Sysmon baseline config
│── agents/install_windows.ps1  # Windows agent installer
│── agents/install_linux.sh     # Linux agent installer
│── README.md                   # Project documentation

🚀 Deployment Steps

Clone repo

git clone https://github.com/kasak1876/Endpoint-security-monitoring.git
cd Endpoint-security-monitoring


Start Wazuh stack (Docker Compose)

sudo docker compose up -d


Install agents

On Windows: Run agents/install_windows.ps1 as Administrator

On Linux: Run agents/install_linux.sh

Deploy Sysmon on Windows

Sysmon64.exe -accepteula -i sysmon/sysmon.xml


Enable Threat Intelligence integration

Schedule ti/malwarebazaar_pull.py via cron to fetch IOCs every 2h.

Access Dashboard
Visit: http://localhost:5601

📊 Dashboards & Alerts

EDR Overview: Top hosts, users, processes

Auth Monitoring: Failed vs successful logons, brute-force attempts

FIM Events: File changes with details & diffs

TI Matches: MalwareBazaar hash detections

Active Response: Automatic IP blocking & user isolation

🧪 Testing

Simulate brute-force (multiple failed logins) → Alert fires

Create/change file in monitored directory → FIM event

Run test hash (from MalwareBazaar) → TI detection alert

Connect RDP from external IP → Alert & possible block

👨‍💻 Author

Kasak Makhija – Computer Science Student
🔗 LinkedIn: https://www.linkedin.com/in/yourprofile

📂 GitHub: https://github.com/kasak1876

🌐 Live Deployment
If deployed: https://your-live-url.com

🏁 Acknowledgments
Wazuh Documentation
Sysmon Config Community
MalwareBazaar
