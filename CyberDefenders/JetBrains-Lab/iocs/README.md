# Indicators of Compromise and Forensic Artifacts

This directory contains a public, redacted collection of
indicators and contextual artifacts identified during the
JetBrains Lab investigation.

## Classification

| Category | Meaning |
|---|---|
| Network IOC | Network indicator associated with suspicious activity |
| File Artifact | Filename associated with the investigation |
| Internal Asset | Infrastructure belonging to the investigated environment |
| Service Metadata | Port or application service information |
| Vulnerability Reference | CVE associated with the application |
| ATT&CK Reference | Technique used to classify observed behavior |

## CSV Fields

- `record_type`: IOC or contextual artifact.
- `indicator_type`: Type of indicator.
- `indicator_value`: Redacted public value.
- `description`: Short explanation.
- `context`: Investigation context.
- `confidence`: Assessment based on available evidence.
- `evidence`: Supporting investigation source.

## Handling Guidance

- This is a redacted educational IOC collection.
- The victim IP is contextual infrastructure, not an attacker IOC.
- Ports, CVEs, and ATT&CK techniques are contextual references.
- Validate indicators against local telemetry before blocking them.
- Never publish credentials, authentication tokens, or complete
  challenge answers.

## Related Documentation

- [Main Investigation Report](../README.md)
- [Investigation Timeline](../notes/investigation-timeline.md)
- [Evidence Catalogue](../evidence/README.md)
