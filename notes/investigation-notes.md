
# Investigation Notes – Lab 04: Windows Defender Architecture and Configuration

## 1. Investigation Summary

This investigation examined Microsoft Defender Antivirus on a Windows 11 Pro endpoint. The objective was to identify Defender components, inspect their operational states, review antivirus configuration, and examine Defender Operational events.

All collection activities were performed using PowerShell 7.7.0. No security settings or protection controls were modified.

**Collection date:** 07 December 2026  
**Host:** DESKTOP-9MMM37V  
**Operating System:** Windows 11 Pro, Build 26200  
**Lab Directory:** `C:\EPP-EDR-Labs\Lab04`

## 2. System Context

The endpoint information was collected and saved to:

```text
evidence\system-information.txt
```

Observed environment:

- Computer: DESKTOP-9MMM37V
- User: Dell
- OS: Microsoft Windows 11 Pro
- OS Version: 10.0.26200
- Build: 26200
- PowerShell: 7.7.0
- Collection timestamp: 07-12-2026 07:26:30

This information establishes the system context for interpreting the collected Defender telemetry.

## 3. Service Analysis

The following services were queried:

- WinDefend
- WdNisSvc
- MDCoreSvc
- SecurityHealthService
- wscsvc

### Observed Results

| Service | State | Start Mode |
|---|---|---|
| WinDefend | Running | Auto |
| MDCoreSvc | Running | Auto |
| SecurityHealthService | Running | Manual |
| WdNisSvc | Stopped | Manual |
| wscsvc | Running | Auto |

### Analysis

`WinDefend` was running, and `MDCoreSvc` was also running. The Windows Security and Security Center services were running.

`WdNisSvc` was stopped. This observation is consistent with the separately reported disabled NIS status, but the service state alone does not explain the complete operating mode.

The service query confirms component presence and reported state. It does not independently establish that all Defender protection features are active.

Evidence:

```text
evidence\defender-services.txt
```

## 4. Driver Analysis

The following drivers were inspected:

- WdBoot
- WdFilter
- WdNisDrv

### Observed Results

| Driver | State | Start Mode |
|---|---|---|
| WdBoot | Stopped | Boot |
| WdFilter | Running | Boot |
| WdNisDrv | Stopped | Manual |

### Analysis

`WdFilter` was running, while `WdBoot` and `WdNisDrv` were reported as stopped at collection time.

The `WdBoot` driver was configured with a Boot start mode. Its stopped state in this query should not automatically be classified as a failure.

`WdFilter` was running, confirming that the filesystem mini-filter driver was active at the time of collection.

The driver results must be correlated with Defender's operating mode and protection status rather than used as a standalone health assessment.

Evidence:

```text
evidence\defender-drivers.txt
```

## 5. Process Analysis

The process query searched for:

- MsMpEng.exe
- NisSrv.exe
- MpCmdRun.exe
- MpDefenderCoreService.exe

### Observed Results

| Process | PID | Parent PID |
|---|---:|---:|
| MpDefenderCoreService.exe | 5300 | 1220 |
| MsMpEng.exe | 5972 | 1220 |

The query returned two matching processes.

`MsMpEng.exe` is the Antimalware Service Executable, while `MpDefenderCoreService.exe` is associated with the Defender Core Service.

`NisSrv.exe` and `MpCmdRun.exe` were not returned. The command-line utility is not expected to run continuously, and a process not appearing in a point-in-time query is not sufficient evidence of a fault.

The `ExecutablePath` property was blank for the two returned processes in this collection. This is a limitation of the captured process output, not proof that the executables lack a file path.

Evidence:

```text
evidence\defender-processes.txt
```

## 6. Defender Protection Status

The `Get-MpComputerStatus` query returned the following values:

| Property | Observed Value |
|---|---|
| AMServiceEnabled | True |
| AMRunningMode | SxS Passive Mode |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | False |
| BehaviorMonitorEnabled | False |
| IoavProtectionEnabled | False |
| NISEnabled | False |
| IsTamperProtected | True |
| AntivirusSignatureVersion | 1.463.635.0 |
| AntivirusSignatureLastUpdated | 06-12-2026 13:13:08 |
| AMEngineVersion | 1.1.26100.4 |
| AMProductVersion | 4.18.26100.4 |

### Analysis

The most significant result was:

```text
AMRunningMode : SxS Passive Mode
```

Although Defender reported its antivirus service and antivirus status as enabled, the following protection capabilities were reported as disabled:

- Real-time protection
- Behavior monitoring
- IOAV protection
- Network Inspection System

Tamper protection was reported as enabled.

These properties must be interpreted individually. An enabled service or antivirus status property does not establish that real-time protection is operating.

Evidence:

```text
evidence\defender-protection-status.txt
```

## 7. Configuration Preference Analysis

Selected preferences were collected using `Get-MpPreference`.

| Preference | Observed Value |
|---|---|
| DisableRealtimeMonitoring | False |
| DisableBehaviorMonitoring | False |
| DisableIOAVProtection | False |
| DisableScriptScanning | False |
| MAPSReporting | 0 |
| SubmitSamplesConsent | 1 |
| PUAProtection | 1 |
| CloudBlockLevel | 0 |
| EnableControlledFolderAccess | 0 |

### Analysis

The four queried `Disable*` properties returned `False`. This indicates that those preferences were not reporting an explicit disabled setting through these properties.

