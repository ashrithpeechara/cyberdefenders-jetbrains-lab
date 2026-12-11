<h1 align="center"> JetBrains Lab – Network Forensics Investigation </h1>

<p align="center">
  <strong>CyberDefenders | Digital Forensics & Incident Response</strong>
  <br/>
  Network Traffic Analysis · Incident Reconstruction · Threat Investigation
</p>

---

## 1. Case Overview

| Attribute | Details |
|---|---|
| Platform | CyberDefenders |
| Challenge | JetBrains Lab |
| Category | Network Forensics |
| Investigation Role | Incident Responder |
| Primary Evidence | PCAP network capture |
| Analysis Tool | Wireshark |
| Investigation Status | Completed |

### Executive Summary

This investigation examines suspicious activity targeting a JetBrains TeamCity server through network traffic analysis.

The investigation reconstructed a multi-stage intrusion involving application exploitation, unauthorized administrative account creation, authentication token activity, malicious plugin deployment, webshell execution, system reconnaissance, credential manipulation, and an attempted Docker container escape.

HTTP request and response analysis provided the evidence required to reconstruct the attack sequence and identify the attacker's actions.

**Disclosure:** This public write-up intentionally masks direct challenge answers, credentials, and selected indicators. It documents the investigation methodology and findings without publishing the complete challenge solution.

---

## 2. Investigation Objectives

The primary objectives were:

- Identify suspicious network communications.
- Determine the attacker and victim infrastructure.
- Investigate exploitation of the TeamCity application.
- Identify unauthorized account and token activity.
- Analyze malicious plugin deployment.
- Reconstruct webshell execution and post-exploitation commands.
- Investigate credential-related file manipulation.
- Examine Docker-related activity and the attempted container escape.

---

## 3. Tools and Techniques

| Tool / Technique | Purpose |
|---|---|
| Wireshark | PCAP inspection and network traffic analysis |
| HTTP Stream Analysis | Reconstructing HTTP requests and responses |
| Display Filters | Isolating suspicious communications |
| Packet Analysis | Examining individual requests and response artifacts |
| Timeline Reconstruction | Correlating events and identifying attack progression |

---

## 4. Network Investigation

### 4.1 Network Conversations

The investigation began by examining network conversations to identify relevant communicating systems and traffic patterns.

The conversation analysis helped narrow the investigation to the TeamCity server and suspicious external communications.

![Wireshark Network Conversations](evidence/JET-01-conversations.png)

### 4.2 Protocol Hierarchy

The protocol hierarchy was examined to understand the protocols represented in the packet capture.

HTTP traffic was particularly relevant because it exposed application-level requests and responses associated with the suspicious activity.

![Wireshark Protocol Hierarchy](evidence/JET-02-protocol-hierarchy.png)

### 4.3 Traffic Statistics

Traffic statistics were reviewed to support the identification of relevant communication patterns and investigation scope.

![Network Traffic Statistics](evidence/JET-03-traffic-volume.png)

### 4.4 Relevant Network Indicators

The investigation identified the following infrastructure:

| Indicator | Value |
|---|---|
| Attacker IP | `23.********.***` |
| Victim TeamCity IP | `172.31.**.***` |
| Application | JetBrains TeamCity |
| Observed Service Port | `8111` |

These indicators were used to narrow the traffic investigation and correlate subsequent HTTP activity.

---

## 5. Initial Access and Application Exploitation

### 5.1 TeamCity Vulnerability Identification

Suspicious HTTP requests targeting TeamCity application functionality were identified during packet inspection.

The investigation associated the activity with an authentication bypass vulnerability.

| Finding | Observed Value |
|---|---|
| TeamCity Version | `2023.11.***` |
| Vulnerability | `CVE-2024-27***` |
| Application Endpoint Pattern | `/hax?jsp=/app/rest/users;.jsp` |

The vulnerable application functionality enabled unauthorized administrative operations.

### 5.2 Unauthorized Administrative Account Creation

Further HTTP analysis revealed account-management activity that resulted in the creation of an unauthorized TeamCity account.

The account was assigned elevated system administrator privileges.

Sensitive account information is intentionally masked.

![Unauthorized Account Creation](evidence/JET-05-account-creation.png)

### 5.3 Personal Access Token Activity

The investigation also identified Personal Access Token creation and subsequent authentication activity.

The token was used in authenticated HTTP requests through Bearer authorization.

The complete token and other authentication values are withheld from this public report.

![Personal Access Token Activity](evidence/JET-04-token-creation.png)

---

## 6. Malicious Plugin and Webshell Deployment

### 6.1 Plugin Upload

The HTTP investigation revealed the upload of a suspicious plugin archive to the TeamCity environment.

Further inspection identified a JSP webshell associated with the uploaded plugin.

**Observed artifacts:**

- Plugin archive: `NSt8****.zip`
- Webshell file: `NSt8****.jsp`

![Malicious Plugin and Webshell Activity](evidence/JET-06-webshell-upload.png)

### 6.2 Webshell Functionality

The deployed JSP endpoint accepted a command parameter and executed operating-system commands.

The observed endpoint followed this pattern:

`/plugins/NSt8****/NSt8****.jsp`

This established a mechanism for remote command execution through the compromised application.

---

## 7. Post-Exploitation Reconnaissance

### 7.1 Command Execution

Subsequent HTTP requests revealed commands executed through the webshell.

The first observed command was `whoami`, and the corresponding output indicated execution as `root`.

**Confirmed packet evidence:**

| Attribute | Observation |
|---|---|
| First observed command | `whoami` |
| Command output | `root` |
| Request frame | `25572` |
| Packet timestamp | `2024-06-30 08:03:57.620161` |

### 7.2 System Enumeration

Further requests revealed reconnaissance activity involving:

- User identity identification.
- Working-directory discovery.
- Directory listing.
- TeamCity installation directory inspection.
- Home-directory enumeration.
- Root-directory navigation.

Commands such as `ls`, `pwd`, and directory navigation operations were observed.

![Post-Exploitation Reconnaissance](evidence/JET-07-webshell-reconnaissance.png)

### 7.3 Analysis

The command execution evidence demonstrated that the attacker had obtained command-execution capability through the deployed webshell.

The observed output indicated root-level execution within the environment.

---

## 8. Credential File Manipulation

Further investigation identified a command that created or overwrote a credential-related file:

`/tmp/Creds.txt`

The command wrote modified username and password information into the file.

The complete command and credential values are intentionally redacted.

![Credential File Manipulation](evidence/JET-08-credential-manipulation.png)

### MITRE ATT&CK Mapping

| Attribute | Mapping |
|---|---|
| Tactic | Impact |
| Technique | Stored Data Manipulation |
| Technique ID | `T1565.***` |

This activity demonstrated manipulation of stored data within the compromised environment.

---

## 9. Docker Container Escape Attempt

The final stage of the investigation revealed Docker-related commands involving privileged container execution and host filesystem access.

The observed activity included:

- Privileged container execution.
- Host filesystem mounting.
- A subsequent `chroot` operation.

![Docker Container Activity](evidence/JET-09-docker-escape.png)

### Analysis

The commands indicated an attempt to access the host filesystem from within a container.

The challenge evidence characterized this as an unsuccessful container escape attempt. The available evidence did not establish a successful escape or host compromise.

---

## 10. Attack Timeline

The investigation reconstructed the following sequence:

| Stage | Observed Activity |
|---|---|
| 01 | Network traffic investigation |
| 02 | TeamCity vulnerability exploitation |
| 03 | Unauthorized administrative account creation |
| 04 | Personal Access Token creation and use |
| 05 | Malicious plugin upload |
| 06 | JSP webshell deployment |
| 07 | Remote command execution |
| 08 | System reconnaissance |
| 09 | Credential file manipulation |
| 10 | Attempted Docker container escape |

For the detailed chronological reconstruction, refer to [`notes/investigation-timeline.md`](notes/investigation-timeline.md).

---

## 11. Key Security Findings

The investigation identified the following security concerns:

1. **Vulnerable application exposure:** The TeamCity instance was exposed to exploitation of an authentication bypass vulnerability.
2. **Unauthorized administrative access:** An attacker-created account obtained elevated privileges.
3. **Authentication abuse:** A Personal Access Token was created and used for authenticated operations.
4. **Malicious plugin deployment:** An uploaded plugin introduced a JSP webshell.
5. **Remote command execution:** The webshell enabled operating-system command execution.
6. **Credential manipulation:** A credential-related file was modified.
7. **Container security risk:** Docker commands attempted to access the host filesystem.

---

## 12. Defensive Recommendations

Based on the observed activity, the following defensive measures are recommended:

### Application Security
- Upgrade TeamCity to a secure, supported version.
- Restrict access to administrative endpoints.
- Apply security updates promptly.
- Monitor suspicious REST API requests.

### Identity and Access Management
- Review administrative accounts regularly.
- Revoke unauthorized accounts and tokens.
- Enforce least-privilege access.
- Monitor unusual authentication activity.

### Endpoint and Application Monitoring
- Monitor unexpected plugin installations.
- Detect suspicious JSP files and webshell behavior.
- Alert on unusual operating-system command execution.
- Centralize application and endpoint logs.

### Container Security
- Avoid unnecessary privileged containers.
- Restrict host filesystem mounts.
- Apply container isolation and least-privilege controls.
- Monitor Docker daemon activity.

---

## 13. Conclusion

This investigation demonstrates how network forensics can reconstruct a multi-stage intrusion against a CI/CD environment.

By correlating network conversations, HTTP requests, responses, and command execution artifacts, the investigation identified the initial exploitation activity and reconstructed subsequent post-exploitation behavior.

The findings highlight the importance of securing CI/CD infrastructure, protecting administrative access, monitoring application behavior, and enforcing strong container security controls.

The investigation was completed through packet-level analysis and evidence correlation.

---

## 14. Repository Structure

```text
cyberdefenders-jetbrains-lab/
│
├── README.md
│
└── CyberDefenders/
    └── JetBrains-Lab/
        │
        ├── README.md
        │
        ├── evidence/
        │   ├── JET-01-conversations.png
        │   ├── JET-02-protocol-hierarchy.png
        │   ├── JET-03-traffic-volume.png
        │   ├── JET-04-token-creation.png
        │   ├── JET-05-account-creation.png
        │   ├── JET-06-webshell-upload.png
        │   ├── JET-07-webshell-reconnaissance.png
        │   ├── JET-08-credential-manipulation.png
        │   └── JET-09-docker-escape.png
        │
        └── notes/
            └── investigation-timeline.md
```

---

<p align="center">
  <strong>CyberDefenders | JetBrains Lab</strong>
  <br/>
  Digital Forensics & Incident Response
  <br/>
  <sub>Investigation documentation prepared for educational and portfolio purposes.</sub>
</p>
---

## Additional Investigation Resources

- [IOC Collection (CSV)](iocs/ioc-list.csv)
- [IOC Documentation](iocs/README.md)
- [Investigation Timeline](notes/investigation-timeline.md)
- [Evidence Catalogue](evidence/README.md)

## Investigation Scope and Limitations

This investigation was conducted using the network packet capture provided by the CyberDefenders challenge.

The findings are based on observable network communications, HTTP request/response analysis, and artifacts reconstructed from the available traffic.

The following limitations apply:

- Endpoint disk and memory images were not independently acquired.
- Findings are limited to activity represented in the supplied packet capture.
- The observed command output indicates root-level execution in the observed environment; it does not independently establish host-level compromise.
- Docker-related activity demonstrated an attempted container escape, but successful escape was not established.

These limitations should be considered when interpreting the investigation findings.
