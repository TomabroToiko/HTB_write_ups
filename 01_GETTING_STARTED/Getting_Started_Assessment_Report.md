# Security Assessment Report: Getting Started
**Date:** 2026-12-28
**Target IP / Host:** 10.129.42.249
**Operating System:** Linux (Ubuntu)
**Difficulty:** Starting Point

---

### 1. Executive Summary
During the assessment of **Getting Started** (10.129.42.249), a security review identified an outdated web service (GetSimple CMS) as the primary point of vulnerability. By exploiting this, an unauthorized user gained initial access to the system and successfully escalated privileges to full administrative (root) control. This highlights the risk of running outdated software, which can provide a gateway for deeper system access and potential compromise of critical data.

### 2. Attack Path Overview
1.  **Enumeration:** Discovered open ports **22 and 80** and identified the **GetSimple CMS** (v3.3.15) running on an Ubuntu Linux system.
2.  **Initial Foothold:** Exploited an **Unauthenticated RCE** (CVE-2022-41544) to gain access as the **www-data** user.
3.  **Privilege Escalation:** Leveraged a **sudo configuration** to escalate from the web user to **root** status.

### 3. Enumeration & Discovery
#### 3.1 Network & Port Scan
Started with a full TCP port scan to identify exposed services and versions:
```bash
nmap -p- --min-rate=5000 -T4 -Pn -v 10.129.42.249 -oG ports.grep
```
**Key Findings:**
*   **Port 22 (SSH):** OpenSSH 8.2p1
*   **Port 80 (HTTP):** Apache 2.4.41 hosting the **GetSimple** CMS.

![Nmap Port Scan](./assets/02_open_ports.png)
*Figure 1: Nmap service enumeration showing open ports 22 and 80.*

#### 3.2 Service & Web Enumeration
*   **Observation:** After running `whatweb`, it was determined that the site used **GetSimple CMS**.
*   **Action:** Mapping the domain `gettingstarted.htb` in the `/etc/hosts` file allowed for full styling and navigation of the site.
*   **Directory Discovery:** Using `gobuster` revealed several directories: `admin`, `backups`, `data`, `plugins`, and `theme`.

![Directory Discovery](./assets/09_dir_enum.png)
*Figure 2: Gobuster directory enumeration revealing the /admin portal and sensitive directories.*

### 4. Exploitation (Initial Access)
*   **Vulnerability:** Unauthenticated Remote Code Execution (RCE) via GetSimple CMS.
*   **Impact:** Granted a shell as the `www-data` user.
*   **Steps to Reproduce:**
1. Navigated to `http://gettingstarted.htb/admin/`.
2. Executed a Python3 script from Exploit-DB to exploit the vulnerability.
3. **Verified access** by checking the user identity:
      ```text
      whoami # Result: www-data
      ```
   
![Initial Foothold](./assets/13_catch_connection.png)
*Figure 3: Initial foothold established on the target as the www-data user.*

### 5. Privilege Escalation
#### 5.1 Local Enumeration
Checked the sudo privileges of the current user to see what could be executed with administrative rights:
```bash
sudo -l
```
**Finding:** User `www-data` is permitted to execute `/usr/bin/php` as any user (ALL:ALL) without a password (`NOPASSWD`).

![Privilege Check](./assets/15_priv.png)
*Figure 4: Privilege check reveals misconfigurations that could be leveraged.*

#### 5.2 Escalation Execution
Leveraged the sudo configuration to elevate from `www-data` to the root user:
```bash
sudo php -r "system(\"/bin/bash\");"
```
**Proof of Compromise:**
```text
id
uid=0(root) gid=0(root) groups=0(root)
```
![Root Access](./assets/16_root_flag.png)
*Figure 5: Proof of full compromise of the system.*

### 6. Remediation Recommendations
1.  **Update CMS Software:** Update GetSimple CMS to the latest version to address RCE and information disclosure vulnerabilities.
2.  **Restrict Sudo Privileges:** Remove the `NOPASSWD` `sudo` rule allowing `www-data` to execute `/usr/bin/php` as `root`, enforcing the Principle of Least Privilege for the web service account.
3.  **Harden Web Directory Access:** Configure web server access controls to block public access to sensitive directories such as `/backups` and `/data`.

### 7. Key Lessons & Commands Learned
*   **New Tool / Flag:** **Nmap** (`nmap -sC -sV -p-`) is the "gold standard" for initial footprinting.
*   **What I Would Do Faster Next Time:** Check the **source code** and `robots.txt` immediately after discovering a web server to find hidden hints and path information.
