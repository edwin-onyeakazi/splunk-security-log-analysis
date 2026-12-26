# Windows Security Log Analysis — Splunk Lab

**Author:** Edwin Ndubuisi Onyeakazi  
**Context:** Practical cybersecurity training in a controlled lab environment

## Objective
Use a SIEM to collect, search and review Windows security logs, build monitoring dashboards and investigate failed logon activity.

## Tools and skills
- Splunk Enterprise and Search Processing Language (SPL)
- Windows Event Logs and security event analysis
- Dashboard monitoring and evidence-based investigation

## Methodology
1. Collected Windows Event Logs into Splunk Enterprise.
2. Searched and reviewed the available events.
3. Built dashboards to support monitoring.
4. Investigated Windows Event ID 4625 (failed logon) in the selected data and time range.

## Findings
No matching Event ID 4625 events were found in the selected data and time period. This does not prove that no failed logons occurred outside the scope of the search.

## Lessons and next steps
- Validate log ingestion and relevant time ranges before interpreting results.
- Distinguish a negative search result from evidence that an activity did not occur.
- Extend the lab with controlled test events and documented SPL queries to validate detection coverage.

## Evidence
This README summarises the completed training exercise. Original screenshots, exported searches and dashboard evidence can be added when available; none are included here yet.

[LinkedIn profile](https://www.linkedin.com/in/edwin-onyeakazi/)
