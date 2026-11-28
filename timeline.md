
# Lab 148 — Investigation Timeline

## Investigation Date

2026-11-28

## Timeline

| Phase | Activity | Evidence / Result |
|---|---|---|
| 1 | Created investigation directory structure | Baseline, events, policy, analysis, evidence, and logs directories created |
| 2 | Collected endpoint baseline | Hostname, OS details, build, architecture, timezone, and PowerShell version recorded |
| 3 | Discovered event channels | Code Integrity Operational channel identified and enabled |
| 4 | Reviewed AppLocker channels | Available channels inspected; reported record counts were zero |
| 5 | Inventoried Code Integrity filesystem | Policy directories and Code Integrity-related files inventoried |
| 6 | Reviewed Secure Boot and Device Guard | Secure Boot enabled; VBS reported running |
| 7 | Discovered policy information | CiTool successfully returned policy details |
| 8 | Collected Code Integrity events | Events collected for the preceding 30 days |
| 9 | Reviewed event IDs | Event IDs 3033 and 3089 observed |
| 10 | Exported native event log | Code Integrity Operational EVTX preserved |
| 11 | Analyzed executable signatures | Signature status and hashes collected for selected executables |
| 12 | Extracted event XML | Event metadata and correlation identifiers extracted |
| 13 | Correlated event records | Activity ID-based correlation output created |
| 14 | Validated Wazuh telemetry | Endpoint process telemetry for the event-log export command observed |
| 15 | Hashed artifacts | SHA-256 artifact inventory created |
| 16 | Reviewed artifact inventory | Investigation files and directory structure verified |
| 17 | Generated findings report | Findings report created for review |

## Evidence Preservation

The investigation preserved:

- Host baseline information
- Timezone information
- PowerShell version
- Event channel inventory
- Secure Boot status
- Device Guard information
- Code Integrity filesystem inventory
- CiTool policy discovery output
- Event CSV collection
- Native EVTX export
- Event summary
- Signature analysis
- Event XML extraction
- Event correlation
- Artifact hashes
- Findings report

## Timeline Interpretation

This timeline documents the sequence of investigation and collection activities.

It is not a complete timeline of Windows Code Integrity activity. Event timestamps must be examined from the original event data when reconstructing individual system events.

## Final Status

The investigation completed the baseline, collection, policy discovery, event analysis, correlation, Wazuh telemetry review, and evidence-preservation phases.

The investigation remained read-only and did not change Code Integrity or application-control enforcement settings.
