# Windows Firewall Lab — Scoped HTTP Access and Troubleshooting

**Date:** 2026-12-29 · **Environment:** Personal, authorized lab (Windows host + Kali Linux VM in VirtualBox)

## Objective

Configure and validate a narrowly scoped inbound firewall rule, diagnose a conflicting block rule, and restore the original protection after testing.

## Lab topology

| Component | IP address | Role |
|---|---|---|
| Windows host (lab interface) | 192.168.56.1 | HTTP test server |
| Kali Linux VM (eth1) | 192.168.56.101/24 | Test client |
| Protocol and port | TCP 8080 | HTTP test service |

Only a dedicated temporary directory containing a simple test HTML page was served. The server was bound to the Windows lab interface, not all network interfaces. No external systems were tested.

## Procedure

1. Inspect Windows network profiles, confirm the firewall is enabled with default inbound blocking, and check that TCP port 8080 is not already listening.
2. Create a test HTML page in a dedicated temporary directory and start Python's HTTP server bound to the lab IP.
3. Confirm that the service responds locally on Windows, then use `curl` from Kali to establish a baseline.
4. Create an inbound Allow rule limited to the lab source IP, destination IP, TCP and port 8080.
5. When the request still times out, inspect enabled inbound Block rules and identify a conflicting TCP rule for Python. The UDP rule was not modified.
6. Temporarily disable only the identified TCP block in this controlled environment and rerun the test. The request succeeds.
7. Disable the lab Allow rule and run the test again; it times out. Re-enable the identified TCP block, remove the temporary Allow rule, verify the block is enabled and stop the HTTP server.

### Selected commands

Windows (PowerShell):

```powershell
Get-NetConnectionProfile
Get-NetTCPConnection -State Listen | Where-Object LocalPort -eq 8080
Get-NetFirewallProfile -PolicyStore ActiveStore | Select-Object Name, Enabled, DefaultInboundAction
py -m http.server 8080 --bind 192.168.56.1 --directory "$env:TEMP\Alfonso-Firewall-Lab-20261228"
New-NetFirewallRule -DisplayName "Alfonso Lab HTTP 8080" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8080 -LocalAddress 192.168.56.1 -RemoteAddress 192.168.56.101
Get-NetFirewallRule -Direction Inbound -Enabled True -Action Block | Where-Object DisplayName -Match 'Python'
```

Kali (Bash):

```bash
ip -br addr
curl --max-time 5 http://192.168.56.1:8080/
```

The specific local block rule was identified and saved to a variable before temporary suspension. Its machine-specific identifier is not published. Only this lab rule and the identified test conflict were changed; the firewall itself remained enabled.

## Observed results

| Test | Result |
|---|---|
| Local Windows request | HTML page returned |
| Kali before Allow rule | Connection timed out |
| Kali after Allow rule, conflicting Block still active | Connection timed out |
| Kali after temporarily disabling the specific TCP Block | HTML page returned; server log recorded HTTP 200 |
| Kali after disabling lab Allow rule | Connection timed out again |
| Cleanup | TCP Block re-enabled (Enabled=True, Action=Block); temporary rule removed; HTTP server stopped |

## Evidence

The screenshots show real outputs from this exercise. Personal username, local identifiers and the link-local IPv6 address were obscured with opaque rectangles; the commands and relevant results are preserved.

### Windows — firewall rule, server response and cleanup

<img width="2048" height="1110" alt="firewall-windows" src="https://github.com/user-attachments/assets/08d42b89-17a9-4602-85f1-dbf3be3c07f1" />


### Kali — blocked, allowed, blocked

<img width="1287" height="807" alt="firewall-kali" src="https://github.com/user-attachments/assets/1f879c5f-0817-4de4-84fe-e17fa8a5abf0" />

## Lessons learned

- An explicit matching Block rule takes precedence over a conflicting Allow rule in Windows Firewall.
- A timeout alone does not establish a firewall issue. Confirm service health locally, check the rule scope and test again after one controlled change.
- A repeatable blocked → allowed → blocked comparison is stronger evidence than a single successful request.
- Document changes and restore the protective configuration after a lab test.

This is a guided educational exercise, not production firewall administration. All changes and tests were limited to my own lab.
