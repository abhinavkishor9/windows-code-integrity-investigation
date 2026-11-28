# Lab 148 — Windows Code Integrity Investigation
## Overview

This lab investigates Windows Code Integrity telemetry and the security context surrounding code-integrity validation on a Windows endpoint.

The investigation uses native Windows tools and PowerShell to examine Code Integrity event logs, discover available policies, inspect security configuration, review executable signatures, correlate related events, preserve evidence, and validate endpoint telemetry in Wazuh.

The lab is performed using a read-only investigation approach. No security enforcement settings are modified, no policies are deployed, and no security controls are disabled.

## Objectives

- Establish an endpoint baseline.
- Identify Code Integrity and AppLocker event channels.
- Inspect the Code Integrity filesystem and policy artifacts.
- Check Secure Boot and Virtualization-Based Security status.
- Discover Code Integrity policy information using CiTool.
- Collect Code Integrity events for a defined period.
- Analyze event IDs and related metadata.
- Inspect executable signatures and SHA-256 hashes.
- Correlate Code Integrity events using Activity IDs.
- Validate Wazuh endpoint telemetry.
- Preserve investigation artifacts and verify their integrity.
- Document confirmed findings, limitations, and unknowns.

## Environment

| Component | Details |
|---|---|
| Endpoint | Windows 11/Windows build 26200 environment |
| Hostname | DESKTOP-9MMM37V |
| PowerShell | 7.7.0 |
| Sysmon | 15.21 |
| Wazuh Agent | Agent 001 |
| Wazuh Manager | Rocky Linux 9.8 |
| Wazuh Version | 4.13.1 |
| Investigation Path | `C:\DFIR-Lab148` |

## Investigation Areas

### 1. Endpoint Baseline

Collected operating-system information, hostname, build number, architecture, timezone, and PowerShell version.

### 2. Event Channel Discovery

Identified the Code Integrity Operational channel and inspected AppLocker event channels.

### 3. Code Integrity Filesystem

Inventoried files and directories under:

`C:\Windows\System32\CodeIntegrity`

### 4. Security Configuration

Reviewed:

- Secure Boot status
- Virtualization-Based Security
- Device Guard information
- Code Integrity policy enforcement status

### 5. Policy Discovery

Used `CiTool.exe -lp` to enumerate available Code Integrity policies and inspect reported policy properties.

### 6. Event Collection

Collected Code Integrity Operational events for the preceding 30 days and exported the native event log to EVTX.

### 7. Event Analysis

Reviewed event IDs, timestamps, event messages, XML fields, Activity IDs, record IDs, and related metadata.

### 8. Signature Analysis

Examined selected Windows executables using Authenticode signature validation and SHA-256 hashing.

### 9. Event Correlation

Grouped Code Integrity records by Activity ID to identify related events.

### 10. Wazuh Validation

Reviewed endpoint telemetry in Wazuh Discover to validate visibility of the Code Integrity log export process.

### 11. Evidence Integrity

Created a SHA-256 inventory of collected investigation artifacts.

## Findings Summary

The Code Integrity Operational event channel was available and enabled. Secure Boot was enabled, and Virtualization-Based Security was reported as running.

Code Integrity events with IDs 3033 and 3089 were observed. Related event records were examined and grouped using Activity IDs.

Policy discovery using CiTool successfully returned multiple policy entries, including policies reported as enforced and authorized.

The investigation also preserved the native EVTX export, event CSV, policy inventory, signature analysis, event correlation, and artifact hashes.

## Evidence Structure

```text
C:\DFIR-Lab148
├── baseline
├── events
├── policy
├── analysis
├── evidence
└── logs
```

## Key Artifacts

| Artifact | Purpose |
|---|---|
| `host-baseline.txt` | Endpoint baseline |
| `timezone-baseline.txt` | Timezone context |
| `powershell-version.txt` | PowerShell environment |
| `codeintegrity-channels.csv` | Event channel state |
| `secure-boot-status.txt` | Secure Boot result |
| `deviceguard-status.txt` | Device Guard/VBS status |
| `codeintegrity-file-inventory.csv` | Filesystem inventory |
| `citool-policy-list.txt` | Policy discovery output |
| `codeintegrity-events.csv` | Event collection |
| `codeintegrity-operational.evtx` | Native event log export |
| `codeintegrity-event-summary.csv` | Event ID summary |
| `signature-analysis.csv` | Signature and hash analysis |
| `codeintegrity-event-xml.csv` | Event XML field extraction |
| `event-correlation.csv` | Activity ID correlation |
| `artifact-hashes.csv` | SHA-256 artifact inventory |
| `findings.txt` | Investigation findings |

## Important Interpretation Notes

- Event ID 3033 must be interpreted using its complete event message and context.
- Event ID 3089 provides signature-related information that may be associated with other Code Integrity events.
- A signing-level failure does not automatically prove a malicious file or an App Control enforcement block.
- A policy file existing on disk does not independently prove that it is active.
- Policy discovery output must be interpreted using the reported enforcement and authorization properties.
- Activity ID correlation helps associate related records but does not establish maliciousness.
- No observed event does not prove that no Code Integrity evaluation occurred.
- Wazuh visibility of the EVTX export process is not equivalent to native Code Integrity event ingestion.

## Limitations

- Event collection was limited to the available channel and selected time window.
- The channel uses circular retention.
- Signature analysis covered selected executables rather than every executable on the endpoint.
- Wazuh validation was based on available endpoint telemetry.
- Findings are restricted to the collected evidence.

## Conclusion

Lab 148 demonstrates a structured investigation of Windows Code Integrity telemetry, policy state, security configuration, event correlation, and evidence integrity.

The investigation emphasizes separating directly observed evidence from interpretation and avoiding conclusions that exceed the available telemetry.

## Disclaimer

This lab was performed in a controlled personal environment for cybersecurity learning and defensive investigation purposes.
