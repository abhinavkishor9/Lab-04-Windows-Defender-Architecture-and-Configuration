
# Troubleshooting Notes – Lab 04: Windows Defender Architecture and Configuration

## 1. Overview

This document records observations and troubleshooting considerations encountered while inspecting Microsoft Defender Antivirus on Windows 11 Pro.

The lab used PowerShell 7.7.0 and read-only queries. No Defender settings, services, drivers, or exclusions were modified.

## 2. Defender Reports Antivirus Enabled but Real-Time Protection Disabled

### Observation

`Get-MpComputerStatus` returned:

```text
AMServiceEnabled          : True
AMRunningMode             : SxS Passive Mode
AntivirusEnabled          : True
RealTimeProtectionEnabled : False
BehaviorMonitorEnabled    : False
IoavProtectionEnabled     : False
NISEnabled                : False
```

### Interpretation

These properties describe different aspects of Defender's state.

`AMServiceEnabled` and `AntivirusEnabled` returning `True` do not establish that all protection capabilities are actively operating.

The reported `SxS Passive Mode` and the individual protection properties must be considered together.

### Troubleshooting Approach

- Confirm the current antivirus operating mode.
- Review registered antivirus products.
- Compare service states with protection status.
- Review relevant policy and management configuration.
- Avoid changing protection settings simply to make the status values appear enabled.

## 3. Defender Network Inspection Service Is Stopped

### Observation

```text
WdNisSvc
State     : Stopped
StartMode : Manual
```

`NISEnabled` also returned `False`.

### Interpretation

The service state and protection status are consistent with network inspection not being reported as active in this collection.

A stopped service is not automatically a service failure. Its operating mode and configuration must be considered.

### Troubleshooting Approach

- Check the Defender operating mode.
- Review the NIS status property.
- Inspect the related driver state.
- Confirm whether the component is expected to operate in the current endpoint configuration.

Do not force-start the service as part of this read-only lab.

## 4. Defender Driver State Differences

### Observation

| Driver | State | Start Mode |
|---|---|---|
| WdBoot | Stopped | Boot |
| WdFilter | Running | Boot |
| WdNisDrv | Stopped | Manual |

### Interpretation

The drivers have different roles and startup configurations. Their states should not be expected to be identical at every point in time.

The `WdBoot` driver being stopped in this query does not, by itself, prove a startup failure.

### Troubleshooting Approach

- Record the driver state and start mode.
- Correlate driver information with Defender service and protection status.
- Investigate errors in relevant Windows logs if a specific driver failure is suspected.
- Avoid changing driver startup configuration during evidence collection.

## 5. Some Defender Processes Were Not Returned

### Observation

The process query returned:

```text
MpDefenderCoreService.exe
MsMpEng.exe
```

It did not return:

```text
NisSrv.exe
MpCmdRun.exe
```

### Interpretation

The process query is a point-in-time snapshot.

`MpCmdRun.exe` is a command-line utility and is not expected to remain continuously running. The absence of `NisSrv.exe` should be interpreted alongside the stopped NIS service and disabled NIS status.

### Troubleshooting Approach

- Re-run the process query if a current snapshot is needed.
- Check the associated service state.
- Verify whether the component is expected to be active.
- Do not classify a missing process as malicious or faulty without additional evidence.

## 6. ExecutablePath Returned Blank

### Observation

The process query returned process IDs and parent process IDs, but `ExecutablePath` was blank for the two matching processes.

### Interpretation

The collected CIM output did not provide the executable paths. This does not establish that the executable files are missing.

### Troubleshooting Approach

If further path validation is required, use:

```powershell
Get-Process -Name MsMpEng, MpDefenderCoreService -ErrorAction SilentlyContinue |
Select-Object Name, Id, Path |
Format-List
```

Access to process details can depend on permissions and process protection.

Do not treat an unavailable path field as evidence of process masquerading.

## 7. Preference Values and Protection Status Do Not Match

### Observation

The preference query returned:

```text
DisableRealtimeMonitoring  : False
DisableBehaviorMonitoring  : False
DisableIOAVProtection      : False
```

However, the protection status query returned:

```text
RealTimeProtectionEnabled : False
BehaviorMonitorEnabled    : False
IoavProtectionEnabled     : False
```

### Interpretation

