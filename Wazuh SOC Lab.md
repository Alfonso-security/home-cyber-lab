# Wazuh SOC Lab

**Hands-on defensive monitoring, detection, incident triage and vulnerability management**

| Environment | Scope |
|---|---|
| VirtualBox | Isolated virtual laboratory |
| Wazuh | SIEM/XDR manager, dashboard and endpoint telemetry |
| Kali Linux | Monitored endpoint |
| Wireshark | Network traffic inspection |

> All exercises were performed on personally controlled virtual machines. The Windows host was used for administration, not enrolled as an agent. The screenshots below are authentic excerpts from the lab; selected non-contiguous rows are separated by a visible gap, and private addresses, identifiers, user and system-specific details have been omitted or redacted. Originals are retained privately.

## 1. Lab Architecture and Agent Onboarding

I deployed a Wazuh virtual machine in VirtualBox, connected the Kali Linux endpoint to the manager through the isolated lab network and verified agent enrollment and event collection.

**Data flow:**

```text
Kali Linux endpoint -> Wazuh agent -> Wazuh manager/indexer -> Dashboard
                                       |
                                       +-> Findings and analysis
```

The agent collects local telemetry and communicates it to Wazuh. The dashboard allows the analyst to investigate what occurred on the endpoint. Wireshark was used separately to inspect traffic visible on the virtual interface.

## 2. Authentication and Privilege Monitoring

### 2.1 Generate controlled authentication activity

On the Linux endpoint, I tested a harmless command requiring administrative privileges:

```bash
sudo true
```

A successful execution was observed in the Wazuh dashboard. I then invalidated the cached sudo authorization and deliberately entered one wrong password during the next request, stopping the test afterward.

```bash
sudo -k
sudo true
```

### 2.2 Investigate the alert

In **Threat Hunting → Findings**, I opened the individual finding and inspected the original log, event action and outcome, the endpoint, user and initiating process.

![Authentication failure: selected original event fields](wazuh-evidence/01-authentication-failure.png)

*Evidence 1. A failed authentication attempt associated with the sudo process and the harmless command.*

| Evidence field | Meaning |
|---|---|
| event.action | Type of action detected |
| event.outcome | Whether the action succeeded or failed |
| process.name | Process involved |
| process.command_line | Command associated with the event |

**Analyst conclusion:** the failure matched an authorized test. No incident or successful privilege elevation was established by this event. In production, the same finding would be assessed against user authorization, asset criticality, change records and correlated activity before deciding whether to escalate.

## 3. File Integrity Monitoring (FIM)

The objective was to detect the creation, modification and deletion of a harmless file in a dedicated directory, without modifying production or critical system files.

### 3.1 Prepare and back up the configuration

These are the reproducible commands, with a generic example test-directory name:

```bash
mkdir -p "$HOME/fim-test"
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
sudo nano /var/ossec/etc/ossec.conf
```

- `mkdir -p`: creates the test directory if it does not exist.
- `cp`: preserves the original agent configuration for rollback.
- `nano`: opens the agent configuration for editing.

Within the existing `<syscheck>` block, add a monitored directory using the actual absolute path of the dedicated test directory:

```xml
<directories realtime="yes">/path/to/fim-test</directories>
```

![FIM configuration excerpt showing real-time monitoring](wazuh-evidence/02-fim-configuration.png)

*Evidence 2. The real-time FIM directive was added without removing the existing monitored directories. Local path values are redacted.*

### 3.2 Validate before restarting

```bash
sudo diff /var/ossec/etc/ossec.conf.bak /var/ossec/etc/ossec.conf
sudo /var/ossec/bin/wazuh-syscheckd -t
sudo systemctl restart wazuh-agent
sudo grep wazuh-syscheckd /var/ossec/logs/ossec.log | tail -20
```

The configuration comparison confirmed a limited change; the configuration test returned no errors. After restarting the agent, the log confirmed that the initial scan had ended and real-time monitoring had started.

![FIM agent log showing completed baseline and real-time monitoring](wazuh-evidence/03-fim-validation.png)

*Evidence 3. The monitoring service reports a completed file integrity scan and active real-time monitoring.*

### 3.3 Test file creation

```bash
echo 'Test FIM' > "$HOME/fim-test/test.txt"
```

The redirection operator `>` creates the file or replaces its existing content. Under **Endpoint Security → File Integrity Monitoring → Findings**, Wazuh displayed a successful real-time creation event.

![FIM creation: action, outcome and event type](wazuh-evidence/04-fim-created.png)

*Evidence 4. File creation detected; event outcome is success and detection reason is realtime.*

### 3.4 Test file modification

```bash
echo 'Modifica FIM' >> "$HOME/fim-test/test.txt"
```

Unlike `>`, the `>>` operator appends content. The original finding and the new finding were compared using the file attributes and hash fields.

![FIM modification showing changed fields including file hashes](wazuh-evidence/05-fim-modified.png)

*Evidence 5. Wazuh identified changes to file size, modification time and MD5, SHA-1 and SHA-256 hashes.*

