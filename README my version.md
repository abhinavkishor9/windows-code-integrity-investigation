# windows-code-integrity-investigation
## Overview
### Concept

Windows Code Integrity (CI) is a Windows security mechanism that evaluates code integrity and signing requirements for applicable code. Depending on system configuration, code type, and policy, these evaluations can influence whether code is permitted to load or execute.

Code Integrity is closely related to Windows App Control policies, but the presence of Code Integrity telemetry does not automatically mean that an application was blocked. Event messages, policy configuration, and system context must be examined to understand what occurred.

### Code Integrity and App Control

App Control for Business, formerly known as Windows Defender Application Control (WDAC), uses policies to control trust decisions for applicable applications, scripts, drivers, and other code.

Policies may be configured for different enforcement or audit behaviors. An audit result and an enforcement result are not equivalent.

Policy investigation should distinguish:

- Policy files present on disk
- Policies discovered by Windows tools
- Policies reported as authorized
- Policies reported as enforced
- Policy events recorded by Windows
- Events associated with a specific file or process

### Code Integrity Event Telemetry

The Code Integrity Operational event channel provides event records related to code-integrity activity.

Important event IDs examined in this lab include:

| Event ID | Investigation relevance |
|---|---|
| 3033 | Signing-level or integrity requirement event; inspect full message and context |
| 3089 | Signature-related information that may be associated with other Code Integrity records |
| 3076 | App Control audit event, when present |
| 3077 | App Control enforcement event, when present |
| 3099 | Policy loading information, when present |

Event IDs must not be interpreted in isolation. Event messages, XML fields, timestamps, policy context, and related records should be examined before reaching a conclusion.

### Policy Discovery

CiTool provides information about Code Integrity policies.

Policy discovery can help investigators distinguish policies that are reported as enforced from policies that are present but not reported as enforced.

Filesystem inventory is useful for documenting policy-related artifacts, but a file on disk alone does not establish its active enforcement state.

### Secure Boot and Virtualization-Based Security

Secure Boot helps establish a trusted boot environment.

Virtualization-Based Security (VBS) uses virtualization capabilities to support security features. Device Guard information can provide context about the security services configured or running on a system.

These features provide useful context for a Code Integrity investigation but are not interchangeable with application-control policy enforcement.

### Signature Analysis

Authenticode signature inspection can help determine whether a selected executable has a signature and what validation result is reported.

SHA-256 hashing provides a content identifier for the examined file.

A valid signature does not automatically mean a file is safe. An invalid, absent, or unexpected signature does not automatically establish maliciousness.

### Event Correlation

Activity IDs and other event metadata can help associate related records.

Correlation helps reconstruct event context but must not be treated as proof of malicious behavior. Related events should be examined together with their complete messages and fields.

### Wazuh Telemetry

Wazuh can provide centralized visibility into endpoint telemetry, depending on the configured collection sources.

This lab reviews Wazuh Discover to validate visibility of related endpoint activity. Process telemetry showing an event-log export command is different from directly ingesting the native Code Integrity events.

### Evidence Integrity

Investigation artifacts are preserved and hashed using SHA-256.

Hashes provide a means to compare artifact content at a later time. They do not independently prove the authenticity, completeness, or security of the underlying evidence.

### Investigation Principle

The investigation separates:

- Confirmed findings supported directly by evidence
- Plausible interpretations supported by context
- Unknown or unverified conclusions

The absence of an event does not prove that an evaluation did not occur, and the presence of a Code Integrity event does not independently prove malicious activity.

This lab investigates Windows Code Integrity telemetry and the security context surrounding code-integrity validation on a Windows endpoint.

The investigation uses native Windows tools and PowerShell to examine Code Integrity event logs, discover available policies, inspect security configuration, review executable signatures, correlate related events, preserve evidence, and validate endpoint telemetry in Wazuh.

The lab is performed using a read-only investigation approach. No security enforcement settings are modified, no policies are deployed, and no security controls are disabled.

## Lab Objectives

### Primary Objective

Investigate Windows Code Integrity activity and security configuration using native Windows tools, event telemetry, policy discovery, and endpoint monitoring.

### Technical Objectives

- Establish a documented endpoint baseline.
- Identify available Code Integrity and AppLocker event channels.
- Record event channel availability, enablement, retention mode, and record count.
- Inventory Code Integrity-related filesystem artifacts.
- Examine Secure Boot and Device Guard/VBS status.
- Discover available Code Integrity policies using CiTool.
- Distinguish filesystem policy artifacts from policies reported as enforced.
- Collect Code Integrity events for a defined investigation window.
- Review event IDs, timestamps, messages, and event metadata.
- Extract event XML for deeper examination.
- Correlate related records using Activity IDs.
- Examine Authenticode signature status and SHA-256 hashes of selected executables.
- Validate related endpoint telemetry in Wazuh Discover.
- Preserve the native EVTX export and investigation outputs.
- Generate SHA-256 hashes for collected artifacts.
- Produce a findings report that documents evidence, interpretation, and limitations.

### Analytical Objectives

- Distinguish audit-related observations from enforcement-related observations.
- Avoid interpreting signing-level events as automatic proof of malicious activity.
- Avoid treating policy files as proof of active enforcement.
- Understand the limitations of event retention and collection.
- Differentiate native Code Integrity events from related process telemetry.
- Clearly separate confirmed, plausible, and unknown findings.

### Completion Criteria

The lab is complete when the endpoint baseline, event channel discovery, policy discovery, event collection, signature analysis, event correlation, Wazuh validation, artifact integrity verification, and findings documentation have been completed or their limitations documented.


## Lab Scenario

### Scenario

A security analyst is performing a defensive investigation on a Windows endpoint to understand its Code Integrity telemetry, security configuration, and available application-control policy information.

The endpoint contains Code Integrity-related filesystem artifacts and an enabled Code Integrity Operational event channel. The analyst must determine what can be established from the available event records, policy discovery results, security configuration, and executable signature information.

The investigation must also assess whether related endpoint activity is visible through Wazuh. The analyst reviews the event-log export process in centralized telemetry while distinguishing process activity from native Code Integrity event ingestion.

### Investigation Requirements

The analyst is expected to:

- Establish a baseline of the endpoint and collection environment.
- Examine Code Integrity and AppLocker event channel availability.
- Inspect Code Integrity-related filesystem artifacts.
- Review Secure Boot and VBS context.
- Discover policy information using native Windows tools.
- Collect and preserve available Code Integrity events.
- Examine event messages and XML metadata.
- Correlate related events using Activity IDs.
- Review signature information and hashes for selected executables.
- Validate related endpoint telemetry in Wazuh.
- Preserve artifacts and record their SHA-256 hashes.

### Constraints

The investigation must remain read-only.

No Code Integrity or application-control policy should be deployed or modified. Security controls must not be disabled. No unsigned drivers or malicious executables should be introduced to generate test events.

### Expected Outcome

The analyst produces an evidence-based investigation report documenting the observed security configuration, policy discovery results, Code Integrity events, event correlation, Wazuh telemetry validation, evidence preservation, and collection limitations.

The final assessment must distinguish confirmed evidence from plausible interpretation and unknown conditions. The presence of a Code Integrity event or a policy artifact alone must not be treated as proof of malicious activity.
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

