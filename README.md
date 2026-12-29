# Security Assessment Reports & Lab Write-Ups

Welcome to my penetration testing and security assessment portfolio. This repository contains structured, industry-style vulnerability assessment reports based on hands-on lab environments from **Hack The Box (HTB)** (strictly limited to free/Tier 0 Starting Point modules and retired machines in compliance with HTB's Terms of Service).

Each report follows a standardized professional reporting format—covering **Executive Summaries**, **Attack Path Overviews**, **Enumeration**, **Exploitation**, **Privilege Escalation**, and **Actionable Remediation**.

---

## Completed Assessments

| # | Target / Module | Platform | OS | Difficulty | Key Vulnerabilities & Vectors | Report |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | **Getting Started** | HTB Academy | Linux | Starting Point | Outdated GetSimple CMS RCE (`CVE-2022-41544`), `sudo` `NOPASSWD` (`/usr/bin/php`) | [View Report](./01_GETTING_STARTED/Getting_Started_Assessment_Report.md) |

---

## Core Methodology & Toolset

* **Reconnaissance & Enumeration:** `nmap`, `whatweb`, `gobuster`, `ffuf`, `enum4linux`
* **Web Application Testing:** Burp Suite, `curl`, manual source & directory inspection
* **Exploitation & Post-Exploitation:** Python3, `netcat`, LinPEAS / WinPEAS, manual privilege escalation checks
* **Reporting & Documentation:** Markdown, structured remediation mapping, visual proof-of-concept tracking

---

## Disclaimer

All assessments documented in this repository were conducted exclusively within authorized, isolated training environments (Hack The Box). Techniques and tools described are intended solely for educational purposes, defensive hardening, and authorized security testing.
