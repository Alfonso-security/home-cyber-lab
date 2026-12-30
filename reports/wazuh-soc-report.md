# SOC Analysis Report

**Author:** Alfonso Pagano  
**Classification:** Public, sanitized educational lab report  
**Scope:** Controlled Wazuh / Kali Linux virtual lab  
**Related project:** [Wazuh SOC Lab](../Wazuh%20SOC%20Lab.md)

## Executive Summary

Three defensive security exercises were reviewed: authentication monitoring, file integrity monitoring and vulnerability triage. The observed authentication failure and file changes were consistent with authorized lab actions. No security incident was confirmed for these tests. A critical software vulnerability finding was investigated and its installed package version verified; remediation remains open.

| Case | Classification | Disposition |
|---|---|---|
| AUTH-01 | Failed administrative authentication | Closed — benign activity |
| FIM-01 | Controlled file creation, modification and deletion | Closed — benign activity |
| VM-01 | Critical software vulnerability finding | Open — remediation proposed, not applied |

## AUTH-01 — Authentication Failure

**Detection:** Wazuh recorded an authentication failure associated with a harmless sudo command on the monitored Linux endpoint.

**Evidence:** The finding reported `authentication-failure`, outcome `failure`, the sudo process and its associated harmless command. [Sanitized evidence](../wazuh-evidence/01-authentication-failure.png).

**Analysis:** The event was correlated with the known authorized lab test. The requested administrative privilege does not establish that elevation succeeded; the observed authentication outcome was a failure.

**Disposition:** Benign, expected activity. No escalation or containment was required for this exercise. In a production environment, authorization, asset criticality and related activity must be verified before closing a comparable alert.

## FIM-01 — File Integrity Monitoring

**Detection:** The agent reported three file events on the dedicated test directory after initial FIM synchronization and real-time monitoring had started.

| Sequence | Event action | Rule severity |
|---|---|---|
| 1 | Created | Low |
| 2 | Modified | Medium |
| 3 | Deleted | Medium |

**Evidence:** [Creation](../wazuh-evidence/04-fim-created.png), [modification and changed hash fields](../wazuh-evidence/05-fim-modified.png) and [all three findings](../wazuh-evidence/06-fim-three-findings.png).

**Analysis:** The events matched the planned test sequence. The modification affected the content-related integrity attributes. The rule severity is a prioritization signal and does not, by itself, indicate malicious activity. Attribution to an actor would require appropriate who-data telemetry or correlated logs.

**Disposition:** Benign, expected activity. The test file was removed and monitoring of the dedicated directory remained enabled.

## VM-01 — Vulnerability Triage

**Detection:** The Wazuh software inventory reported a finding classified as Critical.

**Evidence:** [Vulnerability classification](../wazuh-evidence/07-vulnerability-classification.png) and [read-only installed version verification](../wazuh-evidence/08-package-verification.png). Component and advisory identifiers are not included in this public report.

**Analysis:** The installed package version matched the reported finding. Actual exposure, exploitability and potential business impact were not confirmed. Dependencies were reviewed before considering an update.

**Recommended actions:**

1. Validate the vendor advisory and determine the scope and exposure.
2. Assign remediation to the responsible system owner and agree a change window.
3. Validate an authorized fixed package and dependencies in a test environment, with a rollback plan.
4. Implement the approved change and verify service functionality.
5. Recheck the software version and vulnerability inventory, then close only if remediation is verified.

**Disposition:** Open — remediation proposed, not applied. The virtual machine was not connected to the Internet for this exercise. No exploitation was attempted or established.

## Final Assessment

The monitoring system detected the expected test activities and provided evidence for an analyst's assessment. A finding is not automatically an incident: context, authorization and correlated evidence determine the appropriate response. Vulnerability remediation is a separate workflow and must be verified before a finding can be closed.

*This is a realistic learning report based on actual home lab observations, not a report of a real organizational security incident. Credentials, operational identifiers, private infrastructure and raw log data have been omitted.*
