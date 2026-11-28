
# Lab 148 — Investigation Notes

## Investigation Title

Windows Code Integrity Investigation

## Investigation Objective

Examine Windows Code Integrity telemetry, available policy information, system security configuration, event relationships, executable signature information, and endpoint telemetry visibility.

The objective is to establish what can be confirmed from the collected evidence without modifying endpoint security controls.

---

## 1. Host Baseline

### Observed

- Hostname: `DESKTOP-9MMM37V`
- OS product name reported by `Get-ComputerInfo`: Windows 10 Pro
- OS build: `26200`
- Architecture: 64-bit
- Domain: WORKGROUP
- PowerShell: `7.7.0`
- Timezone: India Standard Time (UTC+05:30)

### Analysis

The collected baseline documents the endpoint's reported operating-system details, build number, timezone, and PowerShell environment.

The OS product-name and build information should be preserved exactly as returned by the collection tools rather than silently reconciled.

---

## 2. Code Integrity Event Channel

### Observed

The following channel was identified:

`Microsoft-Windows-CodeIntegrity/Operational`

| Property | Observed value |
|---|---|
| Available | Yes |
| Enabled | Yes |
| Record count | 1,374 |
| Log mode | Circular |

### Analysis

The channel was available and enabled during collection.

The record count represents the channel's reported record count at the time of discovery. It does not represent the number of events collected during the 30-day investigation window.

Circular retention means older records may be overwritten as new events are generated.

---

## 3. AppLocker Channel Discovery

The following AppLocker channels were identified and enabled:

- Packaged app-Execution
- Packaged app-Deployment
- MSI and Script
- EXE and DLL

The reported record counts for the discovered AppLocker channels were zero.

### Analysis

The channels were available and enabled, but no records were reported in their respective channels at the time of collection.

This does not establish that AppLocker is absent from the system or that no related activity occurred outside the available retention period.

---

## 4. Code Integrity Filesystem Inventory

The following path was examined:

`C:\Windows\System32\CodeIntegrity`

The inventory included:

- CIPolicies directories
- Active policy directory
- Internal, Reserved, and Staged policy directories
- `.cip` policy files
- `driversipolicy.p7b`
- `VbsSiPolicy.p7b`
- `driver.stl`
- `previous.driver.stl`
- Token and update directories

### Analysis

The filesystem inventory confirms the presence of Code Integrity-related files and directories.

Filesystem presence alone does not prove that an individual policy is currently enforced. Policy state was therefore examined separately using CiTool.

---

## 5. Secure Boot and Device Guard

### Secure Boot

Observed result:

`True`

Secure Boot was reported as enabled.

### Device Guard

Observed properties included:

- Virtualization-Based Security status: `2`
- Code Integrity Policy Enforcement Status: `2`
- User Mode Code Integrity Policy Enforcement Status: `0`
- Security Services Configured: `{2}`
- Security Services Running: `{2}`

System information also reported Virtualization-Based Security as running and a hypervisor as detected.

### Analysis

The collected evidence confirms that Secure Boot was enabled and VBS was reported as running.

The raw Device Guard property values are preserved. Their interpretation should be based on the relevant Windows property definitions and the surrounding system context rather than treating numeric values as self-explanatory.

---

## 6. CiTool Policy Discovery

The following command was used:

```powershell
CiTool.exe -lp
```

The command successfully returned policy information.

Reported policy properties included:

- Policy ID
- Base Policy ID
- Friendly Name
- Version
- Platform Policy
- Signed status
- File-on-disk status
- Currently Enforced
- Authorized
- Status

Several policies were reported as enforced and authorized, including entries associated with:

- Microsoft Windows Driver Policy
- Microsoft Windows Cross Certificates for Code Integrity Exceptions Policy
- Microsoft Windows Virtualization Based Security Policy
- Microsoft Windows Endpoint Security Policy

Other discovered policy entries were reported as not enforced.

### Analysis

CiTool policy discovery provides more direct policy-state information than filesystem inventory alone.

The presence of a policy file and the policy's reported enforcement state are distinct pieces of evidence. Policy properties should be interpreted individually rather than assuming all discovered policies are active.

---

## 7. Code Integrity Event Collection

The investigation queried the Code Integrity Operational channel for the preceding 30 days.

Observed event IDs included:

- `3033`
- `3089`

Events were exported to CSV, and the native channel was exported to EVTX.

### Analysis

The observed records show that Code Integrity telemetry was present in the queried period.

