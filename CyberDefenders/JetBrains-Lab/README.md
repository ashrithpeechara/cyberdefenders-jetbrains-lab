# CyberDefenders – JetBrains Lab

## 1. Lab Overview

**Platform:** CyberDefenders  
**Lab:** JetBrains Lab  
**Category:** Network Forensics / Incident Response  
**Role:** Incident Responder  
**Status:** Completed

This investigation focuses on analyzing network traffic to reconstruct an intrusion involving a TeamCity server. The analysis follows the attack activity from initial exploitation through unauthorized access, webshell deployment, reconnaissance, credential manipulation, and a container escape attempt.

The objective was to identify attacker activity, correlate network evidence, and reconstruct the sequence of events.

## 2. Investigation Objectives

- Identify suspicious network communications.
- Determine the compromised server and attacker infrastructure.
- Investigate exploitation of the TeamCity instance.
- Identify unauthorized account and authentication activity.
- Analyze plugin upload and webshell execution.
- Reconstruct post-exploitation commands.
- Investigate credential manipulation.
- Examine attempted container escape activity.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Network traffic analysis |
| NetworkMiner | Supporting network artifact analysis |
| PCAP analysis | Session and protocol investigation |
| HTTP stream inspection | Request and response reconstruction |

## 4. Investigation Methodology

### Phase 1 – Network Traffic Analysis

The initial investigation involved examining the available network capture and identifying relevant conversations, protocol distribution, and suspicious traffic patterns.

The analysis focused on identifying unusual HTTP requests and communications involving the affected server.

**Evidence:**  
`evidence/JET-01-conversations.png`  
`evidence/JET-02-protocol-hierarchy.png`  
`evidence/JET-03-traffic-volume.png`

### Phase 2 – Initial Access and Exploitation

HTTP traffic analysis revealed suspicious requests targeting the TeamCity application.

The investigation identified an exploitation attempt associated with a TeamCity authentication bypass vulnerability.

The affected software version and vulnerability identifier are partially redacted in this public write-up.

**Redacted finding:**  
- Software version: `2023.11.***`
- Vulnerability: `CVE-2024-27***`

### Phase 3 – Unauthorized Account Activity

Further analysis revealed suspicious authentication and account-management activity.

An unauthorized account was created with elevated administrative privileges.

Account identifiers and authentication-related values have been redacted.

**Evidence:**  
`evidence/JET-04-token-creation.png`  
`evidence/JET-05-account-creation.png`

### Phase 4 – Plugin Upload and Webshell Deployment

The investigation identified an uploaded plugin containing a JSP webshell.

Subsequent HTTP requests showed interaction with the deployed webshell, indicating that the attacker had obtained command-execution capability through the application.

The plugin filename and webshell details are partially redacted.

**Evidence:**  
`evidence/JET-06-webshell-upload.png`

### Phase 5 – Post-Exploitation Reconnaissance

HTTP request and response analysis revealed commands executed through the webshell.

The observed activity included:

- User identity enumeration.
- Working-directory identification.
- Directory listing.
- Inspection of application directories.
- Exploration of user and root directories.

The command output indicated execution with elevated privileges.

**Evidence:**  
`evidence/JET-07-webshell-reconnaissance.png`

### Phase 6 – Credential Manipulation

Further investigation identified a command that created or overwrote a file under the temporary directory.

The file contained modified credential information.

Sensitive usernames, passwords, and complete command arguments are intentionally withheld.

**MITRE ATT&CK:** Stored Data Manipulation – technique identifier partially redacted.

**Evidence:**  
`evidence/JET-08-credential-manipulation.png`

### Phase 7 – Container Escape Attempt

The final stage involved Docker-related commands attempting to access the host filesystem from within a container.

The observed activity included privileged container execution and a host filesystem mount followed by a `chroot` operation.

The evidence indicated an attempted container escape. The investigation did not establish that the attempt successfully compromised the host.

**Evidence:**  
`evidence/JET-09-docker-escape.png`

## 5. Key Findings

The investigation established the following attack stages:

1. Suspicious requests targeting the TeamCity application.
2. Exploitation of an application vulnerability.
3. Unauthorized administrative account creation.
4. Plugin upload and JSP webshell deployment.
5. Remote command execution and system reconnaissance.
6. Credential file manipulation.
7. Attempted Docker container escape.

## 6. Security Implications

The observed activity highlights several security risks:

- Exposure of vulnerable CI/CD infrastructure.
- Insufficient protection of administrative endpoints.
- Unauthorized creation of privileged accounts.
- Abuse of plugin installation functionality.
- Remote command execution through web-accessible components.
- Exposure and manipulation of sensitive credential files.
- Potential host-level security risks arising from privileged container configurations.

## 7. Recommendations

- Upgrade TeamCity to a secure, supported version.
- Restrict access to administrative interfaces.
- Enforce strong authentication and least-privilege access.
- Audit plugin installation and modification activity.
- Monitor suspicious JSP files and unexpected webshell behavior.
- Protect credentials and sensitive temporary files.
- Restrict privileged Docker containers and host filesystem mounts.
- Centralize application, authentication, and endpoint logs.
- Investigate and contain unauthorized administrative activity.

## 8. Conclusion

This investigation demonstrates how network traffic analysis can be used to reconstruct a multi-stage intrusion against a CI/CD environment.

By correlating HTTP requests, responses, and command execution artifacts, it was possible to identify the intrusion sequence and understand the attacker's post-exploitation activities.

The findings reinforce the importance of securing CI/CD infrastructure, monitoring administrative operations, and restricting container privileges.

---

**Disclosure:** This public write-up intentionally redacts direct challenge answers, credentials, and selected indicators. It focuses on the investigation methodology and security findings rather than publishing the complete solution.