
# Timeline – Lab 04: Windows Defender Architecture and Configuration

**Date:** 07 December 2026  
**Host:** DESKTOP-9MMM37V  
**Operating System:** Windows 11 Pro  
**PowerShell:** 7.7.0

This timeline records the sequence of read-only collection activities performed during the Defender architecture and configuration investigation.

| Time | Activity | Observation / Result |
|---|---|---|
| 07:26:30 | Lab workspace and system information | Created Lab04 directories and recorded Windows 11 Pro, Build 26200, and PowerShell 7.7.0. |
| 07:28:11 | Defender service inspection | WinDefend and MDCoreSvc were running; WdNisSvc was stopped. SecurityHealthService and wscsvc were running. |
| 07:29:54 | Defender driver inspection | WdFilter was running; WdBoot and WdNisDrv were stopped. |
| 07:31:04 | Defender process inspection | MsMpEng.exe and MpDefenderCoreService.exe were returned by the process query. |
| 07:32:25 | Protection status inspection | Defender reported SxS Passive Mode. Real-time protection, behavior monitoring, IOAV protection, and NIS were reported as disabled. Tamper protection was reported as enabled. |
| 07:33:52 | Preference inspection | Collected selected Defender preference values, including monitoring, cloud, PUA, and Controlled Folder Access settings. |
| 07:35:29 | Exclusion inspection | Identified two path exclusions: C:\CompromisedWorkstationLab and C:\RansomwareDefenseLab. |
| 07:40:00 | Version inspection | Recorded Defender product, engine, antivirus signature, antispyware signature, and NIS engine versions. |
| 07:42:23 | Operational event review | Exported matching Defender Operational events from the preceding 30 days. Multiple Event ID 5007 records were observed. |
| 07:44:50 | Evidence inventory | Generated and saved the evidence inventory. |

## Key Investigation Observations

1. Defender reported `SxS Passive Mode`.
2. The primary Defender service and Defender Core Service were running.
3. Network Inspection Service was stopped.
4. Several protection capabilities were reported as disabled.
5. Two path exclusions were configured.
6. Multiple configuration-change events were returned.
7. No Event IDs 1116, 1117, or 5001 were returned by the selected query.

## Investigation Closure

The read-only inspection and evidence collection were completed. The collected results were documented for further analysis.

No Defender settings, exclusions, services, drivers, or endpoint security controls were modified during the lab.
