# Cyber Security Internship — Task 1: Network Scan

## 🎯 Objective
Perform a scan of the local network to identify open ports and understand potential security exposures.

## 🛠 Tools Used
- **Nmap v7.98** – for port scanning  
- **Windows PowerShell** – for executing commands and exporting results  

## 💻 Commands Executed
```bash
nmap -sS 192.168.1.0/24
nmap -sS 192.168.1.0/24 -oN scan-results.txt
