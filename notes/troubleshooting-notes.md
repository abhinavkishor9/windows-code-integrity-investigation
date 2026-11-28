# Lab 148 — Troubleshooting Notes
## 1. PowerShell Parser Error During Artifact Validation

### Problem

The artifact validation script returned:

```text
ParserError:
An empty pipe element is not allowed.
```

The error occurred when piping directly from the `foreach` statement.

### Cause

The PowerShell parser rejected the pipeline placement following the `foreach` block.

### Resolution

Assign the loop output to a variable first, then pipe the variable to `Format-Table`.

```powershell
$ArtifactCheck = foreach ($File in $RequiredFiles) {
    [PSCustomObject]@{
        File   = $File
        Exists = Test-Path $File
    }
}

$ArtifactCheck | Format-Table -AutoSize
```

---

## 2. CiTool Policy Discovery

### Problem

Policy state could not be determined from the filesystem inventory alone.

### Resolution

Use:

```powershell
CiTool.exe -lp
```

Review the returned policy properties, including:

- Friendly Name
- Policy ID
- Base Policy ID
- Has File on Disk
- Is Currently Enforced
- Is Authorized
- Status

### Lesson

Do not treat a policy file on disk as proof that the policy is active or enforced.

---

## 3. Secure Boot Query

### Command

```powershell
Confirm-SecureBootUEFI
```

### Observed

The command returned:

```text
True
```

### Troubleshooting

If the command is unavailable, unsupported, or fails:

- Preserve the exact error message.
- Do not assume Secure Boot is disabled.
- Document the result as unavailable.
- Investigate using other system evidence only when appropriate.

---

## 4. Device Guard Information

### Command

```powershell
Get-CimInstance `
    -Namespace "root\Microsoft\Windows\DeviceGuard" `
    -ClassName Win32_DeviceGuard
```

### Troubleshooting

If CIM information cannot be retrieved:

- Verify the namespace and class.
- Preserve the error output.
- Avoid interpreting missing CIM output as proof that VBS or Code Integrity is disabled.

---

## 5. Event Channel Discovery

### Command

```powershell
Get-WinEvent -ListLog "*CodeIntegrity*"
```

### Observed

The Code Integrity Operational channel was available and enabled.

### Troubleshooting

If no channel is returned:

- Confirm the command is executed on the Windows endpoint.
- Review the command's error handling.
- Distinguish unavailable channels from channels that exist but contain no records.

---

## 6. Event Collection

### Command

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = "Microsoft-Windows-CodeIntegrity/Operational"
    StartTime = (Get-Date).AddDays(-30)
}
```

### Observed

Event IDs 3033 and 3089 were returned.

### Troubleshooting

If no events are returned:

- Confirm the event channel exists.
- Confirm it is enabled.
- Verify the requested time range.
- Review the channel's retention and record count.
- Do not interpret the absence of returned records as proof that no Code Integrity evaluations occurred.

---

## 7. Event Correlation

### Problem

Multiple Code Integrity records may be related and require grouping.

### Resolution

Activity IDs were extracted and used to group related events.

### Troubleshooting

- Confirm Activity IDs were extracted correctly.
- Preserve record IDs and event IDs.
- Avoid correlating events solely because their timestamps are close.
- Do not treat correlation as proof of maliciousness.

---

## 8. Wazuh Validation

### Observed

Wazuh Discover displayed endpoint telemetry associated with:

`C:\Windows\System32\wevtutil.exe`

The command line contained the EVTX export operation for the Code Integrity Operational channel.

### Troubleshooting

When reviewing Wazuh:

- Filter for the correct endpoint agent.
- Avoid confusing agent `001` with manager agent `000`.
- Verify the displayed record's source and fields.
- Distinguish process telemetry from native Windows Code Integrity events.
- Do not claim direct CI event ingestion based solely on the export command's process record.

---

## 9. Artifact Hashing

### Problem

Collected artifacts require an integrity reference.

### Resolution

SHA-256 hashes were recorded for collected artifacts.

### Troubleshooting

If a file is missing:

- Confirm the expected path.
- Verify the collection command completed.
- Do not hash a nonexistent or incorrectly located artifact.
- Document missing artifacts rather than creating placeholder evidence.

---

## 10. PowerShell CSV Warnings

### Observed

PowerShell displayed warnings that `-NoTypeInformation` is obsolete and has no effect.

### Impact

The warning did not prevent the CSV exports from being created.

### Lesson

The warning is informational for the current PowerShell version and does not automatically indicate export failure.

---

## 11. Evidence Interpretation

### Common Investigation Mistakes

- Treating event ID 3033 as automatically malicious.
- Treating event ID 3089 as an independent proof of a block.
- Assuming a `.cip` file is enforced because it exists.
- Assuming every unsigned file is blocked.
- Treating an Activity ID match as proof of maliciousness.
- Assuming missing events mean no evaluations occurred.
- Treating Wazuh process telemetry as proof of native Code Integrity event ingestion.
- Treating a hash as proof that a file is safe.
- Replacing unknown findings with assumptions.

---

## 12. General Troubleshooting Approach

1. Verify the command and its parameters.
2. Confirm the relevant channel or filesystem path exists.
3. Review the exact error or warning.
4. Check whether the artifact was actually created.
5. Validate the artifact's contents.
6. Preserve the original output.
7. Document unresolved issues and collection limitations.
