# AWS EC2 Static Website Deployment (Windows Server + IIS)

## 📌 Project Overview

This project demonstrates how to deploy a static HTML website on an AWS EC2 Windows Server instance using Internet Information Services (IIS).  

The objective of this project is to gain hands-on experience with:
- EC2 provisioning using Windows AMI
- Remote Desktop (RDP) access
- IIS Web Server installation and configuration
- Security Group configuration
- Cloud networking basics
- Instance lifecycle and cost optimization

The website is publicly accessible through the EC2 Public IPv4 address.

---

## 🏗 Architecture Overview

User (Browser)
        ↓
Internet
        ↓
Security Group (Allows HTTP & RDP)
        ↓
EC2 Instance (Windows Server 2022)
        ↓
IIS Web Server
        ↓
Static Website (HTML)

---

## ☁️ AWS Services Used

- Amazon EC2 – Windows Server hosting the website
- Security Group – Firewall rules controlling inbound access
- VPC (Default) – Network environment
- Internet Gateway – Enables internet connectivity
- Key Pair – Used to decrypt Administrator password

---

## ⚙️ Implementation Steps

### 1️⃣ Launch EC2 Instance
- Selected Windows Server 2019 Base AMI
- Instance type: t3.micro (Free Tier eligible – limited hours)
- Created and downloaded key pair
- Configured Security Group:
  - RDP (Port 3389)
  - HTTP (Port 80)

### 2️⃣ Connect Using RDP
- Selected instance in EC2 Console
- Clicked “Connect” → RDP Client
- Decrypted Administrator password using key pair
- Logged in via Remote Desktop

### 3️⃣ Install IIS Web Server
- Opened Server Manager
- Selected “Add Roles and Features”
- Installed “Web Server (IIS)” role
- Completed installation

### 4️⃣ Deploy Static Website
- Navigated to:
  C:\inetpub\wwwroot
- Removed default IIS file
- Created `index.html`
- Added custom HTML content
- Saved file

### 5️⃣ Validate Deployment
- Verified IIS running
- Accessed website using:
  http://44.222.67.182
- Confirmed successful page load

---

## 🔐 Security Configuration

- Allowed only required inbound ports (80 and 3389)
- Used key-based secure password decryption
- Restricted RDP access (recommended: allow only personal IP in production)

---

## 💰 Cost Optimization

- Used Free Tier eligible instance type
- Stopped instance when not in use
- Terminated instance after testing to avoid charges

---

## 📸 Project Screenshots

![EC2 Running](Screenshots/ec2-running.png)
![Security Group](Screenshots/security-group.png)
![IIS Installed](Screenshots/iis-installed.png)
![Website Output](Screenshots/website-output.png)

---

## 📚 Key Learnings

- Windows EC2 provisioning
- RDP remote administration
- IIS installation and configuration
- Web hosting in Windows environment
- AWS security group configuration
- Instance lifecycle management

---

