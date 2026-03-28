# Adding Application in SafeLine WAF

## 📌 Overview
This section explains how to add a web application (DVWA) into SafeLine WAF so that all traffic is filtered and protected.

---

## 🧰 Prerequisites
- SafeLine WAF installed and running
- Backend application (DVWA) running on a server
- Application accessible via IP and port (e.g., 192.168.1.5:8080)

---

## 🚀 Steps to Add Application

### Step 1: Login to Dashboard
- Open WAF browser:

https://<your-ip>:9443

- Enter admin credentials

---

### Step 2: Navigate to Applications
- Go to **Applications** section
- Click on **"Add Application"**



---

### Step 3: Configure Application

Enter the following details:

- **Application Name**: DVWA
- **Domain Name**: www.webserver.bhuvi (its my custom domain do your own in /etc/hosts)
- **Listening Port**: 443 (delete port 80 for security reason)
- **Upstream** : http://192.168.1.5:8080

![WAF Downloading](../screenshots/ubuntu/add_application.png)
---

### Step 4: Save Configuration
- Click **Save**
- SafeLine will now act as a reverse proxy

---

## 🔄 Traffic Flow


User → SafeLine WAF → DVWA Server


✔ All incoming traffic is inspected before reaching the application.

---

## 🧪 Testing the Application

Open browser:

http://www.webserver.bhuvi (DVWA)


✔ If configured correctly:
- DVWA login page should load  
- Traffic is now protected by SafeLine  

---

## ⚠️ Troubleshooting

### Issue: Default Apache Page Showing
- Check backend port (should be 8080 for DVWA)
- Ensure Apache is running
- Verify correct IP in SafeLine

---

### Issue: Domain Not Working
- Add entry in `/etc/hosts`:

192.168.1.5 webserver.bhuvi


---

## 📸 Screenshot


![Hosts - ubuntu](../screenshots/ubuntu/hosts_ubuntu.png) 
![Hosts - kali](../screenshots/ubuntu/kali/etc_hostsdns.png) 
![opened in SSL as per WAF configuration](../screenshots/ubuntu/httpsaddressssl.png)
![DVWA](../screenshots/ubuntu/kali/dvwahttps.png)

---

## ✅ Conclusion
The application is successfully integrated with SafeLine WAF, enabling traffic filtering and protection against web attacks.