This is not necessarily a contradiction.

The `Disable*` preference properties report configured preference values. The `Get-MpComputerStatus` properties report the corresponding protection status.

A preference not explicitly configured as disabled does not guarantee that the feature is operational.

### Troubleshooting Approach

- Capture both `Get-MpPreference` and `Get-MpComputerStatus`.
- Review `AMRunningMode`.
- Check the registered antivirus products and relevant policy context.
- Preserve the raw values in the investigation report.
- Avoid interpreting a single property in isolation.

## 8. Defender Path Exclusions Found

### Observation

Two path exclusions were returned:

```text
C:\CompromisedWorkstationLab
C:\RansomwareDefenseLab
```

No process or extension exclusions were returned by the queried properties.

### Interpretation

Exclusions can reduce antivirus inspection within their configured scope.

The directory names suggest lab-related locations, but their names alone do not prove their purpose or authorization.

### Troubleshooting Approach

- Identify the owner of each excluded directory.
- Establish why each exclusion exists.
- Review its scope and necessity.
- Correlate its presence with configuration-change telemetry.
- Document whether the exclusion is approved and still required.

Do not remove exclusions during this lab.

## 9. NIS Signature Version Returned Blank

### Observation

```text
NISEngineVersion   : 1.1.26100.4
NISSignatureVersion :
```

### Interpretation

The engine version was returned, but the NIS signature version field was blank.

This is an observation about the returned property. It does not independently prove an installation or update failure.

### Troubleshooting Approach

- Record the blank field accurately.
- Consider the reported NIS operational state.
- Review component availability and applicable Microsoft documentation.
- Investigate further only if NIS is expected to be active in the endpoint configuration.

## 10. Event ID 5007 Appears Frequently

### Observation

The 30-day event query returned multiple Event ID 5007 records.

Examples referenced:

```text
UX Configuration\ToastOrSsoTrigger
CoreService\WdConfigHash
```

### Interpretation

Event ID 5007 records Defender configuration changes.

Some observed records involved repeated value transitions. Others involved Defender configuration or feature-control entries.

The event message includes a warning that unexpected changes may be related to malware. That warning is a reason to investigate, not a verdict.

### Troubleshooting Approach

1. Identify the registry value that changed.
2. Compare the old and new values.
3. Establish whether the change affects a security control.
4. Correlate the timestamp with process and user activity.
5. Check whether the change aligns with expected Windows or Defender activity.
6. Investigate unexplained changes further.

Do not classify all Event ID 5007 records as malicious.

## 11. No Detection or Response Events Returned

### Observation

The query included Event IDs 1116 and 1117, but the returned output contained Event ID 5007 records only.

### Interpretation

No matching detection or response records were returned by this query.

This does not prove that the endpoint has never experienced a detection or remediation event. It only describes the result of the selected query and time range.

### Troubleshooting Approach

- Confirm the queried log name and time range.
- Verify that the relevant event log is available.
- Review the query output and filters.
- Preserve the exact scope of the search in the report.

## 12. Large Operational Event Export

### Observation

The exported file was approximately 229 KB.

### Interpretation

The selected 30-day period returned many Event ID 5007 records. Exporting full event messages can produce a relatively large text file.

### Troubleshooting Approach

For a quick event summary, use:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = "Microsoft-Windows-Windows Defender/Operational"
    Id        = 1116, 1117, 5001, 5007
    StartTime = (Get-Date).AddDays(-30)
} -ErrorAction SilentlyContinue |
Group-Object Id |
Select-Object Name, Count |
Format-Table -AutoSize
```

This produces event counts by ID without replacing the original evidence export.

## 13. General Investigation Guidelines

- Preserve the original command output.
- Record the time range used for event queries.
- Distinguish configured preferences from operational status.
- Treat missing properties as unavailable observations, not proof of failure.
- Correlate service, driver, process, and event information.
- Validate exclusions before drawing conclusions.
- Do not label a configuration-change event malicious without supporting evidence.
- Do not modify endpoint protection settings during a read-only assessment.

## Conclusion

The main troubleshooting lesson from this lab is that Microsoft Defender's state cannot be assessed through a single service, process, or preference property.

A reliable assessment requires correlating the reported operating mode, protection status, preferences, component states, exclusions, and event telemetry.
