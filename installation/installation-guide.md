

# ⚙️ SafeLine WAF Installation Guide

## 📌 Overview
This guide explains how to install and set up SafeLine WAF using Docker. SafeLine acts as a reverse proxy to protect web applications from attacks like SQL Injection, XSS, and brute force.

---

## 🧰 Prerequisites
- Linux system (Ubuntu/Kali recommended)
- Docker installed
- Minimum:
  - 1 CPU
  - 1 GB RAM
  - 5 GB Storage

---
# ⚙️ SafeLine WAF Installation Guide

## Install Docker
```bash
sudo apt update
sudo apt install docker.io -y
```

## 🚀 Automatic Installation

Run the following command:

```bash
bash -c "$(curl -fsSLk https://waf.chaitin.com/release/latest/manager.sh)" -- --en
```
This will:

Install Docker (if not installed)
Pull SafeLine images
Configure and start services automatically

![WAF Downloading](../screenshots/ubuntu/wafdownloadingpage.png)

## Access SafeLine Dashboard

After installation, open your browser:

```bash
https://192.168.1.5:9443

```
![Login dashboard](../screenshots/ubuntu/waf_login.png)
## Get Admin Login Credentials

Run this command:

docker exec safeline-mgt resetadmin

✔ It will display:

Username:admin
Password:*****

![WAF Downloading](../screenshots/ubuntu/waf_password.png)

## (Optional) Manual Installation

Step 1: Install Docker

```bash
curl -sSL https://get.docker.com/ | bash
```
Step 2: Setup Directory

```bash
mkdir -p /data/safeline && cd /data/safeline
```

Step 3: Download Configuration
```bash
wget https://waf.chaitin.com/release/latest/compose.yaml
```

Step 4: Create Environment File

```bash
touch .env
```

Add the following to it

SAFELINE_DIR=/data/safeline
IMAGE_TAG=latest
MGT_PORT=9443
POSTGRES_PASSWORD=yourpassword
SUBNET_PREFIX=172.22.222
IMAGE_PREFIX=chaitin
Step 5: Start Services
docker compose up -d

## How It Works

SafeLine WAF acts as a reverse proxy, meaning:

All user traffic passes through SafeLine
Malicious requests are filtered
Only safe traffic reaches the backend application (e.g., DVWA)

