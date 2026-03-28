# 🧪 Attack Simulation in SafeLine WAF

## 📌 Overview
This section demonstrates how different attacks were simulated on the DVWA application to test the effectiveness of SafeLine WAF.

---

## 🎯 Objective
- Simulate real-world attacks  
- Verify WAF detection and blocking  
- Analyze security logs  

---

## 🔴 1. SQL Injection (SQLi) Attack

### 📌 Description
SQL Injection is used to manipulate database queries by injecting malicious input.

---

### 🧪 Test Payloads
```bash
' OR 1=1 --
```

---

### 🚀 Steps
1. Open DVWA login page  
2. Enter payload in username/password field  
3. Submit request  

![SQLI](../screenshots/ubuntu/kali/sqli_dvwa.png)

---

### ✅ Expected Result
- Request is blocked by SafeLine  
- Error or blocked message displayed  
- Entry logged in WAF dashboard  

![Access Forebidden](../screenshots/ubuntu/kali/access_for.png)
---

## 🟡 2. DOS Attack

### 📌 Description
DOS Attack (Denial of service attack)

---

### Try to access multiple options in DVWA page
WAF immediately blocks
![http_flood](../screenshots/ubuntu/http_flood_dashboard.png)
![http_flood](../screenshots/ubuntu/http_flood_options.png)
![http_flood](../screenshots/ubuntu/http_flooddas.png)
![http_flood](../screenshots/ubuntu/httpfloodeditrules.png)
![http_flood](../screenshots/ubuntu/http_flood_dashboard.png)
![http_flood](../screenshots/ubuntu/kali/access_forebidden.png)
---

# Statistic Dashboard

![](../screenshots/ubuntu/statistics.png)