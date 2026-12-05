# Windows Event Log Investigation — Findings

## 1. Project Overview

This project involved investigating Windows Security Event Logs using Windows Event Viewer.

The objective was to understand how Windows records authentication activities, account management events, and security group membership changes.

**Platform:** Windows 11  
**Tool:** Windows Event Viewer  
**Log source:** Windows Logs → Security  
**Focus:** SOC Analyst foundational investigation skills

## 2. Investigation Findings

| Event ID | Event Description | Investigation Result |
|---|---|---|
| 4625 | Failed logon | No matching records found |
| 4624 | Successful logon | Records found |
| 4634 | Logoff | Records found |
| 4720 | User account created | No matching records found |
| 4724 | Password reset attempt | No matching records found |
| 4732 | Member added to local security group | No matching records found |
| 4728 | Member added to global security group | No matching records found |
| 4733 | Member removed from local security group | No matching records found |
| 4756 | Member added to universal security group | No matching records found |
| 4757 | Member removed from universal security group | No matching records found |

## 3. Detailed Observations

### Event ID 4624 — Successful Logon

- Successful logon records were identified.
- One examined event showed the account name SYSTEM.
- The observed Logon Type was 5, indicating a service logon.
- The event was inspected using the General and Details tabs.

### Event ID 4634 — Logoff

- Logoff records were identified.
- One examined event showed the account name `user`.
- The recorded Logon ID was `0x7BF38A3`.
- A corresponding 4624 event with the same Logon ID was not located during the manual review.

### Other Security Events

The remaining investigated Event IDs returned no matching records in the currently available Security log.

These included failed logons, account creation, password reset attempts, and security group membership changes.

## 4. Key Findings

1. Windows Security logs provide useful records of authentication and account-related activities.
2. Event ID 4624 can help identify successful logon sessions.
3. Event ID 4634 can help identify when a logon session ends.
4. Logon IDs are useful when correlating related authentication events.
5. Group membership events are important for monitoring changes to user privileges and access.
6. Not finding an event does not establish that the activity never occurred.

## 5. Investigation Limitations

- The investigation was limited to events available in the retained Windows Security log.
- Some relevant audit policies may not have been enabled.
- Some event types are more commonly generated in Active Directory domain environments.
- The investigation did not establish a confirmed security incident.
- The manual correlation between Event IDs 4624 and 4634 did not produce a confirmed matching session.

## 6. Conclusion

This investigation provided practical experience using Windows Event Viewer to examine authentication events, logoff activity, account management events, and security group membership changes.

The project strengthened foundational skills in Windows log analysis, event filtering, evidence collection, and basic security investigation.
