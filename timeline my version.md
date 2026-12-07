# Timeline 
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

