<div align="center">

![OPSWAT Cybersecurity Project Banner](assets/opswat-cybersecurity-banner.png)

# OPSWAT Central Management
## Endpoint Security, Patch Management & Vulnerability Assessment Lab

**A practical exploration of centralized endpoint security monitoring and security posture assessment.**

</div>

---

## 1. Project Overview

This project documents an assessment of **OPSWAT Central Management**, focusing on how a centralized platform can provide visibility into endpoint security policies, device compliance, operating-system patch status, third-party application vulnerabilities, and malware detection.

The exercise involved navigating the platform dashboards, reviewing the security information presented, and interpreting the findings from an endpoint-security perspective.

The main objective was to understand how security teams can monitor endpoint posture, identify potential weaknesses, and prioritize areas that may require further investigation or remediation.

> **Scope note:** This repository documents dashboard and policy review based on the evidence captured during the exercise. It does not claim that vulnerabilities were remediated, patches deployed, or policies successfully enforced.

## 2. Platform and Areas Reviewed

| Area | What was examined |
|---|---|
| Endpoint Security Policies | Security controls and policy status, including the Adobe Reader control policy |
| Patch Management | Operating-system patch inventory, severity, approval status, and deployment-related information |
| Third-Party Applications | Application vulnerability counts, known CVEs, and pending updates |
| Device Compliance | Overall compliance status and individual security-control indicators |
| Advanced Malware Detection | Availability of threat-analysis features and displayed threat summaries |

**Platform:** OPSWAT Central Management  
**Project focus:** Endpoint Security · Vulnerability Management · Patch Management · Compliance Monitoring

## 3. Assessment Activities and Observations

### A. Endpoint Security Policy Review

The Endpoint Security policy area was reviewed using the **Adobe Reader control policy**. The policy page displayed several security-control categories:

- Anti-Malware
- Encryption
- User Authentication
- Antiphishing
- Data Loss Prevention (DLP)
- Backup
- Firewall
- Hard Drive
- Operating System

The page displayed warning indicators for some controls, while the DLP control was shown as inactive. These indicators are useful starting points for an administrator reviewing whether endpoint security requirements are configured and monitored.

**Why it matters:** Centralized policy visibility helps security teams identify controls that may need attention. An inactive control should be reviewed against the organization's requirements before conclusions are made about its risk.

![Endpoint Security Policy – Adobe Reader](screenshots/01-endpoint-security-policy.webp)

### B. Operating-System Patch Management

The Patch Management area was reviewed to understand how available operating-system patches are presented for approval and deployment.

**Observed dashboard figures:**

| Metric | Dashboard observation |
|---|---:|
| Total missing OS patches | 12 |
| Pending approval patches | 12 |
| Missing security-critical patches | 0 |

The patch inventory included entries associated with Microsoft Defender security intelligence/definition updates, the Windows Malicious Software Removal Tool, and hardware-related drivers or firmware from vendors such as Realtek, Intel, MediaTek, and HP.

Some entries displayed unknown severity classifications. This is a reason to investigate the patch details and applicability rather than assume that an unknown classification means the update is harmless.

**Why it matters:** Patch management reduces exposure to known software weaknesses. A practical workflow includes identifying missing updates, reviewing severity and compatibility, obtaining the required approval, and verifying deployment.

![Operating System Patch Inventory](screenshots/02-operating-system-patches.webp)

### C. Third-Party Application Vulnerability Overview

The Third Party Applications dashboard showed the following summary:

| Metric | Dashboard observation |
|---|---:|
| Applications with critical vulnerabilities | 4 |
| Applications affected by known CVEs | 11 |
| Applications needing updates | 30 |
| Updates pending approval | 30 |
| Devices with third-party vulnerabilities | 1 |

The severity chart displayed **4 critical**, **7 high**, **0 medium**, **0 low**, and **19 none** in its patch-severity breakdown.

The dashboard also showed older vulnerability-age entries. This illustrates why the age of a finding, its severity, the affected software, and the availability of a fix should all be considered when prioritizing remediation.

**Why it matters:** Third-party software contributes to an organization's attack surface. Tracking known CVEs and available updates helps teams identify potentially exposed applications and decide which findings require urgent attention.

![Third-Party Application Vulnerability Overview](screenshots/03-third-party-application-overview.webp)

### D. Operating-System Patch Risk Overview

The Operating System overview presented a patch-risk summary and grouped missing patches by severity and release age.

**Observed dashboard figures:**

- 12 total missing patches.
- 12 patches pending approval.
- 0 missing security-critical patches.
- The age/severity matrix included important patches in the 16–29-day and 7–15-day ranges.
- Some patches were classified with unknown severity, including older entries.

**Why it matters:** Patch age and severity provide useful context for remediation planning. Administrators should validate unknown-severity items, determine whether each update applies to the endpoint, and follow the organization's change-approval process.

![Operating System Patch Risk Overview](screenshots/04-operating-system-patch-overview.webp)

### E. Device Compliance Assessment

The Device Compliance dashboard displayed a total of **2 devices**.

