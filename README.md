# Windows Security Log Monitoring and Dashboard — Splunk SIEM Lab

**Author:** Edwin Ndubuisi Onyeakazi  
**Date:** 31 August 2026  
**Context:** Practical cybersecurity training lab

## Objective
Gain hands-on experience with Splunk Enterprise as a Security Information and Event Management (SIEM) platform by configuring Windows Event Log collection, searching collected events, creating visualisations and building a monitoring dashboard.

## Tools
- Windows 11 Pro
- Splunk Enterprise and Search & Reporting
- Windows Event Logs
- SPL (Search Processing Language)

## Installation and log collection
1. Installed Splunk Enterprise on Windows 11 Pro and accessed Splunk Web locally.
2. Confirmed that Search & Reporting was available.
3. Opened Add Data, selected Monitor and configured Local Event Logs.
4. Selected the Windows event logs and used the main index. The input was successfully created, and events became available for searching.

## Example searches
These searches are taken from the project write-up; the local hostname is replaced with a placeholder for privacy. Substitute the relevant hostname in your own lab.

```spl
source="WinEventLog:*" host="<LAB_HOST>"
```

Summarise event activity over time:

```spl
source="WinEventLog:*" host="<LAB_HOST>"
| timechart count
```

## Windows System Monitoring dashboard
I created four dashboard panels:
- Events Over Time
- Events by Source Type
- Events by Host
- Security Events by Event Code

The dashboard provided an overview of activity and allowed logs to be grouped by relevant characteristics.

## Findings
- Splunk successfully collected Windows Event Logs from different event sources.
- Events could be searched using SPL and visualised using dashboards.
- I investigated failed logon activity by searching Windows Event ID 4625. **No matching events were found in the selected data and time period.**

A negative search result is limited to the selected logs and time range; it does not establish that no failed logon activity occurred elsewhere.

## Reflection
I gained experience configuring event log inputs, using basic SPL, summarising events with stats and timechart, and creating dashboard visualisations. Effective SIEM monitoring depends on the quality and coverage of collected data. A future controlled test could generate known failed logon events to validate detection coverage.

## Evidence
This README is based on the supplied project write-up. Draft screenshot placeholders have been removed; the supplied document did not contain embedded screenshots. Original dashboard screenshots, exported searches and the proofread Word report are not yet attached.

[LinkedIn profile](https://www.linkedin.com/in/edwin-onyeakazi/)
