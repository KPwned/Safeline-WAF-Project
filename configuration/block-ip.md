# 🚫 Blocking IP Address in SafeLine WAF

## Overview
This section explains how to block a malicious IP address in SafeLine WAF to prevent unauthorized or suspicious access to the web application.

---

## Objective
- Restrict access from specific IP addresses  
- Prevent attacks such as brute force, scanning, or repeated malicious requests  

---

## Steps to Block IP

### Step 1: Login to SafeLine Dashboard
Open browser:
```bash
https://<your-ip>:9443
```
- Enter admin credentials

---

### Step 2: Navigate to Allow/Deny
![](../screenshots/ubuntu/allow_deny_log.png)
![](../screenshots/ubuntu/allow_dashboard.png)
![](../screenshots/ubuntu/allow_deny.png)

---

### Step 3: Add IP Address
- Click on **Add IP**
- Enter the IP address (Example):192.168.1.5

- Select action: **Block**

---

### Step 4: Save Configuration
- Click **Save**
- The IP is now blocked

---

## 🔄 How It Works
- SafeLine checks incoming requests
- If the request matches a blocked IP:
  - Access is denied immediately  
  - Request does not reach backend server  

---

## 🧪 Testing IP Block

### Method 1: Browser Test
- Try accessing the application from the blocked IP  
✔ Result: Access denied / blocked page  
![Access Forebidden](../screenshots/ubuntu/kali/access_forebidden.png)
---