| Compliance status | Devices | Percentage |
|---|---:|---:|
| Compliant | 1 | 50% |
| Non-compliant | 1 | 50% |
| Grace period | 0 | 0% |
| Exempted | 0 | 0% |

The dashboard's device-type summary identified one laptop among the displayed non-compliant devices. The operating-system summary identified one Windows device in the non-compliant view.

The individual control panels showed:

- **Anti-Malware:** No issues displayed.
- **Encryption:** One warning displayed.
- **User Authentication:** No issues displayed.
- **Antiphishing:** A prompt recommended enabling the policy check.

**Why it matters:** Compliance monitoring helps administrators identify endpoints that may not meet the organization's security baseline. A non-compliant result should be investigated to determine the specific control failure and the appropriate corrective action.

![Device Compliance Dashboard](screenshots/05-device-compliance.webp)

### F. Advanced Malware Detection Review

The Advanced Malware Detection dashboard was reviewed to understand the threat-analysis information available in the platform.

**Observed dashboard information:**

- Active Threat Analysis displayed an **Enable Now** prompt.
- The repeated-threat summary reported that no devices with repeated threats were found.
- The displayed device trend showed 2 total devices and 0 infected devices for the dates visible in the chart.

**Important interpretation:** The dashboard showed that Active Threat Analysis was not enabled in the captured view. Therefore, the absence of displayed infections should not be interpreted as proof that every endpoint was malware-free.

**Why it matters:** Malware monitoring can help security teams identify suspicious activity and investigate potentially compromised endpoints. Detection coverage and feature configuration should be verified before relying on a dashboard's threat status.

![Advanced Malware Detection Dashboard](screenshots/06-advanced-malware-detection.webp)

## 4. Consolidated Findings

The following table summarizes the main observations from the captured dashboards.

| Finding | Potential security significance | Suggested follow-up |
|---|---|---|
| 12 missing OS patches | Systems may be missing relevant fixes or updates | Review applicability, severity, approval, and deployment status |
| 4 applications with critical vulnerabilities | Potentially significant third-party software exposure | Identify affected applications and prioritize validated fixes |
| 11 applications affected by known CVEs | Known vulnerability exposure requires investigation | Map CVEs to affected versions and assess risk |
| 30 application updates pending approval | Updates may remain outstanding until approved | Review update details and follow the change-control process |
| 1 of 2 devices non-compliant | One endpoint may not meet the defined security baseline | Inspect the specific failed compliance checks |
| Encryption warning displayed | Encryption configuration may need verification | Confirm the device's encryption state and policy requirements |
| DLP control shown as inactive | Data-loss-prevention monitoring may not be active under this policy | Confirm whether DLP is required and review its configuration |
| Active Threat Analysis showed Enable Now | The feature was not enabled in the captured view | Confirm licensing, configuration, and monitoring requirements |

These are observations from the captured environment, not proof of a successful remediation or a confirmed security incident.

## 5. Key Cybersecurity Concepts Practiced

- Endpoint security policy review
- Security posture and device compliance assessment
- Vulnerability management
- Common Vulnerabilities and Exposures (CVE)
- Operating-system and third-party application patch management
- Patch severity and remediation prioritization
- Encryption and authentication controls
- Data Loss Prevention (DLP)
- Malware detection and threat monitoring
- Security findings interpretation and documentation

## 6. Learning Outcomes

Through this exercise, I developed a clearer understanding of how centralized endpoint-management platforms help security teams:

1. Monitor endpoint security controls from a central console.
2. Review compliance status across managed devices.
3. Identify missing operating-system and application updates.
4. Interpret vulnerability counts and known-CVE exposure.
5. Use severity and age information to support remediation prioritization.
6. Recognize the importance of validating detection coverage before interpreting threat dashboards.

## 7. Conclusion

Endpoint security is not limited to installing antivirus software. It also involves maintaining visibility into device configuration, monitoring compliance, managing vulnerabilities, reviewing patch status, and ensuring that security controls are appropriately configured.

This OPSWAT Central Management exercise provided practical exposure to these areas and strengthened my understanding of how endpoint security monitoring supports organizational risk reduction.

## 8. Repository Structure

```text
OPSWAT-Endpoint-Security-Lab/
├── README.md
├── assets/
│   └── opswat-cybersecurity-banner.png
└── screenshots/
    ├── 01-endpoint-security-policy.webp
    ├── 02-operating-system-patches.webp
    ├── 03-third-party-application-overview.webp
    ├── 04-operating-system-patch-overview.webp
    ├── 05-device-compliance.webp
    └── 06-advanced-malware-detection.webp
```

## 9. Evidence

All six screenshots included in this repository are provided as visual evidence of the dashboard areas reviewed during the exercise. The figures and observations in this README are based on those captured screens.

---

<div align="center">

**Project Area:** Cybersecurity | Endpoint Security | Vulnerability Management  
**Platform:** OPSWAT Central Management

*Continuous visibility. Informed prioritization. Stronger endpoint security.*

</div>
