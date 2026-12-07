# Lab 04 – Windows Defender Architecture and Configuration
## Overview

This lab explores Microsoft Defender Antivirus architecture and configuration on a Windows 11 endpoint. The objective was to inspect Defender services, drivers, processes, protection status, configuration preferences, exclusions, version information, and operational events using PowerShell.

The investigation focused on understanding how Defender components fit together and how to distinguish between installed components, configured settings, and protection features that are actively operating.

## Environment

| Component | Details |
|---|---|
| Host | DESKTOP-9MMM37V |
| Operating System | Windows 11 Pro |
| OS Version | 10.0.26200 |
| Build Number | 26200 |
| PowerShell | 7.7.0 |
| Collection Date | 07 December 2026 |
| Lab Path | `C:\EPP-EDR-Labs\Lab04` |

## Objectives

- Identify Microsoft Defender services and their states.
- Inspect Defender-related drivers and processes.
- Examine Defender's reported operating mode.
- Review real-time protection and other protection properties.
- Inspect cloud protection, sample submission, and other preferences.
- Identify configured antivirus exclusions.
- Record Defender platform, engine, and security intelligence versions.
- Review Defender Operational events for detections and configuration changes.
- Interpret the collected evidence without assuming that every configuration change is malicious.

## Investigation Activities

1. Collected system and operating-system information.
2. Enumerated Defender-related Windows services.
3. Inspected Defender system drivers.
4. Identified running Defender processes.
5. Queried `Get-MpComputerStatus`.
6. Reviewed selected `Get-MpPreference` properties.
7. Enumerated path, process, and extension exclusions.
8. Recorded platform, engine, and signature versions.
9. Queried Defender Operational events for Event IDs 1116, 1117, 5001, and 5007.
10. Generated an evidence inventory.

## Key Findings

### 1. Defender Operating Mode

`AMRunningMode` reported:

```text
SxS Passive Mode
```

Although `AMServiceEnabled` and `AntivirusEnabled` returned `True`, the following protection properties returned `False`:

- RealTimeProtectionEnabled
- BehaviorMonitorEnabled
- IoavProtectionEnabled
- NISEnabled

`IsTamperProtected` returned `True`.

These results show why the presence of Defender services and an enabled antivirus status property should not be treated as proof that all protection capabilities are actively operating.

### 2. Services and Drivers

The following services were observed:

| Service | State |
|---|---|
| WinDefend | Running |
| MDCoreSvc | Running |
| SecurityHealthService | Running |
| WdNisSvc | Stopped |
| wscsvc | Running |

Driver observations:

| Driver | State |
|---|---|
| WdBoot | Stopped |
| WdFilter | Running |
| WdNisDrv | Stopped |

The captured state of an individual service or driver must be interpreted in the context of the Defender operating mode and Windows startup behavior.

### 3. Processes

Two matching processes were returned by the process query:

- `MsMpEng.exe`
- `MpDefenderCoreService.exe`

`NisSrv.exe` and `MpCmdRun.exe` were not returned by that query. This is an observation at collection time, not proof that those components are unavailable.

### 4. Configuration Preferences

Selected values returned by `Get-MpPreference`:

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

The `Disable*` values represent preference configuration. They do not override the separate operational status reported by `Get-MpComputerStatus`.

### 5. Configured Exclusions

Two path exclusions were identified:

```text
C:\CompromisedWorkstationLab
C:\RansomwareDefenseLab
```

No process or extension exclusions were returned by the queried properties.

These exclusions should be reviewed for scope and business justification. Their presence alone does not establish malicious intent.

### 6. Version Information

| Component | Observed Version |
|---|---|
| Defender Product | 4.18.26100.4 |
| Antimalware Engine | 1.1.26100.4 |
| Antivirus Signature | 1.463.635.0 |
| Antispyware Signature | 1.463.635.0 |
| NIS Engine | 1.1.26100.4 |

The NIS signature version field returned no value.

### 7. Operational Events

The 30-day query returned multiple Event ID 5007 records.

Observed changes included:

- `UX Configuration\ToastOrSsoTrigger` value transitions.
- `CoreService\WdConfigHash` value changes.
- Other Defender feature and configuration entries.

No Event IDs 1116, 1117, or 5001 were returned by the query.

The Event ID 5007 records require contextual review. A configuration-change event does not independently establish that Defender protection was weakened or that malware modified the system.

## Evidence Structure

```text
Lab04/
├── evidence/
│   ├── system-information.txt
│   ├── defender-services.txt
│   ├── defender-drivers.txt
│   ├── defender-processes.txt
│   ├── defender-protection-status.txt
│   ├── defender-preferences.txt
│   ├── defender-exclusions.txt
│   └── defender-version-information.txt
├── logs/
│   └── defender-operational-events.txt
├── analysis/
└── reports/
    ├── evidence-inventory.txt
 
## Conclusion

This lab demonstrated how to inspect Microsoft Defender's architecture and configuration through Windows services, drivers, processes, PowerShell cmdlets, and operational event logs.

The most important finding was the distinction between Defender being present and reporting an enabled antivirus service versus its individual protection capabilities being active. The endpoint reported `SxS Passive Mode`, while real-time protection, behavior monitoring, IOAV protection, and NIS were reported as disabled.

The investigation also identified two configured path exclusions and multiple Event ID 5007 configuration-change records. Neither observation should be treated as malicious without additional validation.

All activities were read-only. No Defender settings, exclusions, services, drivers, or security controls were modified.

## Learning Outcome

The lab strengthened practical understanding of:

- Microsoft Defender components and their roles.
- Defender operating modes.
- Service, driver, and process inspection.
- Protection status versus configured preferences.
- Antivirus exclusions and their security implications.
- Defender version and security intelligence information.
- Operational event analysis and evidence-based interpretation.
