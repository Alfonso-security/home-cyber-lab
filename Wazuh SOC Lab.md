# Wazuh SOC Lab

Hands-on defensive monitoring and SOC analysis in an isolated virtual laboratory using Wazuh, Kali Linux, VirtualBox and Wireshark.

## Objectives

- Connect a Linux endpoint to a SIEM/XDR platform.
- Investigate authentication and privilege-related alerts.
- Configure and validate File Integrity Monitoring (FIM).
- Review software vulnerabilities and plan remediation.
- Practice professional SOC triage and reporting.

## Lab Architecture

The lab consists of a dedicated Wazuh server and a monitored Kali Linux virtual machine connected through an isolated virtual network. The host computer is not enrolled as a monitored endpoint.

## 1. Authentication Monitoring

I generated controlled authentication events using harmless privileged commands, including a deliberately incorrect password attempt. I then investigated the corresponding alerts in Wazuh Threat Hunting.

**Investigation workflow:** review event timestamps, endpoint identity, event outcome, user and process information, and the original log message.

**Outcome:** the expected authentication activity was detected. These were authorized tests, not confirmed security incidents. The exercises demonstrated why an alert must be evaluated against context before it is escalated.

## 2. File Integrity Monitoring

I created a dedicated test directory on the Linux endpoint and configured the Wazuh agent to monitor it in real time.

The configuration change followed a safe workflow:

1. Back up the original agent configuration.
2. Add a dedicated monitoring directory inside the existing FIM settings.
3. Compare the updated configuration with the backup and validate it.
4. Restart the agent and check that its initial scan has completed.
5. Generate harmless file changes and investigate the findings.

### Validation results

| Controlled test | Outcome |
|---|---|
| File creation | Detected |
| File content modification | Detected |
| File deletion | Detected |

I compared the file integrity information before and after the content modification. The file hash and size changed, providing evidence of a content change. I also reviewed rule severity and distinguished it from the real risk of an incident.

The test file was removed at the end of the exercise. The dedicated monitoring configuration was preserved.

## 3. Vulnerability Management

I reviewed the Wazuh vulnerability inventory, selected a critical finding and independently confirmed the installed package version using a read-only query on the relevant virtual machine.

The exercise covered CVE identifiers, CVSS severity, software inventory, dependencies and change management.

**Proposed remediation process:**

1. Verify the advisory and assess the actual exposure of the affected asset.
2. Coordinate a change with the service owner.
3. Validate a trusted patched version in a test environment and plan rollback.
4. Apply an authorized change and verify that the vulnerability has been resolved.

**Status:** detection and installed-version verification completed. Remediation was planned but not applied in the isolated lab. No exploitation was attempted.

## 4. Network Analysis

I also reviewed lab traffic in Wireshark to recognize TCP connections, TLS negotiation, encrypted application data and connection termination. This reinforced the difference between endpoint event telemetry and network packet metadata.

## 5. SOC Reporting

I prepared a technical report documenting the exercises, the observed findings, the reasoning behind the dispositions and recommended next actions.

A typical benign-alert ticket includes:

- **Detection:** authentication failure during a controlled administrative test.
- **Analysis:** the event was consistent with authorized lab activity.
- **Disposition:** benign activity; no escalation necessary for this specific test.

A vulnerability finding, by contrast, remains open until the approved remediation is applied and verified.

## Skills Demonstrated

- SIEM/XDR monitoring and endpoint telemetry.
- Linux authentication, privileges and service management.
- FIM, hash-based integrity checks and evidence correlation.
- Vulnerability triage, severity and remediation planning.
- SOC alert investigation and concise technical documentation.

## References

- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html)
- [Wazuh syscheck configuration](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/syscheck.html)

*Educational work performed only in an authorized home lab. This public summary omits private infrastructure details and raw operational logs.*
