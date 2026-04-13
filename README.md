# ELK Stack (Docker) + Winlogbeat Lab (VirtualBox)

## Overview
The ELK Stack is composed of:
- **Elasticsearch** → stores and indexes logs  
- **Logstash** → processes and transforms incoming logs  
- **Kibana** → visualizes and explores data  
- **Winlogbeat / Beats** → ships logs from endpoints (Windows/Linux)

This lab setup allows you to:
- Collect **Windows Event Logs** (Security, System, Application)
- Forward logs through **Logstash**
- Visualize logs in **Kibana**
- Test detections by generating events (failed logons, PowerShell activity, Sysmon, etc.)

---

## Architecture

```
Windows Server (Winlogbeat)
        |
        v
   Logstash (5044)
        |
        v
Elasticsearch (9200)
        |
        v
    Kibana (5601)
```

---

## My lab environment (VirtualBox)
I used **two virtual machines**:
- **Ubuntu VM** (runs Docker + ELK)  
  - IP: `192.168.0.3`
- **Windows Server 2019 VM** (sends logs with Winlogbeat)  
  - IP: `192.168.0.10`
  - Configured with **Active Directory (AD DS)**

Both VMs must be on the **same network**.  
In my case I used a **VirtualBox NAT Network**: `192.168.0.0/24`.

---

## Features
- Docker-based deployment (easy setup)
- Centralized log collection
- Windows Event Log monitoring (Security/System/Application)
- Supports Sysmon + PowerShell logs (if enabled on Windows)
- Log processing pipeline via Logstash
- Ready for SOC / cybersecurity simulation labs

---

## Prerequisites
- Docker
- Docker Compose (v2 recommended: `docker compose`)
- A Windows machine/VM for Winlogbeat testing (Windows Server 2019 used here)
- VirtualBox (optional, if you want a full VM lab)

### Linux note (required by Elasticsearch)
On Ubuntu/Linux:
```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl --system
```

---

## Installation

Clone the repository:
```bash
git clone https://github.com/SouMej/ELK-Stack.git
cd ELK-Stack
```

Start the stack:
```bash
docker compose up -d
```

Check running containers:
```bash
docker ps
```

---

## Access services

| Service | URL |
|--------|-----|
| Kibana | http://localhost:5601 |
| Elasticsearch | http://localhost:9200 |

Test Elasticsearch:
```bash
curl http://localhost:9200
```

---

## Winlogbeat setup (Windows → Logstash)

1) Install **Winlogbeat** on the Windows Server.

2) Edit `winlogbeat.yml` and set Logstash output to the Ubuntu VM IP:
```yaml
output.logstash:
  hosts: ["192.168.0.3:5044"]
```

3) Start Winlogbeat (PowerShell as Admin):
```powershell
Start-Service Winlogbeat
```

---

## Kibana usage
After logs are received:
1. Open Kibana → **Discover**
2. Create a data view / index pattern (example):
   - `logs-*` (this matches the Logstash output index in this repo)
3. Start exploring events

---

## Testing / attack simulation (lab)
To verify the pipeline, generate events on the Windows VM, for example:
- Failed login attempts
- PowerShell commands
- Sysmon events (if Sysmon is installed and configured)

Then check in Kibana → **Discover**.

---

## Project structure

```
ELK-Stack/
├── docker-compose.yml
├── .env
├── elasticsearch/
│   └── config/
├── kibana/
│   └── config/
├── logstash/
│   ├── config/
│   └── pipeline/
└── winlogbeat.yml
```
