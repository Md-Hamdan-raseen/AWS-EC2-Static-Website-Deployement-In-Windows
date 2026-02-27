## 🏗 Architecture Overview

This project follows a single-tier architecture where a Windows EC2 instance hosts a static website using IIS Web Server.

### Architecture Flow

User (Browser)
        ↓
Internet
        ↓
Internet Gateway
        ↓
VPC (Default)
        ↓
Public Subnet
        ↓
Security Group (HTTP 80, RDP 3389)
        ↓
EC2 Instance (Windows Server 2022)
        ↓
IIS Web Server
        ↓
Static Website (HTML)

---

## 🧱 Architecture Components Explained

### 🌍 User (Client Browser)
The end user accesses the website using a public IP address through a web browser.

### 🌐 Internet Gateway
Allows communication between the EC2 instance and the internet.

### 🏢 VPC (Virtual Private Cloud)
Provides an isolated network environment in AWS where the EC2 instance is deployed.

### 📦 Public Subnet
The EC2 instance is placed inside a public subnet with a route to the Internet Gateway.

### 🔐 Security Group
Acts as a virtual firewall controlling inbound traffic:
- HTTP (Port 80) → Allows website access
- RDP (Port 3389) → Allows remote administration

### 💻 EC2 Instance (Windows Server 2019)
A virtual machine running Windows Server OS where IIS is installed.

### 🌐 IIS Web Server
Hosts and serves static HTML content from:
C:\inetpub\wwwroot

---

## 📊 Architecture Type

- Single-Tier Web Application
- Publicly Accessible Web Server
- Hosted in Default VPC
- Manual Deployment (No Automation)

---

## 🔒 Security Considerations

- Only required ports were opened
- Key-based secure password retrieval
- RDP access recommended to restrict to personal IP in production

---