However, the protection status query separately reported real-time protection, behavior monitoring, and IOAV protection as `False`.

This is an important distinction:

- Preferences describe configured values.
- Status properties describe reported operational state.
- Neither should be substituted for the other.

The numeric values for MAPS reporting, sample submission, cloud block level, PUA protection, and Controlled Folder Access were preserved as returned. They should be interpreted using the relevant Microsoft documentation and the endpoint's policy context before making a stronger configuration assessment.

Evidence:

```text
evidence\defender-preferences.txt
```

## 8. Exclusion Analysis

The exclusion query identified two path exclusions:

```text
C:\CompromisedWorkstationLab
C:\RansomwareDefenseLab
```

No process or extension exclusions were returned by the queried properties.

### Security Considerations

Path exclusions can reduce antivirus inspection of files within the excluded locations. Their scope and justification should therefore be reviewed.

The two paths appear to be lab-related directory names, but the query itself does not establish who created the exclusions, why they were created, or whether they remain necessary.

Recommended validation:

1. Confirm the owner and purpose of each directory.
2. Determine when the exclusions were introduced.
3. Review whether the entire directory requires exclusion.
4. Check whether narrower exclusions would be sufficient.
5. Correlate the exclusions with relevant configuration-change events.
6. Document the approval or justification for retaining them.

No exclusions were added or removed during this investigation.

Evidence:

```text
evidence\defender-exclusions.txt
```

## 9. Version Information

Observed version information:

| Component | Version |
|---|---|
| Defender Product | 4.18.26100.4 |
| Antimalware Engine | 1.1.26100.4 |
| Antivirus Signature | 1.463.635.0 |
| Antispyware Signature | 1.463.635.0 |
| NIS Engine | 1.1.26100.4 |
| NIS Signature | No value returned |

The antivirus and antispyware signature versions matched. The NIS signature version field returned no value.

The signature timestamp was 06-12-2026 13:13:08. This records the reported update time; it does not independently establish protection effectiveness.

Evidence:

```text
evidence\defender-version-information.txt
```

## 10. Defender Operational Event Analysis

The following event IDs were queried over a 30-day period:

| Event ID | Investigation Purpose |
|---|---|
| 1116 | Detection events |
| 1117 | Response actions |
| 5001 | Real-time protection disabled |
| 5007 | Defender configuration changes |

### Observed Results

The returned output contained multiple Event ID 5007 records.

Examples of observed registry paths and values included:

```text
HKLM\SOFTWARE\Microsoft\Windows Defender\UX Configuration\ToastOrSsoTrigger

HKLM\SOFTWARE\Microsoft\Windows Defender\CoreService\WdConfigHash
```

Other records referenced Defender feature-control and configuration entries.

The records included repeated value transitions for `ToastOrSsoTrigger` and changes to `WdConfigHash`.

No Event IDs 1116, 1117, or 5001 were returned by this query.

### Analysis

Event ID 5007 records a Defender configuration change. It is useful for investigating changes to Defender settings, but it does not automatically mean that a security control was disabled or that malware performed the change.

The observed `ToastOrSsoTrigger` transitions and `WdConfigHash` changes require contextual validation. The available output does not establish the initiating process or the actor responsible for every change.

No malware detection or remediation event was established from the returned event sample.

Evidence:

```text
logs\defender-operational-events.txt
```

## 11. Evidence Inventory

The evidence inventory confirmed the following files:

```text
evidence\
    system-information.txt
    defender-services.txt
    defender-drivers.txt
    defender-processes.txt
    defender-protection-status.txt
    defender-preferences.txt
    defender-exclusions.txt
    defender-version-information.txt

logs\
    defender-operational-events.txt

reports\
    evidence-inventory.txt
```

The operational event export was approximately 229 KB. The inventory was saved successfully.

## 12. Overall Assessment

### Confirmed Observations

- Defender reported `SxS Passive Mode`.
- `WinDefend` and `MDCoreSvc` were running.
- `WdNisSvc` was stopped.
- `WdFilter` was running.
- `MsMpEng.exe` and `MpDefenderCoreService.exe` were present.
- Real-time protection, behavior monitoring, IOAV protection, and NIS were reported as disabled.
- Tamper protection was reported as enabled.
- Two path exclusions were configured.
- Multiple Event ID 5007 records were returned.

### Items Requiring Further Validation

- Business justification and ownership of the two path exclusions.
- The reason for Defender's passive operating mode.
- The context and initiating activity behind selected Event ID 5007 changes.
- The meaning of numeric preference values in the applicable policy context.
- The blank NIS signature version and process executable-path fields.

### Not Established

- That the Event ID 5007 changes were malicious.
- That malware was detected or remediated during the queried period.
- That Defender was providing active real-time antivirus protection.
- That the two exclusions were created by an attacker.
- That the absence of selected event IDs proves those activities never occurred.

## 13. Conclusion

The investigation provided a practical view of Microsoft Defender's services, drivers, processes, configuration preferences, exclusions, version information, and operational event telemetry.

The central finding was that Defender reported itself in `SxS Passive Mode`, with several individual protection capabilities disabled despite some service and antivirus status properties reporting `True`.

The investigation also identified two path exclusions and multiple configuration-change events. These are relevant review items, but neither should be classified as malicious without additional evidence.

The assessment remained read-only and preserved the endpoint's existing configuration.
