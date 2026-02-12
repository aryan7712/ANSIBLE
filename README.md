# Ansible Linux Provisioning & Security Hardening

## 📌 Project Overview

This project demonstrates Infrastructure as Code (IaC) using Ansible to provision and secure a Linux server.

The playbook performs automated server setup including:

- Base system configuration
- Docker installation
- User management
- Firewall configuration
- SSH hardening
- Fail2ban installation

The goal is to automate secure server provisioning using Ansible roles and best practices.

---

## 🛠 Technologies Used

- Ansible
- Linux (Ubuntu-based systems)
- Docker
- UFW Firewall
- Fail2ban

---

## 🏗 Project Structure

ansible-linux-provisioning/
│
├── inventory.ini
├── site.yml
│
├── group_vars/
│ └── all.yml
│
├── roles/
│ ├── common/
│ ├── docker/
│ └── security/


---

## 🚀 Role Breakdown

### 1️⃣ Common Role
- Updates system packages
- Installs essential utilities
- Creates non-root deploy user
- Configures SSH key authentication

### 2️⃣ Docker Role
- Adds Docker repository
- Installs Docker engine
- Enables Docker service
- Adds deploy user to docker group

### 3️⃣ Security Role
- Configures UFW firewall
- Allows SSH access
- Disables root login
- Installs and enables fail2ban

---

## 🔐 Security Enhancements

- Root login disabled
- Firewall enabled with default deny policy
- Intrusion prevention using fail2ban
- Non-root deployment user

---

## 🎯 Learning Outcomes

- Understanding Ansible roles structure
- Infrastructure as Code implementation
- Linux server provisioning automation
- Basic server hardening techniques
