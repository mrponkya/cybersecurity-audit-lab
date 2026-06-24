# cybersecurity-audit-lab
# 🔍 Physical & Virtual Machine Security Audit — BIA Lab

**Module:** Cybersecurity Audit | Cybersecurity & Ethical Hacking  
**Student:** Rishi Ponkya  
**Tools Used:** Kali Linux · Metasploit · Metasploitable 2 · Nmap · Burp Suite

> ⚠️ All exploitation was performed against Metasploitable 2 — a deliberately vulnerable VM designed for security training. No real systems were targeted.

---

## 📌 What This Project Covers

This project involved conducting a **dual-scope cybersecurity audit** covering both physical security controls and virtual machine security. The virtual component used **Kali Linux as the attacker machine** against **Metasploitable 2 as the intentionally vulnerable target**, simulating a real penetration test and audit engagement.

---

## 🛠 Tools & Environment

| Tool | Purpose |
|---|---|
| Kali Linux | Attacker machine |
| Metasploitable 2 | Deliberately vulnerable target VM |
| Nmap | Port scanning and OS fingerprinting |
| Metasploit Framework | Exploitation framework |
| Burp Suite | Web application testing |
| VirtualBox | Virtualisation — isolated network |

---

## 🧠 What I Did

### Scope 1 — Physical Security Audit
- Assessed physical security controls of a lab environment
- Identified physical security findings and classified each by risk level (Low / Medium / High / Critical)
- Documented observations, tests performed, potential impact, and remediation recommendations for each finding

### Scope 2 — Virtual Machine Security Audit (Kali vs Metasploitable 2)

**Step 1 — Reconnaissance & Port Scanning**
- Ran Nmap against Metasploitable 2 to discover open ports and running services:
```bash
nmap -sV -O <target_ip>
```
- Identified multiple open ports exposing vulnerable services
- Classified port findings by risk level with impact and remediation notes

**Step 2 — Weak Credential Testing**
- Identified services running on the target with default or weak credentials
- Tested credential combinations and successfully authenticated to vulnerable services
- Documented the service, credentials used, and the outcome

**Step 3 — Exploitation**
- Used Metasploit Framework to exploit identified vulnerabilities on Metasploitable 2
- Documented the exploit name, steps taken, and result of the exploitation
- Classified exploitation findings as Critical risk with full impact analysis

**Step 4 — Additional Findings**
- Identified further security issues beyond the primary findings
- Documented each with risk classification, impact, and recommended controls

---

## 📋 Audit Findings Summary

| Finding | Category | Risk Level |
|---|---|---|
| Open Ports & Exposed Services | Virtual Machine | High / Critical |
| Weak Default Credentials | Virtual Machine | High |
| Exploitable Vulnerabilities | Virtual Machine | Critical |
| Physical Access Controls | Physical Security | Medium / High |

---

## 📄 Audit Report Structure

The full audit report follows professional security audit format including:

- **Executive Summary** — overview of what was audited and key findings
- **Audit Objectives** — defined goals of the engagement
- **Scope** — physical and virtual environment details
- **Methodology** — techniques and tools used
- **Findings** — each finding with observation, risk level, impact, and recommendation
- **Conclusion** — overall security posture assessment

---

## 📚 What I Learned

- How to plan and execute a structured cybersecurity audit across physical and virtual domains
- How to use Nmap for systematic port discovery and service enumeration
- How weak credentials remain one of the most exploitable attack vectors
- How to use Metasploit to conduct controlled exploitation in a lab environment
- How to write professional audit findings with risk classifications and remediation steps
- The difference between a penetration test mindset and an audit mindset

---

## ⚠️ Disclaimer

All exploitation and testing in this project was performed against **Metasploitable 2** — a virtual machine deliberately designed to be vulnerable for security training purposes. It was run on an isolated VirtualBox network with no internet access. No real or unauthorized systems were targeted. This project is purely educational.
