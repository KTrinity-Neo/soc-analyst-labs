# Windows Event Log Investigation

## Project Overview

A practical Windows Security Event Log investigation focused on identifying and examining authentication activities, account management events, and security group membership changes.

This project demonstrates foundational Security Operations Center (SOC) Analyst skills through hands-on investigation using Windows Event Viewer.

## Objectives

- Investigate Windows authentication events.
- Identify successful and failed logon records.
- Examine user logoff activities.
- Investigate account management events.
- Examine security group membership changes.
- Practise basic event correlation.
- Collect and document investigation evidence.

## Tools and Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 |
| Investigation Tool | Windows Event Viewer |
| Log Source | Windows Security Log |
| Platform | HP EliteBook laptop |

## Event IDs Investigated

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4720 | User account created |
| 4724 | Password reset attempt |
| 4732 | Member added to local security group |
| 4728 | Member added to global security group |
| 4733 | Member removed from local security group |
| 4756 | Member added to universal security group |
| 4757 | Member removed from universal security group |

## Key Findings

- Successful logon and logoff records were identified.
- One examined successful logon record showed a SYSTEM service logon (Logon Type 5).
- A logoff event was examined using its Logon ID.
- No matching records were found for the other investigated event types in the available Security log.
- No confirmed malicious activity was established.

## Project Structure

```text
02-windows-event-log-investigation/
│
├── README.md
├── findings.md
├── investigation-report.md
│
└── screenshots/
    ├── event-4624-successful-logon.png
    ├── event-4634-logoff-event.png
    └── [Other investigation screenshots]
```

## Investigation Methodology

1. Opened Windows Event Viewer.
2. Navigated to Windows Logs → Security.
3. Filtered events using specific Event IDs.
4. Examined available event properties.
5. Recorded observations and findings.
6. Captured screenshots as supporting evidence.
7. Documented the investigation.

## Investigation Limitations

- Analysis was limited to available retained Security log records.
- Audit policy configuration was not comprehensively validated.
- Event correlation did not establish a confirmed relationship between the examined 4624 and 4634 events.
- Some group membership events are primarily relevant to Active Directory environments.

The absence of matching records does not prove that the activities never occurred.

## Skills Demonstrated

- Windows Event Viewer
- Windows Security Log Analysis
- Event ID Investigation
- Authentication Monitoring
- Basic Event Correlation
- Security Evidence Collection
- SOC Investigation Documentation

## Project Outcome

This project provided hands-on experience investigating Windows Security logs and documenting findings using a structured SOC-style approach.

**Status:** Practical investigation and documentation completed.
