# Lab-04-Windows-Defender-Architecture-and-Configuration
## Overview
### 1. Introduction

Microsoft Defender Antivirus is a built-in antimalware component in Windows. It provides endpoint protection through a combination of scanning capabilities, security intelligence, behavior monitoring, cloud-delivered protection, and supporting Windows services and drivers.

For a security analyst, understanding Defender involves more than checking whether the antivirus service is running. It requires understanding the components involved, how they interact, and whether the relevant protection capabilities are configured and operational.

This lab focuses on inspecting Defender architecture and configuration through PowerShell.

### 2. Major Defender Components

#### 2.1 Defender Antivirus Service

The primary service is:

```text
WinDefend
```

It is associated with the Microsoft Defender Antivirus engine and its core antivirus functionality.

The service state is useful for understanding whether the service is running, but it does not independently establish that all Defender protection features are active.

#### 2.2 Defender Core Service

The service name is:

```text
MDCoreSvc
```

It supports Microsoft Defender Antivirus core functionality.

Its presence and state should be considered alongside the Defender platform version and overall protection status.

#### 2.3 Network Inspection Service

The service is:

```text
WdNisSvc
```

Its associated process is:

```text
NisSrv.exe
```

The Network Inspection System provides network-related inspection capabilities.

Its operational state should be assessed using the service state and Defender's `NISEnabled` property.

#### 2.4 Defender Processes

Important processes include:

| Process | Role |
|---|---|
| MsMpEng.exe | Antimalware Service Executable |
| NisSrv.exe | Network Inspection Service process |
| MpCmdRun.exe | Defender command-line utility |
| MpDefenderCoreService.exe | Defender Core Service process |

A process query is only a point-in-time observation. Some utilities are launched only when needed, so their absence does not automatically indicate a fault.

### 3. Defender Drivers

Defender uses supporting drivers for protection-related functionality.

| Driver | General Role |
|---|---|
| WdBoot | Defender boot driver |
| WdFilter | Defender filesystem mini-filter driver |
| WdNisDrv | Network Inspection System driver |

The filesystem mini-filter driver participates in filesystem-related inspection. Network inspection components provide supporting network inspection functionality.

Driver state must be interpreted in context. A stopped driver is not automatically evidence of a malfunction.

### 4. Defender Operating Modes

Defender can operate in different modes depending on the Windows configuration and the presence of other antivirus products.

#### Active Mode

Defender operates as the primary antivirus solution and provides its configured antivirus protection capabilities.

#### Passive Mode

Defender is not the primary antivirus solution. Its behavior and available capabilities differ from active mode.

#### Disabled Mode

Defender Antivirus is not operating as an active antivirus protection solution.

The operating mode should be checked using:

```powershell
Get-MpComputerStatus |
Select-Object AMRunningMode
```

A security analyst should never conclude that Defender is actively protecting the endpoint simply because `WinDefend` is running or `AntivirusEnabled` returns `True`.

### 5. Protection Status and Configuration Preferences

Two important PowerShell cmdlets are:

```powershell
Get-MpComputerStatus
Get-MpPreference
```

They provide different types of information.

#### Get-MpComputerStatus

Reports Defender's protection status and version information.

Important properties include:

- `AMServiceEnabled`
- `AMRunningMode`
- `AntivirusEnabled`
- `RealTimeProtectionEnabled`
- `BehaviorMonitorEnabled`
- `IoavProtectionEnabled`
- `NISEnabled`
- `IsTamperProtected`

#### Get-MpPreference

Reports configured Defender preferences.

Examples include:

- Real-time monitoring preferences
- Behavior monitoring preferences
- Cloud protection settings
- Sample submission preferences
- Potentially unwanted application protection
- Controlled Folder Access
- Antivirus exclusions

A configured preference is not necessarily proof that the corresponding protection feature is currently operational.

Both cmdlets should be reviewed together.

### 6. Important Protection Capabilities

#### Real-Time Protection

Monitors files and other supported activity as they occur. It helps detect threats without relying only on scheduled or manual scans.

#### Behavior Monitoring

Evaluates application behavior to identify potentially suspicious activity.

#### IOAV Protection

Provides inspection of downloaded files and attachments.

#### Cloud-Delivered Protection

Uses Microsoft's cloud protection capabilities to support threat detection and response.

#### Potentially Unwanted Application Protection

Helps identify potentially unwanted applications that may negatively affect the endpoint.

#### Controlled Folder Access

