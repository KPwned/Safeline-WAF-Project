# 🛡️ Custom Rules in SafeLine WAF

##  Overview
This section explains how to create custom security rules in SafeLine WAF to detect and block common web attacks such as SQL Injection (SQLi) and Cross-Site Scripting (XSS).

---

##  Objective
- Identify malicious request patterns  
- Block harmful inputs before reaching the application  
- Improve overall security of the web application  

---

## Steps to Create Custom Rule

### Step 1: Login to SafeLine Dashboard
Open browser:
https://192.168.1.5

- Enter admin credentials  

---

### Step 2: Navigate to Security Rules
- Allow/Deny
- Hit Rules
- And add rules with attacker ip

![Rules](../screenshots/ubuntu/add_rules.png)
---

### Step 3: Configure Rule

Enter the following details:

- **Rule Name**: Block kali 
- give ip to block