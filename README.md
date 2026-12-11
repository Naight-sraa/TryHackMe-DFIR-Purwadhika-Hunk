# DFIR Investigation - Windows Compromise Analysis

First final project component | Cybersecurity Bootcamp at Purwadhika (Job Connector, Batch JCCSAH-002).

## Overview

Investigated a compromised Windows machine in a controlled lab environment (TryHackMe room). The machine was already breached when the investigation began, the goal was to reconstruct what happened from raw evidence alone, using only native Windows artifacts.

The investigation reconstructed a complete attack kill chain, from initial access to command-and-control, and documented 9 findings mapped to MITRE ATT&CK.

## Objective

- Identify evidence of compromise and initial access vector
- Reconstruct the attack timeline (kill chain)
- Detect persistence mechanisms and lateral/backdoor access
- Map findings to MITRE ATT&CK and produce remediation recommendations

## Tools & Techniques

- **Kali Linux** (VirtualBox) with OpenVPN + RDP access to the target
- **Windows Event Viewer** privileged logon analysis (Event 4672/4624)
- **Task Scheduler** malicious persistence tasks
- **Registry (Run keys)**, **hosts file**, **Windows Firewall rules**
- **netstat** live process & C2 connection analysis

## Key Findings

Reconstructed kill chain: **webshell upload -> privilege escalation -> credential theft (mimikatz) -> multi-layer persistence -> C2 beacon**

| # | Finding | MITRE ATT&CK |
|---|---------|--------------|
| 1 | JSP webshell deployed on the public web root | T1505.003 |
| 2 | Privilege escalation followed by credential dumping with mimikatz | T1003.001 |
| 3 | Illegal admin accounts created (Guest reactivated + rogue admin) | T1078 |
| 4 | Two malicious scheduled tasks disguised as system maintenance (beacon + reverse shell) | T1053.005 |
| 5 | Reverse shell /dnscat2 via powercat script | T1059.001 |
| 6 | Backdoor firewall rule disguised as "development" allowing inbound traffic | T1562.004 |
| 7 | DNS poisoning redirecting trusted domains to C2 infrastructure | T1071 |

A key pattern across the intrusion: **masquerading at every layer**, attacker artifacts were named to look like legitimate system activity (fake "update" tasks, "clean file system" maintenance, "development" firewall rule).

## Skills Demonstrated

- Windows artifact analysis: Event Viewer, Task Scheduler, Registry, hosts file, firewall rules
- Attack kill-chain reconstruction and timeline building
- MITRE ATT&CK mapping and threat classification
- Professional incident reporting with risk assessment and remediation

## Evidence

### 1. Persistence via Registry Run Key
<img width="1512" height="982" alt="01-run-key-persistence-badr-vbs" src="https://github.com/user-attachments/assets/27d3263b-1ffc-4419-815f-2c4f86ba161f" />

### 2. Rogue Admin Accounts (Guest & Jenny)
<img width="1512" height="982" alt="02-rogue-admin-accounts-guest-jenny" src="https://github.com/user-attachments/assets/11a3853d-dfc7-4dfa-9368-bf202b15f14c" />

### 3. Jenny Account Created During Compromise (Password Last Set 3/2/2019)
<img width="1512" height="982" alt="03-jenny-account-created-during-compromise" src="https://github.com/user-attachments/assets/4a062ca4-c837-45bc-8588-9e576891a71f" />

### 4. Malicious Scheduled Task "Clean File System" — powercat Reverse Shell
<img width="1512" height="982" alt="04-malicious-task-clean-file-system-powercat" src="https://github.com/user-attachments/assets/f9f94bc2-e660-4ef0-b679-2d395213f849" />

### 5. Beacon Task "fshupdate22" — Compromise Date Evidence
<img width="1512" height="982" alt="05-beacon-task-fshupdate22-compromise-date" src="https://github.com/user-attachments/assets/f5d7a2cf-4895-470f-a472-2bbd96c889a4" />

### 6. DNS Poisoning — Hosts File Redirecting google.com to C2
<img width="1512" height="982" alt="06-dns-poisoning-hosts-file-c2" src="https://github.com/user-attachments/assets/77216534-03e4-43ea-89c4-943eb70c14a6" />

## Deliverable

Findings were consolidated into a professional 47-slide report including risk assessments, IoCs, a full attack timeline, and per-finding remediation recommendations and presented to an examiner panel.