A cryptographic hash acts as a fingerprint of a file's contents. A changed hash is evidence that the file content changed, not evidence by itself that the modification was malicious.

### 3.5 Test file deletion and verify all findings

```bash
rm "$HOME/fim-test/test.txt"
```

Only the dedicated test file was removed. Wazuh detected the deletion in addition to the earlier creation and modification.

![FIM findings showing creation, modification and deletion](wazuh-evidence/06-fim-three-findings.png)

*Evidence 6. All three test actions appear in the findings table with their assigned severities.*

| Test | Result | Rule severity |
|---|---|---|
| File creation | Detected | Low |
| File modification | Detected | Medium |
| File deletion | Detected | Medium |

**Analyst conclusion:** all three expected operations were detected. Rule severity is a prioritization signal, not proof of compromise. A real investigation would also confirm whether the changes were authorized. FIM in real-time mode documents what changed and when; who-data or correlated logs can provide further attribution to a user or process.

## 4. Vulnerability Management

### 4.1 Review the inventory and prioritize

Under **Vulnerability Detection → Inventory**, I reviewed the software vulnerabilities reported in the lab and selected a finding classified as Critical.

![Critical vulnerability classification and CVSS base score](wazuh-evidence/07-vulnerability-classification.png)

*Evidence 7. A critical finding reported by the inventory, with a CVSS v4.0 base score of 9.3. Asset, package and advisory identifiers are omitted.*

I reviewed the severity, the affected software version and the fixed version indicated by the feed. A CVE identifies a known vulnerability; CVSS describes its technical severity. Neither proves that an attack has occurred.

### 4.2 Verify the installed software version

I connected to the appropriate Linux virtual machine via SSH and queried package metadata without modifying the system. The following illustrates the verification command (replace the placeholder with the package under investigation):

```bash
python3 -m pip show PACKAGE_NAME
```

![Read-only package metadata verification from the virtual machine](wazuh-evidence/08-package-verification.png)

*Evidence 8. Read-only package version verification. The package name and host identifiers are redacted; the observed version is visible.*

The reported version matched the installed version, and package dependencies were also reviewed. This was an installed-version verification, not proof of exploitability.

### 4.3 Propose remediation and revalidation

| Stage | Action |
|---|---|
| Assess | Verify vendor advisory, affected assets, exposure and business impact |
| Coordinate | Contact the service owner and schedule a safe change window |
| Test | Validate an authorized fixed package and its dependencies in a test environment |
| Remediate | Apply the approved change with a rollback plan |
| Revalidate | Verify version, service availability and the updated vulnerability inventory |

**Status:** detection and installed-version verification completed. Remediation remains planned, not applied. The isolated virtual machine was not connected to the Internet for this exercise, and no exploitation was attempted.

## 5. Wireshark Network Analysis

I captured traffic on the lab's virtual network interface to understand what could be observed independently from the SIEM's collected events.

![Wireshark TLS negotiation, application data and TCP acknowledgments and connection termination](wazuh-evidence/09-tls-packet-analysis.png)

*Evidence 9. TLS Client Hello, Server Hello, encrypted application data and TCP ACK/FIN flags. Address and connection-specific metadata are redacted.*

| Protocol or flag | Interpretation |
|---|---|
| TCP | Connection-oriented, reliable and ordered transport |
| TLS | Protects application data through encryption and peer authentication as configured |
| ACK | Acknowledges received sequence information |
| FIN | Indicates that a sender has finished sending data |
| Application Data | Encrypted TLS payload; content is not visible in an ordinary capture |

Network metadata can help correlate activity, but a packet capture alone does not establish process identity or reveal encrypted application content.

## 6. SOC Reporting and Decision-Making

Read the standalone **[SOC Analysis Report](reports/wazuh-soc-report.md)** for the case dispositions, evidence references, risk assessment and proposed actions.

I documented the evidence and practiced a concise ticket format:

| Ticket field | Example from the authentication exercise |
|---|---|
| Detection | Failed authentication during a sudo command |
| Analysis | Compared event outcome, process and known test context |
| Disposition | Benign, authorized lab activity |
| Action | Documented and closed; no escalation for this specific test |

For a real organization, suspicious activity would require further investigation, correlation, escalation and response according to standard operating procedures. Vulnerability findings, separately, require remediation tracking and verification.

## 7. Skills Demonstrated

- Wazuh SIEM/XDR endpoint onboarding and alert investigation.
- Linux permissions, authentication and service configuration.
- File Integrity Monitoring, configuration validation and hash analysis.
- CVE/CVSS interpretation, software inventory and remediation planning.
- TCP/TLS traffic analysis with Wireshark.
- Technical documentation and SOC decision-making.

## References

- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html)
- [Wazuh syscheck configuration](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/syscheck.html)
- [Wazuh syscheck daemon](https://documentation.wazuh.com/current/user-manual/reference/daemons/wazuh-syscheckd.html)

*Educational work only. Screenshots are cropped and redacted excerpts of original lab evidence; the public document does not expose credentials, personal information, private network addresses or raw operational logs.*
