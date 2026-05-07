## Install instructions
Setting up a **Stalwart Mail Server** on an Ubuntu VPS with Nginx involves several steps. Stalwart Mail is a lightweight and efficient email server that supports IMAP, SMTP, and JMAP protocols. Below is a detailed guide to help you install and configure it on your Ubuntu VPS.

---

### **Prerequisites**
1. **Ubuntu VPS** with root or sudo privileges.
2. **Domain Name** pointed to your VPS's IP.
3. Basic familiarity with Linux command-line tools.
---
### **SUpdate /etc/hosts**
```bash
127.0.0.1 localhost
YOUR_SERVER_IP mail.example.com mail
```

### **Open Required Ports**
```bash
sudo ufw allow 22,25,465,587,143,993,4190,80,443/tcp
sudo ufw enable
```

### **Step 1: Update the System**
```bash
sudo apt update && sudo apt upgrade -y
hostnamectl set-hostname new-hostname
```

### **Step 2: install Stalwart Mail Server on Linux**
To install Stalwart Mail Server on Linux or MacOS, execute the following command in your terminal:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://get.stalw.art/install.sh -o install.sh
sudo sh install.sh
```

```htm
✅ Configuration file written to /opt/stalwart/etc/config.toml
🔑 Your administrator account is 'admin' with password 'password'.
Created symlink /etc/systemd/system/multi-user.target.wants/stalwart.service → /etc/systemd/system/stalwart.service.
🎉 Installation complete! Continue the setup at http://IP.:8080/login
```
### **Important**
Get the TLS by using stalwart acme challenges before installing nginx or certbot
```bash
Server->Network settings
Hostname: mail.example.com
```
```bash
Directory Id: Auth
Challenge type: TLS-ALPN-01
Contact Email: email@example
Subject names: mail.example.com
```

### **Step 6: Configure Nginx for Stalwart Mail**
Edit the Nginx configuration to reverse-proxy the JMAP service:
```bash
sudo nano /etc/nginx/sites-available/mail
```
Add the following:
```nginx
server {
    listen 80;
    server_name mail.scholarsjournal.online;

    location / {
        proxy_pass http://127.0.0.1:8080;
    }
}
```

Enable the configuration:
```bash
sudo ln -s /etc/nginx/sites-available/mail /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/site.name /etc/nginx/sites-enabled/ (for other website)
sudo nginx -t
sudo systemctl reload nginx
```

### **Step 3: Restart service**
```console
sudo systemctl restart stalwart
```

### **Step 4: If you host any website**
Edit the Nginx configuration to reverse-proxy the JMAP service:
```bash
sudo nano /etc/nginx/sites-available/site.name
```
```
server {
    listen 80;
    server_name scholarsjournal.online www.scholarsjournal.online;

    root /var/www/html;
    index index.html;
}
```
### **SSL Setup (Let’s Encrypt)**
```bash
sudo apt update
sudo apt install certbot -y
```

### **SSL Setup (Let’s Encrypt)**
```bash
sudo certbot --nginx -d example.com -d www.example.com -d mail.example.com
```