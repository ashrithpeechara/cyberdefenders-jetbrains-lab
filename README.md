<h1 align="center">CyberDefenders – DFIR Investigations</h1>

<p align="center">
  <strong>Digital Forensics | Incident Response | Network Security</strong>
  <br/>
  Practical investigations, technical analysis, and evidence-based reporting.
</p>

- [Official CyberDefenders Challenge – JetBrains Lab](https://cyberdefenders.org/blueteam-ctf-challenges/jetbrains/)
---

## About This Repository

This repository documents my practical learning and investigations in Digital Forensics and Incident Response (DFIR).

It focuses on analyzing digital evidence, investigating suspicious activity, reconstructing attack sequences, and documenting technical findings through structured investigation reports.

The objective is to demonstrate practical forensic investigation skills through hands-on security challenges and evidence-based analysis.

## Investigation Portfolio

### 01. JetBrains Lab

**Platform:** CyberDefenders  
**Category:** Network Forensics  
**Primary Tool:** Wireshark  
**Status:** Completed

A network forensics investigation involving suspicious activity against a JetBrains TeamCity environment.

**Investigation areas:**
- Network traffic and HTTP analysis.
- Application vulnerability exploitation.
- Unauthorized account and token activity.
- Malicious plugin and webshell investigation.
- Post-exploitation reconnaissance.
- Credential file manipulation.
- Docker container escape attempt analysis.

**Explore the investigation:**

[View JetBrains Lab – Full Investigation Report](CyberDefenders/JetBrains-Lab/README.md)

---

## Tools and Technologies

| Category | Tools |
|---|---|
| Network Forensics | Wireshark |
| Traffic Analysis | HTTP Stream Analysis |
| Digital Investigation | PCAP Analysis |
| Documentation | Markdown, Git, GitHub |

## Investigation Approach

My investigation workflow generally follows these stages:

1. **Evidence Acquisition:** Identify and examine the available digital evidence.
2. **Initial Analysis:** Understand the evidence structure and identify relevant artifacts.
3. **Investigation:** Apply appropriate forensic techniques and tools.
4. **Correlation:** Connect artifacts to reconstruct events.
5. **Findings:** Document observations and security implications.
6. **Reporting:** Present evidence, methodology, and conclusions.

## Repository Structure

```text
cyberdefenders-jetbrains-lab/
│
├── README.md
│
└── CyberDefenders/
    ├── README.md
    │
    └── JetBrains-Lab/
        ├── README.md
        │
        ├── evidence/
        │   ├── README.md
        │   └── JET-*.png
        │
        ├── iocs/
        │   ├── README.md
        │   └── ioc-list.csv
        │
        └── notes/
            └── investigation-timeline.md
```

## Documentation Principles

- Findings are supported by investigation evidence.
- Screenshots are embedded wherever they support the analysis.
- Sensitive information and direct challenge answers are redacted in public reports.
- Investigation conclusions distinguish confirmed observations from attempted activity.
- Reports prioritize reproducible methodology and technical clarity.

---

<p align="center">
  <strong>Learning through investigation. Building through evidence.</strong>
</p>