Event ID 3033 was observed with an Error level, while event ID 3089 was observed with an Information level.

The complete event message and associated signature information must be reviewed before determining the specific file, signing requirement, or outcome represented by an individual event.

---

## 8. Event XML Examination

Event XML was extracted for analysis.

Fields examined included:

- Event timestamp
- Event ID
- Event record ID
- Activity ID
- Process ID
- Thread ID
- Provider information
- Event data

### Analysis

XML examination provides additional structured context that may not be visible in the basic event CSV.

The event message and XML should be considered together to understand the recorded event.

---

## 9. Event Correlation

Events were grouped using Activity IDs.

The correlation output contained groups of related events with:

- Activity ID
- Event count
- Event IDs
- Record IDs

The observed correlation groups contained records associated with event IDs 3033 and 3089.

### Analysis

Activity ID grouping was used as a correlation technique to identify related records.

Correlation is useful for reconstructing context, but a matching Activity ID does not independently prove malicious activity or a security-policy enforcement action.

---

## 10. Signature Analysis

Selected Windows executables were examined using:

- `Get-AuthenticodeSignature`
- `Get-FileHash`

The analysis was designed to document:

- File path
- Signature status
- Signer information
- Certificate information where available
- SHA-256 hash

### Analysis

Signature status and file hash provide different types of evidence.

A valid signature indicates a signature validation result, while a hash identifies the examined file content. Neither property by itself establishes that a file is safe or malicious.

The signature analysis CSV should be used as the source for file-specific conclusions.

---

## 11. Wazuh Validation

Wazuh Discover was used to inspect endpoint telemetry associated with the investigation.

The reviewed record contained:

- Agent ID: `001`
- Agent name: `DESKTOP-9MMM37V`
- Agent IP: `192.168.174.1`
- Image: `C:\Windows\System32\wevtutil.exe`
- Command line containing the Code Integrity Operational EVTX export command
- Description: Windows Event Log Utility
- Company: Microsoft Corporation
- Integrity level: High

### Analysis

The reviewed Wazuh record confirms visibility of the `wevtutil.exe` event-log export process in the endpoint telemetry.

This validates collection of related process telemetry. It does not independently confirm ingestion of native Code Integrity Event IDs 3033 and 3089.

---

## 12. Artifact Integrity

A SHA-256 inventory was created for collected investigation artifacts.

The inventory included artifacts such as:

- Native EVTX export
- CiTool policy discovery output
- Code Integrity filesystem inventory
- Other collected baseline, event, and analysis artifacts

### Analysis

The hash inventory establishes a recorded integrity reference for the collected artifacts at the time of hashing.

Hashing does not prove that an artifact is authentic or complete; it allows subsequent integrity comparisons against the recorded values.

---

## 13. Confirmed Findings

- Code Integrity Operational channel was available and enabled.
- The channel reported 1,374 records at collection time.
- Secure Boot was enabled.
- VBS was reported as running.
- CiTool policy discovery successfully returned policy information.
- Multiple policies were reported as enforced and authorized.
- Code Integrity Event IDs 3033 and 3089 were observed.
- Event XML extraction and Activity ID correlation were performed.
- A native EVTX export was created.
- Artifact hashes were recorded.
- Wazuh showed telemetry for the `wevtutil.exe` export process.

---

## 14. Plausible Findings

- Code Integrity event records may provide useful context for signing-level validation and associated signature information.
- Activity IDs can help associate related Code Integrity events.
- Policy discovery output can help distinguish policies that are reported as enforced from those that are not.
- Wazuh endpoint process telemetry can support investigation of event-log collection and export activity.

These interpretations must remain tied to the evidence available for each individual event or policy.

---

## 15. Unknown or Unverified

- Whether every Code Integrity evaluation generates a retained event.
- Whether all historical events are available within the channel retention period.
- Whether native Code Integrity events are directly ingested into Wazuh.
- Whether every discovered policy applies to every executable type.
- Whether any individual event represents malicious activity.
- Whether selected signature results generalize to all files on the endpoint.

---

## 16. Conclusion

The investigation established a baseline for the Windows endpoint, examined Code Integrity event telemetry and policy state, reviewed Secure Boot and VBS context, performed signature analysis, correlated events, and preserved artifacts.

The investigation confirms that Code Integrity telemetry and policy information were available for examination. It does not establish malicious activity or a specific enforcement incident.

The final assessment should remain evidence-based and distinguish observed events, policy configuration, correlation, and interpretation.
