# Cybersecurity-MiniProject
Controlled cybersecurity assessment mini-project featuring passive OSINT (nmap.org), host scanning, vulnerability analysis (Metasploitable2), final PDF report, screenshots, and scan outputs.



# EWB Cybersecurity Mini-Project: Security Assessment

**Passive Reconnaissance, Host Scanning & Vulnerability Analysis**

* **Author:** Supreeth B K
* **Program:** EWB (Engineers Without Borders) — AI-Powered Cybersecurity Internship (Batch 4)
* **Date:** December 27, 2026
* **Submission Archive:** `Supreeth_MiniProject.zip`

---

## 1. Project Overview
This repository contains the complete documentation, scan outputs, and screenshot evidence for a controlled cybersecurity assessment mini-project. The assessment evaluated passive OSINT reconnaissance against the public domain `nmap.org` and performed authorized host discovery, port scanning, service enumeration, and non-exploitative vulnerability analysis against a local **Metasploitable2** virtual machine.

> **Disclaimer:** All active scanning and vulnerability checks were conducted strictly inside an isolated local VirtualBox Host-only lab network. No exploit payloads were launched, and no brute-force password-guessing scripts were used.

---

## 2. Lab Environment & Scope

| Component | Details |
| :--- | :--- |
| **Passive Recon Target** | `nmap.org` (public OSINT only: WHOIS, DNS, search queries, `crt.sh`) |
| **Active Scan Target** | Metasploitable2 VM (`192.168.56.102`) |
| **Attacker Platform** | Kali Linux VM (`192.168.56.101`) |
| **Network Setup** | VirtualBox Isolated Host-only Network (`192.168.56.0/24`) + NAT (research only) |
| **Rules of Engagement** | Strictly non-exploitative; safe discovery scripts and CVE research only |

---

## 3. Methodology & Tools Used
1. **Phase 1 — Passive Reconnaissance:** Collected domain registration, DNS records, mail security (MX/SPF), and Certificate Transparency subdomains (`crt.sh`) using `whois`, `dig`, `nslookup`, and web search.
2. **Phase 2 — Host Discovery & Scanning:** Verified host reachability and enumerated open TCP ports, service versions, OS fingerprints, and default safe scripts using `nmap`.
3. **Phase 3 — Vulnerability Analysis & Research:** Inspected FTP, Samba, and HTTP services using Nmap NSE scripts, `whatweb`, `nikto`, `searchsploit`, and NVD (`nvd.nist.gov`).
4. **Step 7 Challenge Investigation:** Independently inspected four additional exposed services: Telnet (`23`), Root Bindshell (`1524`), NFS (`2049` via `showmount`), and MySQL (`3306`).

---

## 4. Summary of Key Findings

| Priority | Finding / Service | Port(s) | Severity | Key Details / CVE |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Metasploitable Root Bindshell | `1524/tcp` | **Critical** | Unauthenticated root shell backdoor |
| **2** | vsFTPd 2.3.4 Backdoor | `21/tcp` | **Critical** | `CVE-2011-2523` + anonymous FTP login allowed |
| **3** | Unrestricted NFS Root Export | `2049/tcp` | **Critical** | Entire root filesystem exported (`/*`) |
| **4** | Samba 3.0.20-Debian | `139, 445/tcp` | **High / Critical** | `CVE-2007-2447` (*scanner false negative example*) |
| **5** | Apache 2.2.8 / PHP 5.2.4 | `80/tcp` | **High** | Outdated stack, `phpinfo.php`, directory indexing, HTTP TRACE, exposed `phpMyAdmin`, missing security headers |
| **6** | Telnet & MySQL 5.0.51a | `23/tcp, 3306/tcp` | **Medium** | Unencrypted cleartext login (`telnetd`); outdated MySQL exposed directly on network |

---

## 5. Repository Structure

```text
├── README.md
├── Supreeth_MiniProject.zip          # Final submission archive
├── Cybersecurity Assessment Mini-Project Report.pdf
├── screenshots/
│   ├── s1.jpg                        # Lab setup & connectivity (ping 192.168.56.102)
│   ├── s2.png                        # Phase 1: crt.sh passive recon (nmap.org)
│   ├── s3.jpg                        # Phase 2: Quick Nmap scan (quick.txt)
│   ├── s4.jpg                        # Phase 2: Default scripts & versions (scripts.txt)
│   ├── s5.png                        # Phase 3: vsFTPd 2.3.4 backdoor (ftp_vuln.txt)
│   └── s6.jpg                        # Phase 3: Nikto & WhatWeb scan (nikto.txt)
└── outputs/
    ├── whois.txt
    ├── quick.txt
    ├── allports.txt
    ├── ver.txt
    ├── scripts.txt
    ├── ftp_anon.txt
    ├── ftp_vuln.txt
    ├── smb_os.txt
    ├── smb_vuln.txt
    ├── whatweb.txt
    ├── nikto.txt
    ├── telnet.txt
    ├── port1524.txt
    ├── nfs.txt
    └── mysql.txt