Provides protection for selected folders against unauthorized changes by untrusted applications.

The availability and operational state of these capabilities depend on configuration, policy, and Defender operating mode.

### 7. Antivirus Exclusions

Defender supports exclusions for different types of objects, including:

- Paths
- Processes
- File extensions

Exclusions can be legitimate in specific operational scenarios, but overly broad exclusions can reduce antivirus inspection coverage.

A security analyst should establish:

1. What is excluded?
2. Why is it excluded?
3. Who authorized it?
4. Is the exclusion still necessary?
5. Can the scope be reduced?

An exclusion is a review item, not automatic evidence of compromise.

### 8. Defender Versions and Security Intelligence

Defender version information includes:

| Version Type | Meaning |
|---|---|
| Product Version | Installed Defender platform version |
| Engine Version | Antimalware engine version |
| Antivirus Signature | Antivirus security intelligence version |
| Antispyware Signature | Antispyware security intelligence version |
| NIS Engine | Network Inspection System engine version |
| NIS Signature | Network Inspection System security intelligence version |

Security intelligence helps Defender identify known threats. Recording the version and last update time provides useful context during endpoint investigations.

A recent signature timestamp does not prove that every protection feature is active or that every threat will be detected.

### 9. Defender Operational Event Logs

Defender records operational activity in:

```text
Microsoft-Windows-Windows Defender/Operational
```

Important event IDs include:

| Event ID | General Meaning |
|---|---|
| 1116 | Malware or potentially unwanted software detected |
| 1117 | Action taken in response to a detection |
| 5001 | Real-time protection disabled |
| 5007 | Defender configuration changed |

Event logs help analysts reconstruct relevant activity.

Event ID 5007 is particularly useful when investigating configuration changes. However, the event itself does not establish that a change was unauthorized or malicious.

Analysts should review the changed value, timestamp, surrounding events, process activity, user context, and expected system behavior.

### 10. How a Security Analyst Assesses Defender

A practical assessment should correlate multiple sources:

1. **Services:** Are the relevant Defender services present and running?
2. **Drivers:** What are the reported states and startup configurations?
3. **Processes:** Which Defender processes are present?
4. **Operating mode:** Is Defender active, passive, or disabled?
5. **Protection status:** Which capabilities are reported as enabled?
6. **Preferences:** What settings are configured?
7. **Exclusions:** Are any paths, processes, or extensions excluded?
8. **Versions:** Are platform, engine, and intelligence versions available?
9. **Operational events:** Were detections, response actions, or configuration changes recorded?

No single result should be used as the complete endpoint protection verdict.

### 11. Key Takeaway

Microsoft Defender architecture is made up of services, processes, drivers, protection capabilities, configuration preferences, and operational telemetry.

The most important analytical distinction is between:

- Defender being installed.
- Defender services and components being present.
- Defender preferences being configured.
- Individual protection capabilities being operational.

A security analyst must correlate these observations to make an accurate assessment of endpoint protection.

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

## Lab Objectives – Windows Defender Architecture and Configuration

### 1. Primary Objective

The primary objective of this lab is to develop practical knowledge of Microsoft Defender Antivirus architecture and learn how to assess its configuration and operational state on a Windows endpoint.

The investigation uses native PowerShell cmdlets and Windows management interfaces to collect information without changing the endpoint's security configuration.

### 2. Technical Objectives

By completing this lab, the learner should be able to:

#### Objective 1 – Identify Defender Components

- Identify the primary Defender Antivirus service.
- Understand the role of Defender Core Service.
- Identify the Network Inspection Service.
- Recognize important Defender processes.
- Understand the purpose of supporting Defender drivers.

#### Objective 2 – Inspect Component States

- Query Defender-related Windows services.
- Inspect driver state and startup configuration.
- Identify running Defender processes.
- Understand why component presence does not automatically establish active protection.

#### Objective 3 – Assess Defender Operating Mode

- Retrieve the reported Defender operating mode.
- Distinguish active, passive, and disabled modes.
- Understand the significance of third-party antivirus registration.
- Avoid interpreting an enabled service as proof of active real-time protection.

#### Objective 4 – Examine Protection Capabilities

- Inspect real-time protection status.
- Review behavior monitoring.
- Examine IOAV protection status.
- Inspect Network Inspection System status.
- Review tamper protection status.
- Correlate individual protection properties with Defender's operating mode.

#### Objective 5 – Review Configuration Preferences

