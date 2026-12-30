# 🔐 SSH Hands-On Cybersecurity Lab

## 📌 Project Overview

This project documents my hands-on learning and practical experience with **SSH (Secure Shell)** in a virtual cybersecurity lab environment using Kali Linux.

The main objective of this lab was to understand how SSH provides secure remote access between Linux systems and how network discovery can be performed using Nmap.

## 🎯 Objectives

- Understand the fundamentals of SSH.
- Learn how to establish secure remote connections.
- Practice remote login between Linux systems.
- Identify active devices on a local network.
- Understand SSH port scanning using Nmap.
- Improve Linux terminal and networking skills.

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Linux operating system for lab practice |
| Oracle VirtualBox | Virtual machine environment |
| OpenSSH | Secure remote access |
| Nmap | Network discovery and port scanning |
| Linux Terminal | Executing networking commands |

## 💻 Lab Environment

- **Operating System:** Kali Linux
- **Virtualization:** Oracle VirtualBox
- **Connection Type:** SSH
- **Network:** Local lab network
- **Target:** Another Linux system in my authorized lab

## 🔬 Practical Activities

### 1. Network Interface Configuration

Used the following command to identify network interfaces and IP addresses.

```bash
ip a
```

This helped me understand the network configuration of my Kali Linux system.

### 2. Network Discovery Using Nmap

Performed a network scan to identify active devices on my local lab network.

```bash
sudo nmap -sn 192.168.1.0/24
```

This command helped identify active hosts within the authorized lab network.

### 3. SSH Port Scanning

Scanned a lab system to check whether the SSH service was available.

```bash
sudo nmap 192.168.1.120
```

**Observation:** TCP port 22 was identified as open, indicating that an SSH service was available.

### 4. Establishing an SSH Connection

Used SSH to connect remotely to another Linux system.

```bash
ssh username@target-ip
```

Replaced `username` with the remote Linux username and `target-ip` with the target system's IP address.

### 5. Remote Login Verification

After entering the correct password, I successfully accessed the remote Linux system through the terminal.

This helped me understand how SSH enables secure remote administration.

## 📸 Screenshots and Lab Evidence

This repository includes screenshots of my practical activities:

- Network interface information using `ip a`.
- Network discovery using Nmap.
- SSH port identification.
- Successful SSH remote connection.
- Remote Linux terminal access.

## 📚 Key Learnings

Through this hands-on lab, I learned:

- Basics of SSH and secure remote access.
- How to connect Linux systems remotely.
- How to identify active devices using Nmap.
- How to check open network ports.
- Basic Linux networking commands.
- Practical experience with remote Linux administration.

## 🔒 Security Note

SSH provides encrypted communication between systems. It is important to use strong authentication, protect SSH credentials and restrict remote access to trusted users.

## ⚠️ Disclaimer

This project was performed in my own authorized virtual lab environment for educational and cybersecurity learning purposes. All network scanning and SSH testing were conducted on systems within my authorized lab.

## 👨‍💻 Author

**Adithyan Biju**

Cybersecurity Student | Hands-On Lab Practice

**Learning • Practicing • Improving**

