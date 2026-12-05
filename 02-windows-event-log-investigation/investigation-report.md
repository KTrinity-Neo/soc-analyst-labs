# Windows Security Event Log Investigation Report

## 1. Executive Summary

This project involved a practical investigation of Windows Security Event Logs using Windows Event Viewer on a Windows 11 system.

The investigation focused on authentication activities, user account management, logoff events, and security group membership changes.

The objective was to develop foundational Security Operations Center (SOC) skills through event identification, filtering, analysis, evidence collection, and documentation.

No confirmed malicious activity was established during this investigation.

## 2. Investigation Scope

**Operating System:** Windows 11  
**Investigation Tool:** Windows Event Viewer  
**Log Source:** Windows Logs → Security  
**Investigation Type:** Host-based security log investigation

The following event categories were examined:

- Authentication and logon activities
- Logoff activities
- User account management
- Password reset attempts
- Security group membership changes

## 3. Investigation Methodology

The investigation followed these steps:

1. Opened Windows Event Viewer.
2. Navigated to Windows Logs → Security.
3. Filtered the Security log using selected Event IDs.
4. Examined available event records.
5. Inspected relevant event properties and account information.
6. Recorded investigation results.
7. Captured screenshots as supporting evidence.
8. Documented findings and limitations.

## 4. Results and Analysis

### Authentication Events

**Event ID 4625 — Failed Logon**

No matching records were found in the available Security log.

**Event ID 4624 — Successful Logon**

Successful logon records were identified. One examined record showed:

- Account Name: SYSTEM
- Logon Type: 5
- Logon Process: Advapi
- Authentication Package: Negotiate

The observed Logon Type 5 indicates a service logon.

**Event ID 4634 — Logoff**

Logoff records were identified. One examined record showed:

- Account Name: user
- Logon ID: 0x7BF38A3

A corresponding 4624 record with the same Logon ID was not located during the manual review.

### Account Management Events

**Event ID 4720 — User Account Created**

No matching records were found.

**Event ID 4724 — Password Reset Attempt**

No matching records were found.

### Security Group Membership Events

The following events were investigated:

- Event ID 4732 — Member added to a local security group.
- Event ID 4728 — Member added to a global security group.
- Event ID 4733 — Member removed from a local security group.
- Event ID 4756 — Member added to a universal security group.
- Event ID 4757 — Member removed from a universal security group.

No matching records were found for these event IDs.

## 5. Security Observations

The investigation demonstrated the importance of monitoring Windows Security logs for authentication activity and changes to user accounts and group membership.

The successful logon and logoff events provided examples of authentication-related records.

The absence of matching records for the other event IDs should not be interpreted as proof that those activities never occurred. Audit configuration and log retention can affect event availability.

## 6. Investigation Limitations

- The investigation was restricted to records available in the local Windows Security log.
- Audit policies were not comprehensively validated.
- The investigation did not establish a confirmed relationship between the examined 4624 and 4634 events.
- Some group membership events are primarily associated with Active Directory environments.
- No incident-response or remediation action was required based on the evidence examined.

## 7. Conclusion

This project provided practical experience in Windows Security Event Log investigation.

The exercise strengthened foundational skills in:

- Windows Event Viewer navigation.
- Security Event ID identification.
- Log filtering and event inspection.
- Authentication event analysis.
- Basic event correlation.
- Evidence collection and documentation.

The investigation did not identify sufficient evidence to confirm a security incident.

## 8. Evidence

Supporting screenshots are available in the project's `screenshots/` directory.

## 9. Skills Demonstrated

- Windows Security Log Analysis
- Event ID Investigation
- Authentication Monitoring
- Basic Log Correlation
- Security Evidence Collection
- SOC Investigation Documentation