- Retrieve selected Defender preferences.
- Examine cloud protection and sample submission settings.
- Review potentially unwanted application protection.
- Inspect Controlled Folder Access configuration.
- Distinguish configured preferences from operational protection status.

#### Objective 6 – Investigate Antivirus Exclusions

- Identify path exclusions.
- Inspect process and extension exclusions.
- Understand how exclusions affect antivirus inspection.
- Evaluate the need for business justification and scope validation.

#### Objective 7 – Examine Version Information

- Record Defender product and engine versions.
- Identify antivirus and antispyware signature versions.
- Review signature update timestamps.
- Inspect available Network Inspection System version information.

### Objective 8 – Analyze Operational Events

- Query the Defender Operational event log.
- Identify detection and response event categories.
- Review configuration-change events.
- Understand why Event ID 5007 requires contextual investigation.
- Distinguish event observations from confirmed security incidents.

### 3. Investigation and Documentation Objectives

The learner should also be able to:

- Preserve command output as investigation evidence.
- Record system and collection context.
- Maintain an evidence inventory.
- Document findings with clear technical explanations.
- Separate confirmed observations from assumptions.
- Identify follow-up validation requirements.
- Produce a concise endpoint protection assessment.

### 4. Expected Learning Outcome

After completing the lab, the learner should be able to conduct a basic read-only assessment of Microsoft Defender Antivirus using PowerShell.

The learner should understand how Defender services, drivers, processes, operating modes, preferences, exclusions, versions, and operational events contribute to an endpoint protection assessment.

Most importantly, the learner should be able to distinguish between Defender being installed, configured, and actively providing individual protection capabilities.

## Lab Scenario

### Scenario

You are working as a SOC Analyst responsible for reviewing endpoint protection configurations across an organization's Windows workstations.

During a routine endpoint security assessment, you are assigned a Windows 11 workstation to determine how Microsoft Defender Antivirus is configured and whether its protection components are operating as expected.

The workstation has Defender installed, but the presence of the antivirus service alone is not sufficient to establish that the endpoint is receiving the expected level of protection.

You must examine Defender's architecture, component states, configuration preferences, exclusions, version information, and operational event records.

### Investigation Requirements

Perform a read-only assessment of the endpoint.

Your investigation should cover:

1. **Component discovery:** Identify Defender services, drivers, and processes, and record their reported states.

2. **Operating mode assessment:** Determine whether Defender reports active, passive, or disabled mode. Examine individual protection properties rather than relying on a single status field.

3. **Configuration review:** Inspect real-time protection preferences, behavior monitoring, cloud-related settings, PUA protection, and Controlled Folder Access.

4. **Exclusion review:** Identify configured path, process, and extension exclusions. Determine which entries require ownership and business-justification validation.

5. **Version assessment:** Record Defender platform, engine, and security intelligence versions.

6. **Event investigation:** Review Defender Operational events for detections, response actions, and configuration changes.

7. **Evidence preservation:** Save the collected output and prepare an investigation summary.

### Questions to Answer

At the end of the assessment, provide evidence-based answers to the following:

- Which Defender services, drivers, and processes were present?
- What operating mode did Defender report?
- Which protection capabilities were enabled or disabled?
- Did the configured preferences align with the reported protection status?
- Were any antivirus exclusions present?
- Were the exclusions appropriately scoped and justified?
- What Defender platform and signature versions were reported?
- Were any detection, response, or configuration-change events returned?
- Which observations require additional investigation?

### Investigation Constraints

- Do not disable Defender or tamper protection.
- Do not modify antivirus preferences.
- Do not add or remove exclusions.
- Do not stop Defender services or drivers.
- Do not uninstall or modify other antivirus products.
- Preserve original command output.
- Do not classify an event or configuration entry as malicious without supporting evidence.

### Expected Deliverable

Produce an endpoint protection assessment containing:

- System and collection details.
- Defender component inventory.
- Operating mode and protection status.
- Configuration preference findings.
- Antivirus exclusion assessment.
- Version information.
- Operational event analysis.
- Confirmed observations and unresolved questions.
- Final assessment and recommended follow-up checks.

### Scenario Completion Criteria

The investigation is complete when the analyst can explain the endpoint's Defender configuration, identify which protection capabilities are reported as operational, and document any configuration or telemetry findings requiring further validation.

The final assessment must distinguish between an observed configuration, an operational protection state, and a confirmed security incident. The objective is accurate endpoint security assessment—not simply confirming that Defender is installed or running.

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
```
