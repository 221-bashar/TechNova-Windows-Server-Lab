# 🔐 TechNova Ltd. | Windows Server Cybersecurity Lab

## 📌 Project Overview

This project demonstrates the deployment of a secure centralized IT environment for **TechNova Ltd.**, a fictional organization with 20 employees.

The lab simulates a real enterprise setup with a Domain Controller managing identity, authentication, and security policies for client machines.

---

## 🏗️ Network Architecture

* **Subnet:** 10.0.2.0/24 (VMware VMnet2 - Isolated Network)
* **Domain:** technova.local
* **Domain Controller (DC1):** Windows Server 2016 (Static IP: 10.0.2.10)
* **Client (TN-CL01):** Windows 10 (DHCP)

This isolated environment ensures controlled testing and prevents external interference.

---

## 🛡️ Security Hardening (GPO)

### 1. Brute-Force Protection

* Account lockout threshold set to 3 attempts
  → Mitigates password guessing attacks

### 2. Application Control

* Restricted `cmd.exe` for standard users
  → Prevents abuse of command-line tools

### 3. Identity Protection

* Renamed built-in Administrator account
  → Reduces exposure to automated attacks

### 4. Legal / Awareness Controls

* Interactive logon banner enabled
  → Adds compliance and user awareness

---

## ⚠️ Threat Scenarios

### Scenario 1: Brute Force Attack

An attacker attempts multiple login attempts:

* Account is locked after 3 failures
* Attack is slowed and logged

### Scenario 2: Malicious User Execution

A standard user attempts to use command-line tools:

* Access is denied via GPO
* Reduces risk of privilege escalation

---

## 📊 Monitoring & Logging

* Windows Event Logs used to track:

  * Login attempts
  * Account lockouts
* Can be integrated with SIEM tools in real environments

---

## 🧠 Key Concepts Demonstrated

* Active Directory Management
* Group Policy Security Hardening
* Principle of Least Privilege
* Basic Threat Mitigation Techniques

---

## ⚡ Challenges & Learning

The main challenge was:

* Resolving **DNS issues** between client and Domain Controller

This reinforced:

* The importance of DNS in Active Directory environments
* Troubleshooting methodology in enterprise networks

---

## 🚀 Future Improvements

* Implement SIEM (e.g., Splunk / ELK)
* Add IDS/IPS for network monitoring
* Enable Multi-Factor Authentication (MFA)
* Apply Zero Trust Architecture principles

---

## 📂 Repository Structure

* `/Documentation` – Full report
* `/Screenshots` – Configuration proof
* `/Diagrams` – Network topology

---

## 🎯 Skills Demonstrated

* System Administration (Windows Server)
* Network Configuration (IP, DHCP, DNS)
* Security Hardening (GPO)
* Cybersecurity Fundamentals

---

## 👤 Author

Bashar Khateeb
