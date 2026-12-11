# DFIR Investigation - Windows Compromise Analysis

Final project component X | Cybersecurity Bootcamp at Purwadhika (Job Connector, Batch JCCSAH-002).

## Overview

Investigated a compromised Windows machine in a controlled lab environment (TryHackMe room). The machine was already breached when the investigation began — the goal was to reconstruct what happened from raw evidence alone, using only native Windows artifacts.

The investigation reconstructed a complete attack kill chain, from initial access to command-and-control, and documented 9 findings mapped to MITRE ATT&CK.

## Objective

- Identify evidence of compromise and initial access vector
- Reconstruct the attack timeline (kill chain)
- Detect persistence mechanisms and lateral/backdoor access
- Map findings to MITRE ATT&CK and produce remediation recommendations

## Tools & Techniques

- **Kali Linux** (VirtualBox) with OpenVPN + RDP access to the target
- **Windows Event Viewer** — privileged logon analysis (Event 4672/4624)
- **Task Scheduler** — malicious persistence tasks
- **Registry (Run keys)**, **hosts file**, **Windows Firewall rules**
- **netstat** — live process & C2 connection analysis

## Key Findings

Reconstructed kill chain: **webshell upload → privilege escalation → credential theft (mimikatz) → multi-layer persistence → C2 beacon**

| # | Finding | MITRE ATT&CK |
|---|---------|--------------|
| 1 | JSP webshell deployed on the public web root | T1505.003 |
| 2 | Privilege escalation followed by credential dumping with mimikatz | T1003.001 |
| 3 | Illegal admin accounts created (Guest reactivated + rogue admin) | T1078 |
| 4 | Two malicious scheduled tasks disguised as system maintenance (beacon + reverse shell) | T1053.005 |
| 5 | Reverse shell /dnscat2 via powercat script | T1059.001 |
| 6 | Backdoor firewall rule disguised as "development" allowing inbound traffic | T1562.004 |
| 7 | DNS poisoning redirecting trusted domains to C2 infrastructure | T1071 |

A key pattern across the intrusion: **masquerading at every layer** — attacker artifacts were named to look like legitimate system activity (fake "update" tasks, "clean file system" maintenance, "development" firewall rule).

## Deliverable

Findings were consolidated into a professional 47-slide report including risk assessments, IoCs, a full attack timeline, and per-finding remediation recommendations — presented to an examiner panel.
