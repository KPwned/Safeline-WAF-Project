# 🔐 Creating Private SSL Certificate

## 📌 Overview
This section explains how to create a self-signed (private) SSL certificate to enable HTTPS for the web application protected by SafeLine WAF.

---

## 🎯 Objective
- Enable secure HTTPS connection  
- Encrypt traffic between client and server  
- Use self-signed certificate for lab/testing  

---

##  Step 1: Generate Private Key

```bash
openssl genrsa -out private.key 2048
```bash
![Key generation](../screenshots/ubuntu/priv_key.png)
```

## Step 2: Generate Certificate Signing Request (CSR)
openssl req -new -key private.key -out request.csr
![csr-cert](../screenshots/ubuntu/priv_cs_creation'.png)
![Certificate](../screenshots/ubuntu/priv_cert_creation.png)




✔ Enter details:

Country
State
Organization
Common Name (domain, e.g., webserver.bhuvi)

🛠️ Step 3: Generate Self-Signed Certificate
```bash
openssl x509 -req -days 365 -in request.csr -signkey private.key -out certificate.crt
```

✔ Certificate valid for 365 days

📁 Generated Files
private.key → Private key
request.csr → Certificate request
certificate.crt → SSL certificate

## Step 4: Configure in SafeLine
Go to SafeLine Dashboard
Navigate to SSL/TLS Settings
Upload:
Certificate (certificate.crt)
Private Key (private.key)
Enable HTTPS (Port 443)

![cert added](../screenshots/ubuntu/ssl_cert_added.png)
## Step 5: Access Application

Open browser:

http://webserver.bhuvi (notice it will convert http request to https)

✔ You may see a warning (self-signed cert)
✔ Proceed to continue

![ssl](../screenshots/ubuntu/httpsaddressssl.png)

⚠️ Notes
This certificate is for testing only
Browsers will show "Not Secure" warning
For production, use trusted CA certificates
📸 Screenshot

Add your screenshot here: