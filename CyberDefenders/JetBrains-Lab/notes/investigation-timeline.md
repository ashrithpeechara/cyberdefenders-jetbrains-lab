# JetBrains Lab – Investigation Timeline

## Case Information

| Attribute | Details |
|---|---|
| Platform | CyberDefenders |
| Challenge | JetBrains Lab |
| Category | Network Forensics |
| Primary Evidence | PCAP |
| Analysis Tool | Wireshark |

Sensitive challenge answers and credentials are intentionally
excluded from this public documentation.

## Investigation Sequence

### 1. Network Traffic Analysis
Reviewed network conversations, protocol hierarchy, and traffic
statistics to identify relevant TeamCity communications.

### 2. Initial Access
Identified suspicious HTTP requests associated with exploitation
of a TeamCity authentication bypass vulnerability.

### 3. Unauthorized Account Creation
Identified account-management activity resulting in an
unauthorized account with system administrator privileges.

### 4. Personal Access Token Activity
Identified Personal Access Token creation and subsequent use
through Bearer authentication.

### 5. Plugin Upload
Identified a suspicious plugin archive uploaded to the
TeamCity environment.

### 6. Webshell Deployment
Identified a JSP webshell associated with the uploaded plugin.

### 7. Initial Command Execution
Observed a `whoami` request and a response indicating `root`.

- Request frame: `25572`
- Packet timestamp: `2024-06-30 08:03:57.620161`

### 8. System Reconnaissance
Observed commands involving user identification, working-directory
discovery, directory listing, and application directory inspection.

### 9. Credential File Manipulation
Identified activity modifying `/tmp/Creds.txt`.
Credential values are intentionally withheld.

### 10. Docker Escape Attempt
Identified Docker commands involving privileged execution,
host filesystem mounting, and `chroot`.

The observed activity was an unsuccessful container escape attempt.
Successful host compromise was not established.

## Evidence References

| Evidence ID | Investigation Stage |
|---|---|
| JET-01 to JET-03 | Network investigation |
| JET-04 | Token activity |
| JET-05 | Account creation |
| JET-06 | Plugin and webshell deployment |
| JET-07 | Reconnaissance |
| JET-08 | Credential manipulation |
| JET-09 | Docker activity |

## Conclusion

Packet-level analysis and HTTP request/response correlation
enabled reconstruction of the observed intrusion sequence.
