# Network Attack Detection & Honeypot Investigation

## Project Overview

A practical defensive security investigation that uses a Cowrie SSH/Telnet honeypot to observe and document network reconnaissance and connection attempts from a separate Kali Linux virtual machine.

The objective is to build a small, isolated lab, generate controlled test traffic, capture the activity, review the available honeypot and packet-capture evidence, and produce a concise SOC-style incident report.

> **Status:** Planned / In progress. This repository entry is a project scaffold. Evidence, findings, and conclusions will be added only after the lab is performed.

## Objectives

- Deploy Cowrie on a dedicated honeypot virtual machine.
- Configure an isolated virtual network between the honeypot and Kali Linux.
- Verify honeypot availability and record its listening services.
- Use Nmap for controlled reconnaissance against the honeypot.
- Capture relevant network traffic with Wireshark.
- Review Cowrie logs and packet-capture evidence.
- Document observations, limitations, and defensive recommendations in a one-page incident report.

## Lab Environment

| Component | Planned setup |
|---|---|
| Attacker / testing VM | Kali Linux |
| Honeypot VM | Ubuntu Server (or another supported Linux distribution) |
| Honeypot | Cowrie |
| Network scanner | Nmap |
| Packet analysis | Wireshark |
| Virtualisation | Oracle VirtualBox |
| Network mode | Host-only or Internal Network, isolated from the public internet |

The final operating system versions, IP addresses, Cowrie configuration, and tool versions will be recorded after setup.

## Investigation Workflow

1. **Lab preparation** — Create the two virtual machines and configure an isolated network.
2. **Honeypot deployment** — Install and configure Cowrie; verify that it starts and records events.
3. **Controlled reconnaissance** — Run a limited Nmap scan from Kali against the honeypot only.
4. **Traffic capture** — Capture the test traffic in Wireshark and save the relevant packet capture.
5. **Evidence review** — Correlate scan observations, Cowrie logs, and packet-capture details where possible.
6. **Incident reporting** — Write a concise report covering activity observed, evidence, impact assessment, limitations, and recommendations.

## Planned Repository Structure

```text
07-network-attack-detection-honeypot-investigation/
├── README.md
├── cowrie/
│   └── configuration-and-log-notes.md
├── nmap/
│   └── scan-results.md
├── wireshark/
│   └── traffic-analysis.md
├── evidence/
│   ├── screenshots/
│   └── packet-captures/
└── reports/
    └── incident-report.md
```

Files and evidence will be added as each stage is completed. Do not commit passwords, private keys, public IPs that expose the lab, or other sensitive information.

## Deliverables

- [ ] Screenshot showing Cowrie running.
- [ ] Nmap command and scan output.
- [ ] Wireshark packet capture (`.pcap` or `.pcapng`).
- [ ] Screenshots supporting the traffic analysis.
- [ ] One-page incident report.
- [ ] Notes describing the lab topology and test conditions.

## Safety and Scope

All scanning will be performed only against the user's own honeypot VM inside an isolated lab network. Do not scan public systems or third-party networks. Keep the lab isolated and do not expose Cowrie to the public internet for this assignment.

## Skills Practised

- Network reconnaissance and service discovery
- Honeypot deployment and monitoring
- Network traffic capture and analysis
- Log review and evidence correlation
- Incident documentation and defensive recommendations

## Project Outcome

The outcome will be documented after the practical investigation is completed. Findings will distinguish observed evidence from assumptions; a scan or connection attempt alone will not be described as a successful compromise.
